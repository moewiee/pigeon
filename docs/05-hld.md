# High Level Design (HLD)

| Field   | Value      |
|---------|------------|
| Version | 0.1        |
| Status  | Draft      |
| Date    | 2026-07-03 |
| Product | Pigeon     |

> Scope of this document: system-level architecture — context, containers, components,
> key runtime flows, data placement, realtime design, scaling posture, and cross-cutting
> concerns. Module-internal design lives in `docs/06-tsd.md`; the full schema in
> `docs/07-erd.md`; API contracts in `docs/08-api-rest.md` / `docs/09-api-realtime.md`;
> operations in `docs/13-deployment-ops.md`. All names, limits, and SLO numbers herein
> are copied from `docs/00-foundation.md` and are binding.

## Table of Contents

1. [Architecture Goals & Constraints](#1-architecture-goals--constraints)
2. [System Context](#2-system-context)
3. [Container & Component View](#3-container--component-view)
   - 3.1 [Containers (deployable units)](#31-containers-deployable-units)
   - 3.2 [Backend: NestJS modules](#32-backend-nestjs-modules)
   - 3.3 [Worker process & job queues](#33-worker-process--job-queues)
   - 3.4 [Frontend layers](#34-frontend-layers)
4. [Key Runtime Flows](#4-key-runtime-flows)
   - 4.1 [Send message → persist → fan-out → push](#41-send-message--persist--fan-out--push)
   - 4.2 [Cold start / reconnect sync (seq gap recovery)](#42-cold-start--reconnect-sync-seq-gap-recovery)
   - 4.3 [Media upload → processing → attach](#43-media-upload--processing--attach)
5. [Data Architecture](#5-data-architecture)
6. [Realtime Design](#6-realtime-design)
7. [Capacity Envelope & Scaling Story](#7-capacity-envelope--scaling-story)
8. [Cross-Cutting Concerns](#8-cross-cutting-concerns)
9. [Alternatives Considered](#9-alternatives-considered)
10. [Deployment View](#10-deployment-view)
11. [Open Questions](#11-open-questions)

---

## 1. Architecture Goals & Constraints

### 1.1 Goals

| # | Goal | Measured by |
|---|------|-------------|
| G1 | Telegram-Web-grade interactivity: optimistic send, instant chat switching, live everything | NFR-2 (send→render p95 < 500 ms), NFR-6 (initial load p75 < 2.5 s on 4G) |
| G2 | Deterministic sync: any client, after any disconnect, converges to the server state using per-chat `seq` alone | NFR-3 (reconnect + full gap recovery p95 < 5 s) |
| G3 | One box, one command: the whole system runs as a single Docker Compose stack on an 8 vCPU / 16 GB VPS | NFR-1 (99.5% monthly availability), NFR-5 (RPO 24 h / RTO 4 h) |
| G4 | Single source of truth: PostgreSQL owns all durable state; every other store is rebuildable | Restore drill in `docs/13-deployment-ops.md` |
| G5 | Boring, replaceable parts: standard HTTPS + WSS, S3 API, SQL — no custom protocols (deviation D1) | Code review; no bespoke wire formats |
| G6 | Module boundaries that survive growth: NestJS modules map 1:1 to foundation §3 module codes so the P1/P2 feature waves land without re-architecture | `docs/14-roadmap.md` milestones |
| G7 | Media never blocks the request path: uploads go direct to MinIO, processing runs in workers | NFR-4 (upload success ≥ 99%); REST writes p95 < 400 ms |

### 1.2 Constraints (binding, from foundation)

| # | Constraint | Consequence for this design |
|---|------------|------------------------------|
| C1 | ~30 users, ~100 peak concurrent WS connections, group cap 200 (D6) | Single-node fan-out; no sharding, no multi-region (D5) |
| C2 | Single VPS, 8 vCPU / 16 GB, Docker Compose | Resource budget in §7.1; no Kubernetes, no autoscaling |
| C3 | Web-only PWA (D7) | Service worker + Web Push (VAPID) are first-class components |
| C4 | No MTProto (D1); no SMS auth (D2); E2EE deferred to P3 (D3) | TLS everywhere; JWT + rotating refresh cookie; server can read messages (trusted operator) |
| C5 | Postgres FTS for search (D11) | No search cluster; `messages` carries a `tsvector` + GIN index |
| C6 | Delivery states are sent → read only (D10) | No delivery-ack machinery; ReadMarker (`last_read_seq`) is the only receipt state |
| C7 | Per-chat monotonic `seq` is the sole ordering/sync key (§4.2(2) of foundation) | `seq` assignment is transactional in Postgres, guarded by `chats.last_seq` |
| C8 | Phasing P0→P3 | P2 components (LiveKit, bots, stories) are designed-in but not deployed until their phase |

---

## 2. System Context

Actors and external systems around the Pigeon instance. Browsers speak only HTTPS and
WSS to Caddy; nothing else is exposed publicly except LiveKit's media ports in P2.

```mermaid
flowchart TB
    subgraph Clients["Users' browsers (~30 users, ≤10 sessions each, ~100 peak sockets)"]
        SPA["Pigeon SPA / PWA<br/>React 18 + Zustand + Dexie<br/>+ Service Worker"]
    end

    PUSHSVC["Browser push services<br/>(FCM / Mozilla autopush / APNs-web)"]
    SMTP["SMTP relay<br/>(password reset, F-AUTH-8)"]
    OGSITES["External websites<br/>(Open Graph fetch, F-MSG-14)"]
    TRANSL["Translation endpoint<br/>(configurable, P2, F-MSG-24)"]
    BOTEP["Bot webhook endpoints<br/>(bot owners' HTTPS servers, P2)"]

    subgraph VPS["Single VPS — 8 vCPU / 16 GB, Docker Compose"]
        CADDY["Caddy 2<br/>TLS termination, HTTP/2+3,<br/>static SPA assets, reverse proxy"]
        API["NestJS API (Node 22)<br/>REST /api/v1 + Socket.IO gateway /ws<br/>modular monolith"]
        WORKER["Worker process (Node 22)<br/>BullMQ consumers:<br/>sharp / ffmpeg / push / previews / schedules"]
        PG[("PostgreSQL 16<br/>source of truth + FTS")]
        REDIS[("Redis 7<br/>presence, pub/sub,<br/>rate limits, BullMQ")]
        MINIO[("MinIO<br/>S3-compatible media store")]
        LK["LiveKit SFU<br/>(P2, calls)"]
    end

    SPA -- "HTTPS REST + WSS Socket.IO" --> CADDY
    SPA -- "chunk PUTs / GETs via presigned URLs" --> CADDY
    CADDY -- "/api/v1, /ws" --> API
    CADDY -- "/media-store (presigned S3)" --> MINIO
    SPA -. "WebRTC (P2)" .-> LK
    API --> PG
    API --> REDIS
    API --> MINIO
    WORKER --> PG
    WORKER --> REDIS
    WORKER --> MINIO
    WORKER -- "Web Push (VAPID)" --> PUSHSVC
    PUSHSVC -- "push event" --> SPA
    API -- "reset emails" --> SMTP
    WORKER -- "OG fetch" --> OGSITES
    WORKER -. "translate (P2)" .-> TRANSL
    WORKER -. "update delivery (P2)" .-> BOTEP
    API -. "room mgmt + token mint (P2)" .-> LK
```

Notes:

- **Caddy** serves the built SPA bundle as static files (no Node SSR process) and
  reverse-proxies `/api/v1` and `/ws` to the API container and the presigned-URL media
  path to MinIO. Only ports 80/443 (and LiveKit UDP in P2) are open.
- **API and WS gateway are one process** (the NestJS modular monolith). They are drawn
  as one box deliberately; splitting them is a scaling option, not the current design (§7).
- **Worker** runs the same codebase with a worker entrypoint; it shares Nest providers
  (repositories, MinIO client) but serves no HTTP.

---

## 3. Container & Component View

### 3.1 Containers (deployable units)

| Container | Image | Exposes | Persistent volume | Phase |
|---|---|---|---|---|
| `caddy` | caddy:2 | 80, 443 (public) | TLS certs, SPA static assets | P0 |
| `api` | pigeon/app (entry `api`) | 3000 (internal) — REST + Socket.IO | — (stateless) | P0 |
| `worker` | pigeon/app (entry `worker`) | — | — (stateless) | P0 |
| `postgres` | postgres:16 | 5432 (internal) | `pg_data` | P0 |
| `redis` | redis:7 (AOF `everysec`) | 6379 (internal) | `redis_data` | P0 |
| `minio` | minio (stable) | 9000 (internal, presigned via Caddy) | `minio_data` | P0 |
| `livekit` | livekit (stable) | 7880 + UDP media range (public) | — | P2 |
| `prometheus`, `grafana`, `loki`, `promtail` | stable | Grafana via Caddy (auth-gated) | metrics/log volumes | P0 |

The same `pigeon/app` image runs as `api` or `worker` via entrypoint argument — one
build, one version, no image skew between the request path and the job path.

### 3.2 Backend: NestJS modules

Modules map 1:1 to foundation §3 module codes. **State changes go through REST; WS is
for fan-out + ephemeral signals** (foundation §6.3) — so every module below emits domain
events into a single internal fan-out path (§6.2) rather than talking to sockets directly.

| Nest module | Module code(s) | Responsibilities | Key dependencies |
|---|---|---|---|
| `AuthModule` | AUTH | Invite-code registration (F-AUTH-1), login, access-JWT issuance (15 min TTL), rotating refresh token in `pigeon_rt` cookie with reuse detection (F-AUTH-4), TOTP enrollment/challenge (F-AUTH-5/6), password change/reset (SMTP), Session CRUD (max 10, F-AUTH-9/10), brute-force lockout counters in Redis (F-AUTH-11), Invite management (F-AUTH-12) | Postgres (`users`, `sessions`, `invites`), Redis (lockout, rate limits), SMTP |
| `UsersModule` | USER | User profiles + avatars (via MediaModule), Contact and Block edges, @username lookup (F-USER-7), profile customization (P1) | Postgres (`users`, `contacts`, `blocks`) |
| `PresenceModule` | USER (F-USER-5/6) | Online state from WS lifecycle via Redis TTL keys, `last_seen_at` persistence on disconnect, `user.presence_changed` fan-out throttled to ≥30 s/user, privacy + block filtering | Redis (presence keys), Postgres (`users.last_seen_at`) |
| `ChatsModule` | CHAT, GRP, CHAN | Chat lifecycle for all `Chat.type` values (`private`, `group`, `channel`, `saved`), ChatMember roles & permission flags (foundation §4.2(9)), member add/kick/leave/ownership transfer, ChatInviteLink, service messages (F-GRP-15), Draft sync, per-chat mute (NotificationSetting rows), pin/unpin chats, clear history (`cleared_up_to_seq`), folders & archive (P1), channels (P1) | Postgres (`chats`, `chat_members`, `chat_invite_links`, `drafts`, `chat_folders`) |
| `MessagesModule` | MSG | Send with `client_msg_id` idempotency, **transactional `seq` assignment** (§4.1 flow), edits (48 h window), delete-for-everyone tombstones / MessageHide rows, replies, forwards (≤100), Reactions (1/user/message), ReadMarker updates, PinnedMessage (1 in P0, ≤100 in P1), mentions extraction, LinkPreview attach (fetch delegated to worker), polls/quizzes/scheduled/silent/threads (P1) | Postgres (`messages`, `reactions`, `read_markers`, `message_hides`, `pinned_messages`, `polls`), Redis (fan-out publish, slow-mode + send rate limits), BullMQ producers |
| `MediaModule` | MEDIA | Upload sessions (S3 multipart, 8 MiB chunks, presigned part URLs), Attachment lifecycle & variant keys, short-lived presigned download URLs, sticker sets & custom emoji (P1), saved GIFs (P1) | MinIO, Postgres (`attachments`, `sticker_sets`, `stickers`), BullMQ (`media:process`) |
| `NotificationsModule` | NOTIF | PushSubscription registry per Session, NotificationSetting resolution (global + per-chat override, mute durations, preview privacy F-NOTIF-4), decision "who gets a push for this message" (offline sessions only, mute/silent/block filtered), enqueue `push:dispatch` | Postgres (`push_subscriptions`, `notification_settings`), Redis presence (online check), BullMQ |
| `SearchModule` | SRCH | In-chat and global FTS over `messages` (`tsvector` + GIN, `websearch_to_tsquery`), chat-list search, filters by type/sender (P1), jump-to-date (P1); access-filtered by ChatMember join | Postgres |
| `RealtimeModule` | (gateway) | Socket.IO server on `/ws`, handshake JWT auth, room membership (`user:{user_id}`, `chat:{chat_id}`), `sync.state` emission on connect, C→S handlers for `chat.typing` and `chat.read` (the only WS-write exceptions), room emit driven by the OutboxModule dispatcher (§6.2), forced disconnect on `session.revoked` | Redis (Socket.IO adapter), AuthModule (token verify), PresenceModule |
| `SettingsModule` | SET | Theme persistence, privacy settings (P1), blocked-user management UI backing, account deletion with grace period, storage stats (P1), data export (P2) | Postgres |
| `CallsModule` | CALL (P2) | Call/CallParticipant records, LiveKit room creation + access-token minting, ring fan-out (`call.ringing` etc.), call-log service messages | LiveKit server API, Postgres (`calls`, `call_participants`) |
| `BotsModule` | BOT (P2) | Bot registry (Bot rows over `users.is_bot = true`), token auth for `/bot/<token>/<method>`, command dispatch, inline keyboards, webhook config | Postgres (`bots`, `webhooks`), BullMQ (`webhook:deliver`) |
| `StoriesModule` | STORY (P2) | Story post/expiry (24 h), StoryView + reactions, viewer lists | Postgres (`stories`, `story_views`), MinIO, BullMQ (expiry sweep) |
| `AdminModule` | ADMIN (P2) | Bans/restrictions, Report queue, instance user administration, AuditLog writes (append-only) | Postgres (`reports`, `audit_logs`) |
| Infrastructure modules | — | `ConfigModule` (validated env), `DatabaseModule` (pg pool, migrations), `RedisModule`, `QueueModule` (BullMQ), `OutboxModule` (`outbox_events` writer + after-commit dispatcher + 500 ms sweeper, §6.2), `ObservabilityModule` (Prometheus `/metrics`, structured logs) | — |

Dependency rule: feature modules depend on infrastructure modules and on each other only
via exported services (never repositories); `RealtimeModule` depends on nothing
feature-specific — it relays envelopes (§6.2). Enforced with ESLint boundary rules;
detailed in `docs/06-tsd.md`.

### 3.3 Worker process & job queues

All BullMQ queues live in Redis; every job is idempotent and keyed by entity UUIDv7 so a
Redis replay or job retry never duplicates effects.

| Queue | Producer | Job & effect | Concurrency | Phase |
|---|---|---|---|---|
| `media:process` | MediaModule on upload complete | sharp: photo re-encode (longest side ≤ 2,560 px), thumbnails, blurhash; ffmpeg: H.264/AAC MP4 transcode, video thumbs, Opus voice waveform (P1), GIF→MP4 (P1); writes variant object keys to `attachments`, then fan-out update | 2 (ffmpeg jobs limited to 1 heavy transcode at a time) | P0 |
| `push:dispatch` | NotificationsModule | Web Push (VAPID) to each offline, non-muted PushSubscription; prunes 404/410 endpoints | 8 | P0 |
| `preview:fetch` | MessagesModule | Fetch first URL in message (5 s timeout, 5 MiB cap per FR-MSG-16, SSRF-guarded per `docs/11-security.md`), upsert LinkPreview, fan-out `message.edited` | 4 | P0 |
| `msg:scheduled` | MessagesModule (delayed job at `scheduled_at`) | Publish scheduled message: assign `seq`, then normal fan-out path | 4 | P1 |
| `msg:autodelete` | repeatable sweep (1 min) | Delete-for-everyone messages past the per-chat auto-delete timer | 1 | P1 |
| `webhook:deliver` | BotsModule | POST update to bot endpoint; retry ×5, backoff 1 s→5 min | 4 | P2 |
| `story:expire` | repeatable sweep (5 min) | Expire stories > 24 h; fan-out `story.deleted` | 1 | P2 |
| `maintenance` | cron | MinIO orphan sweep, expired-upload-session cleanup, session pruning, invite expiry | 1 | P0 |

### 3.4 Frontend layers

```mermaid
flowchart TB
    subgraph Browser["Browser (PWA)"]
        UI["UI components (React 18)<br/>ChatList · MessageList (virtualized) · Composer ·<br/>MediaViewer · Settings · CallUI (P2)"]
        STORES["Zustand stores<br/>authStore · chatsStore · messagesStore (per-chat seq maps) ·<br/>presenceStore · draftsStore · uiStore"]
        SYNC["Sync engine<br/>Socket.IO client · event reducers · gap detector ·<br/>optimistic outbox (client_msg_id) · REST client"]
        DEXIE[("Dexie / IndexedDB<br/>messages [chat_id+seq] · chats · users ·<br/>drafts · attachments · outbox · kv")]
        SW["Service worker<br/>precached shell · thumbnail runtime cache ·<br/>push handler · Badging API · offline fallback"]
    end
    UI --> STORES
    STORES <--> SYNC
    SYNC <--> DEXIE
    SYNC -- "REST /api/v1 + WSS /ws" --> NET(("network"))
    SW -- "notification click → focus/open chat" --> UI
    NET -. "Web Push" .-> SW
```

| Layer | Responsibilities | Key decisions |
|---|---|---|
| UI components | Presentation only; subscribe to store slices; virtualized message list (windowed rendering, stable keys = `chat_id:seq`) | No data fetching in components; jump-to-message scrolls by `seq` |
| Zustand stores | In-memory canonical client state; per-chat message maps ordered by `seq`; selectors keep re-renders scoped to one chat | Small independent slices beat one global reducer for high-frequency realtime updates |
| Sync engine | Owns the Socket.IO connection and all REST calls; applies WS events to stores + Dexie in one transaction-like step; detects `seq` gaps (event `seq` > cached `last_seq` + 1) and backfills via `GET .../messages?after_seq=`; outbox persists optimistic sends with `client_msg_id` for retry-after-offline | Single writer to Dexie — UI never writes the cache directly |
| Dexie (IndexedDB) | Offline-readable window: last ~200 messages per chat (bounded, LRU-evicted per F-SET-6), chat list, user directory, drafts, pending outbox | Compound primary key `[chat_id+seq]` makes gap checks and range reads O(log n) |
| Service worker | Vite-manifest precache of the shell (drives NFR-6), stale-while-revalidate for thumbnails/avatars, `push` event → `showNotification` honoring preview privacy, Badging API unread total (F-NOTIF-6) | App shell renders from cache before network on cold start (F-SET-2) |

---

## 4. Key Runtime Flows

### 4.1 Send message → persist → fan-out → push

End-to-end budget: **NFR-2, p95 < 500 ms** sender-send to recipient-render (same
region). Internal targets: REST write p95 < 400 ms; persist→WS-emit p95 < 200 ms; push
job enqueued < 5 s after persist.

```mermaid
sequenceDiagram
    autonumber
    participant A as Sender SPA
    participant API as API (MessagesModule)
    participant PG as PostgreSQL
    participant R as Redis
    participant GW as RealtimeModule (same process)
    participant B as Recipient sockets (room chat:{chat_id})
    participant W as Worker (push:dispatch)
    participant PS as Browser push service

    A->>A: optimistic render, outbox row (client_msg_id = UUIDv7)
    A->>API: POST /api/v1/chats/{chat_id}/messages {client_msg_id, text, entities, reply_to_id}
    API->>API: guards: membership, can_send_messages, slow mode, 20 msg/min/chat + 60/min global (Redis)
    API->>PG: BEGIN
    API->>PG: UPDATE chats SET last_seq = last_seq + 1 WHERE id = $chat_id RETURNING last_seq
    API->>PG: INSERT INTO messages (id, chat_id, seq, sender_id, type, text, entities, client_msg_id, ...)
    API->>PG: INSERT INTO outbox_events (topic="message.new", chat_id, payload: Message) — same transaction
    Note over API,PG: ON CONFLICT (chat_id, client_msg_id) → return existing row (idempotent retry)
    API->>PG: COMMIT
    API-->>A: 201 full Message (with seq) — optimistic bubble resolved, temp bubble replaced
    API->>GW: after-commit dispatcher loads outbox row(s), emits via Socket.IO (Redis adapter)
    Note over API,GW: 500 ms FOR UPDATE SKIP LOCKED sweeper redelivers rows a crashed dispatch missed
    par WS fan-out
        GW->>B: emit message.new (full Message with seq)
        B->>B: apply to store + Dexie#59; render
        Note over API,B: persist → emit p95 < 200 ms
    and Offline push
        API->>API: NotificationsModule: members minus online (Redis presence), minus muted/blocked/silent
        API->>R: BullMQ add push:dispatch (message_id, user_ids) — enqueued < 5 s
        R-->>W: job
        W->>PG: load PushSubscriptions + preview-privacy settings
        W->>PS: Web Push (VAPID), TTL 86400, payload per F-NOTIF-4
        PS-->>PS: wakes recipient service worker → showNotification
    end
```

Design points:

- **`seq` assignment** happens only inside the insert transaction via the
  `chats.last_seq` guard row — the row lock serializes concurrent sends in the same
  chat, giving gapless monotonic `seq` starting at 1 (foundation §4.2(2)). No sequence
  objects, no Redis counters: the number and the row commit atomically.
- **Idempotency**: unique index on `(chat_id, client_msg_id)`; a retried POST returns
  the original Message with its original `seq` (foundation §6.2). The optimistic bubble
  is keyed by `client_msg_id` so the ack swap is exact.
- **Sender's other sessions** are in room `chat:{chat_id}` too and receive the same
  `message.new` — no special-casing multi-session sync.
- Edits, deletes, reactions, pins, membership changes all reuse this exact pipeline with
  their respective events (`message.edited`, `message.deleted`,
  `message.reactions_updated`, `message.pinned`, `chat.member_added`, …).

### 4.2 Cold start / reconnect sync (seq gap recovery)

Budget: **NFR-3, reconnect + full gap recovery p95 < 5 s**. The client never diffs
timestamps — only per-chat `seq`.

```mermaid
sequenceDiagram
    autonumber
    participant SPA as SPA (sync engine)
    participant DX as Dexie cache
    participant GW as RealtimeModule
    participant API as API (REST)
    participant PG as PostgreSQL

    SPA->>DX: read cached chats + per-chat max cached seq
    SPA->>SPA: render immediately from cache (offline shell, F-SET-2)
    SPA->>GW: Socket.IO connect /ws, handshake auth.token = access JWT
    GW->>GW: verify JWT, load memberships, join rooms user:{user_id} + chat:{chat_id}×N
    GW->>PG: read per-chat chats.last_seq + own read_markers.last_read_seq
    GW-->>SPA: sync.state {chats:[{chat_id, last_seq, unread_count, unread_mentions}], presence snapshot}
    Note over GW,SPA: live events for joined rooms start flowing now#59;<br/>client buffers them per chat until that chat's backfill completes
    loop each chat where server last_seq > cached max seq (dirty chats first: open chat, then by recency)
        SPA->>API: GET /api/v1/chats/{chat_id}/messages?after_seq={cached}&limit=100
        API->>PG: range read on (chat_id, seq)
        API-->>SPA: {items:[Message...], next_cursor}
        SPA->>DX: upsert by [chat_id+seq]#59; apply buffered live events with seq > backfill head
        SPA->>SPA: update stores#59; unread badges from sync.state
    end
    Note over SPA: chats with gap > 200 messages: reset that chat's cache window<br/>(fetch latest page via before_seq) instead of paging the whole gap
```

Design points:

- **`sync.state` is cheap at our scale**: ≤ a few hundred chats instance-wide; one
  indexed read over `chat_members` joined to `chats.last_seq` and `read_markers`.
- **Buffered-event rule** removes the race between backfill and live fan-out: per chat,
  live events are held until the REST backfill for that chat reaches the buffered head,
  then applied in `seq` order. Duplicates are impossible because everything upserts on
  `[chat_id+seq]`.
- **Large gaps don't block**: beyond 200 messages the client abandons contiguity for
  that chat, keeps the old window for scrollback via normal history pagination
  (F-MSG-4), and re-anchors at the newest page.
- Deletions/edits inside the cached window are reconciled lazily: tombstoned messages
  arrive as `message.deleted` live, and any backfilled page returns tombstones
  (`deleted_at` set, content nulled) so the cache self-corrects.

### 4.3 Media upload → processing → attach

Budget: **NFR-4, upload success ≥ 99%**, including resume-after-network-blip. Chunks
never transit the Node process (G7); Caddy streams them to MinIO via presigned URLs.

```mermaid
sequenceDiagram
    autonumber
    participant C as Client SPA
    participant API as API (MediaModule)
    participant M as MinIO (via Caddy, presigned)
    participant R as Redis (BullMQ)
    participant W as Worker (media:process)
    participant GW as RealtimeModule

    C->>API: POST /api/v1/media/uploads {file_name, size_bytes, mime_type, kind}
    API->>API: validate: size ≤ 2 GiB, mime allowlist, 30 files/10 min rate limit
    API->>M: CreateMultipartUpload (bucket pigeon-media, key originals/{attachment_id})
    API-->>C: {upload_id, attachment_id, part_size: 8388608, parts:[{n, presigned_url}...]}
    loop parts, ≤4 concurrent (≤3 concurrent files per client)
        C->>M: PUT presigned part (8 MiB) → ETag
        Note over C,M: resume = re-request presigned URLs for missing parts only
    end
    C->>API: POST /api/v1/media/uploads/{upload_id}/complete {parts:[{n, etag}...]}
    API->>M: CompleteMultipartUpload
    API->>API: create Attachment row (status=processing, kind, size, mime, client-supplied width/height/duration)
    API->>R: BullMQ add media:process {attachment_id}
    API-->>C: 200 Attachment ref
    C->>API: POST /api/v1/chats/{chat_id}/messages {client_msg_id, attachment_ids:[...], caption}
    Note over C,API: message flows through §4.1 — recipients get message.new immediately#59;<br/>UI shows client-side placeholder until variants arrive
    R-->>W: media:process job
    W->>M: GET originals/{attachment_id}
    W->>W: sharp: re-encode ≤2560 px, thumb 320px WebP, blurhash | ffmpeg: MP4 transcode + poster frame
    W->>M: PUT variants/{attachment_id}/{thumb.webp, blurhash-inline, media.mp4}
    W->>W: UPDATE attachments SET status='ready', variant keys, blurhash, final dimensions + INSERT outbox_events(message.edited) — same DB transaction
    W->>GW: after-commit dispatcher emits message.edited to room (Redis adapter)
    Note over C,GW: downloads: GET /api/v1/media/{attachment_id}/{variant} → 302 presigned MinIO URL (TTL 10 min)
```

Design points:

- **Attach-before-process**: the message is sendable the moment the original lands;
  processing enriches it asynchronously via `message.edited`. Typical photo processing
  finishes in < 2 s, so most recipients see the thumbnail on first render anyway.
- **Albums (F-MEDIA-4)**: 2–10 Attachments with `album_position` on one Message; each
  attachment uploads independently; the message is sent once all originals complete.
- **"Send as file"** skips re-encode: `kind=file` attachments get no variants except an
  icon-type preview; originals are always retained regardless of kind.
- Expired upload sessions (24 h) and orphaned multipart uploads are reaped by the
  `maintenance` queue.

---

## 5. Data Architecture

### 5.1 What lives where

| Store | Holds | Durability contract | Loss impact & recovery |
|---|---|---|---|
| **PostgreSQL 16** | All 32 foundation §4 entities; `chats.last_seq` guard column; `messages.search_tsv tsvector` (GIN) for FTS; BullMQ job *definitions of record* live here implicitly (jobs re-derivable from rows, e.g. `scheduled_at`, auto-delete timers) | **Source of truth.** Nightly `pg_dump` per NFR-5 (RPO 24 h, RTO 4 h) | Restore from backup; everything else rebuilds from it |
| **Redis 7** | Presence keys (`presence:user:{user_id}`, TTL 60 s), socket registry, rate-limit sliding windows, brute-force lockout counters, BullMQ queues, Socket.IO Redis-adapter pub/sub | Ephemeral/derived. AOF `everysec` only to avoid losing queued jobs on restart | Flush is survivable: presence rebuilds on reconnect; limits reset; delayed jobs (`msg:scheduled`, `msg:autodelete`) are re-seeded from Postgres by a startup reconciler |
| **MinIO** | Bucket `pigeon-media`: `originals/{attachment_id}`, `variants/{attachment_id}/*`, `avatars/`, `stickers/`, `stories/` (P2). Objects are immutable once written | Included in nightly backup (mirror) per NFR-5 | A DB row is the authority for an object's existence; orphans are swept, dangling rows surface as "media unavailable" |
| **IndexedDB (Dexie, per client)** | Bounded cache: last ~200 messages/chat, chat list, users, drafts, outbox, sync cursors (`kv`) | None — pure cache | Wipe = slower cold start only; §4.2 rebuilds it; user-purgeable via F-SET-6 |

### 5.2 Consistency model

1. **Server-authoritative, single-writer ordering.** All durable writes commit to
   Postgres first; the fan-out envelope is published only after commit. Clients treat
   REST responses and WS events as the same truth (both carry full objects with `seq`).
2. **Per-chat monotonicity.** Within a chat, `seq` totally orders messages; the client
   cache is always a *contiguous-window prefix* of server history plus tombstones —
   never a divergent branch. Cross-chat ordering is not guaranteed and not needed.
3. **Read-your-writes** for the sender via the 201 response (optimistic bubble swap);
   other sessions converge via `message.new` within the NFR-2 budget.
4. **At-least-once fan-out, exactly-once apply.** WS delivery may duplicate or drop
   (reconnects); clients upsert idempotently on `[chat_id+seq]` and repair drops via
   gap detection + `after_seq` backfill. There is no client ack protocol — `seq` *is*
   the ack ledger.
5. **Redis is never consulted for truth**, only for liveness (presence), pacing (rate
   limits), and transport (queues, pub/sub). Any Redis answer can be stale by design
   (e.g. presence up to 60 s at the TTL boundary, throttled to ≥30 s updates).
6. **Counters are derived, not stored per-event**: `unread_count` = `COUNT(*)` of
   visible messages with `seq > last_read_seq` (cheap on the `(chat_id, seq)` index at
   our volumes); no denormalized unread column to drift.

---

## 6. Realtime Design

### 6.1 Topology

- **Socket.IO 4 over WSS at `/ws`**, default namespace, single API node (sticky by
  construction — there is only one). Handshake carries the access JWT in `auth.token`;
  an expired token during a live connection is tolerated until the next reconnect,
  which re-authenticates (revocation is handled by `session.revoked` force-disconnect).
- **One connection per Session** (max 10 sessions/user ⇒ ≤10 sockets/user). On connect
  the server joins the socket to `user:{user_id}` and `chat:{chat_id}` for every
  current ChatMember row. Membership changes re-join/leave rooms live (on
  `chat.member_added` / `chat.member_removed` affecting the user).
- **Room usage**: chat-scoped events target `chat:{chat_id}`; user-scoped events
  (drafts, contacts, sessions, folders — the "own sessions only" events of foundation
  §6.3) target `user:{user_id}`.

### 6.2 Internal fan-out path (one pipe for everything)

Every producer — API request handlers *and* worker jobs — inserts a uniform envelope as
an `outbox_events` row **inside the same DB transaction** as the state change that
triggers it (transactional outbox; detailed in `docs/06-tsd.md` §5.4):

```json
{ "room": "chat:018f6b2e-...", "event": "message.new", "payload": { }, "ts": "2026-07-03T12:34:56.789Z" }
```

`OutboxModule` is the **sole path from committed rows to WS fan-out**. Once the
transaction commits, an after-commit dispatcher loads the fresh rows and emits `payload`
to the Socket.IO room via the Redis adapter (`RealtimeModule` owns the socket server); a
500 ms `FOR UPDATE SKIP LOCKED` sweeper redelivers any rows a crashed or slow dispatch
missed, giving **at-least-once** delivery. Because the envelope commits atomically with
the write, a fan-out can never reference state that isn't durably persisted, and a
persisted write can never silently fail to fan out. Rationale: (a) workers (scheduled
publish, media-ready, auto-delete) get the identical fan-out path as request handlers
with zero coupling to the gateway; (b) the multi-node upgrade (§7.2) is a config change
(the Socket.IO Redis adapter already carries every emit), not a redesign; (c) one choke
point to log/measure fan-out latency against the < 200 ms internal target.

### 6.3 Presence (Redis TTL)

| Mechanism | Detail |
|---|---|
| Online key | `SET presence:user:{user_id} <socket_count> EX 60` maintained on connect/disconnect; refreshed by Socket.IO heartbeat cycle (pingInterval 25 s / pingTimeout 20 s) |
| Online definition | User online ⇔ key exists (≥1 live socket across sessions) |
| Offline transition | Last disconnect: persist `users.last_seen_at`, publish `user.presence_changed` |
| Crash safety | If the API dies, keys expire ≤ 60 s later; on restart, presence rebuilds from reconnects |
| Throttle & privacy | `user.presence_changed` ≥ 30 s apart per user; suppressed toward users blocked by, or hidden from, the subject (privacy settings, F-SET-5 in P1) |

### 6.4 Ephemeral client→server events

Only `chat.typing` (throttled 1 per 4 s per chat; excess silently dropped) and
`chat.read` (`last_read_seq` write + `chat.read` fan-out) ride the socket client→server;
both return Socket.IO acks `{ok: true}` or an RFC 9457-shaped error. Everything else is
REST (foundation §6.3). Typing state is held in gateway memory with a 6 s auto-expiry —
deliberately not in Redis; a lost typing indicator is worthless a second later.

### 6.5 Ordering & delivery guarantees on the wire

- Events for one chat are emitted post-commit in `outbox_events.id` (commit) order by a
  single dispatcher (§6.2) — recipients see `seq`-order under normal operation.
- Guarantee level is **at-least-once, unordered under reconnect** — which is safe
  because the client applies idempotently and gap-repairs (§5.2(4)). No server-side
  per-client replay buffer exists; `seq` + REST backfill replaces it.

---

## 7. Capacity Envelope & Scaling Story

### 7.1 Current envelope (what we actually sized for)

| Dimension | Assumption | Headroom check |
|---|---|---|
| Concurrent sockets | ~100 peak | Socket.IO on one Node process handles thousands; heartbeat load ≈ 4 pkt/s total |
| Message rate | ~3,000 msg/day avg; bursts to 10 msg/s instance-wide | 10 msg/s × ≤100 socket emits = 1,000 emits/s — trivial; Postgres row lock per chat serializes only same-chat sends |
| Message storage | ~1.1 M msg/year ≈ 1.6 GiB/year incl. indexes + FTS GIN | Years of runway on one volume |
| Media | ~200 uploads/day; 2 GiB max file | 1 TB data volume (`docs/07-erd.md` §8; growth alerting in `docs/13-deployment-ops.md`) |
| Fan-out worst case | 1 message → chat of 200 members → ≤100 online sockets | Single loop over a room; < 200 ms budget holds by orders of magnitude |
| Resource budget (indicative; `docs/13` owns final Compose limits) | api 2 vCPU / 2 GiB · worker 2 vCPU / 4 GiB (ffmpeg) · postgres 2 vCPU / 4 GiB · redis 0.5 / 1 GiB · minio 1 / 1 GiB · caddy 0.5 / 0.5 GiB · observability 1 / 2 GiB | Sums < 8 vCPU / 16 GiB with margin; ffmpeg concurrency capped at 1 heavy transcode |

### 7.2 Documented path to multi-node — **explicitly out of current scope**

Recorded so future growth is a plan, not a rewrite. None of this ships now (constraint
C1/C2; deviation D5).

| Step | Trigger (roughly) | Change | Why it's cheap later |
|---|---|---|---|
| S1. Dedicated worker scaling | Transcode backlog > 5 min | Run N `worker` replicas; BullMQ already distributes jobs | Workers are stateless today |
| S2. Multiple API nodes | > ~2,000 concurrent sockets or CPU-bound API | Add `@socket.io/redis-adapter`; scale `api` replicas behind Caddy. WebSocket-only transport avoids sticky-session complexity for long-polling (or Caddy cookie-hash stickiness if polling fallback is kept) | Fan-out already flows through Redis (§6.2); gateway holds no cross-request state except sockets |
| S3. Split gateway from REST API | WS heartbeats/fan-out interfere with REST latency | Run `RealtimeModule` as its own entrypoint of the same image | Module boundary + envelope pipe already isolate it |
| S4. Postgres read replicas | Read p95 degrades under history/search load | Route `GET` history + FTS to a replica; writes and `seq` assignment stay on primary | Repository layer centralizes data access |
| S5. Beyond | Not a friend group anymore | Partition `messages` by `chat_id` hash; object-storage CDN | Out of scope by definition of the product |

---

## 8. Cross-Cutting Concerns

| Concern | Design (summary; owning doc for detail) |
|---|---|
| **Authentication** | Access JWT (15 min) on REST `Authorization: Bearer` and WS handshake `auth.token`; rotating refresh token in httpOnly `pigeon_rt` cookie (`SameSite=Strict`, path `/api/v1/auth`), reuse detection revokes the Session. TOTP per F-AUTH-5/6. Detail: `docs/11-security.md` |
| **Authorization** | Three layers evaluated in NestJS guards: (1) authenticated session; (2) ChatMember existence for any chat-scoped route (`CHAT_ACCESS_DENIED`); (3) role + permission flags from foundation §4.2(9) (e.g. `can_delete_messages`, `can_pin_messages`) resolved as member-override → role default → group default. Block edges suppress private-chat sends (`USER_BLOCKED`) and presence. Instance-admin routes under `/admin` require `users.is_instance_admin` |
| **Configuration** | Single `.env` consumed by `ConfigModule`, schema-validated at boot (fail-fast on missing/invalid); identical mechanism in `api` and `worker`; secrets (JWT keys, VAPID keypair, S3 creds, SMTP) never baked into images. Inventory: `docs/13-deployment-ops.md` |
| **Observability** | Prometheus metrics from api/worker (`/metrics`, internal-only): RED per route, WS connection gauge, fan-out latency histogram (persist→emit), queue depth/age, push failure ratio — each SLO in `docs/10-sla-slo.md` maps to a concrete series. Structured JSON logs → promtail → Loki with `request_id` (UUIDv7, echoed in `problem+json.instance`) correlating REST → job → fan-out. Grafana dashboards + alert rules per NFR-1..6 |
| **Error handling** | One global Nest exception filter renders RFC 9457 `application/problem+json` with canonical `code` constants (foundation §6.2); WS acks return the same shape. Workers: failed jobs retry with backoff then land in a dead-letter list surfaced in Grafana. Client sync engine treats any 5xx/timeout as retryable with jittered backoff; the outbox guarantees no user-visible message loss on flaky networks |
| **i18n-readiness** | UI strings behind an ICU MessageFormat layer (`en` only at launch); the server never sends display sentences — service messages (F-GRP-15) are `type: service` with structured params (`{action: "member_joined", actor_id, ...}`) rendered client-side; all timestamps UTC ISO 8601, rendered in local time; RTL not targeted for P0 but no hard LTR assumptions in layout primitives |
| **Time** | Server clocks are authoritative for all timestamps; clients never write times. `seq`, not time, orders messages (C7), so clock skew cannot reorder history |
| **Feature phasing** | P1/P2 modules ship dark behind server-side feature flags in config; D4 exclusions (payments, ads, crypto, Premium) have no code paths at all |

---

## 9. Alternatives Considered

| Decision | Chosen | Rejected | Why the choice won |
|---|---|---|---|
| Backend framework | **NestJS 10 modular monolith** | Plain Fastify (or Express) hand-rolled | Nest's module system enforces the §3 module-code boundaries mechanically (DI scopes, ESLint boundaries) and ships first-class Socket.IO gateway + guards/interceptors we'd otherwise rebuild. Fastify-underneath is still available as the Nest HTTP adapter if raw-router throughput ever matters (it won't at 30 users). Cost accepted: DI/decorator abstraction overhead |
| Realtime transport | **Socket.IO 4** | Raw `ws` library | Rooms, acks, auto-reconnect with backoff, and heartbeats out of the box map exactly to our needs (§6); at ~100 connections its framing overhead is irrelevant. Raw `ws` would mean rebuilding rooms, acks, and reconnect semantics — the highest-risk parts of a chat app — for zero benefit at this scale |
| Message search | **PostgreSQL FTS** (tsvector + GIN, `websearch_to_tsquery`) | Meilisearch / Elasticsearch sidecar | One less stateful service to run, back up, and keep consistent; search index updates ride the same transaction as the message write (no reindex lag); friend-group volume (~1 M rows/yr) is far below Postgres FTS limits. Deviation D11. Trade-off accepted: weaker typo tolerance/ranking than Meilisearch |
| Calls SFU (P2) | **LiveKit self-hosted** | mediasoup (library) | LiveKit is a complete SFU product: room lifecycle, JWT access tokens, client SDKs, simulcast, screen share — our `CallsModule` only mints tokens and records Call rows. mediasoup is a low-level library requiring us to build signaling, room state, and scaling logic in-process; that's an SFU engineering project, not a chat feature |
| Service architecture | **Modular monolith** (one image, `api` + `worker` entrypoints) | Microservices per domain | One VPS, one deploy, one debugging surface; transactions like `seq` assignment stay local ACID instead of becoming sagas. Module boundaries + the Redis envelope pipe (§6.2) preserve every future seam (§7.2). Deviation D5 makes distribution pure cost |
| Media storage | **MinIO (S3 API)** | Direct filesystem on the VPS | Presigned URLs take uploads/downloads off the Node process (G7); S3 semantics give us multipart/resume for free and a drop-in path to any hosted S3 later. Filesystem would push 2 GiB streams through the API and reinvent chunked resume |
| Job queue | **BullMQ on Redis** | pg-boss (Postgres-based) | Redis is already deployed for presence/pub-sub/rate-limits; BullMQ gives delayed jobs (scheduled messages), repeatables (sweeps), rate-limited consumers, and a mature dashboard. Durability gap vs Postgres queues is closed by AOF `everysec` + the Postgres-driven startup reconciler (§5.1) |
| Client state | **Zustand 4** | Redux Toolkit | High-frequency realtime patches (typing, presence, reactions) favor many small subscribable slices over a single store with reducer/middleware ceremony; bundle size supports NFR-6. RTK's devtools/time-travel don't pay for themselves in a sync-engine-driven app |
| Reverse proxy | **Caddy 2** | nginx + certbot | Automatic TLS issuance/renewal, HTTP/2+3, and a one-file config; removes an entire class of cert-rotation runbook failures for a hobby-operated instance |

---

## 10. Deployment View

Full topology, Compose file, volumes, backup/restore runbooks, and upgrade procedure are
owned by `docs/13-deployment-ops.md`. Summary for architectural context:

```mermaid
flowchart LR
    INET(("Internet")) -- "443 (HTTPS/WSS)" --> CADDY
    subgraph VPS["docker compose @ VPS 8 vCPU / 16 GiB"]
        CADDY["caddy<br/>TLS + static SPA + proxy"]
        API["api<br/>REST + WS"]
        WORKER["worker<br/>BullMQ consumers"]
        PG[("postgres:16<br/>vol pg_data")]
        REDIS[("redis:7 AOF<br/>vol redis_data")]
        MINIO[("minio<br/>vol minio_data")]
        OBS["prometheus + grafana<br/>+ loki + promtail"]
        LK["livekit (P2)<br/>UDP media ports"]
        CADDY --> API
        CADDY --> MINIO
        CADDY -- "auth-gated" --> OBS
        API --> PG & REDIS & MINIO
        WORKER --> PG & REDIS & MINIO
        OBS -.->|scrape /metrics, tail logs| API & WORKER & PG & REDIS & MINIO
    end
    INET -. "UDP (P2 calls)" .-> LK
    WORKER -- "Web Push / SMTP / OG fetch" --> INET
```

Key operational facts this design depends on (verify against `docs/13`):

- **One public entry point** (Caddy, 80/443) until P2 adds LiveKit's UDP media range.
  Postgres/Redis/MinIO admin ports are never exposed; Grafana is behind Caddy auth.
- **Deploys** are `docker compose pull && up -d` of a single version tag via GitHub
  Actions over SSH; api and worker always run the same image tag. Brief downtime per
  deploy fits the NFR-1 error budget (~3 h 39 m/month); Compose healthchecks gate
  restart order (postgres/redis/minio → api → worker → caddy).
- **Backups (NFR-5)**: nightly `pg_dump` + MinIO mirror + Redis AOF copy to off-VPS
  storage; RPO 24 h, RTO 4 h validated by a quarterly restore drill (runbook in
  `docs/13`).
- **Migrations** run as a one-shot Compose job before the new api starts; migrations
  must be backward-compatible one version to keep rollback trivial.

---

## 11. Open Questions

1. **Presigned chunk PUTs vs proxied chunks.** Foundation §6.2 specifies
   `POST /api/v1/media/uploads → chunk PUTs → complete` without fixing the PUT target.
   This HLD routes chunk PUTs to MinIO through Caddy via presigned S3 multipart URLs
   (G7). This requires exposing a MinIO path on the public hostname (e.g.
   `https://<host>/media-store/...`). Confirm in `docs/08-api-rest.md` +
   `docs/13-deployment-ops.md`; the fallback (chunks PUT to the API, which streams to
   MinIO) costs API bandwidth but simplifies Caddy config.
2. **No canonical WS event for "attachment processing finished".** The foundation §6.3
   event list is fixed; this HLD reuses `message.edited` carrying the updated Message
   (with `status='ready'` attachment variants) for the thumbnail/transcode-ready signal
   (§4.3). `docs/09-api-realtime.md` should confirm this payload use or raise a change
   request for a dedicated `message.attachment_updated` event.
3. **`sync.state` completeness for heavy accounts.** Payload includes one entry per
   chat membership; fine at ≤ a few hundred chats, but doc 09 should define an upper
   bound / pagination story so the event stays under Socket.IO's default 1 MiB
   `maxHttpBufferSize` even in pathological cases.
4. **Unread counts as live `COUNT(*)`** (§5.2(6)) is deliberate at our scale; if chat
   list render cost ever shows up in the NFR-6 budget, a denormalized counter maintained
   in the send transaction is the designated fallback. Doc 06/07 should note the index
   this depends on: `(chat_id, seq)` plus `read_markers (user_id, chat_id)`.
5. **Redis AOF scope.** AOF `everysec` protects queued BullMQ jobs, but the startup
   reconciler (§5.1) already re-seeds scheduled/auto-delete jobs from Postgres. If ops
   (doc 13) prefers a fully ephemeral Redis (no volume), that is acceptable providing
   the reconciler also covers in-flight `push:dispatch` loss (bounded impact: a few
   missed pushes, no data loss).
6. **LiveKit exposure (P2).** The UDP media port range and TURN fallback change the
   single-entry-point posture (C2). Flagged for `docs/11-security.md` and `docs/13`
   before P2 build starts.

---

*End of High Level Design v0.1. Changes to entity names, event names, limits, or SLOs
must go through `docs/00-foundation.md` first.*
