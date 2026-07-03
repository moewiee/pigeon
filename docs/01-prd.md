# Product Requirements Document (PRD)

| Field   | Value      |
|---------|------------|
| Version | 0.1        |
| Status  | Draft      |
| Date    | 2026-07-03 |
| Product | Pigeon     |
| Owner   | Product (Host) |
| Source of truth for scope & IDs | [docs/00-foundation.md](00-foundation.md) |

> This PRD owns **personas, user stories/journeys, prioritization (MoSCoW), success
> metrics, and phase acceptance criteria**. The feature inventory itself (F-IDs, phase
> assignments), entity names, limits, and SLO numbers are owned by
> [docs/00-foundation.md](00-foundation.md) and are referenced here verbatim — this
> document prioritizes them; it never redefines them.

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Problem Statement](#2-problem-statement)
3. [Goals & Non-Goals](#3-goals--non-goals)
4. [Personas](#4-personas)
5. [User Journeys](#5-user-journeys)
6. [Feature Requirements & Prioritization](#6-feature-requirements--prioritization)
7. [Success Metrics](#7-success-metrics)
8. [Release Phases & Acceptance Criteria](#8-release-phases--acceptance-criteria)
9. [Constraints & Assumptions](#9-constraints--assumptions)
10. [Risks & Mitigations](#10-risks--mitigations)
11. [Out of Scope](#11-out-of-scope)
12. [Open Questions](#12-open-questions)
13. [Document Cross-References](#13-document-cross-references)

---

## 1. Executive Summary

**Pigeon** is a self-hosted, web-only clone of Telegram Web built for one private friend
group of ~30 people. It reproduces the Telegram Web experience — instant messaging with
groups, media, reactions, read receipts, search, notifications, and eventually calls,
stories, and bots — on infrastructure the group owns: a single VPS running a NestJS
modular monolith, PostgreSQL 16, Redis 7, MinIO, and a React 18 PWA, all behind Caddy
with automatic TLS (stack per [00-foundation.md §5](00-foundation.md)).

The product ships in four phases defined in the foundation feature inventory
(142 features total):

| Phase | Theme | Features | Target window |
|---|---|---|---|
| **P0** | Core messaging — everything a group chat needs daily | 73 | Beta 2026-09-30 · GA 2026-10-31 |
| **P1** | Rich messaging — voice notes, stickers, polls, folders, channels | 35 | GA 2027-02-28 |
| **P2** | Advanced — calls (LiveKit), stories, bots, moderation, export | 30 | GA 2027-06-30 |
| **P3** | Parity extras — E2EE secret chats, live broadcasts, payments, mini-apps | 4 | Roadmap only; re-evaluate 2027-H2 |

(Date detail is owned by [docs/14-roadmap.md](14-roadmap.md); the windows above are the
product-level commitments this PRD's metrics are anchored to.)

**North-star outcome:** within 60 days of P0 GA, the friend group's primary group chat
lives on Pigeon — not Telegram — with ≥ 500 messages/week and ≥ 80% of invited members
active weekly (see [§7](#7-success-metrics)).

Pigeon deliberately deviates from real Telegram where global-scale mechanics add cost
without value at 30 users: no MTProto, no SMS/phone auth, E2EE deferred to P3, no
Premium/payments/ads, group cap 200, single region. All eleven deviations (D1–D11) are
enumerated in [00-foundation.md §2](00-foundation.md) and restated in
[§11 Out of Scope](#11-out-of-scope).

---

## 2. Problem Statement

### 2.1 The problem

A friend group of ~30 people currently coordinates its social life across Telegram
group chats. That works — but every message, photo, voice note, and location ping
transits and persists on infrastructure the group neither controls nor can inspect,
tied to phone numbers as identity. The group wants:

1. **Data ownership.** Chat history, media, and metadata stored on a machine the group
   administers, with its own backup and retention policy. No third party can mine,
   monetize, moderate, or lose the group's ten years of shared history.
2. **Privacy without phone numbers.** Membership by personal invitation, identified by
   chosen usernames — no phone number disclosure, no SIM dependency, no exposure to
   contact-graph harvesting.
3. **Independence from platform risk.** No account bans, no policy shifts, no feature
   paywalls (Telegram increasingly gates features behind Premium), no country-level
   blocking of a third-party service.
4. **A serious learning project.** The group includes several engineers who want to
   build and operate a production-grade realtime system end-to-end — protocol design,
   sync, media pipelines, observability, on-call — with real users they can't disappoint.

### 2.2 Why not just keep using Telegram?

| Consideration | Telegram | Pigeon |
|---|---|---|
| Data location | Telegram's multi-DC cloud; opaque retention | One VPS + MinIO the group owns; nightly backups under NFR-5 (RPO 24 h) |
| Identity | Phone number required | Username/email + invite code (deviation D2) |
| Export & portability | Partial export via desktop client | Full DB + object-store access; personal export F-SET-7 in P2 |
| Feature control | Fixed by Telegram; Premium paywalls | Group decides the roadmap; no paywalls (D4) |
| Moderation & bans | Platform ToS applies | Group's own norms; instance admin tools (ADMIN module, P2) |
| Availability guarantee | Best effort, historically excellent | 99.5% monthly (NFR-1) — honest, self-imposed |
| Client polish | World-class native + web apps | Web/PWA only (D7); P0 targets Telegram Web parity for core flows |
| E2EE secret chats | Available (mobile only) | Deferred to P3 roadmap (D3) |
| Cost | Free (ad/Premium-subsidized) | ~€50/month VPS + domain, paid by the group |

**Honest counterpoints, and why we proceed anyway:** Telegram is free, extremely
polished, and more available than a hobby VPS will ever be. Pigeon accepts a lower
availability target (99.5% vs. Telegram's de-facto ~99.9%+), a web-only client, and a
delayed E2EE story. The group proceeds because ownership, privacy, and the engineering
project are the point — feature-for-feature parity on the daily-use core (P0 scope) is
the bar that makes the trade acceptable, and the success metrics in [§7](#7-success-metrics)
exist precisely to verify the group actually migrates rather than politely ignoring the
instance.

### 2.3 Why a clone rather than an existing self-hosted messenger?

Matrix/Element, Rocket.Chat, and Zulip exist and are good. The group evaluated and
rejected them for this purpose: Element's UX diverges heavily from the Telegram
interaction model the group is habituated to (the single strongest predictor of
migration failure); Rocket.Chat and Zulip are team-chat shaped, not friend-group shaped
(threads-first, workspace semantics, no stories/voice-note culture). Replicating
Telegram Web's exact interaction grammar — chat list, seq-ordered infinite history,
reactions, voice notes, stickers — is a deliberate adoption strategy, not
not-invented-here. It is also the learning project the group wants.

---

## 3. Goals & Non-Goals

### 3.1 Goals

| # | Goal | Measured by |
|---|---|---|
| G1 | Replace Telegram as the group's primary chat within 60 days of P0 GA | SM-2 (north star), SM-3 |
| G2 | Telegram-Web-grade responsiveness: send→render p95 < 500 ms, reconnect recovery < 5 s p95 | NFR-2, NFR-3 (SM-4, SM-6) |
| G3 | Full data ownership: all content on group-controlled storage, restorable within 4 h | NFR-5; quarterly restore drill (§8.2) |
| G4 | Privacy-first identity: invite-only, no phone numbers, optional TOTP 2FA | F-AUTH-1/5/12 shipped in P0 |
| G5 | One responsive PWA serving desktop and mobile browsers, installable, offline-readable shell | F-SET-2; NFR-6 (SM-8) |
| G6 | Operable by one person: ≤ 2 h/week routine ops effort after P0 GA, runbook-driven | Ops log review at GA+90 (see docs/13-deployment-ops.md) |
| G7 | Phased Telegram parity per the 142-feature inventory, P0→P2 delivered within 12 months | §8 phase gates |

### 3.2 Non-Goals

These are deliberate product decisions, not omissions (deviations D1–D11 in
[00-foundation.md §2](00-foundation.md); full list in [§11](#11-out-of-scope)):

- **Not a public service.** One instance, ~30 personally-known members, invite-only.
  No open registration, no federation, no multi-tenancy.
- **Not wire-compatible with Telegram.** No MTProto (D1); existing Telegram clients
  cannot connect. The Bot API is a Pigeon-native subset, not Telegram-compatible (D8).
- **Not scale-proof.** Design cap 200 members/chat (D6), ~100 concurrent WS
  connections, single region (D5). No sharding, autoscaling, or multi-region — ever,
  by design.
- **Not E2EE at launch.** TLS in transit + at-rest encryption on a trusted server;
  X3DH + Double Ratchet secret chats are a P3 roadmap item only (D3).
- **Not commercial.** No Premium, payments, ads, or crypto (D4). No growth loops,
  no analytics beyond the group's own operational metrics.
- **Not native.** No iOS/Android/desktop apps (D7); the PWA is the only client.

---

## 4. Personas

Four personas cover the entire user base. All are real friend-group archetypes; names
are illustrative. Every feature in [§6](#6-feature-requirements--prioritization) serves
at least one of them.

### 4.1 P-HOST — "Dana", the Instance Admin (Host)

| Attribute | Detail |
|---|---|
| Role | Operates the VPS; owns the domain, backups, upgrades, and invite codes. Also a daily chat user. Backend engineer by trade. |
| Devices | Linux desktop (Firefox), Android phone (Chrome PWA) |
| Goals | Keep the instance up within the 99.5% SLO with ≤ 2 h/week effort; onboard all 30 friends smoothly; never lose data; learn production ops. |
| Frustrations | Being the single point of failure; 3 a.m. pager anxiety; friends blaming "Dana's server" for any glitch. |
| Key features | F-AUTH-12 (invite management), F-AUTH-10/11, F-ADMIN-5/6 (P2), plus everything a regular member uses. |
| Success looks like | Grafana dashboards green, restore drill passes, nobody mentions the infrastructure. |

### 4.2 P-GADMIN — "Sam", the Group Admin

| Attribute | Detail |
|---|---|
| Role | Social organizer; created and moderates the main 25-person group and several event/trip groups. Power user, non-engineer. |
| Devices | Windows laptop (Chrome), iPhone (installed PWA, Safari engine) |
| Goals | Keep the main group tidy: pin plans, remove spam-y forwards, set permissions so pranks stay funny; run polls for scheduling. |
| Frustrations | Chaotic chats before events; important info scrolling away; herding people onto a new platform. |
| Key features | F-GRP-1..10, F-GRP-15 (P0); F-MSG-13, F-MSG-9 (admin delete); F-MSG-17 polls, F-GRP-12 invite links, F-GRP-13 slow mode (P1); F-ADMIN-1/2/7 (P2). |
| Success looks like | Group runs itself; plans get decided in polls; nothing important gets lost. |

### 4.3 P-MEMBER — "Riley", the Regular Member

| Attribute | Detail |
|---|---|
| Role | Daily driver. Chats one-to-one and in groups, shares photos and links, reacts to everything. Keeps Pigeon open in a desktop tab at work and on the phone at home. |
| Devices | macOS desktop (Safari + Chrome), Android phone (installed PWA) |
| Goals | Same fluency as Telegram Web: fast send, reliable sync between desktop and phone, drafts that follow them across devices, searchable history. |
| Frustrations | Anything slower or clumsier than Telegram; missing messages after reconnect; notification spam from muted-worthy chats. |
| Key features | The entire MSG, CHAT, MEDIA-P0, NOTIF, SRCH-P0 sets; F-AUTH-9/10 multi-session; F-CHAT-5 drafts; F-SET-1 theme. |
| Success looks like | Forgets Pigeon isn't Telegram within a week. |

### 4.4 P-CASUAL — "Kim", the Casual / Mobile-Only Member

| Attribute | Detail |
|---|---|
| Role | Checks in a few times a week, almost exclusively on a mid-range Android phone over 4G. Reads far more than writes. Low tolerance for friction; will silently fall back to the old Telegram group if Pigeon annoys them. |
| Devices | Android phone only (Chrome, may or may not install the PWA) |
| Goals | Open the link, see what happened, react, maybe reply with a photo or voice note (P1). Get notified only for mentions and DMs. |
| Frustrations | Slow loads on 4G, login friction, re-login loops, broken push, having to learn anything. |
| Key features | NFR-6 (< 2.5 s p75 initial load), F-SET-2 offline shell, F-NOTIF-1/3/5, F-CHAT-3 unread badges, F-MSG-10 reactions, F-MEDIA-1 photos. |
| Success looks like | Never thinks about Pigeon as software; it's just "the chat". |

**Population estimate against the 30-member instance:** 1 Host, 2–3 group admins,
~15 regular members, ~11 casual members. Casual members dominate the risk profile for
adoption (see R1, [§10](#10-risks--mitigations)) — P0 UX quality on mid-range mobile is
therefore a Must-level concern, not a polish item.

---

## 5. User Journeys

Five journeys cover the activation funnel and the highest-frequency loops. Screen-level
behavior is owned by [docs/04-fsd.md](04-fsd.md); these journeys define the product
intent and the moments where users are won or lost.

### 5.1 J1 — Invitation to first message (activation, all personas)

The single most important journey: every drop-off here is a friend lost to Telegram
inertia. Target: **< 3 minutes, ≤ 8 steps, from tapping the invite link to sending a
first message** (measured by SM-1).

```mermaid
flowchart TD
    A["Dana creates invite code<br/>F-AUTH-12: expiry 30d, 1 use"] --> B["Friend receives link<br/>via existing channel"]
    B --> C["Registration form<br/>username + email + password<br/>F-AUTH-1"]
    C --> D{"Invite code valid?"}
    D -- "no: INVITE_INVALID" --> C2["Clear error, retry<br/>or ask Dana"]
    C2 --> C
    D -- yes --> E["Logged in, session created<br/>F-AUTH-2/9"]
    E --> F["Set display name + avatar<br/>F-USER-1/2 (skippable)"]
    F --> G["Added to main group by Sam<br/>F-GRP-2, or via link F-GRP-3"]
    G --> H["Prompt: enable notifications<br/>F-NOTIF-1 + install PWA F-SET-2<br/>(dismissable, re-offered later)"]
    H --> I["Sends first message or reaction<br/>F-MSG-1 / F-MSG-10"]
    I --> J(["ACTIVATED — SM-1"])
```

Product requirements embedded in this journey:

- Registration is a **single screen** (username, email, password, invite code
  pre-filled from the link); avatar/profile setup is skippable and re-promptable.
- Push-permission and PWA-install prompts come **after** the first chat renders, never
  before — Kim must see value before being asked for anything.
- Failure states use the canonical error codes (`INVITE_INVALID`, `VALIDATION_FAILED`)
  with human-readable recovery text per [docs/08-api-rest.md](08-api-rest.md).

### 5.2 J2 — Riley's daily loop (desktop + mobile sync)

1. **08:30, phone:** push notification (F-NOTIF-1) for an @mention (F-MSG-12) in
   "trip-planning". Tap → PWA opens directly to the chat, unread divider at the right
   `seq`, badge counts correct (F-CHAT-3).
2. Reads, reacts 👍 (F-MSG-10), starts typing a reply, gets off the bus mid-sentence —
   draft persists (F-CHAT-5).
3. **09:10, work desktop:** opens the Pigeon tab (second session, F-AUTH-9). Draft is
   waiting in the composer via `chat.draft_updated`; read state already synced — no
   double-badges (F-MSG-11, `chat.read`).
4. Finishes the reply with **bold** formatting (F-MSG-2) and a reply-quote (F-MSG-5);
   send feels instant (optimistic render, F-MSG-1; NFR-2 governs recipient render).
5. Laptop lid closes for a meeting; reopens 40 min later. WS reconnects, `sync.state`
   arrives, gaps backfill silently in < 5 s (F-MSG-3, NFR-3). No missing or duplicated
   messages — ever. This is the trust-critical moment of the whole product.
6. **Evening, phone:** searches "pizza place" in-chat (F-SRCH-1), jumps to last week's
   message, forwards it to a 1:1 chat (F-MSG-6).

### 5.3 J3 — Sam sets up an event group

1. Creates group "Đà Lạt Trip 2026" with 12 initial members (F-GRP-1, ≤ 200 cap).
2. Sets description + rules (F-GRP-10); service messages announce joins (F-GRP-15).
3. Configures default member permissions: everyone can send media, nobody but admins
   can pin (F-GRP-7); promotes one co-organizer to admin with `can_pin_messages` and
   `can_delete_messages` only (F-GRP-5/6).
4. Pins the logistics message (F-MSG-13); pins the chat for all to find (F-CHAT-4 is
   per-user; Sam asks members to pin — noted as UX guidance, not a feature).
5. Shares a join link for the two friends nobody had contact info for (F-GRP-3).
6. *(P1)* Runs a poll for the departure date (F-MSG-17); switches announcements to a
   channel with a linked discussion group (F-CHAN-1/4).
7. After the trip: kicks the one person who was only there for logistics — kidding;
   archives the chat (F-CHAT-10, P1).

### 5.4 J4 — Dana operates the instance (Host loop)

1. **Onboarding wave:** creates 30 invite codes with 30-day expiry, 1 use each
   (F-AUTH-12, limits per foundation §6.5); tracks redemptions.
2. **Weekly (~30 min):** reviews the Grafana SLO dashboard (NFR-1..6 burn rates per
   [docs/10-sla-slo.md](10-sla-slo.md)), checks disk/MinIO growth, applies image
   updates via Compose during the maintenance window (Sun 03:00–05:00 ICT).
3. **Nightly (automated):** backups run per NFR-5; Dana gets a success/failure
   notification. **Quarterly:** restore drill against a scratch VM, validating RTO ≤ 4 h.
4. **Support:** a friend loses their phone → Dana walks them through revoking the
   session from another device (F-AUTH-10) and resetting their password (F-AUTH-8).
5. *(P2)* Reviews the report queue (F-ADMIN-4) and audit log (F-ADMIN-6) — realistically
   near-empty in a friend group, but present because trust ≠ no tooling.

### 5.5 J5 — Kim shares trip photos on 4G (media path)

1. Opens Pigeon from the home-screen icon; shell renders from cache instantly, recent
   chats readable offline (F-SET-2), fresh content syncs in.
2. Selects 8 photos → album (F-MEDIA-4); upload runs chunked with progress and survives
   a tunnel-induced network drop via resume (F-MEDIA-5, 8 MiB chunks).
3. Photos are auto-compressed (≤ 2,560 px, F-MEDIA-1); recipients see blurhash
   placeholders instantly, then thumbnails (F-MEDIA-6); tapping opens the lightbox
   viewer (F-MEDIA-7).
4. Upload success is an SLO, not a hope: ≥ 99% (NFR-4, SM-7). A failed upload always
   offers retry without re-selecting files.

---

## 6. Feature Requirements & Prioritization

### 6.1 Method

The feature inventory — IDs, names, descriptions, phase assignments — is defined in
[00-foundation.md §3](00-foundation.md) (142 features) and is **not** modified here.
This PRD adds one thing: a **MoSCoW priority, scoped to each feature's assigned phase**:

| Priority | Meaning (within the feature's phase) |
|---|---|
| **M** — Must | Blocks the phase's exit gate ([§8](#8-release-phases--acceptance-criteria)). The phase does not ship without it. |
| **S** — Should | Committed for the phase; may slip to the phase's first fast-follow minor release (≤ 6 weeks post-GA) with Host sign-off. |
| **C** — Could | In-phase stretch; first candidate to defer to the next phase without renegotiating scope. |
| **W** — Won't (this horizon) | P3 roadmap-only items. Documented, not scheduled. |

Rationale is given only where the priority is non-obvious. Each module opens with its
anchor user story (persona-tagged); the SRS ([docs/02-srs.md](02-srs.md)) derives formal
FRs from these features, and [docs/12-test-plan.md](12-test-plan.md) closes the
F → FR → UC → TC traceability chain.

**Priority distribution (all 142 features):**

| Phase | Must | Should | Could | Won't | Total |
|---|---|---|---|---|---|
| P0 | 53 | 20 | 0 | — | 73 |
| P1 | 6 | 18 | 11 | — | 35 |
| P2 | 11 | 16 | 3 | — | 30 |
| P3 | — | — | — | 4 | 4 |
| **Total** | **70** | **54** | **14** | **4** | **142** |

### 6.2 AUTH — Authentication & Sessions

> *As Riley, I sign in once per device and stay signed in on both, and as Dana I control
> who can ever create an account.* (P-MEMBER, P-HOST)

| F-ID | Feature | Phase | MoSCoW | Prioritization note |
|---|---|---|---|---|
| F-AUTH-1 | Invite-code registration | P0 | M | The activation funnel (J1) starts here. |
| F-AUTH-2 | Login | P0 | M | |
| F-AUTH-3 | Logout | P0 | M | |
| F-AUTH-4 | Token refresh & rotation | P0 | M | Silent re-auth is what makes the PWA feel native; re-login loops are a Kim-killer. |
| F-AUTH-5 | TOTP 2FA enrollment | P0 | S | Security-conscious minority feature; Host + engineers adopt first. |
| F-AUTH-6 | TOTP 2FA login challenge | P0 | S | Ships with F-AUTH-5. |
| F-AUTH-7 | Password change | P0 | M | |
| F-AUTH-8 | Password reset via email | P0 | M | Only self-service lockout recovery; without it every lockout pages Dana. |
| F-AUTH-9 | Multi-session support | P0 | M | Desktop+phone concurrency is core to the Telegram model (J2). |
| F-AUTH-10 | Session management | P0 | M | Lost-phone revocation (J4 step 4) is a safety requirement, not a convenience. |
| F-AUTH-11 | Brute-force protection | P0 | M | Internet-exposed login endpoint. |
| F-AUTH-12 | Invite code management | P0 | M | Gate to G4; Dana's onboarding tool. |

### 6.3 USER — Users, Profiles, Contacts, Presence

> *As Riley, I see who's around and reach anyone on the instance by @username.* (P-MEMBER)

| F-ID | Feature | Phase | MoSCoW | Prioritization note |
|---|---|---|---|---|
| F-USER-1 | User profile | P0 | M | |
| F-USER-2 | Profile avatar | P0 | M | Faceless chats feel dead; avatars drive the "this is ours" feeling. |
| F-USER-3 | Add/remove contacts | P0 | M | |
| F-USER-4 | Contact list | P0 | M | |
| F-USER-5 | Presence (online/offline) | P0 | M | Core Telegram "aliveness" signal. |
| F-USER-6 | Last seen | P0 | M | Pairs with presence; privacy control arrives with F-SET-5 (P1). |
| F-USER-7 | User lookup by username | P0 | M | Only discovery mechanism on the instance. |
| F-USER-8 | Block/unblock users | P0 | S | Rarely needed among 30 friends; parity + safety valve. |
| F-USER-9 | Profile customization | P1 | C | Pure delight; cut first under P1 pressure. |

### 6.4 CHAT — Chat List & Per-Chat State

> *As Kim, I open the app and know in two seconds what needs my attention.* (P-CASUAL)

| F-ID | Feature | Phase | MoSCoW | Prioritization note |
|---|---|---|---|---|
| F-CHAT-1 | Chat list | P0 | M | The home screen. |
| F-CHAT-2 | Open/create private chat | P0 | M | |
| F-CHAT-3 | Unread counters | P0 | M | Drives the daily-return loop. |
| F-CHAT-4 | Pin/unpin chats | P0 | S | ≤ 5 pins; high value, not gate-worthy. |
| F-CHAT-5 | Drafts | P0 | S | Cross-session drafts (J2) are a signature parity moment; slips only under duress. |
| F-CHAT-6 | Per-chat mute & notification overrides | P0 | M | Without mute, push becomes spam and gets globally disabled — killing SM-8. |
| F-CHAT-7 | Clear history / delete chat | P0 | S | |
| F-CHAT-8 | Mark chat read/unread | P0 | S | Auto-read on view is M via F-MSG-11; the manual toggle is the S part. |
| F-CHAT-9 | Chat folders | P1 | S | |
| F-CHAT-10 | Archived chats | P1 | S | |
| F-CHAT-11 | Saved Messages | P1 | M | Cheap (a `saved`-type Chat), structurally load-bearing for forwards/bookmarks. |
| F-CHAT-12 | Per-chat auto-delete timer | P1 | C | Niche in a trusted group. |
| F-CHAT-13 | Shared media gallery | P1 | S | Main answer to "where's that photo from March?". |

### 6.5 MSG — Messages

> *As Riley, sending feels instant, nothing ever arrives out of order or goes missing,
> and I can fix my typos.* (P-MEMBER)

| F-ID | Feature | Phase | MoSCoW | Prioritization note |
|---|---|---|---|---|
| F-MSG-1 | Text messages | P0 | M | |
| F-MSG-2 | Rich text formatting | P0 | M | Entity-range model is shared plumbing with mentions (F-MSG-12); can't be bolted on later. |
| F-MSG-3 | Ordering & gap recovery | P0 | M | The trust-critical invariant (J2 step 5); `seq` semantics per foundation §4.2. |
| F-MSG-4 | Infinite history | P0 | M | |
| F-MSG-5 | Replies | P0 | M | Group conversations are unreadable without them. |
| F-MSG-6 | Forwards | P0 | S | ≤ 100 per batch. |
| F-MSG-7 | Edits | P0 | M | 48 h window per foundation §6.5. |
| F-MSG-8 | Delete for me | P0 | S | |
| F-MSG-9 | Delete for everyone | P0 | M | 48 h window (admins unlimited); the "wrong chat" panic button. |
| F-MSG-10 | Reactions | P0 | M | Highest-frequency interaction after reading; Kim's primary verb. |
| F-MSG-11 | Read receipts | P0 | M | sent → read model (deviation D10). |
| F-MSG-12 | Mentions | P0 | M | Powers the only notification Kim wants. |
| F-MSG-13 | Pin message | P0 | S | Single pin in P0; multi-pin is F-MSG-16. |
| F-MSG-14 | Link previews | P0 | S | Server-fetched OG cards; visual parity, not functional core. |
| F-MSG-15 | Typing indicators | P0 | S | Signature "feel" feature; cheap; ships in P0 beta but doesn't block GA. |
| F-MSG-16 | Multiple pinned messages | P1 | C | ≤ 100/chat. |
| F-MSG-17 | Polls | P1 | M | The #1 requested P1 feature — every event gets scheduled by poll (J3). |
| F-MSG-18 | Quizzes | P1 | C | Poll variant; low marginal cost but zero urgency. |
| F-MSG-19 | Scheduled messages | P1 | S | |
| F-MSG-20 | Silent messages | P1 | S | Pairs with F-NOTIF-7. |
| F-MSG-21 | Threads / comments | P1 | C | Largest P1 engineering item; also gates F-CHAN-4. Explicit cut line if P1 slips. |
| F-MSG-22 | Location sharing | P2 | S | Static point only. |
| F-MSG-23 | Contact sharing | P2 | C | |
| F-MSG-24 | Message translation hooks | P2 | C | Pluggable endpoint; group is bilingual but shares languages. |
| F-MSG-25 | E2EE secret chats | P3 | W | Roadmap only (D3); design doc in P3, no committed build. |

### 6.6 MEDIA — Media, Files & Expressive Content

> *As Kim, photos just work on 4G; as Riley, voice notes and stickers make it feel like
> Telegram, not email.* (P-CASUAL, P-MEMBER)

| F-ID | Feature | Phase | MoSCoW | Prioritization note |
|---|---|---|---|---|
| F-MEDIA-1 | Photo messages | P0 | M | |
| F-MEDIA-2 | Video messages | P0 | M | H.264/AAC transcode for universal playback. |
| F-MEDIA-3 | File/document messages | P0 | M | ≤ 2 GiB. |
| F-MEDIA-4 | Albums | P0 | S | 2–10 items; heavy UI, high delight (J5). |
| F-MEDIA-5 | Chunked resumable uploads | P0 | M | 2 GiB over mobile networks is impossible without resume; NFR-4 depends on it. |
| F-MEDIA-6 | Thumbnails & blurhash | P0 | M | Perceived-performance backbone for NFR-6. |
| F-MEDIA-7 | Media viewer | P0 | M | |
| F-MEDIA-8 | Voice messages | P1 | M | The P1 headline; the group's Telegram usage is voice-note-heavy. |
| F-MEDIA-9 | Video messages (round) | P1 | S | |
| F-MEDIA-10 | Stickers | P1 | M | Expressiveness parity; instance-hosted (D9). |
| F-MEDIA-11 | Custom sticker sets | P1 | S | The group's in-jokes as infrastructure. |
| F-MEDIA-12 | GIFs | P1 | S | |
| F-MEDIA-13 | Emoji picker | P1 | M | Also serves reactions; P0 uses the OS keyboard as interim. |
| F-MEDIA-14 | Custom emoji | P1 | C | Stickers with `kind = custom_emoji`; defer freely. |

### 6.7 GRP — Groups

> *As Sam, I shape how each group behaves so I don't have to police it.* (P-GADMIN)

| F-ID | Feature | Phase | MoSCoW | Prioritization note |
|---|---|---|---|---|
| F-GRP-1 | Create group | P0 | M | |
| F-GRP-2 | Add members | P0 | M | Primary onboarding path into the main group (J1). |
| F-GRP-3 | Join via invite link | P0 | S | P0 ships one default link/group; named/expiring links are F-GRP-12 (P1). |
| F-GRP-4 | Leave group | P0 | M | |
| F-GRP-5 | Roles | P0 | M | owner/admin/member per foundation §4.2(8). |
| F-GRP-6 | Granular admin permissions | P0 | S | Flag set per foundation §4.2(9); coarse roles suffice for GA if needed. |
| F-GRP-7 | Default member permissions | P0 | S | |
| F-GRP-8 | Remove (kick) members | P0 | M | |
| F-GRP-9 | Member list | P0 | M | |
| F-GRP-10 | Edit group info | P0 | M | |
| F-GRP-15 | Service messages | P0 | M | Groups feel broken without join/leave/pin notices. |
| F-GRP-11 | Group avatar | P1 | M | Foundation assigns P1; within P1 it's the first thing users notice missing. |
| F-GRP-12 | Invite links with expiry/usage limits | P1 | S | |
| F-GRP-13 | Slow mode | P1 | C | 30 friends rarely need throttling. |
| F-GRP-14 | Ownership transfer | P1 | S | Needed before anyone can gracefully leave a group they own. |

### 6.8 CHAN — Channels (Broadcast)

> *As Sam, I announce plans once, in a place where they can't be scrolled away by memes.*
> (P-GADMIN)

| F-ID | Feature | Phase | MoSCoW | Prioritization note |
|---|---|---|---|---|
| F-CHAN-1 | Create channel | P1 | S | Channel module ships as a coherent S-block. |
| F-CHAN-2 | Subscribe/unsubscribe | P1 | S | |
| F-CHAN-3 | Post as channel | P1 | S | |
| F-CHAN-4 | Discussion group link | P1 | C | Depends on threads (F-MSG-21, also C) — they cut together. |
| F-CHAN-5 | Post view counts | P1 | C | |
| F-CHAN-6 | Channel admin roles | P1 | S | |
| F-CHAN-7 | Live broadcasts | P3 | W | Roadmap only. |

### 6.9 CALL — Voice & Video Calls

> *As Riley, calling a friend is one tap from the chat — no "what's your Zoom?"*
> (P-MEMBER)

| F-ID | Feature | Phase | MoSCoW | Prioritization note |
|---|---|---|---|---|
| F-CALL-1 | 1:1 voice calls | P2 | M | P2's headline value. |
| F-CALL-2 | 1:1 video calls | P2 | M | |
| F-CALL-3 | Group voice calls | P2 | S | |
| F-CALL-4 | Group video calls | P2 | S | ≤ 30 participants. |
| F-CALL-5 | Screen sharing | P2 | S | |
| F-CALL-6 | Call history | P2 | S | Rendered as `call`-type messages. |
| F-CALL-7 | Ringing & call notifications | P2 | M | Calls that don't ring don't exist; hardest push-wake problem on iOS (R2). |
| F-CALL-8 | In-call controls | P2 | M | Mute/camera/device switching is baseline usability. |

### 6.10 NOTIF — Notifications

> *As Kim, I'm notified for what matters to me and nothing else.* (P-CASUAL)

| F-ID | Feature | Phase | MoSCoW | Prioritization note |
|---|---|---|---|---|
| F-NOTIF-1 | Web push notifications | P0 | M | The retention engine; VAPID per stack table. |
| F-NOTIF-2 | In-app notifications | P0 | M | |
| F-NOTIF-3 | Global notification settings | P0 | M | |
| F-NOTIF-4 | Notification preview privacy | P0 | S | |
| F-NOTIF-5 | Mute durations | P0 | M | 1 h / 8 h / forever; pairs with F-CHAT-6. |
| F-NOTIF-6 | App badge counts | P0 | S | Badging API support varies; progressive enhancement. |
| F-NOTIF-7 | Silent delivery | P1 | S | With F-MSG-20. |

### 6.11 SRCH — Search

> *As Riley, anything ever said is findable in seconds.* (P-MEMBER)

| F-ID | Feature | Phase | MoSCoW | Prioritization note |
|---|---|---|---|---|
| F-SRCH-1 | In-chat message search | P0 | M | Postgres FTS (D11). |
| F-SRCH-2 | Chat list search | P0 | M | |
| F-SRCH-3 | Global search | P1 | S | |
| F-SRCH-4 | Search filters | P1 | S | |
| F-SRCH-5 | Jump to date | P1 | C | |

### 6.12 SET — Settings & Personal Data

> *As Kim, it looks right on my phone at night; as Riley, my data is mine to take.*
> (P-CASUAL, P-MEMBER)

| F-ID | Feature | Phase | MoSCoW | Prioritization note |
|---|---|---|---|---|
| F-SET-1 | Dark/light theme | P0 | M | Disproportionately visible; follow-system default. |
| F-SET-2 | PWA install & offline shell | P0 | M | Deviation D7 makes this the entire "app" story; gates NFR-6. |
| F-SET-3 | Blocked users management | P0 | S | With F-USER-8. |
| F-SET-4 | Account deletion | P0 | S | Self-service with grace period; ownership promise (G3/G4) demands it in P0. |
| F-SET-5 | Privacy settings | P1 | S | Last-seen/photo visibility, group-add control. |
| F-SET-6 | Storage & cache management | P1 | C | |
| F-SET-7 | Personal data export | P2 | S | JSON + media; complements Host-level backups. |

### 6.13 BOT — Bots & Automation

> *As Dana, the group's engineers can build the dinner-poll bot and the meme bot without
> touching the server.* (P-HOST)

| F-ID | Feature | Phase | MoSCoW | Prioritization note |
|---|---|---|---|---|
| F-BOT-1 | Bot accounts | P2 | M | Foundation of the module (bots are Users, §4.2(10)). |
| F-BOT-2 | Bot HTTP API subset | P2 | M | Pigeon-native, Telegram-styled (D8). |
| F-BOT-3 | Webhooks | P2 | S | |
| F-BOT-4 | Commands | P2 | S | |
| F-BOT-5 | Inline keyboards | P2 | S | |
| F-BOT-6 | Bots in groups | P2 | S | |
| F-BOT-7 | Mini-apps | P3 | W | Roadmap only. |
| F-BOT-8 | Payments (bot-driven) | P3 | W | Roadmap only (D4). |

### 6.14 STORY — Stories

> *As Kim, I share a moment without starting a conversation.* (P-CASUAL)

| F-ID | Feature | Phase | MoSCoW | Prioritization note |
|---|---|---|---|---|
| F-STORY-1 | Post stories | P2 | M | Module anchor; 24 h expiry. |
| F-STORY-2 | Story viewer | P2 | M | Posting without viewing is nothing. |
| F-STORY-3 | Story reactions | P2 | S | |
| F-STORY-4 | Story viewers list | P2 | S | |
| F-STORY-5 | Story reply | P2 | S | |

### 6.15 ADMIN — Moderation & Instance Administration

> *As Dana, when something does go wrong among 30 friends, I have tools and a paper
> trail instead of raw SQL.* (P-HOST, P-GADMIN)

| F-ID | Feature | Phase | MoSCoW | Prioritization note |
|---|---|---|---|---|
| F-ADMIN-1 | Ban users from group | P2 | M | Kick without ban-on-rejoin is theater. |
| F-ADMIN-2 | Restrict members | P2 | S | |
| F-ADMIN-3 | Report content/users | P2 | S | |
| F-ADMIN-4 | Report review queue | P2 | S | |
| F-ADMIN-5 | Instance user administration | P2 | M | Replaces Dana's psql sessions for suspend/reactivate/delete. |
| F-ADMIN-6 | Audit log | P2 | M | Security requirement per docs/11-security.md; append-only. |
| F-ADMIN-7 | Group admin action log | P2 | C | |

---

## 7. Success Metrics

All metrics are measured from first-party instrumentation only (Prometheus/Grafana/Loki
server-side; a lightweight client telemetry beacon batched to the backend — no
third-party analytics, consistent with the privacy goal G4). Measurement mechanics are
owned by [docs/10-sla-slo.md](10-sla-slo.md) (SLO metrics) and
[docs/06-tsd.md](06-tsd.md) (client telemetry design). Targets below are evaluated at
the checkpoint stated; SM-4..SM-7 and SM-10 are the PRD-level restatement of NFRs and
must match [00-foundation.md §7](00-foundation.md) exactly.

| ID | Metric | Definition | Target | Checkpoint |
|---|---|---|---|---|
| SM-1 | **Activation rate** | % of redeemed invites whose account sends ≥ 1 message or reaction within 7 days of registration | ≥ 80% (≥ 24 of ~30) | P0 GA + 30 d |
| SM-2 | **Migration (north star)** | Main friend-group chat active on Pigeon: ≥ 500 messages/week sustained over 4 consecutive weeks, and the legacy Telegram group demoted to fallback (self-reported in-group poll) | Achieved | P0 GA + 60 d |
| SM-3 | **Engagement** | WAU ≥ 24 (80% of 30); DAU ≥ 12 (40%); stickiness DAU/WAU ≥ 0.5. Active = any authenticated session with a read or write action | All three | P0 GA + 90 d, sustained |
| SM-4 | **Delivery latency** | Message send → recipient render, same region, p95, from paired client timestamps sampled on 10% of sends | < 500 ms (= NFR-2) | Continuous from beta |
| SM-5 | **Crash-free sessions** | % of client sessions without an unhandled exception/rejection reaching the global error boundary | ≥ 99.5% | Continuous from beta |
| SM-6 | **Sync reliability** | WS reconnect + full gap recovery p95; plus **zero** confirmed lost/duplicated/misordered messages (invariant, tracked as incident count) | < 5 s (= NFR-3); 0 incidents | Continuous |
| SM-7 | **Media upload success** | Completed uploads / initiated uploads (excluding user cancels) | ≥ 99% (= NFR-4) | Continuous |
| SM-8 | **Platform adoption** | Push opt-in among WAU ≥ 70%; PWA install among mobile-primary users ≥ 50% | Both | P0 GA + 90 d |
| SM-9 | **Retention** | Week-4 retention of activated users (active in week 4 after activation) | ≥ 85% | Rolling |
| SM-10 | **Availability** | API + WS monthly availability | ≥ 99.5% (= NFR-1) | Monthly |
| SM-11 | **Ops load** | Host routine operations time (from ops log), excluding feature development | ≤ 2 h/week median | P0 GA + 90 d |
| SM-12 | **P1 feature pull** | Within 30 d of P1 GA: ≥ 50% of WAU have sent a voice message, sticker, or poll vote | ≥ 50% | P1 GA + 30 d |

**Metric interpretation rules.** SM-2 is the north star: if it fails, the product has
failed regardless of other numbers, and the P1 plan is paused for a P0 UX remediation
cycle. SM-4..SM-7/SM-10 are shared with the SLO framework; the PRD target and the SLO
number must never diverge (single-source rule, foundation §7). With n≈30 users,
percentage metrics are reported with raw counts (e.g. "24/30") — no false precision.

---

## 8. Release Phases & Acceptance Criteria

Phase composition is fixed by [00-foundation.md §3](00-foundation.md)
(P0 = 73, P1 = 35, P2 = 30, P3 = 4). Milestone-level planning is owned by
[docs/14-roadmap.md](14-roadmap.md). Each phase gates on: **(a)** all Must features
passing their TCs per [docs/12-test-plan.md](12-test-plan.md), **(b)** the phase's
acceptance criteria below, **(c)** an explicit disposition (ship / slip-to-fast-follow /
defer) recorded for every Should and Could feature.

```mermaid
flowchart LR
    P0["P0 Core Messaging<br/>73 features<br/>Beta 2026-09-30<br/>GA 2026-10-31"]
    P1["P1 Rich Messaging<br/>35 features<br/>GA 2027-02-28"]
    P2["P2 Advanced<br/>30 features<br/>GA 2027-06-30"]
    P3["P3 Roadmap Only<br/>4 features<br/>re-evaluate 2027-H2"]
    P0 -->|"SM-2 north star met"| P1
    P1 -->|"SM-12 pull confirmed"| P2
    P2 -->|"group appetite + Host capacity"| P3
```

### 8.1 P0 — Core Messaging (GA 2026-10-31)

**Theme:** everything the group needs to abandon Telegram for daily text/photo/video
chat. **Exit = "the main group chat moves."**

Acceptance criteria:

1. All 53 P0-Must features pass their TC suites; the 20 P0-Should features each have a
   recorded disposition; zero open Sev-1/Sev-2 defects, ≤ 10 open Sev-3.
2. **Closed beta:** ≥ 15 real users for ≥ 14 consecutive days before GA, generating
   ≥ 5,000 messages including ≥ 500 media messages, with SM-4..SM-7 targets met over
   the beta window.
3. **Sync invariant validated:** scripted chaos test (kill WS, kill API, kill Postgres
   failover-restart, airplane-mode clients) produces zero lost/duplicated/misordered
   messages across 3 consecutive runs (SM-6 invariant; TC coverage in docs/12).
4. **NFR gate:** NFR-1 tracked ≥ 30 days; NFR-2/3/4/6 measured green over the beta;
   NFR-5 proven by one full backup **restore drill** to a scratch host in ≤ 4 h.
5. **Load envelope:** synthetic test at 120 concurrent WS connections (1.2× realistic
   peak), 20 msg/s sustained instance-wide for 30 min with p95s within SLO.
6. **Security gate:** docs/11-security.md P0 checklist signed off — TLS-only, token
   rotation + reuse detection working, rate limits (foundation §6.6) enforced and
   tested, dependency audit clean of known-critical CVEs.
7. **Onboarding proof:** 3 unassisted volunteers (one on a mid-range Android phone)
   complete J1 in < 3 minutes each.
8. PWA installability passes on Chrome (Android/desktop) and Safari (iOS ≥ 16.4); initial
   load p75 < 2.5 s on emulated 4G (NFR-6).

### 8.2 P1 — Rich Messaging (GA 2027-02-28)

**Theme:** the expressive layer that makes Pigeon feel like Telegram rather than a chat
demo: voice notes, stickers, GIFs, emoji picker, polls, folders, archive, Saved
Messages, channels, invite links.

Acceptance criteria:

1. All 6 P1-Must features (F-CHAT-11, F-MSG-17, F-MEDIA-8, F-MEDIA-10, F-MEDIA-13,
   F-GRP-11) pass TCs; Should/Could dispositions recorded (C items may defer to P2
   without renegotiation).
2. Voice message pipeline: record → Opus encode → upload → waveform render round-trip
   works on all four supported browser families ([§9](#9-constraints--assumptions));
   playback with speed control passes on iOS Safari (its audio quirks are the risk).
3. Media processing SLO holds under P1 load: thumbnail/transcode queue p95 wait < 30 s
   during beta; no API-latency regression beyond NFR envelope while ffmpeg workers are
   saturated (validates R7 mitigation).
4. Sticker/custom-emoji storage model (StickerSet/Sticker, foundation §4.2(11)) ships
   with limits enforced (≤ 120 items/set; size caps per foundation §6.5).
5. All P0 SLOs remain green throughout P1 beta — no regression budget.
6. SM-12 instrumentation live at GA (measured at GA + 30 d).

### 8.3 P2 — Advanced (GA 2027-06-30)

**Theme:** calls, stories, bots, moderation, data export — the features that close the
remaining daily-use gap with Telegram.

Acceptance criteria:

1. All 11 P2-Must features pass TCs: F-CALL-1/2/7/8, F-BOT-1/2, F-STORY-1/2,
   F-ADMIN-1/5/6 (the complete P2 Must set from §6).
2. **Call quality gate:** 1:1 calls achieve ≥ 4.0/5 mean opinion score across a
   10-call structured test matrix (desktop↔desktop, desktop↔mobile, mobile↔mobile on
   4G); call setup (accept → media flowing) p95 < 3 s; LiveKit co-residency load test
   shows a 6-participant video call while messaging SLOs stay green on the 8 vCPU host.
3. Ringing works from a closed PWA on Android (push wake-up); iOS limitations measured
   and documented in-product (known-issues page), per R2.
4. Bot API subset validated by building the group's two reference bots (poll-scheduler,
   meme-fetcher) against docs/08 + a bot quickstart guide; webhooks retry per
   foundation §6.6.
5. Stories expire correctly at 24 h including MinIO object cleanup (verified by
   retention test); story views/reactions fan out per docs/09 events.
6. Audit log (F-ADMIN-6) captures the full P2 moderation action set; export (F-SET-7)
   produces a machine-readable archive a second engineer can parse without docs.
7. All P0/P1 SLOs green during P2 beta.

### 8.4 P3 — Parity Extras (roadmap only; re-evaluate 2027-H2)

No build commitment. Deliverables are **documents, not software**: an E2EE secret-chat
design (X3DH + Double Ratchet, per D3) reviewed against docs/11-security.md, and
feasibility notes for live broadcasts (F-CHAN-7), mini-apps (F-BOT-7), and payments
(F-BOT-8). Entry criterion for any P3 build work: SM-2/SM-3 still green, Host capacity
confirmed, and a group vote showing ≥ 10 members actively want the feature.

---

## 9. Constraints & Assumptions

### 9.1 Constraints

| # | Constraint | Consequence |
|---|---|---|
| C1 | Single VPS: 8 vCPU / 16 GB RAM, ~500 GB NVMe + expandable block storage for MinIO; Docker Compose; single region | No horizontal scaling; capacity planning per foundation §1; media transcodes compete with serving (R7) |
| C2 | Team = 2–3 volunteer engineers, ≤ ~15 h/week combined; Host is also lead engineer | MoSCoW slip rules (§6.1) exist because of this; dates in §1 assume this staffing |
| C3 | Budget ≈ €50/month (VPS, domain, backup storage, SMTP relay); zero external services beyond an SMTP relay for F-AUTH-8 emails | No paid push services, CDNs, or SaaS observability; everything self-hosted |
| C4 | Browser support: last-2 stable versions of Chrome/Edge (min 110), Firefox (min 115 ESR), Safari (min 16.4) per 02-srs NFR-30; iOS Web Push requires iOS ≥ 16.4 **and** home-screen install | Older browsers get a graceful "unsupported" page, not degraded chaos; Kim's push experience on iOS depends on install (SM-8, R2) |
| C5 | Best-effort operations: no on-call rota; maintenance window Sundays 03:00–05:00 ICT (announced in-app ≥ 24 h ahead) | 99.5% (NFR-1) is the ceiling this model supports; planned window ≤ 2 h/month fits inside the error budget |
| C6 | All stack choices fixed per foundation §5 | PRD does not revisit technology; rationale lives there |
| C7 | Legal: private, non-commercial instance operated among consenting friends; no GDPR-style DSR tooling beyond F-SET-4 (deletion) and F-SET-7 (export) | Acceptable for the trust model; revisit if membership ever exceeds the friend group |

### 9.2 Assumptions

| # | Assumption | If false |
|---|---|---|
| A1 | All ~30 members are personally known and trusted; abuse is accidental, not adversarial | Moderation tooling (P2 ADMIN) would need promotion to P1 |
| A2 | Members are willing to try switching if P0 parity is real (soft commitments gathered 2026-06) | SM-2 fails → remediation cycle per §7 rules |
| A3 | Peak usage ≈ 100 concurrent WS connections (multi-session included); message volume ≤ ~20k msgs/day instance-wide | Foundation capacity envelope revisited via change request |
| A4 | Group members largely share a region/timezone, making the same-region NFR-2 target representative | Latency SLO re-scoped per region in docs/10 |
| A5 | UI language: English at P0 (see Open Question OQ-1) | i18n framework work injected into P1 |
| A6 | An SMTP relay with adequate deliverability (SPF/DKIM configured) is available for password-reset mail | F-AUTH-8 degrades to Host-mediated manual resets — pressure on SM-11 |
| A7 | Media growth ≈ 15–30 GB/month at P0 usage patterns, manageable within C1 storage through P2 | Storage quota feature needed (OQ-2); block storage expanded |

---

## 10. Risks & Mitigations

Scored Likelihood × Impact, High/Medium/Low. Owner is the accountable persona role.

| ID | Risk | L | I | Mitigation | Owner |
|---|---|---|---|---|---|
| R1 | **Adoption failure**: friends politely try Pigeon, drift back to Telegram | M | H | North-star framing (SM-2) with explicit remediation trigger; migrate the anchor group chat as a single coordinated event, not gradually; J1 funnel < 3 min (gate 8.1-7); P0 scope biased to daily-use parity (73 features) before any novelty; in-app feedback chat monitored weekly | Host + group admins |
| R2 | **iOS PWA push/wake limitations** hurt Kim-persona retention and P2 call ringing | H | M | Require iOS ≥ 16.4 + install (C4) with guided install flow in J1; badge + in-app fallbacks (F-NOTIF-2/6); measure push delivery per platform from beta; document iOS known-issues honestly (gate 8.3-3) | Eng lead |
| R3 | **Data loss** on the single VPS (disk failure, bad migration, operator error) | M | H | NFR-5 nightly backups off-site (Postgres dumps + WAL, MinIO sync); quarterly restore drills (gate 8.1-4); migrations reviewed + reversible; Compose volumes on snapshotted block storage | Host |
| R4 | **Security breach** exposes the group's private life (internet-exposed auth + media) | M | H | docs/11-security.md controls: invite-only registration, rate limits (foundation §6.6), token rotation with reuse detection, TOTP for admins, at-rest encryption, dependency scanning in CI, ≤ 7-day patch SLA for critical CVEs; audit log from P2 | Host |
| R5 | **Bus factor = 1**: Host unavailable (travel, burnout, life) | M | H | Runbook-complete ops (docs/13); second trained admin with credentials in a shared vault by P0 GA; infra fully reproducible from the repo (Compose + CI) | Host |
| R6 | **Storage exhaustion** from 2 GiB file allowance and media accumulation | M | M | Disk alerts at 70/85/95%; MinIO lifecycle rules for derived variants; A7 monitoring from beta; per-user quota proposal (OQ-2) if trend exceeds forecast | Host |
| R7 | **Transcode load starves the API** on shared 8 vCPU (ffmpeg spikes) | M | M | BullMQ worker concurrency caps; ffmpeg containers CPU-limited via Compose (`cpus:` quota); queue-depth + API-latency correlation dashboards; gate 8.2-3 validates before P1 GA | Eng lead |
| R8 | **Parity treadmill / scope creep**: "Telegram just added X" erodes focus | H | M | Scope is exactly the 142 F-IDs; anything new requires a foundation change request (§00 rules); MoSCoW cut lines pre-agreed (§6.1); P3 is explicitly roadmap-only | Host (product) |
| R9 | **Schedule slip** from volunteer capacity (C2) | H | M | Must-set kept minimal per phase (53/6/11); Should→fast-follow and Could→next-phase rules absorb slip without crisis re-planning; dates re-baselined at each phase gate, communicated in-app | Host |
| R10 | **LiveKit resource contention** degrades messaging during group calls (P2) | M | M | LiveKit CPU/memory-capped in Compose; group video ≤ 30 (F-CALL-4); co-residency load test is a hard P2 gate (8.3-2); fallback: cap concurrent rooms at 2 | Eng lead |
| R11 | **Email deliverability** failures block registration recovery (F-AUTH-8) | L | M | Reputable SMTP relay + SPF/DKIM (A6); reset-mail delivery monitored; Host manual-reset runbook as fallback | Host |
| R12 | **Sync-correctness defect** (lost/duplicated/misordered messages) destroys trust faster than any outage | L | H | seq-based design per foundation §4.2(2); chaos-test gate 8.1-3; `client_msg_id` idempotency; SM-6 tracks incidents at zero tolerance; any occurrence is Sev-1 with public post-mortem to the group | Eng lead |

---

## 11. Out of Scope

Binding exclusions. Items marked (Dn) restate foundation §2 deviations; the rest are
PRD-level product exclusions. "P3" items are roadmap-documented but **not** in any
committed release.

| # | Out of scope | Note |
|---|---|---|
| O1 | MTProto or any Telegram wire compatibility (D1) | Official Telegram clients can never connect to Pigeon |
| O2 | SMS/phone-number auth (D2) | Username/email + invite + optional TOTP only |
| O3 | E2EE secret chats before P3 (D3) | Design roadmap only; server is trusted by definition |
| O4 | Premium, payments, ads, crypto (D4) | F-BOT-8 payments = P3 roadmap note only |
| O5 | Multi-region, HA clustering, horizontal scaling (D5) | Single VPS is a design constant |
| O6 | Groups > 200 members (D6) | Hard API-enforced cap |
| O7 | Native iOS/Android/desktop apps (D7) | PWA only |
| O8 | Telegram Bot API wire compatibility (D8) | Pigeon-native subset |
| O9 | Telegram sticker/GIF catalogs (D9) | Instance-hosted uploads only |
| O10 | "Delivered" message state (D10) | sent → read only |
| O11 | Dedicated search infrastructure (D11) | Postgres FTS only |
| O12 | Federation (Matrix-style), multi-instance, or multi-tenant operation | One instance, one community |
| O13 | Public/open registration, discoverability, SEO, landing pages | Invite-only by trust model |
| O14 | Importing Telegram chat history | Not in the 142-feature inventory; see OQ-4 |
| O15 | Third-party analytics, tracking, or telemetry SaaS | First-party metrics only (G4, §7) |
| O16 | Content-scanning/AI moderation | Human moderation (ADMIN module) suffices at 30 users |
| O17 | Live broadcasts, mini-apps (P3: F-CHAN-7, F-BOT-7) | Roadmap documents only |
| O18 | Compliance regimes (GDPR DPO processes, COPPA, accessibility certification) | Best-effort a11y; private non-commercial instance (C7). WCAG-informed but uncertified |
| O19 | Hashtag entities & hashtag search | `#tags` render as plain text; the entity set (F-MSG-2, `MessageEntity` in api/openapi.yaml) deliberately omits `hashtag`. Revisit via the roadmap parking lot if demand appears. |
| O20 | Forum groups / Topics (Telegram forum mode) | Per-message threads (F-MSG-21) cover topic-style organization at ≤ 200 members; dedicated forum mode is not planned. |
| O21 | Live location sharing | Only static points ship (F-MSG-22, P2); continuous live-location broadcast is excluded — high battery/privacy cost, no friend-group demand. |
| O22 | Chat wallpapers / per-chat themes | Global dark/light theme only (F-SET-1); a custom theme editor is parked as roadmap PL-9; per-chat backgrounds are not planned. |
| O23 | Invite-link join approval / join requests | All chat invite links (F-GRP-3, F-GRP-12) join immediately on use; approval queues add no value on a ~30-person trusted instance. |

---

## 12. Open Questions

Per foundation rules, concerns about the source of truth are recorded here, not acted on.

| ID | Question | Impact | Proposed resolution path |
|---|---|---|---|
| OQ-1 | **UI language / i18n.** Foundation is silent on localization; the group is bilingual (English/Vietnamese). English-only assumed for P0 (A5). Do we need an i18n framework before strings proliferate? | Retrofit cost grows every sprint | Decide before P0 beta; if yes, wrap strings from day 1 even with only an `en` locale |
| OQ-2 | **Per-user storage quota.** Foundation §6.5 caps single files (2 GiB) but sets no per-user or per-chat aggregate quota; R6 exposure | Storage exhaustion path | Change request against foundation §6.5 proposing e.g. 20 GB/user soft quota with F-SET-6 surfacing usage; decide by P0 GA |
| OQ-3 | **Deviation D10 (no "delivered" state).** Users trained on Telegram's double-check may read single-state receipts as "not delivered" and distrust the app during R1's critical window | Perception risk to SM-2 | Keep D10 for P0; add an explicit beta survey question; revisit as a foundation change request only if it measurably confuses users |
| OQ-4 | **Telegram history import.** Not in the feature inventory (O14), but "our 10 years of chat history stays in Telegram" weakens the ownership pitch (G3) | Adoption/ownership narrative | Investigate feasibility of importing Telegram Desktop JSON export as a P2/P3 change request; decide after SM-2 checkpoint |
| OQ-5 | **F-SET-4 grace period length** unspecified in foundation | Small; blocks 02-srs/04-fsd detail | Propose 7 days revocable, then hard purge per foundation §4.2(12); confirm in docs/02-srs.md |
| OQ-6 | **P0 group join links (F-GRP-3) vs. P1 managed links (F-GRP-12).** Assumed P0 = one default, non-expiring, revocable link per group; named/expiring/limited links arrive P1 | Blocks 04-fsd/08-api detail | Confirm assumption in docs/04-fsd.md; no foundation change needed |
| OQ-7 | **Saved Messages timing.** Chat type `saved` exists in the P0 domain model but F-CHAT-11 is P1. Assumed: `saved` chat is lazily created on first use, feature surfaced in UI only from P1 | Minor schema/UX sequencing | Confirm in docs/06-tsd.md / docs/07-erd.md |
| OQ-8 | **Email as a hard registration requirement** (F-AUTH-1) slightly conflicts with the privacy posture (some members may not want email linkage), yet F-AUTH-8 depends on it | Privacy vs. recoverability trade | Keep required for P0 (recoverability wins, SM-11); revisit optional-email + recovery-codes-only as a P1 change request |
| OQ-9 | **Maintenance-window accounting vs. NFR-1.** Whether announced maintenance (C5) counts against the 99.5% budget is not stated in foundation §7 | SLO bookkeeping | To be settled in docs/10-sla-slo.md; PRD assumes planned windows count against the budget (conservative) |

---

## 13. Document Cross-References

| Need | Document |
|---|---|
| Canonical scope, F-IDs, limits, SLOs, glossary | [docs/00-foundation.md](00-foundation.md) |
| Formal FR/NFR statements derived from these features | [docs/02-srs.md](02-srs.md) |
| Use case catalogue (UC-n) realizing these journeys | [docs/03-use-cases.md](03-use-cases.md) |
| Screen-level behavior of every feature | [docs/04-fsd.md](04-fsd.md) |
| Architecture delivering the NFRs | [docs/05-hld.md](05-hld.md) · [docs/06-tsd.md](06-tsd.md) |
| Data model | [docs/07-erd.md](07-erd.md) |
| API contracts | [docs/08-api-rest.md](08-api-rest.md) · [docs/09-api-realtime.md](09-api-realtime.md) · [api/openapi.yaml](../api/openapi.yaml) |
| Error budgets & measurement for SM-4..SM-7/SM-10 | [docs/10-sla-slo.md](10-sla-slo.md) |
| Security controls behind G4/R4 | [docs/11-security.md](11-security.md) |
| TC suites and traceability matrix behind §8 gates | [docs/12-test-plan.md](12-test-plan.md) |
| Ops runbooks behind SM-11/R3/R5 | [docs/13-deployment-ops.md](13-deployment-ops.md) |
| Milestone detail for §8 dates | [docs/14-roadmap.md](14-roadmap.md) |

---

*End of PRD v0.1. Changes to feature scope or phase assignments require a change request
against docs/00-foundation.md first; this document then re-prioritizes.*
