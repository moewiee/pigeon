# Use Cases

| Field   | Value      |
|---------|------------|
| Version | 0.1        |
| Status  | Draft      |
| Date    | 2026-07-03 |
| Product | Pigeon     |

This document owns the use-case catalogue (`UC-1` … `UC-30`) for Pigeon, per the
ownership map in [docs/00-foundation.md](00-foundation.md) §8. Every use case traces to
feature IDs (`F-<MOD>-<n>`) defined in the foundation §3, and forward to functional
requirements (`FR-<MOD>-<n>`) in [docs/02-srs.md](02-srs.md) and test cases
(`TC-<MOD>-<n>`) in [docs/12-test-plan.md](12-test-plan.md). Screen-level behavior lives
in [docs/04-fsd.md](04-fsd.md); endpoint and event schemas live in
[docs/08-api-rest.md](08-api-rest.md) and [docs/09-api-realtime.md](09-api-realtime.md).
Endpoint paths shown here are indicative and consistent with the foundation §6.2
resource roots; docs/08 and api/openapi.yaml own the authoritative request/response
schemas.

**FR referencing rule.** Because docs 02 and 03 are authored in parallel, each use case
cites its binding trace as F-IDs and the derived FR family (e.g. `F-MSG-7 → FR-MSG-*`).
Exact FR numbers are back-filled in the traceability matrix of docs/12-test-plan.md once
02-srs freezes (see Open Questions).

---

## Table of Contents

