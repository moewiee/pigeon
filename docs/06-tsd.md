# Technical Specification Document (TSD)

| Field   | Value      |
|---------|------------|
| Version | 0.1        |
| Status  | Draft      |
| Date    | 2026-07-03 |
| Product | Pigeon     |

> Low-level design for implementers. This document refines [docs/05-hld.md](05-hld.md) to
> module, algorithm, and wire level. Canonical names, limits, event names, and SLO numbers
> come verbatim from [docs/00-foundation.md](00-foundation.md); REST schemas are owned by
> [docs/08-api-rest.md](08-api-rest.md), WS payload schemas by
> [docs/09-api-realtime.md](09-api-realtime.md), and DDL by [docs/07-erd.md](07-erd.md).
> Where this doc shows SQL or column names, they are the implementation reference; 07-erd
> owns the final DDL.

## Table of Contents

1. [Purpose & Scope](#1-purpose--scope)
2. [Repository Layout & Build Tooling](#2-repository-layout--build-tooling)
3. [Backend Module Design](#3-backend-module-design)
4. [Persistence Access Layer](#4-persistence-access-layer)
5. [Message Write Path](#5-message-write-path)
6. [Realtime Gateway Design](#6-realtime-gateway-design)
7. [Sync Protocol](#7-sync-protocol)
8. [Client Data Layer: Dexie Schema](#8-client-data-layer-dexie-schema)
9. [Optimistic Send Algorithm](#9-optimistic-send-algorithm)
10. [Presence & Typing](#10-presence--typing)
11. [Read Receipts & Unread Counts](#11-read-receipts--unread-counts)
12. [Media Pipeline](#12-media-pipeline)
13. [Web Push Notifications](#13-web-push-notifications)
14. [Search Design](#14-search-design)
15. [Rate Limiting](#15-rate-limiting)
16. [Error Model](#16-error-model)
17. [Configuration & Secrets](#17-configuration--secrets)
18. [Key Algorithms (Pseudocode)](#18-key-algorithms-pseudocode)
19. [Open Questions](#19-open-questions)

---

## 1. Purpose & Scope

This TSD specifies **how** Pigeon is built: repository structure, NestJS module
decomposition, the message write path, the realtime gateway, the client/server sync
protocol, the offline cache, media processing, push, search, rate limiting, the error
model, and configuration. It covers P0 mechanisms fully and defines the extension points
P1/P2 features plug into (queues, outbox topics, module seams). Feature behavior
(what the UI does) lives in [docs/04-fsd.md](04-fsd.md); infrastructure topology in
[docs/13-deployment-ops.md](13-deployment-ops.md).

---

## 2. Repository Layout & Build Tooling

Single **pnpm 9 monorepo** (`pnpm-workspace.yaml` → `apps/*`, `packages/*`). Node 22 LTS,
TypeScript 5.x everywhere, one root `tsconfig.base.json` with `strict: true`.

```
pigeon/
├── pnpm-workspace.yaml
├── package.json                # root scripts: dev, build, lint, typecheck, test
├── tsconfig.base.json
├── .github/workflows/          # ci.yml (lint+typecheck+test+build), deploy.yml
├── api/
│   └── openapi.yaml            # OpenAPI 3.1 spec (content owned by docs/08)
├── docs/                       # this documentation suite
├── deploy/                     # docker-compose.yml, Caddyfile, dashboards (doc 13 owns)
├── apps/
│   ├── web/                    # React 18 + Vite 5 SPA, installable PWA
│   │   └── src/
│   │       ├── app/            # router, shell layout, theme (F-SET-1)
│   │       ├── features/       # one folder per module code: auth/, chat/, msg/, media/…
│   │       ├── stores/         # Zustand slices (session, chats, messages, presence, ui)
│   │       ├── db/             # Dexie schema, sync engine, send outbox (§8, §9)
│   │       ├── realtime/       # Socket.IO client wrapper + event handlers
│   │       └── sw/             # service worker: offline shell, push, badge (§13)
│   └── server/                 # NestJS 10 modular monolith
│       └── src/
│           ├── main.ts         # bootstrap; PIGEON_ROLE=api|worker|all
│           ├── modules/        # 14 domain modules, 1:1 with module codes (§3)
│           ├── infra/          # config, db, redis, queue, storage, outbox, realtime, obs
│           ├── workers/        # BullMQ processors: media, notif, linkpreview, maintenance
│           └── migrations/     # SQL migrations (prisma migrate), forward-only
└── packages/
    ├── shared-types/           # zod schemas: DTOs, WS payloads, error codes, limits consts
    └── api-client/             # typed REST client + Socket.IO wrapper used by apps/web
```

Rules:

- **`packages/shared-types`** is the single TypeScript source of truth for request/response
  DTOs, WS event payloads, the error-code enum (§16), and the numeric limits of foundation
  §6.5 (exported as `LIMITS` consts). Both apps import it; it imports nothing from apps.
  Response types are cross-checked against `api/openapi.yaml` in CI via
  `openapi-typescript` (generated types must be assignable to the zod-inferred ones).
- **`packages/api-client`** wraps `fetch` (auth header injection, refresh-on-401 with
  single-flight, problem+json parsing) and Socket.IO (typed `on`/`emit` from
  shared-types). No React dependency, so it is testable in Node.
- **Builds**: `apps/web` via Vite (target `es2022`, brotli-compressed, code-split per
  route; initial JS budget ≤ 250 KiB gz to meet NFR-6); `apps/server` via `nest build`
  (SWC). One Docker image for the server; `PIGEON_ROLE` selects api vs worker at runtime
  so Compose runs the same image twice.
- **CI** (GitHub Actions): `pnpm -r lint && pnpm -r typecheck && pnpm -r test` on PR;
  e2e tests run against Testcontainers (Postgres 16, Redis 7, MinIO); images built and
  pushed on `main`; deploy job SSHes to the VPS and runs `docker compose up -d` (doc 13).

---

## 3. Backend Module Design

NestJS domain modules map **1:1 to foundation module codes**. Infra modules are
cross-cutting and carry no domain logic.

### 3.1 Infra modules

| Module | Provides | Notes |
|---|---|---|
| `ConfigModule` | Typed env config (zod-validated at boot; §17) | Global; boot fails fast on invalid env |
| `DbModule` | `pg.Pool` + Prisma client, `TxHost` (AsyncLocalStorage-scoped transactions) | Pool size: 20 (api role), 10 (worker); Prisma client is the ORM |
| `RedisModule` | 3 ioredis clients: `main` (commands), `sub` (pub/sub), `bull` (BullMQ) | Single Redis 7, DB 0 |
| `QueueModule` | BullMQ queues: `media`, `push`, `preview`, `maintenance`, `webhook` (P2) | Producers everywhere; processors only in worker role |
| `StorageModule` | MinIO S3 client, presign helpers (PUT TTL 3600 s, GET TTL 600 s) | Bucket `pigeon-media`, private |
| `OutboxModule` | `outbox_events` writer + dispatcher + sweeper (§5.4) | The only path from DB commits to WS fan-out |
| `RealtimeModule` | `RealtimeGateway` (Socket.IO on `/ws`), `RoomService`, `WsAuthMiddleware`, `RealtimeEmitter` (Redis-adapter emitter usable from workers) | §6 |
| `ObservabilityModule` | pino JSON logging to stdout, prom-client `/metrics` on `METRICS_PORT`, request/WS/queue histograms | Scraped by Prometheus (doc 13) |

### 3.2 Domain modules

Providers marked `*` are the module's **exported facade** — the only providers other
modules may inject.

| Module | Code | Controllers (REST roots §6.2 of foundation) | Key providers | Queue jobs produced/consumed |
|---|---|---|---|---|
| `AuthModule` | AUTH | `/auth`, `/sessions`, `/invites` | `AuthService`, `TokenService*`, `SessionService*`, `TotpService`, `InviteService` | produces `maintenance:email` (reset mails) |
| `UserModule` | USER | `/users`, `/me`, `/contacts`, `/blocks` | `UserService*`, `BlockService*`, `ContactService`, `PresenceService*` (§10) | — |
| `ChatModule` | CHAT | `/chats`, `/folders` | `ChatService*`, `ChatAccessService*` (membership + permission resolution), `ReadMarkerService*`, `UnreadService*` (§11), `DraftService`, `FolderService` | — |
| `MsgModule` | MSG | `/chats/{chat_id}/messages` | `MessageService*`, `MessageWriteService*` (§5), `EntityValidator` (§18.3), `ForwardService`, `PinService`, `ScheduleService` | produces `preview:fetch`, `maintenance:publish_scheduled`; consumed publish runs `MessageWriteService` |
| `MediaModule` | MEDIA | `/media`, `/stickers` | `UploadService`, `AttachmentService*`, `StickerService` (P1) | produces + consumes `media:process` (§12) |
| `GrpModule` | GRP | `/chats/{chat_id}/members`, `/chats/{chat_id}/invite-links` | `GroupService`, `InviteLinkService`, `ServiceMessageService` (writes `type=service` messages via `MessageWriteService`) | — |
| `ChanModule` | CHAN | channel ops under `/chats` (P1) | `ChannelService`, `ViewCountService` | — |
| `CallModule` | CALL | `/calls` (P2) | `CallService`, `LiveKitTokenService` | — |
| `NotifModule` | NOTIF | `/push-subscriptions` | `NotificationRouter*` (§13.2), `WebPushSender` | consumes `push:dispatch` |
| `SrchModule` | SRCH | `/search` | `SearchService` (§14) | — |
| `SetModule` | SET | `/settings` | `SettingsService*`, `ExportService` (P2) | — |
| `BotModule` | BOT | `/bots`, `/bot/<token>/<method>` (P2) | `BotService`, `WebhookDispatcher` | consumes `webhook:deliver` |
| `StoryModule` | STORY | `/stories` (P2) | `StoryService` | produces `maintenance:expire_stories` |
| `AdminModule` | ADMIN | `/admin` (P2; `AuditLogService` active from P0) | `ReportService`, `ModerationService`, `AuditLogService*` | — |

Entity ownership note: `ChatModule` owns persistence for Chat, ChatMember, ReadMarker,
Draft, ChatFolder and exports `ChatAccessService`; `GrpModule`/`ChanModule` implement
group/channel *endpoints and policy* on top of it. Endpoint ownership ≠ table ownership.

### 3.3 Dependency rules

1. Domain → infra: always allowed. Infra → domain: **forbidden**.
2. Domain → domain: only via exported facade providers (`*` above); importing another
   module's repositories or internal providers is forbidden. Enforced with
   `eslint-plugin-boundaries` in CI.
3. Acyclic layering (lower may not import higher):
   `AUTH → USER → CHAT → {MSG, MEDIA} → {GRP, CHAN, NOTIF, SRCH, SET, BOT, STORY, ADMIN, CALL}`.
4. Consistency-critical side effects (fan-out, counters, push triggers) ride the **outbox
   in the same DB transaction** (§5.4) — never `@nestjs/event-emitter`, which is allowed
   only for fire-and-forget concerns (metrics, cache invalidation hints).
5. Nothing except `RealtimeModule` touches Socket.IO; nothing except `OutboxModule`
   publishes domain events.

```mermaid
flowchart TD
    subgraph INFRA["Infra (importable by all domain modules)"]
        CONF[Config] --- DB[Db] --- RED[Redis] --- QUE[Queue] --- STO[Storage] --- OUT[Outbox] --- RT[Realtime] --- OBS[Obs]
    end
    AUTH[AuthModule] --> USER[UserModule]
    USER --> CHAT[ChatModule]
    CHAT --> MSG[MsgModule]
    CHAT --> MEDIA[MediaModule]
    MSG --> GRP[GrpModule]
    MSG --> NOTIF[NotifModule]
    MSG --> SRCH[SrchModule]
    MSG --> BOT[BotModule]
    GRP --> CHAN[ChanModule]
    CHAT --> CALLM[CallModule]
    MEDIA --> STORY[StoryModule]
    USER --> SET[SetModule]
    USER --> ADMIN[AdminModule]
    INFRA -.imported by all.-> AUTH
```

(Arrows read "is depended on by"; edge list is the allowed direction of imports.)

---

## 4. Persistence Access Layer

- **ORM**: Prisma 5 (`@prisma/client`); migrations are plain forward-only SQL applied by
  `prisma migrate`, run as the dedicated Compose one-shot `migrate` service before the api
  starts (docs/07-erd.md §9, docs/13-deployment-ops.md §6). Hot-path SQL uses `$queryRaw`
  for the seq counter's row locks/`RETURNING` (§5.2), FTS, and unread recounts, which need
  full control over locking. A Postgres advisory lock in the migrate step keeps two
  deploys from racing.
- **Transactions**: `TxHost` binds a client to AsyncLocalStorage; services call
  `txHost.tx(async () => {...})`. Isolation: `READ COMMITTED` everywhere; correctness of
  seq assignment relies on the `chats` row lock, not on isolation level.
- **IDs**: UUIDv7 generated **app-side** (`uuidv7()` from shared-types) so ids exist
  before insert (needed for denormalized `last_message_id`, §5.2).
- **Timestamps**: `timestamptz` columns, written with `now()` (server clock, NTP-synced);
  serialized ISO 8601 UTC with milliseconds.

---

## 5. Message Write Path

The most correctness-critical path in the system (F-MSG-1, F-MSG-3; NFR-2). Everything —
sends, edits, deletes, reactions, pins, member changes — follows the same shape:
**one Postgres transaction + outbox row, then fan-out**. This section specifies the send.

### 5.1 Request

`POST /api/v1/chats/{chat_id}/messages`

```json
{
  "client_msg_id": "0197c9a2-5e8e-7cc3-9f6a-2b1de0a1b111",
  "type": "text",
  "text": "lunch at @dana's?",
  "entities": [{"type": "mention", "offset": 9, "length": 5}],
  "reply_to_message_id": null,
  "attachment_ids": [],
  "silent": false
}
```

`client_msg_id` is a **client-generated UUIDv7, unique per chat** (foundation §6.1); it is
both the idempotency key and the optimistic-UI reconciliation key (§9).

### 5.2 Transaction (exact order)

Pre-transaction (fast rejects, no DB lock held): payload zod validation (text ≤ 4,096
UTF-16 units; caption ≤ 1,024), rate limit check (§15), slow-mode check via Redis key
`slowmode:{chat_id}:{user_id}` (P1; on hit → 429 `SLOW_MODE_ACTIVE` + `Retry-After`),
entity validation and mention resolution (§18.3), block check for private chats
(`USER_BLOCKED`).

Then one `READ COMMITTED` transaction:

```sql
BEGIN;

-- (1) Access check: membership + permission flags (can_send_messages / can_send_media)
SELECT cm.role, cm.permissions, cm.left_at, c.type
FROM chat_members cm JOIN chats c ON c.id = cm.chat_id
WHERE cm.chat_id = $chat_id AND cm.user_id = $sender_id AND cm.left_at IS NULL;
-- no row → 403 CHAT_ACCESS_DENIED

-- (2) Bump the per-chat counter AND the denormalized preview in ONE statement.
--     The chats row lock serializes all concurrent senders in this chat, which makes
--     seq gapless and commit-ordered ($message_id is the app-side UUIDv7).
UPDATE chats
SET last_seq        = last_seq + 1,
    last_message_id = $message_id,
    last_message_at = now()
WHERE id = $chat_id
RETURNING last_seq AS seq;

-- (3) Insert the message (unique index (chat_id, client_msg_id) enforces idempotency)
INSERT INTO messages (id, chat_id, seq, sender_id, type, text, entities,
                      mention_user_ids, reply_to_message_id, client_msg_id, created_at)
VALUES ($message_id, $chat_id, $seq, $sender_id, 'text', $text, $entities,
        $mention_user_ids, $reply_to, $client_msg_id, now());

-- (4) Bind attachments (media sends). Must bind exactly len(attachment_ids) rows,
--     else ROLLBACK with 422 VALIDATION_FAILED (foreign/rebound/unfinished attachment).
UPDATE attachments SET message_id = $message_id
WHERE id = ANY($attachment_ids) AND uploader_id = $sender_id
  AND message_id IS NULL;

-- (5) Outbox row — the ONLY trigger for WS fan-out and push (§5.4)
INSERT INTO outbox_events (topic, chat_id, payload)
VALUES ('message.new', $chat_id, $full_message_json);

COMMIT;
```

Response: `201` with the full Message (including `seq`). Server-side budget for
steps 1–5: p95 < 50 ms (part of the NFR-2 500 ms end-to-end budget).

### 5.3 Idempotency & ordering guarantees

- **Idempotency**: a retry with the same `client_msg_id` hits the unique index
  `uq_messages_chat_client (chat_id, client_msg_id)` → the tx aborts with SQLSTATE 23505
  → handler rolls back, `SELECT`s the existing row, and returns **200** (not 201) with
  the original message. The client can never create a duplicate by retrying.
- **Gapless monotonic seq**: the `UPDATE chats` row lock is held to commit/abort. A
  concurrent sender blocks on step (2) until the first tx finishes; on abort the bump
  rolls back and the next tx reuses the number. Therefore: seq starts at 1, has no gaps,
  and **seq order == commit order** (foundation §4.2.2).
- **Fan-out ordering**: outbox dispatch is post-commit and per-chat events are published
  in `outbox_events.id` (BIGSERIAL) order; Socket.IO preserves per-connection ordering.
  Clients still sort by `seq` and never trust arrival order (F-MSG-3).

### 5.4 Outbox pattern

Table `outbox_events(id BIGSERIAL, topic, chat_id NULL, user_id NULL, payload JSONB,
created_at, published_at NULL)`. `chat_id` targets room `chat:{chat_id}`; `user_id`
targets room `user:{user_id}` (own-session events: `chat.draft_updated`,
`contact.added`, `session.revoked`, …). Exactly one of the two is set.

- **Fast path**: an after-commit hook in `TxHost` hands fresh event ids to the in-process
  dispatcher, which loads the rows, emits via `RealtimeEmitter` (Redis adapter — works
  identically from api and worker processes), enqueues `push:dispatch` for
  notification-worthy topics, then sets `published_at`.
- **Sweeper (crash backstop)**: every 500 ms each process runs
  `SELECT … WHERE published_at IS NULL AND created_at < now() - interval '2 seconds'
  ORDER BY id LIMIT 100 FOR UPDATE SKIP LOCKED` and dispatches. Delivery is therefore
  **at-least-once**; all client handlers are idempotent upserts keyed by entity id
  (and `seq` for messages).
- **Retention**: the outbox is only a **crash-safe fan-out backstop** — it is *not* a
  per-client replay log (recovery is state-based, §7; 09 §1/§8.1). Published rows need
  only outlive the sweeper window, so retention can drop to ~**24 h**; a nightly
  `maintenance:prune_outbox` job deletes older rows.
- Ephemeral signals (`chat.typing`, `user.presence_changed`) bypass the outbox entirely
  (never persisted, §10).

### 5.5 Sequence diagram — send + fan-out

```mermaid
sequenceDiagram
    autonumber
    participant C as Sender client
    participant API as MsgModule (REST)
    participant PG as PostgreSQL
    participant OB as Outbox dispatcher
    participant RE as Redis (Socket.IO adapter)
    participant GW as RealtimeGateway
    participant R as Recipients room chat:{id}
    participant Q as BullMQ push queue

    C->>API: POST /chats/{id}/messages (client_msg_id)
    API->>PG: BEGIN#59; access check
    API->>PG: UPDATE chats SET last_seq=last_seq+1 ... RETURNING seq
    API->>PG: INSERT messages (seq, client_msg_id) + outbox_events('message.new')
    API->>PG: COMMIT
    API-->>C: 201 Message {id, seq}
    PG--)OB: after-commit hook (sweeper as backstop, 500 ms)
    OB->>RE: emit message.new to room chat:{id}
    OB->>Q: enqueue push.dispatch(message_id)
    OB->>PG: mark published_at
    RE--)GW: adapter delivery
    GW--)R: message.new (full Message, seq) incl. sender's other sessions
```

Edits, deletes, reactions, pins reuse the pattern with topics `message.edited`,
`message.deleted`, `message.reactions_updated`, `message.pinned` / `message.unpinned`;
their transactions are single-row updates plus the outbox insert (no seq bump — seq is
assigned exactly once at creation; scheduled messages get theirs at publish time,
foundation §4.2.6).

---

## 6. Realtime Gateway Design

### 6.1 Topology, rooms, auth

- Socket.IO 4, **default namespace**, path `/ws`, WSS terminated by Caddy. Transports:
  `websocket` preferred, polling fallback enabled. `@socket.io/redis-adapter` so worker
  processes can emit and the api role can scale to 2 processes without code change.
- **Handshake auth middleware**: verifies the access JWT from `handshake.auth.token`
  (ES256, 15 min TTL; key selected by the `kid` header per docs/11-security.md §3.5),
  checks the session against the Redis revocation set
  `revoked_sessions` (populated on logout/revoke, entries expire with token TTL), and
  attaches `{user_id, session_id}` to the socket. Failure → `connect_error` with a
  problem-shaped `err.data` (`UNAUTHORIZED` / `SESSION_REVOKED`). Expired-token
  reconnects are normal: the client refreshes via REST and reconnects.
- **One connection per session** (foundation §6.5): on connect,
  `SET ws:session:{session_id} = socket.id`; an existing different socket is force-
  disconnected. Max 10 sessions/user ⇒ ≤ 10 sockets/user.
- **Rooms**: on connect the socket joins `user:{user_id}` plus `chat:{chat_id}` for every
  active membership (ids from Redis set `user:chats:{user_id}`, warmed from Postgres on
  miss, invalidated on membership change). Membership changes move live sockets with
  `io.in('user:'+uid).socketsJoin/​socketsLeave('chat:'+cid)` — done by the outbox
  dispatcher when handling `chat.member_added` / `chat.member_removed`.

### 6.2 Timeouts, heartbeats, server options

| Parameter | Value | Rationale |
|---|---|---|
| `pingInterval` / `pingTimeout` | 25 s / 20 s | dead connection detected ≤ 45 s; drives presence (§10) |
| `connectTimeout` | 45 s | Socket.IO default |
| `maxHttpBufferSize` | 64 KiB | C→S events are tiny JSON; oversize ⇒ disconnect (09 §2.1) |
| `perMessageDeflate` | on, threshold 1 KiB | CPU is cheap at ~100 sockets |
| Client reconnect backoff | 1 s → 30 s, factor 2, jitter ±50% (fast-path bypass per 09 §3.3) | recovery within NFR-3 (matches 09 `reconnectionDelay` 1000 / `reconnectionDelayMax` 30000) |
| Client→server ack timeout | 10 s | then treat as failed, retry per §9 rules |

### 6.3 Ack semantics

- **Client→server** events (`chat.typing`, `chat.read`, `sync.request`) always use
  Socket.IO acks: `{ok: true, ...}` or an RFC 9457-shaped error object (§16.3). No
  server-side retry; the client owns retries.
- **Server→client** events are fire-and-forget — reliability comes from `seq` + the sync
  protocol (§7), never from WS delivery guarantees.

### 6.4 Backpressure

Every 5 s the gateway scans sockets (watermarks are normative in 09 §9):

- **Soft watermark** — > **256** queued events or > **512 KiB** buffered → drop class B
  events (`chat.typing`, `user.presence_changed`, already `volatile`) and coalesce
  repeated per-entity updates; reliable events keep buffering.
- **Hard watermark** — > **1 024** queued events or > **2 MiB** buffered or nothing
  flushed for 30 s → emit `error {code: SLOW_CONSUMER, disconnect_code: 4013}` then force
  `socket.disconnect(true)`. The client reconnects and runs sync (§7), which is cheaper
  and more correct than an unbounded queue.

Payload discipline keeps events small: media rides as attachment metadata + ids (bytes go
via MinIO presigned URLs, §12); the largest event is `message.new` with a 10-item album,
~8 KiB.

---

## 7. Sync Protocol

Client persistent state (Dexie, §8): the per-chat **`last_seq`** actually stored locally
plus the newest cached rows for non-message entities. These determine what the client is
missing. Recovery is **state-based**, not an event-replay log: message gaps are closed per
chat via `sync.request`/`sync.batch` (bounded WS backfill) and REST paging; non-message
state (renames, membership, folders, drafts, reactions on old messages) is recovered by
REST re-snapshot. Doc 09 (`docs/09-api-realtime.md`) owns these WS payloads and flows;
this section mirrors 09 §4/§6.3/§7.2. The server keeps **no per-client event replay
queue** (09 §1, §8.1).

### 7.1 On connect: `sync.state` (server-initiated)

Per foundation §6.3, on every (re)connect the server emits `sync.state`:

```json
{
  "chats": [{"chat_id": "…", "last_seq": 812, "unread_count": 4, "unread_mentions": 1}],
  "presence": [{"user_id": "…", "online": true, "last_seen_at": null}],
  "ts": "2026-07-03T12:34:56.789Z"
}
```

Built from `chats.last_seq` + `UnreadService` (§11) + presence snapshot (§10); one query
per source, ≤ a few hundred chats — well under the NFR-3 budget.

### 7.2 Message gap recovery (per chat: WS backfill then REST)

```text
for each s in sync.state.chats:
  local = max contiguous seq cached in Dexie for s.chat_id   # 0 if chat unknown
  gap   = s.last_seq - local
  if gap == 0: continue
  collect {chat_id: s.chat_id, have_seq: local} into the sync.request batch
send sync.request {chats:[{chat_id, have_seq}, …]}  → one sync.batch reply (09 §7.2)
for each chat in sync.batch.chats:
  upsert chat.messages by (chat_id, seq)               # ≤50/chat, ≤200 total
  if chat.full_refetch:                                # gap > 50 or access lost
      page GET /chats/{id}/messages?after_seq={local}&limit=100 until caught up
      (or, for unknown/very stale chats, GET /chats/{id}/messages?limit=50 and
       mark "truncated"; older history loads via normal pagination on scroll)
  else if chat.has_more:                               # batch truncated mid-chat
      continue that chat via GET /chats/{id}/messages?after_seq={…}&limit=100
adopt unread_count / unread_mentions from sync.state as authoritative
```

Inline WS backfill returns up to **50 messages per chat** (≤200 total per batch);
`full_refetch`/`has_more` flags hand anything larger to REST `after_seq` paging (100/page),
which is strictly cheaper than replaying history. Deletes/edits inside a backfilled range
are safe because both paths return current rows (tombstones, current reaction/pin state
included).

### 7.3 `sync.request` / `sync.batch` (client-initiated, C→S with ack)

`sync.request` requests **inline message backfill** for gapped chats (09 §6.3). After
processing `sync.state`, the client sends the batch assembled in §7.2:

```json
// C→S  sync.request
{"chats": [{"chat_id": "…", "have_seq": 1030},
           {"chat_id": "…", "have_seq": 0}]}
```

The ack is `{ok: true}`, immediately followed by one S→C `sync.batch` event (09 §7.2):

```json
// S→C  sync.batch
{"chats": [{"chat_id": "…", "messages": [ …Message… ],
            "latest_seq": 1042, "has_more": true,  "full_refetch": false},
           {"chat_id": "…", "messages": [],
            "latest_seq": 9210, "has_more": false, "full_refetch": true}],
 "ts": "2026-07-03T12:34:56.789Z"}
```

- Messages ascend by `seq`; caps **≤50/chat, ≤200 total**. `full_refetch: true` (gap > 50
  or access lost) → client pages via REST `after_seq`; `has_more: true` (batch truncated
  mid-chat) → continue via the same REST call (§7.2).
- **Non-message state** (renames, membership, folders, drafts, reactions on old messages)
  is *not* replayed from an event log. It is recovered by REST re-snapshot on reconnect —
  and additionally, when the client was offline > 60 s, by refreshing the chat list,
  folders, and notification settings via REST (`GET /chats`, `/folders`, `/settings`,
  `/contacts`, drafts) per 09 §8.3. The `sync.state` digest already carries authoritative
  per-chat `last_seq`/unread.
- `sync.batch` Message payloads are the same shape as live WS events; client handlers are
  shared and idempotent (upsert by `(chat_id, seq)`).

Total budget: reconnect + `sync.state` + `sync.request`→`sync.batch` + REST backfill
**< 5 s p95** (NFR-3).

### 7.4 Sequence diagram — reconnect & gap recovery

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant GW as Gateway (WS)
    participant API as REST API
    participant DX as Dexie cache

    C->>GW: connect (auth.token = access JWT)
    GW-->>C: sync.state (per-chat last_seq, unread, presence)
    C->>DX: diff server last_seq vs local max seq per chat
    C->>GW: sync.request {chats:[{chat_id, have_seq}]} with ack
    GW-->>C: ack {ok} then sync.batch {chats:[{messages, has_more, full_refetch}]}
    C->>DX: upsert batch messages by (chat_id, seq)  (≤50/chat, ≤200 total)
    alt full_refetch or has_more per chat
        loop pages of 100
            C->>API: GET /chats/{id}/messages?after_seq=N&limit=100
            API-->>C: items + next_cursor
            C->>DX: upsert messages by (chat_id, seq)
        end
    end
    opt offline > 60 s
        C->>API: GET /chats, /folders, /settings, drafts (REST re-snapshot, 09 §8.3)
        API-->>C: current non-message state
        C->>DX: apply re-snapshot
    end
    Note over C: also flush send outbox (§9) after sync completes
```

---

## 8. Client Data Layer: Dexie Schema

Dexie 4 database `pigeon` (IndexedDB). Version 1 (P0); schema evolves via
`db.version(n).upgrade()` — additive only, destructive changes rebuild the store
(cache, not source of truth). Table definitions (Dexie index syntax; first entry = PK):

```ts
db.version(1).stores({
  kv:           'key',                 // me, theme, settings snapshot
  users:        'id, username',
  chats:        'id, type, last_message_at, pinned_at',
  chat_members: '[chat_id+user_id], chat_id',
  messages:     'id, [chat_id+seq], [chat_id+created_at], client_msg_id',
  attachments:  'id, message_id',
  read_markers: 'chat_id',             // own last_read_seq per chat
  drafts:       'chat_id',
  send_outbox:  '++queue_id, client_msg_id, chat_id, state, next_attempt_at',
  pending_ops:  '++op_id, kind, next_attempt_at'
});
```

- **`messages`**: PK is server `id` (UUIDv7); compound index `[chat_id+seq]` drives all
  rendering/range queries; reactions summary and own-hide flag are denormalized onto the
  row. Rows with `deleted_at` render as tombstones (or are skipped) but are kept — seq
  continuity is what gap detection relies on.
- **`send_outbox`**: pending message sends (§9). Full render payload is stored so pending
  bubbles survive reload; `state ∈ pending | queued | inflight | failed | rejected`.
- **`pending_ops`**: queued non-message writes made while offline — `chat.read` markers,
  reactions, draft saves — replayed FIFO after reconnect (all idempotent PUTs).
- **Eviction** (F-SET-6): LRU per chat, keep newest **1,000 messages + all pinned**;
  media blobs live in the service-worker Cache Storage (LRU, 500 MiB default), never in
  IndexedDB.
- On logout / `session.revoked`: `db.delete()` wipes everything.

---

## 9. Optimistic Send Algorithm

Stable UI identity = `client_msg_id` (React list key), so the pending→confirmed swap
never remounts the bubble.

```text
send(chat_id, input):
  cmid = uuidv7()
  send_outbox.add({client_msg_id: cmid, chat_id, payload, state:'pending',
                   attempts:0, created_at: now()})
  render bubble immediately (clock icon), sorted after last confirmed seq
  attempt(cmid)

attempt(cmid):
  if !navigator.onLine or WS down: state='queued'; return   # flushed on reconnect (§7.4)
  state='inflight'
  resp = POST /chats/{chat_id}/messages {client_msg_id: cmid, ...payload}
  on 201/200:                       # 200 = server dedupe returned the original
      messages.put(resp); send_outbox.delete(cmid)          # key swap, no flicker
  on 401: refresh access token (single-flight) → retry immediately
  on retryable (network error, 5xx, 429 honoring Retry-After):
      attempts += 1
      delay = min(1s * 2^attempts, 60s) * uniform(0.8, 1.2)
      attempts > 5 ? state='failed'  # manual "tap to retry", same cmid
                   : schedule attempt at now()+delay
  on other 4xx (403 CHAT_ACCESS_DENIED, 422 …):
      state='rejected'; surface problem.detail; never auto-retry

on ws message.new(msg):
  if msg.client_msg_id matches a send_outbox row:   # ack raced ahead of REST response
      messages.put(msg); send_outbox.delete(row)    # later REST 200 is an idempotent upsert
  else: messages.put(msg); update chat preview + unread
```

Dedupe is guaranteed end-to-end: retries reuse `cmid`; the server's unique index (§5.3)
makes duplicates impossible; the WS handler treats a matching `client_msg_id` as the ack.
Pending messages from a dead session remain in `send_outbox` and flush on next launch
(after sync, so replies still target valid messages).

---

## 10. Presence & Typing

### 10.1 Presence (F-USER-5, F-USER-6)

- Redis key **`presence:{user_id}`**, value = ISO timestamp, **`EX 60`**, refreshed every
  **30 s** by a gateway interval for each user with ≥ 1 connected socket. Online :=
  key exists. Crash-safety: no explicit cleanup needed — TTL expiry is the ground truth.
- On last socket disconnect: `DEL presence:{user_id}`, write `users.last_seen_at`
  (debounced 30 s to avoid write storms on flappy connections).
- Fan-out `user.presence_changed {user_id, online, last_seen_at}`: throttled to
  **≥ 30 s per user** via `SET presence:throttle:{user_id} NX EX 30` (foundation §6.3).
  Recipients: users sharing ≥ 1 chat plus users having the subject in contacts, minus
  blocks (`BlockService`) and privacy settings (F-SET-5, P1) — at ≤ 30 instance users the
  watcher computation is a trivial in-memory set. Emitted `volatile` to `user:{id}` rooms.
- Snapshot for the chat-list UI ships inside `sync.state` (§7.1).

### 10.2 Typing (F-MSG-15)

- Client sends `chat.typing {chat_id, is_typing: true}` over WS at most **once per 4 s**
  per chat while composing (matches the foundation rate limit: 1 per 4 s, excess
  **silently dropped** server-side via `SET NX EX 4`); sends `is_typing: false` on
  send/clear.
- Server validates membership, then
  `socket.to('chat:'+chat_id).volatile.emit('chat.typing', {chat_id, user_id, is_typing, ts})`
  — room-only fan-out, sender excluded, **never persisted, never in outbox**.
- Receivers show "X is typing…" and auto-expire it after **6 s** without a refresh;
  `message.new` from the same user clears it immediately.

---

## 11. Read Receipts & Unread Counts

### 11.1 Read marker write path (F-MSG-11)

- Client tracks the max fully-visible `seq` per open chat and flushes over WS
  `chat.read {chat_id, last_read_seq}` at most **1/s per chat** (trailing edge), and
  immediately on chat close/blur. Offline: queued in `pending_ops` (idempotent).
- Server upsert is monotonic — regressions are impossible regardless of arrival order:

```sql
INSERT INTO read_markers (user_id, chat_id, last_read_seq)
VALUES ($me, $chat_id, $seq)
ON CONFLICT (user_id, chat_id)
DO UPDATE SET last_read_seq = GREATEST(read_markers.last_read_seq, EXCLUDED.last_read_seq);
```

- Fan-out coalescing: server emits `chat.read {chat_id, user_id, last_read_seq}` to the
  chat room at most **1/s per (user, chat)** (Redis `SET NX EX 1` gate; the final value
  wins because markers are monotonic). The reader's own sessions always get it
  immediately (badge sync).

### 11.2 Unread computation (F-CHAT-3)

Definition (foundation §4.2.7): visible messages with `seq > last_read_seq`. Visibility
predicate for user *u* in chat *c*:

```
seq > max(last_read_seq(u,c), cleared_up_to_seq(u,c))
AND deleted_at IS NULL AND sender_id <> u
AND NOT hidden(u, message)              -- message_hides anti-join
```

Maintained incrementally in Redis, reconciled from Postgres on miss:

```text
on message.new committed (chat c, seq s, sender snd, mention_user_ids M):
  for each active member m of c, m != snd:
      INCR unread:{m}:{c}                       # EXPIRE 7d, sliding
      if m in M or (reply target's sender == m): INCR unread_mentions:{m}:{c}

on chat.read (user u, chat c, last_read_seq L):
  upsert read marker (monotonic, §11.1)
  SET unread:{u}:{c} = exact recount from Postgres   # cheap: one indexed COUNT
  recompute unread_mentions the same way (mention_user_ids @> array[u], GIN index)

on cache miss (sync.state build, Redis restart):
  recount both from Postgres; SETEX 7d
```

Exact recount on every read event (instead of decrement gymnastics) keeps counters
self-healing; at friend-group volume the `COUNT(*)` over `(chat_id, seq)` is microseconds.
`message.deleted` and `chat.cleared` simply invalidate (`DEL`) affected counters — next
read recounts. The PWA app badge total (F-NOTIF-6) is the client-side sum over unmuted
chats.

---

## 12. Media Pipeline

### 12.1 Upload (F-MEDIA-5: 8 MiB chunks, resumable)

1. `POST /api/v1/media/uploads` `{file_name, mime_type, size, kind}` → validates
   size ≤ 2 GiB (`FILE_TOO_LARGE`), kind/mime plausibility, rate limit 30 files/10 min →
   creates `attachments` row (`state='uploading'`, `message_id NULL`, key
   `orig/{attachment_id}`) + MinIO `CreateMultipartUpload` → returns
   `{attachment_id, part_size: 8388608, part_urls: [...first 8 presigned PUT URLs]}`.
2. Client PUTs parts **directly to MinIO** (≤ 4 concurrent parts, ≤ 3 concurrent files),
   collecting ETags; more part URLs via `GET /media/uploads/{id}/parts?from=n`. Resume =
   re-request URLs for missing parts (client keeps part map in Dexie `pending_ops`).
   Presigned PUT TTL 3600 s.
3. `POST /media/uploads/{id}/complete {parts: [{part_number, etag}, …]}` → server calls
   `CompleteMultipartUpload`, then **mime-sniffs** the first 4,100 bytes from MinIO
   (`file-type` magic bytes; declared type mismatch → `415 UNSUPPORTED_MEDIA_TYPE` and
   object deleted; sniffed type becomes canonical `content_type`) → `state='processing'`,
   enqueue BullMQ **`media:process`** → `202 {attachment}`.
4. The attachment is **immediately usable** in a message send (state `processing`);
   clients render the local preview/blurhash meanwhile.

### 12.2 Processing worker (`media:process`, worker role)

Steps per kind (sharp 0.33 / ffmpeg 6; concurrency 2 jobs; job timeout 15 min;
3 attempts, backoff 30 s → 5 min):

| Output | Applies to | Spec |
|---|---|---|
| `thumb` | photo, video, video_note, gif, sticker | 320 px longest side, WebP q75 |
| `medium` | photo | 800 px, WebP q80 |
| `full` | photo | ≤ 2,560 px, WebP q82 (the compressed photo per foundation §6.5) |
| `poster` | video, video_note, gif | frame at 10% duration, JPEG 800 px |
| `playback` | video | H.264 High@4.1 ≤ 1080p + AAC 128k, `-movflags +faststart` MP4; skipped if source already compliant |
| `voice` | voice (P1) | Opus OGG 48 kHz mono 32 kbps + waveform: 100 RMS buckets, uint8, base64 on the attachment |
| `blurhash` | photo, video (poster), story | 4×3 components from 32 px thumb (F-MEDIA-6) |

- **EXIF/metadata strip**: sharp re-encode drops all metadata; orientation preserved via
  `.rotate()` before strip. GPS never reaches storage for compressed photos. "Send as
  file" (F-MEDIA-1) stores original bytes verbatim — documented as metadata-preserving.
- **AV-scan hook (stub)**: if `AV_SCAN_CMD` is set (e.g. `clamdscan --fd-pass`), it runs
  before variant generation. Exit 0 → clean; exit 1 → `state='blocked'`, unusable +
  AuditLog entry; other/timeout → per `AV_FAIL_MODE` (`open` default at our trust model:
  proceed with `scan_status='skipped'` + warning log; `closed`: fail the job).
- Variants stored at `var/{attachment_id}/{name}.{ext}`; on success `state='ready'`,
  variant metadata written to the attachments row. If the attachment is already bound to
  a message, the worker writes an outbox `message.edited` with the refreshed Message so
  clients swap blurhash → real thumbnail live.
- **Downloads**: `GET /api/v1/media/{attachment_id}/{variant}` → `ChatAccessService`
  check on the bound message's chat → `302` to a presigned MinIO GET URL (TTL 600 s),
  `Content-Disposition: attachment` for `kind='file'`. The service worker caches media
  responses (CacheFirst, keyed by `attachment_id/variant`).

### 12.3 Sequence diagram — upload, process, send

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant API as MediaModule (REST)
    participant S3 as MinIO
    participant Q as BullMQ media queue
    participant W as Media worker (sharp/ffmpeg)
    participant OB as Outbox/Gateway

    C->>API: POST /media/uploads {name, mime, size}
    API->>S3: CreateMultipartUpload
    API-->>C: 201 {attachment_id, part_size 8 MiB, presigned part URLs}
    loop parts (max 4 concurrent)
        C->>S3: PUT part n (presigned)
        S3-->>C: ETag n
    end
    C->>API: POST /media/uploads/{id}/complete {parts}
    API->>S3: CompleteMultipartUpload + sniff first 4100 bytes
    API->>Q: enqueue media.process(attachment_id)
    API-->>C: 202 attachment {state: processing}
    C->>API: POST /chats/{id}/messages {attachment_ids:[id]}  (send does not wait)
    API-->>C: 201 Message {seq}
    Q->>W: media.process
    W->>S3: get original, put thumb/medium/full/poster/playback + blurhash
    W->>OB: outbox message.edited (attachment now ready)
    OB--)C: message.edited (thumbnails replace blurhash)
```

### 12.4 Link previews (F-MSG-14)

On send, url entities enqueue `preview:fetch` (cache hit in `link_previews` by
`sha256(url)` skips the fetch; TTL 7 days). Worker: http(s) only, **SSRF guard** (resolve
DNS, reject private/link-local/loopback ranges), 5 s timeout, ≤ 1 MiB body, parse Open
Graph/`<title>`; store; emit outbox `message.edited` with the preview attached.

---

## 13. Web Push Notifications

### 13.1 Plumbing

- Service worker (`apps/web/src/sw`) subscribes via `PushManager` with the
  `VAPID_PUBLIC_KEY`; subscription posted to `POST /api/v1/push-subscriptions`
  `{endpoint, keys: {p256dh, auth}}`, stored per **Session** (PushSubscription entity).
  Revoking a session deletes its subscription.
- Delivery: `push:dispatch` BullMQ jobs (enqueued by the outbox dispatcher, §5.4);
  `WebPushSender` uses the `web-push` lib, `aes128gcm` encryption, `TTL: 86400`,
  `Urgency: high` for messages / `normal` for everything else, `Topic:
  b64(chat_id)[:32]` so queued pushes for one chat **collapse** at the push service.
  `404`/`410` responses delete the subscription. Payload ≤ 3 KiB (body truncated to
  200 chars). Enqueue-to-dispatch target: < 5 s (foundation §7 supporting target).

Payload (decrypted):

```json
{
  "type": "message",
  "chat_id": "…", "message_id": "…", "seq": 813,
  "title": "Design crew",
  "body": "dana: lunch at @you's?",
  "tag": "chat:{chat_id}",
  "silent": false, "preview_hidden": false
}
```

SW behavior: `showNotification(title, {body, tag, renotify: false, data})` — `tag`
collapses per chat client-side too; `notificationclick` focuses/opens `/#/chat/{chat_id}`;
if a **visible** client is already focused on that chat (`clients.matchAll`), the SW
suppresses the OS notification (in-app toast covers it, F-NOTIF-2). Badging API updates
the PWA badge (F-NOTIF-6).

### 13.2 Settings evaluation order (`NotificationRouter`, per recipient)

Evaluated top-down; first hit decides. NotificationSetting rows: `chat_id NULL` = global
scope, else per-chat override (foundation entity 30).

| # | Rule | Outcome |
|---|---|---|
| 1 | recipient == sender | skip (own other sessions get WS only) |
| 2 | recipient blocked the sender | skip |
| 3 | message `silent = true` (F-MSG-20) | skip push, deliver WS only (F-NOTIF-7) |
| 4 | message mentions/replies-to recipient AND global `mentions_bypass_mute = true` (default true) | **send** (bypasses 5–6) |
| 5 | per-chat setting: `muted_until` in future (1h/8h/forever, F-CHAT-6) | skip |
| 6 | global toggle for chat type (`private` / `group` / `channel`, F-NOTIF-3) off | skip |
| 7 | recipient session has a live WS socket | skip push **for that session** (in-app path); push only sessions without a socket |
| 8 | otherwise | send to each remaining subscribed session |

Preview privacy (F-NOTIF-4): if `hide_previews = true`, title → "Pigeon", body → "New
message", `preview_hidden: true` (SW renders generic text).

---

## 14. Search Design

Postgres-only (deviation D11).

- **Messages FTS**: `messages.search_tsv tsvector GENERATED ALWAYS AS
  (to_tsvector('simple', coalesce(text, ''))) STORED` — `simple` config: a mixed-language
  friend group gets no stemming surprises; queries via
  `websearch_to_tsquery('simple', $q)` (supports quoted phrases, `-negation`). Index:
  `GIN (search_tsv) WHERE deleted_at IS NULL`. Captions are `messages.text` on media
  messages, so they are covered automatically.
- **Users** (F-USER-7, F-SRCH-2): `pg_trgm` GIN (`gin_trgm_ops`) on `users.username` and
  `users.display_name`; exact/prefix `LIKE 'q%'` first, then `similarity() > 0.3` ranked
  by similarity. Chat titles same approach.
- **Permission filtering is in the SQL, never post-hoc** — results can't leak (F-SRCH-1/3):

```sql
SELECT m.id, m.chat_id, m.seq, m.created_at,
       ts_rank_cd(m.search_tsv, q) AS rank
FROM messages m
JOIN chat_members cm ON cm.chat_id = m.chat_id
                    AND cm.user_id = $me AND cm.left_at IS NULL
CROSS JOIN websearch_to_tsquery('simple', $query) q
WHERE m.search_tsv @@ q
  AND m.deleted_at IS NULL
  AND m.seq > COALESCE(cm.cleared_up_to_seq, 0)
  AND NOT EXISTS (SELECT 1 FROM message_hides h
                  WHERE h.message_id = m.id AND h.user_id = $me)
  AND ($chat_id IS NULL OR m.chat_id = $chat_id)   -- in-chat vs global
ORDER BY rank DESC, m.created_at DESC, m.id DESC
LIMIT 20;
```

- **Ranking**: `ts_rank_cd` primary, recency tiebreak. Cursor = opaque base64 of
  `(rank, created_at, id)` (keyset on the ORDER BY tuple). Global search (F-SRCH-3, P1)
  merges three sections client-side: users, chats, messages. Filters (F-SRCH-4) add
  `m.type = ANY(...)` / `m.sender_id = $x` predicates. Query length ≤ 256 chars; rate
  limit 30/min (§15).
- Scale check: 30 users × years of chat ≈ low millions of rows; GIN FTS handles this in
  single-digit ms — no external search engine, per D11.

---

## 15. Rate Limiting

**Redis sliding window** (foundation §6.6), two-bucket approximation executed as one
atomic Lua script (1 RTT, O(1) memory per key):

```text
allow(key, limit, window_ms):
  w      = floor(now_ms / window_ms)
  cur    = INCR rl:{key}:{w}          ; PEXPIRE 2*window_ms on first hit
  prev   = GET  rl:{key}:{w-1} or 0
  frac   = 1 - (now_ms mod window_ms) / window_ms
  if cur + prev*frac > limit: DECR rl:{key}:{w}; deny(retry_after)
  else: allow
```

Enforced by a NestJS guard (REST) and per-event checks (WS). Deny → `429`,
`Retry-After` (seconds, ceil), code `RATE_LIMITED` — except typing, which is silently
dropped. Limits are the canonical foundation §6.6 values:

| Class | Key scope | Limit (window) | Applies to |
|---|---|---|---|
| `rest.global` | session | 300 / 60 s **and** burst 50 / 10 s (both windows must pass) | all `/api/v1/*` |
| `msg.send` | user+chat; user | 20 / 60 s per chat; 60 / 60 s global (forwarded batch counts as N messages) | `POST …/messages`, forwards |
| `media.upload` | user | 30 files / 10 min | `POST /media/uploads` |
| `auth.login` | account; IP | 5 fails / 15 min → 15 min lockout; 20 / 60 min per IP | `POST /auth/login` |
| `auth.register` | IP | 5 / 60 min | `POST /auth/register` |
| `auth.reset` | account | 3 / 60 min | password reset emails |
| `reaction.set` | user | 30 / 60 s | `PUT …/reactions` |
| `typing` | user+chat | 1 / 4 s (silent drop) | WS `chat.typing` |
| `search` | user | 30 / 60 s | `GET /search*` |
| `ws.connect` | IP | 10 / 60 s | handshake |
| `bot.api` (P2) | bot; bot+chat | 30 / 1 s; 20 msg / 60 s per chat | `/bot/<token>/*` |

Login lockout state: `SET lockout:{account} EX 900` after the 5th failure; checked before
credential verification (constant-time response either way).

---

## 16. Error Model

### 16.1 REST: RFC 9457 `application/problem+json`

```json
{
  "type": "https://pigeon.example/errors/slow-mode-active",
  "title": "Slow mode is active",
  "status": 429,
  "detail": "You can send the next message in 23 seconds.",
  "instance": "/api/v1/chats/0197…/messages",
  "code": "SLOW_MODE_ACTIVE",
  "errors": []
}
```

`errors[]` (only on `VALIDATION_FAILED`): `[{"field": "text", "message": "…"}]`.

### 16.2 Canonical code → status mapping (implementation default; doc 08 owns final)

| `code` | HTTP | `code` | HTTP |
|---|---|---|---|
| `VALIDATION_FAILED` | 422 | `CHAT_ACCESS_DENIED` | 403 |
| `UNAUTHORIZED` | 401 | `MEMBER_LIMIT_REACHED` | 409 |
| `INVALID_CREDENTIALS` | 401 | `SLOW_MODE_ACTIVE` | 429 |
| `TOTP_REQUIRED` | 401 | `EDIT_WINDOW_EXPIRED` | 403 |
| `TOTP_INVALID` | 401 | `DELETE_WINDOW_EXPIRED` | 403 |
| `SESSION_REVOKED` | 401 | `FILE_TOO_LARGE` | 413 |
| `FORBIDDEN` | 403 | `UNSUPPORTED_MEDIA_TYPE` | 415 |
| `NOT_FOUND` | 404 | `USER_BLOCKED` | 403 |
| `CONFLICT` | 409 | `ACCOUNT_SUSPENDED` | 403 |
| `RATE_LIMITED` | 429 | `INVITE_INVALID` | 422 |

The enum lives in `packages/shared-types` (`ErrorCode`); doc 08 may extend, never rename.
Unhandled exceptions → 500 with `type: …/errors/internal`, no stack traces in responses
(full detail in Loki logs with a `trace_id` echoed as the `instance` fragment).

### 16.3 WS errors

- **Handshake failures**: `connect_error` with `err.data` = problem object
  (`UNAUTHORIZED`, `SESSION_REVOKED`, `RATE_LIMITED`). Client's response to a token-expiry
  reject: REST refresh, then reconnect.
- **C→S event errors**: returned in the **ack** as the same RFC 9457 shape (no `ok`
  field). Example: `chat.read` on a chat you left → ack `{"code": "CHAT_ACCESS_DENIED",
  "status": 403, "title": "…"}`.
- Server-initiated problems arrive as the S→C `error` event (09 §7.20; e.g.
  `SLOW_CONSUMER` 4013, `SERVER_SHUTDOWN` 4100) that precedes any Pigeon-initiated
  disconnect, or as domain events (`session.revoked` → client must disconnect and log
  out).

---

## 17. Configuration & Secrets

All config via environment (12-factor), zod-validated at boot in `ConfigModule` —
missing/invalid values crash the process immediately. Secrets marked ✔ live in the VPS
`.env` (mode 600) referenced by Compose; never in the image or repo (doc 13 owns
provisioning; doc 11 owns rotation policy).

| Env var | Example / default | Secret | Purpose |
|---|---|---|---|
| `NODE_ENV` | `production` | | mode |
| `PIGEON_ROLE` | `api` \| `worker` \| `all` | | process role (§2) |
| `PORT` | `3000` | | HTTP + WS listen port (behind Caddy) |
| `PUBLIC_ORIGIN` | `https://pigeon.example` | | CORS origin, links in emails/pushes, cookie scope |
| `DATABASE_URL` | `postgres://pigeon:…@postgres:5432/pigeon` | ✔ | Postgres 16 DSN |
| `PG_POOL_SIZE` | `20` (api) / `10` (worker) | | pool per process |
| `REDIS_URL` | `redis://redis:6379/0` | ✔ | Redis 7 |
| `JWT_PRIVATE_KEY` | ES256 P-256 PEM | ✔ | access-JWT signing key (api role only; delivered via sops); public key readable by verifiers |
| `JWT_ACTIVE_KID` | e.g. `2026-04` | | `kid` header of the current signing key (90-day rotation, docs/11-security.md §3.5) |
| `JWT_ACCESS_TTL` | `900` (s) | | foundation: 15 min |
| `REFRESH_TOKEN_TTL` | `2592000` (s) | | foundation: 30 d, rotating; hashes stored in `sessions` |
| `MINIO_ENDPOINT` | `http://minio:9000` | | S3 API endpoint (internal) |
| `MINIO_PUBLIC_ENDPOINT` | `https://media.pigeon.example` | | host used in presigned URLs |
| `MINIO_ACCESS_KEY` / `MINIO_SECRET_KEY` | — | ✔ | S3 credentials |
| `MEDIA_BUCKET` | `pigeon-media` | | private bucket |
| `PRESIGN_PUT_TTL` / `PRESIGN_GET_TTL` | `3600` / `600` (s) | | §12 |
| `VAPID_PUBLIC_KEY` / `VAPID_PRIVATE_KEY` | — | ✔ (private) | Web Push (§13) |
| `VAPID_SUBJECT` | `mailto:admin@pigeon.example` | | VAPID contact |
| `SMTP_URL` | `smtps://user:pass@smtp:465` | ✔ | reset + invite emails |
| `EMAIL_FROM` | `Pigeon <no-reply@pigeon.example>` | | sender |
| `LINKPREVIEW_TIMEOUT_MS` / `LINKPREVIEW_MAX_BYTES` | `5000` / `1048576` | | §12.4 |
| `AV_SCAN_CMD` / `AV_FAIL_MODE` | unset / `open` | | §12.2 AV hook stub |
| `LIVEKIT_URL` / `LIVEKIT_API_KEY` / `LIVEKIT_API_SECRET` | — (P2) | ✔ | calls |
| `METRICS_PORT` | `9091` | | prom-client, internal network only |
| `LOG_LEVEL` | `info` | | pino |

---

## 18. Key Algorithms (Pseudocode)

### 18.1 Gap recovery — see §7.2/§7.4 (normative there)

### 18.2 Unread count computation — see §11.2 (normative there)

### 18.3 Mention parsing & entity validation (F-MSG-12, F-MSG-2)

The **client composer is the source of entity ranges** (it knows cursor context); the
server never trusts them:

```text
validate_entities(text, entities):                    # offsets in UTF-16 code units
  assert len(entities) <= 100
  sort entities by (offset, -length)
  for e in entities:
      assert e.type in {bold, italic, underline, strikethrough, spoiler,
                        code, pre, link, mention, custom_emoji}
      assert 0 <= e.offset and e.offset + e.length <= utf16_len(text)
      assert no partial overlap with previously accepted ranges   # nesting allowed,
                                                                  # straddling is not
      if e.type == link: assert valid http(s) URL in e.url, len <= 2048
  mention_user_ids = []
  for e where e.type == mention:
      token = text[e.offset : e.offset + e.length]                # "@username"
      assert token matches ^@[a-z][a-z0-9_]{4,31}$   (case-folded)
      u = UserService.byUsername(token[1:])
      if u exists and not u.deleted_at:
          e.user_id = u.id; mention_user_ids += u.id
      else:
          demote e to plain text (drop entity)        # never fail the send for this
  return (entities, distinct(mention_user_ids))       # stored on messages.mention_user_ids
```

`mention_user_ids uuid[]` gets a GIN index for the unread-mention recount (§11.2);
07-erd owns whether this stays an array column or becomes a `message_mentions` join
table (Open Questions). Separately, the server scans `text` with a linkifier to find
bare URLs for link-preview jobs (§12.4) — that scan never modifies entities.

### 18.4 Scheduled message publish (F-MSG-19)

```text
create: message row with scheduled_at set, seq NULL, visible only to author (§4.2.6)
        + BullMQ delayed job maintenance:publish_scheduled(message_id, delay = scheduled_at - now)
publish (worker): tx { re-check chat membership & permissions (may have changed);
                       run §5.2 steps 2..5 assigning seq now; clear scheduled_at }
        on permission loss: mark failed, notify author via user:{id} event
sweeper: every 60 s, publish any scheduled_at <= now() with no live job (crash backstop)
```

### 18.5 Auto-delete & story expiry (F-CHAT-12, F-STORY-1 — P1/P2 seams)

`maintenance` repeatable job every 60 s: batch-tombstone expired messages
(`deleted_at = now()`, content nulled — seq numbering intact per §4.2.4) and emit
batched outbox `message.deleted {chat_id, message_ids[], for_everyone: true}`; stories
past `expires_at` likewise (`story.deleted`).

---

## 19. Open Questions

1. **`sync.request` event** (§7.3) is not in the foundation §6.3 canonical WS event list
   (only server-initiated `sync.state` is). Doc 09 §6.3 has since ratified it as a C→S
   event (`{chats:[{chat_id, have_seq}]}` → `sync.batch`); this TSD now mirrors that
   shape. The foundation §6.3 event list should gain `sync.request`/`sync.batch` in v0.2
   for completeness.
2. **Attachment-ready fan-out reuses `message.edited`** (§12.2, §12.4). Semantically a
   dedicated `message.attachment_updated` event would be cleaner and would avoid clients
   misreading processing completion as a user edit (no `edited_at` is set, which is the
   disambiguator today). Proposal parked for doc 09.
3. **`messages.mention_user_ids uuid[]` vs a `message_mentions` join table** (§18.3):
   the array + GIN is simpler and fine at our scale; 07-erd owns the final call.
4. **`VALIDATION_FAILED` / `INVITE_INVALID` → 422** (§16.2): foundation fixes codes but
   not statuses; 400 is a defensible alternative. Doc 08 owns the final mapping and
   openapi.yaml must match.
5. **Typing throttle**: foundation fixes 1 per 4 s per chat; UX exploration suggested
   3 s might feel snappier. Kept at 4 s per foundation; a change requires a foundation
   §6.6 bump.
6. **ORM choice (Prisma 5)** (§4): foundation §5 fixes NestJS/Node/Postgres but not the
   data-access library. Prisma was ratified by 07-erd §9 (OQ-1) and is the basis of the
   13-ops deploy/runbook flow (`prisma migrate deploy`/`status`/`resolve`); hot-path SQL
   rides `$queryRaw`. This doc aligns with those two.
7. **Presence privacy before P1**: F-SET-5 (privacy settings) is P1, but presence fan-out
   (§10.1) ships in P0 honoring only blocks. Acceptable for a trusted friend group;
   flagged so docs 01/11 state it explicitly.

---

*End of TSD v0.1. Changes to write-path semantics (§5), the sync protocol (§7), or the
error model (§16) require review against docs 07, 08, 09, and 12 before merge.*
