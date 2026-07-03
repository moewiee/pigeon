# Foundation & Conventions

| Field   | Value  |
|---------|--------|
| Version | 0.1    |
| Status  | Draft  |
| Date    | 2026-07-03 |
| Product | Pigeon |
| Owner   | Lead Architect |
| Audience | All document authors (docs 01–14, api/openapi.yaml) |

> **How to use this document.** This is the canonical foundation for the entire Pigeon
> documentation set. Fourteen other documents are written against it **in parallel**.
> Every name, ID, number, and convention defined here is **binding**: copy entity names,
> F-IDs, event names, limits, and SLO figures **verbatim**. If you believe something here
> is wrong, raise a change request against this document — do not silently deviate.
> Section 10 defines which document owns which content.

---

## 1. Product Definition & Context

**Pigeon** is a self-hosted, web-only clone of Telegram Web for a single private friend
group. It replicates the Telegram Web experience and feature set as closely as practical,
delivered in phases P0–P3, while deliberately simplifying the parts of Telegram that only
make sense at global scale (see §2).

| Dimension | Value |
|---|---|
| Audience | ~30 trusted friends on one self-hosted instance |
| Trust model | Invite-only registration; all members are personally known to the operator |
| Group sizes | Typical 20–30 members; **hard design cap 200 members per chat** |
| Concurrency | Realistic peak ~100 concurrent WebSocket connections |
| Clients | Responsive web app (desktop + mobile browser), installable as a PWA; **no native apps** |
| Deployment | Single VPS (target 8 vCPU / 16 GB RAM), Docker Compose, Caddy TLS |
| Phasing | P0 core messaging → P1 rich messaging → P2 advanced (calls, stories, bots) → P3 roadmap-only parity extras |

Scale consequences (binding design assumptions for all docs): a modular monolith on one
VPS is sufficient; no sharding, no multi-region, no horizontal autoscaling. All capacity
figures, SLOs (§9), and limits (§8.8) assume this envelope.

---

## 2. Deliberate Deviations from Real Telegram

These deviations are **intentional** and must be documented consistently wherever relevant.

| # | Deviation | Pigeon approach | One-line rationale |
|---|---|---|---|
| D1 | No MTProto | Standard HTTPS + WSS over TLS (REST + Socket.IO) | A custom binary protocol buys nothing at 30 users and costs enormous complexity. |
| D2 | No SMS/phone auth | Username/email + password + invite codes; optional TOTP 2FA | No SMS gateway dependency or cost; invite codes fit a closed friend group. |
| D3 | E2EE secret chats deferred to P3 (roadmap only) | TLS in transit, encryption at rest on a trusted self-hosted server; X3DH + Double Ratchet documented as roadmap | The server operator is a trusted friend; E2EE is high-effort and deferred, not abandoned. |
| D4 | No Premium, payments, ads, or crypto | Feature-flagged out entirely; payments appear only as a P3 roadmap note | No commercial dimension exists in a private instance. |
| D5 | Single region, single instance | One VPS, one Postgres, one MinIO | Telegram's multi-DC architecture is meaningless for ~30 users. |
| D6 | Group cap 200 (Telegram: 200,000) | Hard limit enforced at API level | Keeps fan-out, membership queries, and UI trivial at our scale. |
| D7 | No native apps | PWA (installable, push-capable, offline shell) | One codebase; modern PWAs cover the desktop + mobile need. |
| D8 | Bot API is a *subset*, not wire-compatible | Pigeon-native bot HTTP API modeled after Telegram's (webhooks, commands, inline keyboards) | Full Telegram Bot API compatibility is out of scope; the subset covers friend-group use. |
| D9 | Stickers/GIFs are instance-hosted uploads | Users upload their own sticker sets and GIFs to MinIO; no Telegram catalog access | Telegram's content catalogs are proprietary; self-hosting keeps everything on-instance. |
| D10 | Message delivery states are **sent → read** | No separate "delivered" state (no double-check distinction) in P0 | With WS fan-out + read markers, a delivered state adds complexity for little value at this scale. |
| D11 | Search via PostgreSQL FTS | No dedicated search cluster (no Elasticsearch) | Postgres FTS comfortably handles a friend group's message volume. |

---

## 3. Feature Inventory (Master List)

This is the **master feature list**. Every PRD feature, SRS requirement (FR), use case
(UC), and test case (TC) must trace back to exactly these F-IDs. IDs are stable and dense
(no gaps); never renumber. Total: **142 features**.

### 3.1 AUTH — Authentication & Sessions

| F-ID | Feature | Description | Phase |
|---|---|---|---|
| F-AUTH-1 | Invite-code registration | Create an account with username, email, password, and a valid invite code. | P0 |
| F-AUTH-2 | Login | Authenticate with username-or-email + password; issues access + refresh tokens. | P0 |
| F-AUTH-3 | Logout | Terminate the current session and revoke its refresh token. | P0 |
| F-AUTH-4 | Token refresh & rotation | Short-lived access JWT refreshed via rotating refresh token (reuse detection). | P0 |
| F-AUTH-5 | TOTP 2FA enrollment | Enable/disable TOTP (RFC 6238) with QR provisioning and one-time recovery codes. | P0 |
| F-AUTH-6 | TOTP 2FA login challenge | Second-factor step during login when 2FA is enabled. | P0 |
| F-AUTH-7 | Password change | Change password while logged in (re-auth required; other sessions optionally revoked). | P0 |
| F-AUTH-8 | Password reset via email | Time-limited emailed reset link flow. | P0 |
| F-AUTH-9 | Multi-session support | Be logged in on multiple devices/browsers concurrently (max 10 sessions). | P0 |
| F-AUTH-10 | Session management | List active sessions (device, IP, last active) and revoke any or all others. | P0 |
| F-AUTH-11 | Brute-force protection | Rate limits + temporary lockout on repeated failed logins per account/IP. | P0 |
| F-AUTH-12 | Invite code management | Instance admins create/revoke invite codes with expiry and usage limits. | P0 |

### 3.2 USER — Users, Profiles, Contacts, Presence

