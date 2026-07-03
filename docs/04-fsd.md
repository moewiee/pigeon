# Functional Specification Document (FSD)

| Field   | Value      |
|---------|------------|
| Version | 0.1        |
| Status  | Draft      |
| Date    | 2026-07-03 |
| Product | Pigeon     |

This document is the **behavioral contract for implementers**: screen-level and
interaction-level functional behavior for every P0/P1 feature, module by module, plus
lighter coverage of P2 modules (CALL, BOT, STORY, ADMIN). It uses the F-IDs, entity
names, limits, and conventions of [docs/00-foundation.md](00-foundation.md) verbatim.
Requirement statements live in [docs/02-srs.md](02-srs.md); endpoint schemas in
[docs/08-api-rest.md](08-api-rest.md); WS payload schemas in
[docs/09-api-realtime.md](09-api-realtime.md).

## Table of Contents

1. [Scope & Reading Guide](#1-scope--reading-guide)
2. [Global UI & Interaction Conventions](#2-global-ui--interaction-conventions)
3. [Cross-Cutting Behavioral Contracts](#3-cross-cutting-behavioral-contracts)
   – 3.1 Message lifecycle · 3.2 Ordering & gap recovery · 3.3 Read receipts & unread
   counts · 3.4 Pagination & in-chat navigation
4. [AUTH — Authentication & Sessions](#4-auth--authentication--sessions)
5. [USER — Profiles, Contacts, Presence](#5-user--profiles-contacts-presence)
6. [CHAT — Chat List & Per-Chat State](#6-chat--chat-list--per-chat-state)
7. [MSG — Messages](#7-msg--messages)
8. [MEDIA — Media & Files](#8-media--media--files)
9. [GRP — Groups](#9-grp--groups)
10. [CHAN — Channels (P1)](#10-chan--channels-p1)
11. [NOTIF — Notifications](#11-notif--notifications)
12. [SRCH — Search](#12-srch--search)
13. [SET — Settings & Personal Data](#13-set--settings--personal-data)
14. [P2 Modules (light): CALL, BOT, STORY, ADMIN](#14-p2-modules-light-call-bot-story-admin)
15. [Open Questions](#15-open-questions)

---

## 1. Scope & Reading Guide

Each module section follows the same shape:

1. **Screens & states** — the screens/routes the module owns and their UI states.
2. **Behavior specs** — per feature (F-ID), the exact expected behavior.
3. **Validation & limits** — exact values, all copied from foundation §6.5/§6.6.
4. **Permissions** — who may do what.
5. **Errors & copy** — error states and user-facing messages (canonical `code`s from
   foundation §6.2).
6. **Edge cases**.

Client routes (SPA, history routing): `/login`, `/register`, `/reset`, `/chats`
(main layout), `/chats/:chatId`, `/chats/:chatId/info`, `/contacts`, `/saved`,
`/settings` (subroutes `/settings/{profile,sessions,privacy,notifications,appearance,
storage,folders,blocked}`). Desktop ≥ 900 px renders a two-pane layout (chat list |
conversation) with a slide-in right info panel; below 900 px panes stack and routes
push/pop like a mobile app.

---

## 2. Global UI & Interaction Conventions

### 2.1 Canonical screen states

Every list/detail screen implements exactly these five states. Modules only document
*deviations* from this pattern.

| State | Behavior |
|---|---|
| **Loading** | Skeleton placeholders matching final layout. Spinners/skeletons appear only if data is not ready within 300 ms (avoids flash). |
| **Content** | Normal render; realtime updates applied in place without scroll jumps (see §3.4 anchoring). |
| **Empty** | Icon + one-line explainer + one primary CTA (e.g. chat list empty → "No chats yet" + "Start a chat"). Never a blank screen. |
| **Error** | Inline error card with the user-facing message (§2.2) + "Retry" button. Retry re-issues the failed request; the previous content (if any) stays visible behind a non-blocking banner instead of being replaced. |
| **Offline** | Persistent top banner "Waiting for network…" (turns "Connecting…" during reconnect). Cached content from Dexie remains fully readable/scrollable. Actions that require the server are disabled with tooltips, except message send, which queues (§3.1). |

### 2.2 Canonical error copy

REST errors are RFC 9457 `problem+json` with a machine `code`. The client maps codes to
this default copy (context-specific overrides noted in module sections):

| `code` | Default user-facing message |
|---|---|
| `VALIDATION_FAILED` | Field-level inline errors from `errors[]`; no toast. |
| `UNAUTHORIZED` | Silent token refresh; if refresh fails → redirect to `/login` with "Your session expired. Please sign in again." |
| `INVALID_CREDENTIALS` | "Incorrect username/email or password." (identical for unknown user vs wrong password — no account enumeration) |
| `TOTP_REQUIRED` | (not an error toast; advances login to the 2FA step) |
| `TOTP_INVALID` | "That code didn't work. Check your authenticator app and try again." |
| `SESSION_REVOKED` | Full-screen "You've been signed out on this device." + Sign-in button. |
| `FORBIDDEN` | "You don't have permission to do that." |
| `NOT_FOUND` | "Not found." (contextualized, e.g. "This message no longer exists.") |
| `CONFLICT` | Contextual, e.g. "That username is taken." |
| `RATE_LIMITED` | "You're doing that too fast. Try again in {Retry-After} s." |
| `INVITE_INVALID` | "This invite code is invalid, expired, or already used." |
| `CHAT_ACCESS_DENIED` | "You're not a member of this chat." |
| `MEMBER_LIMIT_REACHED` | "This group is full (200 members max)." |
| `SLOW_MODE_ACTIVE` | "Slow mode is on — you can send again in {n} s." (composer countdown, §9.2) |
| `EDIT_WINDOW_EXPIRED` | "Messages can only be edited within 48 hours of sending." |
| `DELETE_WINDOW_EXPIRED` | "This message can no longer be deleted for everyone." |
| `FILE_TOO_LARGE` | "File is too big (max 2 GiB)." |
| `UNSUPPORTED_MEDIA_TYPE` | "This file type isn't supported here." |
| `USER_BLOCKED` | "You can't message this user." |
| `ACCOUNT_SUSPENDED` | "Your account has been suspended. Contact the instance admin." |

### 2.3 Optimistic UI rules

- **Optimistic with rollback**: message send (§3.1), reactions, read markers, pin/unpin
  chat, mute, draft edits, contact add/remove, mark read/unread. On server rejection the
  client rolls the local state back and shows the error copy.
- **Server-confirmed only** (spinner until ack): registration/login, group
  create/join/leave, role & permission changes, member add/remove, message
  delete-for-everyone, account/session revocation, invite management.
- All optimistic writes are journaled in Dexie so a reload never loses them.

---

## 3. Cross-Cutting Behavioral Contracts

### 3.1 Message lifecycle (F-MSG-1, F-MSG-3, F-MSG-11)

Per deviation **D10** there is deliberately **no "delivered" state**: lifecycle is
**sent → read**. UI checkmarks on own messages: **✓ = sent (seq assigned)**,
**✓✓ = read** (§3.3).

```mermaid
stateDiagram-v2
    [*] --> Composing : user types in composer
    Composing --> Composing : keystrokes persist Draft (§6.2 F-CHAT-5)
    Composing --> Pending : Send. client_msg_id (UUIDv7) assigned
    Pending --> Sent : POST 201 ack. server assigns seq
    Pending --> Failed : retries exhausted or non-retryable 4xx
    Failed --> Pending : manual Retry (same client_msg_id)
    Failed --> [*] : user discards local copy
    Sent --> Read : any other member last_read_seq >= seq
    Sent --> Sent : edit within 48 h (edited_at set)
    Read --> Read : edit within 48 h
    Sent --> Deleted : delete for everyone (tombstone keeps seq)
    Read --> Deleted : delete for everyone (tombstone keeps seq)
    Deleted --> [*]
    Read --> [*]
    note right of Pending
        Outbox row in Dexie.
        Survives reload and offline.
        Bubble shows clock icon.
    end note
```

State semantics and exact rules:

| State | Definition | Client rendering | Rules |
|---|---|---|---|
| **Composing** | Text in composer, not sent | — | Persisted as Draft locally on every keystroke; synced per §6.2. |
| **Pending** | Send issued; no server ack yet | Bubble at list bottom with 🕐 icon | `client_msg_id` = client-generated UUIDv7, unique per chat; request is `POST /api/v1/chats/{chat_id}/messages`. Auto-retry on network error/timeout (10 s): 3 attempts with backoff 1 s / 3 s / 9 s, always reusing `client_msg_id` (server idempotency guarantees no duplicates). Offline: request is queued in the Dexie outbox (cap 100 pending per client; beyond that the composer blocks with "Too many unsent messages"). Outbox flushes in order per chat on reconnect. |
| **Sent** | Server persisted the row and assigned `seq` | Single ✓ | Ack payload is the full Message; client replaces the temp bubble, keyed by `client_msg_id`, and re-sorts by `seq`. If `message.new` for the same `client_msg_id` arrives over WS first, it wins and the later ack is a no-op. |
| **Read** | For own messages: `max(last_read_seq of any other member) ≥ seq` | ✓✓ | Driven by `chat.read` fan-out; never regresses. In channels, own posts show views count instead of checks (§10). |
| **Failed** | Retries exhausted, or server returned a non-retryable 4xx (e.g. `CHAT_ACCESS_DENIED`, `SLOW_MODE_ACTIVE`, `USER_BLOCKED`) | Red ⚠ icon + "Tap to retry or delete" | Failed messages never block later sends in other chats; within the same chat, later outbox entries wait (ordering preserved) until the failed one is retried or discarded. |
| **Deleted** | Tombstone: `deleted_at` set, content nulled, `seq` kept | Removed from list (no "deleted" stub) | See §7.5. |

**Send-to-render budget**: the whole Pending→Sent→recipient-render path must fit NFR-2
(p95 < 500 ms same region).

### 3.2 Ordering & gap recovery (F-MSG-3)

- The **only ordering key is `seq`** (per-chat, monotonic from 1, assigned server-side).
  Timestamps are display-only.
- Client tracks `local_max_seq` per chat in Dexie. Any received `message.new` with
  `seq > local_max_seq + 1` marks the chat gapped.
- On WS (re)connect the server emits `sync.state` (per-chat `{chat_id, last_seq,
  unread_count, unread_mentions}` + presence snapshot). For each chat where
  `last_seq > local_max_seq` the client backfills with
  `GET /api/v1/chats/{chat_id}/messages?after_seq={local_max_seq}&limit=100`, paging
  until caught up. Chats are backfilled in order: currently open chat first, then by
  most recent activity.
- **Fresh-start rule**: if the gap exceeds **300 messages**, the client discards its
  cached tail for that chat and instead loads the latest page (50), avoiding long
  backfills. Older history re-loads lazily on scroll.
- Edits/deletes/reactions that occurred while offline are covered by re-fetch: backfill
  responses include current message state; additionally the client re-fetches (by id)
  any cached messages referenced by `message.edited` / `message.deleted` /
  `message.reactions_updated` events that arrive for unknown state.
- Total reconnect + gap recovery must meet NFR-3 (p95 < 5 s).

### 3.3 Read receipts & unread counts (F-MSG-11, F-CHAT-3)

**ReadMarker** = one row per (user, chat) holding `last_read_seq`, strictly monotonic
(the server silently ignores lower values).

**When the client marks read**: chat open **and** window/tab focused **and** the message
bubble has entered the viewport → client sends `chat.read {chat_id, last_read_seq =
highest visible seq}` over WS, throttled to **1 event/s per chat**. Opening a chat at
the bottom marks everything read; opening scrolled-up (jump to unread, §3.4) marks read
only as messages scroll into view.

**Sending marks read**: creating a message sets the sender's own `last_read_seq` to the
new message's `seq`.

**Unread count (server-computed, cached; the client mirrors the formula):**

```
unread_count(user, chat) = COUNT(messages m WHERE
    m.chat_id = chat
AND m.seq > last_read_seq(user, chat)
AND m.seq > chat_members.cleared_up_to_seq
AND m.deleted_at IS NULL
AND m.scheduled_at IS NULL OR already published (seq assigned)
AND m.sender_id != user
AND NOT EXISTS MessageHide(user, m))
```

- **Service messages count** toward `unread_count` but never trigger push/sound (§11.2).
- `unread_mentions(user, chat)` = the subset of unread messages that (a) contain a
  mention entity of the user, **or** (b) are a reply to a message the user sent. A
  mention clears when `last_read_seq ≥` that message's `seq` (no per-message ack).
- **Delete-for-everyone** of an unread message decrements counts; `message.deleted`
  handling recomputes locally, and the next `sync.state` corrects any drift.
- **Mark as read** (chat context menu) = `last_read_seq := chat.last_seq`.
  **Mark as unread** sets a boolean `marked_unread` flag on ChatMember (badge dot, no
  number); it clears the next time the chat is opened. It does not move `last_read_seq`.
- **Muted chats** show their unread badge in gray (not accent color); unread-mention
  badge (`@`) always renders in accent color, even when muted.
- **PWA app badge** (F-NOTIF-6, Badging API):
  `badge_total = Σ unread_count over unmuted chats + Σ unread_mentions over muted chats
  + count of marked_unread chats (1 each)`. Updated on every count change and on
  `sync.state`.

**Read receipt display** (own messages): private chat — ✓✓ when the peer's
`last_read_seq ≥ seq`. Group — ✓✓ when **any** other member has read it; the message
context menu offers "Read by…", listing members with `last_read_seq ≥ seq` (fetched on
demand, ordered by read time descending; feasible because groups cap at 200). Blocked
users are omitted from "Read by" lists shown to the blocker.

### 3.4 Pagination & in-chat navigation (F-MSG-4, F-SRCH-5)

All history endpoints use cursor pagination (limit 1..100, default 50); message history
uses `before_seq` / `after_seq`, plus `around_seq` for anchored jumps (parameter owned
by [docs/08-api-rest.md](08-api-rest.md)).

| Action | Behavior |
|---|---|
| **Open chat, no unread** | Load latest page (50, no cursor); scroll pinned to bottom. |
| **Open chat with unread** | Load `around_seq = last_read_seq` (≈25 above / 25 below); render an **"Unread messages"** divider before `last_read_seq + 1`; viewport anchored to the divider. |
| **Scroll up** | When within 15 messages of the top edge, fetch `before_seq = oldest loaded seq`. Infinite until seq 1 / `cleared_up_to_seq`. |
| **Scroll down** (after a jump into history) | Fetch `after_seq = newest loaded seq` when near the bottom edge. |
| **Jump to message** (reply quote, pin bar, search hit) | If cached: smooth-scroll + highlight the bubble for 2 s. Else: fetch `around_seq = target`, replace the viewport anchored on target, highlight 2 s. If the target is deleted/hidden: toast "This message was deleted." |
| **Jump to date** (F-SRCH-5, P1) | Calendar picker (months with messages enabled). Resolves the first message with `created_at ≥ date` (resolver endpoint in doc 08), then behaves like jump-to-message. |
| **Scroll-to-bottom FAB** | Appears when scrolled > 1.5 viewport-heights from bottom; shows the chat's unread badge; tap = jump to latest page. |
| **Mention FAB (`@`)** | Visible while `unread_mentions > 0`; each tap jumps to the next unread mention (ascending seq). |
| **Anchoring** | Prepending history never shifts the visible scroll position. New incoming messages auto-scroll only if the user is within 100 px of the bottom; otherwise the FAB badge increments. |

---

## 4. AUTH — Authentication & Sessions

### 4.1 Screens & states

| Screen | Route | Notes |
|---|---|---|
| Login | `/login` | Identifier + password; 2FA step swaps in-place. Error state inline under form. |
| Register | `/register?invite=CODE` | Invite code prefilled from link; live username availability check (debounced 400 ms). |
| Password reset request / confirm | `/reset`, `/reset?token=` | Always-success messaging (no enumeration). |
| Sessions | `/settings/sessions` | List state per §2.1; current session pinned first. |
| Invite management (instance admin) | `/settings/invites` | Admin-only; hidden otherwise. |

### 4.2 Behavior specs

**F-AUTH-1 Registration.** Fields: `invite_code` (required), `username`, `email`,
`password`, `display_name`. On success: account created, session issued, redirect to
`/chats` (empty state). Invite `use_count` increments atomically; a concurrently
exhausted invite returns `INVITE_INVALID`. Rate: 5 registrations/h per IP.

**F-AUTH-2 Login.** Identifier is username **or** email (case-insensitive). Success
issues access JWT (15 min) + rotating refresh cookie `pigeon_rt` (30 d) and creates a
Session (device label parsed from User-Agent, IP recorded). If 10 sessions exist, the
one with the oldest `last_active` is evicted (its refresh token revoked; it receives
`session.revoked` if connected).

**F-AUTH-5/6 TOTP 2FA.** Enrollment (in `/settings/profile`): server generates secret →
QR (otpauth URI) → user confirms with one valid code → 2FA active, **10 single-use
recovery codes** (format `xxxxx-xxxxx`) shown exactly once with a download button.
Login challenge: password success on a 2FA account returns `TOTP_REQUIRED` + a
**5-minute single-use 2FA ticket**; the code step accepts a 6-digit TOTP (±1 time-step
of 30 s tolerance) or a recovery code. 5 failed codes invalidate the ticket → restart
login. Disabling 2FA requires password + a current TOTP/recovery code.

**F-AUTH-4 Token refresh & rotation.** Access token refreshed silently in the
background at ~12 min or on `401 UNAUTHORIZED`. Each refresh rotates the refresh token.
**Reuse detection**: presenting an already-rotated token revokes the whole session
(family) and forces re-login on all its tabs.

**F-AUTH-7 Password change.** Requires current password. Checkbox "Sign out all other
sessions" (default **on**) revokes every other session on success.

**F-AUTH-8 Password reset.** Email link TTL **60 min**, single-use. Completing a reset
revokes **all** sessions. UI always says "If that email exists, we sent a link."
Rate: 3 emails/h per account.

**F-AUTH-9/10 Sessions.** List shows device label, browser/OS, IP, approximate
location (GeoIP, best-effort), created and last-active times, "current" tag. Actions:
revoke one; "Terminate all other sessions". A revoked session's WS receives
`session.revoked` and must disconnect and show the signed-out screen within 5 s; its
refresh token is dead immediately.

**F-AUTH-11 Brute-force protection.** 5 failed logins per account per 15 min → account
lockout 15 min ("Too many attempts. Try again in {m} min."); 20 failed/h per IP → IP
throttle. Lockout responses are indistinguishable in timing from normal failures.

**F-AUTH-12 Invite management.** Instance admins create codes (random 12-char
base32), each with `max_uses` 1–50 (default 1) and expiry ≤ 30 d (default 7 d); list
shows uses/remaining/redeemers; revoke immediately invalidates.

### 4.3 Validation & limits

| Field | Rule | Inline error copy |
|---|---|---|
| `username` | `^[a-z][a-z0-9_]{4,31}$` (5–32), unique case-insensitive | "5–32 chars: lowercase letters, digits, underscore; must start with a letter." / "That username is taken." |
| `email` | RFC 5322 syntactic check, unique | "Enter a valid email." / "An account with this email already exists." |
| `password` | 8–128 chars; rejected if in top-10k common-password denylist | "At least 8 characters." / "That password is too common." |
| `display_name` | 1–64 chars | "Name is required (max 64)." |
| `invite_code` | must exist, unexpired, uses remaining | `INVITE_INVALID` copy (§2.2) |

### 4.4 Edge cases

- Registration with valid data but a mid-flight-expired invite: whole form preserved,
  only the invite field errors.
- Two tabs refreshing concurrently: the second rotation wins; losers retry once with
  the newest cookie before treating it as reuse.
- Clock-skewed TOTP clients: ±30 s tolerance only; copy suggests checking device time
  after two failures.
- Account with 2FA loses authenticator + recovery codes: only remedy is the instance
  admin resetting 2FA (F-ADMIN-5, logged to AuditLog).

---

## 5. USER — Profiles, Contacts, Presence

### 5.1 Screens & states

| Screen | Route / surface | Notes |
|---|---|---|
| Own profile edit | `/settings/profile` | Avatar, display name, username, bio. |
| User profile view | right panel / modal from any avatar | Shows avatar, name, @username, bio, presence, shared groups count; actions: Message, Add/Remove contact, Block. |
| Contacts | `/contacts` | Search-as-you-filter; empty state "No contacts yet" + "Find people". |

### 5.2 Behavior specs

**F-USER-1 Profile.** Display name 1–64, bio ≤ 140 (counter appears at ≤ 20 remaining).
Username changeable; uniqueness enforced; the old username is released immediately.
Profile changes fan out via `user.updated`.

**F-USER-2 Avatar.** Accepts JPEG/PNG/WebP ≤ 10 MiB; client-side square crop UI; server
generates 160/320/640 px WebP variants + blurhash. Remove reverts to initials-on-color
placeholder (color derived deterministically from user id).

**F-USER-3/4 Contacts.** Directed edges; adding does not notify the target and needs no
consent (trusted instance). Optional per-contact alias (≤ 64 chars) overrides display
name everywhere for that user. Contact list sorts: online first, then by last seen
descending; secondary sort by name. Own sessions sync via `contact.added` /
`contact.removed`.

**F-USER-5/6 Presence & last seen.** Online while ≥ 1 WS connection; `last_seen_at`
set on last disconnect. `user.presence_changed` fan-out is throttled to ≥ 30 s per
user. Display buckets: "online", "last seen just now" (< 1 min), "last seen {n} min
ago" (< 1 h), "last seen at HH:MM" (today), "last seen {weekday}" (< 7 d), else "last
seen {date}". P1 privacy settings (F-SET-5) restrict visibility; until then all
non-blocked members see presence.

**F-USER-7 Lookup.** `@username` exact and prefix search (min 2 chars after `@`),
debounced 300 ms; used by new-chat flow, mention autocomplete, and global search.

**F-USER-8 Block/unblock.** Effects of A blocks B: B's DMs to A are rejected with
`USER_BLOCKED`; B sees A's presence masked as "last seen recently" and never receives
A's presence events; A stops receiving notifications for B's group messages (§11.2);
existing shared groups keep showing both users' messages (bubbles from B render
collapsed for A with a "Show message" reveal). Blocking is not visible to B beyond
these effects. Managed in `/settings/blocked` (F-SET-3).

### 5.3 Edge cases

- Deleted accounts (F-SET-4) render as "Deleted Account" with a gray placeholder
  avatar everywhere; profiles are not openable; their messages remain.
- A user in your contacts who changes username keeps the alias you set.
- Presence for bots (`users.is_bot`) is never shown ("bot" tag instead).

---

## 6. CHAT — Chat List & Per-Chat State

### 6.1 Screens & states

| Screen | Notes |
|---|---|
| Chat list (`/chats`) | Sections: pinned (manual order), then the rest. Folder tabs above (P1). Skeleton rows while loading; offline shows cached list + banner. |
| Archive (P1) | Collapsed row atop the list showing count; expands to an archived-only list. |
| Chat context menu | Pin/unpin, mute, mark read/unread, clear history, delete, archive (P1), add to folder (P1). |

Chat-list row = avatar, title, last-message preview (sender prefix in groups, media
type icon, or "Draft:" in red), time, badges (unread count, `@` mention badge, mute
icon, pin icon, ✓/✓✓ for own last message).

### 6.2 Behavior specs

**F-CHAT-1 Chat list ordering.** Pinned chats first, in user-defined manual order
(drag to reorder). Others sort by `activity_ts = max(last visible message created_at,
own draft updated_at)` descending. Realtime events re-sort in place.

**F-CHAT-2 Open/create private chat.** "New chat" → pick contact or lookup → opening
is idempotent: at most one `private` chat exists per user pair; the chat row is created
lazily on first open and becomes visible to the peer only when the first message is
sent. Blocked pairs cannot create chats (`USER_BLOCKED`).

**F-CHAT-3 Unread counters.** Per §3.3.

**F-CHAT-4 Pin chats.** ≤ 5 pinned in the main list (and ≤ 5 per folder,
independently). 6th pin attempt: toast "You can pin up to 5 chats." Pinned state is
per-user, synced across sessions.

**F-CHAT-5 Drafts.** Composer state (text ≤ 4,096 UTF-16 units, entities, reply
target) is a Draft. Sync semantics:

1. Every keystroke persists locally (Dexie) immediately.
2. Server sync (`PUT` draft, doc 08) is debounced: **1.5 s after the last keystroke**,
   or immediately on chat switch/tab blur. Payload carries client `updated_at`.
3. Server stores latest and emits `chat.draft_updated` to the user's **other** sessions
   only.
4. **Conflict rule: last-writer-wins by `updated_at`**; a session with a focused
   composer holding newer unsynced text ignores incoming older drafts.
5. Sending the message clears the Draft server-side (in the same transaction) and
   broadcasts an empty `chat.draft_updated`.
6. Empty text and no reply target ⇒ draft deleted.
7. Chat list shows "Draft: {text}" in red and sorts by draft time (§6.2 F-CHAT-1).

**F-CHAT-6 Per-chat mute & overrides.** Mute options: **1 h / 8 h / forever**;
unmute anytime. Per-chat overrides for sound and preview privacy shadow the global
NotificationSetting (`chat_id NULL` = global scope). Effects in §11.2.

**F-CHAT-7 Clear history / delete chat.**

| Action | Scope | Effect |
|---|---|---|
| Clear history | any chat | Own `cleared_up_to_seq := chat.last_seq`; chat stays listed, empty. |
| Clear history for both | `private` only, unilateral | Both members' `cleared_up_to_seq` set; both get `chat.cleared`. |
| Delete chat (private) | for me / optionally for both | Clear (per above) + hide from own list (`chat_members.left_at` set). A new message from either side re-materializes the row. |
| Delete chat (group) | — | Equals **Leave group** (F-GRP-4) + own clear. |
| Delete chat (channel) | — | Equals unsubscribe (F-CHAN-2). |

All destructive actions use a confirmation dialog naming the chat and consequences.

**F-CHAT-8 Mark read/unread.** Per §3.3.

**F-CHAT-9 Folders (P1).** ≤ 10 folders; each ≤ 200 chats. A folder has include rules
(chat-type toggles: private/groups/channels/bots), exclude rules (muted/read/archived),
plus explicit include/exclude chat lists (explicit beats rules). Folders render as tabs
above the list; "All chats" tab always first. Reordering via drag in
`/settings/folders`. Badge per tab = Σ unread of its unmuted chats. Synced via
`folder.updated` (full list replace).

**F-CHAT-10 Archive (P1).** Archiving hides a chat under the Archive row.
**Auto-unarchive** when (a) the chat is unmuted and a new message arrives, or (b) the
user is mentioned/replied to in it (even if muted). Archived+muted chats never
auto-unarchive. Archived chats never contribute to the app badge.

**F-CHAT-11 Saved Messages (P1).** A `saved`-type chat auto-created on first use, with
exactly one member (the owner). Pinned UI entry "Saved Messages" with bookmark avatar.
Forward target picker always lists it first. No read receipts, typing, or presence.
Cannot be deleted, only cleared.

**F-CHAT-12 Auto-delete timer (P1).** Per-chat values: **24 h / 7 d / 31 d / custom
1 h–365 d**; settable by members with `can_change_info` (private chats: either
member). Applies to messages sent **after** enabling. Countdown starts at send; expiry
performs delete-for-everyone (tombstone). Enabling/changing posts a service message
("Alice set messages to auto-delete after 7 days"). Remaining time is shown in message
context menu.

**F-CHAT-13 Shared media (P1).** Chat info tabs: **Media / Files / Links / Voice /
Music**, each a paginated grid/list (newest first, cursor pagination), tapping opens the
media viewer anchored to the message ("Show in chat" action included).

### 6.3 Edge cases

- Chat with only a draft and no messages sorts by draft time and shows "Draft:" as
  preview; deleting the draft removes an otherwise-empty private chat row.
- `cleared_up_to_seq` interacts with search: cleared messages are excluded from that
  user's search results (§12.1).
- Pinned chat gets archived (P1): archiving removes the pin.

---

## 7. MSG — Messages

### 7.1 Screens & states

Conversation view: date-separator headers (sticky), message bubbles (grouped by sender
within 10 min), composer, reply/edit banner above composer, pinned-message banner below
header, members' typing line under the title. Empty state (new chat): peer profile
card + "Say hi 👋". Offline: composer active (outbox), attach button disabled with
tooltip "Media needs a connection."

### 7.2 Sending & rendering text (F-MSG-1, F-MSG-2)

- Max text **4,096 UTF-16 code units**. Longer pasted/typed input is auto-split on send
  into consecutive messages at the nearest whitespace ≤ 4,096; a counter appears in the
  composer when < 200 units remain to the next split.
- **Formatting (F-MSG-2)** stored as entity ranges (UTF-16 `offset`+`length`), types:
  `bold`, `italic`, `underline`, `strikethrough`, `spoiler`, `code`, `pre`,
  `text_link`, `mention`, `custom_emoji` (P1). Input methods: selection toolbar,
  shortcuts (Ctrl/Cmd+B/I/U, Shift+Ctrl/Cmd+X strikethrough, Ctrl/Cmd+E mono,
  Ctrl/Cmd+K link), and markdown auto-conversion at send-time: `**bold**`, `__italic__`,
  `~~strike~~`, `` `code` ``, ```` ```pre``` ````, `||spoiler||`, `[text](url)`.
- Spoiler content renders as shimmer until tapped (per message, per session).
- URLs auto-linkify at render; bare URLs also drive link previews (§7.8).
- Enter sends, Shift+Enter newlines (swappable in `/settings/appearance`); mobile send
  button always shown.

### 7.3 Replies (F-MSG-5)

- Reply targets a message **in the same chat** (cross-chat replies unsupported).
- Composer shows a reply banner (author + 100-char snippet or media icon + thumb);
  Esc/× cancels. The reply target rides on the Draft.
- Rendered reply quote is tappable → jump-to-message (§3.4). If the original was
  deleted: quote renders "Deleted message" (non-tappable); if hidden-for-me: normal
  quote (hide is personal).
- Replying to A's message counts as a mention for A's badges & notifications (§3.3,
  §11.2).
- Threads (F-MSG-21, P1): "Reply in thread" on group messages opens a thread pane
  rooted at the message; thread messages carry the root reference; per-thread unread
  dot on the root. Channel post threads live in the linked discussion group (§10).

### 7.4 Forwards (F-MSG-6)

- Select up to **100 messages** (multi-select mode) → target picker (search, recents,
  Saved Messages first) → up to **5 target chats** per operation.
- Each target receives copies **in original seq order**, as new messages with new
  `seq`, carrying origin attribution `forwarded from {author}` (tappable to the
  author's profile). Attribution shows the **original author**, even for re-forwards.
- Attachments are copied **by reference** (same MinIO objects; no re-upload). Captions
  are preserved. Albums forward as albums. Reply linkage is stripped.
- **Polls forward as live references**: the forwarded message points at the same Poll;
  votes are shared across all copies.
- Not forwardable: service messages, calls (F-CALL-6 rows). Attempting: those items are
  skipped with toast "{n} messages can't be forwarded."
- Permission: forwarding **into** a chat = sending there (send permission, slow mode,
  blocks all apply). One failed target doesn't abort the others.
- An optional "Add a comment" text is sent as a separate message after the forwards.

### 7.5 Edits & deletes (F-MSG-7/8/9)

| Action | Window | Who | Behavior |
|---|---|---|---|
| Edit | **48 h** from `created_at` | author only | Text & media captions editable; attachments/polls not replaceable. In-place update + `edited_at`; "edited" label next to time; fan-out `message.edited`. Does **not** re-sort chat list or change `seq`. Server rejects after window: `EDIT_WINDOW_EXPIRED`. |
| Delete for me | always | anyone, own view | Inserts MessageHide; hides across all own sessions (synced); reversible only by nothing (permanent). No one else affected. |
| Delete for everyone | **48 h** for own messages; **unlimited** for chat admins with `can_delete_messages` | author; privileged admins | Tombstone: `deleted_at` set, text/entities/attachment refs nulled, `seq` kept. Fan-out `message.deleted {chat_id, message_ids[], for_everyone: true}`. Clients remove bubbles entirely (no stub). Unread counts recomputed (§3.3). |
| Delete (private chat, peer's message) | — | — | Only "delete for me" offered. In 1:1, own messages ≤ 48 h offer "Also delete for {peer}" checkbox (default on, remembered). |

**Audit behavior (P0):** tombstones retain `sender_id`, `created_at`, `deleted_at`,
and `deleted_by` (metadata only) for operational debugging; content is unrecoverable.
Edits keep no version history (foundation §4.2.5). From P2, admin deletions also write
AuditLog entries and appear in the group's "Recent actions" (F-ADMIN-7).

**Multi-select** supports batch delete (windows evaluated per message; the dialog
states how many qualify for "for everyone").

### 7.6 Reactions (F-MSG-10)

- **One reaction per user per message**; choosing another replaces it; tapping own
  reaction removes it. Any Unicode emoji; custom emoji from P1. Rate: 30/min.
- UI: hover/long-press opens a quick row (7 most-used, per user) + full picker; reaction
  chips under the bubble show emoji + count, own reaction highlighted; tapping a chip
  toggles that emoji for the user. Chip tap-and-hold (or click on count) opens the
  **who-reacted list** (all chats — groups cap at 200 members so no truncation).
- Optimistic apply; `message.reactions_updated` carries the authoritative summary
  (per-emoji counts + up to 3 most recent reactor ids for chip avatars in chats
  ≤ 50 members).
- Reactions to your message trigger a notification only if the chat is unmuted (no
  mute bypass; §11.2). Reacting never affects unread counts.

### 7.7 Mentions & pins (F-MSG-12/13/16)

- **Mentions**: typing `@` opens autocomplete over chat members (prefix match on
  username, display name, alias; navigation via arrows/Tab/Enter). Inserted as
  `mention` entity referencing the user id (survives later username changes).
  Highlighted bubble background for the mentioned user. Badge/notification semantics
  per §3.3/§11.2. `@all` is **not** supported (deliberate: 200-member cap makes it
  spammy; see Open Questions).
- **Pin (F-MSG-13, P0)**: one pinned message per chat shown in a banner (author +
  snippet); tap = jump; × unpins (permission-gated, §9.3). Pinning posts a service
  message and fans out `message.pinned`. Pinning a new message replaces the old one
  (P0).
- **Multiple pins (F-MSG-16, P1)**: up to **100** per chat; banner cycles on tap
  (most-recent first); "{n} pinned messages" opens a pinned-only view with unpin per
  item and "Unpin all" (admins).

### 7.8 Link previews (F-MSG-14)

Fetch rules (server-side, SSRF-safe):

1. Trigger: the **first** `http(s)` URL in the message text (composer preview is
   requested by the client, debounced 500 ms, so the sender can dismiss it pre-send;
   dismissing sets `no_preview` on that message).
2. Fetcher: `GET` with UA `Mozilla/5.0 (compatible; PigeonLinkPreview/1.0)`; timeout
   5 s; ≤ 3 redirects; ports 80/443 only; DNS-resolved target must be a public IP
   (private/link-local/loopback ranges rejected, re-checked after each redirect);
   HTML read capped at 1 MiB.
3. Parsed: OpenGraph → Twitter Card → `<title>`/meta-description fallback. Preview
   image downloaded if ≤ 5 MiB, thumbnailed to ≤ 640 px WebP + blurhash, stored in
   MinIO.
4. Cache: LinkPreview row keyed by normalized URL, TTL **7 days** (stale entries
   refetched on next use).
5. Async attach: cache hit ⇒ preview included in `message.new`. Miss ⇒ message sends
   without preview; when the fetch completes (≤ 10 s) the preview attaches via
   `message.edited` **without setting `edited_at`** (no "edited" label). Fetch failure
   is silent — the message simply has no preview.
6. Edits: URL removed ⇒ preview removed; URL changed ⇒ refetch; the editor can remove
   the preview explicitly.

### 7.9 Typing indicators (F-MSG-15)

- Client emits `chat.typing {chat_id, is_typing: true}` on the first keystroke and
  re-emits at most **once per 4 s** while typing continues (matches the rate limit;
  excess server-side is silently dropped). Emits `is_typing: false` when the composer
  empties or the message is sent.
- Server fan-out to connected chat members, **excluding** the typist and anyone who
  blocked the typist. Never persisted, never queued, never pushed.
- Receiver renders "{name} is typing…" and auto-expires it **6 s** after the last
  `true` event, or immediately on `is_typing: false` / `message.new` from that user.
- Multiple typists: "Alice and Bob are typing…"; 3+: "Alice and 2 others are typing…".
  Chat list rows show the same line in place of the preview. No typing in channels.

### 7.10 Polls, quizzes, scheduled & silent (P1)

**F-MSG-17/18 Polls & quizzes.** Question ≤ 255 chars; 2–10 options, ≤ 100 chars each.
Flags: `anonymous` (default on), `multiple_choice`, `quiz` (mutually exclusive with
multiple choice; exactly one correct option + optional explanation ≤ 200 chars shown
after answering). Voting is optimistic; results update live via `poll.updated`
(percentages + counts; voter avatars only for non-anonymous polls). Retract vote
allowed except in quizzes. Close: author or admin with `can_delete_messages`; closed
polls freeze results. Polls can't be edited after sending — only closed.

**F-MSG-19 Scheduled.** "Send later" (long-press send): pick time from **+1 min to
+365 d**; ≤ 100 scheduled per chat. Stored with `scheduled_at`, **no `seq`**, visible
only to the author in a "Scheduled" pane per chat (edit/reschedule/delete/send-now).
At publish: seq assigned, normal fan-out; the author's sessions replace the scheduled
entry. If the author lost send permission by publish time, the message is dropped and
the author gets an in-app notification "Your scheduled message to {chat} couldn't be
sent."

**F-MSG-20 Silent.** "Send without sound" toggle (long-press send). Recipients: no
push, no sound, no toast — badge counts still update (§11.2). Bubble shows a small
mute glyph for the sender only.

### 7.11 MSG errors & edge cases

- Sending to a chat you were removed from mid-flight: `CHAT_ACCESS_DENIED`; bubble →
  Failed with copy "You're no longer a member of this chat." (retry disabled).
- Editing a message concurrently deleted for everyone: edit rejected `NOT_FOUND`
  ("This message no longer exists."), local bubble removed.
- Reaction to a deleted message: `NOT_FOUND`, chip rolls back silently.
- Duplicate `message.new` (same `client_msg_id` or same `(chat_id, seq)`) must be
  deduplicated by the client.
- Messages from blocked users in groups render collapsed (§5.2 F-USER-8).

---

## 8. MEDIA — Media & Files

### 8.1 Media constraints (canonical)

| Kind (`attachments.kind`) | Accepted input | Server processing | Delivered variants | Limits |
|---|---|---|---|---|
| `photo` | JPEG, PNG, WebP, HEIC, AVIF, static GIF | Re-encode: longest side ≤ **2,560 px**, JPEG q80 (WebP if source had alpha); EXIF orientation applied, GPS metadata **stripped** | full + 320 px thumb + blurhash | input ≤ 50 MiB via photo pipeline; larger → must "send as file" |
| `video` | Any container/codec ffmpeg decodes | Transcode to H.264 High + AAC 128k MP4, capped 1080p; **passthrough** if already H.264/AAC MP4 ≤ 1080p; poster frame at 10% duration → thumb + blurhash | MP4 + poster thumb | ≤ 2 GiB; streaming playback via HTTP range on presigned URL |
| `file` | anything | none (stored verbatim); thumb only for PDFs (first page) and images | original | ≤ **2 GiB**; always downloaded with `Content-Disposition: attachment` |
| `voice` (P1) | client-recorded Opus/OGG 48 kHz mono ~32 kbps | validated only | original + waveform | ≤ **30 min**; waveform = 100-value amplitude array (0–31) computed client-side, stored on Attachment |
| `video_note` (P1) | client-recorded, square | transcode to H.264 MP4 **384×384** | MP4 + circular-masked thumb | ≤ **60 s** |
| `sticker` (P1) | WebP **512×512** | validated only | original + 128 px thumb | ≤ **512 KiB**; custom emoji: **100×100**, ≤ **256 KiB** |
| `gif` (P1) | GIF or short MP4 | convert to looping, silent H.264 MP4 | MP4 + first-frame thumb | input ≤ 50 MiB |

Album (F-MEDIA-4): **one Message** with **2–10** Attachments (photos/videos only,
mixable), each carrying `album position`; rendered as a Telegram-style collage. One
caption per album (the message text, ≤ 1,024 units as a caption). Files, voice, and
video notes cannot be in albums. Deleting the album message deletes all items;
per-item removal is not supported in P0/P1 (edit replaces caption only).
Caption limit everywhere: **1,024 UTF-16 code units**.

### 8.2 Upload flow (F-MEDIA-5)

1. `POST /api/v1/media/uploads` with `{filename, size, mime, sha256?}` → `upload_id` +
   chunk plan. Immediate rejects: `FILE_TOO_LARGE` (> 2 GiB), `UNSUPPORTED_MEDIA_TYPE`
   (pipeline-specific, e.g. non-WebP sticker).
2. Chunks: **8 MiB**, ≤ **4 concurrent chunks** per file, ≤ **3 concurrent file
   uploads** per client; global cap 30 files/10 min per user.
3. Resume: on reload/reconnect the client queries upload status → set of received
   chunk indexes → resumes missing ones. Upload sessions expire after **24 h** of
   inactivity.
4. Complete → server verifies size (+`sha256` if given), creates the Attachment,
   enqueues processing (sharp/ffmpeg via BullMQ), returns the Attachment ref.
5. The message may be **sent immediately** after completion; recipients see blurhash +
   spinner while `processing`; when variants are ready the server re-emits the message
   via `message.edited` (no `edited_at`, no label). Photo processing target < 2 s;
   video transcode is minutes-scale and the original remains downloadable meanwhile.
6. Composer UX: attach → preview card with progress ring, pause/cancel; "send as
   photo/video" vs "send as file" toggle; failures show ⚠ + Retry (resumes, not
   restarts). Upload progress = bytes-acked basis, not chunks.

Processing failure (corrupt media): Attachment marked `failed`; sender notified
in-place ("Couldn't process this video — sent as file instead" — automatic fallback
for videos; photos fail the send with `UNSUPPORTED_MEDIA_TYPE`).

### 8.3 Viewing & downloads (F-MEDIA-6/7)

- Blurhash placeholders render instantly from message payload; thumbs load from a
  Dexie-backed cache (LRU, cap per F-SET-6, default 1 GiB).
- Downloads use presigned MinIO URLs, TTL **10 min**, re-requested transparently on
  expiry. Media upload success SLO: NFR-4 (≥ 99%).
- **Media viewer**: full-screen lightbox; swipe/arrow-key navigation across the chat's
  media timeline (newest→oldest), pinch/scroll zoom to 4×, actions: download, forward,
  delete, "Show in chat" (jump-to-message), caption overlay. Videos: inline player,
  PiP, playback speed 0.5–2×. Esc/back closes.
- Voice/video-note player (P1): waveform scrubbing, 1×/1.5×/2× speed, continues
  playing in a mini-bar while navigating; video notes autoplay muted when visible.

### 8.4 Stickers, GIFs, emoji (P1)

- **F-MEDIA-10/11 Stickers**: picker tabs = recents + installed sets (order
  user-defined). Sets: name ≤ 64, ≤ **120 items**; created by uploading conforming
  WebPs and assigning ≥ 1 emoji per sticker; shareable via set link; any member can
  install. Sticker messages have `type: sticker`, no caption.
- **F-MEDIA-12 GIFs**: saved-GIFs collection (cap 200, LRU); GIF tab in picker;
  sending posts the looping MP4 with `type: gif`.
- **F-MEDIA-13/14 Emoji & custom emoji**: full Unicode picker (search, categories,
  skin-tone persistence, recents). Custom emoji are Stickers with
  `kind = custom_emoji`, usable inline (as `custom_emoji` entities) and as reactions;
  render at text height (~1.25 em).

---

## 9. GRP — Groups

### 9.1 Behavior specs

**F-GRP-1 Create.** Title 1–128 chars + optional initial members (≤ 199 besides the
creator). Creator becomes `owner`. Posts a "created the group" service message.

**F-GRP-2 Add members.** Permission-gated (`can_add_members` — default **on** for
members). Adding > 200th member: `MEMBER_LIMIT_REACHED`. Newly added members see
history from `seq` 1 (full history visible; simple model at our scale). Service
message per addition; the added user's sessions get `chat.created`.

**F-GRP-3/12 Invite links.** P0: one primary link per group (rotatable by
`can_manage_links`). P1: multiple named links, each with optional expiry and usage
limit **1–200 uses**. Join via link shows a preview card (title, avatar, member
count) + "Join". Expired/exhausted: "This invite link is no longer valid." Revoking a
link never removes members who used it.

**F-GRP-4/14 Leave & ownership transfer.** Any admin/member leaves instantly (service
message). An **owner must transfer ownership first** — leave is blocked with "Transfer
ownership before leaving." Transfer (P1): pick target member → re-enter password →
target becomes `owner`, previous owner becomes `admin`.

**F-GRP-5/6/7 Roles & permissions.** Roles: `owner` / `admin` / `member`; exactly one
owner. Admins carry per-admin flags; members are governed by group-default flags;
per-member restriction overrides arrive with F-ADMIN-2 (P2) and may only *reduce*
defaults. Changing roles/permissions fans out `chat.member_updated` and takes effect
immediately (including for connected sessions' composers).

**F-GRP-8 Kick.** `can_ban_members` required. Kicked users lose access instantly
(`chat.member_removed`; open sockets leave the room server-side); the chat disappears
from their list. P0 kick does **not** prevent rejoin via a valid link (bans are
F-ADMIN-1, P2).

**F-GRP-9 Member list.** In chat info: paginated (cursor, 50/page), owner + admins
first (with custom rank labels ≤ 16 chars, P1), then members by recency of presence;
search by name/username; per-row actions per permission matrix.

**F-GRP-10/11 Info & avatar.** Title ≤ 128, description ≤ 512, avatar like user
avatars (§5.2). Changes post service messages and `chat.updated`.

**F-GRP-13 Slow mode (P1).** Values: **10 s / 30 s / 1 m / 5 m / 15 m / 1 h**; owner +
admins are exempt. The composer shows a live countdown timer and blocks send;
server enforces regardless (`SLOW_MODE_ACTIVE`).

**F-GRP-15 Service messages.** Centered, gray, non-forwardable; types: `created`,
`member_added`, `member_left`, `member_removed`, `title_changed`, `avatar_changed`,
`message_pinned`, `auto_delete_changed`, `ownership_transferred`, plus channel/call
variants. They occupy a normal `seq` and count as unread (§3.3) but never push (§11.2).

### 9.2 Group permission matrix (canonical)

Legend: ✅ always · ⛳ *flag* = allowed iff that flag is set (per-admin flag for admins;
group-default flag for members) · ❌ never. Flags are the canonical names from
foundation §4.2.9.

| Action | Owner | Admin | Member |
|---|---|---|---|
| Send text messages | ✅ | ✅ | ⛳ `can_send_messages` (default on) |
| Send media/stickers/GIFs/polls | ✅ | ✅ | ⛳ `can_send_media` (default on) |
| Add members | ✅ | ✅ | ⛳ `can_add_members` (default on) |
| Pin/unpin messages | ✅ | ⛳ `can_pin_messages` | ⛳ `can_pin_messages` (default off) |
| Edit group title/description/avatar | ✅ | ⛳ `can_change_info` | ⛳ `can_change_info` (default off) |
| Edit own messages (48 h) | ✅ | ✅ | ✅ |
| Delete own messages for everyone (48 h) | ✅ | ✅ | ✅ |
| Delete anyone's message (no window) | ✅ | ⛳ `can_delete_messages` | ❌ |
| Remove (kick) members | ✅ | ⛳ `can_ban_members` | ❌ |
| Ban members / manage ban list (P2) | ✅ | ⛳ `can_ban_members` | ❌ |
| Restrict members (P2, F-ADMIN-2) | ✅ | ⛳ `can_ban_members` | ❌ |
| Manage invite links | ✅ | ⛳ `can_manage_links` | ❌ |
| Change default member permissions | ✅ | ⛳ `can_ban_members` | ❌ |
| Set slow mode / auto-delete timer | ✅ | ⛳ `can_ban_members` / `can_change_info` | ❌ |
| Promote member to admin / edit admin flags | ✅ | ❌ | ❌ |
| Demote admin | ✅ | ❌ | ❌ |
| Start/manage group calls (P2) | ✅ | ⛳ `can_manage_calls` | ❌ |
| Post in channel (§10) | ✅ | ⛳ `can_post` | ❌ (n/a) |
| Transfer ownership | ✅ | ❌ | ❌ |
| Delete group for everyone | ✅ | ❌ | ❌ |
| Leave group | ❌ (must transfer first) | ✅ | ✅ |
| View member list | ✅ | ✅ | ✅ |

Enforcement is **server-side always**; the client additionally hides/disables
unavailable actions. An admin may never act on the owner or on admins they didn't
promote-equal (simple rule: admins cannot kick/restrict other admins or the owner;
only the owner modifies admins).

### 9.3 Errors & edge cases

- Owner demotes the last admin: fine (owner remains). Owner attempts to leave with no
  transfer: blocked (F-GRP-4).
- Two admins kick each other concurrently: both requests validate against current
  roles; the first commit wins, second gets `FORBIDDEN`.
- Permission revoked while typing: send fails `FORBIDDEN`; composer swaps to the
  read-only banner "You can't send messages here."
- Group deleted by owner: all members receive `chat.updated` (deleted) and the chat
  becomes read-only tombstone for 30 days, then purged.

---

## 10. CHAN — Channels (P1)

- **F-CHAN-1/6**: creation like groups; subscribers get role `member` but **cannot
  post** — posting requires admin with `can_post`. Admin flag set for channels also
  covers editing others' posts (`can_change_info`) and managing subscribers
  (`can_ban_members`).
- **F-CHAN-2**: join via invite link or global search (channels toggled discoverable
  by their owner; default off). Leaving = unsubscribe, no service message.
- **F-CHAN-3**: posts render under the **channel identity** (name + avatar). Optional
  "sign posts" setting appends the author's name in small print.
- **F-CHAN-4**: a linked discussion group mirrors each post (auto-forward); "💬 {n}
  comments" under the post opens the thread (F-MSG-21) rooted at the mirrored message.
- **F-CHAN-5**: unique per-user view counting — a post is "viewed" when it stays in a
  subscriber's viewport ≥ 1 s; counted once per user; batched to the server (max 1
  batch/5 s); displayed with the post (👁 count) instead of read checks.
- No typing indicators, no read receipts, no presence exposure in channels.
- Notification default for channels: **muted off** (i.e., notify) but every channel
  shows a one-tap mute button in its header.

---

## 11. NOTIF — Notifications

### 11.1 Surfaces

| Surface | When | Content |
|---|---|---|
| Web Push (F-NOTIF-1) | user has **zero connected WS sessions** (any connected session suppresses push; in-app handles it) | title = sender (or "{sender} @ {group}"), body = text/media placeholder, chat avatar icon; tap opens the chat. Collapsed per chat via notification `tag = chat_id`: newer replaces older, body becomes "{n} new messages" when > 1 unseen. |
| In-app toast (F-NOTIF-2) | app open & focused, event in a **different** chat | Top-right toast (desktop) / top banner (mobile), 4 s, tap to open chat. |
| Sound | per decision table | Single notification sound; per-chat & global sound toggles. |
| Title & app badge (F-NOTIF-6) | always | `(n) Pigeon` tab title + Badging API per §3.3. |

### 11.2 Notification decision table (F-NOTIF-3/4/5/7, F-MSG-20)

Evaluated **top-down, first match wins**, per recipient, per message:

| # | Condition | Push | Toast | Sound | Badge/unread |
|---|---|---|---|---|---|
| 1 | Sender is the recipient (own message from any session) | ❌ | ❌ | ❌ | ❌ (marks read) |
| 2 | Recipient has **blocked** the sender | ❌ | ❌ | ❌ | ✅ |
| 3 | Message is a **service message** | ❌ | ❌ | ❌ | ✅ |
| 4 | Message sent **silent** (F-MSG-20) | ❌ | ❌ | ❌ | ✅ |
| 5 | Message **mentions or replies to** recipient (bypasses mutes) | ✅* | ✅* | ✅ | ✅ + `@` badge |
| 6 | Chat **muted** (per-chat), or global toggle for this chat type off (F-NOTIF-3) | ❌ | ❌ | ❌ | ✅ (gray badge) |
| 7 | Recipient viewing **this chat** in a focused session | ❌ | ❌ | ❌ | ❌ (auto-read §3.3) |
| 8 | Default (unmuted, not viewing) | ✅* | ✅* | ✅ if sound on | ✅ |

\* Push only when no WS session is connected (§11.1); toast only when a session is
focused. Rows 5–8: push respects **preview privacy** (F-NOTIF-4) — when enabled, title
"Pigeon", body "New message" (no sender, no text). Reactions to own messages notify at
row 8 priority ("{name} reacted ❤ to your message") — never bypass mutes.

**Mute durations (F-NOTIF-5):** 1 h / 8 h / forever; stored as `muted_until`
(`infinity` for forever); expiry is evaluated lazily (no unmute event needed).

### 11.3 Push mechanics

- One PushSubscription per session (VAPID). Created after an explicit in-app prompt
  (never the raw browser prompt first — a pre-prompt explains value; declining
  suppresses re-ask for 30 days).
- Delivery: BullMQ queue; enqueue < 5 s after message persist (foundation §7).
  Expired/410 subscriptions are pruned; the session gets a "notifications disabled"
  hint on next connect.
- Service worker click handler: focuses an existing tab if present, else opens
  `/chats/{chat_id}`.

---

## 12. SRCH — Search

### 12.1 Scope & backend

PostgreSQL FTS (deviation D11): `tsvector` over message text with `simple` + `unaccent`
configuration (multilingual friend group; no stemming surprises). Indexed per message;
searches are always scoped to **chats the user is a member of** and exclude: messages
deleted for everyone, the user's MessageHides, messages ≤ `cleared_up_to_seq`, and
unpublished scheduled messages. Query length ≤ **256 chars**; min **2 chars** for FTS
(1 char OK for chat-list filter); debounce 300 ms; rate 30 queries/min.

### 12.2 Query operators

Parsed via `websearch_to_tsquery` semantics:

| Operator | Meaning |
|---|---|
| `word1 word2` | AND (both present) |
| `"exact phrase"` | phrase match |
| `word1 OR word2` | either |
| `-word` | exclusion |
| trailing token | prefix-matched (`tok:*`) so results appear while typing |
| `from:@username` | (P1, F-SRCH-4) restrict to sender; also settable via UI chip |

UI filter chips (P1, F-SRCH-4): **Media / Files / Links / Voice / Music** (attachment
`kind`-based) combinable with text and `from:`.

### 12.3 Behaviors

**F-SRCH-1 In-chat search (P0).** Search icon in chat header → inline search bar.
Results ordered **reverse-chronologically (by `seq` desc)** — no relevance ranking
in-chat (matches Telegram). Bar shows "{i} of {n}"; up/down arrows navigate matches,
each navigation jump-to-message with the match term highlighted in the bubble. Empty:
"No messages found." Calendar button opens jump-to-date (F-SRCH-5, §3.4).

**F-SRCH-2 Chat list search (P0).** Filter-as-you-type over the local Dexie cache:
chat titles, contact names/aliases, @usernames; supplemented by server prefix lookup
(F-USER-7) for instance users not yet cached. Sections: **Chats**, **Users**. 1-char
minimum.

**F-SRCH-3 Global search (P1).** Search screen with sections, each independently
paginated (20/section):

1. **Chats & contacts** — prefix match on title/name/@username; ranked: exact
   @username → prefix on name → substring; ties by recent activity.
2. **Messages** — FTS across all member chats; ranked by
   `ts_rank_cd × exp(−age_days / 30)` (relevance decayed with 30-day half-life-ish
   weighting); each hit rendered with chat context and snippet (`ts_headline`).
3. **Public** — discoverable channels/groups (§10) by title prefix.

**F-SRCH-5 Jump to date (P1).** Per §3.4.

### 12.4 Edge cases

- Search hits inside albums/media match captions; hit preview shows the thumbnail.
- Edited messages are re-indexed on edit; deleted messages drop out immediately.
- Offline: in-chat search falls back to a Dexie substring scan over cached messages
  with the banner "Offline — searching downloaded messages only."

---

## 13. SET — Settings & Personal Data

### 13.1 Behavior specs

**F-SET-1 Theme.** Light / Dark / System (default System); instant apply, persisted
per user (server-side, synced across sessions) and cached locally for pre-login paint.
All UI (including media viewer and scrollbars) must be dual-theme.

**F-SET-2 PWA & offline shell.** Installable (manifest + service worker). Precached
app shell; runtime caching: last 50 chats' metadata + last 200 messages each in Dexie,
media thumbs LRU. Offline capabilities: read cached chats, compose text (outbox §3.1),
change local settings. Not available offline: media upload, search (except §12.4
fallback), profile edits. Initial load budget: NFR-6 (p75 < 2.5 s on 4G) — enforced via
route-level code splitting; initial JS ≤ 250 KiB gzip.

**F-SET-3 Blocked users.** List with unblock buttons; blocking effects per §5.2.

**F-SET-4 Account deletion.** Flow: password re-auth → type username to confirm →
account enters a **7-day grace period** (all sessions revoked; logging in during grace
cancels deletion with a confirmation prompt). After grace: soft-delete per foundation
§4.2.12 — profile anonymized to "Deleted Account", credentials purged, avatar/media
profile objects deleted; messages remain unless individually deleted. Irreversible
after grace; the email/username become reusable.

**F-SET-5 Privacy (P1).** Settings: *Who sees my last seen* / *my profile photo* /
*who can add me to groups* — each `everyone | contacts | nobody`. Last-seen rule of
reciprocity: choosing `nobody`/`contacts` also hides others' last seen from you
(shows "recently"). Group-add restriction: excluded users get "‘{name}’ can't be added
to groups" and may be sent an invite link instead.

**F-SET-6 Storage (P1).** Shows Dexie + cached-media usage total and per chat;
actions: clear media cache, clear all local data (forces full resync); media cache cap
slider 256 MiB–4 GiB (default 1 GiB, LRU eviction).

**F-SET-7 Data export (P2).** Self-service export job (JSON + media files of own
messages and profile) prepared async; download link valid 48 h; rate 1 export/7 d.

---

## 14. P2 Modules (light): CALL, BOT, STORY, ADMIN

Behavioral anchors only; full FSD coverage lands with the P2 spec revision.

### 14.1 CALL (F-CALL-1..8)

1:1 and group calls via self-hosted LiveKit. Ring flow: caller `POST /api/v1/calls` →
callee sessions get `call.ringing` (full-screen ring UI + push wake-up); **45 s ring
timeout** → missed. Accept joins the LiveKit room (token minted server-side); decline
fans out `call.declined`. Group calls attach to a group chat (`can_manage_calls` to
start), ≤ 30 video participants, speaker/grid layouts, screen share (one presenter at
a time; presenter swap on request). Every call ends with a `type: call` message row
(missed/declined/duration) rendering in the chat (F-CALL-6). In-call controls: mute,
camera, device pickers, participant list with admin mute-others.

### 14.2 BOT (F-BOT-1..6)

Bots are Users with `is_bot = true`, created by instance admins, owned by a human.
Token: `bot{user_short_id}:{32-char secret}`, shown once. API subset at
`/api/v1/bot/<token>/<method>`: `getMe`, `sendMessage`, `editMessage`, `deleteMessage`,
`getUpdates` (long-poll) — webhook alternative with secret header, retry ×5 exponential
backoff 1 s→5 min. Commands (`/name` ≤ 32 chars + description ≤ 256) power the `/`
autocomplete menu. Inline keyboards: ≤ 8 rows × 8 buttons, callback payload ≤ 64
bytes; callback answers can toast or edit the message. Privacy mode default **on** in
groups (bot sees only commands/mentions/replies to it). Rate: 30 req/s per bot,
20 msg/min per chat.

### 14.3 STORY (F-STORY-1..5)

Photo/video (≤ 60 s) stories, expiry exactly 24 h from post. Story rings atop the chat
list (unviewed = accent ring), tap-through viewer with per-story progress bars,
tap-left/right navigation, pause on hold. Author sees viewers list (who + when) and
received emoji reactions; viewers can react (one emoji, changeable) or reply (becomes
a 1:1 message quoting the story). Expired stories are hard-deleted (media purged
within 24 h of expiry). No screenshots detection (web platform limitation — documented,
not promised).

### 14.4 ADMIN (F-ADMIN-1..7)

Group bans (kick + rejoin block + banned list with unban), member restrictions
(read-only / no-media, optional expiry), report flow (reason categories: spam, abuse,
other + comment ≤ 512), instance-admin review queue (dismiss / delete content /
suspend user), instance user administration (suspend → `ACCOUNT_SUSPENDED` on login,
reactivate, delete), append-only AuditLog for all of the above, and per-group "Recent
actions" (last 48 h of admin actions) visible to that group's admins.

---

## 15. Open Questions

1. **"Delivered" state.** Early lifecycle sketches included a `delivered` state between
   sent and read. Foundation D10 removes it; this FSD follows D10 (✓ sent / ✓✓ read).
   Confirm the checkmark semantics in the PRD copy review so users aren't told ✓✓ means
   "delivered".
2. **Permission flag granularity.** The canonical flag set (foundation §4.2.9) has no
   dedicated flag for managing *default member permissions*, *slow mode*, or
   *auto-delete*. This FSD maps them to `can_ban_members` / `can_change_info` (§9.2).
   Propose a `can_manage_permissions` flag in foundation v0.2 for cleaner semantics.
3. **Typing action variants.** `chat.typing` carries only `is_typing`; Telegram parity
   for P1 (recording voice, uploading media indicators) needs an optional `action`
   field — proposed as a doc 09 extension for P1.
4. **`around_seq` parameter.** Foundation §6.2 names only `before_seq`/`after_seq`;
   jump-to-message/unread/date (§3.4) assumes doc 08 adds `around_seq`. Alternative is
   two paired requests; `around_seq` is strongly preferred.
5. **Discoverability flag.** F-SRCH-3 mentions "public chats" but no discoverability
   attribute exists on Chat; this FSD assumes a `chats.is_discoverable` column
   (owner-toggled, default off) added at ERD level (doc 07).
6. **Album captions.** Modeling an album as one Message (per foundation §4/glossary)
   yields a single caption per album, unlike Telegram's per-item captions. Accepted as
   a P0/P1 simplification; revisit only if users complain.
7. **`@all` / broadcast mentions.** Deliberately unsupported (§7.7) despite the small
   scale; confirm with the PRD owner that this is acceptable for P0.
8. **Kick vs ban gap in P0.** Kicked members can rejoin via a still-valid invite link
   until bans land in P2 (§9.1 F-GRP-8). Operationally acceptable for a trusted
   instance, but worth stating in the PRD.

---

*End of FSD v0.1.*
