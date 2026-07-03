# Test Plan

| Field   | Value  |
|---------|--------|
| Version | 0.1    |
| Status  | Draft  |
| Date    | 2026-07-03 |
| Product | Pigeon |

Verification and validation plan for Pigeon. It defines the test strategy, levels,
environments, data, phase gates, defect policy, and the full traceability matrix
`F-ID → FR → UC → TC` mandated by [docs/00-foundation.md](00-foundation.md) §6.4.
Requirements under test come from [docs/02-srs.md](02-srs.md) (FR-`<MOD>`-`<n>`,
NFR-1…37), user journeys from [docs/03-use-cases.md](03-use-cases.md) (UC-1…30),
SLO pass criteria from [docs/10-sla-slo.md](10-sla-slo.md), API schemas from
[api/openapi.yaml](../api/openapi.yaml) and [docs/09-api-realtime.md](09-api-realtime.md).

## Table of Contents

1. [Quality Goals & Test Strategy](#1-quality-goals--test-strategy)
2. [Test Levels](#2-test-levels)
3. [Test Environments](#3-test-environments)
4. [Test Data Management](#4-test-data-management)
5. [CI Integration & Suite Scheduling](#5-ci-integration--suite-scheduling)
6. [Entry & Exit Criteria (Phase Gates)](#6-entry--exit-criteria-phase-gates)
7. [Traceability Matrix](#7-traceability-matrix)
8. [Defect Management](#8-defect-management)
9. [Regression & Release Checklist](#9-regression--release-checklist)
10. [Non-Goals](#10-non-goals)
11. [Open Questions](#11-open-questions)

---

## 1. Quality Goals & Test Strategy

### 1.1 Quality goals

| # | Goal | Bound to | Gate |
|---|---|---|---|
| Q1 | **No acked message is ever lost or duplicated.** Durability, `seq` integrity, idempotency, and gap recovery are the product's core promise. | NFR-17, FR-MSG-1/2/5 | Every release |
| Q2 | **Authorization is airtight.** Every REST route and WS event is membership-checked server-side; zero IDOR. | NFR-22, FR-GRP-8 | Every release |
| Q3 | **Realtime feels instant at our scale.** Send→render p95 < 500 ms; reconnect+gap recovery p95 < 5 s at 100 concurrent WS connections. | NFR-2, NFR-3, NFR-13 | Phase gates |
| Q4 | **The SRS is the contract.** Every P0 FR (87 of them) has ≥ 1 passing named test case before P0 ships. | §7 matrix | P0 gate (G1) |
| Q5 | **Regressions are cheap to catch.** Full pyramid runs per merge in < 15 min; flaky tests are quarantined, not tolerated. | NFR-33 | Every merge |

### 1.2 Test pyramid & targets

```mermaid
flowchart TB
    L5["E2E UI — Playwright, multi-context<br/>~40 scenarios (12 tagged smoke)"]
    L4["Realtime protocol + load — socket.io-client harness, k6<br/>~25 protocol scenarios + 6 load profiles"]
    L3["API contract — Schemathesis vs api/openapi.yaml<br/>100% of documented operations fuzzed"]
    L2["Integration — Vitest + Testcontainers (Postgres 16, Redis 7, MinIO)<br/>~250 tests, every active NestJS module"]
    L1["Unit — Vitest (server + web + packages)<br/>~600 tests, ≥80% line+branch on domain logic"]
    L5 --> L4 --> L3 --> L2 --> L1
```

| Level | Runner | Target volume (P0 exit) | Coverage gate | Runs |
|---|---|---|---|---|
| Unit | Vitest 2 (v8 coverage) | ~600 tests | ≥ 80% line+branch on domain/service layer (`apps/server/src/modules/**/*.service.ts`, `packages/shared-types`); ≥ 70% server overall (NFR-33 floor); ≥ 80% on AUTH, MSG, CHAT modules (NFR-33) | Every push, < 3 min |
| Integration | Vitest + Testcontainers + supertest | ~250 tests | Every P0 module (AUTH, USER, CHAT, MSG, MEDIA, GRP, NOTIF, SRCH, SET) has a suite; all §6.5/§6.6 limits boundary-tested | Every PR, < 8 min |
| Contract | Schemathesis 3.x | 100% of `api/openapi.yaml` operations; ~2,000 generated cases | 0 schema-conformance failures | Every PR (changed paths) + nightly full |
| E2E | Playwright 1.x | ~40 scenarios | Every P0 F-ID exercised in ≥ 1 happy path (NFR-33) | Smoke per PR; full nightly; 4-engine weekly |
| Realtime | Node 22 + socket.io-client 4 harness | ~25 scenarios | Ordering, reconnect, idempotency, presence, fan-out invariants | Every PR |
| Load/perf | k6 (OSS) + Grafana verification | 6 profiles (L1–L6, §2.6) | Thresholds = docs/10 numbers verbatim | Phase gates + monthly |
| Security | Integration-level suites SEC-A…E + scanners | ~45 checks | 0 high findings | Every PR (suites); nightly (scanners) |
| Accessibility | @axe-core/playwright + manual SR pass | 8 screens × 2 themes | 0 serious/critical violations (NFR-29) | Nightly + release |

A **TC** (test case, §7) is an acceptance-level case realized by one or more automated
test functions; test titles embed their TC ID (e.g. `it("TC-MSG-2: retry with same
client_msg_id returns original")`) so coverage is grep-verifiable in CI.

### 1.3 Risk-based focus

Highest-risk areas get disproportionate depth (order = test budget priority):

| Risk | Why | Concentrated suites |
|---|---|---|
| `seq` assignment & sync | Single ordering key for everything (foundation §4.2.2); a race here corrupts every client | TC-MSG-2/3/5/6/22/23/24 |
| AuthN/session lifecycle | Token rotation, reuse detection, multi-session revocation are stateful and adversarial | TC-AUTH-4/11/12/15/16/19 |
| Object-level authz | 20+ chat-scoped resources; membership must gate all of them | TC-GRP-8, TC-AUTH-19, TC-MEDIA-10/11, TC-SRCH-4 |
| Media pipeline | Chunked resumable uploads + async workers + presigned URLs = most moving parts | TC-MEDIA-1…12 |
| Notification suppression | 5-rule matrix (FR-NOTIF-8) decided partly server-, partly client-side | TC-NOTIF-1/6/9 |
| Fan-out under load | 30 msg/s bursts × 25 members ≈ 750 WS emits/s on one node | L1–L4 (§2.6) |

---

## 2. Test Levels

### 2.1 Unit tests

- **Runner**: Vitest 2 across the whole pnpm monorepo (server via SWC transform, web via
  jsdom, `packages/*` in node env). One runner keeps config, mocking, and coverage
  uniform; NestJS's default Jest is deliberately not used (see Open Question OQ-1).
- **Scope**: pure domain logic — permission resolution (owner/admin/member × 10 flags),
  entity-range validation (nesting, no partial overlap, UTF-16 offsets), unread math,
  TOTP verification (30 s step, ±1 window, replay), rate-limit window math, cursor
  encoding, Dexie cache reducers, Zustand store logic, `LIMITS` boundary functions.
- **Rules**: no network, no real timers (`vi.useFakeTimers`), repositories mocked;
  colocated `*.spec.ts`. Every canonical limit in foundation §6.5 has a boundary pair
  (value, value+1) in `packages/shared-types` tests.
- **Gates** (CI-enforced via `vitest --coverage` thresholds): per §1.2 table. Coverage
  is measured on statements+branches; test files and generated code excluded.

### 2.2 Integration tests

- **Stack**: Vitest + **Testcontainers** starting real `postgres:16`, `redis:7`,
  `minio/minio`, and `axllent/mailpit` (SMTP capture) per worker; the NestJS app is
  booted via `Test.createTestingModule` with the real `DbModule`/`RedisModule`/
  `StorageModule` (doc 06 §3.1) and exercised over HTTP with supertest. Media workers
  run in-process (BullMQ against the containerized Redis).
- **Isolation**: migrations run once into a template database; each suite clones it
  (`CREATE DATABASE ... TEMPLATE`); tables truncated between tests. Redis `FLUSHDB`
  per suite; MinIO bucket per suite.
- **Mandatory concurrency cases** (run with `Promise.all`, 50–100 parallel calls):
  seq assignment (TC-MSG-3), 1-use invite redemption (TC-AUTH-4), idempotent private
  chat creation (TC-CHAT-2), invite-link use-count (TC-GRP-3).
- **Clock control**: `pg_sleep`-free; time-dependent FRs (mute expiry, edit window,
  deletion grace, token TTLs) use an injectable `Clock` provider advanced in-test.
- **Scope rule**: every active NestJS domain module ships an integration suite in the
  same PR that creates the module; CI fails if a module directory lacks one.

### 2.3 API contract tests

- **Tool**: **Schemathesis** run against the CI ephemeral stack:
  `st run api/openapi.yaml --base-url http://localhost:8080/api/v1 --checks all
  --hypothesis-max-examples 20 --exclude-tag binary-upload`.
- **Auth hook**: a fixture user's access JWT (and `pigeon_rt` cookie for `/auth`
  paths) injected via a Schemathesis auth plugin; a second unprivileged token is used
  to spot-check 403 responses conform to the problem+json schema.
- **Checks**: status code conformance, response schema conformance (every 2xx/4xx body
  validates against the spec), `application/problem+json` shape on all errors (RFC 9457
  fields + `code` from the canonical constant list, foundation §6.2), negative fuzz
  (wrong types, unknown fields, oversize strings → `VALIDATION_FAILED`, never 5xx).
- **Exclusions**: raw-binary chunk `PUT`s of the media upload flow (tagged
  `binary-upload` in the spec; covered by TC-MEDIA-6) and WS (covered by §2.5).
- **Drift guard**: doc 06's `openapi-typescript` cross-check plus this suite means the
  spec, the zod DTOs, and the running server cannot silently diverge. Any contract
  failure is a release blocker (it breaks `packages/api-client` consumers).

### 2.4 E2E tests (Playwright)

- **Setup**: Playwright against the full Compose stack (Caddy included, self-signed
  TLS, since service worker + push need a secure context). Projects: `chromium`,
  `firefox`, `webkit`, plus mobile emulation profiles (Pixel 7, iPhone 14) for the
  smoke tag. Auth via API-seeded `storageState` per fixture user — no UI login except
  in AUTH tests.
- **Multi-context is mandatory for realtime assertions.** Every test asserting typing
  indicators, presence, read receipts, draft sync, badge zeroing, or message fan-out
  runs 2–3 isolated browser contexts (fixtures `asAlice`, `asBob`, `asCarol`) against
  the same stack and asserts cross-context effects with budgets (`expect.poll`,
  timeout = the FR's stated bound, e.g. ≤ 2 s for edits/reactions):

```mermaid
sequenceDiagram
    participant A as ctx A (alice)
    participant S as Pigeon stack
    participant B as ctx B (bob)
    participant C as ctx C (carol)
    A->>S: focus composer, type (WS chat.typing)
    S-->>B: chat.typing {user_id: alice, is_typing: true}
    S-->>C: chat.typing
    Note over B,C: assert "alice is typing…" visible ≤ 2 s
    A->>S: POST /chats/{id}/messages {client_msg_id}
    S-->>B: message.new (seq = n)
    S-->>C: message.new (seq = n)
    Note over B,C: assert exactly one bubble for seq n
    B->>S: open chat → chat.read {last_read_seq: n}
    S-->>A: chat.read {user_id: bob, last_read_seq: n}
    Note over A: assert own message flips sent → read
```

- **Offline/PWA**: `context.setOffline(true)` scenarios for FR-SET-2/NFR-31 (shell
  loads, cached history readable, composer text survives, reconnect triggers gap
  recovery).
- **Scale**: ~40 scenarios; 12 tagged `@smoke` (login, send/receive text, media send,
  group create/add/kick, reply/edit/delete, reactions, search, mute+push, reconnect,
  offline shell, session revoke) run per PR on chromium; full suite nightly; all four
  engines weekly and at every phase gate (NFR-30).

### 2.5 Realtime protocol tests

Node 22 + `socket.io-client` 4 harness (`apps/server/test/realtime/`), driven by
Vitest against the CI stack. Helpers: `connectAs(user, {token})`,
`collect(event, n, timeoutMs)`, REST driver, and a server-side kill switch
(test-only endpoint enabled by `PIGEON_TEST_HOOKS=1`, never built into prod images)
to force-drop sockets. Invariants under test (TC IDs in §7.2.4):

| Concern | Assertion |
|---|---|
| Ordering | 3 concurrent senders × 50 messages: every client observes strictly increasing `seq` per chat; render order = `seq` order, never arrival order |
| Gap recovery | Drop socket, inject 50 messages via REST, reconnect: `sync.state` reports correct `last_seq`/`unread_count`; backfill via `after_seq` yields all 50, ordered, zero duplicates; total wall time p95 < 5 s over 20 iterations (NFR-3) |
| Idempotency | Re-`POST` with same `client_msg_id`: same message id/seq returned; no second `message.new` |
| Dedupe (at-least-once) | Server re-emit of an already-delivered `(chat_id, seq)` (forced via test hook) is not double-rendered by `api-client`'s dedupe layer (NFR-17) |
| Ack-after-commit | `SIGKILL` the api container between commit and ack (test hook latch): on restart the message exists exactly once; unacked sends are retried by the client with the same `client_msg_id` |
| Presence | 2 sockets, close 1 → still online; close 2nd → offline within one 30 s throttle window; blocked users receive no `user.presence_changed` |
| Session revocation | `session.revoked` disconnects target socket ≤ 5 s; its token is rejected on reconnect (`SESSION_REVOKED`) |
| Typing | > 1 event per 4 s per chat silently dropped server-side; indicator expiry 6 s; no self-echo |

### 2.6 Load & performance tests (k6)

- **Tool**: k6 OSS with a ~60-line engine.io v4 shim over k6's `ws` module (handshake
  `GET /ws/?EIO=4&transport=websocket`, reply `40`, answer ping `2` with `3`, parse
  `42["event",{...}]` frames). Custom `Trend` metric `pigeon_msg_e2e_ms` = REST send
  timestamp → `message.new` receipt on a recipient VU. Server-side metrics
  (`pigeon_fanout_delay_seconds`, route latencies, 5xx ratio) are pulled from
  Prometheus after each run and asserted by the wrapper script — thresholds below are
  copied from [docs/10-sla-slo.md](10-sla-slo.md) §5/§5.1 and SRS NFRs, never invented here.
- **Where**: perf-clone environment only (§3). Load generator runs on a separate
  same-region host so NFR-2 comparisons are honest. Never against production.

| ID | Profile | Shape | Pass thresholds (all must hold) |
|---|---|---|---|
| L1 | Steady state (NFR-13 base) | 100 WS conns (30 users, ≤ 4 sessions each), 10 msg/s aggregate into "The Nest" (25 members) + 12 private chats, 30 min | `pigeon_msg_e2e_ms` p95 < 400 ms (SLI-2 probe leg); `POST …/messages` p95 < 250 ms server-side; GET p95 < 200 ms, writes p95 < 400 ms (NFR-7); fan-out p95 < 200 ms (NFR-8); 5xx < 0.5% (NFR-16); WS connect success ≥ 99.5% (SLI-3); per-recipient received count = sent count (zero loss) |
| L2 | Burst (NFR-13 burst clause) | L1 + five 1-min bursts at 30 msg/s into the 25-member group (~750 emits/s) | L1 thresholds during and after bursts; BullMQ backlog drains to < 100 jobs ≤ 60 s after each burst (doc 10 guardrail) |
| L3 | 2× envelope (NFR-13 verification) | 200 WS conns, 20 msg/s aggregate, 15 min | Same thresholds as L1 |
| L4 | Big-room ratio (NFR-15) | Alternating sends into a 200-member chat and a 2-member chat, 10 min | p95 e2e latency(200-member) ≤ 2 × p95(2-member) |
| L5 | Media concurrency (NFR-4/SLI-5, NFR-11) | 10 VUs uploading 25 MiB files in 8 MiB chunks (≤ 4 parallel chunks, ≤ 3 files/client) for 20 min, L1 running in background | Upload session success ≥ 99%; photo variants + blurhash ready ≤ 5 s p95; L1 thresholds still hold |
| L6 | Search at corpus (NFR-10) | S3 corpus (10 M messages, §4); 30 queries/min mixed in-chat/global, 10 min | FTS p95 < 1 s; search success ≥ 99% (SLI-8) |

Cadence: L1–L4 at every phase gate and monthly; L5 at P0 gate and after any media
pipeline change; L6 before the P1 gate (global search ships in P1) and quarterly.
Reconnect-storm timing (NFR-3 under load: kill all sockets mid-L1, measure recovery)
is asserted by the realtime harness running alongside L1 (TC-MSG-27).

### 2.7 Security tests

Threat model and design are owned by [docs/11-security.md](11-security.md); this plan
verifies outcomes. Five suites, all automated at integration level unless noted:

| Suite | Cases | Key assertions |
|---|---|---|
| SEC-A auth bypass (TC-AUTH-19) | 9 | Missing/expired/garbage token → 401; tampered signature → 401; `alg:none` and unknown `kid` rejected; token of a revoked session → `SESSION_REVOKED`; rotated refresh token replay kills session line (FR-AUTH-10); `pigeon_rt` cookie is httpOnly + `SameSite=Strict` + path-scoped `/api/v1/auth`; WS handshake with each bad-token class refused |
| SEC-B object-level authz (TC-GRP-8) | route matrix | Generated sweep: every chat-scoped route (messages, members, invite-links, media presign, read markers, pins, drafts, search) × actor ∈ {non-member, kicked member, blocked user, member, admin, owner} asserts exactly the doc 08 status (`CHAT_ACCESS_DENIED`/`FORBIDDEN`/2xx); CI fails if a new route is not declared in the matrix (deny-by-default, NFR-22) |
| SEC-C upload hardening (TC-MEDIA-11) | 8 | Declared-vs-sniffed MIME mismatch rejected (`UNSUPPORTED_MEDIA_TYPE`); SVG never accepted as photo; polyglot GIF/JS stored but served with `Content-Disposition: attachment` + `nosniff`; decompression bomb (64,000×64,000 px PNG) rejected by sharp pixel cap without OOM; path-traversal filename (`../../x`) sanitized in metadata and object key (keys are UUIDs, NFR-24); 2 GiB + 1 → `FILE_TOO_LARGE`; EXIF (incl. GPS) stripped by photo re-encode; upload session of user A unusable by user B |
| SEC-D rate limits (TC-ADMIN-4 + per-module TCs) | 12 | Every foundation §6.6 limit triggered once, parameterized from the shared `LIMITS` consts: asserts `429` + `Retry-After` + `RATE_LIMITED`, and recovery after the window (NFR-23) |
| SEC-E SSRF — link preview fetcher (TC-MSG-19) | 7 | `http://10.0.0.1/x`, `127.0.0.1`, `169.254.169.254`, `[::1]`, internal Docker DNS names, DNS-rebinding hostname, and 302-redirect-to-private all blocked; 5 s timeout and 5 MiB cap enforced (FR-MSG-16) |

Scanners (nightly, gate on critical severity): `pnpm audit`, Trivy on built images,
gitleaks on the repo (TC-ADMIN-6). External penetration testing is a non-goal (§10).

### 2.8 Accessibility tests

- **Automated**: `@axe-core/playwright` scans on 8 key screens — login/2FA, chat list,
  conversation (with media, replies, reactions), group info/member list, settings,
  media viewer, search results, new-group flow — in **both themes** (light and dark
  contrast differ). Gate: **0 serious/critical violations** (NFR-29).
- **Keyboard**: keyboard-only completion of login (TC-AUTH-20) and of the core message
  loop — navigate chats, send, reply, react — with visible focus (TC-MSG-29, NFR-28).
- **Manual per release**: NVDA (Firefox/Windows) + VoiceOver (Safari/macOS) pass of
  the smoke journey; verify incoming messages announce via `aria-live=polite` and
  `prefers-reduced-motion` disables animations. Checklist stored with release notes.

### 2.9 Compatibility matrix

Per NFR-30. "Full" = complete E2E suite; "Smoke" = the 12 `@smoke` scenarios.

| Target | Versions | Automated coverage | Cadence | Known caveats verified |
|---|---|---|---|---|
| Chrome desktop | latest 2 (min 110) | Full (chromium) | Per PR (smoke) / nightly (full) | — |
| Edge desktop | latest 2 (min 110) | Smoke (branded channel) | Weekly | Shares chromium engine; install prompt differs |
| Firefox desktop | latest 2 + ESR 115 floor | Full | Weekly + gates | No Badging API → silent degrade (FR-NOTIF-7) |
| Safari desktop | latest 2 (min 16.4) | Full (webkit) | Weekly + gates | — |
| iOS Safari / installed PWA | ≥ 16.4 | Smoke (webkit + iPhone 14 profile); manual on 1 real device | Weekly emulated; manual per release | Push only when installed (A6); no Badging API |
| Android Chrome | latest | Smoke (Pixel 7 profile); manual on 1 real device | Weekly emulated; manual per release | — |

Real-device manual pass (1 iPhone, 1 Android) covers: PWA install, push permission +
receipt, mic/camera capture for media send, and 360 px layout (NFR-27).

---

## 3. Test Environments

| Env | Where / how | Data | Used for | Lifecycle |
|---|---|---|---|---|
| **local** | Developer machine, `docker compose -f compose.test.yml up` (postgres 16, redis 7, minio, mailpit) + Vite dev server | Seed S1 (§4) | Unit, integration, E2E smoke, harness debugging | Ephemeral per run |
| **ci-ephemeral** | GitHub Actions: Testcontainers per job (unit/int), full Compose stack incl. Caddy for contract/E2E/realtime | S1; S2 for pagination/search suites | Everything in §2.1–2.5, 2.7 suites, 2.8 automated | Created and destroyed per workflow run |
| **staging** | Same VPS as prod, second Compose project `pigeon-staging` (`staging.pigeon.example`), resource-capped 2 vCPU / 4 GiB | S1 + S2, reseeded weekly | Cross-browser weekly runs, manual/exploratory, push testing with real browser push services, alert drill (TC-ADMIN-8) | Persistent |
| **perf-clone** | On-demand hourly VPS, identical 8 vCPU / 16 GiB spec, provisioned by the docs/13 playbook; separate same-region load-generator host | S1 + S2; S3 for L6 | Load profiles L1–L6, restore drill (TC-ADMIN-1), deploy-interruption drill (TC-ADMIN-2) | Created for gate/monthly runs, destroyed after |

Rules: production is never load-tested and never used for test accounts beyond the
synthetic `pigeon-probe` monitors defined in docs/10 §3.2. No production data is ever
copied to any lower environment — friends' real messages are personal data; production
debugging relies on metrics and content-free logs (NFR-36).

---

## 4. Test Data Management

All fixtures live in `packages/test-fixtures` with two CLIs: `pnpm seed` and
`pnpm datagen`. Everything is deterministic (seeded PRNG, default seed `42`) so
failures reproduce exactly; UUIDv7 keys are generated from a fixed epoch base plus a
counter, keeping time-ordering realistic.

### 4.1 Seed profile S1 — "friends" (baseline, all envs)

| Fixture | Contents |
|---|---|
| Users | 30: `alice`…`u30`, password `pigeon-test-Correct-Horse-9` (passes denylist); `ada` is instance admin; `tessa` + `tomas` have TOTP enabled (fixed secret `JBSWY3DPEHPK3PXP`); `zoe` is soft-deleted ("Deleted Account" rendering) |
| Sessions | `alice` and `bob` pre-provisioned with 3 sessions each (multi-session tests) |
| Contacts / blocks | Each user 8–15 contacts; `mallory → alice` blocked pair |
| Chats | 12 private chats (~40 messages each); group **"The Nest"** — 25 members, owner `alice`, 2 admins with differing flag sets, 500 messages incl. replies, edits, tombstones, service messages, 1 pinned; group "Ski Trip" — 8 members; 1 chat with slow mode preset (P1) |
| Invites | 1 valid (10 uses), 1 expired, 1 exhausted, 1 revoked |
| Media | 25 attachments referencing the media fixture files below |
| Drafts, reactions, read markers | Mixed states so `sync.state` assertions are non-trivial |

### 4.2 Generator S2 — 100k history

`pnpm datagen --messages 100000`: Zipfian distribution over 20 chats (hot-chat skew),
8% media messages (referencing pooled attachments), 5% replies, 3% edited, 2%
delete-for-everyone tombstones, 10% of messages carry reactions, text drawn from a
wordlist so FTS queries have known hit counts. Inserted via `COPY` (< 2 min), then
`chats.last_seq` reconciled and FTS index built. Used by pagination (TC-MSG-7),
search (TC-SRCH-1/4), gallery, and infinite-scroll tests.

### 4.3 Generator S3 — perf corpus

`pnpm datagen --profile perf`: 200 users, 500 chats, **10 M messages**, ~750 GiB media
simulated by metadata rows + 50 GiB real objects (NFR-14 envelope). Build ~40 min on
the perf clone; used only for L6/NFR-10 and capacity spot checks.

### 4.4 Media fixture files

`fixtures/media/`: 1×1 px PNG; 4,000×3,000 JPEG (compression path, EXIF+GPS present);
2,560 px-edge WebP (boundary); 10 s 1080p MP4 (H.264) and 10 s `.mov` (transcode
path); corrupt JPEG; SVG with `<script>`; GIF/JS polyglot; 64,000×64,000 decompression
bomb PNG; 20 MiB PDF; sparse 2 GiB file + `2GiB+1` file (boundary, created on the fly).

---

## 5. CI Integration & Suite Scheduling

```mermaid
flowchart LR
    PR[PR push] --> A[lint + typecheck + unit<br/>~3 min]
    A --> B[integration + realtime<br/>Testcontainers, ~8 min]
    B --> C[contract changed-paths +<br/>E2E smoke chromium, ~6 min]
    C --> M{merge to main}
    M --> N[nightly: full E2E, full contract,<br/>axe, scanners]
    N --> W[weekly: 4-engine E2E,<br/>mobile profiles]
    W --> G[gate/monthly: L1–L6 on perf-clone,<br/>drills TC-ADMIN-1/2/8]
```

| Trigger | Suites | Budget | Blocking |
|---|---|---|---|
| Every PR | lint, typecheck, unit, integration, realtime, contract (changed paths), E2E `@smoke` | < 15 min | Yes |
| Nightly on `main` | Full E2E (chromium), full contract, axe scans, `pnpm audit`/Trivy/gitleaks | < 60 min | Red `main` blocks releases |
| Weekly | 4-engine E2E, mobile emulation smoke | — | Blocks weekly release train |
| Phase gate / monthly | L1–L6, restore drill, deploy drill, manual a11y + real-device pass | half a day | Gate criteria §6 |

---

## 6. Entry & Exit Criteria (Phase Gates)

Gate `G<n>` closes phase `P<n>`. Gate results are recorded in `docs/gates/G<n>.md`
with links to CI runs and Grafana snapshots.

| Gate | Entry criteria | Exit criteria |
|---|---|---|
| **G0 — feature merge** (continuous) | Feature branch green on PR suites | New FRs carry TCs in the same PR (matrix §7 updated); coverage gates hold; no new quarantined tests |
| **G1 — P0 exit / GA** | All 73 P0 features code-complete; staging running the release candidate ≥ 1 week with the friend group dogfooding | **All 87 P0 FRs have passing TCs** (100% of Crit and High priority TCs pass; ≥ 95% of Med with written waivers); **0 open Sev1/Sev2 defects**; full contract suite green; E2E green on all 4 engines; L1–L5 pass on perf clone; SEC-A…E zero high findings; axe 0 serious/critical on both themes; restore drill (TC-ADMIN-1) executed ≤ 30 days prior proving RPO 24 h / RTO 4 h; flake quarantine list empty |
| **G2 — P1 exit** | All P1 FRs (Should) code-complete | G1 conditions re-verified via regression; all P1 FR TCs pass; L6 (search at 10 M corpus) passes; channel + thread fan-out covered by extended realtime suite; 0 open Sev1/Sev2 |
| **G3 — P2 exit** | LiveKit deployed to staging; bot API live | G2 regression; CALL/BOT/STORY/ADMIN TC suites (authored at P2 start, following §7 conventions) pass; call-path load profile added (LiveKit room join p95, defined in the P2 revision of this doc); 0 open Sev1/Sev2 |

Rollback trigger at any gate: a Sev1 found post-gate reopens the gate and blocks
further releases until re-passed.

---

## 7. Traceability Matrix

### 7.1 Method

Chain per foundation §6.4: `F-ID → FR (docs/02) → UC (docs/03) → TC (this doc)`.
Every TC below cites ≥ 1 FR or UC; NFRs trace directly to TCs (§7.4). Scope of this
revision: **all 87 P0 FRs** across AUTH, USER, CHAT, MSG, MEDIA, GRP, NOTIF, SRCH,
SET, plus cross-cutting/operational TCs filed under ADMIN (the module code covering
instance administration). P1/P2 TCs are authored at phase start under the same scheme,
continuing each module's numbering.

Column key — **Level**: unit / int (integration) / contract / e2e (Playwright) /
rt (realtime harness) / load (k6) / sec (security suite) / a11y / ops (drill).
**Pri**: Crit (gate-blocking, must pass 100%) / High (gate-blocking) / Med (waivable
at gate with sign-off). Total: **124 test cases**.

### 7.2 Test case catalogue

#### 7.2.1 AUTH (20 TCs)

| TC-ID | Title | Level | Pri | Verifies |
|---|---|---|---|---|
| TC-AUTH-1 | Register via valid invite creates User + Session, returns JWT + `pigeon_rt` | int | Crit | FR-AUTH-1; UC-1 |
| TC-AUTH-2 | Registration validation matrix: username regex, email, denylist, `ALICE`/`alice` collision | unit | High | FR-AUTH-2 |
| TC-AUTH-3 | Duplicate username/email → `CONFLICT` | int | High | FR-AUTH-1 |
| TC-AUTH-4 | Concurrent redemption of a 1-use invite: exactly one succeeds, loser gets `INVITE_INVALID` | int | Crit | FR-AUTH-3 |
| TC-AUTH-5 | Login issues 15-min JWT + rotating cookie with correct attributes (httpOnly, `SameSite=Strict`, path) | int | Crit | FR-AUTH-4; UC-2 |
| TC-AUTH-6 | No account-existence oracle: wrong password vs unknown user → byte-identical `INVALID_CREDENTIALS` | sec | High | FR-AUTH-4 |
| TC-AUTH-7 | TOTP-enabled login withholds tokens; challenge token single-use, 5-min TTL | int | Crit | FR-AUTH-5; UC-3 |
| TC-AUTH-8 | TOTP verify: ±1 step tolerance, in-window replay rejected, recovery codes single-use | unit | High | FR-AUTH-6 |
| TC-AUTH-9 | TOTP enrollment: QR + manual key, activation only after valid code, 10 recovery codes shown exactly once | e2e | High | FR-AUTH-7 |
| TC-AUTH-10 | TOTP disable requires password + factor; invalidates remaining recovery codes | int | Med | FR-AUTH-8 |
| TC-AUTH-11 | Logout revokes refresh token, closes session WS ≤ 5 s, deletes its PushSubscriptions | rt | Crit | FR-AUTH-9 |
| TC-AUTH-12 | Refresh rotation; replay of rotated token → `SESSION_REVOKED`, whole session line dead | int | Crit | FR-AUTH-10 |
| TC-AUTH-13 | Password change with revoke-others: other contexts get `session.revoked` and are logged out live | e2e | High | FR-AUTH-11; UC-5 |
| TC-AUTH-14 | Password reset: always-202, emailed 60-min single-use token (mailpit), completion revokes all sessions | int | High | FR-AUTH-12 |
| TC-AUTH-15 | 11th session evicts the least-recently-active one | int | Med | FR-AUTH-13; UC-4 |
| TC-AUTH-16 | Session list shows device/IP/last-active/`current: true`; revoke one and all-others | e2e | Crit | FR-AUTH-14, FR-AUTH-15; UC-5 |
| TC-AUTH-17 | Lockout: 6th attempt in 15 min → 429 + `Retry-After` even with correct password; 20/h per IP | sec | Crit | FR-AUTH-16; NFR-23 |
| TC-AUTH-18 | Invite management: admin CRUD, expiry ≤ 30 d, uses 1–50; non-admin → `FORBIDDEN`; revoked → `INVITE_INVALID` | int | High | FR-AUTH-17 |
| TC-AUTH-19 | SEC-A auth bypass sweep on all protected REST routes + WS handshake (§2.7) | sec | Crit | NFR-22; FR-AUTH-4 |
| TC-AUTH-20 | Login + 2FA screens: axe clean (both themes), keyboard-only completion | a11y | Med | NFR-29 |

#### 7.2.2 USER (12 TCs)

| TC-ID | Title | Level | Pri | Verifies |
|---|---|---|---|---|
| TC-USER-1 | Any member reads any profile; soft-deleted user renders "Deleted Account" | int | High | FR-USER-1 |
| TC-USER-2 | Profile edit fans out `user.updated`; other clients update without reload | rt | High | FR-USER-2 |
| TC-USER-3 | Username change to a taken name (any case) → `CONFLICT` | int | Med | FR-USER-2 |
| TC-USER-4 | Avatar upload → 160/320/640 variants + blurhash via presigned URLs; removal reverts to initials | int | High | FR-USER-3 |
| TC-USER-5 | Avatar hardening: > 10 MiB and non-JPEG/PNG/WebP rejected (`UNSUPPORTED_MEDIA_TYPE`) | sec | Med | FR-USER-3 |
| TC-USER-6 | Contact add idempotent; alias visible only to owner; `contact.added`/`removed` reach own sessions only | int | High | FR-USER-4; UC-6 |
| TC-USER-7 | Contact list resorts live on `user.presence_changed` | e2e | Med | FR-USER-5; UC-6 |
| TC-USER-8 | Presence: 2 sockets → close 1 stays online; last close → offline within one 30 s throttle window | rt | Crit | FR-USER-6 |
| TC-USER-9 | `last_seen_at` set at final disconnect, accuracy ±60 s | rt | Med | FR-USER-7 |
| TC-USER-10 | Lookup: `al` → `alice`,`alan`; exact-first ordering; ≥ 2 chars; deleted excluded | int | Med | FR-USER-8 |
| TC-USER-11 | Block: blocked sender's private send → `USER_BLOCKED`; blocker appears offline to them; shared group unaffected | e2e | Crit | FR-USER-9; UC-7 |
| TC-USER-12 | Unblock restores messaging/presence prospectively | int | Med | FR-USER-10 |

#### 7.2.3 CHAT (10 TCs)

| TC-ID | Title | Level | Pri | Verifies |
|---|---|---|---|---|
| TC-CHAT-1 | Chat list: pinned-first ordering, previews, badges; incoming `message.new` reorders live | e2e | Crit | FR-CHAT-1; UC-8 |
| TC-CHAT-2 | Concurrent private-chat creation returns one `chat_id`; target-blocked case → `USER_BLOCKED` | int | Crit | FR-CHAT-2 |
| TC-CHAT-3 | Unread math (`seq > last_read_seq`, own messages excluded) equals `sync.state` after reconnect | rt | Crit | FR-CHAT-3; UC-21 |
| TC-CHAT-4 | Reading on device A zeroes badges on device B ≤ 2 s via `chat.read` | e2e | High | FR-CHAT-3 |
| TC-CHAT-5 | 5 pinned chats OK; 6th → `VALIDATION_FAILED` with detail | int | Med | FR-CHAT-4 |
| TC-CHAT-6 | Draft (text + reply target) typed on A appears on B ≤ 2 s; sending clears everywhere | e2e | High | FR-CHAT-5; UC-8, UC-4 |
| TC-CHAT-7 | Mute 1 h/8 h/forever: no push/sound; timed lift ±60 s (fake clock); badge still increments | int | High | FR-CHAT-6; UC-19 |
| TC-CHAT-8 | Clear history sets `cleared_up_to_seq` (self only); delete-for-both in private chats emits `chat.cleared` | int | High | FR-CHAT-7 |
| TC-CHAT-9 | One-tap mark-read; manual unread badge clears on next open | e2e | Med | FR-CHAT-8 |
| TC-CHAT-10 | Chat list screen: axe clean, fully keyboard-navigable | a11y | Med | NFR-29 |

#### 7.2.4 MSG (29 TCs)

| TC-ID | Title | Level | Pri | Verifies |
|---|---|---|---|---|
| TC-MSG-1 | Send/receive text; 4,096-unit boundary (pass/fail pair); 20/min-per-chat + 60/min-global limits | int | Crit | FR-MSG-1; UC-9; NFR-23 |
| TC-MSG-2 | Retry with same `client_msg_id` returns the original message; no duplicate row or event | int | Crit | FR-MSG-1 |
| TC-MSG-3 | 100 concurrent sends to one chat: `seq` unique, gapless, monotonic | int | Crit | FR-MSG-2 |
| TC-MSG-4 | Optimistic pending bubble < 100 ms; reconciled in place on ack; keyed by `client_msg_id` | e2e | High | FR-MSG-3; UC-9 |
| TC-MSG-5 | Entity formatting round-trips through send/edit/fetch; partial overlap → `VALIDATION_FAILED`; spoiler hidden until tap | unit | High | FR-MSG-4 |
| TC-MSG-6 | Gap recovery: drop socket, 50 messages injected, reconnect → all present, ordered, zero dupes, ≤ 5 s p95 (20 runs) | rt | Crit | FR-MSG-5; UC-21; NFR-3 |
| TC-MSG-7 | Pagination `before_seq`/`after_seq` to `seq` 1 on S2 corpus; pages join without gap/overlap; hidden + cleared excluded | int | Crit | FR-MSG-6 |
| TC-MSG-8 | Reply with quoted preview; jump-to-original loads intermediate history; deleted original shows "Deleted message" | e2e | High | FR-MSG-7; UC-10 |
| TC-MSG-9 | Forward 1–100 messages; 101 → `VALIDATION_FAILED`; permission-gated in target; attachments reused, not re-uploaded | int | High | FR-MSG-8; UC-14 |
| TC-MSG-10 | Edit propagates ≤ 2 s with "edited" label; 48 h + 1 min → `EDIT_WINDOW_EXPIRED`; polls/service not editable | rt | Crit | FR-MSG-9; UC-11 |
| TC-MSG-11 | Delete-for-me hides across the user's sessions and survives reload; others unaffected | e2e | High | FR-MSG-10; UC-12 |
| TC-MSG-12 | Delete-for-everyone: sender ≤ 48 h, admin unlimited; tombstone keeps `seq`; `message.deleted` fan-out | int | Crit | FR-MSG-11; UC-12 |
| TC-MSG-13 | Tombstones never resurface via pagination or search | int | High | FR-MSG-11; FR-SRCH-3 |
| TC-MSG-14 | Reaction PUT idempotent + replaces prior; DELETE removes; counts live ≤ 2 s; who-reacted list | rt | High | FR-MSG-12; UC-13 |
| TC-MSG-15 | ReadMarker monotonic: `chat.read` with lower seq ignored; own message flips sent → read on peer read | rt | Crit | FR-MSG-13 |
| TC-MSG-16 | Mention: `@al` autocomplete; target's mention badge; mention pushes through a muted chat | e2e | High | FR-MSG-14 |
| TC-MSG-17 | Pin one message: banner + service message; `can_pin_messages` gate; second pin replaces banner | int | Med | FR-MSG-15; UC-17 |
| TC-MSG-18 | Link preview: OG fetch against stub site ≤ 5 s, cached, attached async; `link_preview: false` suppresses | int | High | FR-MSG-16 |
| TC-MSG-19 | SEC-E SSRF matrix: private/link-local/redirect targets never fetched; 5 s timeout, 5 MiB cap | sec | Crit | FR-MSG-16; NFR-22 |
| TC-MSG-20 | Typing: 1/4 s throttle (excess dropped), 6 s expiry, no self-echo, multi-typer aggregation | rt | High | FR-MSG-17; UC-9 |
| TC-MSG-21 | Fan-out exactness: sender's 2nd session + 2 recipients each render `seq` n exactly once (3 contexts) | e2e | Crit | FR-MSG-1, FR-MSG-2 |
| TC-MSG-22 | At-least-once dedupe: forced re-emit of delivered `(chat_id, seq)` not double-rendered | rt | High | NFR-17 |
| TC-MSG-23 | Ack-after-commit: SIGKILL api container around commit; acked messages survive restart exactly once | int | Crit | NFR-17 |
| TC-MSG-24 | Interleaved ordering: 3 senders × 50 msgs; every client observes strictly increasing `seq` | rt | High | FR-MSG-2 |
| TC-MSG-25 | Load L1 steady state — all thresholds of §2.6 | load | Crit | NFR-2, NFR-7, NFR-8, NFR-13, NFR-16 |
| TC-MSG-26 | Load L2 burst 30 msg/s × 1 min into 25-member group; queue drains ≤ 60 s | load | Crit | NFR-13, NFR-8 |
| TC-MSG-27 | Load L3 2× envelope (200 conns) + reconnect-storm recovery p95 < 5 s under load | load | High | NFR-13, NFR-3 |
| TC-MSG-28 | Load L4 big-room: 200-member p95 ≤ 2× 2-member p95 | load | Med | NFR-15 |
| TC-MSG-29 | Conversation screen: axe clean; `aria-live=polite` announcements; keyboard reply/react ≤ 2 interactions | a11y | Med | NFR-29, NFR-28 |

#### 7.2.5 MEDIA (12 TCs)

| TC-ID | Title | Level | Pri | Verifies |
|---|---|---|---|---|
| TC-MEDIA-1 | Photo auto-compressed to ≤ 2,560 px; "send as file" byte-identical (checksum); EXIF stripped on re-encode | int | Crit | FR-MEDIA-1 |
| TC-MEDIA-2 | Caption 1,024-unit boundary pair → pass / `VALIDATION_FAILED` | unit | Med | FR-MEDIA-1 |
| TC-MEDIA-3 | `.mov` upload: immediate delivery with blurhash poster + "processing"; H.264/AAC ≤ 1080p rendition attached via `message.edited` within NFR-11 budget | int | High | FR-MEDIA-2; NFR-11 |
| TC-MEDIA-4 | File 2 GiB accepted; +1 byte → `FILE_TOO_LARGE`; download checksum matches original | int | High | FR-MEDIA-3 |
| TC-MEDIA-5 | Album 2–10 items = one Message/one `message.new`/one notification; 11 → `VALIDATION_FAILED`; per-item captions kept | int | High | FR-MEDIA-4; UC-15 |
| TC-MEDIA-6 | Resumable upload: kill browser mid-upload, resume sends only missing 8 MiB chunks; cancel frees server state; session expiry 24 h | e2e | Crit | FR-MEDIA-5; NFR-4 |
| TC-MEDIA-7 | 31st file within 10 min → `RATE_LIMITED`; ≤ 4 parallel chunks, ≤ 3 concurrent files enforced | sec | Med | FR-MEDIA-5; NFR-23 |
| TC-MEDIA-8 | Photo `message.new` already carries 320/800 thumbnails + blurhash + dimensions; placeholder paints < 50 ms | int | High | FR-MEDIA-6 |
| TC-MEDIA-9 | Media viewer: zoom, arrow/swipe navigation with ±1 preload, download, jump-to-message, Esc | e2e | Med | FR-MEDIA-7 |
| TC-MEDIA-10 | Presigned URLs: non-member → `CHAT_ACCESS_DENIED`; TTL ≤ 10 min (expired → MinIO 403); MinIO unreachable except via Caddy | sec | Crit | FR-MEDIA-8; NFR-24 |
| TC-MEDIA-11 | SEC-C upload hardening suite (8 cases, §2.7) | sec | Crit | NFR-22; FR-MEDIA-1..5 |
| TC-MEDIA-12 | Load L5 media concurrency: success ≥ 99%, variants ≤ 5 s p95, L1 SLOs hold concurrently | load | High | NFR-4, NFR-11 |

#### 7.2.6 GRP (13 TCs)

| TC-ID | Title | Level | Pri | Verifies |
|---|---|---|---|---|
| TC-GRP-1 | Create group: owner role, `chat.created` to all initial members, "created" service message | int | Crit | FR-GRP-1; UC-22 |
| TC-GRP-2 | Add members to 200; 201st → `MEMBER_LIMIT_REACHED`; new member scrolls to `seq` 1 | int | Crit | FR-GRP-2 |
| TC-GRP-3 | Join via invite link; expired/exhausted/revoked → `INVITE_INVALID`; use count exact under 50 concurrent joins | int | High | FR-GRP-3; UC-25 |
| TC-GRP-4 | Leave group; owner leave → `CONFLICT` ("transfer ownership first") | int | High | FR-GRP-4 |
| TC-GRP-5 | Role invariants: exactly one owner at API level; admin attempting promotion → `FORBIDDEN` | int | Crit | FR-GRP-5; UC-23 |
| TC-GRP-6 | Per-admin flag matrix: each of the 9 group flags toggled → gated action flips allow/deny on next request without re-login | int | Crit | FR-GRP-6; UC-23 |
| TC-GRP-7 | Default member permissions: disabling `can_send_media` blocks members immediately, admins unaffected; editing defaults requires `can_ban_members` | int | Crit | FR-GRP-7 |
| TC-GRP-8 | SEC-B object-level authz sweep: all chat-scoped routes × actor matrix (§2.7), deny-by-default | sec | Crit | FR-GRP-8; NFR-22 |
| TC-GRP-9 | Kick: sockets leave room ≤ 5 s; further send → `CHAT_ACCESS_DENIED`; chat stays read-only in kicked user's list | rt | Crit | FR-GRP-9; UC-24 |
| TC-GRP-10 | Member list: 50/page, owner+admins first then online then alphabetical; first page of 200 ≤ 500 ms p95 | int | Med | FR-GRP-10 |
| TC-GRP-11 | Edit title/description gated by `can_change_info`; `chat.updated` + service message fan-out | rt | Med | FR-GRP-11 |
| TC-GRP-12 | Service messages emitted for all 8 P0 triggers; carry `seq`, count as unread, unreactable/uneditable | int | High | FR-GRP-12 |
| TC-GRP-13 | Group lifecycle E2E across 3 contexts: create → add → promote → kick, with live UI updates in every context | e2e | Crit | UC-22, UC-23, UC-24 |

#### 7.2.7 NOTIF (9 TCs)

| TC-ID | Title | Level | Pri | Verifies |
|---|---|---|---|---|
| TC-NOTIF-1 | Push (mock push endpoint) delivered to offline/unfocused sessions with sender/chat/snippet + deep link; none while any session focused | int | Crit | FR-NOTIF-1; UC-20 |
| TC-NOTIF-2 | Push enqueue delay ≤ 5 s after persist (metric-asserted under L1) | load | High | FR-NOTIF-1; NFR-9 |
| TC-NOTIF-3 | Subscription lifecycle: session-bound, replaced on rotation, deleted on logout/revocation, pruned on 404/410 | int | High | FR-NOTIF-2 |
| TC-NOTIF-4 | In-app toast for unfocused chat + "(3) Pigeon" title counter; no toast for focused chat; click navigates | e2e | High | FR-NOTIF-3 |
| TC-NOTIF-5 | Global toggles (private/groups/channels, sound) suppress correctly and sync to all sessions | int | Med | FR-NOTIF-4 |
| TC-NOTIF-6 | Preview privacy: push payload contains neither text nor sender when both hidden | int | High | FR-NOTIF-5 |
| TC-NOTIF-7 | Mute durations lift automatically ±60 s (fake clock), state survives reload, syncs across sessions | int | Med | FR-NOTIF-6 |
| TC-NOTIF-8 | PWA badge = unread from unmuted chats + mentions from muted; updates ≤ 2 s on cross-session read; silent degrade without Badging API | e2e | Med | FR-NOTIF-7 |
| TC-NOTIF-9 | Suppression matrix — one assertion per rule: muted (except mention), blocked sender, own message, focused chat, silent flag | int | Crit | FR-NOTIF-8 |

#### 7.2.8 SRCH (5 TCs)

| TC-ID | Title | Level | Pri | Verifies |
|---|---|---|---|---|
| TC-SRCH-1 | In-chat FTS on S2 corpus: "pizza friday" AND-semantics with known hit count; next/prev navigation jumps + highlights | int | High | FR-SRCH-1; UC-18 |
| TC-SRCH-2 | 31st query within 1 min → `RATE_LIMITED`; ≤ 256-char query boundary | sec | Med | FR-SRCH-1; NFR-23 |
| TC-SRCH-3 | Chat list filter: local-first from cache, server fallback; grouped chats/contacts; empty query restores list | e2e | Med | FR-SRCH-2 |
| TC-SRCH-4 | Visibility: MessageHide, `cleared_up_to_seq`, tombstones, and non-member chats never in results (per-user asymmetry asserted) | int | Crit | FR-SRCH-3; NFR-22 |
| TC-SRCH-5 | Load L6: FTS p95 < 1 s at 10 M-message corpus | load | Med | NFR-10 |

#### 7.2.9 SET (6 TCs)

| TC-ID | Title | Level | Pri | Verifies |
|---|---|---|---|---|
| TC-SET-1 | Theme light/dark/system persists server-side across logout/login and all sessions; live follow-system switch | e2e | Med | FR-SET-1 |
| TC-SET-2 | Offline PWA: airplane-mode reload shows shell + cached chats < 2 s; composer text preserved; reconnect triggers gap recovery | e2e | Crit | FR-SET-2; NFR-31 |
| TC-SET-3 | Blocked-users page lists all blocks; unblock effective immediately | int | Med | FR-SET-3 |
| TC-SET-4 | Account deletion: re-auth required (password + TOTP if set); grace-period login cancels; day-8 purge anonymizes and releases username (fake clock) | int | High | FR-SET-4 |
| TC-SET-5 | Settings screens axe clean in both themes; contrast ≥ 4.5:1 spot-checked | a11y | Med | NFR-29 |
| TC-SET-6 | Lighthouse CI budget on emulated 4G: cold load p75 < 2.5 s, initial JS ≤ 250 KiB gz, INP advisory < 200 ms | load | High | NFR-6, NFR-12 |

#### 7.2.10 ADMIN — cross-cutting & operational (8 TCs)

Filed under ADMIN (instance administration); these are drills and infra gates rather
than feature tests. ADMIN's P2 moderation features (FR-ADMIN-1…7) receive functional
TCs (continuing from TC-ADMIN-9) at P2 start.

| TC-ID | Title | Level | Pri | Verifies |
|---|---|---|---|---|
| TC-ADMIN-1 | Backup restore drill on perf clone: nightly dump restored, app boots, spot-checks pass; wall time ≤ 4 h, data age ≤ 24 h | ops | Crit | NFR-5, NFR-19 |
| TC-ADMIN-2 | Deploy drill: rolling `compose up` interrupts service ≤ 30 s; connected harness clients recover within NFR-3 | ops | High | NFR-18, NFR-3 |
| TC-ADMIN-3 | Edge TLS scan (testssl.sh): TLS 1.2+/1.3, HSTS `max-age ≥ 15552000`, grade ≥ A; only 80/443 exposed | ops | High | NFR-20 |
| TC-ADMIN-4 | SEC-D rate-limit sweep: every foundation §6.6 limit parameterized from `LIMITS` consts | sec | High | NFR-23 |
| TC-ADMIN-5 | AuditLog: P0 events (login, failed login, session revocation, invite ops) recorded; UPDATE/DELETE on `audit_logs` rejected | int | Med | NFR-25 |
| TC-ADMIN-6 | Secret & crypto hygiene: gitleaks clean; images contain no secrets; argon2id params asserted (m ≥ 19 MiB, t ≥ 2, p = 1) | ops | High | NFR-26, NFR-21 |
| TC-ADMIN-7 | Migration round-trip: latest release's migrations up → down → up on an S1-seeded DB with zero data loss | int | High | NFR-34 |
| TC-ADMIN-8 | Alert drill on staging: induced latency/error burn fires fast (14.4×/1 h) and slow (6×/6 h) burn alerts per docs/10 | ops | Med | NFR-37, NFR-35 |

### 7.3 FR → TC index (all 87 P0 FRs)

| Module | FR | Covered by |
|---|---|---|
| AUTH | FR-AUTH-1 | TC-AUTH-1, TC-AUTH-3 |
| AUTH | FR-AUTH-2 | TC-AUTH-2 |
| AUTH | FR-AUTH-3 | TC-AUTH-4 |
| AUTH | FR-AUTH-4 | TC-AUTH-5, TC-AUTH-6, TC-AUTH-19 |
| AUTH | FR-AUTH-5 | TC-AUTH-7 |
| AUTH | FR-AUTH-6 | TC-AUTH-8 |
| AUTH | FR-AUTH-7 | TC-AUTH-9 |
| AUTH | FR-AUTH-8 | TC-AUTH-10 |
| AUTH | FR-AUTH-9 | TC-AUTH-11 |
| AUTH | FR-AUTH-10 | TC-AUTH-12 |
| AUTH | FR-AUTH-11 | TC-AUTH-13 |
| AUTH | FR-AUTH-12 | TC-AUTH-14 |
| AUTH | FR-AUTH-13 | TC-AUTH-15 |
| AUTH | FR-AUTH-14 | TC-AUTH-16 |
| AUTH | FR-AUTH-15 | TC-AUTH-16 |
| AUTH | FR-AUTH-16 | TC-AUTH-17 |
| AUTH | FR-AUTH-17 | TC-AUTH-18 |
| USER | FR-USER-1 | TC-USER-1 |
| USER | FR-USER-2 | TC-USER-2, TC-USER-3 |
| USER | FR-USER-3 | TC-USER-4, TC-USER-5 |
| USER | FR-USER-4 | TC-USER-6 |
| USER | FR-USER-5 | TC-USER-7 |
| USER | FR-USER-6 | TC-USER-8 |
| USER | FR-USER-7 | TC-USER-9 |
| USER | FR-USER-8 | TC-USER-10 |
| USER | FR-USER-9 | TC-USER-11 |
| USER | FR-USER-10 | TC-USER-12 |
| CHAT | FR-CHAT-1 | TC-CHAT-1 |
| CHAT | FR-CHAT-2 | TC-CHAT-2 |
| CHAT | FR-CHAT-3 | TC-CHAT-3, TC-CHAT-4 |
| CHAT | FR-CHAT-4 | TC-CHAT-5 |
| CHAT | FR-CHAT-5 | TC-CHAT-6 |
| CHAT | FR-CHAT-6 | TC-CHAT-7 |
| CHAT | FR-CHAT-7 | TC-CHAT-8 |
| CHAT | FR-CHAT-8 | TC-CHAT-9 |
| MSG | FR-MSG-1 | TC-MSG-1, TC-MSG-2, TC-MSG-21 |
| MSG | FR-MSG-2 | TC-MSG-3, TC-MSG-24 |
| MSG | FR-MSG-3 | TC-MSG-4 |
| MSG | FR-MSG-4 | TC-MSG-5 |
| MSG | FR-MSG-5 | TC-MSG-6 |
| MSG | FR-MSG-6 | TC-MSG-7 |
| MSG | FR-MSG-7 | TC-MSG-8 |
| MSG | FR-MSG-8 | TC-MSG-9 |
| MSG | FR-MSG-9 | TC-MSG-10 |
| MSG | FR-MSG-10 | TC-MSG-11 |
| MSG | FR-MSG-11 | TC-MSG-12, TC-MSG-13 |
| MSG | FR-MSG-12 | TC-MSG-14 |
| MSG | FR-MSG-13 | TC-MSG-15 |
| MSG | FR-MSG-14 | TC-MSG-16 |
| MSG | FR-MSG-15 | TC-MSG-17 |
| MSG | FR-MSG-16 | TC-MSG-18, TC-MSG-19 |
| MSG | FR-MSG-17 | TC-MSG-20 |
| MEDIA | FR-MEDIA-1 | TC-MEDIA-1, TC-MEDIA-2, TC-MEDIA-11 |
| MEDIA | FR-MEDIA-2 | TC-MEDIA-3 |
| MEDIA | FR-MEDIA-3 | TC-MEDIA-4 |
| MEDIA | FR-MEDIA-4 | TC-MEDIA-5 |
| MEDIA | FR-MEDIA-5 | TC-MEDIA-6, TC-MEDIA-7 |
| MEDIA | FR-MEDIA-6 | TC-MEDIA-8 |
| MEDIA | FR-MEDIA-7 | TC-MEDIA-9 |
| MEDIA | FR-MEDIA-8 | TC-MEDIA-10 |
| GRP | FR-GRP-1 | TC-GRP-1 |
| GRP | FR-GRP-2 | TC-GRP-2 |
| GRP | FR-GRP-3 | TC-GRP-3 |
| GRP | FR-GRP-4 | TC-GRP-4 |
| GRP | FR-GRP-5 | TC-GRP-5 |
| GRP | FR-GRP-6 | TC-GRP-6 |
| GRP | FR-GRP-7 | TC-GRP-7 |
| GRP | FR-GRP-8 | TC-GRP-8 |
| GRP | FR-GRP-9 | TC-GRP-9 |
| GRP | FR-GRP-10 | TC-GRP-10 |
| GRP | FR-GRP-11 | TC-GRP-11 |
| GRP | FR-GRP-12 | TC-GRP-12 |
| NOTIF | FR-NOTIF-1 | TC-NOTIF-1, TC-NOTIF-2 |
| NOTIF | FR-NOTIF-2 | TC-NOTIF-3 |
| NOTIF | FR-NOTIF-3 | TC-NOTIF-4 |
| NOTIF | FR-NOTIF-4 | TC-NOTIF-5 |
| NOTIF | FR-NOTIF-5 | TC-NOTIF-6 |
| NOTIF | FR-NOTIF-6 | TC-NOTIF-7 |
| NOTIF | FR-NOTIF-7 | TC-NOTIF-8 |
| NOTIF | FR-NOTIF-8 | TC-NOTIF-9 |
| SRCH | FR-SRCH-1 | TC-SRCH-1, TC-SRCH-2 |
| SRCH | FR-SRCH-2 | TC-SRCH-3 |
| SRCH | FR-SRCH-3 | TC-SRCH-4, TC-MSG-13 |
| SET | FR-SET-1 | TC-SET-1 |
| SET | FR-SET-2 | TC-SET-2 |
| SET | FR-SET-3 | TC-SET-3 |
| SET | FR-SET-4 | TC-SET-4 |

### 7.4 NFR → TC map

NFR-1 (availability) is measured, not lab-tested — it is verified continuously per
docs/10 SLI-1, with TC-ADMIN-2 guarding the deploy contribution to the budget.

| NFR | Verified by | NFR | Verified by |
|---|---|---|---|
| NFR-2 | TC-MSG-25, TC-MSG-26 | NFR-18 | TC-ADMIN-2 |
| NFR-3 | TC-MSG-6, TC-MSG-27, TC-ADMIN-2 | NFR-19 | TC-ADMIN-1 |
| NFR-4 | TC-MEDIA-6, TC-MEDIA-12 | NFR-20 | TC-ADMIN-3 |
| NFR-5 | TC-ADMIN-1 | NFR-21 | TC-ADMIN-6 (params assert + inspection) |
| NFR-6 | TC-SET-6 | NFR-22 | TC-AUTH-19, TC-GRP-8, TC-MEDIA-10/11, TC-SRCH-4, TC-MSG-19 |
| NFR-7 | TC-MSG-25 | NFR-23 | TC-ADMIN-4 + TC-AUTH-17, TC-MSG-1, TC-MEDIA-7, TC-SRCH-2 |
| NFR-8 | TC-MSG-25, TC-MSG-26 | NFR-24 | TC-MEDIA-10 |
| NFR-9 | TC-NOTIF-2 | NFR-25 | TC-ADMIN-5 |
| NFR-10 | TC-SRCH-5 | NFR-26 | TC-ADMIN-6 |
| NFR-11 | TC-MEDIA-3, TC-MEDIA-12 | NFR-27 | Compat matrix mobile profiles + release checklist item 8 (inspection) |
| NFR-12 | TC-SET-6 (advisory) | NFR-28 | TC-MSG-29 |
| NFR-13 | TC-MSG-25/26/27 | NFR-29 | TC-AUTH-20, TC-CHAT-10, TC-MSG-29, TC-SET-5 + manual SR pass |
| NFR-14 | S3 corpus build + L6 spot checks (analysis) | NFR-30 | Weekly 4-engine + mobile E2E runs (§2.9) |
| NFR-15 | TC-MSG-28 | NFR-31 | TC-SET-2 |
| NFR-16 | TC-MSG-25 (threshold) + prod monitoring | NFR-32/33 | CI gates (§1.2, §5) — inspection |
| NFR-17 | TC-MSG-22, TC-MSG-23 | NFR-34 | TC-ADMIN-7 |
| — | — | NFR-35/36/37 | TC-ADMIN-8 + docs/10/13 dashboards (inspection) |

### 7.5 Coverage summary

| Module | P0 FRs | FRs covered | TCs | Crit/High/Med |
|---|---|---|---|---|
| AUTH | 17 | 17 | 20 | 9 / 8 / 3 |
| USER | 10 | 10 | 12 | 2 / 4 / 6 |
| CHAT | 8 | 8 | 10 | 3 / 4 / 3 |
| MSG | 17 | 17 | 29 | 13 / 13 / 3 |
| MEDIA | 8 | 8 | 12 | 4 / 5 / 3 |
| GRP | 12 | 12 | 13 | 8 / 3 / 2 |
| NOTIF | 8 | 8 | 9 | 2 / 4 / 3 |
| SRCH | 3 | 3 | 5 | 1 / 1 / 3 |
| SET | 4 | 4 | 6 | 1 / 2 / 3 |
| ADMIN (x-cut) | — | — | 8 | 1 / 5 / 2 |
| **Total** | **87** | **87 (100%)** | **124** | **44 / 49 / 31** |

Every P0 UC (UC-1…25 excluding P1/P2-only UC-16/26/27/28/29/30) is exercised by ≥ 1
TC via the `Verifies` column. CI enforces the matrix mechanically: a script parses
§7.3 and greps test titles for TC IDs; an FR row without a passing TC fails the gate
build.

---

## 8. Defect Management

### 8.1 Severity definitions

| Sev | Definition | Examples | Response / fix target |
|---|---|---|---|
| **S1** | Data loss, security breach, or instance unusable for all users | Acked message lost; IDOR exposing another chat; auth bypass; instance down > 15 min | Acknowledge same day; hotfix ≤ 48 h; blocks all releases |
| **S2** | Core P0 feature broken with no workaround, or SLO-breaking regression | Sends failing in a chat type; gap recovery leaves holes; push dead for all users; NFR-2 p95 doubled | Fix ≤ 1 week; blocks release train |
| **S3** | Feature impaired but workaround exists; cosmetic-with-consequences | Reaction counts stale until reload; draft sync delayed > 10 s; wrong badge count edge case | Scheduled into next release |
| **S4** | Cosmetic, polish, minor a11y (non-serious), copy | Misaligned bubble at 360 px; missing hover state | Backlog, batched |

### 8.2 Process

- **Tracker**: GitHub Issues with labels `sev:1..4`, `module:<code>`, `phase:<p>`,
  `regression`. A failed previously-passing TC is filed automatically by CI and is
  **at minimum S2** (it broke a proven behavior).
- **Triage cadence**: async triage within 24 h of filing (severity + owner); a weekly
  30-minute triage review walks S2+ and ages the backlog. S1 pages the operator
  immediately (docs/10 alert routing).
- **Flake policy**: a test failing ≥ 2 times in 20 runs without a related code change
  is quarantined (`@quarantine` tag, excluded from gating) with an S3 issue; it must
  be fixed or deleted within 2 weeks. The quarantine list must be empty at every
  phase gate.

### 8.3 Bug bar for release

| Channel | Bar |
|---|---|
| Any production deploy | 0 open S1; 0 open S2 in modules touched by the release |
| Weekly release train | 0 open S1/S2 anywhere; ≤ 5 open S3 with named owners |
| Phase gate (G1–G3) | 0 open S1/S2; S3 count reviewed and accepted in the gate record; 0 quarantined tests |

---

## 9. Regression & Release Checklist

Regression = the automated pyramid; no manual regression scripts are maintained.
Release procedure (weekly train and gates):

1. `main` green: PR suites + latest nightly (full E2E, contract, axe, scanners).
2. No open S1/S2; bug bar (§8.3) satisfied; quarantine list reviewed.
3. Migration check: TC-ADMIN-7 round-trip against a staging snapshot.
4. Deploy release candidate to **staging**; run E2E `@smoke` against it.
5. Contract suite against staging (catches env-specific config drift).
6. Verify staging Grafana: no guardrail (docs/10 §5.1) in breach for 24 h.
7. Manual 10-minute exploratory pass on the release's changed features (2 sessions,
   1 desktop + 1 mobile browser).
8. Spot-check responsive layout at 360 px and ≥ 1440 px (NFR-27) on changed screens.
9. Weekly only: confirm latest 4-engine run green (NFR-30).
10. Tag release; deploy to production (interruption budget ≤ 30 s, NFR-18).
11. Watch `pigeon-probe` synthetics and burn-rate alerts for 30 min post-deploy.
12. Rollback trigger: any S1, or SLI-2/SLI-3 fast-burn alert within the watch window —
    roll back per docs/13 runbook, file the defect, reopen the train.

Phase gates additionally require: L1–L5 (+L6 from G2) on the perf clone, TC-ADMIN-1
restore drill ≤ 30 days old, manual a11y + real-device pass, and the gate record in
`docs/gates/`.

---

## 10. Non-Goals

Explicitly out of scope for this plan (revisit only via a version bump):

- **Chaos engineering / fault-injection platforms.** Single-VPS deployment (D5); the
  crash-consistency case TC-MSG-23 and the restore drill TC-ADMIN-1 are the extent of
  failure testing.
- **Formal certifications and external audits.** No WCAG certification (self-assessed
  against NFR-29), no SOC/ISO, no contracted penetration test — SEC suites + scanners
  only, consistent with the trusted-friends threat model (docs/11).
- **Load beyond the 2× envelope.** NFR-13/14 bound the capacity claims; we do not test
  or promise beyond 200 connections / 10 M messages.
- **Production load or soak testing.** Perf clone only; production gets synthetic
  probes (docs/10) and nothing else.
- **Mutation testing as a gate** (may run ad hoc, advisory only), fuzzing beyond
  Schemathesis, and property-based testing beyond the concurrency cases listed.
- **Native app / app-store testing** (D7) and **MTProto conformance** (D1) — nothing
  to test.
- **Localization testing** — English-only at launch (SRS A7).

---

## 11. Open Questions

| # | Question / concern | Interim position |
|---|---|---|
| OQ-1 | Foundation §5 doesn't pin a test runner; NestJS convention is Jest, but this plan standardizes on Vitest monorepo-wide (one runner, Vite-native on the client). | Vitest 2 everywhere; docs/06 §2 CI wording (`pnpm -r test`) is compatible. Ratify in foundation/TSD next revision. |
| OQ-2 | k6 speaks raw WS, not Socket.IO; the engine.io v4 shim (§2.6) is small but bespoke and could drift if Socket.IO is upgraded. | Keep the shim pinned to the server's Socket.IO major; fallback plan is a Node socket.io-client load driver at the cost of one extra tool. |
| OQ-3 | NFR-2 covers send→**render**, but k6 cannot measure client paint. | Gate on the docs/10 SLI-2 decomposition: probe leg p95 < 400 ms in load tests + RUM render p95 < 100 ms in production. Accepted proxy per docs/10 §5.2. |
| OQ-4 | NFR-33 requires ≥ 80% coverage only for AUTH/MSG/CHAT; this plan extends 80% to all domain service layers. | Stricter is compliant; flag so the extension is deliberate, not accidental scope creep. |
| OQ-5 | Staging placement (co-located Compose project on the prod VPS, resource-capped) slightly contends with production; docs/13 owns the topology. | Acceptable for functional testing; anything latency-sensitive runs on the perf clone. Align with docs/13 final topology. |
| OQ-6 | Foundation §5 lists no SMTP component (SRS OQ-1), yet TC-AUTH-14 needs email capture. | Test stacks include mailpit; production assumption remains the SRS's operator-configured relay. |
| OQ-7 | SRS OQ-6: link previews reuse `message.edited` without `edited_at`; TC-MSG-18 currently asserts no "edited" label appears for preview attachment. | If docs/09 introduces a dedicated event, TC-MSG-18 updates in lockstep; assertion isolated in one helper. |
| OQ-8 | `PIGEON_TEST_HOOKS=1` (socket kill switch, ack-latch for TC-MSG-23) must never ship enabled. | Build guard: prod image build fails if the env default is set; TC-ADMIN-6 asserts the flag is absent in released images. |

---

*End of Test Plan v0.1. Changes to TC numbering require a version bump and
notification to the owners of docs 02, 03, and 14.*