| F-ID | Feature | Description | Phase |
|---|---|---|---|
| F-USER-1 | User profile | Display name, unique @username, bio; viewable by all instance members. | P0 |
| F-USER-2 | Profile avatar | Upload/replace/remove a profile photo (auto-thumbnailed). | P0 |
| F-USER-3 | Add/remove contacts | Maintain a personal contact list of other instance users. | P0 |
| F-USER-4 | Contact list | Browse contacts with presence, sorted by name/last seen. | P0 |
| F-USER-5 | Presence (online/offline) | Real-time online status derived from active WS connections. | P0 |
| F-USER-6 | Last seen | "Last seen at HH:MM" timestamp when offline, subject to privacy settings. | P0 |
| F-USER-7 | User lookup by username | Find any instance user by exact/prefix @username match. | P0 |
| F-USER-8 | Block/unblock users | Blocked users cannot message you or see your presence. | P0 |
| F-USER-9 | Profile customization | Accent color, extended bio/links, profile decoration options. | P1 |

### 3.3 CHAT — Chat List & Per-Chat State

| F-ID | Feature | Description | Phase |
|---|---|---|---|
| F-CHAT-1 | Chat list | Live-updating list of chats with last-message preview, time, badges. | P0 |
| F-CHAT-2 | Open/create private chat | Start a 1:1 chat with any contact or looked-up user (idempotent). | P0 |
| F-CHAT-3 | Unread counters | Per-chat unread count and unread-mention badge; total in PWA app badge. | P0 |
| F-CHAT-4 | Pin/unpin chats | Pin up to 5 chats to the top of the chat list. | P0 |
| F-CHAT-5 | Drafts | Per-chat drafts (incl. reply target) synced across all sessions. | P0 |
| F-CHAT-6 | Per-chat mute & notification overrides | Mute a chat (1h/8h/forever) and override global notification settings. | P0 |
| F-CHAT-7 | Clear history / delete chat | Clear own history or delete the chat (for me; for both in 1:1). | P0 |
| F-CHAT-8 | Mark chat read/unread | One-tap mark-as-read; manual unread flag. | P0 |
| F-CHAT-9 | Chat folders | User-defined folders (tabs) with include/exclude rules and manual membership. | P1 |
| F-CHAT-10 | Archived chats | Move chats to a collapsed Archive section; auto-unarchive on mention. | P1 |
| F-CHAT-11 | Saved Messages | Personal self-chat for notes and bookmarked forwards. | P1 |
| F-CHAT-12 | Per-chat auto-delete timer | Messages auto-delete for everyone after 24h/7d/31d/custom. | P1 |
| F-CHAT-13 | Shared media gallery | Per-chat tabs for media, files, links, voice, and music. | P1 |

### 3.4 MSG — Messages

| F-ID | Feature | Description | Phase |
|---|---|---|---|
| F-MSG-1 | Text messages | Send/receive plain-text messages with optimistic send and server ack. | P0 |
| F-MSG-2 | Rich text formatting | Bold, italic, underline, strikethrough, spoiler, monospace, links via entity ranges. | P0 |
| F-MSG-3 | Ordering & gap recovery | Per-chat monotonic `seq`; clients detect and backfill gaps after reconnect. | P0 |
| F-MSG-4 | Infinite history | Cursor-paginated scrollback to the first message of any chat. | P0 |
| F-MSG-5 | Replies | Reply to a specific message with quoted preview and jump-to-original. | P0 |
| F-MSG-6 | Forwards | Forward one or many messages (≤100) to other chats, with origin attribution. | P0 |
| F-MSG-7 | Edits | Edit own messages within 48 h; "edited" label; realtime propagation. | P0 |
| F-MSG-8 | Delete for me | Hide a message locally (persisted per user across sessions). | P0 |
| F-MSG-9 | Delete for everyone | Remove a message for all members within 48 h (admins: always). | P0 |
| F-MSG-10 | Reactions | One emoji reaction per user per message; live counts; who-reacted list. | P0 |
| F-MSG-11 | Read receipts | Per-user read markers (`last_read_seq`); read state shown for own messages. | P0 |
| F-MSG-12 | Mentions | @username mentions with autocomplete, highlight, and unread-mention badge. | P0 |
| F-MSG-13 | Pin message | Pin a single message per chat with a pinned banner. | P0 |
| F-MSG-14 | Link previews | Server-fetched Open Graph previews rendered under messages; toggleable per message. | P0 |
| F-MSG-15 | Typing indicators | "X is typing…" per chat, throttled, auto-expiring. | P0 |
| F-MSG-16 | Multiple pinned messages | Pin up to 100 messages per chat with a cycling pinned bar and pinned-messages view. | P1 |
| F-MSG-17 | Polls | Anonymous/public polls, single or multiple choice, close/retract vote. | P1 |
| F-MSG-18 | Quizzes | Quiz-mode polls with one correct answer and explanation text. | P1 |
| F-MSG-19 | Scheduled messages | Compose now, deliver at a chosen time; view/edit/cancel scheduled queue. | P1 |
| F-MSG-20 | Silent messages | Send without triggering recipient notifications. | P1 |
| F-MSG-21 | Threads / comments | Reply threads on group messages and channel posts with per-thread unread state. | P1 |
| F-MSG-22 | Location sharing | Share a static map point (lat/lon) as a message. | P2 |
| F-MSG-23 | Contact sharing | Share an instance user's contact card as a message. | P2 |
| F-MSG-24 | Message translation hooks | Pluggable translate-message action calling a configurable external translation endpoint. | P2 |
| F-MSG-25 | E2EE secret chats | 1:1 E2EE chats (X3DH + Double Ratchet); design roadmap only. | P3 |

### 3.5 MEDIA — Media, Files & Expressive Content

| F-ID | Feature | Description | Phase |
|---|---|---|---|
| F-MEDIA-1 | Photo messages | Send photos (auto-compressed to ≤2560 px, or original as file) with captions. | P0 |
| F-MEDIA-2 | Video messages | Send videos with server-side thumbnail + H.264/AAC MP4 transcode for playback. | P0 |
| F-MEDIA-3 | File/document messages | Send any file up to 2 GiB with name, size, mime icon, and download. | P0 |
| F-MEDIA-4 | Albums | Group 2–10 photos/videos into one album message with a collage layout. | P0 |
| F-MEDIA-5 | Chunked resumable uploads | 8 MiB chunked uploads with resume, progress, and cancel. | P0 |
| F-MEDIA-6 | Thumbnails & blurhash | Server-generated thumbnails and blurhash placeholders for instant rendering. | P0 |
| F-MEDIA-7 | Media viewer | Full-screen lightbox with zoom, swipe, download, and jump-to-message. | P0 |
| F-MEDIA-8 | Voice messages | Record and send Opus voice notes (≤30 min) with waveform and playback speed. | P1 |
| F-MEDIA-9 | Video messages (round) | Record circular video notes (≤60 s, 384×384). | P1 |
| F-MEDIA-10 | Stickers | Send WebP stickers from installed sets; sticker picker with recents. | P1 |
| F-MEDIA-11 | Custom sticker sets | Create, name, and share instance-hosted sticker sets (≤120 stickers). | P1 |
| F-MEDIA-12 | GIFs | Send GIFs (auto-converted to looping MP4); saved-GIFs collection. | P1 |
| F-MEDIA-13 | Emoji picker | Full Unicode emoji picker with search, categories, skin tones, recents. | P1 |
| F-MEDIA-14 | Custom emoji | Instance-hosted custom emoji usable inline in messages and reactions. | P1 |

