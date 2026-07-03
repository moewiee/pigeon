# Roadmap & Milestones

| Field   | Value      |
|---------|------------|
| Version | 0.1        |
| Status  | Draft      |
| Date    | 2026-07-03 |
| Product | Pigeon     |

> Scope, feature inventory (F-IDs), entity names, limits, and SLO figures in this document
> are copied from [docs/00-foundation.md](00-foundation.md) and are binding. Phase
> assignments of every F-ID follow Foundation §3 exactly. Exit criteria reference the
> phase gates in [docs/12-test-plan.md](12-test-plan.md) and the SLOs in
> [docs/10-sla-slo.md](10-sla-slo.md).

---

## Table of Contents

1. [Purpose & Position in the Documentation Suite](#1-purpose--position-in-the-documentation-suite)
2. [Delivery Assumptions & Capacity Model](#2-delivery-assumptions--capacity-model)
3. [Timeline at a Glance](#3-timeline-at-a-glance)
4. [Phase Gate Model](#4-phase-gate-model)
5. [Phase P0 — Core Messaging](#5-phase-p0--core-messaging)
6. [Phase P1 — Rich Messaging](#6-phase-p1--rich-messaging)
7. [Phase P2 — Advanced](#7-phase-p2--advanced)
8. [Phase P3 — Parity Extras (Exploratory)](#8-phase-p3--parity-extras-exploratory)
9. [Critical Path & Dependency Graph](#9-critical-path--dependency-graph)
10. [Cut Lines & Scope-Flex Policy](#10-cut-lines--scope-flex-policy)
11. [Risk Register](#11-risk-register)
12. [Versioning & Release Cadence](#12-versioning--release-cadence)
13. [Post-P3 Parking Lot](#13-post-p3-parking-lot)
14. [Open Questions](#14-open-questions)

---

## 1. Purpose & Position in the Documentation Suite

This document turns the phased feature inventory of
[docs/00-foundation.md](00-foundation.md) §3 into a dated, milestone-level delivery plan
for a part-time two-person team. It owns:

- calendar estimates and milestone definitions-of-done (M0–M11),
- the critical path and inter-feature dependency graph,
- pre-agreed cut lines (what drops first when late),
- the delivery risk register,
- versioning and release cadence.

It does **not** own requirements (see [docs/02-srs.md](02-srs.md)), test gates content
(see [docs/12-test-plan.md](12-test-plan.md)), or SLO definitions (see
[docs/10-sla-slo.md](10-sla-slo.md)); it schedules them.

**Planning stance.** Dates below are *indicative baselines*, not commitments. The only
hard ordering constraints are the phase gates (§4) and the dependency graph (§9). The plan
is re-baselined at every gate; a slipped date triggers the cut-line policy (§10), never a
quality-gate waiver.

---

## 2. Delivery Assumptions & Capacity Model

### 2.1 Team

| ID | Assumption |
|----|------------|
| A-1 | **Dev A** — lead developer and instance operator. Availability ~15–20 h/week, sustained. Owns architecture, realtime core, ops. |
| A-2 | **Dev B** — second developer, ~8–12 h/week, availability *not yet confirmed* beyond P0 (see Open Questions). Owns media pipeline, frontend polish, later LiveKit/WebRTC. |
| A-3 | Heavy AI-assisted coding (agentic code generation, test scaffolding, migration writing). Planning multiplier: **~2× effective throughput on CRUD/boilerplate/UI scaffolding, ~1× on novel logic** (seq engine, gap recovery, sync edge cases, WebRTC). Estimates below already include this multiplier. |
| A-4 | No external deadlines. The forcing function is demo milestones shown to the friend group every ≤3 weeks. |
| A-5 | Single production instance from week 1; the team dogfoods on prod behind invite gating. No separate staging VPS; staging = local Docker Compose + CI. |
| A-6 | Budget envelope: one VPS 8 vCPU / 16 GB (~€35/mo) + offsite backup storage (~€5/mo) + domain. No paid SaaS dependencies. |
| A-7 | Weekly planning cadence: 30-min Monday sync; scope adjustments only at milestone boundaries. |
| A-8 | Holiday dead zone assumed 2026-12-19 → 2027-01-10 (velocity ≈ 0). The calendar in §3 routes the P1→P2 boundary around it. |

### 2.2 Capacity arithmetic

Nominal joint capacity: Dev A 17.5 h + Dev B 10 h ≈ **27.5 h/week**, planned
conservatively as **30 h/week only in P0** (initial enthusiasm) and **25 h/week from P1**.

| Phase | Duration | Planned hours | Feature count (Foundation §3) | Implied avg h/feature |
|-------|----------|---------------|-------------------------------|------------------------|
| P0 | 12 weeks | ~360 h | 73 | ~4.9 h (viable only because M0/M1 build shared rails that make later features cheap, and AI-assist covers CRUD breadth) |
| P1 | 10 weeks | ~250 h | 35 | ~7.1 h |
| P2 | 12 weeks | ~300 h | 30 | ~10 h (calls and bots are the most novel work in the plan) |
| P3 | exploratory | timeboxed spikes | 4 (roadmap-only) | design docs, not code |

The P0 average is the plan's tightest number; it is the subject of risk R-1/R-8 and the
reason M1 gets the largest single block of hours (§5.3).

---

## 3. Timeline at a Glance

| Phase | Window (baseline) | Weeks | Exit gate | Headline demo |
|-------|-------------------|-------|-----------|---------------|
| P0 Core messaging | 2026-07-06 → 2026-09-27 | 12 | G-P0, week of 2026-09-28 | The whole friend group does a normal week of chatting on Pigeon without opening Telegram for text. |
| Cooldown / re-baseline | 2026-09-28 → 2026-10-04 | 1 | — | Retro, backlog grooming, P1 re-baseline. |
| P1 Rich messaging | 2026-10-05 → 2026-12-13 | 10 | G-P1, week of 2026-12-14 | New Year's plans poll, voice-note threads, first inside-joke sticker set. |
| Holiday break (A-8) | 2026-12-19 → 2027-01-10 | 3 | — | Ops-only (monitoring, backups keep running). |
| P2 Advanced | 2027-01-11 → 2027-04-04 | 12 | G-P2, week of 2027-04-05 | Friday game-night group video call with screen share; weekend-trip stories. |
| P3 Parity extras | 2027-04-19 → open-ended | timeboxed | per-spike review | E2EE secret-chat design accepted; live-broadcast feasibility verdict. |

Confidence: P0 dates ±2 weeks; P1 ±3 weeks; P2 ±4 weeks. Anything beyond G-P1 is
directional only and is re-baselined twice before it starts.

**Gate baselines vs. PRD GA commitments.** The PRD-level GA commitments
([docs/01-prd.md](01-prd.md) §1/§8) are deliberately later than the gate baselines above,
to absorb re-baselining and fast-follow releases: G-P0 week of 2026-09-28 → P0 GA
2026-10-31; G-P1 week of 2026-12-14 → P1 GA 2027-02-28; G-P2 week of 2027-04-05 → P2 GA
2027-06-30. Date detail is owned here; the GA dates are the PRD's external commitments.

---

## 4. Phase Gate Model

Every phase ends at a gate **G-P0 … G-P2** (P3 has per-spike reviews instead). A gate is
a checklist review run by Dev A with the friend group as witnesses. All six checks must
pass; a failed check blocks the next phase but never retro-scopes quality out.

| # | Gate check | Pass condition | Source of truth |
|---|-----------|----------------|-----------------|
| G1 | Functional completeness | 100% of the phase's TCs executed; 0 open Sev-1/Sev-2 defects; ≤5 open Sev-3 with workarounds documented | [docs/12-test-plan.md](12-test-plan.md) phase-gate suites |
| G2 | Traceability | Every in-phase F-ID maps F-ID → FR → UC → TC with no orphans | [docs/12-test-plan.md](12-test-plan.md) traceability matrix |
| G3 | SLO verification | 7 consecutive prod days meeting the applicable NFRs on Grafana: NFR-1 ≥99.5%, NFR-2 p95 <500 ms, NFR-3 p95 <5 s, NFR-4 ≥99%, NFR-6 p75 <2.5 s | [docs/10-sla-slo.md](10-sla-slo.md) dashboards |
| G4 | Ops readiness | Backup restore drill executed inside the phase (RPO 24 h / RTO 4 h per NFR-5); runbooks updated | [docs/13-deployment-ops.md](13-deployment-ops.md) |
| G5 | Security review | [docs/11-security.md](11-security.md) checklist run against all new attack surface; `npm audit`/image scan clean of criticals | [docs/11-security.md](11-security.md) |
| G6 | Live demo & go/no-go | Phase demo performed live to ≥5 friends on the prod URL; Dev A records go/no-go and the re-baselined next-phase plan | this document |

Milestones inside a phase (M0–M11) each carry a lighter **definition of done (DoD)**:
feature-complete on prod, milestone TCs green, demo shown, tagged release (§12). Milestone
DoDs never waive gate checks — they front-load them.

---

## 5. Phase P0 — Core Messaging

### 5.1 Goal

A daily-drivable Telegram Web replacement for **text, media, and group chat**: the friend
group can fully move its day-to-day conversations to Pigeon. Anything expressive
(stickers, voice) or organizational (folders, channels) explicitly waits for P1.

### 5.2 Scope by module (73 features)

| Module | F-ID range in P0 | Count | Summary |
|--------|------------------|-------|---------|
| AUTH | F-AUTH-1 … F-AUTH-12 | 12 | Invite registration, login, tokens, TOTP 2FA, sessions, brute-force protection, invite management |
| USER | F-USER-1 … F-USER-8 | 8 | Profiles, avatars, contacts, presence/last seen, lookup, blocks |
| CHAT | F-CHAT-1 … F-CHAT-8 | 8 | Chat list, private chats, unread counters, chat pins, drafts, mute, clear/delete, mark read |
| MSG | F-MSG-1 … F-MSG-15 | 15 | Text + entities, seq ordering & gap recovery, history, replies, forwards, edits, deletes, reactions, read receipts, mentions, single pin, link previews, typing |
| MEDIA | F-MEDIA-1 … F-MEDIA-7 | 7 | Photos, videos, files, albums, chunked resumable uploads, thumbnails/blurhash, media viewer |
| GRP | F-GRP-1 … F-GRP-10, F-GRP-15 | 11 | Create/join/leave, roles, granular & default permissions, kick, member list, edit info, service messages |
| NOTIF | F-NOTIF-1 … F-NOTIF-6 | 6 | Web push, in-app notifications, global settings, preview privacy, mute durations, app badge |
| SRCH | F-SRCH-1, F-SRCH-2 | 2 | In-chat FTS search, chat-list search |
| SET | F-SET-1 … F-SET-4 | 4 | Theme, PWA install + offline shell, blocked-users page, account deletion |

### 5.3 Milestone breakdown (M0–M5)

Baseline: weeks numbered from 2026-07-06 (week 1). Hours are the planning budget from
§2.2 (total 360 h).

| Milestone | Weeks | Ends (Sun) | Budget | Theme |
|-----------|-------|------------|--------|-------|
| M0 | 1–2 | 2026-07-19 | 55 h | Infra + auth skeleton |
| M1 | 3–5 | 2026-08-09 | 85 h | 1:1 text end-to-end slice (realtime + offline cache) |
| M2 | 6–7 | 2026-08-23 | 50 h | Groups + membership |
| M3 | 8–9 | 2026-09-06 | 65 h | Media pipeline |
| M4 | 10–11 | 2026-09-20 | 60 h | Message polish: reactions, edits, replies, search, pins |
| M5 | 12 | 2026-09-27 | 45 h | Push + PWA + hardening → gate G-P0 |

#### M0 — Infra + auth skeleton (v0.1.0)

Scope: F-AUTH-1, -2, -3, -4, -11, -12.

Definition of done:

- Docker Compose stack live on the VPS behind Caddy with automatic TLS at the production
  domain: `api` (NestJS), `web` (static SPA), PostgreSQL 16, Redis 7, MinIO,
  Prometheus + Grafana + Loki. Topology per [docs/13-deployment-ops.md](13-deployment-ops.md).
- GitHub Actions pipeline: lint → typecheck → unit tests → build images → push → SSH
  deploy on merge to `main`. Deploy is a one-command, <5-min operation.
- Migration framework in place; UUIDv7 generation helper; seed script creating the first
  instance admin and invite codes.
- Invite-code registration, login, logout, refresh-token rotation with reuse detection
  (15 min / 30 d TTLs per Foundation §6.2), login rate limiting/lockout per §6.6, and an
  instance-admin invite CRUD endpoint.
- React SPA shell deployed: routing, light/dark design tokens, login/register screens.
- **Backups from day one**: nightly `pg_dump` + MinIO mirror to offsite storage,
  restore-tested once before M0 closes (NFR-5 discipline starts before there is data
  worth losing).
- Demo — **“M0: a friend registers with an invite code at the prod URL and lands on an
  empty chat list.”**

#### M1 — 1:1 text end-to-end slice (v0.2.0)

Scope: F-AUTH-9, -10; F-USER-1, -3, -4, -5, -6, -7; F-CHAT-1, -2, -3, -5, -8;
F-MSG-1, -2, -3, -4, -11, -15; F-SET-1.

This is the highest-risk milestone: it builds the rails everything else rides on — the
`seq` assignment transaction, `client_msg_id` idempotency, Socket.IO rooms and
`message.new` fan-out, `sync.state` + gap recovery, and the Dexie offline cache. The WS
protocol of [docs/09-api-realtime.md](09-api-realtime.md) is **frozen for P0** when M1
closes.

Definition of done:

- Two users can open a private chat and exchange text messages with optimistic send,
  server ack, rich-text entity ranges, cursor-paginated infinite history, read markers,
  unread counts, typing indicators, presence/last seen.
- Multi-session works: max 10 sessions, session list + revoke, drafts and read state sync
  across a user's sessions.
- **Measured, not assumed**: send→render p95 <500 ms (NFR-2) on the Grafana dashboard;
  kill-the-network reconnect recovers all missed messages in <5 s p95 (NFR-3); hard
  refresh renders the cached chat list and last messages from Dexie in <1 s before the
  network responds.
- Theme toggle (F-SET-1) persisted per user.
- Demo — **“M1: two friends exchange messages on the prod URL.”**

#### M2 — Groups + membership (v0.3.0)

Scope: F-GRP-1 … F-GRP-10, F-GRP-15; F-USER-8.

Definition of done:

- Create group, add members (cap 200), join via invite link, leave, kick; owner/admin/
  member roles; granular admin permission flags and group-wide default member permissions
  per Foundation §4.2(9), enforced server-side on every relevant endpoint.
- Paginated member list with roles and presence; edit title/description
  (permission-gated); service messages for created/joined/left/title-changed events.
- Blocks (F-USER-8) enforced across messaging and presence.
- Fan-out verified at design scale: 30-member group, all members online, message delivery
  meets NFR-2; membership changes propagate via `chat.member_added` / `chat.member_removed`.
- Demo — **“M2: the 25-person group chat is recreated on Pigeon and migrates one week of
  banter”** (text-only at this point; a throwaway import script seeding history from a
  Telegram JSON export is in scope for the demo, not for the product).

#### M3 — Media (v0.4.0)

Scope: F-MEDIA-1 … F-MEDIA-7.

Definition of done:

- Chunked resumable uploads (8 MiB chunks, ≤4 parallel) up to 2 GiB with progress,
  cancel, and resume after a killed tab.
- BullMQ workers: sharp thumbnails + blurhash for photos; photo auto-compression
  (longest side ≤2,560 px); ffmpeg H.264/AAC MP4 transcode + poster frame for videos.
  The output matrix is **fixed** at exactly these variants (risk R-2); everything else is
  “send as file”.
- Albums (2–10 items) with collage layout; captions; full-screen media viewer with zoom,
  swipe, download, jump-to-message; downloads via short-lived presigned MinIO URLs.
- Upload success rate instrumented for NFR-4 (≥99%).
- Demo — **“M3: meme night — photo albums and a phone-shot video land in the group
  chat and play inline.”**

#### M4 — Message polish (v0.5.0)

Scope: F-MSG-5, -6, -7, -8, -9, -10, -12, -13, -14; F-CHAT-4, -6, -7; F-SRCH-1, -2;
F-USER-2.

Definition of done:

- Replies with quoted preview and jump-to-original; forwards (≤100) with attribution;
  edits within 48 h with `edited` label and `message.edited` fan-out; delete-for-me
  (MessageHide) and delete-for-everyone (48 h window, tombstone keeps `seq`); one emoji
  reaction per user per message with live counts; @mentions with autocomplete and
  unread-mention badges; single pinned message with banner; server-fetched link previews
  (SSRF-guarded per [docs/11-security.md](11-security.md)).
- Chat-level polish: pin up to 5 chats, per-chat mute/notification overrides, clear
  history / delete chat.
- Postgres FTS in-chat search with match navigation; chat-list search; profile avatars
  (F-USER-2, riding the M3 pipeline).
- Demo — **“M4: a full week of reply chains, reactions, and pinned plans — nobody had a
  reason to open Telegram for text.”**

#### M5 — Push + PWA + hardening (v0.6.0, gate G-P0)

Scope: F-AUTH-5, -6, -7, -8; F-NOTIF-1 … F-NOTIF-6; F-SET-2, -3, -4.

Definition of done:

- VAPID Web Push per session with preview-privacy option and mute durations; in-app
  toasts; PWA app-icon badge (Badging API); push dispatch enqueued <5 s after message
  persist (Foundation §7 supporting target).
- Installable PWA: manifest, service worker, offline shell, cached recent chats readable
  offline; iOS install-to-Home-Screen path documented in-app (risk R-6).
- Remaining AUTH surface: TOTP enrollment + login challenge with recovery codes, password
  change (re-auth), email reset flow (requires SMTP relay — see Open Questions).
- Blocked-users settings page; account deletion with grace period.
- Hardening: load test at 100 concurrent WS + 20 msg/s sustained; full G1–G6 gate run
  including restore drill (G4) and security checklist (G5); 7-day SLO soak (G3).
- Demo — **“M5: a phone locked in a pocket buzzes with a group mention; tapping the push
  opens the installed PWA directly in the right chat.”**

### 5.4 P0 exit criteria (gate G-P0)

| # | Criterion |
|---|-----------|
| 1 | All 53 P0-Must features pass their TC suites per [docs/12-test-plan.md](12-test-plan.md); every P0-Should feature has a recorded disposition (ship / slip-to-fast-follow) per [docs/01-prd.md](01-prd.md) §8.1; G1/G2 clean. |
| 2 | NFR-1, -2, -3, -4, -6 green for 7 consecutive prod days (G3); NFR-5 restore drill done inside P0 (G4). |
| 3 | ≥20 of ~30 friends registered; the main group chat active on Pigeon for ≥7 consecutive days with ≥500 real messages. |
| 4 | Security checklist (G5) passed; no critical dependency vulnerabilities. |
| 5 | Live demo (G6) delivered; P1 plan re-baselined and published as v0.2 of this document. |

---

## 6. Phase P1 — Rich Messaging

### 6.1 Goal

Close the *expressiveness and organization* gap with Telegram Web: voice/video notes,
stickers/GIFs/custom emoji, polls, scheduling, folders/archive/saved messages, channels
with discussion threads, and richer group administration. After P1 the instance should
feel like Telegram, not merely function like a chat app.

### 6.2 Scope by module (35 features)

| Module | F-ID range in P1 | Count | Summary |
|--------|------------------|-------|---------|
| USER | F-USER-9 | 1 | Profile customization |
| CHAT | F-CHAT-9 … F-CHAT-13 | 5 | Folders, archive, Saved Messages, auto-delete timers, shared media gallery |
| MSG | F-MSG-16 … F-MSG-21 | 6 | Multiple pins, polls, quizzes, scheduled & silent messages, threads/comments |
| MEDIA | F-MEDIA-8 … F-MEDIA-14 | 7 | Voice notes, round video notes, stickers + custom sets, GIFs, emoji picker, custom emoji |
| GRP | F-GRP-11 … F-GRP-14 | 4 | Group avatars, invite links with expiry/limits, slow mode, ownership transfer |
| CHAN | F-CHAN-1 … F-CHAN-6 | 6 | Channels, subscribe, post-as-channel, discussion link, view counts, channel admin roles |
| NOTIF | F-NOTIF-7 | 1 | Silent delivery |
| SRCH | F-SRCH-3 … F-SRCH-5 | 3 | Global search, filters, jump to date |
| SET | F-SET-5, F-SET-6 | 2 | Privacy settings, storage/cache management |

### 6.3 Milestones

| Milestone | Weeks (from 2026-10-05) | Ends | Scope | Demo |
|-----------|------------------------|------|-------|------|
| **M6 — Expressive input** (v0.7.0) | 1–4 | 2026-11-01 | F-MEDIA-8 … -14; F-GRP-11; F-USER-9 | “Voice-note thread war and the first custom sticker set of inside jokes.” |
| **M7 — Structure & discovery** (v0.8.0) | 5–7 | 2026-11-22 | F-CHAT-9, -10, -11, -13; F-CHAN-1 … -6; F-MSG-16, -21; F-SRCH-3, -4, -5 | “An announcements channel with comment threads; folders split Memes from Plans; global search finds a message from August.” |
| **M8 — Control & scheduling** (v0.9.0, gate G-P1) | 8–10 | 2026-12-13 | F-MSG-17, -18, -19, -20; F-NOTIF-7; F-CHAT-12; F-GRP-12, -13, -14; F-SET-5, -6 | “New Year's plans poll + scheduled midnight greetings queued before the break.” |

Milestone DoD notes:

- **M6** reuses the M3 pipeline: Opus voice notes (≤30 min) with waveform + playback
  speed; 384×384 round video notes (≤60 s); WebP sticker sets (≤120 items, 512 KiB cap);
  GIF→looping-MP4 conversion; emoji picker with search/skin tones/recents; custom emoji as
  `kind = custom_emoji` Stickers usable in reactions.
- **M7** introduces the `channel` chat type and threads (per-thread unread state), the
  single largest data-model extension after P0 — schema changes reviewed against
  [docs/07-erd.md](07-erd.md) before build.
- **M8** adds the scheduler worker (BullMQ delayed jobs publishing `scheduled_at`
  messages and assigning `seq` at publish time per Foundation §4.2(6)) and auto-delete
  sweep; slow mode enforced with `SLOW_MODE_ACTIVE` errors.

### 6.4 P1 exit criteria (gate G-P1)

| # | Criterion |
|---|-----------|
| 1 | All 6 P1-Must features (F-CHAT-11, F-MSG-17, F-MEDIA-8, F-MEDIA-10, F-MEDIA-13, F-GRP-11) pass their TC suites; Should/Could dispositions recorded per [docs/01-prd.md](01-prd.md) §8.2; G1/G2 clean; no P0 regression (full P0 regression suite green). |
| 2 | SLO soak (G3) repeated with P1 load — voice notes and galleries must not degrade NFR-2/NFR-6. |
| 3 | Restore drill (G4) repeated including sticker/GIF MinIO buckets; security checklist (G5) covers channels/threads permission surface. |
| 4 | Adoption signal: ≥1 active channel, ≥3 user-created folders, ≥1 custom sticker set in real use. |
| 5 | Live demo (G6); P2 plan re-baselined; explicit go/no-go on starting P2 vs. a stabilization iteration. |

---

## 7. Phase P2 — Advanced

### 7.1 Goal

The features that make Pigeon a *place* rather than a messenger: voice/video calls via
self-hosted LiveKit, moderation tooling, a Telegram-style bot API subset, stories, and
data export. This phase carries the plan's largest technical novelty (WebRTC) and its
pre-agreed cut lines (§10).

### 7.2 Scope by module (30 features)

| Module | F-ID range in P2 | Count | Summary |
|--------|------------------|-------|---------|
| MSG | F-MSG-22 … F-MSG-24 | 3 | Location sharing, contact sharing, translation hooks |
| CALL | F-CALL-1 … F-CALL-8 | 8 | 1:1 + group voice/video, screen share, history, ringing, in-call controls |
| SET | F-SET-7 | 1 | Personal data export |
| BOT | F-BOT-1 … F-BOT-6 | 6 | Bot accounts, HTTP API subset, webhooks, commands, inline keyboards, bots in groups |
| STORY | F-STORY-1 … F-STORY-5 | 5 | Post/view stories, reactions, viewers list, story replies |
| ADMIN | F-ADMIN-1 … F-ADMIN-7 | 7 | Bans, restrictions, reports + review queue, instance user admin, audit log, group action log |

### 7.3 Milestones

Ordering is deliberately the **reverse of the cut-line order** (§10): calls (kept last to
drop) are built first; stories (first to drop) are built last.

| Milestone | Weeks (from 2027-01-11) | Ends | Scope | Demo |
|-----------|------------------------|------|-------|------|
| **M9 — 1:1 calls** (v0.10.0) | 1–4 | 2027-02-07 | LiveKit + TURN deployment; F-CALL-1, -2, -6, -7, -8 | “First cross-country 1:1 video call, rung on a locked phone via push.” |
| **M10 — Group calls, moderation, sharing** (v0.11.0) | 5–8 | 2027-03-07 | F-CALL-3, -4, -5; F-ADMIN-1 … -7; F-MSG-22, -23, -24; F-SET-7 | “Friday game-night group call with screen share; a spam bot gets banned and audited.” |
| **M11 — Bots + stories** (v0.12.0, gate G-P2) | 9–12 | 2027-04-04 | F-BOT-1 … -6; F-STORY-1 … -5 | “A dice-roll bot with inline keyboards; weekend-trip stories with viewer lists.” |

Milestone DoD notes:

- **M9** includes a *network probe* week: TURN relay reachability (UDP 3478 / TLS 5349)
  validated from every member's home network before call UI work starts (risk R-7). Call
  signaling uses the canonical `call.*` WS events; ringing wakes locked phones via push.
- **M10** caps group calls at 30 participants (Foundation F-CALL-4) — far below LiveKit's
  ceiling, sized to the 16 GB VPS. Screen share is a LiveKit track, not a custom path.
  ADMIN work lands the append-only AuditLog and report queue.
- **M11** implements the Pigeon-native bot API subset at `/bot/<token>/<method>`
  (deviation D8) with webhook retries per Foundation §6.6, then stories with a 24 h
  expiry sweeper reusing the M8 auto-delete infrastructure.

### 7.4 P2 exit criteria (gate G-P2)

| # | Criterion |
|---|-----------|
| 1 | All surviving P2 F-IDs (after any §10 cuts) pass their TC suites; G1/G2 clean; full P0+P1 regression green. |
| 2 | Call quality acceptance: 8-person group video call, 30 min, zero drops attributable to the server, on the shared VPS while normal chat load runs (measured per [docs/10-sla-slo.md](10-sla-slo.md) call metrics). |
| 3 | SLO soak (G3): messaging NFRs unaffected by LiveKit co-residency (CPU/RAM headroom alerts quiet for 7 days). |
| 4 | G4 drill covers LiveKit config restore; G5 review covers bot token handling, webhook SSRF, and TURN exposure. |
| 5 | Live demo (G6); **1.0.0 readiness review** scheduled (§12.2); P3 spike charter agreed. |

---

## 8. Phase P3 — Parity Extras (Exploratory)

P3 is **roadmap-only** (Foundation §3: F-MSG-25, F-CHAN-7, F-BOT-7, F-BOT-8). No
production commitment. Work is organized as timeboxed spikes starting 2027-04-19, each
producing a written verdict (design doc, prototype, or a documented “no”), reviewed like
a mini-gate.

| Spike | F-ID | Timebox | Deliverable | Success criterion |
|-------|------|---------|-------------|-------------------|
| S1 — E2EE secret chats design | F-MSG-25 | 4 weeks | Design doc: X3DH key agreement + Double Ratchet sessions, key storage in IndexedDB, multi-session implications, UX for verification; extends [docs/11-security.md](11-security.md) | Design accepted or explicitly rejected with reasons; deviation D3 updated either way |
| S2 — Live broadcasts in channels | F-CHAN-7 | 2 weeks | Feasibility memo: LiveKit egress/ingress on the 8 vCPU VPS, viewer scaling to 100 | Go/no-go with measured CPU headroom numbers |
| S3 — Mini-apps | F-BOT-7 | 2 weeks | Prototype: sandboxed iframe bot web-app with postMessage bridge, auth token scoping | Prototype runs one toy mini-app; security review outcome recorded |
| S4 — Payments | F-BOT-8 | 0 (paper only) | One-page note reaffirming deviation D4 (no commercial dimension); revisit trigger defined | Note merged into this doc's next version |

P3 has no exit gate; it ends when the group stops wanting more, which is a legitimate
outcome for a friend-group product (see risk R-8).

---

## 9. Critical Path & Dependency Graph

The **critical path** (bold class in the diagram) is:
infra → auth → **seq engine + WS fan-out + offline cache (M1)** → groups → media
pipeline → P0 gate. Every later phase consumes M1's sync rails and M3's media pipeline;
slippage there moves every date after it. Conversely, NOTIF/PWA (M5), search, and all of
P1/P2 have slack against each other.

```mermaid
flowchart TB
    classDef crit fill:#b45309,stroke:#7c2d12,color:#fff,stroke-width:2px
    classDef gate fill:#1d4ed8,stroke:#1e3a8a,color:#fff

    subgraph P0["P0 - Core Messaging"]
        M0A["M0 Compose stack + CI/CD + backups"]
        M0B["M0 Auth: invites, login, tokens"]
        M1A["M1 seq engine + idempotent send"]
        M1B["M1 WS fan-out + sync.state gap recovery"]
        M1C["M1 Dexie offline cache"]
        M1D["M1 multi-session + drafts + read markers"]
        M2A["M2 groups, roles, permissions"]
        M3A["M3 upload service + MinIO"]
        M3B["M3 sharp/ffmpeg workers"]
        M4A["M4 replies, edits, reactions, pins"]
        M4B["M4 Postgres FTS search"]
        M5A["M5 Web Push + PWA shell"]
        M5B["M5 TOTP + password reset"]
        GP0["Gate G-P0"]
    end

    subgraph P1["P1 - Rich Messaging"]
        M6["M6 voice/video notes, stickers, GIFs, emoji"]
        M7A["M7 channels + threads"]
        M7B["M7 folders, archive, saved, galleries"]
        M7C["M7 global search"]
        M8A["M8 polls, scheduled/silent, auto-delete"]
        M8B["M8 slow mode, invite links, privacy"]
        GP1["Gate G-P1"]
    end

    subgraph P2["P2 - Advanced"]
        M9A["M9 LiveKit + TURN deploy"]
        M9B["M9 1:1 calls + ringing"]
        M10A["M10 group calls + screen share"]
        M10B["M10 moderation + audit log"]
        M10C["M10 location/contact/export"]
        M11A["M11 bot API + webhooks"]
        M11B["M11 stories"]
        GP2["Gate G-P2"]
    end

    M0A --> M0B --> M1A
    M1A --> M1B --> M1C --> M1D
    M1D --> M2A --> M3A --> M3B --> GP0
    M1D --> M4A --> GP0
    M4A --> M4B --> GP0
    M0B --> M5B --> GP0
    M1B --> M5A --> GP0

    GP0 --> M6
    M3B --> M6
    M2A --> M7A
    GP0 --> M7B
    M4B --> M7C
    M7A --> M8A
    M7B --> M8B
    M6 --> GP1
    M8A --> GP1
    M8B --> GP1
    M7C --> GP1

    GP1 --> M9A
    M0A --> M9A
    M5A --> M9B
    M9A --> M9B --> M10A --> GP2
    GP1 --> M10B --> GP2
    M3B --> M11B
    M10B --> M11A --> GP2
    M11B --> GP2
    GP1 --> M10C --> GP2

    class M0A,M0B,M1A,M1B,M1C,M1D,M2A,M3A,M3B crit
    class GP0,GP1,GP2 gate
```

Key dependency facts the schedule leans on:

| Dependency | Consequence |
|------------|-------------|
| `seq` engine + gap recovery (M1) precedes everything message-shaped | The WS protocol freezes at M1; later features add events but never change sync semantics. |
| Media pipeline (M3) feeds avatars (M4), voice/stickers/GIFs (M6), and stories (M11) | An M3 slip pushes M6 and M11 one-for-one; it does not block channels/folders (M7). |
| Channels + threads (M7) precede polls-in-channels and discussion UX (M8) | M7 schema work is reviewed against [docs/07-erd.md](07-erd.md) before build. |
| Push (M5) precedes call ringing (M9) | `call.ringing` push wake-up reuses the NOTIF pipeline unchanged. |
| Auto-delete sweeper (M8) precedes story expiry (M11) | Stories reuse the TTL machinery rather than a second scheduler. |
| LiveKit (M9A) is independent of P1 features | If P1 slips, M9A infra work can start in parallel as Dev A capacity allows. |

---

## 10. Cut Lines & Scope-Flex Policy

Cuts are decided **only at milestone boundaries**, by Dev A, recorded in this document's
changelog. A cut moves features to the *head of the next phase's backlog* — nothing is
silently deleted. Quality gates (G1–G6) are never traded for scope.

### 10.1 Ordered cut sequence (first to drop → last)

| Order | Cut | F-IDs | Rationale |
|-------|-----|-------|-----------|
| 1 | **Stories** | F-STORY-1 … F-STORY-5 | Self-contained, zero downstream dependents, lowest friend-group demand of P2. |
| 2 | **Bots** | F-BOT-1 … F-BOT-6 | Self-contained; fun but nothing else depends on it; the audit/moderation surface it needs (M10B) still ships. |
| 3 | **Group calls + screen share** | F-CALL-3, -4, -5 | 1:1 calls (F-CALL-1/2) remain; group calls are the most load- and QoS-risky slice of P2. |
| 4 | P1 trim | F-MEDIA-14 (custom emoji), F-MSG-18 (quizzes), F-SRCH-5 (jump to date), F-USER-9 (profile customization) | Cosmetic or niche; each is an additive layer on something that already shipped (stickers, polls, search, profiles). |
| 5 | P1 trim, second wave | F-CHAT-12 (auto-delete), F-GRP-13 (slow mode) | Only if P1 is >3 weeks late; note cut #5a (auto-delete) forces the story-expiry sweeper to be built in M11 instead. |

### 10.2 P0 flex items (may slip between P0 milestones, never out of P0)

| Item | F-IDs | Earliest | Latest |
|------|-------|----------|--------|
| TOTP 2FA | F-AUTH-5, -6 | M0 | M5 |
| Password reset via email | F-AUTH-8 | M0 | M5 (needs SMTP decision — see Open Questions) |
| Link previews | F-MSG-14 | M4 | M5 |
| Forwards | F-MSG-6 | M4 | M5 |

### 10.3 Never-cut list

Non-negotiable regardless of schedule pressure: `seq` ordering + gap recovery (F-MSG-3),
idempotent send, nightly backups + restore drills (NFR-5), auth security surface
(F-AUTH-4, F-AUTH-11), read model correctness (F-MSG-11, F-CHAT-3), and the RFC 9457
error contract. These are the substrate every future feature assumes.

---

## 11. Risk Register

Likelihood/Impact: L (low) / M (medium) / H (high). Owner drives mitigation and watches
the early signal; review at every milestone boundary.

| ID | Risk | L | I | Early signal | Mitigation & contingency | Owner |
|----|------|---|---|--------------|--------------------------|-------|
| R-1 | **Realtime sync complexity** — seq assignment, gap recovery, multi-session drafts/read-state edge cases eat M1 and leak defects into everything after | H | H | M1 burning >85 h budget; duplicate/out-of-order messages in dogfood | Build M1 as one vertical slice before any breadth; property-based tests on seq invariants; scripted chaos-reconnect test in CI; freeze [docs/09-api-realtime.md](09-api-realtime.md) protocol at M1 close. Contingency: extend M1 by 2 weeks and take it from M4 polish, not from M5 hardening. | Dev A |
| R-2 | **Media pipeline scope creep** — codec matrix (HEIC/HEVC/AV1), EXIF rotation, ffmpeg tuning become a tar pit | H | M | M3 week 1 spent on input-format bugs | Fixed output matrix (JPEG/WebP ≤2,560 px; H.264/AAC MP4; Opus OGG); unsupported input degrades to “send as file” with `UNSUPPORTED_MEDIA_TYPE`, never a bespoke path; 1-week hard timebox on transcode tuning. | Dev B |
| R-3 | **E2EE expectations vs deferral** — friends assume Telegram-style secret chats exist; trust surprise when they learn the operator can read the DB | M | M | Questions like “is this encrypted?” in the group | Deviation D3 stated in onboarding screen and README; no “secret chat” UI affordance until P3 S1 ships; publish the plain-language threat model from [docs/11-security.md](11-security.md); disk encryption + at-rest measures still applied. | Dev A |
| R-4 | **Single-maintainer bus factor** — Dev A is architect, operator, and holder of all credentials | M | H | Any week where only Dev A can deploy or restore | All infra as code in the repo; credentials in a shared vault with one trusted friend; Dev B runs at least one G4 restore drill solo; monthly operator-handoff checklist in [docs/13-deployment-ops.md](13-deployment-ops.md). | Dev A |
| R-5 | **VPS cost & capacity** — media growth and LiveKit CPU squeeze the 8 vCPU / 16 GB box; hobby budget fatigue | M | M | MinIO >70% of 500 GB media budget; CPU p95 >70% during calls | Disk usage alerts at 70%/85%; per-user storage visibility (F-SET-6); transcode queue deprioritized under load; group calls capped at 30; contingency: move MinIO to object-storage add-on volume (~€5/100 GB) before upgrading the whole VPS. | Dev A |
| R-6 | **iOS web push flakiness** — push requires installed PWA (iOS ≥16.4), and Safari drops subscriptions silently | H | M | iPhone friends missing mentions; push success rate <90% for iOS sessions in metrics | Aggressive install prompt on iOS; subscription health check on every app open with silent re-subscribe; in-app badge fallback; per-platform push delivery metrics in Grafana; documented expectation-setting (“install it or you may miss pings”). NFR scope note: push delivery is best-effort and not part of NFR-1..6. | Dev B |
| R-7 | **WebRTC NAT traversal** — CGNAT/symmetric NAT breaks P2 calls for some members | M | H | M9 network-probe week failures | TURN relay (TLS 5349 + UDP 3478) deployed with LiveKit; probe every member's network *before* building call UI; force-relay fallback path; audio-only degradation mode. Contingency: if >20% of members need relay and VPS bandwidth suffers, invoke cut line #3 (group calls) and keep 1:1. | Dev B |
| R-8 | **Motivation decay** — 9+ months of part-time work on a free product for friends; enthusiasm decays after P0 novelty | H | H | Two consecutive weeks under 10 team-hours; milestone slips without cuts being invoked | Demo milestone every ≤3 weeks with the friend group as audience; weekly deploys so progress is always visible (§12); pre-agreed cut lines remove guilt from descoping; cooldown week after each gate; explicit permission (this doc) to end the project at any gate with a working product. | Dev A |
| R-9 | **Backup/restore failure discovered too late** — backups run but restores don't (bad dump, missed bucket, dead offsite creds) | L | H | Restore-verification job red; offsite storage auth errors in Loki | Nightly automated restore of the latest dump into a scratch container with a row-count sanity check; MinIO mirror verified by object-count/size diff; G4 manual drill every phase; RPO 24 h / RTO 4 h rehearsed, not assumed. | Dev A |
| R-10 | **Friend-driven scope creep** — 30 users with direct access to the developers request pet features mid-milestone | H | M | Unplanned work >10% of a milestone's hours | All requests go to the parking lot (§13) by default; scope changes only at milestone boundaries via this document; Foundation change-request rule (§00 preamble) shields conventions; a visible “suggest a feature” channel makes deferral feel like process, not rejection. | Dev A |

---

## 12. Versioning & Release Cadence

### 12.1 Version scheme (semver-ish 0.x)

`0.MINOR.PATCH` while pre-1.0:

| Component | Rule |
|-----------|------|
| `MINOR` | Increments **once per milestone**: M0 → 0.1.0, M1 → 0.2.0, …, M8 → 0.9.0, M9 → 0.10.0, M11 → 0.12.0. Milestone tag = milestone DoD met. |
| `PATCH` | Increments on every deploy between milestones (weekly cadence + hotfixes). |
| `1.0.0` | Tagged after gate G-P2 **plus 30 consecutive days inside the NFR-1 error budget** with no Sev-1/Sev-2 defects. 1.0 is an operational statement, not a feature statement. |

Rules that ride along:

- Git tags `v0.x.y` on `main`; every prod deploy is a tag, every tag is reproducible from
  CI-built images (immutable digests).
- DB migrations are forward-only and must be backward-compatible for one release, so a
  failed deploy rolls back by redeploying the previous image without a down-migration.
- Phase-ahead features ship dark behind feature flags named `ff.<mod>.<feature>`
  (e.g. `ff.chan.channels`), flipped per-instance; flags removed within two minors of GA.
- API stability: `/api/v1` is additive-only after G-P0; breaking changes would require
  `/api/v2` (not planned) — enforced by contract tests against `api/openapi.yaml`.

### 12.2 Release cadence

| Aspect | Decision |
|--------|----------|
| Deploy window | **Weekly, Tuesday 21:30–22:00 instance-local time** (observed low-traffic window); hotfixes any time. |
| Downtime budget | ≤5 min per deploy (Compose pull + restart), drawn from the NFR-1 error budget (≈3 h 39 m/month); tracked on the [docs/10-sla-slo.md](10-sla-slo.md) budget dashboard. |
| Deploy mechanics | Merge to `main` → CI green → tag → GitHub Actions SSH deploy → automated smoke test (login + send message + WS echo) → Grafana annotation. Runbook in [docs/13-deployment-ops.md](13-deployment-ops.md). |
| Change log | `CHANGELOG.md` per release; from M7 onward, release notes are also posted to a **Pigeon announcements channel** on the instance itself (dogfooding F-CHAN-1). |
| Freeze policy | No deploys during gate soak weeks (G3) except Sev-1/Sev-2 fixes; no deploys 2026-12-19 → 2027-01-10 (A-8). |
| Defect SLAs | Sev-1 (instance down / data loss): hotfix same day. Sev-2 (core flow broken): next deploy. Sev-3/4: milestone backlog. |

---

## 13. Post-P3 Parking Lot

Ideas acknowledged but deliberately unscheduled. Default answer to new requests (risk
R-10): “parked here, reviewed at each gate.” Ordering is by current interest, not
commitment; none of these may contradict Foundation deviations without a Foundation
change request.

| # | Idea | Sketch | Earliest sensible slot | Notes |
|---|------|--------|------------------------|-------|
| PL-1 | Telegram history importer | Convert Telegram Desktop JSON export into Pigeon chats/messages/media | post-G-P0 tooling | The M2 demo script is the seed; productizing needs identity mapping + media re-upload. |
| PL-2 | Voice-note transcription | Local Whisper-class model on the VPS, transcript under voice messages | post-P2 | CPU-budget question; pairs with search indexing of transcripts. |
| PL-3 | Local-LLM message translation | Back F-MSG-24's hook with a self-hosted model instead of an external endpoint | post-P2 | F-MSG-24 ships the hook; this only swaps the backend. |
| PL-4 | Semantic search | pgvector embeddings alongside Postgres FTS (D11 stays: no search cluster) | post-P2 | Only if FTS proves insufficient in practice. |
| PL-5 | Matrix bridge / federation between friend instances | Bridge selected chats to another Pigeon or Matrix homeserver | P3+ | Large identity/security surface; explicitly out of current threat model. |
| PL-6 | Desktop wrapper (Tauri) | Thin shell for tray badge + global shortcuts | any | Violates no-native-apps spirit (D7) only mildly; PWA may be enough. |
| PL-7 | Watch-together | Synchronized video playback in a call via LiveKit data channels | post-M10 | Depends on group calls surviving cut line #3. |
| PL-8 | Message effects & animated reactions | Confetti/fullscreen effects on trigger emoji | post-P1 | Pure frontend sugar; good motivation-week candidate (R-8). |
| PL-9 | Custom themes | User CSS-variable theme editor beyond dark/light | post-P1 | F-SET-1 tokens make this cheap; low priority. |
| PL-10 | Birthday & event reminders | Instance calendar posting service messages / bot messages | post-M11 | Natural first-party bot on the F-BOT API. |
| PL-11 | Scheduled instance digest | Weekly “what you missed” email/push summary | post-P1 | Notification fatigue risk; needs opt-in design. |
| PL-12 | E2EE group chats | Extension of P3 S1 beyond 1:1 (sender-keys style) | after S1 acceptance | Explicitly out of S1's scope; recorded so nobody assumes S1 covers groups. |

---

## 14. Open Questions

| # | Question | Impact if unresolved | Proposed resolution path |
|---|----------|----------------------|--------------------------|
| OQ-1 | **Dev B availability beyond P0 is unconfirmed** (A-2). The P1/P2 capacity model assumes ~10 h/week from Dev B; solo-Dev-A velocity would stretch P1 to ~14 weeks and force earlier use of cut lines. | P1/P2 dates optimistic | Confirm at gate G-P0; if solo, re-baseline P1 to 14 weeks and pre-invoke P1 trim (cut #4) in the v0.2 plan. |
| OQ-2 | **P0 density**: 73 features in ~360 h (~4.9 h/feature) is aggressive even with AI-assist; the foundation offers no P0-internal prioritization to lean on. | M4/M5 squeeze; gate G-P0 slip | The §10.2 flex list is this plan's pressure valve; if M1 overruns per R-1 contingency, M4 scope is the donor. Concern noted against the P0 feature count in Foundation §3 — no change requested yet. |
| OQ-3 | **SMTP dependency for F-AUTH-8** (password reset via email): foundation mandates the flow but the stack table lists no mail component; a relay (self-hosted or a free-tier transactional sender) must be chosen — a new external dependency vs. assumption A-6. | M5 DoD blocked | Decide by M3: default proposal is a minimal self-hosted relay container documented in [docs/13-deployment-ops.md](13-deployment-ops.md); flag raised for Foundation §5 to add a mail row. |
| OQ-4 | **iOS push acceptance bar**: gate G-P0 requires F-NOTIF-1 TCs to pass, but iOS delivery is inherently best-effort (R-6). [docs/12-test-plan.md](12-test-plan.md) should define iOS push TCs as install-gated and health-check-based rather than delivery-guaranteed. | Gate ambiguity at G-P0 | Align with doc 12 owner before M5; this plan assumes install-gated acceptance. |
| OQ-5 | **LiveKit co-residency headroom**: no measured basis yet for running LiveKit + ffmpeg workers + Postgres on one 8 vCPU box during an 8-person video call (P2 exit criterion #3). | Possible forced cut #3 or VPS upgrade mid-P2 | M9A includes a load rehearsal before M10 starts; budget decision point recorded at M9 boundary (R-5 contingency). |
| OQ-6 | **Holiday-adjacent G-P1**: the P1 gate lands 2026-12-14, one week before the dead zone; a 2-week P1 slip pushes the gate into January and delays P2 by a month, not two weeks. | Calendar cliff | Accept asymmetric slip risk; if P1 trails >1 week at M7, invoke cut #4 immediately rather than gambling on December. |

---

*End of Roadmap & Milestones v0.1. Re-baselined at every phase gate; changes to phase
assignments of F-IDs require a change to [docs/00-foundation.md](00-foundation.md) first.*
