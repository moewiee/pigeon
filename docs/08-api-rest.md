# REST API Reference

| Field   | Value  |
|---------|--------|
| Version | 0.1    |
| Status  | Draft  |
| Date    | 2026-07-03 |
| Product | Pigeon |

This document is the human-readable reference for the Pigeon REST API. It is paired with
the machine-readable [`api/openapi.yaml`](../api/openapi.yaml) (OpenAPI 3.1, full P0
surface). It follows [docs/00-foundation.md](00-foundation.md) §6.2 verbatim: resource
roots, error codes, pagination, and limits are the canonical ones. Realtime fan-out
(everything the client *receives* after these calls succeed) is specified in
[docs/09-api-realtime.md](09-api-realtime.md); entity attributes in
[docs/07-erd.md](07-erd.md); rate-limit values in foundation §6.6.

---

## Table of Contents

1. [Conventions](#1-conventions)
   1.1 [Base URL & versioning](#11-base-url--versioning) · 1.2 [Authentication](#12-authentication) ·
   1.3 [Errors](#13-errors) · 1.4 [Pagination](#14-pagination) · 1.5 [Idempotency](#15-idempotency) ·
   1.6 [Rate limiting](#16-rate-limiting) · 1.7 [Data conventions](#17-data-conventions)
2. [Shared object representations](#2-shared-object-representations)
3. [Auth & sessions](#3-auth--sessions)
4. [Registration invites](#4-registration-invites)
5. [Users, contacts & blocks](#5-users-contacts--blocks)
6. [Chats & per-chat state](#6-chats--per-chat-state)
7. [Messages](#7-messages)
8. [Polls & quizzes (P1)](#8-polls--quizzes-p1)
9. [Media uploads & downloads](#9-media-uploads--downloads)
10. [Groups: members, permissions, invite links](#10-groups-members-permissions-invite-links)
11. [Channels (P1)](#11-channels-p1)
12. [Chat folders (P1)](#12-chat-folders-p1)
13. [Stickers, GIFs & custom emoji (P1)](#13-stickers-gifs--custom-emoji-p1)
14. [Search](#14-search)
15. [Settings & notifications](#15-settings--notifications)
16. [Push subscriptions](#16-push-subscriptions)
17. [Calls (Phase 2 — reserved)](#17-calls-phase-2--reserved)
18. [Stories (Phase 2 — reserved)](#18-stories-phase-2--reserved)
19. [Bots (Phase 2 — reserved)](#19-bots-phase-2--reserved)
20. [Admin & moderation](#20-admin--moderation)
21. [Endpoint index](#21-endpoint-index)
22. [Open questions](#22-open-questions)

---

## 1. Conventions

### 1.1 Base URL & versioning

All endpoints live under **`/api/v1`** on the instance origin (e.g.
`https://pigeon.example/api/v1`). The version is in the path; only `v1` exists. Paths in
this document omit the prefix. All traffic is HTTPS (Caddy-terminated TLS; deviation D1 —
no MTProto). Content type is `application/json; charset=utf-8` unless stated
(uploads go directly to MinIO via presigned URLs, §9).

### 1.2 Authentication

Two credentials, per foundation §6.2:

| Credential | Carrier | TTL | Notes |
|---|---|---|---|
| Access token (JWT) | `Authorization: Bearer <jwt>` header | 15 min | Also used in the WS handshake (`auth.token`). Claims include `sub` (user_id), `sid` (session_id), `exp`. |
| Refresh token | httpOnly cookie **`pigeon_rt`**, `Secure`, `SameSite=Strict`, `Path=/api/v1/auth` | 30 days, **rotating** | Rotated on every `POST /auth/refresh`. Presenting a superseded token = reuse → the whole Session is revoked (`SESSION_REVOKED`). |

Every endpoint below requires a valid access token unless marked **Auth: none** or
**Auth: refresh cookie**. A missing/expired/invalid token yields `401 UNAUTHORIZED`; a
token whose session was revoked yields `401 SESSION_REVOKED` (client must log out); a
suspended account yields `403 ACCOUNT_SUSPENDED` on every call.

```mermaid
sequenceDiagram
    autonumber
    participant C as Client (SPA)
    participant A as /api/v1/auth
    participant R as Any /api/v1 resource
    C->>A: POST /auth/login {identifier, password}
    A-->>C: 200 {user, access_token, expires_in 900} + Set-Cookie pigeon_rt (rotating, 30d)
    C->>R: GET /chats  (Authorization: Bearer)
    R-->>C: 200
    Note over C: 15 min later — access token expired
    C->>R: GET /chats
    R-->>C: 401 UNAUTHORIZED
    C->>A: POST /auth/refresh  (pigeon_rt cookie)
    A-->>C: 200 {access_token} + Set-Cookie pigeon_rt (NEW value#59; old one now poisoned)
    C->>R: GET /chats (retry, single-flight)
    R-->>C: 200
    Note over A: Old pigeon_rt presented again → reuse detected → Session revoked, 401 SESSION_REVOKED
```

### 1.3 Errors

All errors are RFC 9457 `application/problem+json`:

```json
{
  "type": "https://pigeon.example/errors/slow-mode-active",
  "title": "Slow mode is active",
  "status": 429,
  "detail": "You can send the next message in 23 seconds.",
  "instance": "/api/v1/chats/0197c9a1-1111-7000-8000-000000000001/messages",
  "code": "SLOW_MODE_ACTIVE",
  "errors": []
}
```

`code` is the machine constant; `errors[]` is present only on `VALIDATION_FAILED` as
`[{"field": "text", "message": "must be at most 4096 UTF-16 code units"}]`. `type` is
always `https://pigeon.example/errors/<kebab-case-of-code>`. 5xx responses use
`code: "INTERNAL"` with no stack traces; `instance` carries a `trace_id` fragment for log
correlation.

**Error code → HTTP status.** The first 20 codes are canonical (foundation §6.2); the
last 8 are **extensions defined by this document** (allowed: doc 08 may extend, never
rename).

| `code` | HTTP | When |
|---|---|---|
| `VALIDATION_FAILED` | 422 | Any request-shape/limit violation (`errors[]` populated). |
| `UNAUTHORIZED` | 401 | Missing/expired/invalid access token or refresh cookie. |
| `INVALID_CREDENTIALS` | 401 | Login failed. Identical body for wrong password vs unknown account (no existence oracle). |
| `TOTP_REQUIRED` | 401 | Password OK, 2FA enabled — call `POST /auth/login/totp`. |
| `TOTP_INVALID` | 401 | Wrong/expired TOTP or recovery code. |
| `SESSION_REVOKED` | 401 | Session revoked (incl. refresh-token reuse detection). Client must log out. |
| `FORBIDDEN` | 403 | Authenticated but not allowed (role/permission/privacy). |
| `NOT_FOUND` | 404 | Resource absent **or** hidden from this user (indistinguishable by design). |
| `CONFLICT` | 409 | Uniqueness/state conflict (duplicate username, already-member, …). |
| `RATE_LIMITED` | 429 | Foundation §6.6 limit hit; see `Retry-After`. |
| `INVITE_INVALID` | 422 | Registration invite code unknown/expired/exhausted/revoked. |
| `CHAT_ACCESS_DENIED` | 403 | Not an active member of the chat (or membership lacks the needed flag). |
| `MEMBER_LIMIT_REACHED` | 409 | Adding members would exceed 200. |
| `SLOW_MODE_ACTIVE` | 429 | Per-member send interval not yet elapsed (P1). |
| `EDIT_WINDOW_EXPIRED` | 403 | Edit attempted > 48 h after send. |
| `DELETE_WINDOW_EXPIRED` | 403 | Delete-for-everyone > 48 h (non-admin). |
| `FILE_TOO_LARGE` | 413 | Declared or actual size > 2 GiB (or per-kind limit). |
| `UNSUPPORTED_MEDIA_TYPE` | 415 | Sniffed content type contradicts declaration or is disallowed for the kind. |
| `USER_BLOCKED` | 403 | Target blocked you, or you blocked them, for the attempted action. |
| `ACCOUNT_SUSPENDED` | 403 | Instance admin suspended the account. |
| `UPLOAD_INCOMPLETE` † | 409 | `complete` called with missing/mismatched parts. |
| `PIN_LIMIT_REACHED` † | 409 | > 5 pinned chats (main list or folder) or > 100 pinned messages. |
| `FOLDER_LIMIT_REACHED` † | 409 | > 10 folders or > 200 chats in one folder. |
| `POLL_CLOSED` † | 409 | Vote/retract on a closed poll. |
| `SCHEDULE_LIMIT_REACHED` † | 409 | > 100 scheduled messages in one chat. |
| `INVITE_LINK_INVALID` † | 422 | Chat invite link unknown/expired/revoked/exhausted. |
| `OWNERSHIP_TRANSFER_REQUIRED` † | 409 | Owner tried to leave a group/channel without transferring ownership. |
| `SELF_ACTION_INVALID` † | 422 | Action targets yourself where that is meaningless (contact/block/private-chat self). |

† extension codes owned by this document.

**Standard error set** (applies to every authenticated endpoint; not repeated per
endpoint below): `401 UNAUTHORIZED`, `401 SESSION_REVOKED`, `403 ACCOUNT_SUSPENDED`,
`422 VALIDATION_FAILED`, `429 RATE_LIMITED`. Endpoint sections list only *additional*
errors.

### 1.4 Pagination

Cursor-based everywhere; **no offset pagination** (foundation §6.2).

- Request: `?limit=<1..100>` (default **50**) `&cursor=<opaque base64>`.
- Response envelope: `{"items": [...], "next_cursor": "b64…" | null}`. `null` = end.
- Cursors are opaque, single-collection, and expire only if the underlying keyset does;
  clients must not parse them.
- **Message history** additionally supports seq-anchored parameters (mutually exclusive
  with `cursor`): `before_seq=<n>` (older messages, descending fetch), `after_seq=<n>`
  (newer, used by gap recovery), and `around_seq=<n>` (≈`limit/2` on each side; used by
  jump-to-message/unread divider — added here per docs/04-fsd.md §3.4).

### 1.5 Idempotency

| Mechanism | Applies to | Contract |
|---|---|---|
| `client_msg_id` (body field, client-generated UUIDv7, unique per chat) | `POST /chats/{chat_id}/messages`, `POST /chats/{chat_id}/messages/forward` (one per forwarded message) | A retry with the same `client_msg_id` returns **200 with the original Message** (not 201, never a duplicate). Enforced by unique index `(chat_id, client_msg_id)`. |
| **`Idempotency-Key`** request header (any string ≤ 128 chars, UUIDv7 recommended) | All other unsafe endpoints (`POST`/`PATCH`/`DELETE`) — optional | First response is cached in Redis for **24 h** scoped to `(session_id, method, path, key)`. A retry replays the stored status + body and adds `Idempotency-Replayed: true`. A reuse with a *different* body → `409 CONFLICT`. |
| Natural idempotency | All `PUT` endpoints (reaction, read marker, pin, block, mute…) | Safe to retry unconditionally; state converges. |

### 1.6 Rate limiting

Limits are the canonical foundation §6.6 values, enforced in Redis (sliding window).
Every endpoint belongs to `rest.global` (300 req/min per session, burst 50/10 s) **plus**
at most one specific class:

| Rate class | Limit | Scope |
|---|---|---|
| `rest.global` | 300/min + burst 50/10 s | session |
| `msg.send` | 20/min per chat and 60/min global (a forward batch counts as N) | user(+chat) |
| `media.upload` | 30 files / 10 min | user |
| `auth.login` | 5 fails/15 min → 15 min lockout; 20/h per IP | account; IP |
| `auth.register` | 5/h | IP |
| `auth.reset` | 3/h | account |
| `reaction.set` | 30/min | user |
| `search` | 30/min | user |
| `bot.api` (P2) | 30 req/s per bot; 20 msg/min per chat | bot |

Response headers (this document's extension; values reflect the *most constrained* class
that was evaluated):

```
RateLimit-Limit: 300
RateLimit-Remaining: 287
RateLimit-Reset: 42        ← seconds until window relaxes
```

On `429`: `Retry-After: <seconds>` plus problem body with `code: "RATE_LIMITED"`
(or `SLOW_MODE_ACTIVE` for slow mode).

### 1.7 Data conventions

- **IDs**: UUIDv7, lowercase hyphenated strings. Examples in this doc use abbreviated
  `0197…` forms for readability; real payloads carry full 36-char UUIDs.
- **Field names**: `snake_case` (matches docs/07-erd.md columns).
- **Timestamps**: ISO 8601 UTC with milliseconds — `2026-07-03T12:34:56.789Z`.
- **`seq`**: per-chat monotonic `BIGINT` serialized as JSON number (starts at 1; safe
  within JS integer range at this scale).
- **Text lengths** are counted in UTF-16 code units (message 4,096; caption 1,024;
  draft 4,096).
- Unknown request fields are rejected (`VALIDATION_FAILED`); unknown *response* fields
  must be tolerated by clients (forward compatibility).
- `DELETE` and side-effect-only endpoints return **`204 No Content`** unless a body is
  documented.

---

## 2. Shared object representations

Canonical JSON shapes reused across endpoints. Attribute source of truth:
docs/07-erd.md.

**User** (public view; privacy settings may null `last_seen_at` / `avatar` per F-SET-5):

```json
{
  "id": "0197c8f0-1111-7000-8000-0000000000aa",
  "username": "dana",
  "display_name": "Dana K",
  "bio": "coffee, code, climbing",
  "avatar": {"attachment_id": "0197c8f0-2222-7000-8000-0000000000ab", "blurhash": "LEHV6nWB2yk8"},
  "is_bot": false,
  "online": true,
  "last_seen_at": null,
  "is_contact": true,
  "is_blocked": false,
  "accent_color": 3,
  "deleted": false
}
```

**Chat** (list/detail view; `membership` is the caller's own ChatMember + read state):

```json
{
  "id": "0197c9a1-1111-7000-8000-000000000001",
  "type": "group",
  "title": "Design crew",
  "description": "pixels & pedantry",
  "avatar": {"attachment_id": "0197…", "blurhash": "L6Pj0^i_.A"},
  "peer": null,
  "member_count": 7,
  "last_seq": 812,
  "last_message": { "…": "Message (summary fields)" },
  "unread_count": 4,
  "unread_mentions": 1,
  "membership": {
    "role": "member",
    "permissions": {"can_send_messages": true, "can_send_media": true, "can_add_members": true,
                    "can_pin_messages": false, "can_change_info": false, "can_delete_messages": false,
                    "can_ban_members": false, "can_manage_calls": false, "can_post": false,
                    "can_manage_links": false},
    "joined_at": "2026-05-01T09:00:00.000Z",
    "last_read_seq": 808,
    "unread_flag": false,
    "muted_until": null,
    "muted_forever": false,
    "pin_position": null,
    "is_archived": false,
    "cleared_up_to_seq": 0
  },
  "draft": {"text": "see you a", "entities": [], "reply_to_message_id": null,
            "updated_at": "2026-07-03T11:58:02.120Z"},
  "pinned_message_id": "0197c9a1-9999-7000-8000-00000000004d",
  "slow_mode_s": null,
  "auto_delete_ttl_s": null,
  "created_at": "2026-05-01T09:00:00.000Z"
}
```

For `type: "private"`, `peer` is the other participant's **User** and
`title`/`avatar` are `null` (clients render the peer). `type` ∈
`private | group | channel | saved` (foundation §4.2.1).

**Message**:

```json
{
  "id": "0197c9a2-6f01-7000-8000-000000000313",
  "chat_id": "0197c9a1-1111-7000-8000-000000000001",
  "seq": 813,
  "sender_id": "0197c8f0-1111-7000-8000-0000000000aa",
  "type": "text",
  "text": "lunch at @finn's?",
  "entities": [{"type": "mention", "offset": 9, "length": 5,
                "user_id": "0197c8f0-3333-7000-8000-0000000000ac"}],
  "attachments": [],
  "reply_to": {"message_id": "0197c9a2-5a00-7000-8000-000000000311", "seq": 811,
               "sender_id": "0197c8f0-3333-7000-8000-0000000000ac",
               "excerpt": "anyone free at noon?", "type": "text"},
  "forward_from": null,
  "thread_root_id": null,
  "reply_count": 0,
  "link_preview": null,
  "reactions": [{"emoji": "👍", "count": 3, "me": true}],
  "views": null,
  "is_pinned": false,
  "silent": false,
  "scheduled_at": null,
  "edited_at": null,
  "deleted_at": null,
  "client_msg_id": "0197c9a2-5e8e-7cc3-9f6a-2b1de0a1b111",
  "created_at": "2026-07-03T12:01:14.221Z"
}
```

- `type` ∈ `text | media | voice | video_note | sticker | gif | poll | location | contact | call | service` (§4.2.3).
- `entities[].type` ∈ `bold | italic | underline | strikethrough | spoiler | code | pre | link | mention | custom_emoji` (`link` adds `url`; `mention` adds `user_id`; `custom_emoji` adds `sticker_id`, P1).
- `forward_from`: `{user_id, display_name, chat_id, message_id, forwarded_at}` — `user_id`/`chat_id` nullable when origin is inaccessible.
- Tombstone (deleted for everyone): `type` is preserved but `text: null`, `entities: []`, `attachments: []`, and `deleted_at` is set; `seq` remains (foundation §4.2.4).
- `client_msg_id` is echoed **only to its sender** (own sessions); others receive `null`.
- Service messages (`type: "service"`) carry `service: {action, actor_id, target_user_id?, old_title?, new_title?, message_id?}` with `action` ∈ `chat_created | member_joined | member_left | member_added | member_removed | title_changed | avatar_changed | message_pinned | call_ended | auto_delete_changed`.

**Attachment**:

```json
{
  "id": "0197c9a2-7abc-7000-8000-000000000501",
  "kind": "photo",
  "file_name": "IMG_2041.jpg",
  "content_type": "image/jpeg",
  "size_bytes": 2483911,
  "width": 4032, "height": 3024,
  "duration_s": null,
  "blurhash": "LKO2?U%2Tw=w]~RBVZRi};RPxuwH",
  "waveform": null,
  "album_position": null,
  "state": "ready",
  "variants": ["thumb", "medium", "full"],
  "sticker": null
}
```

`kind` ∈ `photo | video | file | voice | video_note | sticker | gif`. `state` ∈
`uploading | processing | ready | blocked`. Variant bytes are fetched via
`GET /media/{attachment_id}/{variant}` (§9.5); `variants` lists what exists now (grows as
the worker finishes). Voice adds `waveform` (base64, 100 uint8 RMS buckets).

**Session**, **Invite**, **ChatInviteLink**, **ChatFolder**, **Poll**,
**NotificationSettings** shapes appear inline in their sections.

---

## 3. Auth & sessions

Module: AUTH. Features F-AUTH-1…12. All `/auth/*` endpoints accept and set the
`pigeon_rt` cookie (its `Path=/api/v1/auth` means it is sent only here).

| # | Endpoint | Auth | Rate class | Phase | F-IDs |
|---|---|---|---|---|---|
| 3.1 | `POST /auth/register` | none | `auth.register` | P0 | F-AUTH-1 |
| 3.2 | `POST /auth/login` | none | `auth.login` | P0 | F-AUTH-2, F-AUTH-11 |
| 3.3 | `POST /auth/login/totp` | totp_token | `auth.login` | P0 | F-AUTH-6 |
| 3.4 | `POST /auth/refresh` | refresh cookie | — | P0 | F-AUTH-4 |
| 3.5 | `POST /auth/logout` | bearer + cookie | — | P0 | F-AUTH-3 |
| 3.6 | `POST /auth/password/change` | bearer | — | P0 | F-AUTH-7 |
| 3.7 | `POST /auth/password/reset/request` | none | `auth.reset` | P0 | F-AUTH-8 |
| 3.8 | `POST /auth/password/reset/confirm` | none | — | P0 | F-AUTH-8 |
| 3.9 | `POST /auth/totp/enroll` | bearer | — | P0 | F-AUTH-5 |
| 3.10 | `POST /auth/totp/enable` | bearer | — | P0 | F-AUTH-5 |
| 3.11 | `DELETE /auth/totp` | bearer | — | P0 | F-AUTH-5 |
| 3.12 | `GET /sessions` | bearer | — | P0 | F-AUTH-9, F-AUTH-10 |
| 3.13 | `DELETE /sessions/{session_id}` | bearer | — | P0 | F-AUTH-10 |
| 3.14 | `DELETE /sessions/others` | bearer | — | P0 | F-AUTH-10 |

### 3.1 `POST /auth/register`

```json
{"username": "finn", "email": "finn@example.net", "password": "correct-horse-battery",
 "display_name": "Finn", "invite_code": "PGN-7K2M-XR9Q-4T8N-6VW2"}
```

`201` → same body as login (below) with the new `user`; also creates the initial
Session. Errors: `422 INVITE_INVALID`, `409 CONFLICT` (username or email taken; `detail`
says which), `422 VALIDATION_FAILED` (username pattern `^[a-z][a-z0-9_]{4,31}$`;
password 8–128 chars, top-10k denylist).

### 3.2 `POST /auth/login`

```json
{"identifier": "finn", "password": "correct-horse-battery",
 "device_label": "Firefox on Linux"}
```

`identifier` is username **or** email. `200`:

```json
{
  "user": { "…": "full own User + email" },
  "access_token": "eyJhbGciOiJFZERTQSIsInR5cCI6IkpXVCJ9.…",
  "token_type": "Bearer",
  "expires_in": 900,
  "session": {"id": "0197c8f1-4444-7000-8000-0000000000b1", "device_label": "Firefox on Linux",
              "ip": "203.0.113.7", "created_at": "2026-07-03T12:00:00.000Z"}
}
```

Plus `Set-Cookie: pigeon_rt=…`. If 2FA is enabled: `401 TOTP_REQUIRED` with extension
field `"totp_token": "<opaque, TTL 5 min>"` — no cookie or access token yet. Errors:
`401 INVALID_CREDENTIALS` (identical for unknown account), `429 RATE_LIMITED`
(lockout after 5 fails/15 min; response indistinguishable for existing vs non-existing
accounts). An 11th concurrent session evicts the oldest (no error; foundation §6.5).

### 3.3 `POST /auth/login/totp`

```json
{"totp_token": "…", "code": "492817"}
```

`code` is a 6-digit TOTP **or** a 10-char recovery code (single-use). `200` → same body
as login. Errors: `401 TOTP_INVALID`, `401 UNAUTHORIZED` (totp_token expired → restart
login).

### 3.4 `POST /auth/refresh` — Auth: refresh cookie only

Empty body. `200 {"access_token": "…", "token_type": "Bearer", "expires_in": 900}` +
rotated `Set-Cookie: pigeon_rt`. Errors: `401 UNAUTHORIZED` (no/expired cookie),
`401 SESSION_REVOKED` (reuse detected — session killed, client logs out).

### 3.5 `POST /auth/logout`

Revokes the current Session (refresh token + WS disconnect + push subscription removal),
clears the cookie. `204`.

### 3.6 `POST /auth/password/change`

```json
{"current_password": "…", "new_password": "…", "revoke_other_sessions": true}
```

`204`. Re-auth via `current_password` is mandatory; with `revoke_other_sessions` all
other sessions get `session.revoked`. Errors: `401 INVALID_CREDENTIALS`.

### 3.7 / 3.8 Password reset

`POST /auth/password/reset/request` `{"email": "finn@example.net"}` → always `202`
(no account-existence oracle); mails a single-use link with a token valid **30 min**
(per docs/11-security.md §3.2).
`POST /auth/password/reset/confirm` `{"token": "…", "new_password": "…"}` → `204`,
revokes **all** sessions. Errors: `401 UNAUTHORIZED` (bad/expired token).

### 3.9–3.11 TOTP lifecycle

- `POST /auth/totp/enroll` (empty body) → `200 {"secret": "JBSWY3DPEHPK3PXP",
  "otpauth_uri": "otpauth://totp/Pigeon:finn?secret=…&issuer=Pigeon"}` (render as QR).
  Not yet active.
- `POST /auth/totp/enable` `{"code": "492817"}` → `200 {"recovery_codes":
  ["k3v9-2mqp-01", "…8 more…"]}` — shown once. Errors: `401 TOTP_INVALID`,
  `409 CONFLICT` (already enabled).
- `DELETE /auth/totp` with body `{"password": "…", "code": "492817"}` → `204`.

### 3.12–3.14 Sessions

`GET /sessions` → `200 {"items": [Session…], "next_cursor": null}` (max 10, no paging in
practice):

```json
{"id": "0197c8f1-4444-7000-8000-0000000000b1", "device_label": "Firefox on Linux",
 "ip": "203.0.113.7", "user_agent": "Mozilla/5.0 …", "current": true,
 "created_at": "2026-07-01T08:12:00.000Z", "last_active_at": "2026-07-03T12:01:00.000Z"}
```

`DELETE /sessions/{session_id}` → `204` (target session receives `session.revoked` and
is disconnected; its push subscription is deleted). `DELETE /sessions/others` → `200
{"revoked_count": 3}`. Errors: `404 NOT_FOUND`; deleting the *current* session via 3.13
is a `422 VALIDATION_FAILED` (use logout).

---

## 4. Registration invites

Instance-admin only (F-AUTH-12). Root `/invites`. Non-admins get `403 FORBIDDEN`.

| # | Endpoint | Phase | Notes |
|---|---|---|---|
| 4.1 | `GET /invites` | P0 | Paginated; filter `?status=active\|expired\|revoked\|exhausted`. |
| 4.2 | `POST /invites` | P0 | Create code. |
| 4.3 | `DELETE /invites/{invite_id}` | P0 | Revoke (idempotent). `204`. |

`POST /invites` request/response:

```json
{"max_uses": 1, "expires_at": "2026-07-17T00:00:00.000Z", "note": "for maya"}
```

```json
{"id": "0197c8f2-5555-7000-8000-0000000000c1", "code": "PGN-7K2M-XR9Q-4T8N-6VW2",
 "max_uses": 1, "use_count": 0, "expires_at": "2026-07-17T00:00:00.000Z",
 "note": "for maya", "created_by": "0197c8f0-1111-…", "revoked_at": null,
 "created_at": "2026-07-03T12:05:00.000Z"}
```

Limits (foundation §6.5): `max_uses` 1–50 (default 1), expiry ≤ 30 days (default 7).
Codes are 16 chars, Crockford base32, prefix `PGN-` (per docs/07-erd.md `invites.code`).

---

## 5. Users, contacts & blocks

Modules USER/SET. Roots `/me`, `/users`, `/contacts`, `/blocks`.

| # | Endpoint | Rate class | Phase | F-IDs |
|---|---|---|---|---|
| 5.1 | `GET /me` | — | P0 | F-USER-1 |
| 5.2 | `PATCH /me` | — | P0 | F-USER-1, F-USER-9 (P1 fields) |
| 5.3 | `PUT /me/avatar` | — | P0 | F-USER-2 |
| 5.4 | `DELETE /me/avatar` | — | P0 | F-USER-2 |
| 5.5 | `DELETE /me` | — | P0 | F-SET-4 |
| 5.6 | `GET /users/{user_id}` | — | P0 | F-USER-1 |
| 5.7 | `GET /users?username=<prefix>` | `search` | P0 | F-USER-7 |
| 5.8 | `GET /contacts` | — | P0 | F-USER-3, F-USER-4 |
| 5.9 | `POST /contacts` | — | P0 | F-USER-3 |
| 5.10 | `DELETE /contacts/{user_id}` | — | P0 | F-USER-3 |
| 5.11 | `GET /blocks` | — | P0 | F-USER-8, F-SET-3 |
| 5.12 | `PUT /blocks/{user_id}` | — | P0 | F-USER-8 |
| 5.13 | `DELETE /blocks/{user_id}` | — | P0 | F-USER-8 |

Details:

- **5.1** `GET /me` → own User plus private fields: `email`, `totp_enabled`,
  `created_at`, `pending_deletion_at` (null unless in the deletion grace window).
- **5.2** `PATCH /me` — any of `{"display_name": "Finn ⚡", "bio": "…", "username":
  "finn_v2"}`; P1 adds `accent_color` (0–7), `links` (≤3 URLs). Username change: same
  pattern/uniqueness as registration → `409 CONFLICT` if taken. Fans out `user.updated`.
- **5.3** `PUT /me/avatar` `{"attachment_id": "0197…"}` — the attachment must be an
  uploaded `photo` owned by the caller (§9); server derives avatar variants. `200` →
  updated User. Errors: `422 VALIDATION_FAILED`, `415 UNSUPPORTED_MEDIA_TYPE`.
- **5.5** `DELETE /me` with body `{"password": "…", "totp_code": "492817"}` (`totp_code`
  required iff enabled) → `202 {"pending_deletion_at": "2026-07-10T12:00:00.000Z"}`.
  7-day grace (per FR-SET-4); any successful login during grace cancels; after grace the
  account is soft-deleted and anonymized ("Deleted Account", foundation §4.2.12).
- **5.7** `GET /users?username=fin&limit=10` → `{"items": [User…], "next_cursor": null}`.
  Exact match first, then prefix, then trigram-similar. Min query length 2.
- **5.8** `GET /contacts?sort=name|last_seen` → `{"items": [{"user": {…User},
  "alias": "Finn (climbing)", "added_at": "…"}], "next_cursor": null}`.
- **5.9** `POST /contacts` `{"user_id": "0197…", "alias": null}` → `201` Contact.
  Errors: `409 CONFLICT` (already a contact), `422 SELF_ACTION_INVALID`,
  `404 NOT_FOUND`. Fans out `contact.added` to own sessions.
- **5.12** `PUT /blocks/{user_id}` → `204` (idempotent). Blocking suppresses their
  messages to you in private chats (`403 USER_BLOCKED` on their sends), hides your
  presence from them, and removes you from their typing/receipt fan-out. Errors:
  `422 SELF_ACTION_INVALID`.

---

## 6. Chats & per-chat state

Module CHAT (+GRP creation). Root `/chats`. "Chat" covers all four types; group- and
channel-specific administration is in §10/§11.

| # | Endpoint | Rate class | Phase | F-IDs |
|---|---|---|---|---|
| 6.1 | `GET /chats` | — | P0 | F-CHAT-1 |
| 6.2 | `POST /chats` | — | P0 (channel P1, saved P1) | F-CHAT-2, F-GRP-1, F-CHAN-1, F-CHAT-11 |
| 6.3 | `GET /chats/{chat_id}` | — | P0 | F-CHAT-1 |
| 6.4 | `PATCH /chats/{chat_id}` | — | P0 | F-GRP-10, F-GRP-7, F-CHAN-3 |
| 6.5 | `DELETE /chats/{chat_id}` | — | P0 | F-CHAT-7 |
| 6.6 | `DELETE /chats/{chat_id}/history` | — | P0 | F-CHAT-7 |
| 6.7 | `PUT /chats/{chat_id}/pin` · `DELETE …/pin` | — | P0 | F-CHAT-4 |
| 6.8 | `PUT /chats/{chat_id}/read-marker` | — | P0 | F-CHAT-8, F-MSG-11 |
| 6.9 | `PUT /chats/{chat_id}/unread` · `DELETE …/unread` | — | P0 | F-CHAT-8 |
| 6.10 | `PUT /chats/{chat_id}/draft` · `DELETE …/draft` | — | P0 | F-CHAT-5 |
| 6.11 | `PUT /chats/{chat_id}/notifications` · `DELETE …/notifications` | — | P0 | F-CHAT-6, F-NOTIF-5 |
| 6.12 | `PUT /chats/{chat_id}/archive` · `DELETE …/archive` | — | P1 | F-CHAT-10 |
| 6.13 | `PUT /chats/{chat_id}/auto-delete` · `DELETE …/auto-delete` | — | P1 | F-CHAT-12 |
| 6.14 | `GET /chats/{chat_id}/media` | — | P1 | F-CHAT-13 |
| 6.15 | `PUT /chats/{chat_id}/avatar` · `DELETE …/avatar` | — | P1 | F-GRP-11 |
| 6.16 | `PUT /chats/{chat_id}/slow-mode` · `DELETE …/slow-mode` | — | P1 | F-GRP-13 |
| 6.17 | `GET /chats/preview/{invite_code}` | — | P0 | F-GRP-3 |
| 6.18 | `POST /chats/join/{invite_code}` | — | P0 | F-GRP-3 |
| 6.19 | `POST /chats/{chat_id}/leave` | — | P0 | F-GRP-4, F-CHAN-2 |

Details:

- **6.1** `GET /chats?limit=50&cursor=…&archived=false&folder_id=…` → paginated Chat
  objects (§2) ordered pinned-first then by `last_message_at` desc. Includes the caller's
  `saved` chat (P1) and excludes left/deleted chats. This is the cold-start snapshot;
  incremental updates arrive via WS (`chat.*`, `message.new`).
- **6.2** `POST /chats` — one endpoint, three shapes:
  - Private (idempotent): `{"type": "private", "user_id": "0197…"}` → `200` existing or
    `201` new. Errors: `403 USER_BLOCKED`, `422 SELF_ACTION_INVALID` (use `saved`).
  - Group: `{"type": "group", "title": "Design crew", "member_ids": ["0197…", "…"]}`
    (title ≤128; creator becomes `owner`; ≤200 members) → `201`. Errors:
    `409 MEMBER_LIMIT_REACHED`, `403 FORBIDDEN` (a member's privacy F-SET-5 forbids
    group-adds — `detail` lists refused user_ids; the rest are added).
  - Channel (P1): `{"type": "channel", "title": "Announcements", "description": "…"}`.
  - Saved (P1, idempotent): `{"type": "saved"}` → `200`/`201` own Saved Messages chat.
  Fans out `chat.created` to all initial members.
- **6.4** `PATCH /chats/{chat_id}` `{"title": "…", "description": "…",
  "default_permissions": {"can_send_media": false, …}, "sign_posts": true}` — needs
  `can_change_info` (title/description) / owner-admin (default_permissions, F-GRP-7);
  `sign_posts` is channel-only (P1). `200` Chat; fans out `chat.updated` + a service
  message for title changes. Errors: `403 CHAT_ACCESS_DENIED`, `403 FORBIDDEN`.
- **6.5** `DELETE /chats/{chat_id}?for_both=false` — deletes the chat *for me* (leaves +
  hides history). `for_both=true` valid only in private chats: also removes it for the
  peer. Groups/channels: use `leave`. `204`.
- **6.6** `DELETE /chats/{chat_id}/history?for_both=false` — sets own
  `cleared_up_to_seq = last_seq` (chat stays in list). `for_both` private-only. `204`;
  fans out `chat.cleared`.
- **6.7** `PUT /chats/{chat_id}/pin` `{"position": 2}` (0-based; omit → append) /
  `DELETE` unpins. Max 5 in main list and per folder → `409 PIN_LIMIT_REACHED`.
- **6.8** `PUT /chats/{chat_id}/read-marker` `{"last_read_seq": 812}` → `200
  {"last_read_seq": 812, "unread_count": 0, "unread_mentions": 0}`. Monotonic: lower
  values are ignored (still `200`, current state returned). Fans out `chat.read` (read
  receipts) and syncs own sessions. (Also available as WS `chat.read` — same semantics.)
- **6.9** `PUT /chats/{chat_id}/unread` — sets the manual unread flag (no seq change);
  `DELETE` clears it. `204`.
- **6.10** `PUT /chats/{chat_id}/draft`
  `{"text": "see you a", "entities": [], "reply_to_message_id": null}` → `200` Draft
  (adds `updated_at`). Last-writer-wins across sessions; fans out `chat.draft_updated`
  to own sessions. `DELETE` → `204`. Draft ≤ 4,096 units.
- **6.11** `PUT /chats/{chat_id}/notifications`
  `{"mute_duration": "8h", "show_previews": false, "sound": null}` — `mute_duration` ∈
  `1h | 8h | forever | null` (null = unmute); omitted fields inherit the global setting
  (§15). → `200 {"muted_until": "2026-07-03T20:01:00.000Z", "muted_forever": false,
  "show_previews": false, "sound": null}`. `DELETE` removes the per-chat override
  entirely. `204`.
- **6.13** `PUT /chats/{chat_id}/auto-delete` `{"ttl_s": 604800}` — allowed: 86400,
  604800, 2678400, or custom 3600–31536000 (foundation §6.5). Needs `can_change_info`.
  Emits a service message; `DELETE` disables.
- **6.14** `GET /chats/{chat_id}/media?kind=media|files|links|voice|music&limit=50&cursor=…`
  → paginated `{message_id, seq, attachment | link_preview, created_at}` newest-first
  (shared gallery tabs).
- **6.16** `PUT /chats/{chat_id}/slow-mode` `{"interval_s": 30}` — one of 10, 30, 60,
  300, 900, 3600. Owner/admin with `can_ban_members`. Admins are exempt from the timer.
- **6.17** `GET /chats/preview/{invite_code}` → `200 {"chat": {"id", "type", "title",
  "avatar", "member_count"}, "already_member": false}`. Errors:
  `422 INVITE_LINK_INVALID`.
- **6.18** `POST /chats/join/{invite_code}` → `200` full Chat (or `200` with
  `already_member: true` semantics — idempotent). Errors: `422 INVITE_LINK_INVALID`,
  `409 MEMBER_LIMIT_REACHED`, `403 FORBIDDEN` (banned from chat, P2). Fans out
  `chat.member_added` + service message.
- **6.19** `POST /chats/{chat_id}/leave` → `204`. Owner of a group/channel →
  `409 OWNERSHIP_TRANSFER_REQUIRED` (transfer first, §10.6). Fans out
  `chat.member_removed` + service message.

---

## 7. Messages

Module MSG. Root `/chats/{chat_id}/messages`. All endpoints require active membership
(`403 CHAT_ACCESS_DENIED` otherwise) and honor tombstones/hides/cleared history.

| # | Endpoint | Rate class | Phase | F-IDs |
|---|---|---|---|---|
| 7.1 | `GET /chats/{chat_id}/messages` | — | P0 | F-MSG-3, F-MSG-4 |
| 7.2 | `POST /chats/{chat_id}/messages` | `msg.send` | P0 | F-MSG-1/2/5/12/14, F-MEDIA-1…4, F-MSG-19/20/21 (P1) |
| 7.3 | `GET /chats/{chat_id}/messages/{message_id}` | — | P0 | F-MSG-4 |
| 7.4 | `PATCH /chats/{chat_id}/messages/{message_id}` | — | P0 | F-MSG-7 |
| 7.5 | `DELETE /chats/{chat_id}/messages/{message_id}` | — | P0 | F-MSG-8, F-MSG-9 |
| 7.6 | `POST /chats/{chat_id}/messages/bulk-delete` | — | P0 | F-MSG-8, F-MSG-9 |
| 7.7 | `POST /chats/{chat_id}/messages/forward` | `msg.send` | P0 | F-MSG-6 |
| 7.8 | `PUT …/{message_id}/reaction` · `DELETE …/reaction` | `reaction.set` | P0 | F-MSG-10 |
| 7.9 | `GET …/{message_id}/reactions` | — | P0 | F-MSG-10 |
| 7.10 | `PUT …/{message_id}/pin` · `DELETE …/pin` | — | P0 | F-MSG-13, F-MSG-16 (P1) |
| 7.11 | `GET /chats/{chat_id}/pins` | — | P0 | F-MSG-13, F-MSG-16 |
| 7.12 | `GET …/{message_id}/receipts` | — | P0 | F-MSG-11 |
| 7.13 | `GET /chats/{chat_id}/messages/search` | `search` | P0 | F-SRCH-1, F-SRCH-4/5 (P1) |
| 7.14 | `GET /chats/{chat_id}/scheduled` | — | P1 | F-MSG-19 |
| 7.15 | `PATCH /chats/{chat_id}/scheduled/{message_id}` | — | P1 | F-MSG-19 |
| 7.16 | `DELETE /chats/{chat_id}/scheduled/{message_id}` | — | P1 | F-MSG-19 |
| 7.17 | `POST /chats/{chat_id}/scheduled/{message_id}/send-now` | `msg.send` | P1 | F-MSG-19 |
| 7.18 | `GET …/{message_id}/thread` | — | P1 | F-MSG-21 |
| 7.19 | `POST /chats/{chat_id}/messages/views` | — | P1 | F-CHAN-5 |

### 7.1 `GET /chats/{chat_id}/messages` — history & gap recovery

Query: `limit` (1–100, default 50) and exactly one anchor: `before_seq` (older,
descending), `after_seq` (newer, ascending — the gap-recovery call), `around_seq`
(centered window), or `cursor` from a previous page; no anchor = newest page.

`200`:

```json
{"items": [ { "…": "Message, ascending seq" } ], "next_cursor": "eyJiZWZvcmUiOjc2M30"}
```

Notes: `items` are always returned in ascending `seq`. Tombstones are included (clients
render "deleted"); messages hidden for-me and messages with
`seq <= cleared_up_to_seq` are excluded server-side. Scheduled messages never appear
here (see 7.14).

### 7.2 `POST /chats/{chat_id}/messages` — send

```json
{
  "client_msg_id": "0197c9a2-5e8e-7cc3-9f6a-2b1de0a1b111",
  "type": "text",
  "text": "lunch at @finn's?",
  "entities": [{"type": "mention", "offset": 9, "length": 5}],
  "reply_to_message_id": null,
  "attachment_ids": [],
  "link_preview": true,
  "silent": false,
  "scheduled_at": null,
  "thread_root_id": null
}
```

`201` → full Message with server-assigned `seq` (retry with the same `client_msg_id` →
`200` with the original; foundation §6.2 idempotency). Recipients get `message.new`.

Payload rules:

| Field | Rules |
|---|---|
| `client_msg_id` | Required. Client-generated UUIDv7, unique per chat. |
| `type` | `text` (default), `media`, `sticker` (P1), `gif` (P1), `poll` (P1), `voice`/`video_note` (P1: inferred from attachment kind, `type: "media"` accepted). |
| `text` | ≤4,096 units; for media messages this is the caption, ≤1,024. Required for `text`, optional otherwise. |
| `entities` | Offsets/lengths in UTF-16 units; server validates ranges and resolves `mention` entities to `user_id`s. |
| `attachment_ids` | 1–10 attachments in `ready`/`processing` state owned by the caller. 2–10 photo/video attachments = one album (F-MEDIA-4); mixing kinds beyond photo+video → `422`. |
| `link_preview` | `false` suppresses OG preview generation for this message (F-MSG-14). |
| `silent` | `true` = no notification for recipients (P1, F-MSG-20; accepted-but-ignored flag is not pre-implemented in P0 — sending it in P0 → `422`). |
| `scheduled_at` | Future timestamp ≤ 1 year out (P1). Message is queued, visible only to the author via 7.14; `seq` assigned at publish. >100 queued per chat → `409 SCHEDULE_LIMIT_REACHED`. |
| `thread_root_id` | Sends into a thread (P1, F-MSG-21). Root must be a group message/channel post in this chat. |
| `poll` | See §8. |

Errors: `403 CHAT_ACCESS_DENIED` (not a member; or `can_send_messages`/`can_send_media`
false → `detail` names the flag), `403 USER_BLOCKED` (private chat), `429
SLOW_MODE_ACTIVE` (+`Retry-After`), `404 NOT_FOUND` (reply/thread target),
`429 RATE_LIMITED` (20/min/chat, 60/min global).

### 7.4 `PATCH …/{message_id}` — edit

```json
{"text": "lunch at @finn's at 1pm?", "entities": [ … ], "link_preview": true}
```

Own messages, ≤48 h old; text/entities/caption and `link_preview` toggle only —
attachments are immutable. `200` updated Message (`edited_at` set); fans out
`message.edited`. Errors: `403 FORBIDDEN` (not the sender), `403 EDIT_WINDOW_EXPIRED`,
`404 NOT_FOUND` (deleted). Editing a scheduled message: use 7.15.

### 7.5 / 7.6 Delete

`DELETE …/{message_id}?for_everyone=false` → `204`.

- `for_everyone=false` (default): inserts a MessageHide for the caller — reversible only
  by clearing local data, per foundation §4.2.4. Any message, any age.
- `for_everyone=true`: sender within 48 h, or any member whose resolved permissions
  include `can_delete_messages` (no window). Tombstones the message and fans out
  `message.deleted`. Errors: `403 DELETE_WINDOW_EXPIRED`, `403 FORBIDDEN`.

`POST …/messages/bulk-delete` `{"message_ids": ["0197…", "…"], "for_everyone": true}`
(≤100 ids) → `200 {"deleted": 41, "skipped": [{"message_id": "…", "code":
"DELETE_WINDOW_EXPIRED"}]}` — partial success is explicit, no all-or-nothing.

### 7.7 `POST /chats/{chat_id}/messages/forward`

Target chat in the path; sources in the body:

```json
{"from_chat_id": "0197c9a1-2222-7000-8000-000000000002",
 "message_ids": ["0197…", "0197…"],
 "client_msg_ids": ["0197…", "0197…"],
 "silent": false}
```

≤100 messages (foundation §6.5); `client_msg_ids` positionally matches `message_ids`.
`201 {"items": [Message…]}` — new messages in the target chat with `forward_from`
attribution, original order preserved (consecutive seqs). Caller must be a member of
*both* chats and able to send in the target. Counts as N against `msg.send`. Errors:
`403 CHAT_ACCESS_DENIED` (either side), `404 NOT_FOUND` (any source id; whole batch
rejected before any insert).

### 7.8 / 7.9 Reactions

`PUT …/{message_id}/reaction` `{"emoji": "👍"}` — **replaces** the caller's reaction
(one per user per message, foundation §6.5). P1 alternative shape:
`{"custom_emoji_id": "0197…"}` (a Sticker with `kind=custom_emoji`). `200` → updated
reactions summary `[{"emoji": "👍", "count": 4, "me": true}, …]`. `DELETE` removes own
reaction → `200` summary. Fans out `message.reactions_updated`.

`GET …/{message_id}/reactions?emoji=👍&limit=50&cursor=…` → who-reacted list:
`{"items": [{"user_id": "0197…", "emoji": "👍", "reacted_at": "…"}], "next_cursor": null}`.

### 7.10 / 7.11 Pins

`PUT …/{message_id}/pin` `{"notify": true}` — requires `can_pin_messages`. P0: pinning
replaces the previous pin (single-pin model); P1 (F-MSG-16): adds to the pin set, ≤100 →
`409 PIN_LIMIT_REACHED`. `204`; fans out `message.pinned` (+ service message when
`notify`). `DELETE …/pin` → `204`, fans out `message.unpinned`.

`GET /chats/{chat_id}/pins?limit=50&cursor=…` → `{"items": [{"message": {…},
"pinned_by": "0197…", "pinned_at": "…"}], "next_cursor": null}` newest-pin-first.

### 7.12 `GET …/{message_id}/receipts`

Own messages only (`403 FORBIDDEN` otherwise). Returns members whose
`last_read_seq >= message.seq`:

```json
{"items": [{"user_id": "0197c8f0-3333-7000-8000-0000000000ac", "last_read_seq": 813}],
 "next_cursor": null, "read_count": 5}
```

No per-message read *timestamps* exist (read model is `last_read_seq`; deviation D10 —
no "delivered" state).

### 7.13 `GET /chats/{chat_id}/messages/search`

`?q=lunch&limit=20&cursor=…` + P1 filters `&types=media,files,links,voice&from_user_id=…
&before=2026-07-01&after=2026-06-01`. Query ≤256 chars. `200`:

```json
{"items": [{"message": { "…": "Message" }, "rank": 0.607}], "next_cursor": "…"}
```

Postgres FTS (`websearch_to_tsquery` — supports `"quoted phrases"` and `-negation`),
permission-filtered in SQL, tombstones/hides/cleared excluded. Jump-to-date (F-SRCH-5,
P1): `GET /chats/{chat_id}/messages?around_date=2026-06-14` is answered by resolving the
first message of that day to a seq then behaving as `around_seq`.

### 7.14–7.17 Scheduled messages (P1)

`GET /chats/{chat_id}/scheduled` → author's queued messages for this chat (ascending
`scheduled_at`; no `seq` yet, `id` is stable). `PATCH` accepts the 7.4 fields plus
`scheduled_at`. `DELETE` cancels. `send-now` publishes immediately (assigns `seq`,
normal fan-out) → `200` Message. All four: author-only, `404 NOT_FOUND` after publish.

### 7.18 `GET …/{message_id}/thread` (P1)

Thread page for a root message: `?limit=50&before_seq/after_seq` over the thread's
messages (they carry chat-level `seq`; the thread view is a filtered projection).
`200 {"items": [Message…], "next_cursor": …, "root": {…Message}, "reply_count": 17}`.

### 7.19 `POST /chats/{chat_id}/messages/views` (P1, channels)

Register views and read counts back: `{"message_ids": ["0197…", …]}` (≤100) → `200
{"views": {"0197…": 24, …}}`. Unique per user per post (F-CHAN-5).

---

## 8. Polls & quizzes (P1)

Polls are messages (`type: "poll"`) created via 7.2 with a `poll` object:

```json
{
  "client_msg_id": "0197…",
  "type": "poll",
  "poll": {
    "question": "Where for Dana's birthday dinner?",
    "options": ["Ramen place", "Tapas bar", "Cook at Finn's"],
    "is_anonymous": true,
    "allows_multiple": false,
    "is_quiz": false,
    "correct_option_index": null,
    "explanation": null
  }
}
```

Limits: question ≤255 chars; 2–10 options, ≤100 chars each. Quiz mode
(`is_quiz: true`, F-MSG-18) requires `correct_option_index`, forbids `allows_multiple`,
allows `explanation` (≤200 chars). The Message embeds
`poll: {id, question, options: [{id, text, position, vote_count, voted_by_me}],
total_voters, is_closed, my_option_ids, …flags}` — `vote_count` visible always,
voter identities only when `is_anonymous: false`.

| # | Endpoint | Notes |
|---|---|---|
| 8.1 | `PUT /chats/{chat_id}/messages/{message_id}/votes` | `{"option_ids": ["0197…"]}` — replaces own vote(s); multiple ids only when `allows_multiple`. `200` updated poll state; fans out `poll.updated`. Errors: `409 POLL_CLOSED`. Quiz votes are immutable → `409 CONFLICT` on re-vote. |
| 8.2 | `DELETE …/votes` | Retract vote (non-quiz). `200` poll state. Errors: `409 POLL_CLOSED`. |
| 8.3 | `POST …/poll/close` | Sender or `can_delete_messages` admin. `200` final state; fans out `poll.updated`. Idempotent. |
| 8.4 | `GET …/poll/voters?option_id=…&limit=50` | Public polls only (`403 FORBIDDEN` if anonymous) → `{"items": [{"user_id", "option_id", "voted_at"}], "next_cursor"}`. |

---

## 9. Media uploads & downloads

Module MEDIA. Root `/media`. Flow per foundation §6.2: create upload → chunk PUTs
directly to MinIO (presigned) → complete → use the `attachment_id` in a message send.
Chunks are 8 MiB; ≤4 concurrent parts, ≤3 concurrent files (foundation §6.5).

| # | Endpoint | Rate class | Phase | F-IDs |
|---|---|---|---|---|
| 9.1 | `POST /media/uploads` | `media.upload` | P0 | F-MEDIA-1…5 |
| 9.2 | `GET /media/uploads/{upload_id}/parts?from=<n>&count=<1..8>` | — | P0 | F-MEDIA-5 |
| 9.3 | `POST /media/uploads/{upload_id}/complete` | — | P0 | F-MEDIA-5, F-MEDIA-6 |
| 9.4 | `DELETE /media/uploads/{upload_id}` | — | P0 | F-MEDIA-5 |
| 9.5 | `GET /media/{attachment_id}/{variant}` | — | P0 | F-MEDIA-6, F-MEDIA-7 |

### 9.1 `POST /media/uploads`

```json
{"file_name": "IMG_2041.jpg", "content_type": "image/jpeg", "size_bytes": 2483911,
 "kind": "photo", "as_file": false}
```

`201`:

```json
{
  "upload_id": "0197c9a2-7abc-7000-8000-000000000501",
  "attachment_id": "0197c9a2-7abc-7000-8000-000000000501",
  "part_size": 8388608,
  "part_count": 1,
  "part_urls": [{"part_number": 1, "url": "https://pigeon.example/s3/pigeon-media/orig/0197…?X-Amz-…", "expires_in": 3600}]
}
```

`upload_id == attachment_id` (one row). Up to the first 8 part URLs are returned; more
via 9.2 (also the resume path — re-request URLs for missing parts). Per-kind caps:
file ≤ 2 GiB; photo ≤ 100 MiB pre-compression; voice ≤ 30 min; video_note ≤ 60 s /
384×384; sticker 512×512 WebP ≤ 512 KiB; custom emoji 100×100 ≤ 256 KiB.
`as_file: true` skips compression/EXIF-strip (F-MEDIA-1 "send as file"). Errors:
`413 FILE_TOO_LARGE`, `415 UNSUPPORTED_MEDIA_TYPE`.

### 9.2–9.4 Parts, complete, cancel

Clients `PUT` each part to its presigned URL (MinIO responds with an `ETag` per part —
no Pigeon auth on these; the URL is the capability, TTL 3600 s). Presigned URLs are
**same-origin**: Caddy proxies `/s3/` to MinIO and signatures are computed against the
public URL (`https://pigeon.example/s3`, per docs/11-security.md §4.3), so chunk PUTs and
media fetches satisfy the CSP `connect-src 'self'`. Then:

`POST /media/uploads/{upload_id}/complete`
`{"parts": [{"part_number": 1, "etag": "\"9b2cf535…\""}]}` → `202` Attachment with
`state: "processing"`. The server mime-sniffs the object; mismatch → `415
UNSUPPORTED_MEDIA_TYPE` and the object is deleted. Missing/mismatched parts → `409
UPLOAD_INCOMPLETE`. The attachment is immediately usable in a send; thumbnails/blurhash
arrive via a later `message.edited` when the worker finishes (docs/06-tsd.md §12).

`DELETE /media/uploads/{upload_id}` aborts the multipart upload and deletes the row →
`204`. Unbound uploads are garbage-collected after 24 h.

### 9.5 `GET /media/{attachment_id}/{variant}`

`variant` ∈ `orig | thumb | medium | full | poster | playback | voice`. Access check =
membership of the bound message's chat (avatar/sticker attachments: any authenticated
user). Response: **`302`** to a presigned MinIO GET URL (TTL 600 s);
`Content-Disposition: attachment` for `kind=file` originals. Errors: `404 NOT_FOUND`
(also for variants not yet `ready`), `403 CHAT_ACCESS_DENIED`.

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant P as Pigeon API
    participant M as MinIO
    C->>P: POST /media/uploads {file_name, content_type, size_bytes, kind}
    P-->>C: 201 {attachment_id, part_size 8 MiB, part_urls}
    loop ≤4 parts concurrently
        C->>M: PUT part n (presigned URL)
        M-->>C: 200 + ETag
    end
    C->>P: POST /media/uploads/{id}/complete {parts}
    P-->>C: 202 Attachment {state: processing}
    C->>P: POST /chats/{chat_id}/messages {client_msg_id, attachment_ids: [id], text: caption}
    P-->>C: 201 Message {seq}
```

---

## 10. Groups: members, permissions, invite links

Module GRP. Membership endpoints apply to groups and channels (member cap 200,
deviation D6). Permission flags are the ten canonical names of foundation §4.2.9.

| # | Endpoint | Phase | F-IDs |
|---|---|---|---|
| 10.1 | `GET /chats/{chat_id}/members` | P0 | F-GRP-9 |
| 10.2 | `POST /chats/{chat_id}/members` | P0 | F-GRP-2 |
| 10.3 | `DELETE /chats/{chat_id}/members/{user_id}` | P0 | F-GRP-8 |
| 10.4 | `PATCH /chats/{chat_id}/members/{user_id}` | P0 | F-GRP-5, F-GRP-6, F-CHAN-6, F-ADMIN-2 (P2 fields) |
| 10.5 | `POST /chats/{chat_id}/transfer-ownership` | P1 | F-GRP-14 |
| 10.6 | `GET /chats/{chat_id}/invite-links` | P0 | F-GRP-3, F-GRP-12 |
| 10.7 | `POST /chats/{chat_id}/invite-links` | P0 | F-GRP-3, F-GRP-12 |
| 10.8 | `PATCH /chats/{chat_id}/invite-links/{link_id}` | P1 | F-GRP-12 |
| 10.9 | `DELETE /chats/{chat_id}/invite-links/{link_id}` | P0 | F-GRP-12 |

Details:

- **10.1** `GET …/members?limit=50&cursor=…&q=fin&role=admin` → paginated:

  ```json
  {"items": [{"user": { "…": "User" }, "role": "admin",
              "permissions": {"can_delete_messages": true, "can_pin_messages": true, "…": "…"},
              "custom_title": null, "joined_at": "2026-05-01T09:00:00.000Z",
              "added_by": "0197…"}],
   "next_cursor": null, "member_count": 7}
  ```

  Sorted: owner, admins, then members by recency of presence.
- **10.2** `POST …/members` `{"user_ids": ["0197…", "0197…"]}` (≤50 per call) — needs
  `can_add_members`. `200 {"added": [ChatMember…], "refused": [{"user_id": "…",
  "code": "FORBIDDEN"}]}` (privacy F-SET-5 refusals are per-user, not batch-fatal).
  Errors: `409 MEMBER_LIMIT_REACHED` (batch would cross 200 — nothing added). Fans out
  `chat.member_added` + service messages.
- **10.3** `DELETE …/members/{user_id}` — needs `can_ban_members` (kick; the user may
  rejoin via link; a P2 *ban* uses §20). Cannot target the owner. `204`; fans out
  `chat.member_removed` + service message.
- **10.4** `PATCH …/members/{user_id}` — role and per-member flags:

  ```json
  {"role": "admin",
   "permissions": {"can_delete_messages": true, "can_ban_members": false,
                   "can_pin_messages": true, "can_change_info": false,
                   "can_manage_calls": false, "can_manage_links": true, "can_post": false},
   "custom_title": "vibes officer"}
  ```

  Owner promotes/demotes admins; admins may edit member *restrictions* (P2 adds
  `restrict_until`). `role` ∈ `admin | member` (owner only via 10.5). `200` ChatMember;
  fans out `chat.member_updated`. Errors: `403 FORBIDDEN` (privilege escalation or
  editing a peer admin without ownership).
- **10.5** `POST …/transfer-ownership` `{"user_id": "0197…", "password": "…"}` —
  current owner only, re-auth required; target must be a member. Old owner becomes
  `admin` with full flags. `204`.
- **10.6–10.9 invite links.** `POST` request/response:

  ```json
  {"name": "climbing crew", "expires_at": "2026-08-01T00:00:00.000Z", "max_uses": 20}
  ```

  ```json
  {"id": "0197c9a3-8888-7000-8000-000000000601", "code": "jXq4vB9tKw",
   "url": "https://pigeon.example/join/jXq4vB9tKw", "name": "climbing crew",
   "expires_at": "2026-08-01T00:00:00.000Z", "max_uses": 20, "use_count": 3,
   "created_by": "0197…", "revoked_at": null, "created_at": "…"}
  ```

  Needs `can_manage_links`. `max_uses` 1–200, optional expiry (foundation §6.5). P0
  supports one primary link per chat; P1 (F-GRP-12) multiple named links. `DELETE`
  revokes (existing members unaffected). `GET` lists with per-link `use_count`.

---

## 11. Channels (P1)

Channels are `chats` with `type: "channel"` — creation via 6.2, subscription =
membership (join via link 6.18 or search; leave 6.19), posting rights via the `can_post`
flag (F-CHAN-3), admin roles via 10.4 (F-CHAN-6), view counts via 7.19 (F-CHAN-5).
Posts render the channel identity; `PATCH /chats/{chat_id}` `{"sign_posts": true}`
appends author signatures. Channel-specific endpoint:

| # | Endpoint | Phase | F-IDs |
|---|---|---|---|
| 11.1 | `PUT /chats/{chat_id}/discussion` `{"group_chat_id": "0197…"}` · `DELETE …/discussion` | P1 | F-CHAN-4 |

`PUT` links a group as the discussion space (caller must be admin in both; posts mirror
into the group as thread roots — F-MSG-21). `200` Chat. `DELETE` unlinks. Errors:
`409 CONFLICT` (group already linked elsewhere).

---

## 12. Chat folders (P1)

Module CHAT (F-CHAT-9). Root `/folders`. ≤10 folders, ≤200 chats each
(`409 FOLDER_LIMIT_REACHED`).

| # | Endpoint | Notes |
|---|---|---|
| 12.1 | `GET /folders` | `{"items": [ChatFolder…], "next_cursor": null}` in display order. |
| 12.2 | `POST /folders` | Create. `201` ChatFolder. |
| 12.3 | `PATCH /folders/{folder_id}` | Any field below. `200`. |
| 12.4 | `DELETE /folders/{folder_id}` | `204` (chats are not deleted). |
| 12.5 | `PUT /folders/order` | `{"folder_ids": ["0197…", …]}` full permutation. `204`. |

ChatFolder:

```json
{"id": "0197c9a4-0001-7000-8000-000000000701", "name": "Work", "position": 0,
 "include_types": ["group"], "exclude_muted": true, "exclude_read": false,
 "exclude_archived": true,
 "included_chat_ids": ["0197…"], "excluded_chat_ids": ["0197…"]}
```

Membership = (`type` rules ∪ `included_chat_ids`) − exclusions − `excluded_chat_ids`.
All changes fan out `folder.updated` (full list) to own sessions.

---

## 13. Stickers, GIFs & custom emoji (P1)

Module MEDIA. Root `/stickers` (+ saved GIFs under `/me/gifs`). Sticker/emoji files are
uploaded via §9 with `kind: "sticker"` (custom emoji use the same kind with set-level
`kind: "custom_emoji"`). Deviation D9: instance-hosted only.

| # | Endpoint | F-IDs | Notes |
|---|---|---|---|
| 13.1 | `GET /stickers/sets?installed=true` | F-MEDIA-10/14 | Own installed sets (or all instance sets with `installed=false`). |
| 13.2 | `POST /stickers/sets` | F-MEDIA-11 | `{"name": "dana-doodles", "title": "Dana's Doodles", "kind": "sticker"}` (`kind` ∈ `sticker \| custom_emoji`). `201`. |
| 13.3 | `GET /stickers/sets/{set_id}` | F-MEDIA-10 | Set + all Stickers `[{id, attachment_id, emoji, position}]`. |
| 13.4 | `POST /stickers/sets/{set_id}/stickers` | F-MEDIA-11 | `{"attachment_id": "0197…", "emoji": "😹"}`. Owner only; ≤120 items → `422`. `201`. |
| 13.5 | `DELETE /stickers/sets/{set_id}/stickers/{sticker_id}` | F-MEDIA-11 | Owner only. `204`. |
| 13.6 | `PUT /stickers/sets/{set_id}/install` · `DELETE …/install` | F-MEDIA-10 | Install/uninstall for the caller. `204`. |
| 13.7 | `DELETE /stickers/sets/{set_id}` | F-MEDIA-11 | Owner or instance admin. `204`. |
| 13.8 | `GET /me/gifs` · `PUT /me/gifs/{attachment_id}` · `DELETE /me/gifs/{attachment_id}` | F-MEDIA-12 | Saved-GIFs collection (≤200; oldest evicted). |

Sending a sticker/GIF: `POST …/messages` with `type: "sticker" | "gif"` and the
sticker's/GIF's `attachment_ids: [id]`.

---

## 14. Search

Root `/search` (global, P1). In-chat search is 7.13; chat-list filtering (F-SRCH-2) is
primarily client-side over the cached chat list, with `GET /users?username=` (5.7) as
the server-side fallback for unknown usernames.

### 14.1 `GET /search` (P1) — F-SRCH-3, F-SRCH-4

`?q=climbing&types=messages,chats,users&limit=20&cursor=…` + message filters as in 7.13.
Rate class `search`; query ≤256 chars. `200`:

```json
{
  "users":    {"items": [ { "…": "User" } ], "next_cursor": null},
  "chats":    {"items": [ { "…": "Chat summary" } ], "next_cursor": null},
  "messages": {"items": [{"message": { "…": "Message" }, "rank": 0.51}], "next_cursor": "…"}
}
```

Sections are independently paginated (cursor applies to `messages`; `users`/`chats`
return top 10 each). Only chats the caller belongs to are searched (SQL-level
permission filter; docs/06-tsd.md §14).

---

## 15. Settings & notifications

Module SET/NOTIF. Root `/settings`.

| # | Endpoint | Phase | F-IDs |
|---|---|---|---|
| 15.1 | `GET /settings` | P0 | F-SET-1, F-SET-5 (P1), F-NOTIF-3/4 |
| 15.2 | `PATCH /settings` | P0 | F-SET-1, F-SET-5 (P1) |
| 15.3 | `GET /settings/notifications` | P0 | F-NOTIF-3/4/5 |
| 15.4 | `PATCH /settings/notifications` | P0 | F-NOTIF-3/4/5 |

`GET /settings` → the full settings document:

```json
{
  "theme": "system",
  "privacy": {
    "last_seen": "contacts",
    "profile_photo": "everyone",
    "group_invites": "contacts"
  }
}
```

`PATCH /settings` accepts any subset; `theme` ∈ `light | dark | system`; each privacy
field ∈ `everyone | contacts | nobody` (P1, F-SET-5; enforced server-side — protected
fields are omitted from API responses to non-qualifying users). `200` full document.

`GET/PATCH /settings/notifications`:

```json
{
  "private_chats": {"enabled": true, "sound": "default", "show_previews": true},
  "groups":        {"enabled": true, "sound": "default", "show_previews": true},
  "channels":      {"enabled": false, "sound": null, "show_previews": false},
  "global_mute_until": null
}
```

`global_mute_until`: ISO timestamp or `null`; set via `{"global_mute_duration":
"1h" | "8h" | "forever" | null}` (F-NOTIF-5). `show_previews: false` = push payloads say
"New message" with no sender/text (F-NOTIF-4). Per-chat overrides: 6.11.

---

## 16. Push subscriptions

Module NOTIF. Root `/push-subscriptions`. One subscription per Session; revoking the
session deletes it. The VAPID public key is served in the SPA's bootstrap config (not an
API secret).

| # | Endpoint | Phase | F-IDs |
|---|---|---|---|
| 16.1 | `GET /push-subscriptions` | P0 | F-NOTIF-1 |
| 16.2 | `POST /push-subscriptions` | P0 | F-NOTIF-1 |
| 16.3 | `DELETE /push-subscriptions/{subscription_id}` | P0 | F-NOTIF-1 |

`POST` (idempotent per session — re-posting replaces):

```json
{"endpoint": "https://fcm.googleapis.com/fcm/send/dK3…",
 "keys": {"p256dh": "BNcRd…", "auth": "tBHI…"}}
```

`201 {"id": "0197c9a5-0001-7000-8000-000000000801", "session_id": "0197…",
"endpoint": "…", "created_at": "…"}`. Push delivery semantics (collapse, TTL, preview
privacy) are in docs/06-tsd.md §13; stale endpoints (`404/410` from the push service)
are auto-deleted.

---

## 17. Calls (Phase 2 — reserved)

Module CALL, root `/calls` (+ `/chats/{chat_id}/calls`). **All endpoints in this section
are Phase 2 — reserved**: paths and semantics are fixed now so P0/P1 clients can
hard-fail cleanly (`404 NOT_FOUND` until enabled); request/response schemas will be
finalized in a doc 08 revision at P2 kickoff. Signaling is REST+WS; media is LiveKit
(SFU) with server-minted room tokens.

| # | Endpoint | F-IDs | Sketch |
|---|---|---|---|
| 17.1 | `POST /chats/{chat_id}/calls` | F-CALL-1/2/3/4 | `{"kind": "voice"\|"video"}` → `201` Call + `call.ringing` fan-out. 1:1 chats: ringing flow; groups: open room. |
| 17.2 | `GET /calls?limit=…` | F-CALL-6 | Call history (also rendered as `type: "call"` messages). |
| 17.3 | `GET /calls/{call_id}` | F-CALL-6 | Call detail + participants. |
| 17.4 | `POST /calls/{call_id}/answer` | F-CALL-1/2/7 | → `200 {"livekit_url": "wss://…", "room_token": "…"}`. |
| 17.5 | `POST /calls/{call_id}/decline` | F-CALL-7 | `204`; fans out `call.declined`. |
| 17.6 | `POST /calls/{call_id}/join` | F-CALL-3/4 | Group rooms → LiveKit token (screen-share permission included per `can_manage_calls`, F-CALL-5/8). |
| 17.7 | `POST /calls/{call_id}/leave` | F-CALL-3/4 | `204`; last leaver (or initiator hang-up in 1:1) ends the call → `call.ended`. |

---

## 18. Stories (Phase 2 — reserved)

Module STORY, root `/stories`. **Phase 2 — reserved** (same contract as §17).

| # | Endpoint | F-IDs | Sketch |
|---|---|---|---|
| 18.1 | `GET /stories` | F-STORY-2 | Active stories of contacts, grouped by author, unviewed first. |
| 18.2 | `POST /stories` | F-STORY-1 | `{"attachment_id", "caption"}` (photo or ≤60 s video) → `201` Story, `expires_at = created_at + 24 h`. |
| 18.3 | `DELETE /stories/{story_id}` | F-STORY-1 | Author only. `204`. |
| 18.4 | `POST /stories/{story_id}/view` | F-STORY-4 | Marks viewed (unique per viewer) → `204`; author gets `story.viewed`. |
| 18.5 | `PUT /stories/{story_id}/reaction` | F-STORY-3 | `{"emoji": "🔥"}` → `204` (visible to author only). |
| 18.6 | `GET /stories/{story_id}/viewers` | F-STORY-4 | Author only: `{"items": [{"user_id", "viewed_at", "reaction_emoji"}]}`. |
| 18.7 | Story reply | F-STORY-5 | Not a new endpoint: `POST /chats/{chat_id}/messages` with `story_id` reference field (private chat with the author). |

---

## 19. Bots (Phase 2 — reserved)

Module BOT. Roots `/bots` (management, bearer auth) and `/bot/{token}/{method}` (bot API,
token-in-path auth, rate class `bot.api`). **Phase 2 — reserved.** Deviation D8: a
Telegram-*style* subset, not wire-compatible.

Management: `POST /bots` (instance admin creates; `201` includes the API token once),
`GET /bots` (own bots), `PATCH /bots/{bot_id}` (name, commands `[{command,
description}]`, privacy mode), `POST /bots/{bot_id}/token/rotate`,
`PUT /bots/{bot_id}/webhook` `{"url": "https://…", "secret": "…"}` / `DELETE`,
`DELETE /bots/{bot_id}` (F-BOT-1/3/4).

Bot API methods (`POST /bot/{token}/<method>`, JSON body, F-BOT-2/4/5): `getMe`,
`sendMessage`, `editMessageText`, `deleteMessage`, `getUpdates` (long-poll alternative
to webhooks), `answerCallbackQuery`, `setMyCommands`. Errors use the same problem+json
model; bot messages flow through the normal message pipeline (seq, fan-out, limits).

---

## 20. Admin & moderation

Root `/admin` (instance admins; every call is written to AuditLog) plus in-place
moderation endpoints under `/chats` and `/users`. Registration invites (P0 admin
surface) are §4. Everything else here is **Phase 2 — reserved**.

| # | Endpoint | F-IDs | Sketch |
|---|---|---|---|
| 20.1 | `POST /chats/{chat_id}/messages/{message_id}/report` · `POST /users/{user_id}/report` | F-ADMIN-3 | `{"reason": "spam"\|"harassment"\|"nsfw"\|"violence"\|"other", "comment"}` → `201` Report. |
| 20.2 | `GET /admin/reports?status=open` | F-ADMIN-4 | Triage queue. |
| 20.3 | `PATCH /admin/reports/{report_id}` | F-ADMIN-4 | `{"action": "dismiss"\|"delete_content"\|"suspend_user", "note"}`. |
| 20.4 | `GET /admin/users` | F-ADMIN-5 | All accounts incl. suspended/pending-deletion. |
| 20.5 | `PATCH /admin/users/{user_id}` | F-ADMIN-5 | `{"suspended": true}` — suspended users get `403 ACCOUNT_SUSPENDED` everywhere and all sessions revoked. |
| 20.6 | `DELETE /admin/users/{user_id}` | F-ADMIN-5 | Force account deletion (same soft-delete semantics as 5.5, no grace). |
| 20.7 | `GET /admin/audit-log?actor_id=&action=&limit=` | F-ADMIN-6 | Append-only, paginated. |
| 20.8 | `PUT /chats/{chat_id}/bans/{user_id}` · `DELETE` · `GET /chats/{chat_id}/bans` | F-ADMIN-1 | Chat-level ban list (kick + block rejoin), needs `can_ban_members`. |
| 20.9 | `PATCH /chats/{chat_id}/members/{user_id}` with `restrict_until` | F-ADMIN-2 | Timed permission overrides (read-only etc.) via 10.4. |
| 20.10 | `GET /chats/{chat_id}/admin-log` | F-ADMIN-7 | Per-group "recent actions" (admins only). |

---

## 21. Endpoint index

122 P0/P1 endpoint operations (paired `PUT`/`DELETE` counted separately) plus 39
Phase-2 reserved operations (§17–§20). Phase = first phase the endpoint (or listed field
subset) ships. Rate class `rest.global` applies to all and is omitted.

| Method & path | §| Phase | Extra rate class | F-IDs |
|---|---|---|---|---|
| `POST /auth/register` | 3.1 | P0 | `auth.register` | F-AUTH-1 |
| `POST /auth/login` | 3.2 | P0 | `auth.login` | F-AUTH-2, F-AUTH-11 |
| `POST /auth/login/totp` | 3.3 | P0 | `auth.login` | F-AUTH-6 |
| `POST /auth/refresh` | 3.4 | P0 | — | F-AUTH-4 |
| `POST /auth/logout` | 3.5 | P0 | — | F-AUTH-3 |
| `POST /auth/password/change` | 3.6 | P0 | — | F-AUTH-7 |
| `POST /auth/password/reset/request` | 3.7 | P0 | `auth.reset` | F-AUTH-8 |
| `POST /auth/password/reset/confirm` | 3.8 | P0 | — | F-AUTH-8 |
| `POST /auth/totp/enroll` | 3.9 | P0 | — | F-AUTH-5 |
| `POST /auth/totp/enable` | 3.10 | P0 | — | F-AUTH-5 |
| `DELETE /auth/totp` | 3.11 | P0 | — | F-AUTH-5 |
| `GET /sessions` | 3.12 | P0 | — | F-AUTH-9/10 |
| `DELETE /sessions/{session_id}` | 3.13 | P0 | — | F-AUTH-10 |
| `DELETE /sessions/others` | 3.14 | P0 | — | F-AUTH-10 |
| `GET /invites` | 4.1 | P0 | — | F-AUTH-12 |
| `POST /invites` | 4.2 | P0 | — | F-AUTH-12 |
| `DELETE /invites/{invite_id}` | 4.3 | P0 | — | F-AUTH-12 |
| `GET /me` | 5.1 | P0 | — | F-USER-1 |
| `PATCH /me` | 5.2 | P0 | — | F-USER-1, F-USER-9 |
| `PUT /me/avatar` | 5.3 | P0 | — | F-USER-2 |
| `DELETE /me/avatar` | 5.4 | P0 | — | F-USER-2 |
| `DELETE /me` | 5.5 | P0 | — | F-SET-4 |
| `GET /users/{user_id}` | 5.6 | P0 | — | F-USER-1 |
| `GET /users` | 5.7 | P0 | `search` | F-USER-7 |
| `GET /contacts` | 5.8 | P0 | — | F-USER-3/4 |
| `POST /contacts` | 5.9 | P0 | — | F-USER-3 |
| `DELETE /contacts/{user_id}` | 5.10 | P0 | — | F-USER-3 |
| `GET /blocks` | 5.11 | P0 | — | F-USER-8, F-SET-3 |
| `PUT /blocks/{user_id}` | 5.12 | P0 | — | F-USER-8 |
| `DELETE /blocks/{user_id}` | 5.13 | P0 | — | F-USER-8 |
| `GET /chats` | 6.1 | P0 | — | F-CHAT-1 |
| `POST /chats` | 6.2 | P0 | — | F-CHAT-2, F-GRP-1, F-CHAN-1, F-CHAT-11 |
| `GET /chats/{chat_id}` | 6.3 | P0 | — | F-CHAT-1 |
| `PATCH /chats/{chat_id}` | 6.4 | P0 | — | F-GRP-7/10, F-CHAN-3 |
| `DELETE /chats/{chat_id}` | 6.5 | P0 | — | F-CHAT-7 |
| `DELETE /chats/{chat_id}/history` | 6.6 | P0 | — | F-CHAT-7 |
| `PUT`/`DELETE /chats/{chat_id}/pin` | 6.7 | P0 | — | F-CHAT-4 |
| `PUT /chats/{chat_id}/read-marker` | 6.8 | P0 | — | F-CHAT-8, F-MSG-11 |
| `PUT`/`DELETE /chats/{chat_id}/unread` | 6.9 | P0 | — | F-CHAT-8 |
| `PUT`/`DELETE /chats/{chat_id}/draft` | 6.10 | P0 | — | F-CHAT-5 |
| `PUT`/`DELETE /chats/{chat_id}/notifications` | 6.11 | P0 | — | F-CHAT-6, F-NOTIF-5 |
| `PUT`/`DELETE /chats/{chat_id}/archive` | 6.12 | P1 | — | F-CHAT-10 |
| `PUT`/`DELETE /chats/{chat_id}/auto-delete` | 6.13 | P1 | — | F-CHAT-12 |
| `GET /chats/{chat_id}/media` | 6.14 | P1 | — | F-CHAT-13 |
| `PUT`/`DELETE /chats/{chat_id}/avatar` | 6.15 | P1 | — | F-GRP-11 |
| `PUT`/`DELETE /chats/{chat_id}/slow-mode` | 6.16 | P1 | — | F-GRP-13 |
| `GET /chats/preview/{invite_code}` | 6.17 | P0 | — | F-GRP-3 |
| `POST /chats/join/{invite_code}` | 6.18 | P0 | — | F-GRP-3 |
| `POST /chats/{chat_id}/leave` | 6.19 | P0 | — | F-GRP-4, F-CHAN-2 |
| `GET /chats/{chat_id}/messages` | 7.1 | P0 | — | F-MSG-3/4 |
| `POST /chats/{chat_id}/messages` | 7.2 | P0 | `msg.send` | F-MSG-1/2/5/12/14/19/20/21, F-MEDIA-1…4 |
| `GET /chats/{chat_id}/messages/{message_id}` | 7.3 | P0 | — | F-MSG-4 |
| `PATCH /chats/{chat_id}/messages/{message_id}` | 7.4 | P0 | — | F-MSG-7 |
| `DELETE /chats/{chat_id}/messages/{message_id}` | 7.5 | P0 | — | F-MSG-8/9 |
| `POST /chats/{chat_id}/messages/bulk-delete` | 7.6 | P0 | — | F-MSG-8/9 |
| `POST /chats/{chat_id}/messages/forward` | 7.7 | P0 | `msg.send` | F-MSG-6 |
| `PUT`/`DELETE …/{message_id}/reaction` | 7.8 | P0 | `reaction.set` | F-MSG-10 |
| `GET …/{message_id}/reactions` | 7.9 | P0 | — | F-MSG-10 |
| `PUT`/`DELETE …/{message_id}/pin` | 7.10 | P0 | — | F-MSG-13/16 |
| `GET /chats/{chat_id}/pins` | 7.11 | P0 | — | F-MSG-13/16 |
| `GET …/{message_id}/receipts` | 7.12 | P0 | — | F-MSG-11 |
| `GET /chats/{chat_id}/messages/search` | 7.13 | P0 | `search` | F-SRCH-1/4/5 |
| `GET /chats/{chat_id}/scheduled` | 7.14 | P1 | — | F-MSG-19 |
| `PATCH /chats/{chat_id}/scheduled/{message_id}` | 7.15 | P1 | — | F-MSG-19 |
| `DELETE /chats/{chat_id}/scheduled/{message_id}` | 7.16 | P1 | — | F-MSG-19 |
| `POST …/scheduled/{message_id}/send-now` | 7.17 | P1 | `msg.send` | F-MSG-19 |
| `GET …/{message_id}/thread` | 7.18 | P1 | — | F-MSG-21 |
| `POST /chats/{chat_id}/messages/views` | 7.19 | P1 | — | F-CHAN-5 |
| `PUT`/`DELETE …/{message_id}/votes` | 8.1/8.2 | P1 | — | F-MSG-17/18 |
| `POST …/{message_id}/poll/close` | 8.3 | P1 | — | F-MSG-17 |
| `GET …/{message_id}/poll/voters` | 8.4 | P1 | — | F-MSG-17 |
| `POST /media/uploads` | 9.1 | P0 | `media.upload` | F-MEDIA-1…5 |
| `GET /media/uploads/{upload_id}/parts` | 9.2 | P0 | — | F-MEDIA-5 |
| `POST /media/uploads/{upload_id}/complete` | 9.3 | P0 | — | F-MEDIA-5/6 |
| `DELETE /media/uploads/{upload_id}` | 9.4 | P0 | — | F-MEDIA-5 |
| `GET /media/{attachment_id}/{variant}` | 9.5 | P0 | — | F-MEDIA-6/7 |
| `GET /chats/{chat_id}/members` | 10.1 | P0 | — | F-GRP-9 |
| `POST /chats/{chat_id}/members` | 10.2 | P0 | — | F-GRP-2 |
| `DELETE /chats/{chat_id}/members/{user_id}` | 10.3 | P0 | — | F-GRP-8 |
| `PATCH /chats/{chat_id}/members/{user_id}` | 10.4 | P0 | — | F-GRP-5/6, F-CHAN-6, F-ADMIN-2 |
| `POST /chats/{chat_id}/transfer-ownership` | 10.5 | P1 | — | F-GRP-14 |
| `GET /chats/{chat_id}/invite-links` | 10.6 | P0 | — | F-GRP-3/12 |
| `POST /chats/{chat_id}/invite-links` | 10.7 | P0 | — | F-GRP-3/12 |
| `PATCH /chats/{chat_id}/invite-links/{link_id}` | 10.8 | P1 | — | F-GRP-12 |
| `DELETE /chats/{chat_id}/invite-links/{link_id}` | 10.9 | P0 | — | F-GRP-12 |
| `PUT`/`DELETE /chats/{chat_id}/discussion` | 11.1 | P1 | — | F-CHAN-4 |
| `GET /folders` · `POST /folders` | 12.1/12.2 | P1 | — | F-CHAT-9 |
| `PATCH`/`DELETE /folders/{folder_id}` | 12.3/12.4 | P1 | — | F-CHAT-9 |
| `PUT /folders/order` | 12.5 | P1 | — | F-CHAT-9 |
| `GET /stickers/sets` · `POST /stickers/sets` | 13.1/13.2 | P1 | — | F-MEDIA-10/11/14 |
| `GET`/`DELETE /stickers/sets/{set_id}` | 13.3/13.7 | P1 | — | F-MEDIA-10/11 |
| `POST …/stickers` · `DELETE …/stickers/{sticker_id}` | 13.4/13.5 | P1 | — | F-MEDIA-11 |
| `PUT`/`DELETE /stickers/sets/{set_id}/install` | 13.6 | P1 | — | F-MEDIA-10 |
| `GET`/`PUT`/`DELETE /me/gifs…` | 13.8 | P1 | — | F-MEDIA-12 |
| `GET /search` | 14.1 | P1 | `search` | F-SRCH-3/4 |
| `GET`/`PATCH /settings` | 15.1/15.2 | P0 | — | F-SET-1/5 |
| `GET`/`PATCH /settings/notifications` | 15.3/15.4 | P0 | — | F-NOTIF-3/4/5 |
| `GET`/`POST /push-subscriptions` | 16.1/16.2 | P0 | — | F-NOTIF-1 |
| `DELETE /push-subscriptions/{subscription_id}` | 16.3 | P0 | — | F-NOTIF-1 |
| Calls: 7 endpoints | §17 | **P2 — reserved** | — | F-CALL-1…8 |
| Stories: 6 endpoints | §18 | **P2 — reserved** | — | F-STORY-1…5 |
| Bots: 6 mgmt + 7 bot-API methods | §19 | **P2 — reserved** | `bot.api` | F-BOT-1…6 |
| Admin/moderation: 10 endpoints | §20 | **P2 — reserved** | — | F-ADMIN-1…7 |

---

## 22. Open questions

| # | Question | Impact |
|---|---|---|
| OQ-1 | Foundation §6.2 names only `before_seq`/`after_seq`; this doc adds `around_seq` (and `around_date` for F-SRCH-5) as message-history parameters, as requested by docs/04-fsd.md §3.4 OQ-4. Should foundation §6.2 be amended to list all four? | Doc consistency only; behavior defined here. |
| OQ-2 | The 8 extension error codes (§1.3 †) and the `RateLimit-*` response headers are doc-08-owned additions. Propose promoting both to foundation §6.2 at the next version bump so docs 02/06/09 can cite them. | Cross-doc citation hygiene. |
| OQ-3 | `PUT /blocks/{user_id}` uses a `/blocks` collection with PUT-by-id for idempotency; foundation lists `/blocks` as a root but no verb style. Confirm PUT-set (vs POST + DELETE) is acceptable as the canonical pattern for boolean edges. | Minor API-style consistency. |
| OQ-4 | Read receipts (7.12) expose `last_read_seq` per member with no timestamp; real Telegram shows "seen at" times in small groups. Adding `read_at` would require per-message receipt rows, contradicting the ReadMarker model (foundation §4.2.7). Recommend keeping seq-only; flagging the UX gap for docs/01-prd.md. | Product-fidelity tradeoff, deliberate. |
| OQ-5 | P0 ships a single primary invite link per chat (10.6); multiple named links arrive with F-GRP-12 (P1). Foundation F-GRP-3 (P0) does not state the P0 link cardinality — confirm "exactly one primary link, regenerable by revoke+create" for P0. | GRP module P0 scope precision. |
| OQ-6 | Account deletion grace period is set to 7 days by FR-SET-4 (docs/02-srs.md OQ-4 proposes promoting it to foundation §6.5); this doc mirrors 7 days in 5.5. | None if SRS value is ratified. |

---

*End of REST API Reference v0.1. Machine-readable spec: [`api/openapi.yaml`](../api/openapi.yaml).*