### 3.6 GRP — Groups

| F-ID | Feature | Description | Phase |
|---|---|---|---|
| F-GRP-1 | Create group | Create a group chat with title and initial members. | P0 |
| F-GRP-2 | Add members | Members with permission add other users (≤200 total). | P0 |
| F-GRP-3 | Join via invite link | Join a group through its invite link. | P0 |
| F-GRP-4 | Leave group | Leave at any time; owner must transfer ownership first. | P0 |
| F-GRP-5 | Roles | Owner / admin / member role hierarchy per chat. | P0 |
| F-GRP-6 | Granular admin permissions | Per-admin permission flags (§5.4) e.g. delete messages, ban, pin, edit info. | P0 |
| F-GRP-7 | Default member permissions | Group-wide defaults for what plain members may do (send media, add members, pin…). | P0 |
| F-GRP-8 | Remove (kick) members | Admins with permission remove members. | P0 |
| F-GRP-9 | Member list | Paginated member list with roles, presence, and admin badges. | P0 |
| F-GRP-10 | Edit group info | Change title and description (permission-gated). | P0 |
| F-GRP-11 | Group avatar | Set/change/remove a group photo. | P1 |
| F-GRP-12 | Invite links with expiry/usage limits | Multiple named links per group, each with optional expiry and max-use count. | P1 |
| F-GRP-13 | Slow mode | Enforce per-member send interval (10s–1h) in a group. | P1 |
| F-GRP-14 | Ownership transfer | Owner hands the owner role to another member. | P1 |
| F-GRP-15 | Service messages | Inline system messages: created, joined, left, title changed, pinned, etc. | P0 |

### 3.7 CHAN — Channels (Broadcast)

