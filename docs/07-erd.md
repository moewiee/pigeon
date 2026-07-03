# Entity Relationship Diagram (ERD) & Data Dictionary

| Field   | Value      |
|---------|------------|
| Version | 0.1        |
| Status  | Draft      |
| Date    | 2026-07-03 |
| Product | Pigeon     |

This document owns the full physical data model for Pigeon's PostgreSQL 16 database: every
table, column, index, foreign key, cascade rule, and retention policy. Entity and table
names are taken verbatim from [docs/00-foundation.md](00-foundation.md) §4; this document
adds the three foreseen join tables (`chat_folder_items`, `user_sticker_sets`,
`saved_gifs`) and the enum types. Module-level query patterns live in
[docs/06-tsd.md](06-tsd.md); REST/WS representations of these entities live in
[docs/08-api-rest.md](08-api-rest.md) and [docs/09-api-realtime.md](09-api-realtime.md);
backup/restore procedures live in [docs/13-deployment-ops.md](13-deployment-ops.md).

## Table of Contents

1. [Schema-Wide Conventions & Design Decisions](#1-schema-wide-conventions--design-decisions)
2. [ER Diagrams](#2-er-diagrams)
3. [Enumerations](#3-enumerations)
4. [Data Dictionary](#4-data-dictionary)
   - [4.1 Identity & Access](#41-identity--access) — users, sessions, invites, contacts, blocks
   - [4.2 Chats & Membership](#42-chats--membership) — chats, chat_members, chat_invite_links
   - [4.3 Messaging](#43-messaging) — messages, attachments, reactions, read_markers, message_hides, drafts, pinned_messages, link_previews
   - [4.4 Polls](#44-polls) — polls, poll_options, poll_votes
   - [4.5 Organization & Notifications](#45-organization--notifications) — chat_folders, chat_folder_items, notification_settings, push_subscriptions
   - [4.6 Expressive Content](#46-expressive-content) — sticker_sets, stickers, user_sticker_sets, saved_gifs
   - [4.7 Stories](#47-stories) — stories, story_views
   - [4.8 Calls](#48-calls) — calls, call_participants
   - [4.9 Bots](#49-bots) — bots, webhooks
   - [4.10 Moderation & Audit](#410-moderation--audit) — reports, audit_logs
   - [4.11 Infrastructure](#411-infrastructure) — outbox_events
5. [Indexes](#5-indexes)
6. [Foreign Keys & Cascade Rules](#6-foreign-keys--cascade-rules)
7. [Data Lifecycle & Retention](#7-data-lifecycle--retention)
8. [Volumetrics: 30 Users / 5 Years](#8-volumetrics-30-users--5-years)
9. [Migration Strategy](#9-migration-strategy)
10. [Open Questions](#10-open-questions)

---

## 1. Schema-Wide Conventions & Design Decisions

1. **Primary keys.** Every table has `id uuid PRIMARY KEY` holding a **UUIDv7**
   (foundation §6.1). PostgreSQL 16 has no native `uuidv7()` function, so IDs are
   generated **in application code** (NestJS layer); the columns therefore have **no
   `DEFAULT`**. UUIDv7's time-ordered prefix keeps B-tree inserts append-mostly, so PK
   index bloat is a non-issue. Link tables (e.g. `read_markers`, `poll_votes`) also get a
   UUID `id` for API addressability plus a `UNIQUE` constraint on their natural key.
2. **Timestamps.** All are `timestamptz` (UTC). `created_at timestamptz NOT NULL DEFAULT
   now()` on every table; `updated_at` (app-maintained, no triggers) only on tables with
   meaningful in-place mutation. Dictionary tables list both without further commentary.
3. **Text columns.** `text` everywhere — no `varchar(n)`. Limits from foundation §6.5 are
   enforced as `CHECK (char_length(col) <= n)` constraints (noted per column) *and*
   re-validated at the API layer. `citext` (extension) is used only for `users.email`.
4. **Enums.** Native Postgres `ENUM` types (§3). Forward-only rule: values may be added
   (`ALTER TYPE ... ADD VALUE`), never removed or renamed.
5. **`jsonb` policy.** `jsonb` is allowed only for shapes that are read whole and never
   filtered relationally: entity ranges, permission-flag maps, folder rules, media variant
   maps, type-specific message payloads, audit metadata. Anything that appears in a
   `WHERE` clause gets a real column.
6. **`seq` assignment.** Per foundation §4.2(2), `messages.seq` is assigned inside the
   insert transaction, serialized per chat by the row lock on `chats`:

   ```sql
   BEGIN;
   UPDATE chats SET last_seq = last_seq + 1 WHERE id = $chat_id
     RETURNING last_seq;                            -- row lock = per-chat serialization
   INSERT INTO messages (id, chat_id, seq, ...) VALUES ($uuidv7, $chat_id, $last_seq, ...);
   COMMIT;
   ```

   At ≤ ~1 msg/s per chat this lock is never contended. Scheduled messages are inserted
   with `seq NULL` and receive their `seq` in the publish transaction (F-MSG-19).
7. **Soft vs hard delete.** Tombstoning uses a nullable `deleted_at`. Tables without
   `deleted_at` are hard-deleted; the full matrix is in §7.
8. **Denormalized counters** (all maintained in the same transaction as the causing
   write): `chats.last_seq`, `chats.last_message_id`, `chats.last_message_at` (both
   maintained in the message-insert transaction, docs/06-tsd.md §5.2),
   `chats.member_count`, `messages.reply_count`,
   `messages.views_count`, `polls.voter_count`, `poll_options.vote_count`,
   `stories.views_count`, `invites.use_count`, `chat_invite_links.use_count`,
   `sticker_sets.item_count`.
9. **Full-text search** (D11): `messages.text_search` is a stored generated `tsvector`
   using the **`simple`** configuration (the friend group chats in mixed languages;
   language-specific stemming would corrupt recall — trade-off flagged in §10). Queries
   use `websearch_to_tsquery('simple', $q)` against a GIN index.
10. **Required extensions:** `citext` (case-insensitive email), `pg_trgm` (chat-title and
    display-name substring search, F-SRCH-2). Both ship with Postgres contrib.
11. **No partitioning.** Largest table (`messages`) reaches ~2.7 M rows in the pessimistic
    5-year scenario (§8) — three orders of magnitude below where partitioning pays off.
12. **Ephemeral state stays out of Postgres.** Typing indicators, presence, rate-limit
    counters, resumable-upload progress, password-reset tokens, and channel-view dedupe
    sets live in Redis with TTLs (see docs/06-tsd.md). Postgres holds durable state only.

---

## 2. ER Diagrams

Entity names are PascalCase per foundation §4; the data dictionary (§4) maps 1:1 to the
snake_case tables. Split into three focused diagrams for readability.

### 2.1 Identity & Access

```mermaid
erDiagram
    User {
        uuid id PK
        text username UK
        citext email UK
        text password_hash
        boolean is_bot
        timestamptz deleted_at
    }
    Session {
        uuid id PK
        uuid user_id FK
        text refresh_token_hash UK
        timestamptz revoked_at
    }
    User ||--o{ Session : "logs in via"
    Session ||--o| PushSubscription : "subscribes push via"
    User ||--o{ Invite : "creates"
    Invite |o--o{ User : "redeemed at registration by"
    User ||--o{ Contact : "owns"
    Contact }o--|| User : "points at"
    User ||--o{ Block : "issues"
    Block }o--|| User : "targets"
    User ||--o{ NotificationSetting : "configures"
    NotificationSetting }o--o| Chat : "optionally scoped to"
```

### 2.2 Core Messaging

```mermaid
erDiagram
    Chat {
        uuid id PK
        chat_type type
        bigint last_seq
        int member_count
    }
    ChatMember {
        uuid id PK
        uuid chat_id FK
        uuid user_id FK
        chat_member_role role
        bigint cleared_up_to_seq
    }
    Message {
        uuid id PK
        uuid chat_id FK
        bigint seq "NULL until published"
        uuid sender_id FK
        message_type type
        timestamptz edited_at
        timestamptz deleted_at
        timestamptz scheduled_at
        boolean is_silent
    }
    Chat ||--o{ ChatMember : "has"
    User ||--o{ ChatMember : "participates as"
    Chat ||--o{ Message : "contains"
    User ||--o{ Message : "sends"
    Message ||--o{ Attachment : "carries"
    Message ||--o{ Reaction : "receives"
    User ||--o{ Reaction : "gives"
    Message ||--o| Poll : "may embed"
    Poll ||--o{ PollOption : "offers"
    PollOption ||--o{ PollVote : "collects"
    User ||--o{ PollVote : "casts"
    User ||--o{ ReadMarker : "owns"
    Chat ||--o{ ReadMarker : "is tracked by"
    User ||--o{ MessageHide : "hides via"
    Message ||--o{ MessageHide : "is hidden by"
    User ||--o{ Draft : "keeps"
    Chat ||--o{ Draft : "scopes"
    Chat ||--o{ PinnedMessage : "pins"
    Message ||--o| PinnedMessage : "is pinned as"
    Chat ||--o{ ChatInviteLink : "is joinable via"
    Message }o--o| LinkPreview : "renders"
    User ||--o{ ChatFolder : "defines"
    ChatFolder ||--o{ ChatFolderItem : "lists"
    ChatFolderItem }o--|| Chat : "references"
    Message |o--o{ Message : "reply_to / thread_root / forward_from"
```

### 2.3 Expressive Content, Calls, Stories, Bots, Moderation

```mermaid
erDiagram
    User ||--o{ StickerSet : "owns"
    StickerSet ||--o{ Sticker : "contains"
    User ||--o{ UserStickerSet : "installs via"
    UserStickerSet }o--|| StickerSet : "references"
    User ||--o{ SavedGif : "saves"
    User ||--o{ Story : "posts"
    Story ||--o{ StoryView : "is seen via"
    User ||--o{ StoryView : "views as"
    Chat ||--o{ Call : "hosts"
    User ||--o{ Call : "initiates"
    Call ||--o{ CallParticipant : "has"
    User ||--o{ CallParticipant : "joins as"
    Call |o--o| Message : "is logged as"
    User ||--o| Bot : "is (when is_bot)"
    User ||--o{ Bot : "owns"
    Bot ||--o| Webhook : "delivers updates via"
    User ||--o{ Report : "files"
    Report }o--o| User : "targets user"
    Report }o--o| Message : "targets message"
    User |o--o{ AuditLog : "acts in"
```

---

## 3. Enumerations

All native Postgres `ENUM` types. Values are exact and case-sensitive.

| Postgres type | Values | Used by | Notes |
|---|---|---|---|
| `chat_type` | `private`, `group`, `channel`, `saved` | `chats.type` | Foundation §4.2(1). |
| `chat_member_role` | `owner`, `admin`, `member` | `chat_members.role` | Exactly one `owner` per group/channel (app-enforced). |
| `chat_member_status` | `active`, `left`, `kicked`, `banned` | `chat_members.status` | `banned` = F-ADMIN-1 ban list; row retained to block rejoin. |
| `message_type` | `text`, `media`, `voice`, `video_note`, `sticker`, `gif`, `poll`, `location`, `contact`, `call`, `service` | `messages.type` | Foundation §4.2(3), verbatim. |
| `attachment_kind` | `photo`, `video`, `file`, `voice`, `video_note`, `sticker`, `gif` | `attachments.kind` | Foundation §4.2(3), verbatim. |
| `attachment_state` | `uploading`, `processing`, `ready`, `blocked` | `attachments.state` | Upload/processing lifecycle (docs/06-tsd.md §12.1–12.2, docs/08-api-rest.md §9.1); `blocked` = AV hook rejection. |
| `sticker_kind` | `sticker`, `custom_emoji` | `sticker_sets.kind`, `stickers.kind` | Custom emoji are stickers (§4.2(11)). |
| `folder_item_kind` | `included`, `excluded`, `pinned` | `chat_folder_items.kind` | `pinned` implies included; ≤5 pinned per folder. |
| `privacy_visibility` | `everyone`, `contacts`, `nobody` | `users.privacy_*` | F-SET-5. |
| `theme_pref` | `system`, `light`, `dark` | `users.theme` | F-SET-1. |
| `call_kind` | `voice`, `video` | `calls.kind` | Screen share is a track property, not a kind. |
| `call_status` | `ringing`, `active`, `ended` | `calls.status` | Terminal detail in `end_reason`. |
| `call_end_reason` | `completed`, `missed`, `declined`, `failed` | `calls.end_reason` | Drives the call-log message rendering (F-CALL-6). |
| `story_kind` | `photo`, `video` | `stories.kind` | Video ≤60 s. |
| `bot_privacy_mode` | `commands_only`, `all_messages` | `bots.privacy_mode` | F-BOT-6. |
| `report_reason` | `spam`, `harassment`, `nsfw`, `violence`, `other` | `reports.reason` | F-ADMIN-3 reason categories. |
| `report_status` | `open`, `dismissed`, `actioned` | `reports.status` | F-ADMIN-4 triage outcomes. |

---

## 4. Data Dictionary

Column tables: **Type** is the exact Postgres type; **Null** = `Y` if nullable;
**Default** `—` means none. FK targets and `ON DELETE` behavior are consolidated in §6.

### 4.1 Identity & Access

#### `users` (User)

One row per human or bot account. Never hard-deleted: account deletion anonymizes (§7).

| Column | Type | Null | Default | Description |
|---|---|---|---|---|
| `id` | `uuid` | | — | UUIDv7 PK. |
| `username` | `text` | | — | Lowercase; `UNIQUE`; `CHECK (username ~ '^[a-z][a-z0-9_]{4,31}$')`. |
| `display_name` | `text` | | — | 1–64 chars (`CHECK`). |
| `email` | `citext` | Y | — | `UNIQUE`; NULL only for anonymized accounts and bot users: `CHECK (email IS NOT NULL OR deleted_at IS NOT NULL OR is_bot)`. |
| `password_hash` | `text` | Y | — | Argon2id PHC string; NULL for bot users. |
| `bio` | `text` | Y | — | ≤140 chars (`CHECK`). |
| `avatar_object_key` | `text` | Y | — | MinIO key of full-size avatar (F-USER-2). |
| `avatar_thumb_key` | `text` | Y | — | 160 px WebP thumbnail key. |
| `avatar_blurhash` | `text` | Y | — | Blurhash placeholder string. |
| `accent_color` | `smallint` | Y | — | Profile accent palette index 0–7 (F-USER-9, P1). |
| `profile_links` | `jsonb` | Y | — | Array of `{title, url}` for extended profile (P1). |
| `is_bot` | `boolean` | | `false` | Bot accounts (§4.2(10)); paired `bots` row holds API config. |
| `is_instance_admin` | `boolean` | | `false` | Operator-level admin (F-ADMIN-5, F-AUTH-12). |
| `totp_secret_enc` | `bytea` | Y | — | AES-256-GCM-encrypted TOTP secret (key in server env); NULL = 2FA off. |
| `totp_enabled_at` | `timestamptz` | Y | — | When 2FA was confirmed (F-AUTH-5). |
| `totp_recovery_codes` | `text[]` | Y | — | Argon2id hashes of the 10 one-time recovery codes; entries nulled when used. |
| `privacy_last_seen` | `privacy_visibility` | | `'everyone'` | Who sees last seen (F-USER-6, F-SET-5). |
| `privacy_avatar` | `privacy_visibility` | | `'everyone'` | Who sees the profile photo. |
| `privacy_group_invites` | `privacy_visibility` | | `'everyone'` | Who may add this user to groups. |
| `theme` | `theme_pref` | | `'system'` | Persisted theme (F-SET-1), synced across sessions. |
| `last_seen_at` | `timestamptz` | Y | — | Set on last WS disconnect; presence itself lives in Redis. |
| `suspended_at` | `timestamptz` | Y | — | Instance-admin suspension (F-ADMIN-5); blocks login. |
| `deletion_requested_at` | `timestamptz` | Y | — | Start of the 7-day account-deletion grace period (F-SET-4). |
| `deleted_at` | `timestamptz` | Y | — | Anonymized tombstone; renders as "Deleted Account". |
| `registered_invite_id` | `uuid` | Y | — | FK → `invites`; which code created this account. |
| `created_at` | `timestamptz` | | `now()` | |
| `updated_at` | `timestamptz` | | `now()` | |

#### `sessions` (Session)

One row per logged-in device/browser (max 10 active per user, oldest evicted).

| Column | Type | Null | Default | Description |
|---|---|---|---|---|
| `id` | `uuid` | | — | UUIDv7 PK; also the JWT `sid` claim. |
| `user_id` | `uuid` | | — | FK → `users`. |
| `refresh_token_hash` | `text` | | — | SHA-256 hex of the *current* refresh token; `UNIQUE`. |
| `prev_token_hash` | `text` | Y | — | Hash of the previous token, kept 60 s post-rotation; presentation of any older token = reuse → revoke session (F-AUTH-4). |
| `device_label` | `text` | Y | — | Client-derived, e.g. "Firefox · Windows"; ≤64 chars. |
| `user_agent` | `text` | Y | — | Raw User-Agent at login; ≤512 chars. |
| `ip` | `inet` | Y | — | IP at last refresh (shown in session list, F-AUTH-10). |
| `last_active_at` | `timestamptz` | | `now()` | Bumped on refresh and WS activity (≥60 s granularity). |
| `last_rotated_at` | `timestamptz` | | `now()` | Last refresh-token rotation. |
| `expires_at` | `timestamptz` | | — | `last_rotated_at + 30 days`; expired sessions purged (§7). |
| `revoked_at` | `timestamptz` | Y | — | Logout / remote revoke / reuse detection. |
| `created_at` | `timestamptz` | | `now()` | |

#### `invites` (Invite)

Registration invite codes (F-AUTH-1, F-AUTH-12). Not to be confused with `chat_invite_links`.

| Column | Type | Null | Default | Description |
|---|---|---|---|---|
| `id` | `uuid` | | — | UUIDv7 PK. |
| `code` | `text` | | — | `UNIQUE`; 16-char Crockford base32 (80-bit entropy per docs/11-security.md §3.3), generated server-side. |
| `created_by` | `uuid` | | — | FK → `users` (instance admin). |
| `note` | `text` | Y | — | Admin label, e.g. "for Dana"; ≤64 chars. |
| `max_uses` | `smallint` | | `1` | `CHECK (max_uses BETWEEN 1 AND 50)` (§6.5). |
| `use_count` | `smallint` | | `0` | Incremented in the registration transaction. |
| `expires_at` | `timestamptz` | Y | — | ≤30 days from creation (app-enforced). |
| `revoked_at` | `timestamptz` | Y | — | Admin revocation. |
| `created_at` | `timestamptz` | | `now()` | |

#### `contacts` (Contact)

Directed edge: owner has contact in their list (F-USER-3).

| Column | Type | Null | Default | Description |
|---|---|---|---|---|
| `id` | `uuid` | | — | UUIDv7 PK. |
| `owner_id` | `uuid` | | — | FK → `users`; `UNIQUE (owner_id, contact_id)`. |
| `contact_id` | `uuid` | | — | FK → `users`; `CHECK (owner_id <> contact_id)`. |
| `alias_name` | `text` | Y | — | Optional personal name override; ≤64 chars. |
| `created_at` | `timestamptz` | | `now()` | |

#### `blocks` (Block)

Directed edge: blocker suppresses blocked's messages and presence (F-USER-8).

| Column | Type | Null | Default | Description |
|---|---|---|---|---|
| `id` | `uuid` | | — | UUIDv7 PK. |
| `blocker_id` | `uuid` | | — | FK → `users`; `UNIQUE (blocker_id, blocked_id)`. |
| `blocked_id` | `uuid` | | — | FK → `users`; `CHECK (blocker_id <> blocked_id)`. |
| `created_at` | `timestamptz` | | `now()` | |

### 4.2 Chats & Membership

#### `chats` (Chat)

Conversation container for all four chat types. Hard-deleted (cascades) when a group/
channel is deleted by its owner or a private chat is deleted "for both" (F-CHAT-7).

| Column | Type | Null | Default | Description |
|---|---|---|---|---|
| `id` | `uuid` | | — | UUIDv7 PK. |
| `type` | `chat_type` | | — | Immutable after creation. |
| `title` | `text` | Y | — | Groups/channels only; ≤128 chars; NULL for `private`/`saved`. |
| `description` | `text` | Y | — | ≤512 chars (F-GRP-10). |
| `avatar_object_key` | `text` | Y | — | Group/channel photo (F-GRP-11). |
| `avatar_thumb_key` | `text` | Y | — | 160 px WebP thumbnail. |
| `avatar_blurhash` | `text` | Y | — | Placeholder. |
| `peer_key` | `text` | Y | — | Dedupe key: `private` → `least(uuidA,uuidB) \|\| ':' \|\| greatest(...)`; `saved` → owner's uuid. Partial `UNIQUE` where `type IN ('private','saved')` makes chat creation idempotent (F-CHAT-2, F-CHAT-11). |
| `last_seq` | `bigint` | | `0` | High-water mark for `messages.seq` (§1.6). |
| `last_message_id` | `uuid` | Y | — | FK → `messages`; denormalized latest message, updated in the message-insert transaction (docs/06-tsd.md §5.2). |
| `last_message_at` | `timestamptz` | Y | — | Timestamp of the latest message; chat-list ordering key (docs/08-api-rest.md §6.1). Updated with `last_message_id`. |
| `member_count` | `integer` | | `0` | Denormalized count of `status='active'` members; cap 200 enforced against it (D6). |
| `default_permissions` | `jsonb` | | `'{}'` | Map of §4.2(9) flag names → `false` for group-wide member restrictions (F-GRP-7); absent flag = allowed. |
| `slow_mode_seconds` | `integer` | Y | — | `CHECK (slow_mode_seconds IN (10,30,60,300,900,3600))`; NULL = off (F-GRP-13). |
| `auto_delete_seconds` | `integer` | Y | — | Per-chat auto-delete TTL; `CHECK (BETWEEN 3600 AND 31536000)`; NULL = off (F-CHAT-12). |
| `discussion_chat_id` | `uuid` | Y | — | FK → `chats`; channel → its discussion group (F-CHAN-4). |
| `signatures_enabled` | `boolean` | | `false` | Channels: append author signature to posts (F-CHAN-3). |
| `is_discoverable` | `boolean` | | `false` | Groups/channels findable in global search (F-SRCH-3, F-CHAN-2). |
| `created_by` | `uuid` | Y | — | FK → `users`. |
| `created_at` | `timestamptz` | | `now()` | |
| `updated_at` | `timestamptz` | | `now()` | |

#### `chat_members` (ChatMember)

Membership + all per-user-per-chat state that is not a read marker or draft. Rows with
`status <> 'active'` are retained (ban list, rejoin history).

| Column | Type | Null | Default | Description |
|---|---|---|---|---|
| `id` | `uuid` | | — | UUIDv7 PK; `UNIQUE (chat_id, user_id)`. |
| `chat_id` | `uuid` | | — | FK → `chats`. |
| `user_id` | `uuid` | | — | FK → `users`. |
| `role` | `chat_member_role` | | `'member'` | F-GRP-5; owner transfer per F-GRP-14. |
| `custom_title` | `text` | Y | — | Admin badge label; ≤16 chars (Telegram parity). |
| `status` | `chat_member_status` | | `'active'` | `banned` blocks rejoin (F-ADMIN-1). |
| `permissions` | `jsonb` | | `'{}'` | Per-member override map of §4.2(9) flags: grants for admins (F-GRP-6), restrictions for members (F-ADMIN-2). Merged over `chats.default_permissions`. |
| `restricted_until` | `timestamptz` | Y | — | Expiry of a restriction; sweep job clears `permissions` then (F-ADMIN-2). |
| `muted_until` | `timestamptz` | Y | — | Per-chat mute (F-CHAT-6); `'infinity'` = forever; NULL = unmuted. |
| `pinned_at` | `timestamptz` | Y | — | Chat pinned in this user's main list; ≤5 app-enforced (F-CHAT-4). |
| `archived_at` | `timestamptz` | Y | — | In Archive section; cleared on mention (F-CHAT-10). |
| `marked_unread` | `boolean` | | `false` | Manual unread flag (F-CHAT-8). |
| `cleared_up_to_seq` | `bigint` | | `0` | Clear-history watermark: messages with `seq <=` this are invisible to this user (§4.2(4)). |
| `invited_by` | `uuid` | Y | — | FK → `users`; who added this member. |
| `joined_at` | `timestamptz` | | `now()` | Latest join. |
| `left_at` | `timestamptz` | Y | — | Set when `status` leaves `active`. |

#### `chat_invite_links` (ChatInviteLink)

Named join links per group/channel (F-GRP-3, F-GRP-12).

| Column | Type | Null | Default | Description |
|---|---|---|---|---|
| `id` | `uuid` | | — | UUIDv7 PK. |
| `chat_id` | `uuid` | | — | FK → `chats`. |
| `created_by` | `uuid` | | — | FK → `users`. |
| `slug` | `text` | | — | `UNIQUE`; 22-char base62 URL token (`/join/<slug>`). |
| `name` | `text` | Y | — | Admin-facing label; ≤32 chars. |
| `max_uses` | `integer` | Y | — | `CHECK (max_uses BETWEEN 1 AND 200)`; NULL = unlimited (§6.5). |
| `use_count` | `integer` | | `0` | Incremented in the join transaction. |
| `expires_at` | `timestamptz` | Y | — | Optional expiry. |
| `revoked_at` | `timestamptz` | Y | — | Revoked links stay for the audit trail. |
| `created_at` | `timestamptz` | | `now()` | |

### 4.3 Messaging

#### `messages` (Message)

The core table. Rows are **never individually hard-deleted** — delete-for-everyone
tombstones (nulls content, keeps `seq`); only chat deletion cascades rows away.

| Column | Type | Null | Default | Description |
|---|---|---|---|---|
| `id` | `uuid` | | — | UUIDv7 PK. |
| `chat_id` | `uuid` | | — | FK → `chats`. |
| `seq` | `bigint` | Y | — | Per-chat monotonic sequence from 1; NULL while scheduled; partial `UNIQUE (chat_id, seq)`; `CHECK (seq IS NOT NULL OR scheduled_at IS NOT NULL)`. |
| `sender_id` | `uuid` | Y | — | FK → `users`; NULL for system-generated service messages. |
| `client_msg_id` | `uuid` | Y | — | Client-generated UUIDv7 for idempotent sends; partial `UNIQUE (chat_id, client_msg_id)` (§6.1 foundation). |
| `type` | `message_type` | | `'text'` | See §3. Media specifics live on `attachments`. |
| `text` | `text` | Y | — | Body or media caption; `CHECK (char_length(text) <= 4096)` (captions further capped at 1,024 by the API). NULLed on delete-for-everyone. |
| `entities` | `jsonb` | Y | — | Array of entity ranges `{type, offset, length, url?, user_id?, custom_emoji_id?, language?}` for formatting/mentions/links (F-MSG-2). NULLed on delete. |
| `mention_user_ids` | `uuid[]` | Y | — | Extracted mention targets incl. reply-notify; drives unread-mention badges (F-MSG-12) via GIN index. |
| `reply_to_message_id` | `uuid` | Y | — | FK → `messages` (same chat); quoted preview denormalized client-side (F-MSG-5). |
| `thread_root_id` | `uuid` | Y | — | FK → `messages`; root post of the thread this message belongs to (F-MSG-21, P1). |
| `reply_count` | `integer` | | `0` | Denormalized thread-reply counter on root messages. |
| `forward_from_user_id` | `uuid` | Y | — | FK → `users`; original author (F-MSG-6). |
| `forward_from_chat_id` | `uuid` | Y | — | FK → `chats`; original chat (channels: shows channel identity). |
| `forward_from_message_id` | `uuid` | Y | — | FK → `messages`; original message for jump-to-source. |
| `forward_original_at` | `timestamptz` | Y | — | Original send time shown in the forward header. |
| `reply_to_story_id` | `uuid` | Y | — | FK → `stories`; story replies (F-STORY-5, P2). |
| `link_preview_id` | `uuid` | Y | — | FK → `link_previews`; NULL = none or sender disabled preview (F-MSG-14). |
| `payload` | `jsonb` | Y | — | Type-specific data: `location` `{lat, lon}`; `contact` `{user_id, display_name, username}`; `call` `{call_id, kind, end_reason, duration_s}`; `service` `{action, actor_id, params}` (F-GRP-15). |
| `is_silent` | `boolean` | | `false` | Sent without notifications (F-MSG-20, F-NOTIF-7). |
| `views_count` | `integer` | Y | — | Channel posts only (F-CHAN-5); unique-view dedupe via Redis set, flushed every 30 s; NULL for non-channel messages. |
| `scheduled_at` | `timestamptz` | Y | — | Publish time for scheduled messages (F-MSG-19); retained after publish for history. |
| `edited_at` | `timestamptz` | Y | — | Last in-place edit (F-MSG-7); 48 h window app-enforced. |
| `deleted_at` | `timestamptz` | Y | — | Delete-for-everyone tombstone (§4.2(4)). |
| `deleted_by` | `uuid` | Y | — | FK → `users`; who deleted (sender or admin). |
| `auto_delete_at` | `timestamptz` | Y | — | `created_at + chats.auto_delete_seconds`, stamped at insert; sweep target (F-CHAT-12). |
| `text_search` | `tsvector` | Y | generated | `GENERATED ALWAYS AS (to_tsvector('simple', coalesce(text,''))) STORED` (F-SRCH-1/3). |
| `created_at` | `timestamptz` | | `now()` | Display timestamp (ordering always uses `seq`). |

#### `attachments` (Attachment)

One media object per row; albums are 2–10 rows sharing a message (F-MEDIA-4). Created at
upload initiation (`POST /media/uploads`, docs/06-tsd.md §12.1) with `state='uploading'`
and `message_id NULL`, linked in the send transaction (orphans GC'd, §7).

| Column | Type | Null | Default | Description |
|---|---|---|---|---|
| `id` | `uuid` | | — | UUIDv7 PK; doubles as the public "attachment ref" returned by the upload API. |
| `message_id` | `uuid` | Y | — | FK → `messages`; NULL until the message is sent. |
| `chat_id` | `uuid` | Y | — | FK → `chats`; denormalized at link time for shared-media gallery queries (F-CHAT-13). |
| `uploader_id` | `uuid` | | — | FK → `users`. |
| `kind` | `attachment_kind` | | — | See §3. |
| `state` | `attachment_state` | | `'uploading'` | Lifecycle: `uploading` → `processing` (upload complete, send-bindable) → `ready`; `blocked` on AV rejection. Sends bind only `processing`/`ready` rows (docs/06-tsd.md §5.2). |
| `object_key` | `text` | | — | Canonical serving object in MinIO bucket `media` (post-compression/transcode). |
| `original_object_key` | `text` | Y | — | Pre-processing original, kept for photos "sent as file" source and video originals. |
| `thumb_object_key` | `text` | Y | — | ≤320 px WebP thumbnail (F-MEDIA-6). |
| `variants` | `jsonb` | Y | — | Variant name → object key, e.g. `{"mp4": "...", "w800": "..."}` (GIF→MP4, video renditions). |
| `file_name` | `text` | Y | — | Original filename for `file` kind; ≤255 chars. |
| `mime_type` | `text` | | — | Sniffed server-side, not client-trusted. |
| `size_bytes` | `bigint` | | — | `CHECK (size_bytes BETWEEN 1 AND 2147483648)` (2 GiB, §6.5). |
| `width` | `integer` | Y | — | Pixels (photo/video/sticker/gif). |
| `height` | `integer` | Y | — | Pixels. |
| `duration_ms` | `integer` | Y | — | Voice ≤1,800,000; video note ≤60,000 (`CHECK` per kind). |
| `waveform` | `bytea` | Y | — | 100-sample amplitude envelope for voice bubbles (~63 bytes). |
| `blurhash` | `text` | Y | — | Placeholder hash (photo/video/gif). |
| `position` | `smallint` | | `0` | Album ordering 0–9. |
| `sticker_id` | `uuid` | Y | — | FK → `stickers` when sent from an installed set. |
| `processed_at` | `timestamptz` | Y | — | Set when thumbnail/transcode worker finishes (i.e. when `state` becomes `ready`); NULL = variants pending, client falls back to blurhash/original. |
| `created_at` | `timestamptz` | | `now()` | Upload completion time. |

#### `reactions` (Reaction)

| Column | Type | Null | Default | Description |
|---|---|---|---|---|
| `id` | `uuid` | | — | UUIDv7 PK. |
| `message_id` | `uuid` | | — | FK → `messages`; `UNIQUE (message_id, user_id)` — one reaction per user per message (F-MSG-10). |
| `user_id` | `uuid` | | — | FK → `users`. |
| `emoji` | `text` | | — | Unicode emoji grapheme; ≤64 bytes; for custom emoji, the fallback emoji. |
| `custom_emoji_id` | `uuid` | Y | — | FK → `stickers` (`kind='custom_emoji'`), P1 (F-MEDIA-14). |
| `created_at` | `timestamptz` | | `now()` | Changing a reaction = upsert on the unique key. |

#### `read_markers` (ReadMarker)

| Column | Type | Null | Default | Description |
|---|---|---|---|---|
| `id` | `uuid` | | — | UUIDv7 PK; `UNIQUE (user_id, chat_id)`. |
| `user_id` | `uuid` | | — | FK → `users`. |
| `chat_id` | `uuid` | | — | FK → `chats`. |
| `last_read_seq` | `bigint` | | `0` | Monotonic (server rejects decreases). Unread = visible messages with `seq > last_read_seq` (F-MSG-11, F-CHAT-3). |
| `updated_at` | `timestamptz` | | `now()` | |

#### `message_hides` (MessageHide)

Per-user delete-for-me tombstones (F-MSG-8); permanent.

| Column | Type | Null | Default | Description |
|---|---|---|---|---|
| `id` | `uuid` | | — | UUIDv7 PK; `UNIQUE (user_id, message_id)`. |
| `user_id` | `uuid` | | — | FK → `users`. |
| `message_id` | `uuid` | | — | FK → `messages`. |
| `created_at` | `timestamptz` | | `now()` | |

#### `drafts` (Draft)

| Column | Type | Null | Default | Description |
|---|---|---|---|---|
| `id` | `uuid` | | — | UUIDv7 PK; `UNIQUE (user_id, chat_id)`. |
| `user_id` | `uuid` | | — | FK → `users`. |
| `chat_id` | `uuid` | | — | FK → `chats`. |
| `text` | `text` | | — | `CHECK (char_length(text) <= 4096)`; empty draft = row deleted. |
| `entities` | `jsonb` | Y | — | Entity ranges of the draft. |
| `reply_to_message_id` | `uuid` | Y | — | FK → `messages`; pending reply target (F-CHAT-5). |
| `updated_at` | `timestamptz` | | `now()` | Last-writer-wins across sessions. |

#### `pinned_messages` (PinnedMessage)

| Column | Type | Null | Default | Description |
|---|---|---|---|---|
| `id` | `uuid` | | — | UUIDv7 PK. |
| `chat_id` | `uuid` | | — | FK → `chats`; ≤100 pins per chat app-enforced (F-MSG-16). |
| `message_id` | `uuid` | | — | FK → `messages`; `UNIQUE` (a message is pinned at most once). |
| `pinned_by` | `uuid` | Y | — | FK → `users`. |
| `pinned_at` | `timestamptz` | | `now()` | Pinned-bar cycling order = `pinned_at DESC`. |

#### `link_previews` (LinkPreview)

Shared cache of fetched Open Graph metadata (F-MSG-14); many messages may reference one row.

| Column | Type | Null | Default | Description |
|---|---|---|---|---|
| `id` | `uuid` | | — | UUIDv7 PK. |
| `url` | `text` | | — | Canonicalized URL (lowercased host, stripped fragment/tracking params). |
| `url_hash` | `text` | | — | SHA-256 hex of `url`; `UNIQUE` (avoids indexing long URLs). |
| `site_name` | `text` | Y | — | ≤128 chars. |
| `title` | `text` | Y | — | ≤256 chars. |
| `description` | `text` | Y | — | ≤512 chars. |
| `image_object_key` | `text` | Y | — | OG image re-hosted into MinIO (never hotlinked — privacy). |
| `image_width` | `integer` | Y | — | |
| `image_height` | `integer` | Y | — | |
| `image_blurhash` | `text` | Y | — | |
| `fetched_at` | `timestamptz` | | `now()` | |
| `expires_at` | `timestamptz` | | — | `fetched_at + 7 days`; stale rows re-fetched on next reference. Failed fetches are negative-cached in Redis (1 h), not here. |

### 4.4 Polls

#### `polls` (Poll)

| Column | Type | Null | Default | Description |
|---|---|---|---|---|
| `id` | `uuid` | | — | UUIDv7 PK. |
| `message_id` | `uuid` | | — | FK → `messages`; `UNIQUE` (1:1 with its message, F-MSG-17). |
| `question` | `text` | | — | ≤255 chars (`CHECK`). |
| `is_anonymous` | `boolean` | | `true` | Public polls expose voter lists. |
| `allows_multiple` | `boolean` | | `false` | Mutually exclusive with quiz mode: `CHECK (NOT (allows_multiple AND is_quiz))`. |
| `is_quiz` | `boolean` | | `false` | F-MSG-18. |
| `correct_option_id` | `uuid` | Y | — | FK → `poll_options`; required when `is_quiz` (app-enforced; set right after options insert). |
| `explanation` | `text` | Y | — | Quiz explanation; ≤200 chars. |
| `voter_count` | `integer` | | `0` | Denormalized distinct voters. |
| `closed_at` | `timestamptz` | Y | — | Poll closed by author; votes rejected after. |
| `created_at` | `timestamptz` | | `now()` | |

#### `poll_options` (PollOption)

| Column | Type | Null | Default | Description |
|---|---|---|---|---|
| `id` | `uuid` | | — | UUIDv7 PK. |
| `poll_id` | `uuid` | | — | FK → `polls`; 2–10 options app-enforced; `UNIQUE (poll_id, position)`. |
| `position` | `smallint` | | — | Display order 0–9. |
| `text` | `text` | | — | ≤100 chars (`CHECK`). |
| `vote_count` | `integer` | | `0` | Denormalized. |

#### `poll_votes` (PollVote)

| Column | Type | Null | Default | Description |
|---|---|---|---|---|
| `id` | `uuid` | | — | UUIDv7 PK. |
| `poll_id` | `uuid` | | — | FK → `polls`; denormalized for "has user voted" checks. |
| `option_id` | `uuid` | | — | FK → `poll_options`; `UNIQUE (option_id, user_id)`. |
| `user_id` | `uuid` | | — | FK → `users`. Retract vote = delete rows (F-MSG-17). |
| `created_at` | `timestamptz` | | `now()` | |

### 4.5 Organization & Notifications

#### `chat_folders` (ChatFolder)

| Column | Type | Null | Default | Description |
|---|---|---|---|---|
| `id` | `uuid` | | — | UUIDv7 PK. |
| `user_id` | `uuid` | | — | FK → `users`; ≤10 folders per user app-enforced (§6.5). |
| `name` | `text` | | — | ≤32 chars. |
| `position` | `smallint` | | `0` | Tab order. |
| `rules` | `jsonb` | | `'{}'` | `{include_types: ["private","groups","channels","bots"], exclude_muted: bool, exclude_read: bool, exclude_archived: bool}` (F-CHAT-9). |
| `created_at` | `timestamptz` | | `now()` | |
| `updated_at` | `timestamptz` | | `now()` | |

#### `chat_folder_items` (ChatFolderItem — join table)

Manual folder membership overriding `rules`.

| Column | Type | Null | Default | Description |
|---|---|---|---|---|
| `id` | `uuid` | | — | UUIDv7 PK; `UNIQUE (folder_id, chat_id)`. |
| `folder_id` | `uuid` | | — | FK → `chat_folders`. |
| `chat_id` | `uuid` | | — | FK → `chats`; ≤200 chats per folder app-enforced. |
| `kind` | `folder_item_kind` | | `'included'` | `excluded` beats rule inclusion; `pinned` = pinned within folder (≤5). |
| `position` | `smallint` | | `0` | Ordering among pinned items. |

#### `notification_settings` (NotificationSetting)

`chat_id IS NULL` = the user's single global row; otherwise a per-chat override
(F-NOTIF-3, F-CHAT-6). NULL override columns inherit from the global row.

| Column | Type | Null | Default | Description |
|---|---|---|---|---|
| `id` | `uuid` | | — | UUIDv7 PK; `UNIQUE NULLS NOT DISTINCT (user_id, chat_id)`. |
| `user_id` | `uuid` | | — | FK → `users`. |
| `chat_id` | `uuid` | Y | — | FK → `chats`; NULL = global scope. |
| `notify_private` | `boolean` | Y | — | Global row only: master toggle for private chats. `CHECK (chat_id IS NULL OR (notify_private IS NULL AND notify_groups IS NULL AND notify_channels IS NULL))`. |
| `notify_groups` | `boolean` | Y | — | Global row only. |
| `notify_channels` | `boolean` | Y | — | Global row only. |
| `sound_enabled` | `boolean` | Y | — | Global default `true`; per-chat override when non-NULL. |
| `show_previews` | `boolean` | Y | — | Hide text/sender in push previews when `false` (F-NOTIF-4). |
| `updated_at` | `timestamptz` | | `now()` | Mute *duration* state lives on `chat_members.muted_until` per foundation §4 (see §10 OQ-2). |

#### `push_subscriptions` (PushSubscription)

| Column | Type | Null | Default | Description |
|---|---|---|---|---|
| `id` | `uuid` | | — | UUIDv7 PK. |
| `session_id` | `uuid` | | — | FK → `sessions`; `UNIQUE` — one subscription per session (F-NOTIF-1). |
| `user_id` | `uuid` | | — | FK → `users` (denormalized fan-out key). |
| `endpoint` | `text` | | — | Push-service URL; `UNIQUE`. |
| `p256dh` | `text` | | — | Client public key (base64url). |
| `auth` | `text` | | — | Auth secret (base64url). |
| `created_at` | `timestamptz` | | `now()` | Row deleted on push-service 404/410 or session revocation. |

### 4.6 Expressive Content

#### `sticker_sets` (StickerSet)

| Column | Type | Null | Default | Description |
|---|---|---|---|---|
| `id` | `uuid` | | — | UUIDv7 PK. |
| `owner_id` | `uuid` | | — | FK → `users` (F-MEDIA-11). |
| `kind` | `sticker_kind` | | — | Whole set is stickers or custom emoji (§4.2(11)). |
| `title` | `text` | | — | ≤64 chars. |
| `short_name` | `text` | | — | `UNIQUE`; slug `^[a-z][a-z0-9_]{2,31}$` used in share links. |
| `item_count` | `smallint` | | `0` | Denormalized; ≤120 (§6.5). |
| `created_at` | `timestamptz` | | `now()` | |
| `updated_at` | `timestamptz` | | `now()` | |

#### `stickers` (Sticker)

| Column | Type | Null | Default | Description |
|---|---|---|---|---|
| `id` | `uuid` | | — | UUIDv7 PK. |
| `set_id` | `uuid` | | — | FK → `sticker_sets`. |
| `kind` | `sticker_kind` | | — | Mirrors the set's kind. |
| `object_key` | `text` | | — | WebP in MinIO: stickers 512×512 ≤512 KiB; custom emoji 100×100 ≤256 KiB. |
| `emoji` | `text` | | — | Associated emoji for search/suggestions; ≤16 bytes. |
| `width` | `smallint` | | — | |
| `height` | `smallint` | | — | |
| `size_bytes` | `integer` | | — | `CHECK` per-kind size caps. |
| `position` | `smallint` | | `0` | Order within the set. |
| `created_at` | `timestamptz` | | `now()` | |

#### `user_sticker_sets` (UserStickerSet — join table)

| Column | Type | Null | Default | Description |
|---|---|---|---|---|
| `id` | `uuid` | | — | UUIDv7 PK; `UNIQUE (user_id, set_id)`. |
| `user_id` | `uuid` | | — | FK → `users`. |
| `set_id` | `uuid` | | — | FK → `sticker_sets` (installed set, F-MEDIA-10). |
| `position` | `smallint` | | `0` | Picker tab order. |
| `installed_at` | `timestamptz` | | `now()` | |

#### `saved_gifs` (SavedGif)

Object keys are copied (not FK'd to `attachments`) so a saved GIF survives source-message
deletion (F-MEDIA-12).

| Column | Type | Null | Default | Description |
|---|---|---|---|---|
| `id` | `uuid` | | — | UUIDv7 PK. |
| `user_id` | `uuid` | | — | FK → `users`; ≤200 saved GIFs app-enforced (oldest evicted); `UNIQUE (user_id, object_key)`. |
| `object_key` | `text` | | — | Looping-MP4 object in MinIO. |
| `thumb_object_key` | `text` | Y | — | Static preview frame. |
| `width` | `integer` | | — | |
| `height` | `integer` | | — | |
| `size_bytes` | `bigint` | | — | |
| `created_at` | `timestamptz` | | `now()` | Recency ordering in the GIF picker. |

### 4.7 Stories

#### `stories` (Story)

| Column | Type | Null | Default | Description |
|---|---|---|---|---|
| `id` | `uuid` | | — | UUIDv7 PK. |
| `user_id` | `uuid` | | — | FK → `users` (F-STORY-1). |
| `kind` | `story_kind` | | — | |
| `object_key` | `text` | | — | Media object (stories carry their own keys; no `attachments` row). |
| `thumb_object_key` | `text` | Y | — | Ring preview thumbnail. |
| `blurhash` | `text` | Y | — | |
| `width` | `integer` | Y | — | |
| `height` | `integer` | Y | — | |
| `duration_ms` | `integer` | Y | — | Video only; `CHECK (duration_ms <= 60000)`. |
| `caption` | `text` | Y | — | ≤1,024 chars. |
| `caption_entities` | `jsonb` | Y | — | Entity ranges. |
| `views_count` | `integer` | | `0` | Denormalized (F-STORY-4). |
| `created_at` | `timestamptz` | | `now()` | |
| `expires_at` | `timestamptz` | | — | `created_at + 24 h`; visibility cutoff enforced in queries. |
| `deleted_at` | `timestamptz` | Y | — | Author delete or expiry sweep; hard-purged +30 d (§7). |

#### `story_views` (StoryView)

| Column | Type | Null | Default | Description |
|---|---|---|---|---|
| `id` | `uuid` | | — | UUIDv7 PK; `UNIQUE (story_id, user_id)`. |
| `story_id` | `uuid` | | — | FK → `stories`. |
| `user_id` | `uuid` | | — | FK → `users` (viewer). |
| `reaction_emoji` | `text` | Y | — | Optional emoji reaction (F-STORY-3); last one wins. |
| `viewed_at` | `timestamptz` | | `now()` | Shown in the viewers list (F-STORY-4). |

### 4.8 Calls

#### `calls` (Call)

| Column | Type | Null | Default | Description |
|---|---|---|---|---|
| `id` | `uuid` | | — | UUIDv7 PK. |
| `chat_id` | `uuid` | | — | FK → `chats` (private chat for 1:1; group for group calls). |
| `message_id` | `uuid` | Y | — | FK → `messages`; the `type='call'` log message (F-CALL-6). |
| `initiated_by` | `uuid` | | — | FK → `users`. |
| `kind` | `call_kind` | | — | `voice` or `video` at initiation; camera toggle doesn't change it. |
| `livekit_room` | `text` | | — | `UNIQUE`; LiveKit room name `call_<id>`. |
| `status` | `call_status` | | `'ringing'` | Live state also mirrored over WS (`call.*` events). |
| `end_reason` | `call_end_reason` | Y | — | Set when `status='ended'`. |
| `started_at` | `timestamptz` | Y | — | First answer; duration = `ended_at - started_at`. |
| `ended_at` | `timestamptz` | Y | — | |
| `created_at` | `timestamptz` | | `now()` | Ring start. |

#### `call_participants` (CallParticipant)

One row per join episode; a user who rejoins gets a new row.

| Column | Type | Null | Default | Description |
|---|---|---|---|---|
| `id` | `uuid` | | — | UUIDv7 PK. |
| `call_id` | `uuid` | | — | FK → `calls`. |
| `user_id` | `uuid` | | — | FK → `users`. |
| `joined_at` | `timestamptz` | | `now()` | |
| `left_at` | `timestamptz` | Y | — | NULL while in the call; backfilled by LiveKit webhook on disconnect. |

### 4.9 Bots

#### `bots` (Bot)

| Column | Type | Null | Default | Description |
|---|---|---|---|---|
| `id` | `uuid` | | — | UUIDv7 PK. |
| `user_id` | `uuid` | | — | FK → `users` (`is_bot = true`); `UNIQUE` — 1:1 with its bot user (§4.2(10)). |
| `owner_id` | `uuid` | | — | FK → `users`; the human owner (F-BOT-1). |
| `token_hash` | `text` | | — | SHA-256 hex of the API token; `UNIQUE`. Token shown once at creation/rotation. |
| `token_prefix` | `text` | | — | First 8 chars for display in the admin UI. |
| `commands` | `jsonb` | | `'[]'` | Array of `{command, description}`; ≤100 entries (F-BOT-4). |
| `privacy_mode` | `bot_privacy_mode` | | `'commands_only'` | What the bot sees in groups (F-BOT-6). |
| `created_at` | `timestamptz` | | `now()` | |
| `updated_at` | `timestamptz` | | `now()` | |

#### `webhooks` (Webhook)

| Column | Type | Null | Default | Description |
|---|---|---|---|---|
| `id` | `uuid` | | — | UUIDv7 PK. |
| `bot_id` | `uuid` | | — | FK → `bots`; `UNIQUE` — one webhook per bot (Telegram model; unset = getUpdates polling). |
| `url` | `text` | | — | HTTPS-only target (`CHECK (url LIKE 'https://%')`). |
| `secret_enc` | `bytea` | Y | — | AES-256-GCM-encrypted secret sent as `X-Pigeon-Bot-Api-Secret-Token` (F-BOT-3). |
| `is_active` | `boolean` | | `true` | |
| `last_delivered_at` | `timestamptz` | Y | — | Last 2xx delivery. |
| `last_status_code` | `smallint` | Y | — | Last response code (debugging aid). |
| `consecutive_failures` | `integer` | | `0` | Auto-disable at 100 (sets `disabled_at`); retries per §6.6 (×5, 1 s→5 min backoff). |
| `disabled_at` | `timestamptz` | Y | — | |
| `created_at` | `timestamptz` | | `now()` | |
| `updated_at` | `timestamptz` | | `now()` | |

### 4.10 Moderation & Audit

#### `reports` (Report)

| Column | Type | Null | Default | Description |
|---|---|---|---|---|
| `id` | `uuid` | | — | UUIDv7 PK. |
| `reporter_id` | `uuid` | | — | FK → `users` (F-ADMIN-3). |
| `target_user_id` | `uuid` | Y | — | FK → `users`; `CHECK (target_user_id IS NOT NULL OR target_message_id IS NOT NULL)`. |
| `target_message_id` | `uuid` | Y | — | FK → `messages`. |
| `chat_id` | `uuid` | Y | — | FK → `chats`; context of the report. |
| `reason` | `report_reason` | | — | |
| `comment` | `text` | Y | — | Reporter's free text; ≤512 chars. |
| `status` | `report_status` | | `'open'` | F-ADMIN-4 queue state. |
| `resolved_by` | `uuid` | Y | — | FK → `users` (instance admin). |
| `resolved_at` | `timestamptz` | Y | — | |
| `resolution_note` | `text` | Y | — | ≤512 chars. |
| `created_at` | `timestamptz` | | `now()` | |

#### `audit_logs` (AuditLog)

Append-only: the application role is granted `INSERT`/`SELECT` only (no
`UPDATE`/`DELETE`); the retention purge (§7) runs as a separate maintenance role.

| Column | Type | Null | Default | Description |
|---|---|---|---|---|
| `id` | `uuid` | | — | UUIDv7 PK (time-ordered ⇒ `id` order = chronological). |
| `actor_id` | `uuid` | Y | — | FK → `users`; NULL = system/job actor. |
| `action` | `text` | | — | Dot-namespaced verb, e.g. `auth.login_failed`, `auth.session_revoked`, `admin.user_suspended`, `chat.member_banned`, `msg.deleted_by_admin`, `invite.created`. Registry owned by docs/11-security.md. |
| `target_type` | `text` | Y | — | `user` \| `chat` \| `message` \| `session` \| `invite` \| `report` \| `bot`. |
| `target_id` | `uuid` | Y | — | Intentionally no FK — log outlives its target. |
| `chat_id` | `uuid` | Y | — | Scope for the per-group "Recent actions" view (F-ADMIN-7). |
| `ip` | `inet` | Y | — | Actor IP where relevant. |
| `metadata` | `jsonb` | | `'{}'` | Action-specific details (old/new values, reason). |
| `created_at` | `timestamptz` | | `now()` | |

### 4.11 Infrastructure

#### `outbox_events`

Durable transactional outbox (docs/06-tsd.md §5.4): every state-changing transaction also
inserts its WS events here; a post-commit dispatcher/sweeper publishes them. Doubles as
the 7-day *update log* replayed by `sync.request`. No ERD entity — infrastructure, not a
domain object.

| Column | Type | Null | Default | Description |
|---|---|---|---|---|
| `id` | `bigserial` | | identity | **Deliberate exception to the UUIDv7 PK rule (§1.1)**: clients use `id` as a strictly monotonic `update_cursor`, which a DB-assigned BIGSERIAL guarantees. |
| `topic` | `text` | | — | Event name, e.g. `message.new`, `chat.read` (docs/09-api-realtime.md). |
| `chat_id` | `uuid` | Y | — | Targets room `chat:{chat_id}`. No FK — events outlive chat deletion; `CHECK ((chat_id IS NULL) <> (user_id IS NULL))` — exactly one target set. |
| `user_id` | `uuid` | Y | — | Targets room `user:{user_id}` (own-session events). |
| `payload` | `jsonb` | | — | Full event payload as sent over WS. |
| `created_at` | `timestamptz` | | `now()` | |
| `published_at` | `timestamptz` | Y | — | Set by the dispatcher after emit; NULL = pending. Partial index `idx_outbox_unpublished` — `(published_at) WHERE published_at IS NULL` serves the 500 ms sweeper. |

---

## 5. Indexes

PKs and the `UNIQUE` constraints already stated in §4 are not repeated unless the
rationale matters. Naming: `idx_<table>_<cols>` / `uq_<table>_<cols>`.

| Table | Index | Rationale |
|---|---|---|
| `messages` | `uq_messages_chat_seq` — `UNIQUE (chat_id, seq) WHERE seq IS NOT NULL` | **The** workhorse: history pagination (`before_seq`/`after_seq`), gap recovery (F-MSG-3), and unread counting all range-scan this index. Partial because scheduled rows have no `seq` yet; satisfies foundation §4.2(2) uniqueness for all published messages. |
| `messages` | `uq_messages_chat_client` — `UNIQUE (chat_id, client_msg_id) WHERE client_msg_id IS NOT NULL` | Idempotent sends: retry returns the original row (§6.2 foundation). |
| `messages` | `gin_messages_fts` — `GIN (text_search)` | In-chat + global FTS (F-SRCH-1/3, D11); combined with `chat_id` filter by the planner (BitmapAnd). |
| `messages` | `gin_messages_mentions` — `GIN (mention_user_ids) WHERE mention_user_ids IS NOT NULL` | Unread-mention badge: `mention_user_ids @> ARRAY[$me] AND chat_id = $c AND seq > $last_read` (F-MSG-12, F-CHAT-3). Partial: ~5% of rows have mentions. |
| `messages` | `idx_messages_scheduled` — `(scheduled_at) WHERE seq IS NULL AND deleted_at IS NULL` | Scheduled-publisher sweep: `scheduled_at <= now()` (F-MSG-19). Tiny partial index. |
| `messages` | `idx_messages_auto_delete` — `(auto_delete_at) WHERE auto_delete_at IS NOT NULL AND deleted_at IS NULL` | Auto-delete sweep (F-CHAT-12). |
| `messages` | `idx_messages_thread` — `(chat_id, thread_root_id, seq) WHERE thread_root_id IS NOT NULL` | Thread pagination + per-thread unread (F-MSG-21). |
| `messages` | `idx_messages_chat_sender_seq` — `(chat_id, sender_id, seq DESC)` | "From: user" search filter (F-SRCH-4) and sender-scoped moderation queries. |
| `messages` | `idx_messages_reply_to`, `idx_messages_fwd_from_msg` — partial B-trees on `reply_to_message_id`, `forward_from_message_id` (`WHERE ... IS NOT NULL`) | Keep `ON DELETE SET NULL` maintenance from seq-scanning during chat-cascade deletes; support "show replies to X". |
| `chats` | `uq_chats_peer_key` — `UNIQUE (peer_key) WHERE type IN ('private','saved')` | Idempotent private/saved chat creation (F-CHAT-2, F-CHAT-11): concurrent creates collapse to one row. |
| `chat_members` | `uq_chat_members_chat_user` — `UNIQUE (chat_id, user_id)` | One membership row per pair; leading `chat_id` also serves member-list pagination (F-GRP-9). |
| `chat_members` | `idx_chat_members_user_active` — `(user_id) WHERE status = 'active'` | Chat-list assembly: "all my active chats" (F-CHAT-1) and WS room joins at connect. |
| `chat_members` | `idx_chat_members_restricted` — `(restricted_until) WHERE restricted_until IS NOT NULL` | Restriction-expiry sweep (F-ADMIN-2). |
| `attachments` | `idx_attachments_message` — `(message_id) WHERE message_id IS NOT NULL` | Load media for a message page. |
| `attachments` | `idx_attachments_gallery` — `(chat_id, kind, id DESC) WHERE chat_id IS NOT NULL` | Shared-media gallery tabs (F-CHAT-13); UUIDv7 `id DESC` = reverse chronological without a timestamp sort. |
| `attachments` | `idx_attachments_orphan` — `(created_at) WHERE message_id IS NULL` | Orphan GC scan (§7). |
| `reactions` | `uq_reactions_message_user` — `UNIQUE (message_id, user_id)` | One-reaction rule + reaction summary aggregation (F-MSG-10). |
| `read_markers` | `uq_read_markers_user_chat` — `UNIQUE (user_id, chat_id)` | Upsert target on every read (hot path). |
| `read_markers` | `idx_read_markers_chat_seq` — `(chat_id, last_read_seq)` | "Who read my message": count markers with `last_read_seq >= $seq` (F-MSG-11). |
| `message_hides` | `uq_message_hides_user_message` — `UNIQUE (user_id, message_id)` | Anti-join in history queries; fine at ≤3 k hides/user. |
| `drafts` | `uq_drafts_user_chat` — `UNIQUE (user_id, chat_id)` | Draft upsert + chat-list preview join (F-CHAT-5). |
| `pinned_messages` | `uq_pinned_messages_message` — `UNIQUE (message_id)`; `idx_pinned_messages_chat` — `(chat_id, pinned_at DESC)` | Pin uniqueness; pinned-bar cycling order (F-MSG-16). |
| `link_previews` | `uq_link_previews_url_hash` — `UNIQUE (url_hash)` | Cache hit on send; fixed-width key instead of long-URL B-tree. |
| `poll_votes` | `uq_poll_votes_option_user` — `UNIQUE (option_id, user_id)`; `idx_poll_votes_poll_user` — `(poll_id, user_id)` | Double-vote guard; "did I vote / retract my votes" (F-MSG-17). |
| `sessions` | `uq_sessions_refresh` — `UNIQUE (refresh_token_hash)`; `idx_sessions_user` — `(user_id)`; `idx_sessions_expiry` — `(expires_at) WHERE revoked_at IS NULL` | O(1) refresh lookup; session list (F-AUTH-10); expiry purge. |
| `users` | `uq_users_username`; `uq_users_email`; `idx_users_username_prefix` — `(username text_pattern_ops)` | Login lookups; prefix search for @mention autocomplete and F-USER-7. |
| `users` | `gin_users_display_trgm` — `GIN (display_name gin_trgm_ops)` | Substring search in chat-list/global search (F-SRCH-2/3) via `pg_trgm`. |
| `chat_invite_links` | `uq_chat_invite_links_slug`; `idx_chat_invite_links_chat` — `(chat_id)` | Join-by-link resolution (hot public path); per-chat link management. |
| `stories` | `idx_stories_expiry` — `(expires_at) WHERE deleted_at IS NULL`; `idx_stories_user` — `(user_id, expires_at DESC)` | Expiry sweep (F-STORY-1); story-ring assembly per author. |
| `story_views` | `uq_story_views_story_user` — `UNIQUE (story_id, user_id)` | View dedupe + viewers list (F-STORY-4). |
| `calls` | `idx_calls_chat` — `(chat_id, created_at DESC)` | Call history per chat (F-CALL-6). |
| `call_participants` | `idx_call_participants_call` — `(call_id)` | Roster queries and duration accounting. |
| `notification_settings` | `uq_notif_settings_user_chat` — `UNIQUE NULLS NOT DISTINCT (user_id, chat_id)` | PG16 feature; guarantees a single global row per user. |
| `push_subscriptions` | `uq_push_subs_session`; `uq_push_subs_endpoint`; `idx_push_subs_user` — `(user_id)` | One sub per session; endpoint dedupe; per-user push fan-out (F-NOTIF-1). |
| `audit_logs` | `idx_audit_created` — `(created_at)`; `idx_audit_actor` — `(actor_id, created_at DESC)`; `idx_audit_chat` — `(chat_id, created_at DESC) WHERE chat_id IS NOT NULL` | Retention purge; per-actor forensics; group "Recent actions" (F-ADMIN-7). |
| `reports` | `idx_reports_status` — `(status, created_at) WHERE status = 'open'` | Admin triage queue (F-ADMIN-4). |

**Unread computation (F-CHAT-3) — why no extra denormalization.** Unread count is
`COUNT(*) FROM messages WHERE chat_id = $c AND seq > $last_read_seq AND deleted_at IS NULL
AND seq > cleared_up_to_seq` (hides subtracted client-side; they are per-user and rare) —
an index-range count on `uq_messages_chat_seq`. Worst case is a user returning to ~10 k
unread in one chat: a single ~10 k-entry index scan, sub-millisecond on this hardware. The
server additionally caches per-(user, chat) unread counts in Redis, invalidated by
`message.new` / `chat.read`; Postgres is the recount source after cache miss or reconnect
(`sync.state`). A materialized per-user counter table was rejected: write amplification of
member-count × per message for zero measurable read benefit at this scale.

---

## 6. Foreign Keys & Cascade Rules

**Policy defaults**

1. `users` rows are **never hard-deleted** (soft delete + anonymize, §4.2(12)) — FKs to
   `users` use `ON DELETE RESTRICT` unless the row is user-private state, in which case
   `CASCADE` is declared for hygiene (it fires only in tooling/test scenarios).
2. Children of `chats` and `messages` use `ON DELETE CASCADE` — deleting a chat is the
   only bulk-destruction path and must be self-contained.
3. Message-to-message and message-to-external soft references use `ON DELETE SET NULL` so
   chat cascades and preview/story purges never fail mid-transaction.

| FK | ON DELETE | Note |
|---|---|---|
| `users.registered_invite_id → invites` | SET NULL | Invite purge must not touch accounts. |
| `sessions.user_id`, `contacts.owner_id/.contact_id`, `blocks.blocker_id/.blocked_id`, `drafts.user_id`, `read_markers.user_id`, `message_hides.user_id`, `chat_folders.user_id`, `notification_settings.user_id`, `push_subscriptions.user_id`, `user_sticker_sets.user_id`, `saved_gifs.user_id`, `story_views.user_id` → `users` | CASCADE | User-private state (policy 1). |
| `messages.sender_id`, `messages.deleted_by`, `messages.forward_from_user_id`, `reactions.user_id`, `chat_members.user_id/.invited_by`, `pinned_messages.pinned_by`, `chat_invite_links.created_by`, `invites.created_by`, `chats.created_by`, `attachments.uploader_id`, `stories.user_id`, `calls.initiated_by`, `call_participants.user_id`, `sticker_sets.owner_id`, `bots.user_id/.owner_id`, `poll_votes.user_id`, `reports.reporter_id/.target_user_id/.resolved_by`, `audit_logs.actor_id` → `users` | RESTRICT | Shared/content state; anonymization keeps the row valid (policy 1). |
| `chat_members.chat_id`, `messages.chat_id`, `attachments.chat_id`, `read_markers.chat_id`, `drafts.chat_id`, `pinned_messages.chat_id`, `chat_invite_links.chat_id`, `chat_folder_items.chat_id`, `notification_settings.chat_id`, `calls.chat_id`, `reports.chat_id` → `chats` | CASCADE | Chat deletion is self-contained (policy 2). `reports.chat_id` additionally loses only context, target refs remain. |
| `chats.discussion_chat_id → chats` | SET NULL | Deleting the discussion group detaches, never deletes, the channel. |
| `attachments.message_id`, `reactions.message_id`, `message_hides.message_id`, `pinned_messages.message_id`, `polls.message_id` → `messages` | CASCADE | Fire only via chat cascade (messages are tombstoned, not row-deleted, in normal operation). |
| `messages.reply_to_message_id`, `messages.thread_root_id`, `messages.forward_from_message_id` → `messages` | SET NULL | Self-referential; SET NULL keeps chat cascades order-independent. Client renders "deleted message" stub. |
| `messages.forward_from_chat_id → chats` | SET NULL | Forward header degrades gracefully when origin chat is deleted. |
| `messages.link_preview_id → link_previews` | SET NULL | Preview-cache GC never blocks. |
| `messages.reply_to_story_id → stories` | SET NULL | Story purge (24 h + 30 d) degrades reply to plain message. |
| `chats.last_message_id → messages` | SET NULL | Denormalized pointer degrades gracefully; `last_message_at` keeps ordering stable. |
| `calls.message_id → messages` | SET NULL | Call row survives log-message loss. |
| `reports.target_message_id → messages` | SET NULL | Report record survives content deletion; snapshot kept in admin flow if needed (docs/11-security.md). |
| `poll_options.poll_id → polls`; `poll_votes.poll_id → polls`; `poll_votes.option_id → poll_options` | CASCADE | |
| `polls.correct_option_id → poll_options` | SET NULL | Breaks the cycle during cascade. |
| `stickers.set_id → sticker_sets`; `user_sticker_sets.set_id → sticker_sets` | CASCADE | Deleting a set uninstalls it everywhere; sent stickers keep rendering via `attachments.object_key` copies. |
| `attachments.sticker_id → stickers` | SET NULL | Sent stickers outlive set edits. |
| `reactions.custom_emoji_id → stickers` | SET NULL | Falls back to `emoji` column. |
| `chat_folder_items.folder_id → chat_folders` | CASCADE | |
| `story_views.story_id → stories` | CASCADE | Viewer list dies with the story. |
| `call_participants.call_id → calls` | CASCADE | |
| `webhooks.bot_id → bots` | CASCADE | |
| `push_subscriptions.session_id → sessions` | CASCADE | Revoking a session kills its push channel (F-AUTH-10). |
| `audit_logs.target_id` | *no FK* | Deliberate: audit must outlive targets (append-only). `audit_logs.chat_id` likewise has **no FK** — group action logs survive chat deletion. |

---

## 7. Data Lifecycle & Retention

All sweeps are BullMQ repeatable jobs (queue `maintenance`, singleton per job name);
schedules are listed here and mirrored in docs/13-deployment-ops.md.

| Data | Deletion model | Job / trigger | Schedule |
|---|---|---|---|
| Message, delete for everyone (F-MSG-9) | **Soft**: set `deleted_at`/`deleted_by`; null `text`, `entities`, `payload`, `mention_user_ids`; delete `attachments` rows + enqueue blob deletes; `seq` and row retained forever | In the delete request transaction | Immediate |
| Message, delete for me (F-MSG-8) | `message_hides` row; permanent, no purge | Request transaction | Immediate |
| Clear history (F-CHAT-7) | Set `chat_members.cleared_up_to_seq`; no row deletion (other members unaffected) | Request transaction | Immediate |
| Auto-delete timer (F-CHAT-12) | Same tombstone path as delete-for-everyone for rows with `auto_delete_at <= now()`; emits `message.deleted` (batched per chat) | `sweep:auto-delete` | Every 30 s |
| Scheduled publish (F-MSG-19) | Assign `seq` (§1.6), emit `message.new` | BullMQ delayed job per message + `sweep:scheduled` safety net | Job at `scheduled_at`; sweep every 60 s |
| Story expiry (F-STORY-1) | `deleted_at = expires_at` when passed (reads already exclude expired); **hard delete** row + `story_views` + blobs 30 days after expiry | `sweep:stories` | Every 5 min (expire); daily (purge) |
| Orphan attachments | Hard-delete `attachments` where `message_id IS NULL AND created_at < now() - '24 h'`; delete MinIO objects | `sweep:orphan-attachments` | Hourly |
| MinIO ↔ DB reconciliation | List objects in `media`/`avatars`/`stickers`/`stories` buckets; delete objects >7 days old referenced by no row (`attachments`, `users`, `chats`, `stickers`, `stories`, `saved_gifs`, `link_previews`) | `sweep:blob-gc` | Weekly (Sun 04:00) |
| Sessions | Hard-delete where `revoked_at < now() - '30 d'` or `expires_at < now() - '30 d'` (kept briefly for the session list / forensics) | `sweep:sessions` | Daily |
| Password-reset & upload state | Redis TTL only (1 h / 24 h); never in Postgres | — | — |
| Invites | Keep exhausted/expired/revoked rows 90 days, then hard-delete (audit_logs keeps `invite.created`/`invite.redeemed`) | `sweep:invites` | Daily |
| `link_previews` | Re-fetch on reference when `expires_at` passed; hard-delete rows referenced by zero messages and older than 90 days | `sweep:link-previews` | Weekly |
| Restriction expiry (F-ADMIN-2) | Clear `chat_members.permissions` + `restricted_until` | `sweep:restrictions` | Every 5 min |
| Account deletion (F-SET-4) | 7-day grace (`deletion_requested_at`, cancellable) → anonymize: `deleted_at = now()`, `username = 'deleted_' \|\| left(id::text, 8)`, `email = NULL`, `password_hash = NULL`, null profile/avatar/TOTP columns, delete sessions, contacts (both directions), blocks, drafts, folders, push subscriptions, saved GIFs, sticker installs, stories, own reactions & poll votes; **messages remain** (§4.2(12)) | `sweep:account-deletions` | Daily |
| `audit_logs` | Hard-delete rows older than **365 days** | `sweep:audit` (maintenance role) | Monthly |
| `reports` | Resolved reports hard-deleted 365 days after `resolved_at` | `sweep:reports` | Monthly |
| `outbox_events` | Hard-delete published rows (`published_at < now() - '7 d'`); doubles as the `sync.request` update log until then (docs/06-tsd.md §5.4) | `maintenance:prune_outbox` | Nightly |
| Calls / call_participants | Retained indefinitely (they are the call history); blobs: none | — | — |
| Backups | Nightly `pg_dump` + MinIO snapshot per NFR-5 (RPO 24 h / RTO 4 h) | See docs/13-deployment-ops.md | Nightly 03:00 |

---

## 8. Volumetrics: 30 Users / 5 Years

Two scenarios: **Expected** (active friend group) and **High** (pessimistic ceiling, all
30 users highly active daily). 5 years = 1,826 days.

| Assumption | Expected | High |
|---|---|---|
| Messages / day (instance-wide) | 600 | 1,500 |
| Media attachments / day | 60 | 150 |
| Reactions per message | 0.35 | 0.35 |
| Media mix (share × avg stored size incl. thumbs/variants) | photos 70% × 0.9 MB · video 12% × 15 MB · files 10% × 4 MB · voice/round 8% × 0.6 MB | same mix |
| Audit events / day | 400 | 1,000 |

### 8.1 Row counts after 5 years (High scenario unless marked)

| Table | Rows | Sizing note (heap + indexes) |
|---|---|---|
| `messages` | **2.74 M** | ~450 B/row avg (incl. tsvector) → ~1.2 GB heap; GIN FTS ~0.4 GB; B-trees ~0.35 GB → **~2.0 GB** |
| `reactions` | 960 k | ~240 MB |
| `attachments` | 274 k | ~130 MB |
| `link_previews` | ~80 k retained | ~45 MB |
| `audit_logs` | ~365 k retained (365-day window) | ~140 MB |
| `message_hides` | ~50 k | ~12 MB |
| `poll_votes` / `poll_options` / `polls` | 40 k / 8 k / 2 k | < 15 MB |
| `call_participants` / `calls` | 60 k / 18 k | < 20 MB |
| `sessions` (live + 30-day tail) | ≤ 400 | negligible |
| `chats` / `chat_members` | ~500 / ~2,600 | negligible (30 users ⇒ ≤435 private + 30 saved + ~50 groups + ~10 channels) |
| `read_markers` / `drafts` / `notification_settings` | ~3.6 k / ≤500 / ~1 k | negligible |
| `stories` / `story_views` (resident) | ≤600 / ≤5 k | 30-day purge keeps these flat |
| `users`, `contacts`, `blocks`, `invites`, folders, stickers, bots, webhooks, reports, subscriptions | < 10 k combined | negligible |

### 8.2 Totals

| Store | Expected (5 yr) | High (5 yr) | Comment |
|---|---|---|---|
| PostgreSQL (all tables + indexes + 30% bloat headroom) | **~1.5 GB** | **~3.5 GB** | Fits in `shared_buffers` (4 GB planned) — the working set is effectively RAM-resident. |
| MinIO media | **~310 GB** (≈170 MB/day) | **~780 GB** (≈430 MB/day) | Dominated by video originals. Levers: per-chat auto-delete timers, encouraging ≤720p uploads, media retention policy. |
| Nightly backup size / duration | ~1.5 GB dump, < 2 min | ~3.5 GB dump, < 5 min | Comfortably inside the nightly window; RPO 24 h (NFR-5) holds. |

**Conclusion.** The largest table reaches 2.74 M rows — three orders of magnitude below
single-node Postgres comfort limits; every hot path is a bounded index scan; no
partitioning, read replicas, or external search are warranted (validates D5/D11). The
binding capacity constraint is **MinIO disk, not Postgres**: provision a **1 TB data
volume** for the VPS (docs/13-deployment-ops.md) and monitor at 70% (alerting in
docs/10-sla-slo.md).

---

## 9. Migration Strategy

- **Tool: Prisma 5** (`@prisma/client` + `prisma migrate`). Rationale: schema-as-code
  with generated TypeScript types shared across NestJS modules; migrations are **plain
  SQL files**, hand-editable for everything Prisma's DSL can't express (generated
  `tsvector` column, partial/GIN indexes, `UNIQUE NULLS NOT DISTINCT`, `CHECK`
  constraints) — declared in the schema via unsupported-feature escapes and asserted by
  `prisma migrate diff` in CI. Hot-path SQL (`seq` assignment, FTS, unread counts) uses
  `$queryRaw`. *Foundation does not pin the ORM — flagged as OQ-1.*
- **Forward-only.** No down migrations are written or run. A bad migration is corrected by
  a new forward migration; disaster rollback = restore last nightly backup (NFR-5).
- **Discipline:** migrations are additive-first (add column nullable → backfill → add
  constraint); enum values only ever added; no column renames (add + dual-write + drop in
  a later release); every migration must run inside one transaction and complete < 60 s at
  §8 volumes (checked in CI against a seeded ~3 M-row dataset).
- **Deployment order:** `prisma migrate deploy` runs as a dedicated Compose one-shot step
  before the new API image starts (docs/13-deployment-ops.md); the app refuses to boot on
  pending migrations.
- **Zero-downtime is not a goal** (single instance, 99.5% budget) — but migrations still
  avoid table rewrites (`ADD COLUMN` with volatile defaults, type changes) as a habit.

---

## 10. Open Questions

| # | Question | Current position |
|---|---|---|
| OQ-1 | Foundation §5 does not name an ORM/migration tool; this doc selects Prisma 5 (forward-only SQL migrations). Needs ratification in 00-foundation to bind docs 06/13. | Prisma 5 as specified in §9. |
| OQ-2 | Foundation places mute state on ChatMember (§4) *and* defines NotificationSetting per-chat overrides (§4 #30). We split: `chat_members.muted_until` = mute duration; `notification_settings` = sound/preview overrides. Confirm no single-table consolidation is wanted. | Split as modeled (§4.2, §4.5). |
| OQ-3 | FTS uses the `simple` config (no stemming) for multilingual chats; English-only groups would get better recall from `english`. Consider a per-instance config knob at install time. | `simple`, instance-wide. |
| OQ-4 | Channel unique view counts (F-CHAN-5): dedupe via Redis per-post viewer sets (TTL 7 d) flushed to `messages.views_count` — views after TTL may double-count. Accepted as approximate; exact dedupe would need a `message_views` table (~cheap at our scale) if product wants precision. | Approximate via Redis. |
| OQ-5 | "Delete chat for both" (F-CHAT-7) hard-deletes the chat and all messages via cascade; no forensic copy remains (only `audit_logs` metadata). Confirm this is acceptable to docs/11-security.md's moderation requirements. | Hard delete as modeled. |
| OQ-6 | `users.theme` stores a UI preference in the core table; if per-user settings proliferate in P1+ (F-SET-*), introduce a `user_settings` jsonb-per-user table instead of widening `users`. | Column on `users` for now. |

---

*End of 07-erd.md v0.1. Changes to entity or table names require a change request against
docs/00-foundation.md §4.*
