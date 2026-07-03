# Software Requirements Specification (SRS)

| Field   | Value      |
|---------|------------|
| Version | 0.1        |
| Status  | Draft      |
| Date    | 2026-07-03 |
| Product | Pigeon     |

This SRS follows the structure and intent of ISO/IEC/IEEE 29148. It derives every
functional requirement from the canonical feature inventory in
[docs/00-foundation.md](00-foundation.md) §3 and reuses its entity names, limits, error
codes, and event names verbatim.

---

## Table of Contents

- [1. Introduction](#1-introduction)
  - [1.1 Purpose](#11-purpose) · [1.2 Scope](#12-scope) · [1.3 Definitions](#13-definitions-acronyms-abbreviations) · [1.4 References](#14-references) · [1.5 Document conventions](#15-document-conventions)
- [2. Overall Description](#2-overall-description)
  - [2.1 Product perspective](#21-product-perspective) · [2.2 Product functions](#22-product-functions) · [2.3 User classes](#23-user-classes-and-characteristics) · [2.4 Operating environment](#24-operating-environment) · [2.5 Constraints](#25-design-and-implementation-constraints)
- [3. Functional Requirements](#3-functional-requirements)
  - [3.1 AUTH](#31-auth--authentication--sessions) · [3.2 USER](#32-user--users-profiles-contacts-presence) · [3.3 CHAT](#33-chat--chat-list--per-chat-state) · [3.4 MSG](#34-msg--messages) · [3.5 MEDIA](#35-media--media-files--expressive-content) · [3.6 GRP](#36-grp--groups) · [3.7 CHAN](#37-chan--channels) · [3.8 NOTIF](#38-notif--notifications) · [3.9 SRCH](#39-srch--search) · [3.10 SET](#310-set--settings--personal-data) · [3.11 CALL](#311-call--voice--video-calls-p2) · [3.12 BOT](#312-bot--bots--automation-p2p3) · [3.13 STORY](#313-story--stories-p2) · [3.14 ADMIN](#314-admin--moderation--instance-administration-p2)
- [4. External Interface Requirements](#4-external-interface-requirements)
- [5. Non-Functional Requirements](#5-non-functional-requirements)
- [6. Assumptions and Dependencies](#6-assumptions-and-dependencies)
- [7. Traceability](#7-traceability)
- [8. Open Questions](#8-open-questions)

---

## 1. Introduction

### 1.1 Purpose

This document specifies the functional and non-functional requirements of **Pigeon**, a
self-hosted, web-only Telegram Web clone for a single private friend group. It is the
authoritative statement of *what* the system shall do; *how* is specified in
[docs/05-hld.md](05-hld.md) and [docs/06-tsd.md](06-tsd.md). Its audience is the
implementing developers, the test-plan author ([docs/12-test-plan.md](12-test-plan.md)),
and reviewers validating scope against [docs/01-prd.md](01-prd.md).

### 1.2 Scope

In scope: everything in foundation §3 — 142 features across 14 modules, phased P0–P3.
P0 and P1 features receive fully elaborated requirements with acceptance criteria
(§3.1–§3.10); P2 and P3 features receive one-line requirements to be elaborated in a
later SRS revision (§3.11–§3.14 and P2/P3 sub-tables within earlier modules).

Out of scope (deliberate deviations D1–D11, foundation §2): MTProto, SMS/phone auth,
E2EE before P3, Premium/payments/ads/crypto, native apps, multi-region deployment,
Telegram catalog content, a separate "delivered" receipt state, and external search
infrastructure.

### 1.3 Definitions, Acronyms, Abbreviations

The glossary in [docs/00-foundation.md](00-foundation.md) §9 applies verbatim (Instance,
Chat, seq, Gap recovery, Read marker, Service message, Album, Entity range, Session,
etc.). Additional SRS-local terms:

| Term | Meaning |
|---|---|
| shall / should / may | Mandatory / recommended / optional, per RFC 2119 usage. |
| AC | Acceptance criteria: objectively checkable conditions that define "done" for an FR. |
| Pri | Requirement priority: **Must** (P0), **Should** (P1), **Could** (P2), **Roadmap** (P3). Priority is bound 1:1 to the feature's phase. |
| Verification code | T = test case (doc 12), D = demonstration, A = analysis/measurement (Grafana/Prometheus), I = inspection of code/config. |
| Visible message | A message in a chat the user is a member of, with `seq > cleared_up_to_seq`, not hidden by a MessageHide row, and not a delete-for-everyone tombstone. |

### 1.4 References

| Ref | Document |
|---|---|
| R1 | [docs/00-foundation.md](00-foundation.md) — canonical scope, F-IDs, limits, SLOs |
| R2 | [docs/01-prd.md](01-prd.md) — product goals, personas, prioritization |
| R3 | [docs/08-api-rest.md](08-api-rest.md) + [api/openapi.yaml](../api/openapi.yaml) — REST interface |
| R4 | [docs/09-api-realtime.md](09-api-realtime.md) — WS protocol |
| R5 | [docs/10-sla-slo.md](10-sla-slo.md) — SLO measurement & error budgets |
| R6 | [docs/11-security.md](11-security.md) — threat model, crypto, authn/z detail |
| R7 | [docs/12-test-plan.md](12-test-plan.md) — TCs + traceability matrix |
| R8 | RFC 6238 (TOTP), RFC 9457 (problem+json), RFC 8030/8291/8292 (Web Push/VAPID), WCAG 2.1 |

### 1.5 Document Conventions

- FR IDs are `FR-<MOD>-<n>`, dense per module, grouped by the 14 canonical module codes.
  Every FR cites ≥1 source F-ID; all 142 F-IDs are covered (§7).
- NFR IDs are `NFR-<n>` in one global sequence. **NFR-1…NFR-6 are pre-assigned in
  foundation §7 and reproduced verbatim**; this document numbers new NFRs from NFR-7.
- All limits and rate limits cited in ACs are the canonical values from foundation
  §6.5/§6.6; if a number here ever disagrees with foundation, foundation wins.
- Error `code` constants (e.g. `INVITE_INVALID`) are the canonical set from foundation §6.2.

---

## 2. Overall Description

### 2.1 Product Perspective

Pigeon is a new, self-contained system: one NestJS modular monolith behind Caddy on a
single VPS, one React SPA/PWA client, and self-hosted infrastructure services. It is not
a component of a larger product and has no upstream Telegram dependency.

```mermaid
flowchart LR
    subgraph Client["Browser (desktop / mobile, PWA)"]
        SPA["React SPA<br/>Zustand + Dexie cache<br/>Service worker"]
    end
    subgraph VPS["Single VPS (8 vCPU / 16 GB, Docker Compose)"]
        CADDY["Caddy<br/>TLS termination"]
        API["NestJS modular monolith<br/>REST /api/v1 + Socket.IO /ws"]
        WORK["BullMQ workers<br/>sharp / ffmpeg / push / webhooks"]
        PG[("PostgreSQL 16<br/>source of truth + FTS")]
        RD[("Redis 7<br/>presence, pub/sub, rate limits, queues")]
        MINIO[("MinIO<br/>S3 media storage")]
        LK["LiveKit SFU (P2)"]
    end
    PUSHSVC["Browser push services<br/>(FCM / Mozilla / APNs-web)"]
    SMTP["SMTP relay"]
    WEB["External websites<br/>(Open Graph fetch)"]
    BOTS["Bot webhook endpoints (P2)"]

    SPA -- "HTTPS REST" --> CADDY
    SPA -- "WSS Socket.IO" --> CADDY
    SPA -- "presigned media GET/PUT" --> CADDY
    CADDY --> API
    CADDY --> MINIO
    CADDY --> LK
    API --> PG
    API --> RD
    API --> MINIO
    WORK --> PG
    WORK --> RD
    WORK --> MINIO
    WORK -- "Web Push (VAPID)" --> PUSHSVC
    PUSHSVC -. "push events" .-> SPA
    API -- "invite / reset emails" --> SMTP
    WORK -- "OG fetch" --> WEB
    WORK -- "update delivery" --> BOTS
    SPA -. "WebRTC media (P2)" .-> LK
```

State-changing operations go through REST; the WS channel carries server→client fan-out
plus the two latency-critical client→server signals `chat.typing` and `chat.read`
(foundation §6.3). PostgreSQL is the single source of truth; Dexie is a client cache
reconciled via per-chat `seq`.

### 2.2 Product Functions

| Module | Scope (summary) | FRs | Phases |
|---|---|---|---|
| AUTH | Invite registration, login, TOTP 2FA, token rotation, sessions, brute-force defense | FR-AUTH-1…17 | P0 |
| USER | Profiles, avatars, contacts, presence/last seen, lookup, block | FR-USER-1…11 | P0/P1 |
| CHAT | Chat list, private chats, unread, pins, drafts, mute, folders, archive, auto-delete | FR-CHAT-1…13 | P0/P1 |
| MSG | Text, formatting, seq ordering, history, replies/forwards/edits/deletes, reactions, read receipts, mentions, pins, previews, typing, polls, scheduled, threads | FR-MSG-1…27 | P0–P3 |
| MEDIA | Photos, video, files, albums, chunked uploads, thumbnails, viewer, voice, stickers, GIFs, emoji | FR-MEDIA-1…15 | P0/P1 |
| GRP | Groups, membership, roles & permissions, invite links, slow mode, service messages | FR-GRP-1…16 | P0/P1 |
| CHAN | Broadcast channels, subscriptions, discussion groups, view counts | FR-CHAN-1…7 | P1/P3 |
| NOTIF | Web push, in-app notifications, settings, mutes, badges | FR-NOTIF-1…9 | P0/P1 |
| SRCH | In-chat, chat-list, and global search; filters; jump-to-date | FR-SRCH-1…6 | P0/P1 |
| SET | Theme, PWA/offline, blocked list, account deletion, privacy, storage | FR-SET-1…7 | P0–P2 |
| CALL | 1:1 and group voice/video via LiveKit, screen share | FR-CALL-1…8 | P2 |
| BOT | Bot accounts, HTTP API subset, webhooks, commands, inline keyboards | FR-BOT-1…8 | P2/P3 |
| STORY | 24 h stories, viewer, reactions, viewers list, replies | FR-STORY-1…5 | P2 |
| ADMIN | Bans, restrictions, reports, instance administration, audit logs | FR-ADMIN-1…7 | P2 |

### 2.3 User Classes and Characteristics

| Class | Description | Technical level | Key requirements |
|---|---|---|---|
| Member | One of ~30 invited friends; daily messaging on desktop and mobile browsers. | Mixed (novice–expert) | All P0/P1 messaging features; low-friction UX; PWA install. |
| Chat owner / chat admin | Member with elevated role in a specific group/channel (`chat_members.role`). | Mixed | GRP/CHAN permission features; moderation within their chats. |
| Instance admin | Operator-level administrator (`users` flag); manages invites, users, reports. | High | F-AUTH-12, ADMIN module, audit visibility. |
| Operator | Person running the VPS (typically also an instance admin). | High | Docs 13 runbooks; observability (NFR-35…37); backups (NFR-5). |
| Invite holder | Unauthenticated visitor holding a registration invite code. | Mixed | F-AUTH-1 registration flow only. |
| Bot (P2) | Programmatic account (`users.is_bot = true`) driven by an owner's software. | n/a | BOT module HTTP API; rate limits per foundation §6.6. |

### 2.4 Operating Environment

- **Server**: one VPS, 8 vCPU / 16 GiB RAM / NVMe SSD (≥500 GiB recommended), Linux
  (Ubuntu 22.04+ LTS), Docker Engine ≥24 with Compose v2. Services per foundation §5:
  Node 22 LTS, NestJS 10, PostgreSQL 16, Redis 7, MinIO, Caddy 2, LiveKit (P2),
  Prometheus/Grafana/Loki.
- **Client**: evergreen browsers per NFR-30; viewport widths ≥360 px; touch and
  pointer input; PWA installation on Chromium desktop/Android and iOS/iPadOS ≥16.4.
- **Network**: public HTTPS/WSS via Caddy on 443 (HTTP/2, HTTP/3); all other service
  ports bound to the Docker network only. Same-region users assumed for NFR-2.

### 2.5 Design and Implementation Constraints

| # | Constraint | Source |
|---|---|---|
| C1 | Single VPS, modular monolith; no sharding, multi-region, or autoscaling. | Foundation §1, D5 |
| C2 | Tech stack fixed per foundation §5 (React 18/Vite/Zustand/Dexie; NestJS 10/Node 22; Socket.IO 4; PostgreSQL 16; Redis 7 + BullMQ; MinIO; Caddy; LiveKit P2). | Foundation §5 |
| C3 | Standard HTTPS + WSS only; no custom wire protocol (no MTProto). | D1 |
| C4 | Auth is username/email + password + invite code, optional TOTP; no SMS. | D2 |
| C5 | All primary keys UUIDv7; per-chat `seq` is the sole ordering/sync key; timestamps `timestamptz`/ISO 8601 UTC. | Foundation §6.1 |
| C6 | REST under `/api/v1` with the canonical resource roots, cursor pagination, RFC 9457 errors; WS events named `domain.action` from the canonical list. | Foundation §6.2/§6.3 |
| C7 | All limits (§6.5) and rate limits (§6.6) enforced server-side; group cap 200. | Foundation §6.5/§6.6, D6 |
| C8 | Delivery states are sent → read; no "delivered" state in P0. | D10 |
| C9 | Search implemented with PostgreSQL FTS; no external search engine. | D11 |
| C10 | Media, stickers, GIFs, custom emoji are instance-hosted in MinIO only. | D9 |

---

## 3. Functional Requirements

Format: each P0/P1 requirement has a "shall" statement, source F-ID(s), priority
(bound to phase), and acceptance criteria. P2/P3 requirements are one-liners (light
tables) to be elaborated when their phase is planned. **Total: 156 FRs.**

### 3.1 AUTH — Authentication & Sessions

| FR-ID | Requirement | Source | Pri | Acceptance criteria |
|---|---|---|---|---|
| FR-AUTH-1 | The system shall register a new account given a unique username, unique email, a password, and a valid invite code, creating a User and an initial Session and returning auth tokens. | F-AUTH-1 | Must | Valid input → 201 with User + access JWT + `pigeon_rt` cookie; invalid/expired/exhausted code → `INVITE_INVALID`; duplicate username or email → `CONFLICT`; registration limited to 5/h per IP. |
| FR-AUTH-2 | The system shall validate registration fields: username `^[a-z][a-z0-9_]{4,31}$` (case-insensitive unique, stored lowercase), syntactically valid email, password 8–128 chars not on the top-10k common-password denylist. | F-AUTH-1 | Must | Each violation → `VALIDATION_FAILED` with per-field `errors[]`; `Password1` (denylisted) rejected; `ALICE` and `alice` collide. |
| FR-AUTH-3 | The system shall consume invite codes atomically within the registration transaction, incrementing `use_count` and rejecting codes past `expires_at` or `max_uses`. | F-AUTH-1, F-AUTH-12 | Must | Two concurrent registrations against a 1-use code → exactly one succeeds; the loser gets `INVITE_INVALID`. |
| FR-AUTH-4 | The system shall authenticate a user by username-or-email + password, issuing a 15-min access JWT and a 30-day rotating refresh token in the httpOnly `pigeon_rt` cookie (`SameSite=Strict`, path `/api/v1/auth`). | F-AUTH-2 | Must | Success creates a Session; wrong password and unknown identifier return the identical `INVALID_CREDENTIALS` response (no account-existence oracle). |
| FR-AUTH-5 | When the account has TOTP enabled, login shall withhold session tokens and return `TOTP_REQUIRED` with a single-use challenge token valid 5 minutes. | F-AUTH-6 | Must | No access/refresh token is issued before the second factor; expired challenge → restart login. |
| FR-AUTH-6 | The system shall verify TOTP codes per RFC 6238 (30 s step, ±1 step tolerance) or accept an unused recovery code, then complete login. | F-AUTH-6, F-AUTH-5 | Must | Valid code → session issued; invalid → `TOTP_INVALID` (counts toward FR-AUTH-16 limits); a TOTP code accepted once is rejected on replay within its window; each recovery code single-use. |
| FR-AUTH-7 | The system shall let a user enroll TOTP: generate a secret, present it as an `otpauth://` QR + manual key, activate only after one valid code, then display 10 single-use recovery codes exactly once. | F-AUTH-5 | Must | Enrollment without a confirming code leaves 2FA off; recovery codes are hashed at rest and not retrievable later. |
| FR-AUTH-8 | The system shall let a user disable TOTP only after re-authenticating with the current password plus a valid TOTP or recovery code. | F-AUTH-5 | Must | Missing/invalid factors → `TOTP_INVALID` or `INVALID_CREDENTIALS`; disable invalidates remaining recovery codes. |
| FR-AUTH-9 | Logout shall revoke the current session's refresh token, disconnect its WS connection, and delete its PushSubscriptions. | F-AUTH-3 | Must | Post-logout refresh attempt → `SESSION_REVOKED`; the session's socket is closed ≤5 s; no further pushes to that endpoint. |
| FR-AUTH-10 | Each token refresh shall rotate the refresh token and invalidate its predecessor; presentation of an already-rotated token shall revoke the entire session (reuse detection). | F-AUTH-4 | Must | Replay of a rotated token → 401 `SESSION_REVOKED` and both token lines dead; the legitimate client is forced to re-login. |
| FR-AUTH-11 | The system shall let a logged-in user change their password after re-entering the current password, with an option to revoke all other sessions. | F-AUTH-7 | Must | Wrong current password → `INVALID_CREDENTIALS`; with revoke flag, all other sessions receive `session.revoked` and their refresh tokens die. |
| FR-AUTH-12 | The system shall support password reset via an emailed single-use link (token TTL 60 min); completing the reset sets the new password and revokes all sessions. | F-AUTH-8 | Must | Request always returns 202 whether or not the email exists; expired/used token rejected; limited to 3 emails/h per account. |
| FR-AUTH-13 | The system shall allow up to 10 concurrent sessions per user; creating an 11th shall evict the least-recently-active session. | F-AUTH-9 | Must | Session #11 succeeds; the evicted session receives `session.revoked` (if connected) and its refresh token is invalid. |
| FR-AUTH-14 | The system shall list the user's active sessions with device label (parsed from User-Agent), IP address, `created_at`, `last_active_at`, and a current-session marker. | F-AUTH-10 | Must | `GET /api/v1/sessions` returns all live sessions; the calling session is flagged `current: true`. |
| FR-AUTH-15 | The system shall let a user revoke any single session or all sessions except the current one. | F-AUTH-10 | Must | Revoked session's WS receives `session.revoked` and is disconnected ≤5 s; its refresh token is rejected immediately with `SESSION_REVOKED`. |
| FR-AUTH-16 | The system shall lock an account for 15 minutes after 5 failed logins within 15 minutes, and throttle to 20 failed attempts/h per IP, using Redis counters. | F-AUTH-11 | Must | 6th attempt (even with correct password) → 429 `RATE_LIMITED` + `Retry-After`; lockout response is indistinguishable for existing vs non-existing accounts. |
| FR-AUTH-17 | Instance admins shall create, list, and revoke registration invite codes with expiry ≤30 days and max uses 1–50 (default 1), viewing `use_count` and redeeming users. | F-AUTH-12 | Must | Non-admin access to `/api/v1/invites` → `FORBIDDEN`; revoked code → `INVITE_INVALID` on use. |

### 3.2 USER — Users, Profiles, Contacts, Presence

| FR-ID | Requirement | Source | Pri | Acceptance criteria |
|---|---|---|---|---|
| FR-USER-1 | Every user shall have a profile — display name (1–64 chars), unique @username (5–32), bio (≤140) — viewable by all authenticated instance members. | F-USER-1 | Must | `GET /api/v1/users/{user_id}` returns the public profile for any member; deleted accounts render as "Deleted Account" (foundation §4.2.12). |
| FR-USER-2 | Users shall edit their own display name, bio, and username (uniqueness re-validated); changes shall fan out as `user.updated`. | F-USER-1 | Must | Username collision → `CONFLICT`; connected members see the new name without reload. |
| FR-USER-3 | Users shall upload, replace, or remove a profile avatar (JPEG/PNG/WebP ≤10 MiB), center-cropped square with server-generated 160/320/640 px variants + blurhash. | F-USER-2 | Must | Unsupported type → `UNSUPPORTED_MEDIA_TYPE`; removal reverts to initials placeholder; variants served via presigned URLs. |
| FR-USER-4 | Users shall add and remove contacts (directed edge) with an optional alias name; own sessions shall receive `contact.added` / `contact.removed`. | F-USER-3 | Must | Adding an existing contact is idempotent (200, unchanged); alias overrides display name only for the owning user. |
| FR-USER-5 | The system shall present the contact list with live presence, sortable by name and by last seen. | F-USER-4 | Must | List updates on `user.presence_changed` without refresh; deleted accounts drop out. |
| FR-USER-6 | The system shall mark a user online while ≥1 of their sockets is connected, and fan out `user.presence_changed` throttled to ≥30 s per user, respecting blocks and privacy settings. | F-USER-5 | Must | With 2 open sockets, closing 1 keeps the user online; closing both emits offline within one throttle window; blocked users never receive the event. |
| FR-USER-7 | The system shall record `last_seen_at` at final disconnect and display "last seen" to permitted members when the user is offline. | F-USER-6 | Must | Timestamp accuracy ±60 s; in P0 visible to all members, from P1 gated by F-SET-5 privacy choices. |
| FR-USER-8 | The system shall resolve users by exact or prefix @username match (≥2 chars, ≤20 results), excluding deleted accounts. | F-USER-7 | Must | `al` matches `alice`, `alan`; results ordered exact-first then alphabetical. |
| FR-USER-9 | Blocking a user shall prevent them from creating a private chat with, sending private messages to, or placing 1:1 calls (F-CALL-1/2) to the blocker, and shall hide the blocker's presence, last seen, and avatar updates from them. | F-USER-8 | Must | Blocked sender's send → `USER_BLOCKED`; blocked caller's call initiation → `USER_BLOCKED` and no `call.ringing` is emitted to the blocker; blocker appears permanently offline to the blocked user; shared group membership continues to function. |
| FR-USER-10 | Unblocking shall restore messaging and presence visibility prospectively; no retroactive backfill of presence history. | F-USER-8 | Must | After unblock, a new private message succeeds; block list (F-SET-3) no longer lists the user. |
| FR-USER-11 | Users shall customize their profile with an accent color (8 predefined choices) and up to 3 profile links, rendered on their profile page. | F-USER-9 | Should | Accent applies to the user's name/avatar ring for all viewers; invalid URL rejected with `VALIDATION_FAILED`. |

### 3.3 CHAT — Chat List & Per-Chat State

| FR-ID | Requirement | Source | Pri | Acceptance criteria |
|---|---|---|---|---|
| FR-CHAT-1 | The system shall present a live chat list ordered pinned-first, then by last visible message time, each row showing avatar, title, last-message preview (sender + text/type icon), timestamp, unread badge, mute and pin indicators. | F-CHAT-1 | Must | An incoming `message.new` reorders the list without refresh; previews respect delete/edit state. |
| FR-CHAT-2 | The system shall create-or-open a private chat with a given user idempotently. | F-CHAT-2 | Must | Two concurrent `POST /api/v1/chats {type:"private", user_id}` return the same `chat_id`; target who blocked the caller → `USER_BLOCKED`. |
| FR-CHAT-3 | The system shall compute per-chat unread count as visible messages with `seq > last_read_seq` (excluding own messages), a separate unread-mention badge, and expose totals for the PWA app badge. | F-CHAT-3 | Must | Client counts equal `sync.state` figures after reconnect; reading in one session zeroes badges in all sessions via `chat.read`. |
| FR-CHAT-4 | Users shall pin up to 5 chats in the main list (and up to 5 per folder), with user-controlled pin order. | F-CHAT-4 | Must | 6th pin → `VALIDATION_FAILED` with explanatory detail; pinned chats stay on top regardless of activity. |
| FR-CHAT-5 | The system shall persist per-chat drafts (text ≤4,096 UTF-16 units, entities, reply target) server-side and sync them to the user's other sessions via `chat.draft_updated`. | F-CHAT-5 | Must | Draft typed on device A appears on connected device B ≤2 s; chat list shows a "Draft:" preview; sending clears the draft everywhere. |
| FR-CHAT-6 | Users shall mute a chat for 1 h, 8 h, or forever and set per-chat notification overrides (sound, preview) stored as a NotificationSetting with `chat_id` set. | F-CHAT-6 | Must | Muted chat generates no push/sound; timed mutes lift automatically ±60 s; unread badge still increments. |
| FR-CHAT-7 | Users shall clear their own history (sets `chat_members.cleared_up_to_seq`) and delete a chat for themselves; in private chats the deleter may optionally delete for both members. | F-CHAT-7 | Must | Cleared messages vanish from history, search, and unread counts for that user only; "delete for both" clears both members' history and emits `chat.cleared`. |
| FR-CHAT-8 | Users shall mark a chat read in one tap (sets `last_read_seq = chats.last_seq`) and flag a chat as manually unread until it is next opened. | F-CHAT-8 | Must | Manual unread shows a badge without a count; opening the chat clears the flag. |
| FR-CHAT-9 | Users shall create up to 10 chat folders (name, position, include rules by chat type plus manual include/exclude, ≤200 chats each), rendered as tabs with per-folder unread counts; changes sync via `folder.updated`. | F-CHAT-9 | Should | 11th folder → `VALIDATION_FAILED`; a chat matching an include rule but manually excluded stays out; folder state identical across sessions. |
| FR-CHAT-10 | Users shall archive chats into a collapsed Archive section; an archived chat shall auto-unarchive when the user is mentioned in it. | F-CHAT-10 | Should | Archived chats generate no push unless mentioned; mention pops the chat back to the main list with a mention badge. |
| FR-CHAT-11 | The system shall provide Saved Messages as an auto-created `saved`-type chat with exactly one member, supporting all messaging, search, and media-gallery features. | F-CHAT-11 | Should | First open creates the chat idempotently; adding members is impossible; forwards to Saved Messages keep origin attribution. |
| FR-CHAT-12 | Chats shall support an auto-delete timer (24 h / 7 d / 31 d / custom 1 h–365 d) applying to messages sent after enabling; expiry performs delete-for-everyone; enabling/changing is permission-gated (`can_change_info` in groups, either party in private chats) and announced by a service message. | F-CHAT-12 | Should | Expired messages tombstone within 60 s of deadline on all clients; pre-existing messages are untouched. |
| FR-CHAT-13 | Each chat shall expose a shared-media gallery with tabs for media (photos+videos), files, links, voice, and music, cursor-paginated newest-first. | F-CHAT-13 | Should | Tabs load in ≤1 s p95 on cached chats; items deep-link to their message via jump-to-message. |

### 3.4 MSG — Messages

Message lifecycle (per-recipient read state omitted; governed by FR-MSG-13):

```mermaid
stateDiagram-v2
    [*] --> Composing : user types (Draft)
    Composing --> Published : POST accepted, seq assigned
    Composing --> Scheduled : scheduled_at set, no seq
    Scheduled --> Published : publish time, seq assigned
    Published --> Edited : edit ≤48 h (edited_at)
    Edited --> Edited : further edits
    Published --> Tombstone : delete for everyone
    Edited --> Tombstone : delete for everyone
    Published --> HiddenForUser : delete for me (MessageHide)
    Tombstone --> [*]
```

| FR-ID | Requirement | Source | Pri | Acceptance criteria |
|---|---|---|---|---|
| FR-MSG-1 | The system shall send plain-text messages of 1–4,096 UTF-16 code units carrying a client-generated `client_msg_id` (UUIDv7, unique per chat) for idempotency. | F-MSG-1 | Must | Retrying a send with the same `client_msg_id` returns the original message, never a duplicate; >4,096 units → `VALIDATION_FAILED`; rate limits 20 msg/min per chat, 60/min global. |
| FR-MSG-2 | The system shall assign each published message a per-chat monotonic `seq` starting at 1 inside the insert transaction (guarded by `chats.last_seq`); `(chat_id, seq)` is unique and never reused. | F-MSG-3 | Must | 100 concurrent sends to one chat yield seq values with no duplicates and no gaps; deletions leave numbering intact. |
| FR-MSG-3 | The client shall render an optimistic pending message immediately on send and reconcile it with the server Message (including `seq`) on ack; failures shall offer retry and delete. | F-MSG-1 | Must | Pending state visible <100 ms after submit; on ack the temp entry is replaced in place (no visual jump); duplicate rendering is impossible (keyed by `client_msg_id`). |
| FR-MSG-4 | Messages shall support entity-range formatting — bold, italic, underline, strikethrough, spoiler, monospace, and text links — stored as `{offset, length, type, url?}` arrays with UTF-16 offsets; entities may nest but not partially overlap. | F-MSG-2 | Must | Formatting round-trips exactly through send/edit/fetch; spoiler content is hidden until tapped; invalid ranges → `VALIDATION_FAILED`. |
| FR-MSG-5 | On (re)connect the client shall compare `sync.state` per-chat `last_seq` against its Dexie cache and backfill every gap via `GET …/messages?after_seq=`, within the NFR-3 budget. | F-MSG-3 | Must | Disconnect, receive 50 messages elsewhere, reconnect → all 50 present in order, zero duplicates, ≤5 s p95 total. |
| FR-MSG-6 | The system shall paginate history with `before_seq`/`after_seq` cursors (limit 1–100, default 50) back to `seq` 1, excluding messages hidden by MessageHide or `cleared_up_to_seq`. | F-MSG-4 | Must | Scrollback to the first message works in every chat; pages join with no gaps or overlaps at boundaries. |
| FR-MSG-7 | Users shall reply to a specific message; replies carry `reply_to_message_id`, render a quoted preview (sender + snippet/thumbnail), and support jump-to-original. | F-MSG-5 | Must | Jump scrolls to and highlights the original, loading intermediate history if needed; a deleted original renders "Deleted message" in the quote. |
| FR-MSG-8 | Users shall forward 1–100 messages to one or more chats with origin attribution ("Forwarded from {sender}"); target-chat permissions apply. | F-MSG-6 | Must | >100 selection → `VALIDATION_FAILED`; forwarding into a chat without `can_send_messages`/`can_send_media` → `FORBIDDEN`; media forwards reference the same Attachment objects (no re-upload). |
| FR-MSG-9 | Users shall edit their own text and captions within 48 h of sending; edits set `edited_at`, show an "edited" label, and propagate via `message.edited`. Polls and service messages are not editable. | F-MSG-7 | Must | Edit at 48 h + 1 min → `EDIT_WINDOW_EXPIRED`; all connected members see the new text ≤2 s; entities may be edited too. |
| FR-MSG-10 | Delete-for-me shall insert a MessageHide row hiding the message from all of the user's sessions and their search results, leaving other members unaffected. | F-MSG-8 | Must | Hidden message absent after reload and on the user's other devices; other members still see it. |
| FR-MSG-11 | Delete-for-everyone shall be available to the sender within 48 h and to chat admins with `can_delete_messages` without time limit; it sets `deleted_at`, nulls content (tombstone keeps `seq`), and fans out `message.deleted`. | F-MSG-9 | Must | Sender at 48 h + 1 min → `DELETE_WINDOW_EXPIRED`; admin deletion succeeds regardless of age; tombstones never reappear via pagination or search. |
| FR-MSG-12 | Users shall set exactly one emoji reaction per message (PUT is idempotent and replaces any prior reaction; DELETE removes it); reaction summaries fan out via `message.reactions_updated` and a who-reacted list is available on demand. | F-MSG-10 | Must | Second reaction by the same user replaces the first; counts update live for all members ≤2 s; limit 30 reactions/min per user. |
| FR-MSG-13 | The system shall maintain one ReadMarker per (user, chat) whose `last_read_seq` only increases; the sender's UI shall mark an own message read once any other member's `last_read_seq` ≥ its `seq` (states: sent → read, D10). | F-MSG-11 | Must | `chat.read` with a lower seq is ignored; read ticks update live; private chats use the peer's marker. |
| FR-MSG-14 | @username mentions shall offer member autocomplete, be stored as mention entities, highlight for the target, increment their unread-mention badge, and notify them even in muted chats. | F-MSG-12 | Must | Typing `@al` lists matching members; mention in a muted chat still pushes; badge clears when the mention message is read. |
| FR-MSG-15 | Users with pin permission shall pin one message per chat (P0), shown in a tappable banner; pin/unpin emit `message.pinned`/`message.unpinned` and a service message. | F-MSG-13 | Must | In groups requires `can_pin_messages`; pinning a second message replaces the banner (until F-MSG-16); banner tap jumps to the message. |
| FR-MSG-16 | The server shall fetch Open Graph metadata for the first URL in a message (5 s timeout, response capped 5 MiB, private/link-local IPs blocked per docs/11), cache it in LinkPreview (refresh after 7 days per docs/07-erd.md link_previews.expires_at), attach it asynchronously via `message.edited`, and honor a per-message sender opt-out. | F-MSG-14 | Must | Preview shows title/description/image ≤5 s after send when the site responds; `link_preview: false` suppresses it permanently; `http://10.0.0.1/x` is never fetched. |
| FR-MSG-17 | The system shall broadcast typing indicators: client emits `chat.typing` at most 1/4 s per chat (excess silently dropped), members see "X is typing…", auto-expiring 6 s after the last signal and cleared instantly when the message arrives. | F-MSG-15 | Must | Indicator never outlives 6 s of silence; own typing is not echoed back; multiple typers aggregate ("X and Y are typing…"). |
| FR-MSG-18 | Users with pin permission shall pin up to 100 messages per chat, with a cycling pinned bar (tap advances to next-older pin) and a dedicated pinned-messages view including unpin-all. | F-MSG-16 | Should | 101st pin → `VALIDATION_FAILED`; unpin-all requires `can_pin_messages` and emits one service message. |
| FR-MSG-19 | Users shall create polls (question ≤255 chars; 2–10 options ≤100 chars each) that are anonymous or public, single- or multiple-choice, with vote retraction and closing by the author or an admin; results fan out via `poll.updated`. | F-MSG-17 | Should | Vote totals update live for all members; retraction restores the pre-vote state; closed polls reject votes with `CONFLICT`. |
| FR-MSG-20 | Quiz-mode polls shall have exactly one correct option and optional explanation (≤200 chars); voters get instant correct/incorrect feedback and cannot retract. | F-MSG-18 | Should | Wrong answer reveals the correct option + explanation; quiz votes are immutable. |
| FR-MSG-21 | Users shall schedule messages (future `scheduled_at` ≤365 d, ≤100 pending per chat) visible only to the author until publish; the queue supports view, edit, cancel, and send-now; `seq` is assigned at publish. | F-MSG-19 | Should | Publish occurs within ±5 s of `scheduled_at`; recipients see a normal message; canceling removes it without trace. |
| FR-MSG-22 | Users shall send silent messages that deliver normally but trigger no push, sound, or toast for recipients. | F-MSG-20 | Should | Recipient badges update; no notification is emitted (FR-NOTIF-9); sender UI marks the send as silent. |
| FR-MSG-23 | Group messages and channel posts shall support reply threads with a thread view, per-thread unread state, and reply counts on the root message. | F-MSG-21 | Should | Thread replies do not disturb main-chat unread counts; root shows "N replies"; per-thread read markers sync across sessions. |

P2/P3 (one-line, elaborated in a later revision):

| FR-ID | Requirement | Source | Pri |
|---|---|---|---|
| FR-MSG-24 | Users shall share a static location (lat/lon) rendered as a map-preview message. | F-MSG-22 | Could |
| FR-MSG-25 | Users shall share an instance user's contact card as a message that deep-links to the profile. | F-MSG-23 | Could |
| FR-MSG-26 | The system shall offer a translate-message action calling a configurable external translation endpoint. | F-MSG-24 | Could |
| FR-MSG-27 | The system shall provide 1:1 E2EE secret chats (X3DH + Double Ratchet) per the docs/14 roadmap; design only, no implementation before P3. | F-MSG-25 | Roadmap |

### 3.5 MEDIA — Media, Files & Expressive Content

| FR-ID | Requirement | Source | Pri | Acceptance criteria |
|---|---|---|---|---|
| FR-MEDIA-1 | Users shall send photos (JPEG/PNG/WebP) auto-compressed to longest side ≤2,560 px (re-encoded JPEG/WebP), with optional caption ≤1,024 UTF-16 units; "send as file" preserves the original bytes. | F-MEDIA-1 | Must | Compressed photo ≤2,560 px on the long edge; caption over limit → `VALIDATION_FAILED`; send-as-file bypasses re-encode and arrives byte-identical. |
| FR-MEDIA-2 | Users shall send videos; a worker shall generate a poster thumbnail and an H.264/AAC MP4 playback rendition ≤1080p, while the original remains downloadable; the message is delivered immediately with blurhash poster and rendition status updated via `message.edited`. | F-MEDIA-2 | Must | A .mov upload becomes in-place playable once the rendition is ready (NFR-11); before that the message shows poster + "processing". |
| FR-MEDIA-3 | Users shall send arbitrary files up to 2 GiB, rendered with filename, size, mime-type icon, and a download action. | F-MEDIA-3 | Must | 2 GiB + 1 byte → `FILE_TOO_LARGE`; download restores the exact original (checksum match). |
| FR-MEDIA-4 | Users shall group 2–10 photos/videos into an album: a single Message with ordered Attachments, one collage rendering, one chat-list preview, and one notification. | F-MEDIA-4 | Must | 11 items → `VALIDATION_FAILED`; album arrives as one `message.new`; per-item captions preserved. |
| FR-MEDIA-5 | Uploads shall use sessions of 8 MiB chunks (`POST /api/v1/media/uploads` → chunk PUTs ≤4 in parallel → complete) with resume after interruption, progress reporting, and cancel; ≤3 concurrent file uploads per client; sessions expire after 24 h. | F-MEDIA-5 | Must | Killing the browser mid-upload then resuming re-sends only missing chunks; cancel frees server state; 31st file in 10 min → `RATE_LIMITED`. |
| FR-MEDIA-6 | The system shall generate thumbnails (320/800 px variants) and blurhash placeholders for every photo and video poster; photo thumbnails + blurhash are computed at upload completion so the delivered Message already carries them. | F-MEDIA-6 | Must | `message.new` for a photo includes blurhash + dimensions; clients render the placeholder in <50 ms before any network fetch. |
| FR-MEDIA-7 | The client shall provide a full-screen media viewer with zoom (wheel/pinch), swipe/arrow navigation across the chat's media, download, and jump-to-message; Esc closes. | F-MEDIA-7 | Must | Arrow keys navigate; viewer preloads ±1 neighbor; jump-to-message lands highlighted in history. |
| FR-MEDIA-8 | All media downloads shall use short-lived presigned MinIO URLs (TTL ≤10 min) issued only to members of the owning chat; object keys are non-guessable UUIDs. | F-MEDIA-1, F-MEDIA-2, F-MEDIA-3, F-MEDIA-7 | Must | Non-member URL request → `CHAT_ACCESS_DENIED`; an expired presigned URL returns 403 from MinIO; MinIO is unreachable except via Caddy. |
| FR-MEDIA-9 | Users shall record and send Opus voice messages ≤30 min with a stored waveform vector (≤100 samples) and playback at 1× / 1.5× / 2×. | F-MEDIA-8 | Should | Recording UI shows elapsed time and cancel-slide; waveform renders before audio loads; 30 min hard stop. |
| FR-MEDIA-10 | Users shall record circular video notes ≤60 s at 384×384, rendered as round in-chat players. | F-MEDIA-9 | Should | 61 s recording is prevented client-side and rejected server-side; playback is inline without the lightbox. |
| FR-MEDIA-11 | Users shall send WebP stickers from installed sets via a sticker picker with recents and per-set tabs; stickers are `Message.type = sticker`. | F-MEDIA-10 | Should | Recents ordered by last use (≤30 kept); sticker messages render at fixed 512-px-max box without caption. |
| FR-MEDIA-12 | Users shall create, name, edit, share (via link), install, and uninstall instance-hosted sticker sets of ≤120 stickers, each 512×512 WebP ≤512 KiB with an associated emoji. | F-MEDIA-11 | Should | 121st sticker → `VALIDATION_FAILED`; oversized file → `FILE_TOO_LARGE`; uninstalling hides the set from the picker but not already-sent stickers. |
| FR-MEDIA-13 | Users shall send GIFs, which the server auto-converts to looping silent MP4; a saved-GIFs collection (≤200) is available in the picker. | F-MEDIA-12 | Should | GIF plays looping and muted; "save GIF" adds to the collection from any received GIF; 201st save evicts the oldest. |
| FR-MEDIA-14 | The client shall provide a full Unicode emoji picker with search (name/shortcode), categories, persisted skin-tone preference, and ≤30 recents. | F-MEDIA-13 | Should | Search "thumb" finds 👍; chosen skin tone persists across sessions; picker opens in <150 ms. |
| FR-MEDIA-15 | The system shall support instance-hosted custom emoji (100×100 WebP ≤256 KiB, in `custom_emoji`-kind StickerSets) usable inline via entity ranges and as reactions, with plain-emoji fallback text. | F-MEDIA-14 | Should | Custom emoji render inline at text height; a client missing the asset shows the fallback Unicode emoji; usable as a reaction from P1. |

### 3.6 GRP — Groups

| FR-ID | Requirement | Source | Pri | Acceptance criteria |
|---|---|---|---|---|
| FR-GRP-1 | Users shall create a group with title (1–128), optional description (≤512), and initial members; the creator becomes `owner` and a "created" service message is written. | F-GRP-1 | Must | Group appears in all initial members' chat lists via `chat.created`; title over limit → `VALIDATION_FAILED`. |
| FR-GRP-2 | Members with effective `can_add_members` shall add users up to 200 total members; new members shall see the full prior history. | F-GRP-2 | Must | 201st member → `MEMBER_LIMIT_REACHED`; `chat.member_added` + service message emitted; added user can scroll to `seq` 1. |
| FR-GRP-3 | Users shall join a group through a valid invite link (not expired, not exhausted); joining when already a member is idempotent. | F-GRP-3 | Must | Expired/exhausted link → `INVITE_INVALID`; join increments the link's use count atomically and writes a "joined" service message. |
| FR-GRP-4 | Members shall leave a group at any time, except the owner, who must first transfer ownership (FR-GRP-16). | F-GRP-4 | Must | Owner leave attempt → `CONFLICT` with detail "transfer ownership first"; leaving writes a service message and stops all notifications. |
| FR-GRP-5 | Each group shall enforce the role hierarchy `owner` > `admin` > `member` with exactly one owner; role changes fan out via `chat.member_updated`. Only the owner shall promote or demote admins. | F-GRP-5 | Must | Second owner is impossible at the API level; admin attempting to promote → `FORBIDDEN`. |
| FR-GRP-6 | Admin capabilities shall be controlled by per-admin permission flags from the canonical set: `can_send_messages`, `can_send_media`, `can_add_members`, `can_pin_messages`, `can_change_info`, `can_delete_messages`, `can_ban_members`, `can_manage_calls`, `can_manage_links` (`can_post` is channel-only). | F-GRP-6 | Must | An admin without `can_delete_messages` cannot delete others' messages (`FORBIDDEN`); flag edits take effect on the next request without re-login. |
| FR-GRP-7 | Each group shall have default member permissions (`can_send_messages`, `can_send_media`, `can_add_members`, `can_pin_messages`, `can_change_info`) applying to all `member`-role users; editing defaults requires `can_ban_members`. | F-GRP-7 | Must | Turning off `can_send_media` blocks media sends by members immediately (`FORBIDDEN`) while admins are unaffected. |
| FR-GRP-8 | The server shall enforce role and permission checks on every gated REST and WS operation; the effective permission of a member is the group default, of an admin their flag set, of the owner everything. | F-GRP-6, F-GRP-7 | Must | Direct API calls bypassing the UI are rejected with `FORBIDDEN`/`CHAT_ACCESS_DENIED`; permission checks are covered by tests per module. |
| FR-GRP-9 | Admins with `can_ban_members` shall remove (kick) members; the removed user keeps the chat read-only in their list until they delete it. | F-GRP-8 | Must | Kicked user's sockets leave the chat room ≤5 s and further sends → `CHAT_ACCESS_DENIED`; `chat.member_removed` + service message emitted. |
| FR-GRP-10 | The system shall provide a cursor-paginated member list (50/page) showing role badges and presence, ordered owner + admins first, then online members, then alphabetical. | F-GRP-9 | Must | 200-member list loads first page ≤500 ms p95; presence updates live. |
| FR-GRP-11 | Users with `can_change_info` shall edit the group title and description; title changes write a service message and fan out `chat.updated`. | F-GRP-10 | Must | Member without permission → `FORBIDDEN`; all members see the new title without reload. |
| FR-GRP-12 | The system shall write service messages (`Message.type = service`, with normal `seq`) for: group created, member joined/added, member left/removed, title changed, photo changed, message pinned, auto-delete changed, ownership transferred. | F-GRP-15 | Must | Service messages render centered, are unreactable and uneditable, and participate in unread counts. |
| FR-GRP-13 | Users with `can_change_info` shall set, change, or remove a group avatar (processed like user avatars: square crop, 160/320/640 px + blurhash). | F-GRP-11 | Should | Change writes a "photo changed" service message; removal reverts to a generated initials tile. |
| FR-GRP-14 | Users with `can_manage_links` shall create, list, rename, and revoke multiple named invite links per group, each with optional expiry and usage limit 1–200; per-link join counts are tracked. | F-GRP-12 | Should | Revocation invalidates the link immediately (`INVITE_INVALID`); use counts are exact under concurrent joins. |
| FR-GRP-15 | Groups shall support slow mode (10 s / 30 s / 1 m / 5 m / 15 m / 1 h) enforcing a per-member minimum send interval, with owner/admins exempt; the composer shows a countdown. | F-GRP-13 | Should | Early send → `SLOW_MODE_ACTIVE` with `retry_after` seconds; enforcement is server-side (UI bypass impossible). |
| FR-GRP-16 | The owner shall transfer ownership to another member after re-authenticating with their password; the previous owner becomes an admin with all flags; a service message records the transfer. | F-GRP-14 | Should | Transfer without re-auth → `UNAUTHORIZED`; post-transfer there is exactly one owner; the event appears in `chat.member_updated` for both users. |

### 3.7 CHAN — Channels

| FR-ID | Requirement | Source | Pri | Acceptance criteria |
|---|---|---|---|---|
| FR-CHAN-1 | Users shall create broadcast channels (title ≤128, description ≤512) where only admins with `can_post` may publish; subscribers have read-only access. | F-CHAN-1 | Should | Subscriber send attempt → `FORBIDDEN`; channel appears with a distinct icon in the chat list. |
| FR-CHAN-2 | Users shall subscribe to channels via invite link or search and unsubscribe at any time; subscriber count is visible on the channel profile. | F-CHAN-2 | Should | Join/leave are idempotent; unsubscribing removes the chat from the list without deleting read state. |
| FR-CHAN-3 | Channel posts shall display the channel's identity (name + avatar) as sender, with an optional per-channel "sign posts" toggle appending the author's name. | F-CHAN-3 | Should | With signatures off, the author is not exposed via API or UI; toggling affects only future posts. |
| FR-CHAN-4 | A channel shall support linking one discussion group; each channel post is auto-mirrored to the group as the root of a comment thread (F-MSG-21) and posts show a "discuss/comments" affordance with reply count. | F-CHAN-4 | Should | Unlinking stops mirroring but keeps prior threads; comments deep-link from the channel post. |
| FR-CHAN-5 | Channels shall count unique views per post per subscriber and display the count on each post. | F-CHAN-5 | Should | Repeat views by the same user do not increment; counts eventually consistent ≤60 s. |
| FR-CHAN-6 | Channel admin permissions shall use the canonical flags with channel semantics: `can_post`, `can_change_info`, `can_delete_messages`, `can_manage_links`, `can_ban_members` (subscriber management). | F-CHAN-6 | Should | An admin without `can_post` can manage subscribers but not publish; enforcement is server-side. |
| FR-CHAN-7 | The system shall support live video broadcasts in channels per the docs/14 roadmap; no implementation before P3. | F-CHAN-7 | Roadmap | — |

### 3.8 NOTIF — Notifications

| FR-ID | Requirement | Source | Pri | Acceptance criteria |
|---|---|---|---|---|
| FR-NOTIF-1 | The system shall deliver Web Push (VAPID) notifications to every subscribed session of a user who is offline or whose sessions are all unfocused, containing sender, chat, snippet (subject to FR-NOTIF-5), and a deep link to the chat. | F-NOTIF-1 | Must | Push enqueued ≤5 s after message persist (NFR-9); clicking the notification opens the correct chat; no push while a focused session exists. |
| FR-NOTIF-2 | Push subscriptions shall be bound to a Session (`POST /api/v1/push-subscriptions`), replaced on endpoint rotation, deleted on logout/revocation, and pruned when the push service returns 404/410. | F-NOTIF-1 | Must | Revoking a session stops its pushes immediately; dead endpoints are removed after one failed delivery. |
| FR-NOTIF-3 | While the app is open, events in unfocused chats shall raise an in-app toast (with optional sound) and update the document title unread counter; clicking the toast navigates to the chat. | F-NOTIF-2 | Must | No toast for the currently focused chat; title shows total unread like "(3) Pigeon". |
| FR-NOTIF-4 | Users shall configure global notification toggles for private chats, groups, and channels independently, plus sound on/off, stored as the NotificationSetting with `chat_id NULL`. | F-NOTIF-3 | Must | Disabling "groups" stops push/toast for all groups but leaves badges; settings sync to all sessions. |
| FR-NOTIF-5 | Users shall enable preview privacy that replaces message text and/or sender name in push payloads with a generic "New message". | F-NOTIF-4 | Must | With both hidden, the push reveals neither sender nor content; in-app toasts are unaffected. |
| FR-NOTIF-6 | Mute durations of 1 h, 8 h, and forever shall be available globally and per chat; timed mutes lift automatically. | F-NOTIF-5 | Must | Mute state survives reload and syncs across sessions; expiry accuracy ±60 s. |
| FR-NOTIF-7 | The PWA shall set the app icon badge via the Badging API to unread from unmuted chats plus unread mentions from muted chats. | F-NOTIF-6 | Must | Badge updates ≤2 s after `chat.read` from any session; clears to zero when nothing is unread; degrades silently where unsupported. |
| FR-NOTIF-8 | The system shall suppress notifications for: muted chats (except mentions per FR-MSG-14), blocked senders, the user's own messages, the currently focused chat, and silent messages. | F-NOTIF-1, F-NOTIF-2, F-NOTIF-5, F-NOTIF-7 | Must | Each suppression rule has a dedicated test; suppression is decided server-side for push and client-side for toasts. |
| FR-NOTIF-9 | Silent messages (F-MSG-20) shall deliver with a `silent` flag causing recipients' sessions to skip push, sound, and toast while still updating unread counts. | F-NOTIF-7 | Should | A silent message never triggers a push even for offline users; badge still increments. |

### 3.9 SRCH — Search

| FR-ID | Requirement | Source | Pri | Acceptance criteria |
|---|---|---|---|---|
| FR-SRCH-1 | The system shall provide full-text search within one chat (PostgreSQL FTS, websearch-style query syntax, query ≤256 chars) with newest-first results and next/previous match navigation that jumps to and highlights each hit in history. | F-SRCH-1 | Must | Query "pizza friday" finds messages containing both terms; navigation loads surrounding context; limit 30 queries/min. |
| FR-SRCH-2 | The chat list shall be filterable by chat title, contact name/alias, and @username, with results grouped into chats and contacts. | F-SRCH-2 | Must | Filtering is local-first (cached data) with server fallback; empty query restores the normal list. |
| FR-SRCH-3 | Search shall respect visibility: only chats the requester is a member of, excluding MessageHide rows, messages ≤ `cleared_up_to_seq`, and delete-for-everyone tombstones. | F-SRCH-1, F-SRCH-3 | Must | A message hidden via delete-for-me never appears in that user's results but does in others'; leaving a group removes it from global search scope. |
| FR-SRCH-4 | Global search shall query messages across all of the requester's chats plus users (by name/@username) and joinable channels, ranked by FTS relevance and recency. | F-SRCH-3 | Should | Sections: chats/contacts, messages, channels; p95 latency per NFR-10; pagination via cursor. |
| FR-SRCH-5 | Search results shall be filterable by type — media, files, links, voice — and by sender. | F-SRCH-4 | Should | Filter "files from @bob" returns only Bob's file messages; filters combine with the text query. |
| FR-SRCH-6 | Users shall jump to a date in any chat via a calendar control, loading the messages around the first message of the chosen day. | F-SRCH-5 | Should | Days with no messages land on the nearest earlier message; calendar marks days that have messages (best effort from cache). |

### 3.10 SET — Settings & Personal Data

| FR-ID | Requirement | Source | Pri | Acceptance criteria |
|---|---|---|---|---|
| FR-SET-1 | Users shall switch between light, dark, and follow-system themes; the choice persists per user (server-side) and applies without reload, including PWA `theme-color`. | F-SET-1 | Must | Theme survives logout/login and applies on all the user's sessions; system-change events switch follow-system clients live. |
| FR-SET-2 | The client shall be an installable PWA (manifest + service worker) whose shell loads offline and renders cached recent chats and messages from Dexie read-only, with a visible offline indicator; composer input is preserved as a local draft and synced on reconnect. | F-SET-2 | Must | Airplane-mode reload shows the chat list and cached history in <2 s; no data loss of typed text; reconnect triggers FR-MSG-5 sync. |
| FR-SET-3 | A settings page shall list all blocked users and allow unblocking (F-USER-8/10). | F-SET-3 | Must | List reflects blocks made anywhere in the app; unblock takes effect immediately. |
| FR-SET-4 | Users shall delete their own account after re-authenticating (password + TOTP if enabled), with a 7-day grace period during which logging in cancels deletion; after grace the account is soft-deleted per foundation §4.2.12: display anonymized to "Deleted Account", sessions, push subscriptions, contacts, drafts, and personal settings purged; messages remain unless individually deleted. | F-SET-4 | Must | During grace the account is inaccessible to others; day-8 login is rejected; the username is released after purge. |
| FR-SET-5 | Users shall control who sees their last seen, profile photo, and who may add them to groups — each independently set to everyone / contacts / nobody — enforced server-side. | F-SET-5 | Should | With last-seen = contacts, non-contacts see only coarse status ("recently"); group-add violation → `FORBIDDEN` with detail; API responses omit the protected fields. |
| FR-SET-6 | Users shall view local storage usage (Dexie + cached media, total and per chat) and purge the media cache or all local data without logging out. | F-SET-6 | Should | Purge frees the reported bytes (±10%); the app remains functional and re-fetches on demand. |
| FR-SET-7 | Users shall export their own messages and profile as machine-readable JSON plus media files, per docs/14 roadmap scheduling. | F-SET-7 | Could | — |

### 3.11 CALL — Voice & Video Calls (P2)

One-line requirements; full elaboration when P2 is planned. All calls use WebRTC via
self-hosted LiveKit (foundation §5); signaling events per foundation §6.3.

| FR-ID | Requirement | Source | Pri |
|---|---|---|---|
| FR-CALL-1 | Users shall place 1:1 voice calls between two instance users. | F-CALL-1 | Could |
| FR-CALL-2 | Users shall place 1:1 video calls with camera toggle. | F-CALL-2 | Could |
| FR-CALL-3 | Groups shall host multi-party voice rooms attached to the group chat. | F-CALL-3 | Could |
| FR-CALL-4 | Groups shall host multi-party video calls (≤30 participants) with speaker/grid layouts. | F-CALL-4 | Could |
| FR-CALL-5 | Any call shall support sharing a screen/window/tab. | F-CALL-5 | Could |
| FR-CALL-6 | Calls shall produce call-log messages (missed/declined/duration) in the chat. | F-CALL-6 | Could |
| FR-CALL-7 | Incoming calls shall ring across all sessions (`call.ringing`) with push wake-up. | F-CALL-7 | Could |
| FR-CALL-8 | In-call controls shall include mute, camera on/off, device selection, and participant management (`can_manage_calls`). | F-CALL-8 | Could |

### 3.12 BOT — Bots & Automation (P2/P3)

| FR-ID | Requirement | Source | Pri |
|---|---|---|---|
| FR-BOT-1 | Instance admins shall create bot accounts (`users.is_bot = true`) with API tokens owned by a human user. | F-BOT-1 | Could |
| FR-BOT-2 | The system shall expose a Telegram-style bot HTTP API subset (`/api/v1/bot/<token>/<method>`: sendMessage, editMessage, getUpdates, …) per deviation D8. | F-BOT-2 | Could |
| FR-BOT-3 | The system shall deliver bot updates to registered HTTPS webhooks with secret verification and retry (×5, backoff 1 s→5 min). | F-BOT-3 | Could |
| FR-BOT-4 | Bots shall register /commands surfaced in an autocomplete menu and dispatched to the bot. | F-BOT-4 | Could |
| FR-BOT-5 | Bot messages shall support inline keyboards whose buttons emit callback queries. | F-BOT-5 | Could |
| FR-BOT-6 | Bots shall be addable to groups with privacy mode (commands/mentions only vs all messages). | F-BOT-6 | Could |
| FR-BOT-7 | The system shall support embedded bot mini-apps per the docs/14 roadmap only. | F-BOT-7 | Roadmap |
| FR-BOT-8 | The system shall support bot-driven payments per the docs/14 roadmap only. | F-BOT-8 | Roadmap |

### 3.13 STORY — Stories (P2)

| FR-ID | Requirement | Source | Pri |
|---|---|---|---|
| FR-STORY-1 | Users shall post photo/video (≤60 s) stories with captions that expire 24 h after posting. | F-STORY-1 | Could |
| FR-STORY-2 | The client shall show story rings atop the chat list with a tap-through viewer and progress bars. | F-STORY-2 | Could |
| FR-STORY-3 | Viewers shall react to a story with an emoji visible to the author. | F-STORY-3 | Could |
| FR-STORY-4 | Authors shall see who viewed each story and when (`story.viewed`). | F-STORY-4 | Could |
| FR-STORY-5 | Viewers shall reply to a story, delivered as a 1:1 message referencing the story. | F-STORY-5 | Could |

### 3.14 ADMIN — Moderation & Instance Administration (P2)

| FR-ID | Requirement | Source | Pri |
|---|---|---|---|
| FR-ADMIN-1 | Chat admins with `can_ban_members` shall ban users (kick + prevent rejoin) with a per-chat banned list. | F-ADMIN-1 | Could |
| FR-ADMIN-2 | Chat admins shall restrict members via per-member permission overrides (e.g. read-only) with optional expiry. | F-ADMIN-2 | Could |
| FR-ADMIN-3 | Members shall report messages/users with a reason category, creating a Report. | F-ADMIN-3 | Could |
| FR-ADMIN-4 | Instance admins shall triage reports in a review queue: dismiss, delete content, or sanction the user. | F-ADMIN-4 | Could |
| FR-ADMIN-5 | Instance admins shall suspend, reactivate, and delete accounts (`ACCOUNT_SUSPENDED` on access). | F-ADMIN-5 | Could |
| FR-ADMIN-6 | The system shall keep an append-only AuditLog of security- and moderation-relevant actions with actor, action, target, and metadata. | F-ADMIN-6 | Could |
| FR-ADMIN-7 | Each group shall expose a "recent actions" admin log visible to its admins. | F-ADMIN-7 | Could |

---

## 4. External Interface Requirements

### 4.1 User Interface

Single responsive SPA (desktop two/three-pane layout; mobile single-pane stack with
navigation), installable as a PWA. Screen-level behavior is owned by
[docs/04-fsd.md](04-fsd.md). UI-wide obligations: viewport ≥360 px (NFR-27), WCAG 2.1 AA
(NFR-29), dark/light theming (FR-SET-1), offline shell (FR-SET-2).

### 4.2 REST API

| Aspect | Value |
|---|---|
| Base | `https://<host>/api/v1`, JSON with `snake_case` fields |
| Spec owner | [docs/08-api-rest.md](08-api-rest.md) + [api/openapi.yaml](../api/openapi.yaml) |
| Auth | `Authorization: Bearer <access JWT>` (15 min); refresh via `pigeon_rt` cookie on `/api/v1/auth/*` |
| Errors | RFC 9457 `application/problem+json` with canonical `code` constants (foundation §6.2) |
| Pagination | Cursor-based (`limit` 1–100 default 50, opaque `next_cursor`); messages additionally `before_seq`/`after_seq` |
| Resource roots | Exactly the canonical set: `/auth`, `/users`, `/me`, `/contacts`, `/blocks`, `/chats`, `/chats/{chat_id}/messages`, `/chats/{chat_id}/members`, `/chats/{chat_id}/invite-links`, `/media`, `/stickers`, `/folders`, `/search`, `/settings`, `/sessions`, `/invites`, `/push-subscriptions`, `/calls`, `/stories`, `/bots`, `/bot/<token>/<method>`, `/admin` |
| Rate limiting | 429 + `Retry-After`, limits per foundation §6.6 |

### 4.3 WebSocket (Realtime)

Socket.IO 4 over WSS at `/ws`, default namespace, JWT in handshake `auth.token`, one
connection per session; rooms `user:{user_id}` and `chat:{chat_id}`. Event names and
directions are exactly the canonical list in foundation §6.3; payload schemas are owned
by [docs/09-api-realtime.md](09-api-realtime.md). Client→server events are limited to
`chat.typing` and `chat.read`; all other state changes go through REST. On connect the
server emits `sync.state`; gap recovery per FR-MSG-5 within NFR-3.

### 4.4 Web Push

RFC 8030/8291/8292 (VAPID) via the `web-push` library to browser push services
(FCM, Mozilla autopush, Apple web push). Payloads are encrypted (aes128gcm), ≤4 KB,
and contain only what FR-NOTIF-5 permits. Subscription lifecycle per FR-NOTIF-2. VAPID
keys are instance secrets (docs/13 owns rotation).

### 4.5 Object Storage (S3 / MinIO)

All media in MinIO buckets accessed with the AWS S3 API. Clients never receive MinIO
credentials; they use short-lived presigned URLs (≤10 min, FR-MEDIA-8) for GET and
chunk PUT. Multipart/chunk semantics per FR-MEDIA-5 (8 MiB parts). MinIO is reachable
only through Caddy path routing; bucket layout and retention are owned by
[docs/13-deployment-ops.md](13-deployment-ops.md).

### 4.6 LiveKit (P2)

Self-hosted LiveKit SFU for CALL features: the API server creates rooms and mints
short-lived room access tokens (server SDK); clients connect with WebRTC
(DTLS-SRTP). Call signaling (`call.*` events) stays on the Pigeon WS channel; media
flows client↔LiveKit. Not deployed before P2.

### 4.7 SMTP (Email)

Outbound-only SMTP relay (operator-configured host/port/credentials, STARTTLS or
implicit TLS) used for: password reset links (FR-AUTH-12) and optional invite-code
delivery (FR-AUTH-17). No inbound email. Sending failures are retried via BullMQ
(×5, exponential backoff); reset requests still return 202 regardless of relay outcome.

### 4.8 Outbound HTTP Fetchers

- **Link-preview fetcher** (FR-MSG-16): GET with 5 s timeout, ≤5 MiB, ≤3 redirects,
  User-Agent `PigeonBot/1.0 (+link-preview)`; SSRF guard blocks private, loopback, and
  link-local address ranges (docs/11).
- **Bot webhooks** (P2, FR-BOT-3): HTTPS POST with shared-secret header, retry ×5.
- **Translation endpoint** (P2, FR-MSG-26): operator-configured HTTPS API; disabled by
  default.

---

## 5. Non-Functional Requirements

NFR-1…NFR-6 are copied **verbatim** from foundation §7 (also elaborated in
[docs/10-sla-slo.md](10-sla-slo.md)); NFR-7 onward are defined here. Verification codes:
T = test, D = demonstration, A = analysis/measurement, I = inspection.

### 5.1 Performance

| NFR-ID | Requirement | Target | Ver. |
|---|---|---|---|
| NFR-2 | Message send → recipient render latency, same region. | **p95 < 500 ms** | A, T |
| NFR-3 | WS reconnect + full gap recovery. | **p95 < 5 s** | A, T |
| NFR-6 | UI initial load (cold, 4G). | **p75 < 2.5 s** | A |
| NFR-7 | REST server-side latency (excluding media upload/transcode endpoints). | Reads p95 < 200 ms; writes p95 < 400 ms | A |
| NFR-8 | Server fan-out: message accepted → WS emit to recipients. | p95 < 200 ms | A |
| NFR-9 | Push dispatch: enqueue ≤ 5 s after message persist; handover to the push service ≤ 30 s p95. | as stated | A, T |
| NFR-10 | Search latency (in-chat and global FTS) at a 10 M-message corpus. | p95 < 1 s | A, T |
| NFR-11 | Media pipeline: photo variants + blurhash ready ≤ 5 s p95 after upload complete; video playback rendition ready ≤ max(2× media duration, 60 s) p95 for ≤1080p sources. | as stated | A, T |
| NFR-12 | Client interaction responsiveness: INP p75 < 200 ms on a mid-range mobile profile (4× CPU throttle); message list virtualized. | as stated | A |

### 5.2 Scalability & Capacity

| NFR-ID | Requirement | Target | Ver. |
|---|---|---|---|
| NFR-13 | The system shall meet NFR-2/7/8 with 100 concurrent WS connections and 10 msg/s aggregate sustained (30 msg/s for 1-min bursts) on the 8 vCPU / 16 GiB target host. | load test at 2× (200 conns) passes | T |
| NFR-14 | Capacity envelope without SLO degradation: 200 registered users, 500 chats, 10 M messages, 750 GiB media. Single-VPS scope; no sharding/HA (D5). | as stated | A |
| NFR-15 | Fan-out to a 200-member chat shall cost ≤ 2× the p95 delivery latency of a 2-member chat. | as stated | T |

### 5.3 Availability & Reliability

| NFR-ID | Requirement | Target | Ver. |
|---|---|---|---|
| NFR-1 | Availability (API + WS, monthly). | **99.5%** (error budget ≈ 3 h 39 m/month) | A |
| NFR-5 | Backups: nightly; **RPO 24 h; RTO 4 h**. | as stated | T, D |
| NFR-16 | 5xx responses < 0.5% of all requests (monthly). | as stated | A |
| NFR-17 | Durability: a send is acked only after PostgreSQL commit; an acked message shall never be lost, including across process crash. WS delivery is at-least-once; clients dedupe by `(chat_id, seq)` / `client_msg_id`. | zero acked-message loss | T, I |
| NFR-18 | Planned deploys shall interrupt service ≤ 30 s each (counted against the NFR-1 budget); clients recover automatically within NFR-3. | as stated | D, A |
| NFR-19 | Backup restore shall be exercised monthly against a scratch environment, proving RTO 4 h (docs/13 runbook). | 12 drills/year | D |

### 5.4 Security & Privacy

Threat model, crypto choices, and full authn/z design are owned by
[docs/11-security.md](11-security.md); these NFRs bind the outcomes.

| NFR-ID | Requirement | Target | Ver. |
|---|---|---|---|
| NFR-20 | All external endpoints TLS 1.2+ (1.3 preferred) with HSTS (`max-age` ≥ 15552000); only Caddy's 80/443 exposed publicly; Postgres/Redis/MinIO bound to the internal Docker network. | SSL Labs grade ≥ A | I, T |
| NFR-21 | Passwords hashed with argon2id (OWASP parameters: m ≥ 19 MiB, t ≥ 2, p = 1); TOTP secrets and recovery codes encrypted at rest (AES-256-GCM, app-level key). | as stated | I |
| NFR-22 | Every REST and WS operation authorized server-side, deny-by-default; chat access requires an active ChatMember row; violations return `FORBIDDEN`/`CHAT_ACCESS_DENIED`, never data. | 0 IDOR findings in review/pentest | T, I |
| NFR-23 | All rate limits of foundation §6.6 enforced in Redis (sliding window) with `429` + `Retry-After` + `RATE_LIMITED`. | each limit covered by a TC | T |
| NFR-24 | Media accessible only via presigned URLs (TTL ≤ 10 min) issued after membership checks; object keys unguessable (UUID). | as stated | T |
| NFR-25 | AuditLog is append-only and retained ≥ 180 days; it records logins, failed logins, session revocations, invite operations, permission changes, and admin/moderation actions. | as stated | I, T |
| NFR-26 | Secrets (JWT keys, VAPID keys, DB/SMTP credentials) supplied via environment/secret files, never committed or baked into images; JWT signing key rotation supported without logging out all users (key ID header). | as stated | I |

### 5.5 Usability

| NFR-ID | Requirement | Target | Ver. |
|---|---|---|---|
| NFR-27 | Fully responsive from 360 px to ≥3840 px width with no horizontal page scrolling; touch targets ≥ 44×44 CSS px on mobile. | as stated | I, D |
| NFR-28 | Core message actions (reply, react, forward, copy) reachable within ≤ 2 interactions from a visible message; incoming messages render without any manual refresh. | as stated | D |

### 5.6 Accessibility

| NFR-ID | Requirement | Target | Ver. |
|---|---|---|---|
| NFR-29 | All P0/P1 screens conform to **WCAG 2.1 AA**: contrast ≥ 4.5:1 (text) / 3:1 (UI components) in both themes; complete keyboard operability with visible focus; incoming messages announced via `aria-live=polite`; media alt text from caption or filename; `prefers-reduced-motion` honored. Audited per release with axe-core plus a manual NVDA and VoiceOver pass. | 0 serious/critical axe violations | T, D |

### 5.7 Compatibility

| NFR-ID | Requirement | Target | Ver. |
|---|---|---|---|
| NFR-30 | Supported browsers: the latest 2 stable major versions of Chrome, Edge, Firefox, and Safari at release time; absolute minimums Chrome/Edge 110, Firefox 115 ESR, Safari/iOS 16.4 (Web Push floor). PWA install + push on Chromium desktop/Android and iOS ≥ 16.4 (iOS limitations documented in docs/04). | P0 E2E suite green on all four engines | T |
| NFR-31 | Offline behavior: the PWA shell and Dexie-cached chats/messages are readable with no network; composer text persists locally; no offline send queue in P0 (drafts sync on reconnect). | as stated | T, D |

### 5.8 Maintainability

| NFR-ID | Requirement | Target | Ver. |
|---|---|---|---|
| NFR-32 | TypeScript `strict` on client and server; ESLint + Prettier enforced in CI; NestJS module boundaries match the 14 module codes; cyclic imports fail the build. | CI gate | I |
| NFR-33 | Automated tests: server line coverage ≥ 70% overall and ≥ 80% for AUTH, MSG, CHAT modules; E2E happy paths for every P0 feature run in CI per merge. | CI gate | T |
| NFR-34 | All schema changes via versioned, ordered migrations; point releases must be data-loss-free; each migration ships a tested down/rollback path for the latest release. | as stated | I, T |

### 5.9 Observability

| NFR-ID | Requirement | Target | Ver. |
|---|---|---|---|
| NFR-35 | Prometheus metrics sufficient to compute every SLI for NFR-1/2/3/4/6 plus RED metrics per REST route and WS event type, BullMQ queue depth/age, and DB/Redis/MinIO health; scrape interval 15 s. | dashboards render all SLOs | I, A |
| NFR-36 | Structured JSON logs with a request/correlation ID propagated across REST, WS, and workers; shipped to Loki with ≥ 14 d retention; logs never contain message text, media content, or credentials. | as stated | I |
| NFR-37 | Grafana SLO dashboard plus burn-rate alerting (fast 14.4×/1 h and slow 6×/6 h windows) per [docs/10-sla-slo.md](10-sla-slo.md). | alerts fire in tested scenarios | T, D |

(NFR-4 — media upload success ≥ 99% — is a foundation anchor measured under NFR-35's
metrics and tested with FR-MEDIA-5; listed here for completeness.)

---

## 6. Assumptions and Dependencies

| # | Assumption / dependency | Impact if invalid |
|---|---|---|
| A1 | All users are personally known, trusted friends; the operator is trusted with plaintext-at-server data until P3 E2EE (D3). | Security posture in docs/11 would need re-baselining. |
| A2 | One VPS with 8 vCPU / 16 GiB and ≥ 500 GiB NVMe is available and its provider meets ≥ 99.5% infra availability. | NFR-1 unattainable; NFR-14 capacity shrinks. |
| A3 | A public DNS name with ports 80/443 reachable is available for Caddy's ACME TLS issuance. | No trusted TLS → PWA/service-worker/push all fail. |
| A4 | An outbound SMTP relay is available and configured by the operator (see Open Question OQ-1). | FR-AUTH-12 password reset degraded to admin-manual resets. |
| A5 | Browser push services (FCM, Mozilla, Apple) remain free and reachable from the VPS. | FR-NOTIF-1 degraded to in-app only. |
| A6 | Users on iOS install the PWA (iOS ≥ 16.4) to receive push; pre-16.4 iOS gets no push. | Reduced notification reach on old iOS; documented, no redesign. |
| A7 | English-only UI at launch; copy externalized enough to localize later without code changes. | Localization effort deferred, not blocked. |
| A8 | LiveKit is deployed only from P2; no call-related capacity is reserved in P0/P1 sizing. | P2 sizing revisited in docs/13 before rollout. |
| A9 | GitHub and GitHub Actions available for CI/CD; deploys over SSH to the VPS. | Manual deploy runbook (docs/13) as fallback. |
| A10 | Message volume stays within the friend-group envelope (≪ 10 M messages for years); Postgres FTS suffices (D11). | Revisit search architecture only if NFR-10 breaches. |

---

## 7. Traceability

Rules (foundation §6.4): every FR cites ≥ 1 F-ID (satisfied — see Source columns);
every UC in [docs/03-use-cases.md](03-use-cases.md) cites ≥ 1 FR; every TC in
[docs/12-test-plan.md](12-test-plan.md) cites ≥ 1 FR or UC; NFRs trace directly to TCs.
Doc 12 owns the full F → FR → UC → TC matrix. Coverage summary:

| Module | F-IDs (count) | FRs (count) | Full-AC FRs | Light FRs |
|---|---|---|---|---|
| AUTH | F-AUTH-1…12 (12) | FR-AUTH-1…17 (17) | 17 | 0 |
| USER | F-USER-1…9 (9) | FR-USER-1…11 (11) | 11 | 0 |
| CHAT | F-CHAT-1…13 (13) | FR-CHAT-1…13 (13) | 13 | 0 |
| MSG | F-MSG-1…25 (25) | FR-MSG-1…27 (27) | 23 | 4 |
| MEDIA | F-MEDIA-1…14 (14) | FR-MEDIA-1…15 (15) | 15 | 0 |
| GRP | F-GRP-1…15 (15) | FR-GRP-1…16 (16) | 16 | 0 |
| CHAN | F-CHAN-1…7 (7) | FR-CHAN-1…7 (7) | 6 | 1 |
| NOTIF | F-NOTIF-1…7 (7) | FR-NOTIF-1…9 (9) | 9 | 0 |
| SRCH | F-SRCH-1…5 (5) | FR-SRCH-1…6 (6) | 6 | 0 |
| SET | F-SET-1…7 (7) | FR-SET-1…7 (7) | 6 | 1 |
| CALL | F-CALL-1…8 (8) | FR-CALL-1…8 (8) | 0 | 8 |
| BOT | F-BOT-1…8 (8) | FR-BOT-1…8 (8) | 0 | 8 |
| STORY | F-STORY-1…5 (5) | FR-STORY-1…5 (5) | 0 | 5 |
| ADMIN | F-ADMIN-1…7 (7) | FR-ADMIN-1…7 (7) | 0 | 7 |
| **Total** | **142** | **156** | **122** | **34** |

All 142 F-IDs are cited by at least one FR; no FR exists without a source F-ID.
NFR index: NFR-1…6 (foundation anchors, verbatim) + NFR-7…37 (this document) = 37 NFRs.

---

## 8. Open Questions

| # | Question / concern | Interim SRS position |
|---|---|---|
| OQ-1 | The foundation §5 stack table lists no SMTP/email component, yet F-AUTH-8 (password reset) requires outbound email. | SRS assumes an operator-configured external SMTP relay (§4.7, A4); foundation should add it in its next revision. |
| OQ-2 | The canonical permission-flag set (foundation §4.2.9) has no `can_promote_members`; who may grant/revoke admin roles is unspecified. | FR-GRP-5 restricts admin promotion/demotion to the owner. Confirm, or add a flag to foundation. |
| OQ-3 | Which permission gates editing *default member permissions* (F-GRP-7) is unspecified. | FR-GRP-7 uses `can_ban_members` (analog of Telegram's `can_restrict_members`). Confirm. |
| OQ-4 | Foundation sets no grace period for account deletion (F-SET-4). | FR-SET-4 sets 7 days. Promote to foundation §6.5 if accepted. |
| OQ-5 | F-CHAT-10 auto-unarchives on *mention* only; real Telegram also unarchives unmuted chats on any new message. | FR-CHAT-10 follows foundation (mention-only). PRD should confirm the deviation is acceptable. |
| OQ-6 | Link previews are attached asynchronously; FR-MSG-16 reuses `message.edited` for this, which conflates preview attachment with user edits (no `edited_at`/"edited" label must be shown). | Doc 09 should either special-case `message.edited` without `edited_at` or add a dedicated event in its next revision. |
| OQ-7 | Typing auto-expiry (6 s, FR-MSG-17), avatar limits (10 MiB, FR-USER-3), presigned-URL TTL (10 min, FR-MEDIA-8), and saved-GIF cap (200, FR-MEDIA-13) are pinned here but absent from foundation §6.5. | Migrate these values into foundation §6.5 on its next version bump so all docs share them. |
| OQ-8 | Whether a mention should *always* override a chat mute (FR-MSG-14) or be user-configurable. | P0 behavior is fixed-on; revisit as a P1 setting if users complain. |

---

*End of SRS v0.1. Changes to FR/NFR numbering require a version bump and notification to
the owners of docs 03, 04, and 12.*