1. [Actor Catalogue](#1-actor-catalogue)
2. [Use-Case Model Overview](#2-use-case-model-overview)
   - 2.1 [System use-case diagram](#21-system-use-case-diagram)
   - 2.2 [Use-case summary](#22-use-case-summary)
   - 2.3 [Common preconditions (CP-1…CP-4)](#23-common-preconditions)
3. [Use-Case Catalogue](#3-use-case-catalogue)
   - 3.1 [Auth & sessions: UC-1 … UC-5](#31-auth--sessions)
   - 3.2 [People: UC-6 … UC-7](#32-people)
   - 3.3 [Messaging: UC-8 … UC-19, UC-26](#33-messaging)
   - 3.4 [System-driven flows: UC-20 … UC-21](#34-system-driven-flows)
   - 3.5 [Groups & channels: UC-22 … UC-25, UC-27](#35-groups--channels)
   - 3.6 [Calls, stories, personal data: UC-28 … UC-30](#36-calls-stories-personal-data)
4. [Module Coverage & Traceability Notes](#4-module-coverage--traceability-notes)
5. [Open Questions](#5-open-questions)

---

## 1. Actor Catalogue

Roles are contextual, not global account types (except Instance Admin and Bot): the same
User may simultaneously be a plain Member in one chat, a Group Admin in another, and a
Group Owner in a third. Role semantics follow foundation §4.2 (8)–(10).

| Actor | Kind | Description | Typical use cases |
|---|---|---|---|
| **Guest** | Human, unauthenticated | A person with no active session: a not-yet-registered friend holding an invite code, or a registered user who is logged out. Can only reach registration, login, and password-reset flows. | UC-1, UC-2, UC-3 |
| **Member** | Human, authenticated | Any authenticated, non-suspended User. Baseline role: messaging, media, contacts, search, settings, own sessions. All other human actors include Member's capabilities. | UC-4 … UC-21, UC-26, UC-28 … UC-30 |
| **Group Admin** | Role in a group chat | A ChatMember with `role = admin` in a `group` chat, holding a subset of the canonical permission flags (foundation §4.2 (9)), e.g. `can_delete_messages`, `can_ban_members`, `can_pin_messages`, `can_manage_links`. | UC-12 (unlimited delete), UC-17, UC-23, UC-24, UC-25 |
| **Group Owner** | Role in a group chat | The single ChatMember with `role = owner`. Holds all permission flags implicitly, appoints/demotes admins, transfers ownership (F-GRP-14), cannot leave without transferring first (F-GRP-4). | UC-22, UC-23, UC-24 |
| **Channel Admin** | Role in a channel | Owner/admin of a `channel` chat with channel flags (`can_post`, `can_change_info`, `can_manage_links`). Subscribers of a channel are plain Members with read-only access. | UC-25, UC-27 |
| **Instance Admin** | Human, privileged flag | Operator-level administrator of the whole instance (≠ chat admin, see glossary). Manages registration invite codes (F-AUTH-12), user accounts (F-ADMIN-5, P2), and the report queue (F-ADMIN-4, P2). | UC-1 (secondary: issues invites) |
| **Bot** | Machine, authenticated | A User with `is_bot = true` plus a Bot row (API token, webhooks). Interacts via `/api/v1/bot/<token>/<method>` (F-BOT-2, P2); never uses the web client or WS gateway. Owned by a human Member. | UC-9 (alternative flow A5) |
| **System / Scheduler** | Machine, internal | Server-side automation: BullMQ workers (push dispatch, thumbnails/transcodes, webhooks, export), scheduled jobs (story expiry, auto-delete timers, scheduled-message publishing, invite expiry), and the Socket.IO gateway's sync logic. Initiates flows without a human trigger. | UC-20, UC-21, UC-29 (expiry), UC-30 (export job) |

**Role inclusion:** Group Owner ⊇ Group Admin ⊇ Member; Channel Admin ⊇ Member. Instance
Admin is orthogonal to chat roles (an Instance Admin has no special powers inside a chat
they don't administer, except via the P2 ADMIN moderation features).

---

## 2. Use-Case Model Overview

### 2.1 System use-case diagram

Mermaid has no native UML use-case type; the diagram below uses a flowchart with actors
as rectangles, use cases as stadium nodes, and the system boundary as a subgraph. Edges
from an actor to a package (inner subgraph) mean the actor participates in every use
case inside it.

```mermaid
graph LR
    G["Guest"]
    M["Member"]
    GA["Group Admin"]
    GO["Group Owner"]
    CA["Channel Admin"]
    IA["Instance Admin"]
    B["Bot"]
    SYS["System / Scheduler"]

    subgraph PIGEON["Pigeon instance - system boundary"]
        subgraph P_AUTH["Auth and sessions"]
            UC1(["UC-1 Onboard via invite code"])
            UC2(["UC-2 Log in"])
            UC3(["UC-3 Log in with 2FA"])
            UC4(["UC-4 Add a device"])
            UC5(["UC-5 Review and revoke sessions"])
        end
        subgraph P_USER["People"]
            UC6(["UC-6 Add contact and view presence"])
            UC7(["UC-7 Block a user"])
        end
        subgraph P_MSG["Messaging"]
            UC8(["UC-8 Start a 1:1 chat"])
            UC9(["UC-9 Send a text message"])
            UC10(["UC-10 Reply to a message"])
            UC11(["UC-11 Edit a message"])
            UC12(["UC-12 Delete for everyone"])
            UC13(["UC-13 React to a message"])
            UC14(["UC-14 Forward messages"])
            UC15(["UC-15 Send a media album"])
            UC16(["UC-16 Send a voice message"])
            UC17(["UC-17 Pin a message"])
            UC18(["UC-18 Search messages"])
            UC19(["UC-19 Mute a chat"])
            UC26(["UC-26 Vote in a poll"])
        end
        subgraph P_GRP["Groups and channels"]
            UC22(["UC-22 Create a group"])
            UC23(["UC-23 Manage roles and permissions"])
            UC24(["UC-24 Kick or ban a member"])
            UC25(["UC-25 Create and use an invite link"])
            UC27(["UC-27 Create a channel and post"])
        end
        subgraph P_ADV["Calls, stories, data"]
            UC28(["UC-28 Join a group call"])
            UC29(["UC-29 Post a story"])
            UC30(["UC-30 Export personal data"])
        end
        subgraph P_SYS["System-driven"]
            UC20(["UC-20 Receive a push notification"])
            UC21(["UC-21 Reconnect and gap recovery"])
        end
    end

    G --> UC1
    G --> UC2
    G --> UC3
    M --> UC4
    M --> UC5
    M --> P_USER
    M --> P_MSG
    M --> UC22
    M --> UC25
    M --> P_ADV
    M --> UC20
    M --> UC21
    GA --> UC17
    GA --> UC23
    GA --> UC24
    GA --> UC25
    GO --> UC23
    CA --> UC27
    IA --> UC1
    B --> UC9
    SYS --> UC20
    SYS --> UC21
    SYS --> UC29
    SYS --> UC30

    GO -.->|"includes rights of"| GA
    GA -.->|"includes rights of"| M
    CA -.->|"includes rights of"| M
```

### 2.2 Use-case summary

| UC | Name | Primary actor | Phase | Key features |
|---|---|---|---|---|
| UC-1 | Onboard via invite code | Guest | P0 | F-AUTH-1, F-AUTH-11, F-AUTH-12 |
| UC-2 | Log in | Guest | P0 | F-AUTH-2, F-AUTH-4, F-AUTH-11 |
| UC-3 | Log in with 2FA | Guest | P0 | F-AUTH-5, F-AUTH-6 |
| UC-4 | Add a device (new session) | Member | P0 | F-AUTH-9, F-SET-2, F-MSG-3 |
| UC-5 | Review and revoke sessions | Member | P0 | F-AUTH-3, F-AUTH-10 |
| UC-6 | Add contact and view presence | Member | P0 | F-USER-3, F-USER-4, F-USER-5, F-USER-6, F-USER-7 |
| UC-7 | Block a user | Member | P0 | F-USER-8, F-SET-3 |
| UC-8 | Start a 1:1 chat | Member | P0 | F-CHAT-1, F-CHAT-2, F-CHAT-5 |
| UC-9 | Send a text message | Member | P0 | F-MSG-1, F-MSG-2, F-MSG-3, F-MSG-12, F-MSG-14, F-MSG-15 |
| UC-10 | Reply to a message | Member | P0 | F-MSG-5 |
| UC-11 | Edit a message | Member | P0 | F-MSG-7 |
| UC-12 | Delete a message for everyone | Member / Group Admin | P0 | F-MSG-8, F-MSG-9 |
| UC-13 | React to a message | Member | P0 | F-MSG-10 |
| UC-14 | Forward messages | Member | P0 | F-MSG-6 |
| UC-15 | Send a media album | Member | P0 | F-MEDIA-1 … F-MEDIA-6 |
| UC-16 | Send a voice message | Member | P1 | F-MEDIA-8 |
| UC-17 | Pin a message | Member / Group Admin | P0 | F-MSG-13, F-MSG-16, F-GRP-15 |
| UC-18 | Search messages | Member | P0 | F-SRCH-1, F-SRCH-2, F-SRCH-3, F-SRCH-4 |
| UC-19 | Mute a chat | Member | P0 | F-CHAT-6, F-NOTIF-3, F-NOTIF-5 |
| UC-20 | Receive a web push notification | Member (recipient) | P0 | F-NOTIF-1, F-NOTIF-2, F-NOTIF-4, F-NOTIF-6 |
| UC-21 | Reconnect and gap recovery | System | P0 | F-MSG-3, F-CHAT-3, NFR-3 |
| UC-22 | Create a group | Member (→ Group Owner) | P0 | F-GRP-1, F-GRP-2, F-GRP-7, F-GRP-15 |
| UC-23 | Manage group roles and permissions | Group Owner / Group Admin | P0 | F-GRP-5, F-GRP-6, F-GRP-7, F-GRP-14 |
| UC-24 | Kick or ban a member | Group Admin | P0 (ban P2) | F-GRP-8, F-ADMIN-1, F-ADMIN-2 |
| UC-25 | Create and use an invite link | Group Admin / Member | P0 (named links P1) | F-GRP-3, F-GRP-12 |
| UC-26 | Vote in a poll | Member | P1 | F-MSG-17, F-MSG-18 |
| UC-27 | Create a channel and publish a post | Channel Admin | P1 | F-CHAN-1, F-CHAN-2, F-CHAN-3, F-CHAN-5 |
| UC-28 | Join a group call | Member | P2 | F-CALL-3, F-CALL-4, F-CALL-5, F-CALL-7, F-CALL-8 |
| UC-29 | Post a story | Member | P2 | F-STORY-1, F-STORY-2, F-STORY-4 |
| UC-30 | Export personal data | Member | P2 | F-SET-7 |

### 2.3 Common preconditions

To avoid repetition, use cases reference these shared preconditions:

| ID | Precondition |
|---|---|
| **CP-1** | Actor is authenticated: holds a valid access JWT (TTL 15 min) or can refresh via the rotating `pigeon_rt` cookie; account is not suspended or deleted. |
| **CP-2** | The client has an authenticated Socket.IO connection at `/ws` (required for realtime steps; REST steps work without it). |
| **CP-3** | Actor is an active ChatMember of the target chat (not left, kicked, or banned) with the permission flags named in the use case. |
| **CP-4** | For 1:1 flows: neither party has blocked the other (otherwise `USER_BLOCKED`). |

---

## 3. Use-Case Catalogue

### 3.1 Auth & sessions

#### UC-1 — Onboard via invite code

| Field | Value |
|---|---|
| Primary actor | Guest |
| Secondary actors | Instance Admin (issues the invite, F-AUTH-12); System (WS bootstrap) |
| Traces | F-AUTH-1, F-AUTH-11, F-AUTH-12, F-USER-1 → FR-AUTH-\*, FR-USER-\* (docs/02-srs.md) |
| Phase | P0 |
| Preconditions | Guest holds an unrevoked invite code with `use_count < max_uses` (default 1 use, ≤50) and `expires_at` in the future (≤30 d from creation); no existing account for the chosen username/email. |
| Trigger | Guest opens `https://<instance>/register?invite=<code>` (or the registration page and pastes the code). |
| Postconditions | User row exists (UUIDv7 id, lowercase username); invite `use_count` incremented; Session 1 of ≤10 created with rotating refresh token; client bootstrapped via `sync.state` with an empty chat list. |

**Main success scenario**

1. Instance Admin creates an invite via `POST /api/v1/invites` (e.g. `{max_uses: 1, expires_at: <+7 d>}`) and shares the link out of band.
2. Guest opens the link; the registration form pre-fills the invite code.
3. Guest enters username (pattern `^[a-z][a-z0-9_]{4,31}$`), email, display name (1–64 chars), password (8–128 chars).
4. Client submits `POST /api/v1/auth/register {username, email, display_name, password, invite_code}`.
5. Server validates the invite (exists, not revoked, not expired, uses remaining), username/email uniqueness, and password policy (length + top-10k denylist).
6. Server, in one transaction: inserts User, increments `invites.use_count`, creates Session; responds `201` with the access JWT and sets the `pigeon_rt` httpOnly cookie (`SameSite=Strict`, path `/api/v1/auth`).
7. Client connects to `/ws` with `auth.token`; server emits `sync.state` (empty chat list, presence snapshot).
8. Client shows onboarding hints: set avatar (F-USER-2), find contacts (UC-6), install PWA (UC-4 A2).

**Alternative flows**

- **A1 — Manual code entry.** Guest opens `/register` without a link and types the code; identical from step 3.
- **A2 — Avatar during onboarding.** Guest uploads a profile photo (≤2,560 px auto-compressed, thumbnailed by the sharp worker) before entering the app.

**Exception flows**

- **E1 — Invalid invite.** Expired, revoked, or exhausted code → `422 problem+json`, `code: INVITE_INVALID`; form highlights the code field; no account created.
- **E2 — Username or email taken.** → `409`, `code: CONFLICT`, `errors[]` names the conflicting field; Guest picks another.
- **E3 — Registration rate limit.** >5 registrations/hour from one IP → `429`, `code: RATE_LIMITED`, `Retry-After` honored by the form.
- **E4 — Weak password.** Denylisted or out of 8–128 range → `400`, `code: VALIDATION_FAILED`.

```mermaid
sequenceDiagram
    autonumber
    actor IA as Instance Admin
    actor G as Guest
    participant W as Web client SPA
    participant API as NestJS API
    participant PG as PostgreSQL
    participant WS as Socket.IO gateway

    IA->>API: POST /api/v1/invites {max_uses: 1, expires_at}
    API->>PG: INSERT invites
    API-->>IA: 201 {code, expires_at}
    IA-->>G: shares /register?invite=code out of band
    G->>W: opens registration link, fills form
    W->>API: POST /api/v1/auth/register {username, email, password, invite_code}
    API->>PG: validate invite + uniqueness + password policy
    API->>PG: tx INSERT users, sessions#59; use_count + 1
    API-->>W: 201 {user, access_token} + pigeon_rt cookie
    W->>WS: connect /ws with auth.token
    WS-->>W: sync.state (empty chat list)
    W-->>G: onboarding screen
```

#### UC-2 — Log in

| Field | Value |
|---|---|
| Primary actor | Guest (registered, logged out) |
| Traces | F-AUTH-2, F-AUTH-4, F-AUTH-9, F-AUTH-11 → FR-AUTH-\* |
| Phase | P0 |
| Preconditions | Account exists and is not suspended; fewer than 5 failed attempts in the last 15 min for this account. |
| Trigger | Guest submits the login form. |
| Postconditions | New Session (device label from User-Agent, IP, `last_active_at`); access JWT issued (15 min) + rotating refresh cookie (30 d); `session.created` emitted to the user's other sessions; failed-attempt counter reset. |

**Main success scenario**

1. Guest enters username-or-email + password; client submits `POST /api/v1/auth/login`.
2. Server verifies credentials against the stored password hash and checks lockout counters (per account and per IP).
3. 2FA is not enabled → server creates the Session (evicting the oldest if 10 already exist), returns `200` with the access JWT, sets `pigeon_rt`.
4. Client connects `/ws`; receives `sync.state`; renders the chat list from `sync.state` + `GET /api/v1/chats`.
5. Other sessions receive `session.created` (visible in UC-5's session list).

**Alternative flows**

- **A1 — 2FA enabled.** Step 3 instead returns `401`, `code: TOTP_REQUIRED`, with a single-use `totp_ticket` (TTL 5 min) → continue in UC-3.
- **A2 — Forgot password.** Guest requests a reset (F-AUTH-8): time-limited emailed link (≤3 reset emails/hour per account); completing it revokes all sessions.
- **A3 — Session eviction.** An 11th login evicts the oldest session, which receives `session.revoked` and is disconnected.

**Exception flows**

- **E1 — Bad credentials.** → `401`, `code: INVALID_CREDENTIALS` (identical message whether username or password was wrong).
- **E2 — Lockout.** 5 failures/15 min per account → `429`, `code: RATE_LIMITED`, `Retry-After: 900`; independent cap of 20 attempts/hour per IP.
- **E3 — Suspended account.** → `403`, `code: ACCOUNT_SUSPENDED`.

#### UC-3 — Log in with 2FA (TOTP challenge)

| Field | Value |
|---|---|
| Primary actor | Guest |
| Traces | F-AUTH-5, F-AUTH-6 → FR-AUTH-\* |
| Phase | P0 |
| Preconditions | UC-2 steps 1–2 succeeded; TOTP (RFC 6238) previously enrolled via settings — QR provisioning + 10 single-use recovery codes (F-AUTH-5, flow detailed in docs/04-fsd.md); client holds a valid `totp_ticket`. |
| Trigger | Server responded `TOTP_REQUIRED` (UC-2 A1). |
| Postconditions | Same as UC-2; consumed recovery codes (if used) are invalidated; `totp_ticket` is consumed. |

**Main success scenario**

1. Client shows the 6-digit code prompt.
2. Guest enters the current TOTP code from their authenticator app.
3. Client submits `POST /api/v1/auth/totp {totp_ticket, code}`.
4. Server validates the code against the shared secret with a ±1 time-step (30 s) tolerance window and replay protection (a given code is accepted once).
5. Session is created exactly as in UC-2 step 3; login completes (UC-2 steps 4–5).

**Alternative flows**

- **A1 — Recovery code.** Guest chooses "use recovery code" and enters one of the 10 codes; on success it is marked used and the client displays how many remain (prompting re-enrollment at 0).

**Exception flows**

- **E1 — Wrong code.** → `401`, `code: TOTP_INVALID`; wrong-code attempts count toward the same 5/15 min lockout as passwords.
- **E2 — Ticket expired.** `totp_ticket` older than 5 min or already used → `401`, `code: UNAUTHORIZED`; client restarts UC-2.

#### UC-4 — Add a device (new session)

| Field | Value |
|---|---|
| Primary actor | Member |
| Secondary actors | System (sync bootstrap) |
| Traces | F-AUTH-9, F-AUTH-10, F-SET-2, F-MSG-3, F-CHAT-5 → FR-AUTH-\*, FR-SET-\* |
| Phase | P0 |
| Preconditions | CP-1 achievable on the new device (knows credentials + 2FA); fewer than 10 active sessions (else A3 of UC-2 applies). |
| Trigger | Member logs in on a second browser/device (e.g. phone after desktop). |
| Postconditions | Independent Session with its own refresh token and 1 WS connection; local Dexie cache warmed; drafts, read markers, folders, and mute state identical across devices. |

**Main success scenario**

1. Member completes UC-2 (and UC-3 if enrolled) on the new device.
2. Client opens `/ws`; `sync.state` delivers per-chat `{chat_id, last_seq, unread_count, unread_mentions}` and the presence snapshot.
3. Client fetches the chat list (`GET /api/v1/chats`) and lazily loads the newest page of messages per opened chat (`GET .../messages?limit=50`), persisting to Dexie.
4. Drafts (F-CHAT-5) arrive with chat payloads; subsequent edits on either device fan out via `chat.draft_updated` to own sessions only.
5. Existing devices show the new session in Settings → Devices via `session.created`.

**Alternative flows**

- **A1 — PWA install.** Member installs the app (Web App Manifest); the service worker caches the shell so cold start renders cached chats before the network answers (NFR-6: p75 < 2.5 s on 4G).
- **A2 — Push opt-in.** On first run the client offers notifications; acceptance creates a PushSubscription via `POST /api/v1/push-subscriptions` bound to this Session (used in UC-20).

**Exception flows**

- **E1 — Session cap.** 10 sessions already active → oldest is evicted and receives `session.revoked` (UC-2 A3).
- **E2 — Clock skew breaks TOTP.** Device clock off by >30 s → repeated `TOTP_INVALID`; UI hints to check device time or use a recovery code.

#### UC-5 — Review and revoke sessions

| Field | Value |
|---|---|
| Primary actor | Member |
| Traces | F-AUTH-3, F-AUTH-4, F-AUTH-10 → FR-AUTH-\* |
| Phase | P0 |
| Preconditions | CP-1; ≥1 active session. To revoke *other* sessions the current session must be older than 24 h (anti-hijack guard, decision recorded in §5). |
| Trigger | Member opens Settings → Devices, or suspects account compromise. |
| Postconditions | Revoked sessions' refresh tokens invalidated and WS connections closed; their PushSubscriptions deleted; remaining sessions unaffected. |

**Main success scenario**

1. Client calls `GET /api/v1/sessions`; server returns all sessions (device label, IP, created, `last_active_at`, current-session marker).
2. Member selects a stale session and confirms revocation.
3. Client calls `DELETE /api/v1/sessions/{session_id}`.
4. Server revokes the refresh token, deletes the session's PushSubscriptions, and emits `session.revoked {session_id}` to the user's sockets; the targeted socket disconnects immediately and its access JWT dies within ≤15 min (its refresh path is closed).
5. Session list re-renders without the revoked entry.

**Alternative flows**

- **A1 — Terminate all others.** `DELETE /api/v1/sessions/others` revokes everything except the current session (one confirmation dialog).
- **A2 — Logout (self).** `POST /api/v1/auth/logout` revokes the current session, clears `pigeon_rt`, wipes the local Dexie cache, returns to the login screen (F-AUTH-3).

**Exception flows**

- **E1 — Young session.** Current session <24 h old attempts to revoke others → `403`, `code: FORBIDDEN`, detail explains the 24 h guard.
- **E2 — Refresh token reuse detected.** A rotated (already used) refresh token is presented → server revokes the whole session chain, responds `401`, `code: SESSION_REVOKED`; both the legitimate client and the attacker are logged out (F-AUTH-4).

### 3.2 People

#### UC-6 — Add contact and view presence

| Field | Value |
|---|---|
| Primary actor | Member |
| Traces | F-USER-3, F-USER-4, F-USER-5, F-USER-6, F-USER-7 → FR-USER-\* |
| Phase | P0 |
| Preconditions | CP-1; target user exists and has not blocked the actor. |
| Trigger | Member searches for a friend by @username or opens a profile from a group member list. |
| Postconditions | Directed Contact edge stored (with optional alias); contact appears in the contact list with live presence; `contact.added` synced to the actor's other sessions. |

**Main success scenario**

1. Member types in search; client queries `GET /api/v1/users?username=<prefix>` (exact/prefix match, F-USER-7).
2. Member opens the profile (display name, @username, bio ≤140 chars, avatar) and taps "Add to contacts", optionally setting an alias.
3. Client calls `POST /api/v1/contacts {user_id, alias}`.
4. Server inserts the Contact edge and emits `contact.added` to the actor's own sessions.
5. Contact list shows the user sorted by name or last seen (F-USER-4); presence dot is live: online while ≥1 socket connected, else "last seen at HH:MM" (F-USER-5/6). `user.presence_changed` fan-out is throttled to ≥30 s per user.

**Alternative flows**

- **A1 — Remove contact.** `DELETE /api/v1/contacts/{user_id}` → `contact.removed` to own sessions; any existing 1:1 chat is untouched.
- **A2 — Privacy-restricted last seen (P1).** If the target's F-SET-5 setting hides last seen from the actor, the profile shows "last seen recently" and no timestamp.

**Exception flows**

- **E1 — Blocked by target.** Presence and last seen render as unavailable; adding the contact succeeds (edge is directed) but messaging fails per CP-4.
- **E2 — Unknown username.** Empty result set; UI offers no invite mechanism (registration is invite-code-only, UC-1).

#### UC-7 — Block a user

| Field | Value |
|---|---|
| Primary actor | Member |
| Traces | F-USER-8, F-SET-3 → FR-USER-\*, FR-SET-\* |
| Phase | P0 |
| Preconditions | CP-1; target is another instance user. |
| Trigger | Member taps Block on a profile, or via Settings → Blocked users. |
| Postconditions | Directed Block edge stored; blocked user cannot send messages to the actor (their sends fail with `USER_BLOCKED`), sees no presence/last-seen for the actor, and (from P2 stories) cannot see the actor's stories; existing shared groups are unaffected. |

**Main success scenario**

1. Member confirms the block dialog.
2. Client calls `POST /api/v1/blocks {user_id}`.
3. Server inserts the Block edge; presence fan-out to the blocked user stops immediately; existing 1:1 chat remains in both lists but the blocked side's composer submissions are rejected.
4. Settings → Blocked users (F-SET-3) lists the user with an Unblock action.

**Alternative flows**

- **A1 — Unblock.** `DELETE /api/v1/blocks/{user_id}`; messaging and presence resume prospectively (no backfill of presence history).

**Exception flows**

- **E1 — Blocked user sends anyway.** Their `POST .../messages` in the 1:1 chat → `403`, `code: USER_BLOCKED`; their client shows "You can't message this user."
- **E2 — Self-block attempt.** → `400`, `code: VALIDATION_FAILED`.

### 3.3 Messaging

#### UC-8 — Start a 1:1 chat

| Field | Value |
|---|---|
| Primary actor | Member |
| Traces | F-CHAT-1, F-CHAT-2, F-CHAT-5 → FR-CHAT-\* |
| Phase | P0 |
| Preconditions | CP-1, CP-4. |
| Trigger | Member taps "Message" on a profile/contact, or selects a user from search. |
| Postconditions | Exactly one `private` Chat exists for the pair (idempotent); both users have ChatMember rows; chat appears in both chat lists on first message. |

**Main success scenario**

1. Client calls `POST /api/v1/chats {type: "private", user_id}`.
2. Server finds an existing private chat for the pair or creates one (Chat with `last_seq = 0` + two ChatMembers) in a transaction; repeated calls return the same chat (idempotent, F-CHAT-2).
3. Server emits `chat.created` to both users' sessions (on creation only).
4. Client opens the conversation view with an empty history and a synced Draft slot (F-CHAT-5).
5. The chat surfaces in the counterpart's chat list when the first message arrives (UC-9), with last-message preview, time, and unread badge (F-CHAT-1, F-CHAT-3).

**Alternative flows**

- **A1 — Existing chat.** Step 2 returns the existing chat (`200` not `201`); client just navigates to it.
- **A2 — Draft persistence.** Member types but navigates away: draft (≤4,096 UTF-16 code units, optional reply target) is saved and `chat.draft_updated` syncs it to their other sessions.

**Exception flows**

- **E1 — Blocked pair.** CP-4 violated → chat may open read-only from history, but sends fail with `USER_BLOCKED`.
- **E2 — Deleted account target.** Target has `deleted_at` set → profile renders "Deleted Account"; `POST /api/v1/chats` → `404`, `code: NOT_FOUND`.

#### UC-9 — Send a text message

| Field | Value |
|---|---|
| Primary actor | Member |
| Secondary actors | System (fan-out, push); Bot (P2, A5) |
| Traces | F-MSG-1, F-MSG-2, F-MSG-3, F-MSG-12, F-MSG-14, F-MSG-15, F-MSG-20 → FR-MSG-\*; NFR-2 |
| Phase | P0 |
| Preconditions | CP-1, CP-3 with `can_send_messages`, CP-4 (private chats); slow mode interval elapsed if set (P1). |
| Trigger | Member presses Send (Enter / send button). |
| Postconditions | Message persisted with the next per-chat `seq` (foundation §4.2 (2)); all members' online sessions received `message.new`; push jobs enqueued for offline members within 5 s of persist; sender's bubble in "sent" state; recipient render within p95 < 500 ms (NFR-2). |

**Main success scenario**

1. While typing, client emits `chat.typing {chat_id, is_typing: true}` over WS, throttled to 1 per 4 s (F-MSG-15).
2. Member presses Send; client generates `client_msg_id` (UUIDv7), renders an optimistic bubble (state `sending`), clears the draft.
3. Client calls `POST /api/v1/chats/{chat_id}/messages {client_msg_id, type: "text", text, entities[]}` (text ≤4,096 UTF-16 code units; entities per F-MSG-2: bold, italic, underline, strikethrough, spoiler, monospace, links).
4. Server validates membership, permissions, blocks, rate limits (20 msg/min per chat, 60/min global).
5. In one transaction: `chats.last_seq + 1` → INSERT Message with that `seq`; `client_msg_id` uniqueness per chat makes retries idempotent.
6. Server publishes to Redis; the Socket.IO gateway emits `message.new` (full Message with `seq`) to room `chat:{chat_id}` — recipients and the sender's other sessions.
7. REST response `201` returns the canonical Message; the optimistic bubble reconciles by `client_msg_id` → state `sent`.
8. System enqueues a push job for members with no active session (→ UC-20).
9. When a recipient views the message, their client sends `chat.read {chat_id, last_read_seq}`; sender's sessions receive `chat.read` and mark the message read (delivery model sent → read, deviation D10).

**Alternative flows**

- **A1 — Mention.** Typing `@` opens autocomplete over chat members; a mention entity highlights and increments the target's `unread_mentions` (F-MSG-12).
- **A2 — Link preview.** Server detects the first URL, fetches Open Graph data asynchronously (LinkPreview cache), then emits `message.edited` carrying the preview; sender can disable the preview per message (F-MSG-14).
- **A3 — Silent send (P1).** `{silent: true}` suppresses recipient notifications (F-MSG-20, F-NOTIF-7); message delivery is otherwise identical.
- **A4 — Offline outbox.** No connectivity: message stays in the Dexie outbox (state `sending`); UC-21 step 8 flushes it after reconnect; `client_msg_id` guarantees no duplicates.
- **A5 — Bot sender (P2).** A Bot posts via `POST /api/v1/bot/<token>/sendMessage`; steps 4–8 identical (bot rate limits: 30 req/s per bot, 20 msg/min per chat).

**Exception flows**

- **E1 — Rate limited.** → `429`, `code: RATE_LIMITED`; client retries after `Retry-After` keeping the optimistic bubble in `sending`.
- **E2 — Slow mode (P1).** → `429`, `code: SLOW_MODE_ACTIVE` with seconds remaining; composer shows a countdown.
- **E3 — Blocked / no permission.** `USER_BLOCKED` or `FORBIDDEN` (missing `can_send_messages`) → bubble flips to `failed` with retry/delete options.
- **E4 — Kicked mid-send.** Membership gone → `403`, `code: CHAT_ACCESS_DENIED`.

```mermaid
sequenceDiagram
    autonumber
    actor A as Alice
    participant AC as Alice client
    participant API as NestJS API
    participant PG as PostgreSQL
    participant R as Redis pub-sub + BullMQ
    participant WS as Socket.IO gateway
    participant BC as Bob client (online)
    participant PW as Push worker

    A->>AC: press Send
    AC->>AC: optimistic bubble, client_msg_id (UUIDv7)
    AC->>API: POST /chats/{chat_id}/messages {client_msg_id, text}
    API->>PG: tx: last_seq + 1, INSERT messages (seq)
    API->>R: publish message.new to chat room
    API-->>AC: 201 Message {id, seq} - bubble state sent
    R-->>WS: fan-out
    WS-->>BC: message.new (full Message with seq)
    WS-->>AC: message.new (Alice's other sessions)
    API->>R: enqueue push job for offline members
    PW->>PW: Bob online and unmuted? yes - skip push
    BC->>WS: chat.read {chat_id, last_read_seq}
    WS-->>AC: chat.read - Alice sees message as read
    Note over AC,BC: send to recipient render p95 < 500 ms (NFR-2)
```

#### UC-10 — Reply to a message

| Field | Value |
|---|---|
| Primary actor | Member |
| Traces | F-MSG-5 → FR-MSG-\* |
| Phase | P0 |
| Preconditions | As UC-9; target message exists in the chat and is visible to the actor. |
| Trigger | Member swipes/right-clicks a message and chooses Reply. |
| Postconditions | New message stored with `reply_to_message_id`; recipients see a quoted preview linked to the original. |

**Main success scenario**

1. Composer shows the quoted preview (sender + first line) above the input.
2. Member types and sends; UC-9 steps 2–8 run with `reply_to_message_id` set.
3. Recipients render the quote; tapping it scrolls/jumps to the original `seq`, loading intermediate history via cursor pagination if needed (F-MSG-4).

**Alternative flows**

- **A1 — Cancel reply.** Member dismisses the quote; the message sends as a plain UC-9 message. The reply target is part of the Draft, so it survives device switches.

**Exception flows**

- **E1 — Original deleted later.** Quote renders "Deleted message" (tombstone keeps `seq`, foundation §4.2 (4)); jump lands on the tombstone position.

#### UC-11 — Edit a message

| Field | Value |
|---|---|
| Primary actor | Member (author) |
| Traces | F-MSG-7 → FR-MSG-\* |
| Phase | P0 |
| Preconditions | CP-1, CP-3; actor is the author; message ≤48 h old; message not deleted; type is editable (`text`, or media caption). |
| Trigger | Member chooses Edit on their own message. |
| Postconditions | Message text/entities updated in place, `edited_at` set (no version history in P0); all members see the "edited" label live. |

**Main success scenario**

1. Composer loads the existing text/entities in edit mode.
2. Member changes the text and confirms.
3. Client calls `PATCH /api/v1/chats/{chat_id}/messages/{message_id} {text, entities}`.
4. Server checks authorship and the 48 h window, updates in place, sets `edited_at`.
5. `message.edited` (updated Message) fans out to room `chat:{chat_id}`; all clients re-render with the "edited" label.

**Alternative flows**

- **A1 — Edit a caption.** Same flow against a `media` message's caption (≤1,024 UTF-16 code units).

**Exception flows**

- **E1 — Window expired.** >48 h → `403`, `code: EDIT_WINDOW_EXPIRED`; UI hides Edit for stale messages proactively.
- **E2 — Not the author.** → `403`, `code: FORBIDDEN` (admins cannot edit others' messages; they can only delete, UC-12).

#### UC-12 — Delete a message for everyone

| Field | Value |
|---|---|
| Primary actor | Member (author) or Group Admin with `can_delete_messages` |
| Traces | F-MSG-8, F-MSG-9 → FR-MSG-\* |
| Phase | P0 |
| Preconditions | CP-1, CP-3; author within 48 h of send, or admin/owner with `can_delete_messages` (no window). |
| Trigger | Member selects Delete → "Delete for everyone". |
| Postconditions | `messages.deleted_at` set and content nulled (tombstone keeps `seq`, so ordering and gap recovery are unaffected); every member's clients removed the bubble; attachments' MinIO objects queued for garbage collection. |

**Main success scenario**

1. Member selects one or more own messages (multi-select ≤100) and chooses Delete.
2. Dialog offers "Delete for me" and — when permitted — "Delete for everyone"; member picks the latter.
3. Client calls `DELETE /api/v1/chats/{chat_id}/messages {message_ids[], for_everyone: true}`.
4. Server validates the window/permission per message, tombstones the rows, nulls text/entities, marks attachments for async deletion.
5. `message.deleted {chat_id, message_ids[], for_everyone: true}` fans out; clients drop the bubbles and recompute unread counts and last-message previews.

**Alternative flows**

- **A1 — Delete for me.** Server inserts MessageHide rows for the actor; `message.deleted {for_everyone: false}` goes to the actor's own sessions only; other members are unaffected (F-MSG-8).
- **A2 — Admin cleanup.** Group Admin with `can_delete_messages` deletes any member's messages with no time window (foundation §6.5).

**Exception flows**

- **E1 — Window expired.** Author, >48 h, not admin → `403`, `code: DELETE_WINDOW_EXPIRED`; dialog offers "Delete for me" instead.
- **E2 — Mixed batch.** Some IDs fail validation → server deletes none (`422`, `code: VALIDATION_FAILED`, `errors[]` lists offending IDs); client narrows the selection.

#### UC-13 — React to a message

| Field | Value |
|---|---|
| Primary actor | Member |
| Traces | F-MSG-10, F-MEDIA-14 (custom emoji, P1) → FR-MSG-\* |
| Phase | P0 |
| Preconditions | CP-1, CP-3; message visible and not deleted. |
| Trigger | Member long-presses/hovers a message and picks an emoji. |
| Postconditions | Exactly one Reaction per (user, message) exists; all members see updated counts live. |

**Main success scenario**

1. Reaction bar shows frequent emoji + full picker.
2. Client calls `PUT /api/v1/chats/{chat_id}/messages/{message_id}/reaction {emoji}` (PUT = idempotent set; any Unicode emoji in P0).
3. Server upserts the Reaction (replacing the actor's previous emoji if different).
4. `message.reactions_updated {chat_id, message_id, reactions}` fans out with per-emoji counts and (on demand) the who-reacted list.
5. Rate limit 30 reactions/min per user.

**Alternative flows**

- **A1 — Toggle off.** Picking the same emoji again (or `DELETE .../reaction`) removes the reaction.
- **A2 — Custom emoji (P1).** Reaction references a Sticker with `kind = custom_emoji` from an installed StickerSet.

**Exception flows**

- **E1 — Rate limited.** → `429 RATE_LIMITED`; client reverts the optimistic reaction chip.
- **E2 — Message deleted concurrently.** → `404 NOT_FOUND`; client drops the chip when `message.deleted` arrives.

#### UC-14 — Forward messages

| Field | Value |
|---|---|
| Primary actor | Member |
| Traces | F-MSG-6, F-CHAT-11 (Saved Messages, P1) → FR-MSG-\* |
| Phase | P0 |
| Preconditions | CP-1; CP-3 in the source chat; CP-3 with `can_send_messages` in each target chat; batch ≤100 messages. |
| Trigger | Member multi-selects messages and taps Forward, then picks target chat(s). |
| Postconditions | New Message rows in each target chat (fresh `seq` per target) with origin attribution (original sender, original chat where applicable); originals untouched. |

**Main success scenario**

1. Member selects 1–100 messages and one or more target chats.
2. Client calls `POST /api/v1/chats/{target_chat_id}/messages/forward {from_chat_id, message_ids[], client_msg_id}` per target.
3. Server copies content and attachment references (no media re-upload; Attachments are shared by object key), stamping forward-origin metadata.
4. Each target chat's members receive `message.new` per forwarded message, in original relative order.

**Alternative flows**

- **A1 — Forward to Saved Messages (P1).** Target is the actor's `saved`-type chat; acts as a bookmark (F-CHAT-11).
- **A2 — (not supported).** Forwarding without attribution (Telegram's "hide sender names") is deliberately unsupported: F-MSG-6/FR-MSG-8 require origin attribution on every forwarded copy, and `POST /chats/{chat_id}/messages/forward` carries no such flag.

**Exception flows**

- **E1 — No access to a target.** That target fails with `CHAT_ACCESS_DENIED`; other targets proceed; client reports per-target results.
- **E2 — Batch too large.** >100 → `422 VALIDATION_FAILED` before any copy.

#### UC-15 — Send a media album

| Field | Value |
|---|---|
| Primary actor | Member |
| Secondary actors | System (sharp/ffmpeg workers) |
| Traces | F-MEDIA-1, F-MEDIA-2, F-MEDIA-3, F-MEDIA-4, F-MEDIA-5, F-MEDIA-6, F-MEDIA-7 → FR-MEDIA-\*; NFR-4 |
| Phase | P0 |
| Preconditions | CP-1, CP-3 with `can_send_media`; 2–10 photos/videos selected; each file ≤2 GiB; ≤30 uploads per 10 min remaining. |
| Trigger | Member picks multiple photos/videos in the attach dialog and confirms. |
| Postconditions | One album Message (`type = media`) with 2–10 Attachments carrying album positions; thumbnails + blurhash available; video playback variants transcoding or ready; upload success counted toward NFR-4 (≥99%). |

**Main success scenario**

1. Client shows the album composer (collage preview, one shared caption ≤1,024 UTF-16 code units, per-item remove).
2. For each item: `POST /api/v1/media/uploads {filename, size, mime}` → `upload_id`; then chunk `PUT`s of 8 MiB with ≤4 concurrent chunks, ≤3 files uploading in parallel; then `POST /api/v1/media/uploads/{upload_id}/complete` → Attachment reference.
3. Photos are auto-compressed client-side to longest side ≤2,560 px (original preserved only with "send as file", A2); the server computes blurhash + thumbnail synchronously for photos at complete.
4. Client sends one message: `POST .../messages {client_msg_id, type: "media", caption, attachments: [{attachment_id, album_position}]}` (positions 1–10).
5. `message.new` fans out; recipients render the collage instantly from blurhash placeholders, then thumbnails, then full media via short-lived presigned MinIO URLs.
6. For videos, the ffmpeg worker produces the H.264/AAC MP4 playback variant + poster off the request path; when ready the server emits `message.edited` with the updated Attachment variant info.
7. Tapping an item opens the media viewer (zoom, swipe across the album, download, jump-to-message; F-MEDIA-7).

**Alternative flows**

- **A1 — Resume after network loss.** Client re-queries upload state and resumes from the last acknowledged chunk (F-MEDIA-5); incomplete uploads expire after 24 h.
- **A2 — Send as file.** Item is sent uncompressed as a `file`-kind Attachment (F-MEDIA-3) and is excluded from the album collage.
- **A3 — Single item.** One item sends as a plain photo/video message (no album grouping; albums require 2–10 items).

**Exception flows**

- **E1 — Too large.** >2 GiB → `413`, `code: FILE_TOO_LARGE` at upload creation; item flagged in the composer.
- **E2 — Unsupported type.** → `415`, `code: UNSUPPORTED_MEDIA_TYPE`.
- **E3 — Transcode failure.** Worker marks the Attachment failed; recipients keep the original for download; sender sees a "processing failed, sent as file" notice.
- **E4 — Upload quota.** >30 files/10 min → `429 RATE_LIMITED`.

Upload lifecycle (one item):

```mermaid
stateDiagram-v2
    [*] --> created: POST /media/uploads
    created --> uploading: first chunk PUT (8 MiB)
    uploading --> uploading: next chunks, up to 4 parallel
    uploading --> paused: network loss or user pause
    paused --> uploading: resume from last acked chunk
    uploading --> processing: complete - chunks assembled and verified
    processing --> ready: thumbnail + blurhash done (photos sync, video transcode async)
    processing --> failed: transcode or validation error
    created --> cancelled: cancel or 24 h TTL
    uploading --> cancelled: cancel or 24 h TTL
    paused --> cancelled: cancel or 24 h TTL
    ready --> [*]: attachment referenced by message send
```

#### UC-16 — Send a voice message

| Field | Value |
|---|---|
| Primary actor | Member |
| Secondary actors | System (waveform extraction) |
| Traces | F-MEDIA-8 → FR-MEDIA-\* |
| Phase | P1 |
| Preconditions | CP-1, CP-3 with `can_send_media`; browser microphone permission granted. |
| Trigger | Member holds the mic button in the composer. |
| Postconditions | Message `type = voice` with an Opus Attachment (duration ≤30 min), waveform peaks, playable at 1×/1.5×/2×. |

**Main success scenario**

1. Member holds the mic button; client records Opus (MediaRecorder), showing elapsed time; slide-up locks hands-free recording.
2. Member releases (or taps send in locked mode); recording stops at ≤30 min.
3. Client uploads via the UC-15 chunk pipeline; the media worker extracts duration and a 100-bucket waveform peak array stored on the Attachment.
4. Client sends `POST .../messages {client_msg_id, type: "voice", attachments: [{attachment_id}]}`.
5. Recipients see the waveform bubble; playback offers speed control and the waveform doubles as a seek bar.

**Alternative flows**

- **A1 — Slide to cancel.** Slide-left during recording discards everything; nothing is uploaded.
- **A2 — Preview before send.** In locked mode the member can stop, listen, then send or discard.

**Exception flows**

- **E1 — Mic permission denied.** Browser prompt refused → inline help explaining how to re-enable; no recording starts.
- **E2 — Length cap.** Recording auto-stops at 30 min and is kept, ready to send.

#### UC-17 — Pin a message

| Field | Value |
|---|---|
| Primary actor | Member (1:1) or Group Admin with `can_pin_messages` |
| Traces | F-MSG-13, F-MSG-16 (P1), F-GRP-15 → FR-MSG-\* |
| Phase | P0 (single pin); P1 (≤100 pins) |
| Preconditions | CP-1, CP-3; in groups/channels: `can_pin_messages` (per member defaults or admin flags). In 1:1 chats either party may pin. |
| Trigger | Member selects Pin on a message. |
| Postconditions | PinnedMessage row exists (ordered, with pinner and time); all members see the pinned banner; optional notification sent. |

**Main success scenario**

1. Member chooses Pin; dialog offers "notify all members" (checked by default in groups).
2. Client calls `POST /api/v1/chats/{chat_id}/messages/{message_id}/pin {notify}`.
3. Server inserts the PinnedMessage and emits `message.pinned {chat_id, message_id, pinned_by}`.
4. In groups, a service message "X pinned a message" is appended (F-GRP-15) unless notify is off.
5. All clients show the pinned banner; tapping it jumps to the message.

**Alternative flows**

- **A1 — Unpin.** `DELETE .../pin` → `message.unpinned`; banner clears (or shows the next-newest pin, P1).
- **A2 — Multiple pins (P1).** Up to 100 pinned messages per chat; banner cycles on tap; a pinned-messages list view shows all (F-MSG-16).

**Exception flows**

- **E1 — No permission.** → `403 FORBIDDEN`; the Pin action is hidden proactively when flags are known client-side.
- **E2 — Pin limit (P1).** 101st pin → `409 CONFLICT`, detail "pin limit 100 reached".

#### UC-18 — Search messages

| Field | Value |
|---|---|
| Primary actor | Member |
| Traces | F-SRCH-1, F-SRCH-2, F-SRCH-3 (P1), F-SRCH-4 (P1), F-SRCH-5 (P1) → FR-SRCH-\* |
| Phase | P0 (in-chat + chat list); P1 (global, filters, jump-to-date) |
| Preconditions | CP-1; for in-chat search CP-3; query ≤256 chars; ≤30 searches/min remaining. |
| Trigger | Member opens the search bar in a chat header (in-chat) or the main search field (chat list / global). |
| Postconditions | None (read-only). |

**Main success scenario (in-chat)**

1. Member types a query in the chat's search bar.
2. Client debounces 300 ms, then calls `GET /api/v1/search/messages?chat_id={id}&q={query}&limit=50` (Postgres FTS, deviation D11; delete-for-me and cleared history excluded via MessageHide / `cleared_up_to_seq`).
3. Results list shows snippets with highlighted matches, newest first, cursor-paginated.
4. Up/down arrows navigate matches; selecting one jumps the conversation to that `seq` with the match highlighted.

**Alternative flows**

- **A1 — Chat-list filter.** Main search first filters the cached chat list client-side by chat title / contact name / @username (F-SRCH-2), instantly, no server call.
- **A2 — Global search (P1).** Empty chat context searches all chats plus users and public chats via `GET /api/v1/search?q=`, ranked (F-SRCH-3).
- **A3 — Filters (P1).** Chips restrict by type — media, files, links, voice — and by sender (F-SRCH-4).
- **A4 — Jump to date (P1).** Calendar picker navigates to the first message on a date (F-SRCH-5).

**Exception flows**

- **E1 — Rate limited.** → `429 RATE_LIMITED`; input disabled for `Retry-After`.
- **E2 — Overlong query.** >256 chars → client truncates and shows a hint (server would answer `VALIDATION_FAILED`).

#### UC-19 — Mute a chat

| Field | Value |
|---|---|
| Primary actor | Member |
| Traces | F-CHAT-6, F-NOTIF-3, F-NOTIF-5, F-NOTIF-6 → FR-CHAT-\*, FR-NOTIF-\* |
| Phase | P0 |
| Preconditions | CP-1, CP-3. |
| Trigger | Member opens the chat's ⋮ menu or profile header and picks Mute. |
| Postconditions | NotificationSetting override stored for (user, chat) with `mute_until` (now+1 h / now+8 h / `null` = forever); no push or sound from this chat; unread count still accrues but renders gray and is excluded from the PWA app badge total (decision recorded in §5). |

**Main success scenario**

1. Member picks a duration: 1 hour, 8 hours, or forever (F-NOTIF-5).
2. Client calls `PUT /api/v1/settings/notifications {chat_id, mute_until}` (NotificationSetting with `chat_id` set = per-chat override; `chat_id: null` = global scope).
3. Server stores the override; the push pipeline (UC-20) consults it before dispatch.
4. All the member's sessions reflect the muted state (crossed bell icon) via settings sync.
5. When `mute_until` passes, the override lapses automatically; no event is needed (evaluated at read time).

**Alternative flows**

- **A1 — Unmute.** Same endpoint with `mute_until: now` semantics (`PUT` with `mute_until` cleared).
- **A2 — Global toggles.** Master switches per chat type — private chats, groups, channels — and sound on/off (F-NOTIF-3), same resource with `chat_id: null`.
- **A3 — Mention override.** A mention in a muted group still badges `unread_mentions` (F-CHAT-3) and still pushes, overriding the mute (FR-MSG-14, FR-NOTIF-8).

**Exception flows**

- **E1 — Conflicting concurrent updates.** Last-write-wins on the (user, chat) row; later `PUT` replaces earlier.

### 3.4 System-driven flows

#### UC-20 — Receive a web push notification

| Field | Value |
|---|---|
| Primary actor | Member (recipient); initiating actor: System (push worker) |
| Traces | F-NOTIF-1, F-NOTIF-2, F-NOTIF-4, F-NOTIF-6, F-SET-2 → FR-NOTIF-\* |
| Phase | P0 |
| Preconditions | Recipient granted notification permission and has ≥1 PushSubscription (UC-4 A2); message's chat not muted (UC-19); message not silent (F-MSG-20). |
| Trigger | A message is persisted for a chat where the recipient has **no connected WS session** (or no focused tab, for in-app handling see A1). |
| Postconditions | OS-level notification displayed by the service worker; PWA app badge updated (Badging API); tap opens the chat at the message. |

**Main success scenario**

1. UC-9 step 8 enqueued a BullMQ push job referencing the message and recipient set.
2. Push worker filters recipients: skip if any session's socket is connected, if the chat is muted (unless the message mentions the recipient, FR-MSG-14), if the sender is blocked, or if the message is silent.
3. Worker sends Web Push (VAPID) to each remaining recipient's PushSubscriptions, targeted to be enqueued <5 s after persist (foundation §7 supporting targets).
4. The recipient's service worker receives the push and shows a notification: sender name, chat title, text preview — or a generic "New message" if preview privacy is on (F-NOTIF-4) — and updates the app badge with the total unread across unmuted chats (F-NOTIF-6).
5. Member taps the notification; the PWA focuses/opens deep-linked to `chat_id` and scrolls to the newest message; `chat.read` is sent once rendered.

**Alternative flows**

- **A1 — App open but unfocused chat.** No push; the client shows an in-app toast + title/badge update instead (F-NOTIF-2).
- **A2 — Multiple devices.** Every subscribed session gets the push; opening the chat on one device sends `chat.read`, and other devices clear/collapse the notification on receipt of the read state.

**Exception flows**

- **E1 — Expired subscription.** Push service returns `404`/`410` → server deletes the PushSubscription; the client re-subscribes on next launch.
- **E2 — Push service unreachable.** BullMQ retries with exponential backoff; undeliverable pushes are dropped after retries (messages themselves are never lost — they sync via UC-21).

#### UC-21 — Reconnect and gap recovery

| Field | Value |
|---|---|
| Primary actor | System (Socket.IO gateway + client sync engine); beneficiary: Member |
| Traces | F-MSG-3, F-MSG-4, F-CHAT-3, F-AUTH-4 → FR-MSG-\*; NFR-3 |
| Phase | P0 |
| Preconditions | CP-1 (refresh possible); client has a Dexie cache with per-chat `last_seq` watermarks. |
| Trigger | Network drop, laptop sleep/wake, server restart, or tab resume — any WS disconnect. |
| Postconditions | Client state converged with the server: no missing `seq` in any cached chat window; unread counts and read markers correct; outbox flushed; total reconnect + recovery p95 < 5 s (NFR-3). |

**Main success scenario**

1. Socket.IO detects the drop and retries with exponential backoff + jitter.
2. If the access JWT expired during the outage, the client first calls `POST /api/v1/auth/refresh` (rotating `pigeon_rt`), then reconnects `/ws` with the fresh token.
3. On connect, the server emits `sync.state`: per-chat `{chat_id, last_seq, unread_count, unread_mentions}` + presence snapshot.
4. Client compares each chat's server `last_seq` with its local watermark in Dexie.
5. For each gapped chat: `GET /api/v1/chats/{chat_id}/messages?after_seq={local_last_seq}&limit=100`, paging by cursor until caught up; messages apply strictly in `seq` order.
6. Edits, deletions, and reaction changes that occurred offline are reconciled because backfilled Message objects carry current state (`edited_at`, tombstones, reaction summaries).
7. Unread counters and the app badge recompute from `last_read_seq` vs `last_seq`.
8. The Dexie outbox flushes queued sends (UC-9 A4); `client_msg_id` idempotency prevents duplicates even if the original POST had actually landed.

**Alternative flows**

- **A1 — Large gap.** If a chat's gap exceeds 500 messages, the client abandons incremental backfill for that chat: it drops the local tail and reloads a fresh window around `last_read_seq`, marking older cache pages stale for lazy reload (decision recorded in §5).
- **A2 — Cold start.** Empty Dexie (new device / cleared cache) degrades to UC-4's bootstrap: `sync.state` + newest page per opened chat.

**Exception flows**

- **E1 — Refresh reuse detected.** `SESSION_REVOKED` → full logout, cache wipe, login screen (UC-5 E2).
- **E2 — Membership changed offline.** A chat missing from `sync.state` that exists locally means the user left/was removed → client marks it read-only per UC-24 postconditions; new chats in `sync.state` are fetched via `GET /api/v1/chats/{chat_id}`.

```mermaid
sequenceDiagram
    autonumber
    participant C as Client with Dexie cache
    participant API as NestJS API
    participant WS as Socket.IO gateway
    participant PG as PostgreSQL

    Note over C: WS dropped - Socket.IO retries with backoff
    alt access JWT expired during outage
        C->>API: POST /api/v1/auth/refresh (pigeon_rt cookie)
        API-->>C: new access token, rotated refresh token
    end
    C->>WS: reconnect /ws with auth.token
    WS-->>C: sync.state per chat {chat_id, last_seq, unread_count, unread_mentions}
    C->>C: diff server last_seq vs local watermark per chat
    loop each chat with server last_seq greater than local
        C->>API: GET /chats/{chat_id}/messages?after_seq=local&limit=100
        API->>PG: SELECT where seq > after_seq ORDER BY seq
        API-->>C: {items, next_cursor}
        C->>C: apply in seq order, update unread + badge
    end
    C->>API: flush outbox POSTs (stored client_msg_id, idempotent)
    Note over C,PG: reconnect + full gap recovery p95 < 5 s (NFR-3)
```

### 3.5 Groups & channels

#### UC-22 — Create a group

| Field | Value |
|---|---|
| Primary actor | Member (becomes Group Owner) |
| Traces | F-GRP-1, F-GRP-2, F-GRP-7, F-GRP-15 → FR-GRP-\* |
| Phase | P0 |
| Preconditions | CP-1; initial members are instance users who haven't blocked the creator; total members ≤200. |
| Trigger | Member taps New group in the chat list menu. |
| Postconditions | Chat (`type = group`, `last_seq = 1` after the service message) with title ≤128 chars; creator's ChatMember has `role = owner`; default member permissions initialized (all `can_*` member flags on except `can_pin_messages` and `can_change_info`); service message "X created the group" visible. |

**Main success scenario**

1. Member enters a title (≤128 chars) and picks initial members from contacts/search.
2. Client calls `POST /api/v1/chats {type: "group", title, member_ids[]}`.
3. Server creates the Chat, the owner ChatMember, and member ChatMembers in one transaction; appends a `service` message (seq 1) "created the group".
4. `chat.created` (full Chat + own ChatMember) fans out to every added user's sessions; the group appears in all chat lists.
5. Creator optionally sets a description (≤512 chars) and, from P1, a group avatar (F-GRP-11).

**Alternative flows**

- **A1 — Add members later.** Any member with `can_add_members` calls `POST /api/v1/chats/{chat_id}/members {user_ids[]}` (F-GRP-2) → `chat.member_added` + service messages.
- **A2 — Empty group.** Creating with no initial members is allowed; the owner invites via link later (UC-25).

**Exception flows**

- **E1 — Cap exceeded.** Adding beyond 200 members → `409`, `code: MEMBER_LIMIT_REACHED` (deviation D6); partial batches are rejected whole.
- **E2 — Target blocked creator.** That user is silently skipped and reported in the response's `errors[]`; the rest are added.

#### UC-23 — Manage group roles and permissions

| Field | Value |
|---|---|
| Primary actor | Group Owner (roles); Group Admin with relevant flags (member permissions) |
| Traces | F-GRP-5, F-GRP-6, F-GRP-7, F-GRP-14 (P1) → FR-GRP-\* |
| Phase | P0 |
| Preconditions | CP-1, CP-3; actor's role permits the change: only the owner promotes/demotes admins; exactly one owner exists (foundation §4.2 (8)). |
| Trigger | Owner/Admin opens Group info → Members → a member's management sheet, or Group info → Permissions. |
| Postconditions | ChatMember rows updated (role and/or permission override flags); `chat.member_updated` fanned out; changes effective immediately on the next permission check. |

**Main success scenario (promote to admin)**

1. Owner opens the member sheet and taps Promote to admin.
2. Owner toggles the admin's flags from the canonical set: `can_delete_messages`, `can_ban_members`, `can_pin_messages`, `can_change_info`, `can_add_members`, `can_manage_calls`, `can_manage_links` (F-GRP-6).
3. Client calls `PATCH /api/v1/chats/{chat_id}/members/{user_id} {role: "admin", permissions: {...}}`.
4. Server validates the actor is owner, updates the ChatMember, emits `chat.member_updated`; the member list shows the admin badge (F-GRP-9).

**Alternative flows**

- **A1 — Default member permissions.** Admin with `can_change_info` sets group-wide defaults (`can_send_messages`, `can_send_media`, `can_add_members`, `can_pin_messages`, `can_change_info`) via `PATCH /api/v1/chats/{chat_id} {default_permissions}` (F-GRP-7) → `chat.updated`.
- **A2 — Demote admin.** Owner sets `role: "member"`; flags reset to defaults.
- **A3 — Ownership transfer (P1).** Owner picks a member → confirmation with password re-entry → `PATCH` sets the target `role: "owner"` and the actor `role: "admin"` atomically (F-GRP-14); required before the owner can leave (F-GRP-4).
- **A4 — Slow mode (P1).** Admin sets one of 10 s / 30 s / 1 m / 5 m / 15 m / 1 h (F-GRP-13); enforced per member on send (UC-9 E2).

**Exception flows**

- **E1 — Admin edits another admin.** Non-owner attempts role/flag changes on a fellow admin → `403 FORBIDDEN` (only the owner manages admins).
- **E2 — Second owner.** Any request producing two owners → `409 CONFLICT`; transfer is the only path (A3).

#### UC-24 — Kick or ban a member

| Field | Value |
|---|---|
| Primary actor | Group Admin with `can_ban_members` (or Group Owner) |
| Traces | F-GRP-8, F-GRP-15, F-ADMIN-1 (P2), F-ADMIN-2 (P2) → FR-GRP-\*, FR-ADMIN-\* |
| Phase | P0 (kick); P2 (ban / restrict) |
| Preconditions | CP-1, CP-3 with `can_ban_members`; target is a member; target is not the owner; non-owner admins cannot kick other admins (decision recorded in §5). |
| Trigger | Admin opens the member sheet and taps Remove from group. |
| Postconditions | Target's ChatMember marked left/removed; target's sockets leave room `chat:{chat_id}`; the chat remains in the target's list with history readable but composer disabled and a "you were removed" notice (decision recorded in §5); service message appended; member count decremented. |

**Main success scenario**

1. Admin confirms removal in the member sheet.
2. Client calls `DELETE /api/v1/chats/{chat_id}/members/{user_id}`.
3. Server validates permission and role hierarchy, updates the ChatMember, emits `chat.member_removed {chat_id, user_id, removed_by}` to the room (including the target), appends the service message "X removed Y".
4. The target's clients render the removed state; the target receives no further events for this chat.

**Alternative flows**

- **A1 — Ban (P2).** "Remove and ban" also adds the user to the chat's banned list; invite links refuse them with `CHAT_ACCESS_DENIED`, and re-adding requires unbanning first (F-ADMIN-1).
- **A2 — Restrict instead (P2).** Admin applies per-member permission overrides (e.g. read-only) with optional expiry rather than removing (F-ADMIN-2) → `chat.member_updated`.
- **A3 — Member leaves voluntarily.** Same endpoint self-targeted (F-GRP-4); an owner must transfer ownership first (UC-23 A3) → `409 CONFLICT` otherwise.

**Exception flows**

- **E1 — Kicking the owner.** → `403 FORBIDDEN` always.
- **E2 — Admin vs admin.** Non-owner kicks an admin → `403 FORBIDDEN`.
- **E3 — Already gone.** Target left concurrently → `404 NOT_FOUND`; client refreshes the member list.

#### UC-25 — Create and use an invite link

| Field | Value |
|---|---|
| Primary actor | Group/Channel Admin with `can_manage_links` (create); Member (join) |
| Traces | F-GRP-3, F-GRP-12 (P1), F-CHAN-2 → FR-GRP-\* |
| Phase | P0 (single primary link + join); P1 (multiple named links with expiry/usage limits) |
| Preconditions | Create: CP-1, CP-3 with `can_manage_links`. Join: CP-1; joiner not banned (P2); member count <200. |
| Trigger | Admin opens Group info → Invite links; or a Member opens a shared `https://<instance>/join/<slug>` URL. |
| Postconditions | ChatInviteLink row exists (creator, optional `expires_at`, optional `max_uses` 1–200, `use_count`); joiner has a ChatMember row; service message "Y joined via invite link"; `chat.member_added` fanned out. |

**Main success scenario**

1. Admin opens Invite links; P0 shows the group's single primary link (auto-generated at group creation; decision recorded in §5).
2. (P1) Admin creates an additional named link: `POST /api/v1/chats/{chat_id}/invite-links {name, expires_at, max_uses}` (F-GRP-12).
3. Admin copies and shares the link out of band.
4. A Member opens the link; client calls `GET /api/v1/chats/invite-links/{slug}` for the preview (title, avatar, member count).
5. Member taps Join; client calls `POST /api/v1/chats/invite-links/{slug}/join`.
6. Server validates the link (not revoked, not expired, `use_count < max_uses`, member cap), creates the ChatMember, increments `use_count`, emits `chat.member_added` + the service message; joiner's client receives `chat.created` with the full Chat.

**Alternative flows**

- **A1 — Revoke/rotate.** Admin revokes a link (`DELETE .../invite-links/{link_id}`); the primary link can be rotated (revoke + regenerate) invalidating the old slug.
- **A2 — Already a member.** Join is idempotent → `200` with the existing chat; client just navigates there.
- **A3 — Channel subscribe.** Same join flow for `channel` chats (F-CHAN-2); joiner becomes a read-only subscriber.

**Exception flows**

- **E1 — Dead link.** Expired, revoked, or exhausted → `410`, `code: INVITE_INVALID`; preview page shows "link no longer active".
- **E2 — Group full.** 200 members → `409 MEMBER_LIMIT_REACHED`.
- **E3 — Banned joiner (P2).** → `403 CHAT_ACCESS_DENIED`.

#### UC-26 — Vote in a poll

| Field | Value |
|---|---|
| Primary actor | Member |
| Secondary actors | Poll author (close/retract rules); System (fan-out) |
| Traces | F-MSG-17, F-MSG-18 → FR-MSG-\* |
| Phase | P1 |
| Preconditions | CP-1, CP-3; a poll Message exists (question ≤255 chars, 2–10 options ≤100 chars each) and is not closed. |
| Trigger | Member taps one or more options on a poll bubble. |
| Postconditions | PollVote rows recorded (one per selected PollOption); all members' clients show updated percentages via `poll.updated`; anonymous polls never expose voter identity; public polls list voters per option. |

**Main success scenario**

1. Member taps an option (single-choice) or selects several and taps Vote (multiple-choice, per the Poll's `multiple` flag).
2. Client calls `POST /api/v1/chats/{chat_id}/messages/{message_id}/votes {option_ids[]}`.
3. Server validates the poll is open and options belong to it, upserts PollVotes, recomputes counts.
4. `poll.updated {message_id, results}` fans out; bars animate to new percentages; voter avatars appear for public polls.

**Alternative flows**

- **A1 — Retract vote.** `DELETE .../votes` removes the member's votes (allowed for non-quiz polls only); results update via `poll.updated`.
- **A2 — Quiz (F-MSG-18).** Exactly one correct option: the client immediately shows correct/incorrect styling and the explanation text; votes are final (no retract).
- **A3 — Close poll.** The poll author (or an admin with `can_delete_messages`) closes voting; `poll.updated` marks it closed; further votes fail E1.

**Exception flows**

- **E1 — Poll closed.** → `409 CONFLICT`, detail "poll is closed".
- **E2 — Invalid selection.** Multiple options on a single-choice poll, or unknown `option_id` → `422 VALIDATION_FAILED`.

#### UC-27 — Create a channel and publish a post

| Field | Value |
|---|---|
| Primary actor | Member (becomes Channel Admin/owner) |
| Traces | F-CHAN-1, F-CHAN-2, F-CHAN-3, F-CHAN-5, F-CHAN-6 → FR-CHAN-\* |
| Phase | P1 |
| Preconditions | CP-1; for posting: channel ChatMember with `can_post`. |
| Trigger | Member taps New channel; later, an admin composes in the channel. |
| Postconditions | Chat (`type = channel`) exists with owner; subscribers receive posts attributed to the channel identity (not the author); per-post unique view counts accumulate. |

**Main success scenario**

1. Member creates the channel: `POST /api/v1/chats {type: "channel", title, description}`; creator becomes owner with all channel flags.
2. Admin shares the invite link (UC-25 A3); users subscribe and get the channel in their chat lists.
3. Admin composes a post (any message type from UC-9/UC-15) and sends; server stores it with the channel as the displayed identity (optional author signature per channel setting, F-CHAN-3).
4. `message.new` fans out to all subscriber sessions; subscribers cannot reply in-channel (no `can_send_messages` for members).
5. Subscriber clients batch-report views; the server counts unique viewers per post and updates the view counter (F-CHAN-5).

**Alternative flows**

- **A1 — Additional channel admins.** Owner grants `can_post` / `can_change_info` / `can_manage_links` to other users (F-CHAN-6) via the UC-23 mechanics.
- **A2 — Discussion group (P1).** Owner attaches a discussion group (F-CHAN-4); posts mirror there and subscribers comment in threads (F-MSG-21).
- **A3 — Silent post.** `{silent: true}` avoids notifying subscribers (F-MSG-20).

**Exception flows**

- **E1 — Subscriber tries to post.** → `403 FORBIDDEN`; composer is hidden for non-admin subscribers anyway.
- **E2 — Unsubscribe.** Subscriber leaves (self-targeted member delete); no service message is shown to other subscribers in channels.

### 3.6 Calls, stories, personal data

#### UC-28 — Join a group call

| Field | Value |
|---|---|
| Primary actor | Member |
| Secondary actors | System (LiveKit SFU, call signaling) |
| Traces | F-CALL-3, F-CALL-4, F-CALL-5, F-CALL-6, F-CALL-7, F-CALL-8 → FR-CALL-\* |
| Phase | P2 |
| Preconditions | CP-1, CP-2, CP-3; an active Call exists on the group (or actor has `can_manage_calls` to start one); browser mic/camera permissions as needed; ≤30 video participants (F-CALL-4). |
| Trigger | Member taps the call banner in a group with an active call, or starts one from the group header. |
| Postconditions | CallParticipant row with join time; member publishes/receives media through the self-hosted LiveKit SFU; participants see `call.participant_joined`; on end, a call-log service message records duration (F-CALL-6). |

**Main success scenario**

1. Admin with `can_manage_calls` starts the call: `POST /api/v1/calls {chat_id, kind: "voice"}`; server creates the Call + LiveKit room and emits `call.ringing` to the group (F-CALL-7); a persistent banner appears in the chat.
2. Member taps Join; client calls `POST /api/v1/calls/{call_id}/join`.
3. Server records the CallParticipant and returns a short-lived (60 s) LiveKit access token scoped to the room.
4. Client connects WebRTC to LiveKit; audio flows; `call.participant_joined` fans out and tiles/avatars update.
5. Member uses in-call controls: mute, camera on/off (upgrades to video, F-CALL-4), device selection, screen share (F-CALL-5, one active share; a new share replaces it after confirmation).
6. Member leaves; `call.participant_left` fans out; when the last participant leaves (or an admin ends it), the server closes the room and emits `call.ended {reason, duration_s}` + the call-log message.

**Alternative flows**

- **A1 — 1:1 call.** Same skeleton on a private chat (F-CALL-1/2): callee's sessions get `call.ringing` with an incoming-call screen + push wake-up; answer → `call.answered`, decline → `call.declined`, unanswered 45 s → missed call log entry.
- **A2 — Speaker/grid layout.** Client toggles layouts; active-speaker detection comes from LiveKit events (F-CALL-8).

**Exception flows**

- **E1 — Permission denied.** Browser denies mic → member may still join listen-only; UI explains re-enabling.
- **E2 — SFU unreachable.** LiveKit down → `503 problem+json` on join; the banner shows "call unavailable"; REST/WS messaging is unaffected (call failures never break messaging).
- **E3 — Video participant cap.** 31st camera → `409 CONFLICT`; may join with audio only.

#### UC-29 — Post a story

| Field | Value |
|---|---|
| Primary actor | Member (author) |
| Secondary actors | System (expiry scheduler); other Members (viewers) |
| Traces | F-STORY-1, F-STORY-2, F-STORY-3, F-STORY-4, F-STORY-5 → FR-STORY-\* |
| Phase | P2 |
| Preconditions | CP-1; media is a photo or video ≤60 s. |
| Trigger | Member taps + on the story ring row atop the chat list. |
| Postconditions | Story row with `expires_at = created_at + 24 h`; visible to all instance members except users the author blocked / who blocked the author (decision recorded in §5); StoryViews accumulate; System hard-deletes content at expiry. |

**Main success scenario**

1. Member captures/selects media; adds an optional caption.
2. Media uploads via the UC-15 pipeline (video transcoded, thumbnail + blurhash generated).
3. Client calls `POST /api/v1/stories {attachment_id, caption}`; server sets the 24 h expiry and schedules a BullMQ delayed deletion job.
4. `story.added` fans out; the author's ring appears (unseen-highlighted) atop other members' chat lists (F-STORY-2).
5. A viewer taps through; their client reports the view (`POST /api/v1/stories/{story_id}/view`), creating a StoryView; the author receives `story.viewed` and sees the viewers list with timestamps (F-STORY-4).
6. At expiry, System deletes the Story and media objects and emits `story.deleted`; rings and viewers update.

**Alternative flows**

- **A1 — Story reaction.** Viewer reacts with an emoji (F-STORY-3), stored on their StoryView, visible to the author only.
- **A2 — Story reply.** Viewer replies (F-STORY-5); delivered as a 1:1 message referencing the story (UC-9 with a story reference); works only if the pair may message (CP-4).
- **A3 — Early delete.** Author deletes their story before expiry → immediate `story.deleted`.

**Exception flows**

- **E1 — Video too long.** >60 s → client trims or rejects before upload (`422 VALIDATION_FAILED` server-side).
- **E2 — Viewing an expired story.** Ring stale on a sleeping client → `404 NOT_FOUND`; the client removes the ring.

#### UC-30 — Export personal data

| Field | Value |
|---|---|
| Primary actor | Member |
| Secondary actors | System (export worker) |
| Traces | F-SET-7 → FR-SET-\* |
| Phase | P2 |
| Preconditions | CP-1; no export job already running for this user; ≥24 h since the last completed export (decision recorded in §5). |
| Trigger | Member opens Settings → Data export and confirms scope. |
| Postconditions | ZIP archive in MinIO containing `profile.json`, `contacts.json`, per-chat `messages/<chat_id>.json` (own visible messages: excludes delete-for-everyone tombstone content, respects the member's `cleared_up_to_seq` and MessageHide rows), and referenced media files; download link delivered; archive auto-deleted 48 h after creation. |

**Main success scenario**

1. Member selects scope: profile + contacts + messages, with/without media files.
2. Client calls `POST /api/v1/me/export {include_media}`; server responds `202` with a `job_id`.
3. The export worker (BullMQ) streams the member's data to a ZIP in MinIO; progress is pollable via `GET /api/v1/me/export/{job_id}`.
4. On completion the member gets an in-app notification (and push, per UC-20) with a presigned, account-bound download link valid 48 h.
5. Member downloads the archive; JSON is machine-readable (UUIDv7 ids, ISO 8601 timestamps, `seq` per message) so it can be re-imported or inspected offline.

**Alternative flows**

- **A1 — Without media.** JSON only; media entries carry object metadata (filename, size, mime, blurhash) but no binaries — much smaller archive.
- **A2 — Cancel.** `DELETE /api/v1/me/export/{job_id}` while running; partial artifacts are discarded.

**Exception flows**

- **E1 — Throttled.** A second export within 24 h → `429 RATE_LIMITED` with `Retry-After`.
- **E2 — Worker failure.** Job retries per BullMQ policy; after final failure the member is notified and the throttle window is not consumed.
- **E3 — Expired link.** After 48 h → `410`; member re-runs the export.

---

## 4. Module Coverage & Traceability Notes

Every P0 module is exercised by at least one use case; P1/P2 flows cover the
highest-risk designs (polls, channels, calls, stories, export). Per foundation §6.4 the
chain is `F-ID → FR → UC → TC`; docs/12-test-plan.md owns the full matrix.

| Module | Phase-0 coverage | Use cases |
|---|---|---|
| AUTH | full | UC-1 … UC-5 |
| USER | full | UC-6, UC-7 (profile edit detailed in docs/04-fsd.md) |
| CHAT | full | UC-8, UC-19; drafts UC-8 A2/UC-4; clear/delete history via UC-12 semantics |
| MSG | full | UC-9 … UC-14, UC-17, UC-21, UC-26 |
| MEDIA | full | UC-15, UC-16 |
| GRP | full | UC-22 … UC-25 |
| CHAN | P1 | UC-27 |
| CALL | P2 | UC-28 |
| NOTIF | full | UC-19, UC-20 |
| SRCH | full | UC-18 |
| SET | full (P0 scope) | UC-4 (PWA), UC-7 (blocked list), UC-30 (export, P2); theme/account-deletion flows in docs/04-fsd.md |
| BOT | P2 | UC-9 A5 (bot send); full bot UCs deferred (see Open Questions #7) |
| STORY | P2 | UC-29 |
| ADMIN | P2 | UC-24 A1/A2 (ban, restrict); report queue deferred (see Open Questions #7) |

Decisions **made in this document** (candidates for promotion into docs/00-foundation.md
or docs/04-fsd.md): the 24 h young-session guard on revoking other sessions (UC-5); the
5-minute single-use `totp_ticket` (UC-3); kicked members retain read-only history
(UC-24); non-owner admins cannot kick/demote other admins (UC-23/24); P0 groups have one
auto-generated primary invite link, named multi-links arrive with F-GRP-12 in P1
(UC-25); muted chats are excluded from the PWA app badge total (UC-19); link previews
attach asynchronously via `message.edited` (UC-9 A2); gap recovery falls back to a
window reset beyond 500 missed messages per chat (UC-21 A1); voice waveform is a
100-bucket peak array computed server-side (UC-16); stories are visible instance-wide
minus blocks (UC-29); export is throttled to 1 per 24 h with a 48 h download link
(UC-30).

---

## 5. Open Questions

1. **FR numbering.** Docs 02 and 03 are drafted in parallel; this document cites F-IDs
   plus FR families (`FR-<MOD>-*`). Exact FR numbers must be back-filled here (v0.2) and
   in the docs/12-test-plan.md matrix once docs/02-srs.md freezes its numbering.
2. **Read receipts in groups.** Foundation §4.2 (7) defines per-user `last_read_seq` but
   not whether a per-message "who read" list is surfaced in groups. This document
   assumes it is (derivable at ≤200 members); docs/04-fsd.md should confirm the UI.
3. **Kicked-member history.** UC-24 assumes removed members keep read-only history of
   messages up to removal. If product prefers Telegram-style full removal from the chat
   list, UC-24's postconditions and UC-21 E2 need updating.
4. **Email verification.** F-AUTH-1 collects email and F-AUTH-8 sends reset links, but
   no F-ID covers verifying email ownership at registration. Recommend a foundation
   change request; until then UC-1 treats email as unverified.
5. **Primary invite link in P0.** F-GRP-3 (join via link) is P0 while F-GRP-12 (managed
   links) is P1; UC-25 resolves this as a single auto-generated primary link per group
   in P0. Foundation should ratify.
6. **Mentions in muted chats.** *Resolved.* docs/02-srs.md (OQ-8) fixed this as on-for-P0:
   a mention in a muted chat still pushes (FR-MSG-14, FR-NOTIF-8). UC-19 A3 and UC-20
   step 2 now reflect the mute override.
7. **Deferred UC coverage.** Bot lifecycle (create bot, webhook setup, inline keyboards
   — F-BOT-1…6) and the instance-admin moderation flows (F-ADMIN-3…7) have no dedicated
   UCs yet; propose UC-31+ in v0.2 when P2 specification starts, keeping UC-1…30 stable.
8. **`sync.state` payload size.** At ~30 users the per-chat array is tiny, but UC-21
   assumes it always fits one WS frame; docs/09-api-realtime.md should confirm or define
   chunking if chat counts grow (folders, channels, archives).