| F-ID | Feature | Description | Phase |
|---|---|---|---|
| F-CHAN-1 | Create channel | One-to-many broadcast chat where only admins post. | P1 |
| F-CHAN-2 | Subscribe/unsubscribe | Users join/leave channels via link or search. | P1 |
| F-CHAN-3 | Post as channel | Posts display the channel identity, not the author (optional signatures). | P1 |
| F-CHAN-4 | Discussion group link | Attach a group to a channel; posts mirror there for comments (threads, F-MSG-21). | P1 |
| F-CHAN-5 | Post view counts | Per-post unique view counter. | P1 |
| F-CHAN-6 | Channel admin roles | Channel-specific admin permissions (post, edit others' posts, manage subscribers). | P1 |
| F-CHAN-7 | Live broadcasts | Video streaming / live broadcasts in channels; roadmap only. | P3 |

### 3.8 CALL — Voice & Video Calls (WebRTC via LiveKit)

| F-ID | Feature | Description | Phase |
|---|---|---|---|
| F-CALL-1 | 1:1 voice calls | Private voice call between two users. | P2 |
| F-CALL-2 | 1:1 video calls | Private video call with camera toggle. | P2 |
| F-CALL-3 | Group voice calls | Multi-party voice rooms attached to a group chat. | P2 |
| F-CALL-4 | Group video calls | Multi-party video with speaker/grid layouts (≤30 participants). | P2 |
| F-CALL-5 | Screen sharing | Share a screen/window/tab in any call. | P2 |
| F-CALL-6 | Call history | Call log entries rendered as messages (missed/declined/duration). | P2 |
| F-CALL-7 | Ringing & call notifications | Incoming-call ring screen across sessions + push wake-up. | P2 |
| F-CALL-8 | In-call controls | Mute, camera on/off, device selection, participant management. | P2 |

### 3.9 NOTIF — Notifications

| F-ID | Feature | Description | Phase |
|---|---|---|---|
| F-NOTIF-1 | Web push notifications | VAPID Web Push per subscribed session, delivered when the user is offline/unfocused. | P0 |
| F-NOTIF-2 | In-app notifications | Toasts + title/badge updates for events in unfocused chats while the app is open. | P0 |
| F-NOTIF-3 | Global notification settings | Master toggles for private chats, groups, channels; sound on/off. | P0 |
| F-NOTIF-4 | Notification preview privacy | Option to hide message text/sender in push previews. | P0 |
| F-NOTIF-5 | Mute durations | 1 hour / 8 hours / forever mute options (global and per chat). | P0 |
| F-NOTIF-6 | App badge counts | Unread total on the PWA icon via Badging API. | P0 |
| F-NOTIF-7 | Silent delivery | Suppress notification for silent messages (F-MSG-20). | P1 |

### 3.10 SRCH — Search

| F-ID | Feature | Description | Phase |
|---|---|---|---|
| F-SRCH-1 | In-chat message search | Full-text search within one chat with match navigation. | P0 |
| F-SRCH-2 | Chat list search | Filter chat list by chat title / contact name / @username. | P0 |
| F-SRCH-3 | Global search | Search messages across all chats plus users and public chats, ranked. | P1 |
| F-SRCH-4 | Search filters | Filter results by type: media, files, links, voice, and by sender. | P1 |
| F-SRCH-5 | Jump to date | Calendar navigation to a chat's messages on a given date. | P1 |

### 3.11 SET — Settings & Personal Data

| F-ID | Feature | Description | Phase |
|---|---|---|---|
| F-SET-1 | Dark/light theme | Theme toggle + follow-system, persisted per user. | P0 |
| F-SET-2 | PWA install & offline shell | Installable app with service worker; cached shell and recent chats readable offline. | P0 |
| F-SET-3 | Blocked users management | Settings page listing and unblocking blocked users. | P0 |
| F-SET-4 | Account deletion | Self-service account deletion with grace period and data purge. | P0 |
| F-SET-5 | Privacy settings | Control who sees last seen, profile photo, and who can add you to groups. | P1 |
| F-SET-6 | Storage & cache management | View and purge local Dexie/media cache; per-chat media usage. | P1 |
| F-SET-7 | Personal data export | Machine-readable export (JSON + media) of own messages and profile. | P2 |

### 3.12 BOT — Bots & Automation

| F-ID | Feature | Description | Phase |
|---|---|---|---|
| F-BOT-1 | Bot accounts | Admin-created bot users with API tokens, owned by a human user. | P2 |
| F-BOT-2 | Bot HTTP API subset | Telegram-style methods: sendMessage, editMessage, getUpdates, etc. | P2 |
| F-BOT-3 | Webhooks | Push updates to a bot's HTTPS endpoint with retry and secret verification. | P2 |
| F-BOT-4 | Commands | /command registration, autocomplete menu, and dispatch to bots. | P2 |
| F-BOT-5 | Inline keyboards | Button grids under bot messages with callback queries. | P2 |
| F-BOT-6 | Bots in groups | Add bots to groups with privacy mode (commands/mentions only vs all messages). | P2 |
| F-BOT-7 | Mini-apps | Embedded bot web-apps; roadmap only. | P3 |
| F-BOT-8 | Payments (bot-driven) | Telegram-style bot payments; roadmap only. | P3 |

### 3.13 STORY — Stories

| F-ID | Feature | Description | Phase |
|---|---|---|---|
| F-STORY-1 | Post stories | Photo/video (≤60 s) stories expiring after 24 h, with caption. | P2 |
| F-STORY-2 | Story viewer | Story rings atop the chat list; tap-through viewer with progress bars. | P2 |
| F-STORY-3 | Story reactions | React to a story with an emoji (visible to the author). | P2 |
| F-STORY-4 | Story viewers list | Author sees who viewed each story and when. | P2 |
| F-STORY-5 | Story reply | Reply to a story, delivered as a 1:1 message referencing the story. | P2 |

### 3.14 ADMIN — Moderation & Instance Administration

| F-ID | Feature | Description | Phase |
|---|---|---|---|
| F-ADMIN-1 | Ban users from group | Kick + prevent rejoin; banned list management per chat. | P2 |
| F-ADMIN-2 | Restrict members | Per-member permission overrides (e.g. read-only) with optional expiry. | P2 |
| F-ADMIN-3 | Report content/users | Members report messages/users with a reason category. | P2 |
| F-ADMIN-4 | Report review queue | Instance admins triage reports: dismiss, delete content, sanction user. | P2 |
| F-ADMIN-5 | Instance user administration | Instance admins suspend/reactivate/delete accounts. | P2 |
| F-ADMIN-6 | Audit log | Append-only log of security- and moderation-relevant actions. | P2 |
| F-ADMIN-7 | Group admin action log | "Recent actions" log per group visible to its admins. | P2 |

**Feature totals:** AUTH 12 · USER 9 · CHAT 13 · MSG 25 · MEDIA 14 · GRP 15 · CHAN 7 ·
CALL 8 · NOTIF 7 · SRCH 5 · SET 7 · BOT 8 · STORY 5 · ADMIN 7 = **142**.
Phase split: P0 = 73, P1 = 35, P2 = 30, P3 = 4.

---

## 4. Canonical Domain Model

**These entity names are canonical.** All documents must use them verbatim (PascalCase
entity names in prose/diagrams; the given snake_case table names in DDL/ERD). Doc 07-erd
owns full attribute lists and may add join/link tables (e.g. `chat_folder_items`,
`user_sticker_sets`, `saved_gifs`) and enum lookup tables, but may **not** rename or add
top-level entities without a change to this document. 32 entities:

| # | Entity | Table | Purpose (1 line) | Key relationships |
|---|---|---|---|---|
| 1 | User | `users` | Human (or bot, flagged) account: username, email, password hash, profile, presence snapshot. | has Sessions, ChatMembers, Contacts, Messages |
| 2 | Session | `sessions` | One logged-in device/browser: rotating refresh token, device label, IP, last active. | belongs to User; has PushSubscriptions |
| 3 | Invite | `invites` | Registration invite code with expiry, max uses, use count, creator. | created by User; redeemed by Users |
| 4 | Contact | `contacts` | Directed "A has B in contacts" edge with optional alias name. | User → User |
| 5 | Block | `blocks` | Directed "A blocked B" edge suppressing messages and presence. | User → User |
| 6 | Chat | `chats` | Conversation container; `type` ∈ `private`, `group`, `channel`, `saved`; holds `last_seq`. | has ChatMembers, Messages, PinnedMessages, ChatInviteLinks |
| 7 | ChatMember | `chat_members` | A user's membership: role, permission overrides, mute state, `cleared_up_to_seq`, joined/left. | User ↔ Chat |
| 8 | ChatInviteLink | `chat_invite_links` | Join link for a group/channel with optional expiry and usage limit. | belongs to Chat; created by User |
| 9 | Message | `messages` | One message: `chat_id`, `seq`, sender, `type` (§5.3), text, entities, reply/forward/thread refs, `scheduled_at`, edit/delete timestamps. | belongs to Chat + User; has Attachments, Reactions; may have Poll |
| 10 | Attachment | `attachments` | One media object on a message: kind, MinIO object keys (original/variants), size, mime, dimensions, duration, blurhash, album position. | belongs to Message |
| 11 | Reaction | `reactions` | One user's emoji (or custom emoji) reaction on a message. | User ↔ Message |
| 12 | ReadMarker | `read_markers` | Per user per chat `last_read_seq` (basis of read receipts + unread counts). | User ↔ Chat |
| 13 | MessageHide | `message_hides` | Per-user "delete for me" tombstone for a single message. | User ↔ Message |
| 14 | Draft | `drafts` | Per user per chat unsent composer state (text, entities, reply target), synced across sessions. | User ↔ Chat |
| 15 | PinnedMessage | `pinned_messages` | A message pinned in a chat, ordered, with pinner and time. | Chat ↔ Message |
| 16 | ChatFolder | `chat_folders` | User-defined chat-list folder: name, position, include/exclude rules. | belongs to User; links Chats |
| 17 | Poll | `polls` | Poll/quiz definition: question, flags (multiple, anonymous, quiz), correct option, close state. | 1:1 with Message; has PollOptions |
| 18 | PollOption | `poll_options` | One answer option with position and text. | belongs to Poll; has PollVotes |
| 19 | PollVote | `poll_votes` | One user's vote for an option. | User ↔ PollOption |
| 20 | StickerSet | `sticker_sets` | Named instance-hosted set of stickers or custom emoji, with owner. | owned by User; has Stickers |
| 21 | Sticker | `stickers` | One sticker/custom-emoji item (`kind` ∈ `sticker`, `custom_emoji`) with file + associated emoji. | belongs to StickerSet |
| 22 | LinkPreview | `link_previews` | Cached Open Graph metadata (title, description, image) for a URL. | referenced by Messages |
| 23 | Story | `stories` | 24h-expiring photo/video story with caption and expiry timestamp. | belongs to User; has StoryViews |
| 24 | StoryView | `story_views` | One viewer's view (and optional reaction emoji) of a story. | User ↔ Story |
| 25 | Call | `calls` | One call: chat, initiator, kind (voice/video), LiveKit room, timestamps, end reason. | belongs to Chat; has CallParticipants |
| 26 | CallParticipant | `call_participants` | A user's join/leave record within a call. | User ↔ Call |
| 27 | Bot | `bots` | Bot identity: linked bot User, owner, API token hash, command list, privacy mode. | 1:1 with User; owned by User; has Webhooks |
| 28 | Webhook | `webhooks` | Bot's HTTPS update endpoint with secret and delivery/retry state. | belongs to Bot |
| 29 | PushSubscription | `push_subscriptions` | Web Push endpoint + keys for one session. | belongs to Session (and User) |
| 30 | NotificationSetting | `notification_settings` | Notification preferences; `chat_id NULL` = global scope, else per-chat override. | belongs to User; optional Chat |
| 31 | Report | `reports` | User-filed report on a message/user with reason, status, resolver. | filed by User; targets User/Message |
| 32 | AuditLog | `audit_logs` | Append-only record of security/moderation/admin actions with actor, action, target, metadata. | references User (actor) |

### 4.1 Core relationships (overview)

```mermaid
erDiagram
    User ||--o{ Session : "logs in via"
    User ||--o{ ChatMember : "participates as"
    Chat ||--o{ ChatMember : "has"
    Chat ||--o{ Message : "contains"
    User ||--o{ Message : "sends"
    Message ||--o{ Attachment : "carries"
    Message ||--o{ Reaction : "receives"
    Message ||--o| Poll : "may embed"
    Poll ||--o{ PollOption : "offers"
    PollOption ||--o{ PollVote : "collects"
    User ||--o{ ReadMarker : "owns"
    Chat ||--o{ ReadMarker : "is tracked by"
    Chat ||--o{ ChatInviteLink : "is joinable via"
    User ||--o{ Story : "posts"
    Story ||--o{ StoryView : "is seen via"
```

### 4.2 Pinned domain semantics

These decisions are binding across all documents:

1. **`Chat.type`** ∈ `private` | `group` | `channel` | `saved`. Saved Messages (F-CHAT-11)
   is a `saved`-type chat with exactly one member (its owner).
2. **`Message.seq`**: per-chat monotonically increasing integer starting at **1**,
   assigned server-side in the message-insert transaction (guarded by `chats.last_seq`).
   `(chat_id, seq)` is unique. Once assigned, a seq is never reused; deletions leave the
   numbering intact. All ordering, unread counting, read markers, and gap recovery use
   `seq`, never timestamps.
3. **`Message.type`** ∈ `text` | `media` | `voice` | `video_note` | `sticker` | `gif` |
   `poll` | `location` | `contact` | `call` | `service`. Media specifics live on
   Attachment (`kind` ∈ `photo` | `video` | `file` | `voice` | `video_note` | `sticker` |
   `gif`).
4. **Deletion model**: *delete for everyone* sets `messages.deleted_at` and nulls
   content (tombstone keeps `seq`); *delete for me* inserts a MessageHide row; *clear
   history* sets `chat_members.cleared_up_to_seq`.
5. **Edits**: in-place update + `edited_at`; no version history in P0.
6. **Scheduled messages** are `messages` rows with `scheduled_at` set; `seq` is assigned
   only at publish time; until then visible only to the author.
7. **Read model**: one ReadMarker per (user, chat) holding `last_read_seq`. Unread count
   = visible messages with `seq > last_read_seq`. Delivery states are **sent → read**
   (deviation D10).
8. **Roles** (`chat_members.role`) ∈ `owner` | `admin` | `member`. Exactly one owner per
   group/channel.
9. **Permission flags** (canonical names, used for both group defaults and per-admin /
   per-member overrides): `can_send_messages`, `can_send_media`, `can_add_members`,
   `can_pin_messages`, `can_change_info`, `can_delete_messages`, `can_ban_members`,
   `can_manage_calls`, `can_post` (channels), `can_manage_links`.
10. **Bots are Users** with `users.is_bot = true`, plus a Bot row for API/webhook config.
11. **Custom emoji are Stickers** with `kind = custom_emoji` in a StickerSet of the same
    kind.
12. **Soft deletion of accounts**: `users.deleted_at` + anonymized display ("Deleted
    Account"); messages remain unless individually deleted.

---

## 5. Tech Stack (Decided)

| Layer | Choice | Version | Rationale |
|---|---|---|---|
| Frontend framework | React + TypeScript, Vite SPA | React 18, Vite 5, TS 5.x | Mature ecosystem; SPA matches Telegram Web architecture; Vite for fast DX and small bundles. |
| Frontend state | Zustand | 4.x | Minimal, unopinionated stores fit a chat app's many small realtime slices better than heavy global frameworks. |
| Offline cache | Dexie (IndexedDB) | 4.x | Local message/chat cache enables instant cold start, offline reading, and cheap gap recovery. |
| PWA | Service worker + Web App Manifest | — | Installable app + offline shell + push without native clients (deviation D7). |
| Backend | NestJS modular monolith on Node.js | NestJS 10, Node 22 LTS | One TypeScript language across the stack; Nest modules map 1:1 to the module codes in §3; monolith fits single-VPS scale (D5). |
| Realtime | Socket.IO over WSS | 4.x | Rooms, acks, auto-reconnect, and fallbacks out of the box; ~100 concurrent connections is trivial load. |
| Database | PostgreSQL | 16 | Single source of truth; transactional `seq` assignment; built-in FTS for search (D11). |
| Cache / queues | Redis + BullMQ | Redis 7, BullMQ 5 | Presence, Socket.IO pub/sub adapter, rate limiting, and job queues (thumbnails, pushes, webhooks). |
| Object storage | MinIO (S3 API) | latest stable | Self-hosted S3-compatible store for all media; presigned URLs offload transfer from the API. |
| Media processing | sharp (images), ffmpeg (a/v) workers | sharp 0.33, ffmpeg 6 | Thumbnails, blurhash, photo compression, MP4/Opus transcodes in BullMQ workers off the request path. |
| Calls (P2) | LiveKit (self-hosted SFU) | latest stable | Production-grade WebRTC SFU with room management; avoids building SFU logic. |
| Push | Web Push (VAPID), `web-push` lib | — | Standards-based push to PWAs with no vendor accounts (works with browser push services). |
| Reverse proxy | Caddy | 2.x | Automatic TLS (Let's Encrypt), HTTP/2+3, simple config; terminates HTTPS and WSS. |
| Deployment | Docker Compose on one VPS | Compose v2 | Whole stack as one reproducible unit on the 8 vCPU / 16 GB target host. |
| CI/CD | GitHub Actions | — | Lint, test, build images, push, deploy over SSH; free for this scale. |
| Observability | Prometheus + Grafana + Loki | latest stable | Metrics, dashboards, and logs to enforce the SLOs in §9. |

---

## 6. Conventions

### 6.1 Identifiers

- **Entity IDs**: **UUIDv7** for every entity's primary key (time-ordered, index-friendly).
  Serialized as lowercase hyphenated strings in APIs.
- **`seq`**: per-chat `BIGINT`, semantics per §4.2(2). Client message idempotency uses
  `client_msg_id` (a client-generated UUIDv7) unique per chat.
- **Usernames**: pattern `^[a-z][a-z0-9_]{4,31}$`, case-insensitive unique, stored
  lowercase, rendered with `@`.
- **Timestamps**: `timestamptz` in DB; ISO 8601 UTC with milliseconds in APIs
  (e.g. `2026-07-03T12:34:56.789Z`).

### 6.2 REST conventions

| Aspect | Convention |
|---|---|
| Base path | `/api/v1` (versioned in path; v1 only for now) |
| Format | JSON, `snake_case` field names |
| Auth | `Authorization: Bearer <access JWT>` (TTL 15 min). Refresh: rotating token in httpOnly `pigeon_rt` cookie, `SameSite=Strict`, path `/api/v1/auth`; reuse detection revokes the session. |
| Errors | RFC 9457 `application/problem+json`: `type` (URI `https://pigeon.example/errors/<slug>`), `title`, `status`, `detail`, `instance`, plus extensions `code` (machine constant, below) and `errors[]` for field validation. |
| Pagination | Cursor-based: request `?limit=<1..100>` (default 50) `&cursor=<opaque base64>`; response `{"items": [...], "next_cursor": "..." \| null}`. Message history additionally supports `before_seq` / `after_seq`. No offset pagination anywhere. |
| Methods | `POST` create/actions, `GET` read, `PATCH` partial update, `PUT` idempotent set (e.g. reaction, read marker), `DELETE` remove. |
| Idempotency | Message sends carry `client_msg_id`; retries return the original message, never a duplicate. |
| Rate limiting | `429` with `Retry-After` header; limits per §6.6. |
| Media flow | Upload: `POST /api/v1/media/uploads` → chunk PUTs → complete → returns Attachment ref used in message send. Download: short-lived presigned MinIO URLs. |

**Canonical top-level REST resources** (doc 08 + openapi.yaml must use exactly these
roots): `/auth`, `/users`, `/me`, `/contacts`, `/blocks`, `/chats`,
`/chats/{chat_id}/messages`, `/chats/{chat_id}/members`, `/chats/{chat_id}/invite-links`,
`/media`, `/stickers`, `/folders`, `/search`, `/settings`, `/sessions`, `/invites`,
`/push-subscriptions`, `/calls`, `/stories`, `/bots`, `/bot/<token>/<method>` (bot API),
`/admin`.

**Canonical error `code` constants** (extend in doc 08, never rename):
`VALIDATION_FAILED`, `UNAUTHORIZED`, `INVALID_CREDENTIALS`, `TOTP_REQUIRED`,
`TOTP_INVALID`, `SESSION_REVOKED`, `FORBIDDEN`, `NOT_FOUND`, `CONFLICT`,
`RATE_LIMITED`, `INVITE_INVALID`, `CHAT_ACCESS_DENIED`, `MEMBER_LIMIT_REACHED`,
`SLOW_MODE_ACTIVE`, `EDIT_WINDOW_EXPIRED`, `DELETE_WINDOW_EXPIRED`, `FILE_TOO_LARGE`,
`UNSUPPORTED_MEDIA_TYPE`, `USER_BLOCKED`, `ACCOUNT_SUSPENDED`.

### 6.3 WebSocket (realtime) conventions

- **Transport**: Socket.IO 4 over WSS at path `/ws`, default namespace, authenticated via
  the access JWT in the handshake `auth.token`. One connection per session; server joins
  the socket to rooms `user:{user_id}` and `chat:{chat_id}` for every chat membership.
- **Event naming**: `domain.action`, lowercase, snake_case action (e.g. `message.new`,
  `chat.member_added`).
- **Payload envelope**: every server→client event payload is a single JSON object with
  `snake_case` fields and includes `ts` (ISO 8601). Events about a chat include `chat_id`;
  message-bearing events include the full Message object with its `seq`.
- **Acks**: client→server events use Socket.IO acks returning `{ok: true, ...}` or an
  RFC 9457-shaped error object.
- **State changes go through REST; WS is for fan-out + ephemeral signals.** Sending a
  message is `POST /api/v1/chats/{chat_id}/messages`; recipients (and the sender's other
  sessions) receive `message.new` over WS. Exceptions (latency-critical, high-frequency):
  `chat.typing` and `chat.read` may be sent client→server over WS.
- **Reconnect & gap recovery**: on (re)connect the server emits `sync.state`
  (per-chat `{chat_id, last_seq, unread_count, unread_mentions}` + presence snapshot).
  The client compares against its Dexie cache and backfills gaps via REST
  `GET .../messages?after_seq=`. Budget: NFR-3 (< 5 s p95 total).
- **Presence**: derived from connection lifecycle; a user is online while ≥1 socket is
  connected; `last_seen_at` set on last disconnect; `user.presence_changed` fan-out is
  throttled to ≥30 s per user and respects privacy settings and blocks.

**Canonical WS event list** (doc 09 owns full payload schemas; names are fixed):

| Event | Direction | Payload (key fields) | Phase |
|---|---|---|---|
| `sync.state` | S→C | per-chat `{chat_id, last_seq, unread_count, unread_mentions}`, presence snapshot | P0 |
| `message.new` | S→C | full Message (with `seq`) | P0 |
| `message.edited` | S→C | updated Message | P0 |
| `message.deleted` | S→C | `chat_id`, `message_ids[]`, `for_everyone` | P0 |
| `message.reactions_updated` | S→C | `chat_id`, `message_id`, reactions summary | P0 |
| `message.pinned` | S→C | `chat_id`, `message_id`, `pinned_by` | P0 |
| `message.unpinned` | S→C | `chat_id`, `message_id` | P0 |
| `chat.created` | S→C | full Chat + own ChatMember | P0 |
| `chat.updated` | S→C | changed Chat fields | P0 |
| `chat.member_added` | S→C | `chat_id`, ChatMember | P0 |
| `chat.member_removed` | S→C | `chat_id`, `user_id`, `removed_by` | P0 |
| `chat.member_updated` | S→C | `chat_id`, ChatMember (role/permission changes) | P0 |
| `chat.cleared` | S→C | `chat_id`, `up_to_seq` | P0 |
| `chat.typing` | C→S and S→C | `chat_id`, `user_id`, `is_typing` (S→C only) | P0 |
| `chat.read` | C→S and S→C | `chat_id`, `user_id` (S→C), `last_read_seq` | P0 |
| `chat.draft_updated` | S→C | `chat_id`, Draft (own sessions only) | P0 |
| `user.presence_changed` | S→C | `user_id`, `online`, `last_seen_at` | P0 |
| `user.updated` | S→C | changed public User fields | P0 |
| `contact.added` | S→C | Contact (own sessions only) | P0 |
| `contact.removed` | S→C | `user_id` (own sessions only) | P0 |
| `session.created` | S→C | Session summary (own sessions only) | P0 |
| `session.revoked` | S→C | `session_id`; revoked session must disconnect | P0 |
| `folder.updated` | S→C | full ChatFolder list (own sessions only) | P1 |
| `poll.updated` | S→C | `message_id`, poll results state | P1 |
| `call.ringing` | S→C | Call, caller, `chat_id` | P2 |
| `call.answered` | S→C | `call_id`, `user_id` | P2 |
| `call.declined` | S→C | `call_id`, `user_id` | P2 |
| `call.ended` | S→C | `call_id`, `reason`, `duration_s` | P2 |
| `call.participant_joined` | S→C | `call_id`, CallParticipant | P2 |
| `call.participant_left` | S→C | `call_id`, `user_id` | P2 |
| `story.added` | S→C | Story summary | P2 |
| `story.deleted` | S→C | `story_id` | P2 |
| `story.viewed` | S→C | `story_id`, StoryView (author only) | P2 |

### 6.4 Requirement & test ID schemes (traceability chain)

| Artifact | ID format | Owner doc | Example |
|---|---|---|---|
| Feature | `F-<MOD>-<n>` | **this doc (§3)** | `F-MSG-10` |
| Functional requirement | `FR-<MOD>-<n>` | 02-srs | `FR-MSG-12` |
| Non-functional requirement | `NFR-<n>` (global sequence) | 02-srs (anchors pre-assigned in §9) | `NFR-2` |
| Use case | `UC-<n>` (global sequence) | 03-use-cases | `UC-14` |
| Test case | `TC-<MOD>-<n>` | 12-test-plan | `TC-MSG-31` |

**Traceability chain**: `F-ID → FR → UC → TC`. Every FR cites ≥1 F-ID; every UC cites
≥1 FR; every TC cites ≥1 FR or UC. NFRs trace to TCs directly. Doc 12 owns the full
traceability matrix. Module codes are exactly: `AUTH`, `USER`, `CHAT`, `MSG`, `MEDIA`,
`GRP`, `CHAN`, `CALL`, `NOTIF`, `SRCH`, `SET`, `BOT`, `STORY`, `ADMIN`.

### 6.5 Limits (canonical values)

| Limit | Value |
|---|---|
| Max message text length | 4,096 UTF-16 code units |
| Max media caption length | 1,024 UTF-16 code units |
| Max file size | 2 GiB |
| Photo auto-compression | longest side ≤ 2,560 px, re-encoded JPEG/WebP; "send as file" preserves original |
| Album size | 2–10 items |
| Upload chunk size / parallelism | 8 MiB chunks; ≤4 concurrent chunks; ≤3 concurrent file uploads per client |
| Max group/channel members | 200 |
| Chat title / description | ≤128 / ≤512 chars |
| Display name / bio | 1–64 / ≤140 chars |
| Username | 5–32 chars, `^[a-z][a-z0-9_]{4,31}$` |
| Password | 8–128 chars; top-10k-common-password denylist |
| Max active sessions per user | 10 (oldest evicted); 1 WS connection per session |
| Access / refresh token TTL | 15 min / 30 days (rotating) |
| Message edit window | 48 h |
| Delete-for-everyone window | 48 h (chat admins with `can_delete_messages`: unlimited) |
| Forward batch | ≤100 messages |
| Reactions | 1 reaction per user per message; any Unicode emoji (custom emoji from P1) |
| Pinned chats | ≤5 in main list (and ≤5 per folder) |
| Pinned messages per chat | ≤100 |
| Chat folders | ≤10 folders; ≤200 chats per folder |
| Poll | question ≤255 chars; 2–10 options, ≤100 chars each |
| Sticker set | ≤120 items; stickers 512×512 WebP ≤512 KiB; custom emoji 100×100 ≤256 KiB |
| Voice message / video note | ≤30 min / ≤60 s (384×384) |
| Story video | ≤60 s |
| Scheduled messages per chat | ≤100 |
| Slow mode values | 10 s, 30 s, 1 m, 5 m, 15 m, 1 h |
| Auto-delete timer values | 24 h, 7 d, 31 d, custom 1 h–365 d |
| Registration invite | default 1 use, ≤50 uses; expiry ≤30 d |
| Chat invite link usage limit | 1–200 uses, optional expiry |
| Search query length | ≤256 chars |
| Draft length | 4,096 UTF-16 code units |

### 6.6 Rate limits (canonical values)

Enforced in Redis (sliding window); responses use `429` + `Retry-After` and code
`RATE_LIMITED`. Values are per user unless stated.

| Action | Limit |
|---|---|
| REST API overall | 300 req/min per session (burst 50/10 s) |
| Message send | 20 msg/min per chat; 60 msg/min global |
| Media uploads | 30 files per 10 min |
| Login attempts | 5 fails / 15 min per account → 15 min lockout; 20/h per IP |
| Registration | 5 per hour per IP |
| Password reset emails | 3 per hour per account |
| Reactions | 30/min |
| Typing events | 1 per 4 s per chat (excess silently dropped) |
| Search queries | 30/min |
| WS connect attempts | 10/min per IP |
| Bot API (P2) | 30 req/s per bot; 20 msg/min per chat |
| Webhook deliveries (P2) | retry ×5, exponential backoff 1 s→5 min |

---

## 7. Baseline SLOs (Single Numeric Source of Truth)

These figures are pre-assigned NFR IDs; doc 02-srs reuses these IDs verbatim and numbers
additional NFRs from **NFR-7** upward. Doc 10-sla-slo elaborates (error budgets,
measurement method) but must not contradict these numbers.

| NFR-ID | SLO | Target |
|---|---|---|
| NFR-1 | Availability (API + WS, monthly) | **99.5%** (error budget ≈ 3 h 39 m/month) |
| NFR-2 | Message send → recipient render latency, same region | **p95 < 500 ms** |
| NFR-3 | WS reconnect + full gap recovery | **p95 < 5 s** |
| NFR-4 | Media upload success rate | **≥ 99%** |
| NFR-5 | Backups: nightly; **RPO 24 h; RTO 4 h** | as stated |
| NFR-6 | UI initial load (cold, 4G) | **p75 < 2.5 s** |

Supporting internal targets (doc 10 may refine, not relax): REST reads p95 < 200 ms and
writes p95 < 400 ms server-side; server fan-out (message accepted → WS emit) p95 < 200 ms;
5xx error rate < 0.5% of requests; push dispatch enqueued < 5 s after message persist.

---

## 8. Document Map & Ownership

Reading order and single-owner rule: each fact has one owning document; all others cite it.

| Doc | Owns | Must copy verbatim from here |
|---|---|---|
| 00-foundation (this) | F-IDs, entity names, conventions, limits, SLO numbers, glossary | — |
| 01-prd | Personas, user stories, prioritization, success metrics | F-IDs, phases |
| 02-srs | FR/NFR statements | F-IDs, NFR-1..6, limits |
| 03-use-cases | UC catalogue + diagram | actors, F/FR references |
| 04-fsd | Screen-level functional behavior | F-IDs, entity names, limits |
| 05-hld | Architecture, component & data-flow diagrams | stack table, entity names |
| 06-tsd | Module-level low-level design | entity names, event names, conventions |
| 07-erd | Full ERD, columns, indexes, join tables | entity + table names (§4) |
| 08-api-rest + openapi.yaml | Endpoint schemas | resource roots, error codes, pagination (§6.2) |
| 09-api-realtime | WS payload schemas, flows | event names + directions (§6.3) |
| 10-sla-slo | Error budgets, measurement, alerting | NFR-1..6 numbers (§7) |
| 11-security | Threat model, authn/z detail, crypto | token model, deviations D1–D3 |
| 12-test-plan | TCs + traceability matrix | ID schemes (§6.4) |
| 13-deployment-ops | Compose topology, runbooks, backup/restore | stack versions, NFR-5 |
| 14-roadmap | Milestones per phase | phase assignments (§3) |

---

## 9. Glossary

| Term | Definition |
|---|---|
| Instance | One self-hosted Pigeon deployment (server + storage + its user community). |
| Instance admin | Operator-level administrator of the whole instance (≠ chat admin). |
| Chat | Any conversation container: `private`, `group`, `channel`, or `saved` (§4.2). |
| Private chat | 1:1 chat between two users (Telegram "private chat"/DM). |
| Group | Multi-member chat where members converse; ≤200 members. |
| Channel | Broadcast chat where only admins post; others subscribe and read. |
| Saved Messages | A user's personal `saved`-type self-chat for notes and bookmarks. |
| seq | Per-chat monotonic message sequence number; the sole ordering/sync key (§4.2). |
| Gap recovery | Post-reconnect backfill of messages with `seq` greater than the client's last known, per chat. |
| Read marker | Per user per chat `last_read_seq`; drives read receipts and unread counts. |
| Service message | System-generated inline message (e.g. "Alice joined the group"). |
| Album | Single message-group of 2–10 media items rendered as a collage (media group). |
| Entity range | Offset/length annotation marking formatting or mentions inside message text. |
| Mention | @username reference inside a message that highlights and badges the target user. |
| Thread | Comment chain rooted at a group message or channel post (F-MSG-21). |
| Draft | Unsent per-chat composer content synced across a user's sessions. |
| Folder | User-defined chat-list tab grouping chats (F-CHAT-9). |
| Slow mode | Group setting enforcing a minimum interval between messages per member. |
| Auto-delete timer | Per-chat TTL after which messages are deleted for everyone. |
| Invite code | Registration credential required to create an account (F-AUTH-1). |
| Invite link | URL that joins a user into a specific group/channel (ChatInviteLink). |
| Session | One authenticated device/browser context with its own refresh token and WS connection. |
| Access / refresh token | 15-min bearer JWT / 30-day rotating httpOnly-cookie credential pair (§6.2). |
| TOTP | Time-based one-time password (RFC 6238) used for optional 2FA. |
| Presence | Online/offline status derived from active WS connections, plus last-seen time. |
| Story | 24h-expiring photo/video posted outside chats (F-STORY-1). |
| Blurhash | Compact string encoding a blurred image placeholder shown before media loads. |
| SFU | Selective Forwarding Unit; LiveKit's WebRTC media router used for calls. |
| VAPID | Voluntary Application Server Identification; key scheme authenticating Web Push. |
| PWA | Progressive Web App: installable, offline-capable, push-capable web client. |
| problem+json | RFC 9457 error response format used by all REST endpoints. |
| Cursor | Opaque pagination token; `next_cursor: null` means end of collection. |
| UUIDv7 | Time-ordered UUID variant used for all entity primary keys. |
| Modular monolith | Single deployable NestJS app organized into the §3 module boundaries. |
| RPO / RTO | Max tolerable data loss (24 h) / max tolerable restore time (4 h) after disaster. |
| Error budget | Allowed unavailability implied by an SLO (99.5% ⇒ ≈3 h 39 m/month). |

---

*End of Foundation & Conventions v0.1. Changes require a version bump and notification to
all document owners.*
