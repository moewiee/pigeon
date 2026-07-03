# SLA, SLOs & Error Budgets

| Field   | Value      |
|---------|------------|
| Version | 0.1        |
| Status  | Draft      |
| Date    | 2026-07-03 |
| Product | Pigeon     |

> **Owns** (per `docs/00-foundation.md` §8): error budgets, SLI measurement methods,
> alerting/burn policy, the user-facing SLA, incident severity, and reliability reporting.
> **Copies verbatim**: the NFR-1..6 targets from `docs/00-foundation.md` §7. Alert rule
> files, dashboards, and runbook mechanics live in `docs/13-deployment-ops.md`; NFR
> statements live in `docs/02-srs.md`; verification test cases live in
> `docs/12-test-plan.md`.

---

## Table of Contents

1. [Purpose & Scope](#1-purpose--scope)
2. [Service Tiers](#2-service-tiers)
3. [Measurement Infrastructure](#3-measurement-infrastructure)
4. [SLI Catalogue](#4-sli-catalogue)
5. [SLO Summary](#5-slo-summary)
6. [Error Budgets & Burn Policy](#6-error-budgets--burn-policy)
7. [SLA Statement to the Friend Group](#7-sla-statement-to-the-friend-group)
8. [Incident Management](#8-incident-management)
9. [Backup & Restore Commitments](#9-backup--restore-commitments)
10. [Dependencies & Exclusions](#10-dependencies--exclusions)
11. [Reporting & Monthly SLO Review](#11-reporting--monthly-slo-review)
12. [Traceability](#12-traceability)
13. [Open Questions](#13-open-questions)

---

## 1. Purpose & Scope

Pigeon is a self-hosted service run by one person (the **Host**) for ~30 friends on a
single VPS. This document defines reliability targets that are **honest for that scale**:
no 24×7 rotation, no five nines, no financial remedies. What it does commit to:

- **Measured** reliability: every target below has a concrete SLI with a stated
  measurement method, expressed as PromQL-style pseudo-queries against the
  Prometheus + Grafana + Loki stack that ships with the instance.
- **Budgeted** reliability: the 99.5% availability target (NFR-1) is managed as an
  error budget with burn-rate alerts and an explicit freeze policy.
- **Communicated** reliability: a status page, an announcement channel, planned
  maintenance windows, and a monthly SLO review that the friend group can read.

Anything not listed as an SLI here is monitored best-effort only. The baseline numbers
are fixed by `docs/00-foundation.md` §7 and are repeated here unchanged:

| NFR-ID | SLO anchor | Target |
|---|---|---|
| NFR-1 | Availability (API + WS, monthly) | **99.5%** |
| NFR-2 | Message send → recipient render latency, same region | **p95 < 500 ms** |
| NFR-3 | WS reconnect + full gap recovery | **p95 < 5 s** |
| NFR-4 | Media upload success rate | **≥ 99%** |
| NFR-5 | Backups nightly; **RPO 24 h; RTO 4 h** | as stated |
| NFR-6 | UI initial load (cold, 4G) | **p75 < 2.5 s** |

---

## 2. Service Tiers

Not everything Pigeon does deserves the same reliability ambition. Features are grouped
into three tiers. Tier membership decides which SLOs apply, how alerts route, and how
fast incidents get worked.

| Tier | Name | Scope (modules / features) | Ambition |
|---|---|---|---|
| **1** | Core messaging | AUTH (login, sessions, token refresh), USER (profiles, presence, contacts), CHAT (chat list, unread, drafts, mute), MSG (send/receive/edit/delete/reactions/read receipts, seq ordering & gap recovery), NOTIF (in-app + web push dispatch), the Socket.IO gateway, and the PWA shell itself | Full SLO coverage, error budget, burn-rate alerts that reach the Host's phone |
| **2** | Media & search | MEDIA (uploads, downloads, thumbnails/transcodes, albums, stickers/GIFs), SRCH (in-chat, chat-list, global search), link previews, avatars, shared media galleries | SLO coverage with looser targets; alerts notify but never wake anyone; degradation here does **not** count as core downtime |
| **3** | Best effort | CALL (LiveKit voice/video, screen share), STORY, BOT (webhooks, commands), message translation hooks (F-MSG-24) | Monitored dashboards only, **no SLO**; failures are SEV3 by default; explicitly excluded from NFR-1 availability |

Tier rules:

1. A Tier-2 or Tier-3 outage never burns the Tier-1 error budget. Example: ffmpeg
   worker crash-looping (no video transcodes) is a Tier-2 incident; text messaging is
   unaffected and NFR-1 keeps accruing "good minutes".
2. A Tier-1 outage implies degradation everywhere (you cannot search if you cannot log
   in). Only the Tier-1 budget is debited; the incident is recorded once.
3. Media **download** of already-processed objects is Tier 2, but the presign endpoint
   (`POST` under `/media`) failing with 5xx counts toward the Tier-1 API 5xx ratio like
   every other API route — the availability SLI is route-agnostic on purpose, so the
   split lives in latency/success SLIs, not in the 5xx accounting.

---

## 3. Measurement Infrastructure

All SLIs come from three sources, scraped by the single Prometheus instance in the
Compose stack (topology in `docs/13-deployment-ops.md`):

```mermaid
flowchart LR
    subgraph vps["Pigeon VPS (Docker Compose)"]
        api["NestJS API<br/>/metrics exporter"]
        gw["Socket.IO gateway<br/>(same process)"]
        probe["pigeon-probe container<br/>2 canary clients"]
        bbe["blackbox-exporter"]
        prom["Prometheus"]
        graf["Grafana<br/>SLO Overview dashboard"]
        am["Alertmanager"]
    end
    rum["Real browsers<br/>(RUM beacons)"] -->|"POST /rum"| api
    bbe -->|"HTTPS GET /readyz every 15 s"| api
    probe -->|"REST message send"| api
    gw -->|"message.new"| probe
    prom --> api
    prom --> probe
    prom --> bbe
    graf --> prom
    prom -->|"alerts"| am
    am -->|"push (ntfy.sh topic)"| host["Host's phone"]
```

### 3.1 Ops-plane endpoints

These are **operational endpoints, not product API** — they sit outside `/api/v1`, are
not in `api/openapi.yaml`, and are access-restricted at Caddy:

| Endpoint | Purpose | Exposure |
|---|---|---|
| `GET /healthz` | Liveness: process is up | Public (used by external status page) |
| `GET /readyz` | Readiness: PG `SELECT 1`, Redis `PING`, MinIO bucket HEAD all pass | VPS-internal + blackbox-exporter |
| `GET /metrics` | Prometheus exposition (prom-client) | VPS-internal only |
| `POST /rum` | RUM beacon ingest (§3.3) | Authenticated clients, 6 beacons/min per session rate limit |

### 3.2 Synthetic 2-client probe (`pigeon-probe`)

A small Node container running **two canary accounts** (`@pigeon_probe_a`,
`@pigeon_probe_b`) that share one dedicated private chat. Because both clients run in
one process, **there is no clock-skew problem** — the perennial flaw of cross-device
latency measurement. The probe exports its own `/metrics`.

Probe cycle (every **60 s**):

```mermaid
sequenceDiagram
    participant A as Probe client A
    participant API as REST API
    participant GW as WS gateway
    participant B as Probe client B (WS-connected)
    A->>API: POST /api/v1/chats/{chat_id}/messages (record t0)
    API->>API: persist, assign seq
    API-->>A: 201 + Message (record t_ack)
    API->>GW: fan-out to chat room
    GW-->>B: message.new (record t1)
    B->>B: observe t1 - t0 → pigeon_probe_e2e_delivery_seconds
```

Additional probe behaviors:

- **Forced reconnect drill, every 15 min**: client B disconnects its socket; client A
  sends 5 messages (a deterministic gap); B reconnects, waits for `sync.state`, detects
  the gap, backfills via `GET .../messages?after_seq=`, and records total elapsed time
  → `pigeon_probe_resync_seconds` (measures NFR-3 end to end, including Socket.IO
  handshake and REST backfill).
- **WS connect attempts** on every (re)connect → `pigeon_probe_ws_connect_total{result}`.
- Probe messages are ordinary messages in an ordinary private chat (the deletion job in
  the probe trims the chat to the last 100 messages nightly). The canary accounts are
  regular `users` rows created from a normal invite; see Open Question 3.

Probe metrics:

| Metric | Type | Labels |
|---|---|---|
| `pigeon_probe_send_total` | counter | `result` ∈ `ok`, `http_error`, `timeout` |
| `pigeon_probe_e2e_delivery_seconds` | histogram | buckets 0.05–5 s |
| `pigeon_probe_resync_seconds` | histogram | buckets 0.25–30 s |
| `pigeon_probe_ws_connect_total` | counter | `result` ∈ `success`, `error` |

### 3.3 RUM beacons

The real client reports a small set of measurements via `navigator.sendBeacon` to
`POST /rum` (batched, fire-and-forget, ≤1 KiB). The API re-exports them as Prometheus
histograms/counters. Collected fields (full schema owned by `docs/06-tsd.md`):

| Beacon field | Feeds metric | Notes |
|---|---|---|
| `initial_load_ms` + `cache` (`cold`/`warm`) | `pigeon_rum_initial_load_seconds{cache}` | From Navigation Timing: `activationStart`→LCP; `cold` = service worker not controlling the page at navigation start |
| `resync_ms` + `gap_messages` | `pigeon_rum_resync_seconds` | Reconnect start → last gap backfill response applied (only sent when a reconnect actually occurred) |
| `render_delay_ms` | `pigeon_rum_render_delay_seconds` | `message.new` received → message painted (rAF timestamp) for the focused chat |
| `ws_connect` result | `pigeon_rum_ws_connect_total{result}` | Client-observed handshake outcomes |
| `upload_outcome` | `pigeon_rum_upload_total{result}` | Client-perceived upload result incl. user cancels (secondary signal to SLI-5) |

Privacy: beacons carry `session_id` only for rate limiting; no message content, no chat
IDs, no per-user retention beyond aggregate histograms (see `docs/11-security.md`).

### 3.4 Server metrics used by SLIs

| Metric | Type | Labels | Source |
|---|---|---|---|
| `http_request_duration_seconds` | histogram | `method`, `route`, `status_code` | NestJS interceptor (prom-client) |
| `pigeon_ws_handshake_total` | counter | `result` ∈ `success`, `auth_expired`, `rate_limited`, `error` | Socket.IO middleware |
| `pigeon_fanout_delay_seconds` | histogram | — | message persisted → room emit issued |
| `pigeon_media_upload_sessions_total` | counter | `result` ∈ `completed`, `failed_server`, `aborted_client`, `expired` | media module |
| `pigeon_push_send_total` | counter | `result` ∈ `accepted`, `gone`, `rejected`, `error` | push worker (BullMQ) |
| `pigeon_push_enqueue_delay_seconds` | histogram | — | message persisted → push job enqueued |
| `pigeon_backup_last_success_timestamp_seconds` | gauge | `kind` ∈ `postgres`, `minio` | backup job via node_exporter textfile collector |
| `pigeon_maintenance_active` | gauge (0/1) | — | toggled by the ops maintenance script (`docs/13-deployment-ops.md`) |

---

## 4. SLI Catalogue

Conventions for every SLI: **window = 30-day rolling** unless stated; PromQL below is
simplified pseudo-query form — the exact recording/alert rules live in the ops repo and
are documented in `docs/13-deployment-ops.md`. Minutes with `pigeon_maintenance_active
== 1` (announced planned maintenance, §7.2) are excluded from SLI-1 and SLI-3 only, and
only up to the 4 h/month cap.

### SLI-1 — Availability (Tier 1, NFR-1)

**Definition.** Percentage of *good minutes*. A minute is **bad** if any of:

1. All four 15 s blackbox probes of `GET /readyz` in that minute failed, **or**
2. API 5xx ratio over the trailing 5 min ≥ 5% *and* the window contains ≥ 30 requests
   (low-traffic guard — at 30 users, one crashing request in a quiet minute must not
   nuke a whole minute), **or**
3. The synthetic probe could neither connect a WS nor complete a send→receive cycle
   during that minute.

**Measurement.**

```promql
# recording rule, evaluated per minute → pigeon:availability:good (1 = good, 0 = bad)
(max_over_time(probe_success{job="blackbox", instance="https://pigeon.example/readyz"}[1m]) == bool 1)
* (  # 5xx guard, neutral when traffic < 30 req / 5m
    (sum(rate(http_request_duration_seconds_count{status_code=~"5.."}[5m]))
     / sum(rate(http_request_duration_seconds_count[5m]))) < bool 0.05
    or vector(1)
  )
* (max_over_time(pigeon_probe_send_total_ok_delta[1m]) >= bool 0
   # probe liveness check simplified; real rule compares ok-counter increase
  )

# SLO expression
sum_over_time(pigeon:availability:good[30d]) / count_over_time(pigeon:availability:good[30d]) >= 0.995
```

**Target: ≥ 99.5%** good minutes over 30 days.

### SLI-2 — Message delivery latency (Tier 1, NFR-2)

**Definition.** NFR-2 covers *client send → other-client render*. It is decomposed into
two independently measured parts whose budgets sum to 500 ms:

| Segment | Measured by | Budget |
|---|---|---|
| POST issued → `message.new` received on the other client | synthetic probe (same-clock, §3.2) | **p95 < 400 ms** |
| `message.new` received → message painted | RUM `pigeon_rum_render_delay_seconds` | **p95 < 100 ms** |

**Measurement.**

```promql
histogram_quantile(0.95,
  sum(rate(pigeon_probe_e2e_delivery_seconds_bucket[30d])) by (le)) < 0.400

histogram_quantile(0.95,
  sum(rate(pigeon_rum_render_delay_seconds_bucket[30d])) by (le)) < 0.100
```

**Target: both segment p95s within budget ⇒ NFR-2 p95 < 500 ms holds.** The probe runs
one send per minute (~43,200 samples per window), plenty for a stable p95 at this scale.

### SLI-3 — WS connect success rate (Tier 1)

**Definition.** Fraction of Socket.IO handshakes that succeed, among *eligible*
attempts. Excluded: `auth_expired` (client refreshes its access JWT and retries — the
designed flow, not a fault) and `rate_limited` (WS connect limit 10/min per IP,
`docs/00-foundation.md` §6.6). Counted as failure: `error` (server fault: gateway
down, Redis adapter failure, unhandled exception).

**Measurement.**

```promql
sum(increase(pigeon_ws_handshake_total{result="success"}[30d]))
/
sum(increase(pigeon_ws_handshake_total{result=~"success|error"}[30d]))
>= 0.995
```

Corroborated client-side by `pigeon_rum_ws_connect_total` (catches failures that never
reach the server, e.g. Caddy misconfig on `/ws`).

**Target: ≥ 99.5%.**

### SLI-4 — WS reconnect + full gap recovery time (Tier 1, NFR-3)

**Definition.** Time from reconnect attempt start (after connectivity regained) until
the client has received `sync.state` **and** finished all `after_seq` backfill requests
for chats with gaps. Two series: probe drills (deterministic 5-message gap, every
15 min ⇒ ~2,880 samples/window) as the primary; RUM `resync_ms` from real reconnects as
the population check.

**Measurement.**

```promql
histogram_quantile(0.95, sum(rate(pigeon_probe_resync_seconds_bucket[30d])) by (le)) < 5
histogram_quantile(0.95, sum(rate(pigeon_rum_resync_seconds_bucket[30d])) by (le))   < 5
```

**Target: p95 < 5 s** on both series. (RUM includes users on bad mobile networks;
if RUM breaches while the probe passes, the monthly review decides whether it is a
server problem or user-network noise before debiting anything.)

### SLI-5 — Media upload success rate (Tier 2, NFR-4)

**Definition.** Fraction of upload sessions (created via `POST /api/v1/media/uploads`,
chunked per F-MEDIA-5) that reach `completed`, among sessions that ended in `completed`
or `failed_server`. `failed_server` = any 5xx on a chunk PUT or the complete call after
client-side retries were exhausted, MinIO write failure, or fatal post-processing error
that voids the attachment. **Excluded:** `aborted_client` (user cancel/navigation) and
`expired` (abandoned session past its 24 h TTL) — user intent and user network are not
server faults. Client-perceived failure (including network) is tracked separately via
`pigeon_rum_upload_total` as a secondary signal.

**Measurement.**

```promql
sum(increase(pigeon_media_upload_sessions_total{result="completed"}[30d]))
/
sum(increase(pigeon_media_upload_sessions_total{result=~"completed|failed_server"}[30d]))
>= 0.99
```

**Target: ≥ 99%.**

### SLI-6 — Push delivery attempt success (Tier 1)

**Definition.** Fraction of Web Push sends **accepted by the browser push service**
(2xx from the push endpoint). We cannot observe actual device delivery — the push
service (FCM / Mozilla autopush / Apple) is a black box past acceptance, hence
"attempt success". **Excluded:** `gone` (404/410 — subscription expired; normal churn,
the subscription is pruned). Counted as failure: `rejected` (other 4xx, e.g. VAPID
misconfig, payload too large) and `error` (5xx/network/timeout after the worker's
retries).

**Measurement.**

```promql
sum(increase(pigeon_push_send_total{result="accepted"}[30d]))
/
sum(increase(pigeon_push_send_total{result=~"accepted|rejected|error"}[30d]))
>= 0.98
```

Supporting internal guardrail (foundation §7): push job **enqueued < 5 s** after
message persist — `histogram_quantile(0.95, rate(pigeon_push_enqueue_delay_seconds_bucket[1h])) < 5`.

**Target: ≥ 98%.**

### SLI-7 — UI initial load (Tier 1, NFR-6)

**Definition.** NFR-6 is "cold load, 4G, p75 < 2.5 s". Two measurements:

1. **Continuous (RUM):** p75 of `pigeon_rum_initial_load_seconds{cache="cold"}` across
   all real cold loads, any network. Target **p75 < 2.5 s**. (Most friends are on
   Wi-Fi, so this is *stricter* in practice than the 4G formulation — acceptable:
   refinement, not relaxation.)
2. **Monthly synthetic:** Lighthouse CI run in GitHub Actions against production with
   emulated 4G + cold cache; asserted `largest-contentful-paint < 2500` ms. This is the
   canonical NFR-6 evidence; failures open a Tier-1 ticket.

**Measurement.**

```promql
histogram_quantile(0.75,
  sum(rate(pigeon_rum_initial_load_seconds_bucket{cache="cold"}[30d])) by (le)) < 2.5
```

**Target: p75 < 2.5 s (RUM cold) and monthly Lighthouse pass.**

### SLI-8 — Search availability & latency (Tier 2)

**Definition.** Success ratio and server-side latency of search routes (in-chat search
F-SRCH-1, chat-list search F-SRCH-2, global search F-SRCH-3 from P1). Postgres FTS
(deviation D11) makes this a DB-bound path worth watching separately.

**Measurement.**

```promql
# success ratio
1 - ( sum(rate(http_request_duration_seconds_count{route=~".*search.*", status_code=~"5.."}[30d]))
    / sum(rate(http_request_duration_seconds_count{route=~".*search.*"}[30d])) ) >= 0.99

# latency
histogram_quantile(0.95,
  sum(rate(http_request_duration_seconds_bucket{route=~".*search.*"}[30d])) by (le)) < 1
```

**Target: ≥ 99% success; p95 < 1 s server-side.**

### SLI-9 — Backup freshness (Tier 1 data-safety, NFR-5)

**Definition.** Age of the newest *verified-complete* backup artifact, per kind
(`postgres` logical dump, `minio` object sync). Nightly job at 02:00 UTC
(`docs/13-deployment-ops.md`); RPO 24 h means age must never exceed 24 h + slack.

**Measurement.**

```promql
time() - pigeon_backup_last_success_timestamp_seconds > 30 * 3600   # alert condition
```

**Target: backup age ≤ 30 h at all times** (24 h RPO + 6 h grace for one slow/failed
run). Any breach is automatically a **SEV2 incident** (§8) regardless of user impact,
because it silently converts the next disaster from "annoying" to "RPO violated".

---

## 5. SLO Summary

All windows are 30-day rolling. "Alerting" says what happens on breach trajectory
(§6.2); every SLI additionally appears on the monthly review (§11).

| SLI | Name | Tier | SLO (30-day rolling) | NFR | Alerting |
|---|---|---|---|---|---|
| SLI-1 | Availability (good minutes) | 1 | ≥ 99.5% | NFR-1 | Fast + slow burn (push to Host) |
| SLI-2 | Message delivery latency | 1 | probe p95 < 400 ms and RUM render p95 < 100 ms (⇒ end-to-end p95 < 500 ms) | NFR-2 | Slow burn only |
| SLI-3 | WS connect success | 1 | ≥ 99.5% of eligible handshakes | — | Fast + slow burn (feeds SLI-1 minute rule too) |
| SLI-4 | Reconnect + gap recovery | 1 | p95 < 5 s (probe and RUM) | NFR-3 | Slow burn only |
| SLI-5 | Media upload success | 2 | ≥ 99% | NFR-4 | Notify (daytime) |
| SLI-6 | Push attempt success | 1 | ≥ 98% accepted | — | Notify (daytime) |
| SLI-7 | UI initial cold load | 1 | RUM p75 < 2.5 s + monthly Lighthouse pass | NFR-6 | Monthly review; Lighthouse fail opens ticket |
| SLI-8 | Search success / latency | 2 | ≥ 99% / p95 < 1 s | — | Notify (daytime) |
| SLI-9 | Backup freshness | 1 | age ≤ 30 h always | NFR-5 | Immediate push, any hour |

### 5.1 Internal guardrails (not user-facing SLOs)

These are the foundation §7 supporting targets plus refinements. They are engineering
tripwires on the Grafana dashboard, not budgeted SLOs; sustained breach means an SLI
above is about to degrade.

| Guardrail | Target | Query sketch |
|---|---|---|
| REST reads, server-side | p95 < 200 ms | `http_request_duration_seconds{method="GET"}` |
| REST writes, server-side | p95 < 400 ms | `http_request_duration_seconds{method=~"POST\|PATCH\|PUT\|DELETE"}` |
| Message-send POST specifically | p95 < 250 ms server-side | route filter on `POST /api/v1/chats/:chat_id/messages` (refines, does not relax, the 400 ms write target) |
| Fan-out delay (persist → WS emit) | p95 < 200 ms | `pigeon_fanout_delay_seconds` |
| API 5xx ratio | < 0.5% of requests | as in SLI-1 clause 2, 1 h window |
| Push enqueue delay | p95 < 5 s | `pigeon_push_enqueue_delay_seconds` |
| BullMQ queue depth (thumbs/transcodes/push/webhooks) | < 100 jobs for > 10 min | `bullmq_queue_waiting` per queue |
| Postgres / Redis / MinIO up | `up == 1` per exporter | scrape liveness |
| Disk space (VPS + MinIO volume) | > 20% free | `node_filesystem_avail_bytes` |
| TLS cert validity | > 14 days remaining | `probe_ssl_earliest_cert_expiry - time()` |

### 5.2 End-to-end latency budget for NFR-2 (informative)

| Segment | Budget (p95) |
|---|---|
| Client → Caddy → API (request leg, same region) | 50 ms |
| API: validate, persist, assign `seq`, ack | 250 ms |
| Fan-out: persist → `message.new` emitted | 100 ms (of the 200 ms guardrail) |
| WS delivery to recipient client | 50 ms |
| Client render (receive → paint) | 100 ms |
| **Total** | **≤ 500 ms** (NFR-2, with the segment sums giving ~50 ms structural slack because p95s do not add linearly) |

---

## 6. Error Budgets & Burn Policy

### 6.1 Budget math

The 30-day rolling window contains **43,200 minutes**. At 99.5% (NFR-1):

- Error budget = 0.5% × 43,200 min = **216 minutes = 3 h 36 m per rolling window**.
- The foundation's "≈ 3 h 39 m/month" figure is the same 0.5% applied to an *average
  calendar month* (43,830 min). Both are correct; **all alerting and freeze decisions
  in this document use the 30-day rolling window (216 min)**, because rolling windows
  don't reset conveniently at month boundaries.

For ratio SLIs (SLI-3, SLI-5, SLI-6, SLI-8) the budget is the allowed failure fraction
of events (0.5%, 1%, 2%, 1% respectively). For percentile SLIs (SLI-2, SLI-4, SLI-7)
the budget is the tail: up to 5% of samples (25% for p75) may exceed the threshold;
they are managed by review + slow-burn alerts, never by paging.

Context for calibration: 216 min/month permits roughly one bad deploy plus one
unattended overnight crash per month. Historically-styled examples of what **single
events** cost:

| Event | Budget cost |
|---|---|
| Bad deploy, rolled back after 12 min | 12 min (5.6%) |
| Postgres OOM at 03:00, watchdog restarts it in 4 min | 4 min (1.9%) |
| VPS host migration by provider, 45 min | 45 min (20.8%) — counts (§10) |
| Weekly announced maintenance, 20 min inside window | 0 min (excluded, §7.2) |

### 6.2 Burn-rate alerting

Standard multi-window multi-burn-rate policy (two windows must both breach to fire —
kills flappiness at our tiny traffic volumes). Burn rate *B* = observed bad-minute
rate ÷ allowed rate (0.5%).

| Alert | Long / short windows | Burn rate ≥ | Equivalent bad-minute rate | Budget consumed if sustained | Routing |
|---|---|---|---|---|---|
| **FastBurn** | 1 h / 5 m | 14.4 | 7.2% | 2% of budget per hour → exhausted in ~2 days | ntfy.sh push, **critical priority, bypasses quiet hours** |
| **SlowBurn** | 6 h / 30 m | 6 | 3% | 5% per 6 h → exhausted in ~5 days | ntfy.sh push, normal priority, quiet hours 00:00–08:00 Host-local hold it |
| **Trickle** | 3 d / 6 h | 1 | 0.5% | 10% per 3 d | Grafana annotation + weekly digest; handled at monthly review if it persists |

```promql
# FastBurn example for SLI-1 (bad-minute ratio = 1 - good ratio)
(1 - avg_over_time(pigeon:availability:good[1h]))  > 14.4 * 0.005
and
(1 - avg_over_time(pigeon:availability:good[5m]))  > 14.4 * 0.005
```

Alert routing is Alertmanager → **ntfy.sh** hosted push (deliberately *off-instance*;
an on-instance notifier cannot report the instance being down) to the Host's phone,
topic name random and private. Alertmanager config in `docs/13-deployment-ops.md`.

Tier-2 SLI alerts (SLI-5, SLI-8) and SLI-6 use SlowBurn thresholds only and normal
priority always. SLI-9 (backup freshness) is a simple threshold alert at critical
priority — stale backups don't wait for burn math.

### 6.3 Budget states & freeze policy

The Tier-1 budget drives a three-state policy, evaluated continuously and reviewed
monthly:

```mermaid
stateDiagram-v2
    [*] --> Green
    Green --> Yellow: budget remaining < 40%
    Yellow --> Red: budget remaining < 10%
    Yellow --> Green: rolling window recovers above 40%
    Red --> Yellow: rolling window recovers above 10%
    Red --> Red: budget exhausted - full freeze
```

| State | Budget remaining (of 216 min) | Policy |
|---|---|---|
| **Green** | > 40% (> 86 min) | Normal life. Deploy whenever; feature work proceeds per `docs/14-roadmap.md`. |
| **Yellow** | 10–40% (22–86 min) | Deploys only with a tested rollback path; risky migrations (schema changes, Postgres/Redis upgrades) deferred to the maintenance window; the Host spends the next free evening on the top reliability item instead of features. |
| **Red / Frozen** | < 10% (< 22 min) or exhausted | **Feature deploy freeze** — only reliability fixes, security patches, and rollbacks ship. All deploys happen inside the maintenance window. Every remaining incident in the window gets a postmortem regardless of severity. Roadmap milestone dates slip without debate; the freeze is lifted only when the rolling window recovers into Yellow. |
| Chronic | Red in 2 consecutive review cycles | Architecture/capacity review: is the VPS undersized, is a dependency flaky, is a design decision wrong? Findings feed change requests against `docs/05-hld.md` / `docs/13-deployment-ops.md`. |

Attribution nuance (matches §10): *all* downtime debits the user-facing SLI — users
don't care whose fault it was. But the **freeze policy** counts only self-inflicted
burn (bad deploys, config errors, resource exhaustion). Provider-attributed outages
are annotated in Grafana and skip the freeze trigger; two or more provider incidents
in a quarter trigger a "consider migrating VPS provider" review item instead.

### 6.4 Latency budget handling

Percentile SLIs don't freeze deploys. Instead: a breached latency SLO (SLI-2, SLI-4,
SLI-7) at the monthly review creates a named performance ticket that outranks feature
work for the following cycle, and the offending regression window is bisected against
the deploy log (every deploy is a Grafana annotation, per `docs/13-deployment-ops.md`).

---

## 7. SLA Statement to the Friend Group

This section is the honest, plain-language agreement between the Host and the ~30
users. It is deliberately modest: Pigeon is a free, self-hosted service run by one
person in their spare time.

### 7.1 The promise

1. Pigeon **targets 99.5% monthly availability** for core messaging (Tier 1). That
   allows about **3.6 hours of downtime per month**. It is a *target the Host manages
   to* (with the machinery in §6), **not a guarantee**.
2. Your messages are backed up **nightly**. In the worst realistic disaster you lose
   **at most the last 24 hours** of messages and media (RPO), and the service is back
   **within 4 hours of the Host starting recovery** (RTO) — see §9.
3. Calls, stories, and bots (Tier 3) are **best effort**. They may break for days if
   the Host is busy. Text messaging is always the priority.
4. There is **no 24×7 support**. The Host sleeps, works, and goes on holiday. Response
   targets in §8 are best-effort commitments during waking hours.

### 7.2 Planned maintenance

| Aspect | Commitment |
|---|---|
| Window | **Sunday 03:00–05:00 UTC**, weekly reserved slot (used only when needed) |
| Announcement | ≥ 24 h in advance in the `#pigeon-status` channel and on the status page |
| SLO treatment | Announced maintenance inside the window is excluded from SLI-1/SLI-3 measurement (via the `pigeon_maintenance_active` flag), **capped at 4 h/month**; anything beyond the cap, and all *unannounced* or out-of-window work, counts against the budget |
| Emergency maintenance | May happen any time for security patches or data-safety issues; announced as soon as practical; **always counts** against the budget |

### 7.3 Status page & communications

| Channel | What | Where |
|---|---|---|
| Status page | Public uptime view of `/healthz`, incident notices, maintenance calendar | `https://status.pigeon.example` — **Upptime** (GitHub Pages + Actions), chosen because it is free and fully off-instance: it keeps working when the VPS is a brick |
| Announcement channel | `#pigeon-status`, a Pigeon channel (F-CHAN-1) all users are subscribed to; maintenance notices, incident updates, monthly SLO summary | in-app (P0 interim: a designated group chat until channels ship in P1) |
| Out-of-band fallback | If Pigeon itself is down, updates go to the friend group's pre-existing external group chat (the one Pigeon is replacing) and the status page | agreed at onboarding |

Incident communication promise: for any SEV1/SEV2 (§8), a first notice within **30 min
of the Host starting response**, updates at least every 2 h while actively working it,
and a plain-language postmortem for SEV1s within 5 days.

### 7.4 Remedies

There are none of the financial kind — no service credits, no refunds; nobody pays for
Pigeon. The remedies are **transparency and correction**: honest status reporting,
published postmortems, the error-budget freeze policy in §6.3 (reliability work
displaces feature work when the budget is spent), and the standing right of any user to
export their data (F-SET-7, P2) and leave. Tradition, not contract: if the Host blows
the monthly budget through own negligence, the next game night's pizza is on them.

---

## 8. Incident Management

### 8.1 Severity matrix

| SEV | Definition | Examples | Tier mapping |
|---|---|---|---|
| **SEV1** | Core messaging down or data at risk for all/most users | API/WS fully down > 5 min; Postgres corruption; suspected security breach; backup + primary data loss scenario unfolding; TLS cert expired | Tier 1 total |
| **SEV2** | Core messaging badly degraded, or data-safety commitment breached | Message delivery p95 > 2 s sustained; WS connect success < 95%; > 50% of uploads failing; login broken for some users; **backup age > 30 h (automatic SEV2)**; disk > 95% full | Tier 1 partial / SLI-9 |
| **SEV3** | Tier-2/3 feature impaired, core fine | Search returning 5xx; thumbnails queueing for hours; GIF transcode broken; calls won't connect (LiveKit down); stories not loading; push attempts failing to one browser vendor | Tier 2/3 |
| **SEV4** | Cosmetic, single-user, or trivially worked around | One user's PWA badge stuck; dark-theme glitch; a sticker set failing to import; typo in a service message | any |

### 8.2 Response & resolution targets (best effort, one human)

"Respond" = Host acknowledges and starts looking, measured from first alert or report.
"Waking hours" = 08:00–24:00 Host-local time. Overnight, only FastBurn/SEV1-class
alerts bypass quiet hours (§6.2); everything else waits for morning.

| SEV | Respond | Mitigate/resolve target | Postmortem |
|---|---|---|---|
| SEV1 | ≤ 1 h during waking hours; overnight: on waking (alarm push may wake the Host, no promise) | Mitigation ≤ 4 h of active work (aligned with RTO); full resolution ≤ 24 h | Required, published to `#pigeon-status` ≤ 5 days |
| SEV2 | ≤ 4 h during waking hours | ≤ 24 h | Required (may be brief), ≤ 5 days |
| SEV3 | ≤ 24 h | ≤ 1 week | Optional |
| SEV4 | ≤ 1 week | Next release / backlog | No |

### 8.3 On-call: the Host

- On-call is **one person, the Host** — no rotation, no escalation tiers. This is the
  single biggest honest limitation of the whole SLA and is stated openly.
- **Deputy**: one named friend holds emergency SSH keys, the runbook
  (`docs/13-deployment-ops.md`), and restore credentials, for use when the Host is
  unreachable > 48 h (travel, illness). The deputy's mandate is *restore service and
  data safety only* — no config changes beyond the runbook.
- Handover: before planned absences > 3 days, the Host posts a notice in
  `#pigeon-status` naming the effective support level ("deputy-only until <date>").
- Alert intake: Alertmanager → ntfy.sh (§6.2) plus a daily 09:00 digest of Trickle
  alerts and guardrail breaches.

### 8.4 Postmortems

Blameless (there is only one person to blame, which makes this easy), template in
`docs/13-deployment-ops.md`. Must state: timeline, user impact in minutes and budget
%, root cause, what detection looked like (did an alert fire before a friend
complained? — this is tracked as a KPI in §11), and 1–3 concrete follow-ups with
dates. Follow-ups land in the issue tracker labelled `reliability` and are reviewed at
the monthly SLO review until closed.

---

## 9. Backup & Restore Commitments

NFR-5 verbatim: **nightly backups, RPO 24 h, RTO 4 h.** Mechanics (tooling, encryption,
off-site target, retention) are owned by `docs/13-deployment-ops.md`; this section owns
the *commitment* and its verification.

| Commitment | Value |
|---|---|
| Backup cadence | Nightly at **02:00 UTC** (finishes before the Sunday maintenance window) |
| Scope | Postgres logical dump (all entities incl. `messages`, `attachments` metadata) + MinIO bucket sync (media objects) + config/secrets bundle |
| Off-site | Backup artifacts stored **off the VPS** (separate provider/location); a backup that lives only on the machine it protects is not a backup |
| RPO | **24 h** — worst case, everything since the last nightly run is lost |
| RTO | **4 h** — measured from the moment the Host begins recovery on a healthy target machine, not from the moment of failure (one-person on-call, §8.3, means detection-to-start can add hours; the SLA in §7.1 says so plainly) |
| Verification | Every run verified: dump restores headers cleanly (`pg_restore --list`), object counts match, `pigeon_backup_last_success_timestamp_seconds` updated **only after verification passes** (feeds SLI-9) |
| Retention | 7 daily + 4 weekly + 3 monthly artifacts |

### 9.1 Restore drills — quarterly

A backup strategy is a rumor until restored. Cadence: **first maintenance window of
January, April, July, October** (aligned with the Sunday 03:00–05:00 UTC slot; the
drill itself runs on scratch infrastructure, so production stays up and no SLO
exclusion is needed unless a switchover test is included).

Drill checklist (results recorded in the ops log and summarized in that month's SLO
review):

1. Restore the latest nightly Postgres dump into a scratch container; assert row
   counts within expected range for `users`, `chats`, `messages`, `attachments`.
2. Point a scratch API instance at the restored DB + a scratch MinIO restored from the
   object sync; log in as a canary account; fetch the probe chat's last 50 messages;
   spot-check 5 media objects (download + checksum).
3. Time the full sequence; **assert total ≤ 4 h** (historically it should be well
   under 1 h at friend-group data volumes — the 4 h RTO includes disaster-day chaos
   slack).
4. Rotate any credential exposed to scratch infrastructure during the drill.
5. File follow-ups for anything manual, undocumented, or slower than last quarter.

A missed or failed drill is treated as a SEV3 incident against the process itself.

---

## 10. Dependencies & Exclusions

### 10.1 Dependencies (what Pigeon's SLOs stand on)

| Dependency | Role | Failure blast radius | Treatment in SLO accounting |
|---|---|---|---|
| VPS provider (compute, network, block storage) | Runs everything | Total outage | **Counts** against SLI-1 (users don't care whose fault it is), but is annotated and excluded from the *freeze trigger* (§6.3) |
| DNS registrar / authoritative DNS | Name resolution | Total outage for new sessions | Counts, annotated as external |
| Let's Encrypt (via Caddy) | TLS issuance/renewal | Outage only if renewal fails *and* cert expires — guardrail alerts at 14 days (§5.1) | Cert expiry is always self-inflicted (missed alert) → counts fully |
| Browser push services (FCM, Mozilla autopush, Apple) | Web Push transport | Notifications delayed/dropped; messaging unaffected | Reason SLI-6 is *attempt*-based; post-acceptance behavior is out of scope |
| SMTP relay | Password-reset email (F-AUTH-8) | Resets delayed | Tier 2 treatment; no SLI, guardrail on send-failure logs |
| Off-site backup storage | Backup artifacts | RPO at risk if failing repeatedly | SLI-9 catches it via verification failure |
| ntfy.sh | Alert delivery to Host | Silent alerting — dangerous | Daily digest acts as heartbeat; digest missing = check the monitoring, morning routine per runbook |
| GitHub (Actions, Pages) | CI/CD + status page | Cannot deploy; status page stale | No SLO impact on the running service |
| LiveKit (self-hosted, same VPS) + STUN/TURN reachability | Calls (P2) | Calls fail | Tier 3, excluded from all SLOs |

### 10.2 Exclusions (what the SLA does not cover)

1. **User-side network and devices**: home Wi-Fi, mobile dead zones, corporate
   firewalls blocking WSS, ancient browsers outside the support matrix
   (`docs/02-srs.md`).
2. **Push delivery beyond acceptance** (§ SLI-6): OS-level notification settings,
   battery-saver modes, browser vendors throttling push.
3. **Tier 3 features** (calls, stories, bots, translation hooks): no availability or
   latency commitment whatsoever.
4. **Force majeure at the human layer**: the Host hospitalized, natural disaster at
   the VPS region, upstream legal action. The deputy arrangement (§8.3) is the only
   mitigation on offer.
5. **User-initiated data loss**: delete for everyone, account deletion after its grace
   period (F-SET-4), auto-delete timers (F-CHAT-12) doing exactly what was configured.
   Backups are for disasters, not undo.
6. **Experimental/beta flags**: features explicitly announced as beta in
   `#pigeon-status` carry no SLO until the announcement says otherwise.

---

## 11. Reporting & Monthly SLO Review

### 11.1 Grafana "SLO Overview" dashboard (continuous)

One dashboard, pinned as the Grafana home, panels in this order:

| # | Panel | Source |
|---|---|---|
| 1 | Tier-1 error budget remaining (gauge, minutes of 216) + budget state (Green/Yellow/Red) | SLI-1 recording rules |
| 2 | 30-day availability % with maintenance exclusions shaded | SLI-1 |
| 3 | Delivery latency p50/p95 (probe) + render delay p95 (RUM) vs 400/100 ms lines | SLI-2 |
| 4 | WS connect success % + resync p95 (probe vs RUM overlaid) | SLI-3, SLI-4 |
| 5 | Upload success %, push attempt success %, search success/latency | SLI-5, SLI-6, SLI-8 |
| 6 | RUM cold-load p75 + last Lighthouse score | SLI-7 |
| 7 | Backup age per kind (hours, red line at 30) | SLI-9 |
| 8 | Guardrail strip: 5xx ratio, fan-out p95, queue depths, disk, cert expiry | §5.1 |
| 9 | Deploy + incident annotations timeline | CI webhook + manual |

### 11.2 Monthly SLO review (first Sunday of each month, ~30 min)

The Host runs it; any interested friend may join. Fixed agenda:

1. Read each SLI vs its SLO for the closed calendar month and the current 30-day
   window; record pass/fail in the review log (a table in the ops repo).
2. Error budget: minutes spent, attribution split (self-inflicted / provider /
   unknown), resulting budget state and any freeze decision (§6.3).
3. Incidents: count by SEV, mean time-to-respond vs §8.2 targets, and the KPI
   **"alert-before-friend" ratio** — the fraction of incidents detected by monitoring
   before a user reported them (target: > 80%).
4. Postmortem follow-ups: review open `reliability` items; anything older than 2
   review cycles gets escalated to the top of the queue or explicitly closed as
   won't-fix.
5. Latency SLO breaches → performance tickets (§6.4).
6. Quarterly extras (Jan/Apr/Jul/Oct): restore-drill results (§9.1); dependency review
   (§10.1, incl. the provider-migration counter).
7. Publish a 5-line summary to `#pigeon-status`:

```
Pigeon reliability — June 2026
Availability: 99.71% (budget used: 125/216 min, state: Green)
Delivery p95: 212 ms | Resync p95: 1.9 s | Uploads: 99.6% | Cold load p75: 1.8 s
Incidents: 1×SEV2 (June 14, Postgres OOM, 41 min, postmortem linked)
Next maintenance: Sun July 5, 03:00–05:00 UTC (Postgres minor upgrade)
```

### 11.3 Review artifacts

The review log, postmortems, and drill records live in the ops repo alongside the
alert rules, so `docs/12-test-plan.md` TCs verifying NFRs (e.g. `TC-MSG-*` latency
tests, backup-restore TCs) can cite real historical evidence, and future SLO
renegotiation (v0.2 of this doc) is grounded in a year of data rather than vibes.

---

## 12. Traceability

| This doc | Anchors to | Verified by |
|---|---|---|
| SLI-1 | NFR-1 (`docs/00-foundation.md` §7, `docs/02-srs.md`) | `docs/12-test-plan.md` availability/chaos TCs |
| SLI-2 | NFR-2 | probe in production + latency TCs |
| SLI-4 | NFR-3, WS reconnect flow (`docs/09-api-realtime.md` `sync.state` + `after_seq` backfill) | reconnect drill TCs |
| SLI-5 | NFR-4, upload flow (`docs/08-api-rest.md` `/media` endpoints, F-MEDIA-5) | upload failure-injection TCs |
| SLI-6 | F-NOTIF-1, push architecture (`docs/05-hld.md`) | push dispatch TCs |
| SLI-7 | NFR-6, PWA shell (F-SET-2) | Lighthouse CI job |
| SLI-9, §9 | NFR-5 | quarterly restore drills (§9.1) |
| §7 SLA | D5 single-instance deviation (`docs/00-foundation.md` §2) | — |
| §8 severities | ops runbooks (`docs/13-deployment-ops.md`) | incident drill (annual, optional) |

---

## 13. Open Questions

1. **`POST /rum` and ops-plane endpoints vs canonical REST roots.** Foundation §6.2
   fixes the canonical top-level `/api/v1` resource roots for doc 08/openapi.yaml, and
   `/rum`, `/healthz`, `/readyz`, `/metrics` are not among them. This doc deliberately
   places them *outside* `/api/v1` as operational endpoints excluded from the OpenAPI
   surface. Requesting confirmation from the doc 08 owner (and a one-line foundation
   note in a future v0.2) that ops-plane paths are exempt from §6.2.
2. **Error-budget figure phrasing.** Foundation §7 states "≈ 3 h 39 m/month"
   (average calendar month); the operative 30-day rolling window used for all alerting
   here yields 216 min (3 h 36 m). Both derive from the same 0.5%; suggest foundation
   v0.2 states the window explicitly to avoid future drift.
3. **Canary accounts are ordinary users.** `@pigeon_probe_a/b` will appear in user
   lookup (F-USER-7) and count toward instance membership. Foundation's `users` entity
   has no system/hidden flag. Options: accept two visible robot friends (current
   plan), or request an `is_system` exclusion flag via change request to foundation §4
   / `docs/07-erd.md`.
4. **SLI-6 threshold (≥ 98%).** Chosen without production data on browser push-service
   rejection rates at our volume; revisit after 3 months of `pigeon_push_send_total`
   history — it may be safely tightened to 99%.
5. **NFR-6 "4G" in RUM.** Real-user cold-load p75 mixes networks; the Network
   Information API (`navigator.connection.effectiveType`) could label beacons but is
   unsupported in Safari/Firefox. Current stance: all-network RUM p75 as the continuous
   proxy + monthly throttled Lighthouse as canonical evidence. Confirm doc 12 tests
   NFR-6 the same way.
6. **Interim `#pigeon-status` channel before P1.** Channels (F-CHAN-1) ship in P1, but
   the SLA needs an announcement venue at P0 launch. Interim plan is a designated
   group chat; confirm in `docs/14-roadmap.md` that the migration to a real channel is
   a P1 milestone task.

---

*End of SLA, SLOs & Error Budgets v0.1.*
