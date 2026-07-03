# Realtime WebSocket Protocol

| Field   | Value      |
|---------|------------|
| Version | 0.1        |
| Status  | Draft      |
| Date    | 2026-07-03 |
| Product | Pigeon     |

This document is the normative reference for Pigeon's realtime protocol: transport,
connection lifecycle, sync/gap recovery, the complete event catalogue with payload
schemas, delivery guarantees, backpressure policy, close codes, and security rules.
Event names and directions are fixed by [docs/00-foundation.md](00-foundation.md) §6.3;
this document owns the full payload schemas and flows. REST endpoints referenced here
are specified in [docs/08-api-rest.md](08-api-rest.md); server internals in
[docs/06-tsd.md](06-tsd.md); latency budgets in [docs/10-sla-slo.md](10-sla-slo.md).

---

## Table of Contents

1. [Scope & Design Rules](#1-scope--design-rules)
2. [Transport & Handshake](#2-transport--handshake)
3. [Connection Lifecycle](#3-connection-lifecycle)
4. [Sync & Gap Recovery](#4-sync--gap-recovery)
5. [Event Catalogue Overview](#5-event-catalogue-overview)
6. [Client→Server Event Reference](#6-clientserver-event-reference)
7. [Server→Client Event Reference](#7-serverclient-event-reference)
8. [Delivery Guarantees](#8-delivery-guarantees)
9. [Backpressure & Slow Clients](#9-backpressure--slow-clients)
10. [Disconnects & Close Codes](#10-disconnects--close-codes)
11. [Security Notes](#11-security-notes)
12. [Open Questions](#12-open-questions)

---

## 1. Scope & Design Rules

Three rules govern the entire protocol:

1. **State changes go through REST; WS is fan-out + ephemeral signals** (foundation
   §6.3). There is deliberately **no `message.send` WS event**: sending a message is
   `POST /api/v1/chats/{chat_id}/messages`, and the HTTP `201` response (carrying the
   assigned `seq`) *is* the send ack. The only client→server WS events are the
   latency-critical, high-frequency exceptions `chat.typing` and `chat.read`, plus the
   sync handshake `sync.request`. Everything a client mutates (reactions, pins, drafts,
   poll votes, folders, notification settings…) is a REST call whose effect fans out as
   the server→client events in §7 (mapping table in §5.4).
2. **`seq` is the only ordering and recovery key for messages.** Per-chat monotonic
   `BIGINT` starting at 1 (foundation §4.2(2)). Timestamps are informational only.
3. **The socket is disposable.** A client must be able to lose the connection at any
   moment and reconstruct correct state from `sync.state` + `sync.batch` + REST
   backfill (§4, §8.3). The server keeps **no per-client event replay queue**.

Scale envelope (binding): ~100 concurrent connections peak, chats ≤200 members,
single-node gateway with Redis pub/sub adapter for fan-out from REST workers.

---

## 2. Transport & Handshake

### 2.1 Endpoint & Socket.IO configuration

| Parameter | Value |
|---|---|
| URL | `wss://<instance-host>` (Caddy terminates TLS, proxies to the NestJS gateway) |
| Socket.IO path | `/ws` |
| Socket.IO version | 4.x, default namespace `/` |
| Transports | `websocket` preferred; HTTP long-polling permitted as fallback only (auto-upgrade) |
| Connections per session | exactly **1** (foundation §6.5); a second connection for the same session replaces the first (close code 4004, §10) |
| `maxHttpBufferSize` (max C→S payload) | 64 KiB (C→S events are tiny; oversize ⇒ disconnect) |
| Compression | permessage-deflate enabled for payloads > 1 KiB |
| Connect rate limit | 10 handshake attempts/min per IP (foundation §6.6); excess rejected with `RATE_LIMITED` |

Client connect options (reference implementation):

```json
{
  "path": "/ws",
  "transports": ["websocket", "polling"],
  "auth": { "token": "<access JWT>" },
  "query": { "v": "1" },
  "reconnection": true,
  "reconnectionDelay": 1000,
  "reconnectionDelayMax": 30000,
  "randomizationFactor": 0.5
}
```

### 2.2 Authentication

- The **access JWT** (TTL 15 min, foundation §6.2) is passed in the Socket.IO handshake
  `auth.token` field — never in the URL query string (keeps it out of proxy logs).
- The gateway validates signature, `exp`, and the `sid` (session id) claim against the
  sessions store. The socket is then **bound to `(user_id, session_id)`** for its
  lifetime; C→S events carry no credentials.
- **Token expiry does not kill a live socket.** Liveness is governed by the session,
  not the JWT: every C→S event re-checks session validity in Redis, and session
  revocation force-disconnects (event `session.revoked`, code 4002). A *reconnect* with
  an expired JWT fails with `AUTH_EXPIRED`; the client must refresh via
  `POST /api/v1/auth/refresh` and retry (this refresh is inside the NFR-3 budget, §4.4).

### 2.3 Protocol versioning

- Handshake query `v=1` (string). This versions the **event vocabulary and payload
  shapes** in this document, independent of the REST `/api/v1` path version.
- Missing `v` is treated as `v=1` during the P0 beta; from GA, missing/unknown `v`
  is rejected with `UNSUPPORTED_PROTOCOL_VERSION`.
- Additive changes (new events, new optional fields) do **not** bump `v`. Removing or
  renaming events/fields, or changing field semantics, bumps to `v=2`; the server
  supports at most 2 versions concurrently.

### 2.4 Handshake failures (`connect_error`)

Rejections surface client-side as the Socket.IO `connect_error` event with
`err.data = { code, status, retry_after_s? }`:

| `code` | HTTP-equivalent status | Client behavior |
|---|---|---|
| `UNAUTHORIZED` | 401 | Refresh token via REST, then reconnect; if refresh fails → logged out. |
| `AUTH_EXPIRED` | 401 | Same as above (JWT `exp` in the past). |
| `SESSION_REVOKED` | 401 | Do **not** retry; wipe local session, go to login. |
| `ACCOUNT_SUSPENDED` | 403 | Do not retry; show suspended screen. |
| `UNSUPPORTED_PROTOCOL_VERSION` | 400 | Do not retry; prompt app update (stale SW bundle). |
| `RATE_LIMITED` | 429 | Wait `retry_after_s`, then resume backoff schedule. |

---

## 3. Connection Lifecycle

### 3.1 State machine

```mermaid
stateDiagram-v2
    [*] --> Disconnected
    Disconnected --> Connecting : app start / backoff timer fires
    Connecting --> Authenticated : handshake accepted (JWT + v ok)
    Connecting --> Reconnecting : network error / retryable connect_error
    Connecting --> LoggedOut : SESSION_REVOKED / ACCOUNT_SUSPENDED
    Authenticated --> Syncing : sync.state received
    Syncing --> Live : all gaps closed (sync.batch + REST backfill)
    Live --> Degraded : missed heartbeat / browser offline event
    Degraded --> Live : pong received / online event
    Degraded --> Reconnecting : pingTimeout exceeded
    Authenticated --> Reconnecting : disconnect
    Syncing --> Reconnecting : disconnect
    Live --> Reconnecting : disconnect
    Reconnecting --> Connecting : backoff delay elapsed
    Live --> LoggedOut : session.revoked (own session)
    LoggedOut --> [*]
```

| State | Meaning | UI |
|---|---|---|
| Connecting | Transport + handshake in flight | "Connecting…" bar |
| Authenticated | Handshake accepted; waiting for `sync.state` (emitted immediately after connect) | "Connecting…" |
| Syncing | Diffing `sync.state` against Dexie; closing gaps via `sync.request` / REST | "Updating…" |
| Live | Fully caught up; realtime events applied directly | none |
| Degraded | Socket nominally open but a heartbeat was missed or the browser reported `offline` | "Waiting for network…" |
| Reconnecting | Backoff timer running between attempts | "Connecting…" |
| LoggedOut | Terminal: session revoked/suspended | Login screen |

While not `Live`, the client queues user actions optimistically (Dexie outbox) and
replays them via REST after reaching `Live` (idempotent thanks to `client_msg_id`).

### 3.2 Heartbeat & timeouts

Normative values (mirrored in [docs/06-tsd.md](06-tsd.md); Socket.IO engine.io layer):

| Parameter | Value | Notes |
|---|---|---|
| `pingInterval` | 25 000 ms | Server→client ping cadence. |
| `pingTimeout` | 20 000 ms | No pong within this window ⇒ server closes (`ping timeout`); client symmetric. |
| Client `Degraded` trigger | 1 missed ping cycle **or** browser `offline` event | Faster UI feedback than the 45 s worst-case detection. |
| Worst-case dead-connection detection | 45 s (`pingInterval + pingTimeout`) | Acceptable: user-visible recovery is driven by the client's own triggers below. |

### 3.3 Reconnect & backoff

| Parameter | Value |
|---|---|
| Initial delay | 1 000 ms |
| Multiplier | ×2 per attempt |
| Max delay | 30 000 ms |
| Jitter | ±50% (`randomizationFactor 0.5`) |
| Attempts | unlimited |
| Fast-path bypass | On browser `online` or `visibilitychange→visible`, reconnect **immediately**, bypassing the timer (max 1 bypass per 10 s) |

The schedule (≈1 s, 2 s, 4 s, 8 s, 16 s, 30 s, 30 s…) yields ≤6 attempts in the first
minute — safely inside the 10/min/IP connect rate limit even with two tabs. The
fast-path bypass is what makes NFR-3 (< 5 s p95 reconnect + gap recovery) achievable
after transient network blips.

### 3.4 Rooms & multi-session behavior

- On connect the server joins the socket to `user:{user_id}` and one `chat:{chat_id}`
  room per current membership. **Clients can never join or leave rooms themselves**;
  there is no subscribe/unsubscribe event.
- Room membership tracks chat membership live: `chat.member_added` joins all of the new
  member's connected sockets to the room in the same fan-out step; removal/ban/leave
  detaches them before the `chat.member_removed` broadcast (the removed user still
  receives that one event via `user:{user_id}`).
- "Own sessions only" events (drafts, contacts, folders, sessions, notification
  settings) are emitted to `user:{user_id}` only.
- One WS connection per session, ≤10 sessions per user (foundation §6.5). A duplicate
  connection for the same `session_id` replaces the old one (code 4004, §10) — this
  makes reconnect-before-timeout races self-healing.
- Presence (F-USER-5): a user is online while ≥1 socket across all sessions is
  connected; `last_seen_at` is set on last disconnect. `user.presence_changed` fan-out
  is throttled to ≥30 s per user.

---

## 4. Sync & Gap Recovery

### 4.1 `sync.state` on connect

Immediately after every successful handshake (first connect and every reconnect) the
server emits **`sync.state`**: a compact digest of every chat the user belongs to plus
a presence snapshot (schema in §7.1). The client diffs `last_seq` per chat against its
Dexie cache to find gaps.

### 4.2 `sync.request` / `sync.batch` fast path

Small gaps (the common case after a short disconnect) are closed **inline over WS** to
avoid one REST round-trip per chat:

- Client sends **`sync.request`** listing `{chat_id, have_seq}` for gapped chats
  (≤50 chats per request; rate limit 6/min per session).
- Server replies with one **`sync.batch`** containing full Message objects in ascending
  `seq` order, subject to hard caps: **≤50 messages per chat, ≤200 messages total**.
- Chats exceeding the caps come back flagged instead of filled (the **full-refetch
  signal**): `full_refetch: true` (client must page via REST
  `GET /api/v1/chats/{chat_id}/messages?after_seq={have_seq}&limit=100`) or
  `has_more: true` (batch was truncated mid-chat; continue via the same REST call).

Backfilled Message objects carry **current** state — text after edits, tombstones for
deletions, reaction summaries, pin status — so edits/deletes/reactions missed offline
are recovered without replaying individual events (recovery matrix in §8.3).

```mermaid
sequenceDiagram
    participant C as Client
    participant G as WS Gateway
    participant R as REST API
    C->>G: connect (auth.token, query v=1)
    G-->>C: Socket.IO connect ack
    G-->>C: sync.state {chats[], presence[]}
    C->>C: diff last_seq vs Dexie cache
    C->>G: sync.request {chats:[{chat_id, have_seq}]}
    G-->>C: ack {ok true}
    G-->>C: sync.batch {chats:[{messages[], has_more, full_refetch}]}
    C->>R: GET /messages?after_seq=… (only flagged chats)
    R-->>C: message pages
    C->>C: state = Live
```

### 4.3 Full-refetch signals (summary)

| Signal | Where | Client action |
|---|---|---|
| `full_refetch: true` per chat | `sync.batch.chats[]` | Page that chat via REST `after_seq`. |
| `has_more: true` per chat | `sync.batch.chats[]` | Continue that chat via REST `after_seq`. |
| `truncated: true` | `sync.state` (>500 chats — cannot occur at our scale, defined for safety) | Refetch full chat list via `GET /api/v1/chats`. |
| Unknown `chat_id` in `sync.state` | client-side detection | `GET /api/v1/chats/{chat_id}` then backfill. |
| Offline > 60 s (client clock) | client-side heuristic | Also refresh chat list + folders + notification settings via REST (§8.3). |

### 4.4 Reconnect budget (NFR-3: < 5 s p95)

| Step | Budget (p95) |
|---|---|
| Reconnect attempt (fast-path or first backoff slot) | 1 200 ms |
| Token refresh via REST when needed (~1 in 15 reconnects) | amortized 200 ms |
| Handshake + auth + room joins | 300 ms |
| `sync.state` emit + client diff | 500 ms |
| `sync.request` → `sync.batch` (≤200 messages) | 800 ms |
| REST backfill for flagged chats (parallel, ≤3 chats typical worst case) | 1 500 ms |
| Apply to Dexie + render | 500 ms |
| **Total** | **5 000 ms** |

---

## 5. Event Catalogue Overview

### 5.1 Envelope conventions & shared object shapes

- Every **S→C** payload is a single JSON object, `snake_case`, with `ts` (ISO 8601 UTC,
  ms precision). Chat-scoped events include `chat_id`; message-bearing events embed the
  full **Message** object with its `seq`.
- Every **C→S** event uses a Socket.IO ack callback returning `{"ok": true, ...}` or an
  RFC 9457-shaped error object: `{"ok": false, "code": "<constant>", "title": "...",
  "status": <n>, "detail": "..."}`. Error `code` constants are the canonical set from
  foundation §6.2 (`CHAT_ACCESS_DENIED`, `RATE_LIMITED`, `VALIDATION_FAILED`, …).
- S→C events are **never acked** by clients; recovery is via sync (§8).

Shared object shapes (canonical schemas owned by [docs/08-api-rest.md](08-api-rest.md);
WS uses them byte-identical):

| Object | Key fields (summary) |
|---|---|
| **Message** | `id`, `chat_id`, `seq`, `sender_id`, `type`, `text`, `entities[]{type,offset,length}`, `reply_to_message_id`, `forward_from{user_id, display_name, chat_id, message_id, forwarded_at}`, `thread_root_id`, `attachments[]`, `poll`, `reactions[]` (08's summary shape `[{emoji, count, me}]` — note the `message.reactions_updated` WS event instead carries the `{emoji, count, user_ids}` form), `edited_at`, `deleted_at`, `created_at`; `client_msg_id` present **only** on copies delivered to the sender's own sessions |
| **ChatMember** | `chat_id`, `user_id`, `role` (`owner`\|`admin`\|`member`), `permissions{can_send_messages,…}` (foundation §4.2(9)), `muted_until`, `joined_at` |
| **Chat** | `id`, `type` (`private`\|`group`\|`channel`\|`saved`), `title`, `description`, `avatar`, `member_count`, `last_seq`, `slow_mode_s`, `auto_delete_ttl_s` |
| **Draft** | `chat_id`, `text`, `entities[]`, `reply_to_message_id`, `updated_at` |

### 5.2 Client→server events

| Event | Purpose | Ack payload | Rate limit | Phase |
|---|---|---|---|---|
| `chat.typing` | Start/refresh/stop the typing indicator in a chat | `{ok}` | 1 per 4 s per chat (excess silently dropped) | P0 |
| `chat.read` | Advance own `last_read_seq` in a chat | `{ok, last_read_seq}` | 2/s per chat (excess coalesced to max seq) | P0 |
| `sync.request` | Request inline gap backfill after reconnect | `{ok}` (then `sync.batch`) | 6/min per session | P0 |

Everything else is REST (§5.4). Unknown C→S event names are acked with
`{"ok": false, "code": "VALIDATION_FAILED"}` and counted toward abuse metrics.

### 5.3 Server→client events

| Event | Audience (rooms) | Phase | Ref |
|---|---|---|---|
| `sync.state` | connecting socket only | P0 | §7.1 |
| `sync.batch` | requesting socket only | P0 | §7.2 |
| `message.new` | `chat:{chat_id}` | P0 | §7.3 |
| `message.edited` | `chat:{chat_id}` | P0 | §7.4 |
| `message.deleted` | `chat:{chat_id}` (for-everyone) / `user:{user_id}` (for-me) | P0 | §7.5 |
| `message.reactions_updated` | `chat:{chat_id}` | P0 | §7.6 |
| `message.pinned` / `message.unpinned` | `chat:{chat_id}` | P0 | §7.7 |
| `chat.created` | each initial member's `user:{user_id}` | P0 | §7.8 |
| `chat.updated` | `chat:{chat_id}` | P0 | §7.9 |
| `chat.member_added` | `chat:{chat_id}` + new member | P0 | §7.10 |
| `chat.member_removed` | `chat:{chat_id}` + removed member | P0 | §7.10 |
| `chat.member_updated` | `chat:{chat_id}` | P0 | §7.10 |
| `chat.cleared` | affected members' `user:{user_id}` | P0 | §7.11 |
| `chat.typing` | `chat:{chat_id}` minus typist | P0 | §7.12 |
| `chat.read` | `chat:{chat_id}` (private/group); own sessions only (channel/saved) | P0 | §7.13 |
| `chat.draft_updated` | own sessions | P0 | §7.14 |
| `user.presence_changed` | `chat:{chat_id}` of shared chats (throttled ≥30 s) | P0 | §7.15 |
| `user.updated` | `chat:{chat_id}` of shared chats | P0 | §7.16 |
| `contact.added` / `contact.removed` | own sessions | P0 | §7.17 |
| `session.created` / `session.revoked` | own sessions | P0 | §7.18 |
| `notification.settings_changed` | own sessions | P0 | §7.19 |
| `error` | affected socket | P0 | §7.20 |
| `folder.updated` | own sessions | P1 | §7.21 |
| `poll.updated` | `chat:{chat_id}` | P1 | §7.22 |
| `call.ringing` / `call.answered` / `call.declined` / `call.ended` / `call.participant_joined` / `call.participant_left` | see §7.23 | P2 | §7.23 |
| `story.added` / `story.deleted` / `story.viewed` | see §7.24 | P2 | §7.24 |

### 5.4 REST trigger → WS fan-out map

The write path for every mutation, with the WS event(s) it triggers. (This table is the
canonical answer to "where is `message.send` / `reaction.add` / `poll.vote` /
`pin.update` / `draft.update`?" — they are REST calls.)

| Action | REST call | Fan-out event(s) |
|---|---|---|
| Send message (**ack** = the `201` response with `seq`) | `POST /chats/{chat_id}/messages` (`client_msg_id` for idempotency) | `message.new` |
| Edit message | `PATCH /chats/{chat_id}/messages/{message_id}` | `message.edited` |
| Delete (for me / for everyone) | `DELETE /chats/{chat_id}/messages/{message_id}?for_everyone=` / `POST /chats/{chat_id}/messages/bulk-delete` | `message.deleted` |
| Add / remove reaction | `PUT` / `DELETE /chats/{chat_id}/messages/{message_id}/reaction` | `message.reactions_updated` |
| Pin / unpin message | `PUT` / `DELETE /chats/{chat_id}/messages/{message_id}/pin` | `message.pinned` / `message.unpinned` |
| Save / clear draft (client debounce ≥1 s) | `PUT /chats/{chat_id}/draft` | `chat.draft_updated` |
| Vote / retract / close poll | `PUT` / `DELETE /chats/{chat_id}/messages/{message_id}/votes` · `POST …/poll/close` | `poll.updated` |
| Create chat / group | `POST /chats` | `chat.created` |
| Edit chat info / settings | `PATCH /chats/{chat_id}` | `chat.updated` |
| Add / kick member, change role or permissions | `POST` / `DELETE` / `PATCH /chats/{chat_id}/members/...` | `chat.member_added` / `_removed` / `_updated` (+ `message.new` service message) |
| Clear history / delete chat | `DELETE /chats/{chat_id}/history` | `chat.cleared` |
| Mark read (REST fallback for WS `chat.read`) | `PUT /chats/{chat_id}/read-marker` | `chat.read` |
| Edit folders | `POST /folders` · `PATCH` / `DELETE /folders/{folder_id}` · `PUT /folders/order` | `folder.updated` |
| Change notification settings / mute | `PATCH /settings/notifications` (global), `PUT /chats/{chat_id}/notifications` (per-chat mute) | `notification.settings_changed` |
| Update profile / avatar | `PATCH /me` | `user.updated` |
| Add / remove contact | `POST` / `DELETE /contacts/...` | `contact.added` / `contact.removed` |
| Login elsewhere / revoke session | `POST /auth/login`, `DELETE /sessions/{id}` | `session.created` / `session.revoked` |

Sender's other sessions always receive the fan-out too — that is how multi-session
consistency works. Send path end-to-end:

```mermaid
sequenceDiagram
    participant A as Sender session 1
    participant R as REST API
    participant G as WS Gateway
    participant B as Recipients (chat room)
    participant A2 as Sender sessions 2..n
    A->>R: POST /api/v1/chats/{chat_id}/messages {client_msg_id, text}
    R->>R: tx: insert message, seq = chats.last_seq + 1
    R-->>A: 201 Message {id, seq}  — the send ack
    R->>G: Redis pub/sub: message.new
    G-->>B: message.new {message}
    G-->>A2: message.new {message + client_msg_id}
```

---

## 6. Client→Server Event Reference

### 6.1 `chat.typing`

Covers "typing.start" and "typing.stop" via the `is_typing` flag. While composing, the
client re-sends `is_typing: true` every 4 s (matching the rate limit); recipients
auto-expire the indicator 6 s after the last signal, so an explicit `false` is optional
but recommended on composer blur/clear. Sending a message implicitly clears typing
(server emits `is_typing: false` alongside the `message.new` fan-out).

| Field | Type | Description |
|---|---|---|
| `chat_id` | uuid | Target chat; sender must be a member with `can_send_messages`. |
| `is_typing` | boolean | `true` = typing/refresh; `false` = stopped. |

```json
{ "chat_id": "019f2a6c-c800-7c3a-9f1e-4b2d8a11aa01", "is_typing": true }
```

**Ack**: `{"ok": true}` — also returned when the event was rate-limit-dropped (drops
are silent per foundation §6.6).
**Errors**: `CHAT_ACCESS_DENIED` (not a member / blocked), `VALIDATION_FAILED`.

### 6.2 `chat.read`

Advances the caller's ReadMarker. Server applies `last_read_seq =
max(current, payload)` — monotonic, so races and replays are harmless. Fans out as S→C
`chat.read` (§7.13). REST `PUT /chats/{chat_id}/read-marker` is the equivalent fallback
(used by the service worker when no socket is open).

| Field | Type | Description |
|---|---|---|
| `chat_id` | uuid | Chat being read. |
| `last_read_seq` | int64 | Highest `seq` now read; must be ≤ chat's `last_seq`. |

```json
{ "chat_id": "019f2a6c-c800-7c3a-9f1e-4b2d8a11aa01", "last_read_seq": 1042 }
```

**Ack**: `{"ok": true, "last_read_seq": 1042}` (the post-merge value; may exceed the
sent value if another session read further).
**Errors**: `CHAT_ACCESS_DENIED`, `VALIDATION_FAILED` (`last_read_seq` > `last_seq`).

### 6.3 `sync.request`

Requests inline gap backfill (§4.2). One `sync.batch` is emitted per accepted request.

| Field | Type | Description |
|---|---|---|
| `chats` | array, 1–50 items | Chats with detected gaps. |
| `chats[].chat_id` | uuid | Chat to backfill. |
| `chats[].have_seq` | int64 ≥ 0 | Highest contiguous `seq` the client holds (0 = nothing cached). |

```json
{ "chats": [
    { "chat_id": "019f2a6c-c800-7c3a-9f1e-4b2d8a11aa01", "have_seq": 1030 },
    { "chat_id": "019f2a6c-d411-7b02-8c55-77e0c2b4f402", "have_seq": 0 }
] }
```

**Ack**: `{"ok": true}` (batch follows as a separate event).
**Errors**: `RATE_LIMITED` (>6/min), `VALIDATION_FAILED` (>50 chats),
`CHAT_ACCESS_DENIED` (per-chat: non-member chats are returned in the batch with
`full_refetch: true` and no messages rather than failing the whole request — the client
then discovers the membership loss via REST).

---

## 7. Server→Client Event Reference

### 7.1 `sync.state`

Emitted once, immediately after every successful handshake.

| Field | Type | Description |
|---|---|---|
| `ts` | timestamp | Server time of emit. |
| `session_id` | uuid | The session this socket is bound to. |
| `chats` | array | One digest per chat the user belongs to (all of them; ≤500). |
| `chats[].chat_id` | uuid | Chat id. |
| `chats[].last_seq` | int64 | Current highest assigned `seq`. |
| `chats[].unread_count` | int32 | Visible messages with `seq > last_read_seq`. |
| `chats[].unread_mentions` | int32 | Unread messages mentioning the user. |
| `presence` | array | Online snapshot for users sharing ≥1 chat (≤200 entries). |
| `presence[].user_id` | uuid | User. |
| `presence[].online` | boolean | ≥1 active socket. |
| `presence[].last_seen_at` | timestamp\|null | `null` while online or hidden by privacy settings. |
| `truncated` | boolean | `true` ⇒ digest incomplete; refetch chat list via REST (§4.3). |

```json
{
  "ts": "2026-07-03T12:34:56.789Z",
  "session_id": "019f2a6c-b100-7e88-a001-3c9d5e21cc07",
  "chats": [
    { "chat_id": "019f2a6c-c800-7c3a-9f1e-4b2d8a11aa01",
      "last_seq": 1042, "unread_count": 3, "unread_mentions": 1 }
  ],
  "presence": [
    { "user_id": "019f2a6c-a020-7d19-b3aa-8812ef90dd15",
      "online": true, "last_seen_at": null }
  ],
  "truncated": false
}
```

### 7.2 `sync.batch`

Response to `sync.request` (§4.2). Messages ascending by `seq`; caps: ≤50/chat,
≤200 total.

| Field | Type | Description |
|---|---|---|
| `ts` | timestamp | Emit time. |
| `chats` | array | Same order as the request. |
| `chats[].chat_id` | uuid | Chat. |
| `chats[].messages` | Message[] | Gap messages in current state (edits/deletes/reactions applied). Empty when `full_refetch`. |
| `chats[].latest_seq` | int64 | Chat's `last_seq` at batch time (client's new sync target). |
| `chats[].has_more` | boolean | Truncated at the cap; continue via REST `after_seq`. |
| `chats[].full_refetch` | boolean | Gap too large (>50) or access lost; use REST instead. |

```json
{
  "ts": "2026-07-03T12:34:57.120Z",
  "chats": [
    { "chat_id": "019f2a6c-c800-7c3a-9f1e-4b2d8a11aa01",
      "messages": [ { "id": "019f2a6c-e001-7aa0-9b1c-55d2e8f3ab10",
                      "chat_id": "019f2a6c-c800-7c3a-9f1e-4b2d8a11aa01",
                      "seq": 1031, "sender_id": "019f2a6c-a020-7d19-b3aa-8812ef90dd15",
                      "type": "text", "text": "brunch sunday?", "entities": [],
                      "reactions": [], "edited_at": null, "deleted_at": null,
                      "created_at": "2026-07-03T12:20:11.402Z" } ],
      "latest_seq": 1042, "has_more": true, "full_refetch": false },
    { "chat_id": "019f2a6c-d411-7b02-8c55-77e0c2b4f402",
      "messages": [], "latest_seq": 9210, "has_more": false, "full_refetch": true }
  ]
}
```

### 7.3 `message.new`

New message visible in a chat (includes service messages, `type: "service"`, and
scheduled messages at publish time — `seq` is assigned only then, foundation §4.2(6)).

| Field | Type | Description |
|---|---|---|
| `ts` | timestamp | Emit time. |
| `chat_id` | uuid | Chat. |
| `message` | Message | Full object (§5.1), including `seq`. `client_msg_id` present only on sender's own sessions. |
| `silent` | boolean | `true` for silent sends (F-MSG-20, P1) — suppress notification/sound. |

```json
{
  "ts": "2026-07-03T12:35:02.331Z",
  "chat_id": "019f2a6c-c800-7c3a-9f1e-4b2d8a11aa01",
  "message": {
    "id": "019f2a6c-e2b0-7cd4-8e02-91a4c6d7ef22",
    "chat_id": "019f2a6c-c800-7c3a-9f1e-4b2d8a11aa01",
    "seq": 1043,
    "sender_id": "019f2a6c-a020-7d19-b3aa-8812ef90dd15",
    "type": "text",
    "text": "who's in for brunch?",
    "entities": [],
    "reply_to_message_id": null,
    "attachments": [],
    "reactions": [],
    "edited_at": null,
    "deleted_at": null,
    "created_at": "2026-07-03T12:35:02.310Z"
  },
  "silent": false
}
```

**Client handling**: upsert by `(chat_id, seq)`; if `client_msg_id` matches a pending
optimistic message, reconcile it instead of inserting. If `seq` is not contiguous with
the local head, treat as gap ⇒ `sync.request` (§8.2).

### 7.4 `message.edited`

| Field | Type | Description |
|---|---|---|
| `ts` | timestamp | Emit time. |
| `chat_id` | uuid | Chat. |
| `message` | Message | Full updated object; `edited_at` set. `seq` unchanged. |

Upsert by `(chat_id, seq)` — identical handling to `message.new`, which is what makes
at-least-once delivery safe.

### 7.5 `message.deleted`

Covers delete-for-everyone (room-wide) and delete-for-me (own sessions only).

| Field | Type | Description |
|---|---|---|
| `ts` | timestamp | Emit time. |
| `chat_id` | uuid | Chat. |
| `message_ids` | uuid[], 1–100 | Deleted messages (batch deletes send one event). |
| `for_everyone` | boolean | `true`: tombstone for all members. `false`: hide locally (recipient is the actor's own sessions). |

```json
{ "ts": "2026-07-03T12:36:10.005Z",
  "chat_id": "019f2a6c-c800-7c3a-9f1e-4b2d8a11aa01",
  "message_ids": ["019f2a6c-e2b0-7cd4-8e02-91a4c6d7ef22"],
  "for_everyone": true }
```

Tombstones keep their `seq` (foundation §4.2(4)) — clients render "message deleted" or
collapse, but never renumber. Auto-delete-timer expiry (F-CHAT-12, P1) reuses this
event with `for_everyone: true`.

### 7.6 `message.reactions_updated`

Emitted after any reaction add/remove (REST `PUT`/`DELETE .../reaction`). Carries the
**complete** current summary — idempotent replacement, no add/remove deltas on the wire.

| Field | Type | Description |
|---|---|---|
| `ts` | timestamp | Emit time. |
| `chat_id` | uuid | Chat. |
| `message_id` | uuid | Message. |
| `reactions` | array | Full summary; empty array = no reactions left. |
| `reactions[].emoji` | string | Unicode emoji, or `custom:{sticker_id}` for custom emoji (P1). |
| `reactions[].count` | int32 | Total for this emoji. |
| `reactions[].user_ids` | uuid[] | All reactors (bounded by the 200-member cap; 1 reaction per user per message). |

```json
{ "ts": "2026-07-03T12:36:40.220Z",
  "chat_id": "019f2a6c-c800-7c3a-9f1e-4b2d8a11aa01",
  "message_id": "019f2a6c-e001-7aa0-9b1c-55d2e8f3ab10",
  "reactions": [
    { "emoji": "👍", "count": 3,
      "user_ids": ["019f2a6c-a020-7d19-b3aa-8812ef90dd15",
                   "019f2a6c-a021-7e2b-b4c1-99a3d0e1ff26",
                   "019f2a6c-a022-7f3c-85d2-aab4e1f200f7"] }
  ] }
```

### 7.7 `message.pinned` / `message.unpinned`

Fan-out for pin changes (single pin in P0; up to 100 pins per chat with the same events
in P1, F-MSG-16). A service `message.new` ("Alice pinned a message") accompanies pins.

| Field | Type | `message.pinned` | `message.unpinned` |
|---|---|---|---|
| `ts` | timestamp | ✓ | ✓ |
| `chat_id` | uuid | ✓ | ✓ |
| `message_id` | uuid | ✓ | ✓ |
| `pinned_by` | uuid | ✓ | — |

```json
{ "ts": "2026-07-03T12:37:00.481Z",
  "chat_id": "019f2a6c-c800-7c3a-9f1e-4b2d8a11aa01",
  "message_id": "019f2a6c-e001-7aa0-9b1c-55d2e8f3ab10",
  "pinned_by": "019f2a6c-a020-7d19-b3aa-8812ef90dd15" }
```

### 7.8 `chat.created`

Sent to each initial member's `user:{user_id}` room when a chat/group is created or
when a private chat receives its first message (private chats are created idempotently
by F-CHAT-2). Sockets of all members are joined to the new `chat:{chat_id}` room before
emit.

| Field | Type | Description |
|---|---|---|
| `ts` | timestamp | Emit time. |
| `chat` | Chat | Full chat object. |
| `member` | ChatMember | The **recipient's own** membership row (role, permissions). |

### 7.9 `chat.updated`

Partial update: always `chat_id` + `ts`, plus **only the changed** Chat fields
(`title`, `description`, `avatar`, `member_count`, `slow_mode_s`, `auto_delete_ttl_s`, …).
Apply last-write-wins by `ts` (§8.4).

```json
{ "ts": "2026-07-03T12:38:15.900Z",
  "chat_id": "019f2a6c-c800-7c3a-9f1e-4b2d8a11aa01",
  "title": "Brunch Club 🍳",
  "slow_mode_s": 30 }
```

### 7.10 `chat.member_added` / `chat.member_removed` / `chat.member_updated`

Membership fan-out; each is usually paired with a service `message.new`.

| Event | Fields |
|---|---|
| `chat.member_added` | `ts`, `chat_id`, `member` (ChatMember), `added_by` (uuid; equals `member.user_id` for invite-link joins) |
| `chat.member_removed` | `ts`, `chat_id`, `user_id`, `removed_by` (uuid; equals `user_id` when the member left voluntarily) |
| `chat.member_updated` | `ts`, `chat_id`, `member` (ChatMember with new role/permissions/restrictions) |

The added member's sockets join the room before `chat.member_added` is emitted; the
removed member's sockets leave the room first and receive `chat.member_removed` via
`user:{user_id}`. A client receiving `chat.member_removed` for itself drops the chat
from its list (history retention per F-CHAT-7 rules).

### 7.11 `chat.cleared`

History cleared (own action, other-party "delete for both" in a private chat, or
instance-admin action).

| Field | Type | Description |
|---|---|---|
| `ts` | timestamp | Emit time. |
| `chat_id` | uuid | Chat. |
| `up_to_seq` | int64 | Purge local cache for `seq ≤ up_to_seq`. |

### 7.12 `chat.typing` (S→C)

| Field | Type | Description |
|---|---|---|
| `ts` | timestamp | Emit time. |
| `chat_id` | uuid | Chat. |
| `user_id` | uuid | Who is typing (never the recipient themself). |
| `is_typing` | boolean | Indicator on/off. |

Ephemeral, droppable under backpressure (§9), auto-expires client-side after 6 s.
Suppressed toward users the typist blocked / who blocked the typist.

### 7.13 `chat.read` (S→C)

| Field | Type | Description |
|---|---|---|
| `ts` | timestamp | Emit time. |
| `chat_id` | uuid | Chat. |
| `user_id` | uuid | Whose read marker moved. |
| `last_read_seq` | int64 | New marker value. |

Recipients use it two ways: (a) other members render read state on **own** messages
with `seq ≤ last_read_seq` (delivery states are sent → read, deviation D10); (b) the
reader's own other sessions clear unread badges. In channels and `saved` chats, fan-out
goes to the reader's own sessions only. Apply as `max()` merge — out-of-order arrivals
are harmless.

### 7.14 `chat.draft_updated`

Own sessions only. The session that issued the REST draft write also receives it (and
ignores it by comparing `updated_at`).

| Field | Type | Description |
|---|---|---|
| `ts` | timestamp | Emit time. |
| `chat_id` | uuid | Chat. |
| `draft` | Draft \| null | Full draft state; `null` = draft cleared. |

```json
{ "ts": "2026-07-03T12:40:03.115Z",
  "chat_id": "019f2a6c-c800-7c3a-9f1e-4b2d8a11aa01",
  "draft": { "chat_id": "019f2a6c-c800-7c3a-9f1e-4b2d8a11aa01",
             "text": "ok so about satur",
             "entities": [], "reply_to_message_id": null,
             "updated_at": "2026-07-03T12:40:03.101Z" } }
```

### 7.15 `user.presence_changed`

Throttled to ≥30 s per subject user; respects privacy settings and blocks (suppressed
entirely toward blocked/blocking users; `last_seen_at` nulled when hidden).

| Field | Type | Description |
|---|---|---|
| `ts` | timestamp | Emit time. |
| `user_id` | uuid | Subject. |
| `online` | boolean | Presence. |
| `last_seen_at` | timestamp \| null | Set when `online: false`; `null` if hidden. |

### 7.16 `user.updated`

Partial: always `ts` + `user_id`, plus only changed public fields (`username`,
`display_name`, `bio`, `avatar`, `accent_color`, `is_bot`, `deleted` — account soft
deletion arrives as `deleted: true` + anonymized fields).

### 7.17 `contact.added` / `contact.removed`

Own sessions only.

| Event | Fields |
|---|---|
| `contact.added` | `ts`, `contact` `{user_id, alias, added_at}` |
| `contact.removed` | `ts`, `user_id` |

### 7.18 `session.created` / `session.revoked`

Own sessions only (F-AUTH-9/10 UX: "new login" toast, live session list).

| Event | Fields |
|---|---|
| `session.created` | `ts`, `session` `{id, device_label, ip, created_at}` |
| `session.revoked` | `ts`, `session_id` |

If `session_id` equals the receiving socket's own session, the server emits the event,
then disconnects that socket with code **4002** (§10); the client wipes local state for
that session and returns to login. Other sessions just refresh their session list.

### 7.19 `notification.settings_changed`

Own sessions only; keeps mute state and notification preferences consistent across
sessions and lets the service worker respect mutes without a REST poll.

| Field | Type | Description |
|---|---|---|
| `ts` | timestamp | Emit time. |
| `chat_id` | uuid \| null | `null` = global scope (NotificationSetting semantics). |
| `settings` | object | `{muted_until: timestamp\|null, show_previews: bool, sound: bool}` — full new state for the scope. |

```json
{ "ts": "2026-07-03T12:41:20.552Z",
  "chat_id": "019f2a6c-c800-7c3a-9f1e-4b2d8a11aa01",
  "settings": { "muted_until": "2026-07-03T20:41:20.000Z",
                "show_previews": true, "sound": false } }
```

### 7.20 `error`

Asynchronous protocol error for the affected socket — used where no ack channel exists
(server-initiated conditions). When `disconnect_code` is present, the server disconnects
immediately after emitting.

| Field | Type | Description |
|---|---|---|
| `ts` | timestamp | Emit time. |
| `code` | string | Canonical error constant (foundation §6.2) or `SLOW_CONSUMER` / `SERVER_SHUTDOWN` / `CONNECTION_REPLACED`. |
| `detail` | string | Human-readable (English, not for end-user display). |
| `disconnect_code` | int \| absent | Pigeon close code (§10) when a disconnect follows. |
| `retry_after_s` | int \| absent | Reconnect/retry hint (e.g. 5 for `SERVER_SHUTDOWN`). |

```json
{ "ts": "2026-07-03T12:42:00.000Z",
  "code": "SERVER_SHUTDOWN",
  "detail": "gateway restarting for deploy",
  "disconnect_code": 4100,
  "retry_after_s": 5 }
```

### 7.21 `folder.updated` (P1)

Own sessions only. Always the **full** folder list (≤10 folders) — replaces local
state wholesale; no per-folder deltas.

| Field | Type | Description |
|---|---|---|
| `ts` | timestamp | Emit time. |
| `folders` | ChatFolder[] | `{id, name, position, include_rules, exclude_rules, chat_ids[]}` each. |

### 7.22 `poll.updated` (P1)

Emitted on vote, vote retraction, and poll close (REST-triggered). Full results state —
idempotent replacement.

| Field | Type | Description |
|---|---|---|
| `ts` | timestamp | Emit time. |
| `chat_id` | uuid | Chat. |
| `message_id` | uuid | The poll's message. |
| `poll` | object | `{poll_id, closed, total_voters, options: [{option_id, votes, voter_ids?}]}`; `voter_ids` present only for **public** (non-anonymous) polls. Quiz correct-option reveal follows F-MSG-18 rules. |

### 7.23 `call.*` events (P2 — sketch)

Signaling only; **media never crosses this socket**. Flow: caller `POST /api/v1/calls`
→ REST returns a LiveKit room + join token → callees get `call.ringing` on
`user:{user_id}` (all sessions ring, F-CALL-7) → answer/decline via REST → lifecycle
fan-out below → participants exchange media directly with the LiveKit SFU. Detailed
schemas land in v0.2 of this doc alongside the P2 build.

| Event | Audience | Key fields |
|---|---|---|
| `call.ringing` | callee(s) `user:{user_id}` | `ts`, `chat_id`, `call` `{id, kind: voice\|video, initiated_by, livekit_room}` |
| `call.answered` | ringing sessions + participants | `ts`, `call_id`, `user_id` (stops local ringing everywhere) |
| `call.declined` | same | `ts`, `call_id`, `user_id` |
| `call.ended` | participants + ringing sessions | `ts`, `call_id`, `reason` (`completed`\|`missed`\|`declined`\|`failed`, per 07-erd `call_end_reason`; wire hangup→completed, timeout→missed), `duration_s` |
| `call.participant_joined` | `chat:{chat_id}` (group calls) | `ts`, `call_id`, `participant` (CallParticipant) |
| `call.participant_left` | `chat:{chat_id}` | `ts`, `call_id`, `user_id` |

### 7.24 `story.*` events (P2 — sketch)

| Event | Audience | Key fields |
|---|---|---|
| `story.added` | contacts' `user:{user_id}` (privacy-filtered) | `ts`, `story` `{id, user_id, kind: photo\|video, duration_s, expires_at, has_caption}` (media via presigned URL from REST) |
| `story.deleted` | same | `ts`, `story_id` (also emitted at 24 h expiry) |
| `story.viewed` | author's sessions only | `ts`, `story_id`, `view` `{user_id, viewed_at, reaction_emoji}` |

---

## 8. Delivery Guarantees

### 8.1 Semantics summary

| Property | Guarantee |
|---|---|
| S→C delivery | **At-least-once** overall: exactly-once while a socket is healthy, plus re-delivery via `sync.batch`/REST backfill overlapping already-seen state after reconnects. |
| Deduplication | Message-bearing events: idempotent **upsert by `(chat_id, seq)`**. Sender-side: reconcile by `client_msg_id`. State events (reactions, polls, folders, settings, read markers): full-state replacement or monotonic `max()` merges — inherently idempotent. |
| Ordering | Per chat, strictly by `seq` (server emits in `seq` order per chat). **No cross-chat or cross-event-type ordering guarantee**; non-seq events use last-write-wins by `ts` (§8.4). |
| C→S delivery | Ack-confirmed (Socket.IO ack). No ack within 10 s ⇒ client treats the socket as dead (→ Degraded) and, for `chat.read`, falls back to REST. `chat.typing` is fire-and-acknowledge; losses are acceptable. |
| Replay | None. The server never replays past emits; recovery is always state-based (§8.3). |

### 8.2 Live gap detection

If `message.new`/`message.edited` arrives with `seq > local_head + 1` for that chat
(possible after a Redis pub/sub hiccup or a dropped frame), the client does **not**
apply it blindly: it buffers the event, issues `sync.request {have_seq: local_head}`,
and reconciles when the batch arrives. This closes the "silently missing middle
message" failure mode without any server-side sequence tracking per client.

### 8.3 Recovery matrix (what happens to events missed while disconnected)

| Missed event type | Recovered by |
|---|---|
| `message.new` / `message.edited` / `message.deleted` (for everyone) | `seq` backfill: `sync.batch` / REST `after_seq` returns current message state incl. tombstones. |
| `message.deleted` (for me) | Local hides are already local; other-session hides come from REST message fetches marked `hidden` for this user. |
| `message.reactions_updated`, `poll.updated`, pin changes | Embedded in backfilled Message objects; for messages older than the gap window, refetched lazily when scrolled into view + `GET /chats/{chat_id}/pins` on chat open. |
| `chat.read` (others' markers), unread counts | `sync.state` digest (`unread_count`, `unread_mentions`); others' markers refreshed via `GET /chats/{chat_id}/members` on chat open. |
| `chat.created/updated/member_*`, `chat.cleared` | If offline > 60 s: refresh `GET /api/v1/chats`; unknown `chat_id` in `sync.state` triggers targeted fetch (§4.3). |
| `chat.draft_updated`, `folder.updated`, `notification.settings_changed`, `contact.*`, `session.*` | If offline > 60 s: REST refresh of `/me/drafts`, `/folders`, `/settings/notifications`, `/contacts`, `/sessions` (cheap at this scale). |
| `user.presence_changed` | `sync.state.presence` snapshot. |
| `chat.typing` | Dropped by design (ephemeral). |
| `story.*`, `call.*` (P2) | Stories: REST list on resume. Calls: a ring missed while offline becomes a missed-call service message (F-CALL-6); no ring replay. |

### 8.4 Clock and conflict rules

- `ts` is **server** time; clients never use local clocks for ordering.
- For partial-update events (`chat.updated`, `user.updated`) clients keep the latest
  `ts` per `(entity_id)` and discard older arrivals.
- `chat.read` and read markers merge with `max(last_read_seq)`; `sync.state` digests
  overwrite counters wholesale.

---

## 9. Backpressure & Slow Clients

Server-side, per socket, evaluated on every emit:

| Threshold | Condition (whichever hits first) | Action |
|---|---|---|
| **Soft watermark** | > 256 queued events **or** > 512 KiB buffered | Drop **class B** events for this socket: `chat.typing`, `user.presence_changed` (both fully recoverable/ephemeral). Coalesce repeated `chat.updated`/`poll.updated` per entity to the newest. |
| **Hard watermark** | > 1 024 queued events **or** > 2 MiB buffered **or** nothing flushed for 30 s | Emit `error {code: SLOW_CONSUMER, disconnect_code: 4013}`, disconnect. Client reconnects and recovers via sync — guaranteed consistent because recovery is state-based (§8.3). |

Event classes:

| Class | Events | Under pressure |
|---|---|---|
| A (critical) | `sync.*`, `message.*`, `chat.*` (except typing), `session.*`, `error`, `folder.updated`, `poll.updated`, `notification.settings_changed`, `call.*` | Never dropped while connected. |
| B (ephemeral) | `chat.typing`, `user.presence_changed`, `story.viewed` | Droppable/coalescible. |

Rationale: at ~100 connections and friend-group volumes, watermarks should never trip
in normal operation; they exist to protect the gateway from a single wedged mobile
browser on a dead radio link. Trips are counted in Prometheus
(`ws_slow_consumer_disconnects_total`) and alerting is defined in
[docs/10-sla-slo.md](10-sla-slo.md).

C→S flood control: per-event rate limits (§5.2) plus a global cap of **20 C→S events/s
per socket**; exceeding the global cap yields ack `{ok: false, code: "RATE_LIMITED"}`
and, past 3 violations in 60 s, disconnect 4008.

---

## 10. Disconnects & Close Codes

Socket.IO surfaces transport-level disconnects as reason strings; Pigeon-initiated
disconnects are always **preceded by an `error` event carrying `disconnect_code`**
(§7.20), because raw WS close codes are not reliably visible through Socket.IO.

**Socket.IO `disconnect` reasons** (client-observed):

| Reason | Meaning | Client action |
|---|---|---|
| `io server disconnect` | Server called disconnect — a Pigeon `error` event with `disconnect_code` preceded it | Act per code below; auto-reconnect only where indicated. |
| `io client disconnect` | Client closed intentionally (logout, tab close) | None. |
| `ping timeout` | Heartbeat failure (§3.2) | Auto-reconnect (backoff §3.3). |
| `transport close` / `transport error` | Network drop, proxy restart | Auto-reconnect. |

**Pigeon disconnect codes** (in the preceding `error` event):

| Code | Constant | Trigger | Reconnect? |
|---|---|---|---|
| 4001 | `AUTH_EXPIRED` | Session's auth invalidated mid-connection (e.g. password change with "revoke other sessions") | After REST token refresh; if refresh fails → login. |
| 4002 | `SESSION_REVOKED` | This session revoked (F-AUTH-10) or refresh-token reuse detected | **No.** Wipe local session; login screen. |
| 4003 | `ACCOUNT_SUSPENDED` | Instance admin suspended the account (F-ADMIN-5) | No. |
| 4004 | `CONNECTION_REPLACED` | Newer socket connected for the same session (§3.4) | No (the replacement is already live; a stale tab shows "active elsewhere"). |
| 4008 | `RATE_LIMITED` | C→S flood past hard threshold (§9) | Yes, after `retry_after_s`. |
| 4013 | `SLOW_CONSUMER` | Hard backpressure watermark (§9) | Yes, immediately once network recovers. |
| 4100 | `SERVER_SHUTDOWN` | Deploy/maintenance drain | Yes, after `retry_after_s` (default 5) + jitter. |

Deploy drain sequence: gateway stops accepting handshakes → emits
`error {SERVER_SHUTDOWN, retry_after_s: 5}` to all sockets in batches over 3 s →
closes. With ~100 clients on ±50% jitter, reconnect load on the new process is trivial;
each reconnect runs the full sync handshake, so no state is lost across deploys.

---

## 11. Security Notes

| Concern | Control |
|---|---|
| Transport | WSS only; Caddy terminates TLS and proxies `/ws`; plaintext `ws://` is not exposed (deviation D1 context: TLS everywhere instead of MTProto). |
| Handshake auth | Access JWT in `auth.token` (handshake payload, not URL). Signature + `exp` + session (`sid`) validated against the session store; suspended/deleted accounts rejected. |
| Cross-origin | The gateway validates the `Origin` header against the instance origin allowlist and rejects mismatches at handshake. WS auth uses no cookies, so CSWSH yields nothing even if origin checks were bypassed. |
| Room authorization | Rooms are joined **exclusively server-side** from the membership table at connect and on membership events (§3.4). No client-controlled subscribe primitive exists, so there is nothing to enumerate or hijack. |
| Event-level checks (C→S) | Every event re-validates: session still valid (Redis), user is a member of `chat_id`, action-specific permission (`chat.typing` requires `can_send_messages`; restricted members' typing is dropped). Failures return canonical error codes; repeated `CHAT_ACCESS_DENIED` (>10/min) escalates to disconnect 4008 and an AuditLog entry. |
| Fan-out filtering (S→C) | Blocks (F-USER-8) suppress `chat.typing` and `user.presence_changed` between the pair; privacy settings (F-SET-5) filter `last_seen_at`, `story.added` audiences, and presence. Filtering happens server-side before emit — never client-side. |
| Payload minimization | `client_msg_id` only to the sender's sessions; `story.viewed` only to authors; drafts/contacts/sessions/settings only to `user:{user_id}`. Poll `voter_ids` only for public polls. No email addresses, IPs (except own `session.created`), or token material in any event. |
| Session revocation latency | Revocation publishes on Redis; the gateway disconnects the revoked session's socket in < 1 s — a stolen-session window is bounded by seconds, not by JWT TTL. |
| Abuse limits | Handshake 10/min/IP; per-event limits §5.2; global 20 events/s/socket (§9). All enforced in Redis sliding windows, consistent with REST (foundation §6.6). |
| Logging | Connection lifecycle and rejected events are logged to Loki with `user_id`/`session_id` but never payload text; moderation-relevant enforcement writes AuditLog rows (F-ADMIN-6). |

---

## 12. Open Questions

1. **`sync.request`/`sync.batch` extend foundation §6.3**, which lists only `sync.state`
   and describes gap backfill "via REST". This document adds the bounded WS fast path
   (§4.2) for NFR-3 headroom. Proposal: ratify both events into the foundation §6.3
   canonical list in v0.2, or strike them here and go REST-only.
2. **`notification.settings_changed` and `error` are doc-09 additions** not present in
   the foundation event list. Both follow the `domain.action` convention (`error`
   excepted — it is a bare name for Socket.IO idiom reasons). Need foundation
   ratification; alternative name `sys.error` if the bare name is rejected.
3. **Drafts over REST only** (foundation names only `chat.typing`/`chat.read` as C→S
   exceptions) means a keystroke-debounced REST `PUT` per draft save (≥1 s debounce).
   If this proves chatty in practice, propose promoting `chat.draft_updated` to a C→S
   exception in foundation v0.2.
4. **Dual write path for read markers** (WS `chat.read` + REST `PUT .../read-marker`)
   is deliberate (service-worker fallback), but doc 08 must mark the REST endpoint as
   the fallback of the same operation to avoid divergent semantics.
5. **`message.deleted` lacks a `reason` field.** Auto-delete-timer expiry (F-CHAT-12,
   P1) and moderation deletes are indistinguishable from user deletes on the wire.
   Proposal for P1: optional `reason` ∈ `user` | `auto_delete` | `moderation`.
6. **Presence throttle (≥30 s, foundation §6.3) vs UX**: a user flapping online/offline
   can appear online up to 30 s after disconnecting. Accepted for P0; revisit if the
   friend group complains.
7. **Polling fallback**: keeping Socket.IO long-polling enabled aids hostile-proxy
   environments but widens the surface (sticky sessions irrelevant on one node).
   Decision here is to keep it; flag for the security review in
   [docs/11-security.md](11-security.md).
8. **`sync.state` at ~500-chat cap** is unreachable at 30 users; if federation or
   larger instances ever appear (out of scope today), the connect-time digest becomes
   the first scaling bottleneck to redesign.

---

*End of Realtime WebSocket Protocol v0.1. Changes to event names or directions require
a change request against docs/00-foundation.md §6.3 first.*
