# Deployment & Operations Runbook

| Field   | Value  |
|---------|--------|
| Version | 0.1    |
| Status  | Draft  |
| Date    | 2026-07-03 |
| Product | Pigeon |

This document owns the deployment topology, Docker Compose stack, configuration and
secrets provisioning, CI/CD, migrations, backup/restore mechanics, monitoring wiring,
and the operational runbooks for Pigeon. It implements **NFR-5** (nightly backups,
RPO 24 h, RTO 4 h) and the measurement/alerting infrastructure specified in
[docs/10-sla-slo.md](10-sla-slo.md). Security controls referenced here are owned by
[docs/11-security.md](11-security.md); the architecture context is
[docs/05-hld.md](05-hld.md) §10.

---

## Table of Contents

1. [Environment Topology](#1-environment-topology)
2. [Docker Compose Service Inventory](#2-docker-compose-service-inventory)
3. [Caddy Configuration](#3-caddy-configuration)
4. [Configuration Management](#4-configuration-management)
5. [CI/CD Pipeline](#5-cicd-pipeline)
6. [Database Migrations Runbook](#6-database-migrations-runbook)
7. [Backup & Restore](#7-backup--restore)
8. [Monitoring & Alerting](#8-monitoring--alerting)
9. [Log Management](#9-log-management)
10. [Runbooks](#10-runbooks)
11. [Capacity Planning](#11-capacity-planning)
12. [Upgrade Procedures](#12-upgrade-procedures)
13. [Security Operations](#13-security-operations)
14. [Postmortem Template](#14-postmortem-template)
15. [Open Questions](#15-open-questions)

---

## 1. Environment Topology

### 1.1 Environments

| Environment | Where | Size | Purpose | Data |
|---|---|---|---|---|
| **prod** | Dedicated VPS | 8 vCPU / 16 GB RAM / 40 GB root disk + **1 TB data volume** (per [docs/07-erd.md](07-erd.md) §8) | The one real instance for ~30 friends | Real user data; encrypted at rest (LUKS2, docs/11 §6.1) |
| **staging** (optional, recommended from P1) | Second small VPS | 2 vCPU / 4 GB / 80 GB | Pre-prod soak for risky upgrades (Postgres major, Node major), nightly OWASP ZAP target (docs/11 §13) | Synthetic seed data only — never a prod copy with real messages |
| **dev** | Developer laptop | any | Day-to-day development | `compose.dev.yml` runs postgres/redis/minio/mailpit; app runs via `npm run dev` (Vite proxy to `localhost:3000`); no Caddy, no TLS |

Staging runs the identical Compose file with a `staging.env` (smaller limits,
`PUBLIC_ORIGIN=https://staging.pigeon.example`, no offsite backups, no paging — alerts
go to a separate muted ntfy topic). If budget rules out a second VPS, staging is skipped
and risky upgrades rehearse on the quarterly-drill scratch VM instead (§7.4).

### 1.2 Production host layout

| Item | Decision |
|---|---|
| OS | Ubuntu 24.04 LTS, unattended-upgrades enabled for security patches (§13.1) |
| Users | `root` (console only), `ops` (Host + deputy, sudo, SSH key-only), `deploy` (no shell; `authorized_keys` forced command `/opt/pigeon/bin/deploy.sh`, docker group) |
| Data volume | 1 TB block volume, **LUKS2 (aes-xts-plain64)**, mounted at `/data` (docs/11 §6.1). Key file on root disk + passphrase in the operator's password manager |
| Directory layout | `/opt/pigeon/` (compose.yml, `.env`, `versions.env`, `bin/`), `/data/pigeon/{pg_data,redis_data,minio_data,prometheus,loki,grafana,caddy,uptime_kuma,backup_staging,textfile_metrics}` |
| Firewall (ufw) | Default deny inbound. Allow: `22/tcp` (rate-limited, see §13.3), `80/tcp`, `443/tcp`, `443/udp` (HTTP/3); P2 adds `7881/tcp` + `7882/udp` (LiveKit). **Nothing else** — Postgres/Redis/MinIO/Grafana are never exposed (docs/11 §5.1) |
| Docker | Engine 27.x, Compose v2, `live-restore: true`, log driver `json-file` (rotated `10m`×3; Promtail tails via Docker SD) |
| Clock | `systemd-timesyncd` (NTP). Backup cron and `seq`-adjacent timestamps depend on sane clocks |

### 1.3 Deployment diagram

```mermaid
flowchart TB
    USERS(("~30 browsers<br/>(PWA)")) -- "443 HTTPS/WSS" --> CADDY
    GH["GitHub Actions<br/>CI/CD"] -- "SSH (deploy user,<br/>forced command)" --> HOSTV
    NTFY["ntfy.sh topic<br/>(off-instance)"] --> PHONE["Host's phone"]
    UPPTIME["Upptime status page<br/>(GitHub Pages, off-instance)"] -- "polls /healthz" --> CADDY

    subgraph HOSTV["prod VPS — 8 vCPU / 16 GB / 1 TB data volume (LUKS2)"]
        CADDY["caddy<br/>TLS, SPA, proxy"]
        API["api (NestJS)<br/>REST + Socket.IO WS<br/>PIGEON_ROLE=api"]
        WORKER["worker (NestJS)<br/>BullMQ consumers<br/>PIGEON_ROLE=worker"]
        MIGRATE["migrate (one-shot)<br/>prisma migrate deploy"]
        PG[("postgres:16<br/>/data pg_data")]
        REDIS[("redis:7 AOF<br/>/data redis_data")]
        MINIO[("minio<br/>/data minio_data")]
        LK["livekit (P2)<br/>7881/tcp 7882/udp"]
        OBS["prometheus · alertmanager · grafana<br/>loki · promtail · exporters<br/>pigeon-probe · uptime-kuma"]
        BK["backup (supercronic)<br/>pg_dump + mc mirror + restic"]
        CADDY --> API
        CADDY --> MINIO
        MIGRATE --> PG
        API --> PG & REDIS & MINIO
        WORKER --> PG & REDIS & MINIO
        BK --> PG & MINIO
        OBS -.->|scrape /metrics, tail logs| API & WORKER & PG & REDIS & MINIO & CADDY
    end

    WORKER -- "Web Push / SMTP / OG fetch" --> INET(("Internet"))
    BK -- "restic push (AES-256<br/>client-side encrypted)" --> B2[("Backblaze B2<br/>offsite S3 bucket")]
    OBS -- "alerts" --> NTFY
    USERS -. "UDP media (P2)" .-> LK
```

There is **no separate `ws` service in P0**: Socket.IO runs inside the same NestJS
process as REST (`api`, `PIGEON_ROLE=api`), per docs/05-hld.md §3.1. If WS load ever
justifies a split, the same image runs a second container with sticky routing — a
documented non-goal at ~100 concurrent connections.

---

## 2. Docker Compose Service Inventory

One Compose project `pigeon` at `/opt/pigeon/compose.yml`. All images are **pinned by
digest** in `versions.env` (docs/11 §12); tags below are human-readable aliases. All
inter-service traffic stays on the internal `pigeon_net` bridge network; only `caddy`
(and `livekit` in P2) publish host ports. Every container runs `no-new-privileges`,
non-root where the image supports it, and read-only rootfs for `api`, `worker`, `caddy`
(docs/11 §12).

| Service | Image | Host ports | Volumes | Mem limit / CPU limit | Healthcheck | Phase |
|---|---|---|---|---|---|---|
| `caddy` | `ghcr.io/pigeon/pigeon-caddy:sha-<gitsha>` (caddy:2 + Caddyfile + built SPA in `/srv/spa`) | 80, 443/tcp, 443/udp | `/data/pigeon/caddy:/data` (certs) | 256 M / 0.5 | `wget -q --spider http://localhost:2019/metrics` | P0 |
| `api` | `ghcr.io/pigeon/pigeon-app:sha-<gitsha>` (`PIGEON_ROLE=api`) | — (internal 3000, metrics 9091) | tmpfs `/tmp` | 2 G / 4.0 | `wget -q --spider http://localhost:3000/healthz` | P0 |
| `worker` | `ghcr.io/pigeon/pigeon-app:sha-<gitsha>` (`PIGEON_ROLE=worker`) | — (metrics 9091) | tmpfs `/tmp` (ffmpeg scratch, 2 G) | 3 G / 4.0 | `node dist/healthcheck.js` (Redis ping + queue heartbeat) | P0 |
| `migrate` | `ghcr.io/pigeon/pigeon-app:sha-<gitsha>` (one-shot, profile `deploy`) | — | — | 512 M / 1.0 | n/a (exit 0 = success; gates `api` via `service_completed_successfully`) | P0 |
| `postgres` | `postgres:16` | — (internal 5432) | `/data/pigeon/pg_data:/var/lib/postgresql/data` | 6 G / 4.0 (`shared_buffers=4GB`, `effective_cache_size=8GB`, `max_connections=60`) | `pg_isready -U pigeon` | P0 |
| `redis` | `redis:7` (`--appendonly yes --appendfsync everysec --maxmemory 768mb --maxmemory-policy noeviction --requirepass …`) | — (internal 6379) | `/data/pigeon/redis_data:/data` | 1 G / 1.0 | `redis-cli -a $REDIS_PASSWORD ping` | P0 |
| `minio` | `minio/minio:RELEASE.<pinned>` (SSE-S3 via `MINIO_KMS_SECRET_KEY`) | — (internal 9000) | `/data/pigeon/minio_data:/data` | 1.5 G / 2.0 | `curl -f http://localhost:9000/minio/health/live` | P0 |
| `livekit` | `livekit/livekit-server:<pinned>` | 7881/tcp, **7882/udp (single-port UDP mux)**; signal WS proxied by Caddy | — | 1 G / 2.0 | `wget -q --spider http://localhost:7880/` | P2 |
| `prometheus` | `prom/prometheus:<pinned>` (`--storage.tsdb.retention.time=90d --storage.tsdb.retention.size=15GB`) | — (internal 9090) | `/data/pigeon/prometheus:/prometheus` | 1 G / 1.0 | `wget -q --spider http://localhost:9090/-/healthy` | P0 |
| `alertmanager` | `prom/alertmanager:<pinned>` | — (internal 9093) | small state vol | 128 M / 0.2 | `wget -q --spider http://localhost:9093/-/healthy` | P0 |
| `grafana` | `grafana/grafana:<pinned>` | — (internal 3001→3000; **SSH tunnel only**, docs/11 §11) | `/data/pigeon/grafana:/var/lib/grafana` | 512 M / 1.0 | `curl -f http://localhost:3000/api/health` | P0 |
| `loki` | `grafana/loki:<pinned>` (retention 90 d, §9) | — (internal 3100) | `/data/pigeon/loki:/loki` | 1 G / 1.0 | `wget -q --spider http://localhost:3100/ready` | P0 |
| `promtail` | `grafana/promtail:<pinned>` | — | `/var/lib/docker/containers:ro`, `/var/run/docker.sock:ro` | 256 M / 0.5 | promtail `/ready` | P0 |
| `node-exporter` | `prom/node-exporter:<pinned>` (+ `--collector.textfile.directory=/textfile`) | — (internal 9100) | `/:/host:ro,rslave`, `/data/pigeon/textfile_metrics:/textfile:ro` | 64 M / 0.2 | port probe | P0 |
| `postgres-exporter` | `prometheuscommunity/postgres-exporter:<pinned>` | — (internal 9187) | — | 64 M / 0.2 | port probe | P0 |
| `redis-exporter` | `oliver006/redis_exporter:<pinned>` | — (internal 9121) | — | 64 M / 0.2 | port probe | P0 |
| `blackbox-exporter` | `prom/blackbox-exporter:<pinned>` (probes `api:3000/readyz` every 15 s + `https://pigeon.example` for cert expiry, docs/10 §3.1) | — (internal 9115) | — | 64 M / 0.2 | port probe | P0 |
| `pigeon-probe` | `ghcr.io/pigeon/pigeon-probe:sha-<gitsha>` (2 canary clients, docs/10 §3.2) | — (internal 9464 metrics) | — | 128 M / 0.5 | `/metrics` probe | P0 |
| `uptime-kuma` | `louislam/uptime-kuma:<pinned>` | — (internal 3002; SSH tunnel only) | `/data/pigeon/uptime_kuma:/app/data` | 256 M / 0.5 | built-in `/` probe | P0 (optional) |
| `backup` | `ghcr.io/pigeon/pigeon-ops:sha-<gitsha>` (alpine + postgresql16-client + `mc` + restic + supercronic; runs §7 jobs) | — | `/data/pigeon/backup_staging:/staging`, `/data/pigeon/textfile_metrics:/textfile` | 512 M / 1.0 | supercronic process check | P0 |

Notes:

- **`web` is not a service**: the built SPA is baked into the `pigeon-caddy` image at
  CI time and served by Caddy as static files. One deployable artifact per release for
  the frontend, same `sha-<gitsha>` tag as the backend — no asset/API version skew.
- **Role of `uptime-kuma`**: internal convenience monitor for dependencies Prometheus
  does not probe (SMTP reachability, offsite B2 endpoint, ntfy.sh itself). The *public*
  status page is **Upptime** on GitHub Pages (docs/10 §7.3) because an on-VPS monitor
  cannot report the VPS being dead. Uptime-kuma is optional and may be dropped if RAM
  gets tight.
- **Memory oversubscription is deliberate**: limits sum to ~19 G on a 16 G host. Limits
  are ceilings, not reservations; postgres/worker/api never peak simultaneously at our
  scale. Reservations are set only for postgres (4 G) and api (1 G). OOM-kill order is
  tuned via `oom_score_adj` so postgres dies last.
- **Startup ordering** (Compose `depends_on` with conditions):
  `postgres`+`redis`+`minio` (healthy) → `migrate` (completed successfully) → `api`
  (healthy) → `worker` → `caddy`. Observability services are order-independent.
- **Restart policy**: `restart: unless-stopped` everywhere except `migrate` (`no`).

---

## 3. Caddy Configuration

Caddy terminates TLS for `pigeon.example` (app + API + WS) and `media.pigeon.example`
(presigned MinIO traffic, matching `MINIO_PUBLIC_ENDPOINT` in the TSD §17 config).
Certificates via Let's Encrypt ACME with automatic ZeroSSL fallback; TLS 1.3 preferred,
1.2 minimum; ECDSA P-256 (docs/11 §5.1). Port 80 exists only for ACME + 301 redirect.

```text
# /etc/caddy/Caddyfile (baked into pigeon-caddy image)
{
    email admin@pigeon.example
    servers { metrics }          # exposes :2019 admin/metrics, internal network only
}

pigeon.example {
    encode zstd gzip

    header {
        Strict-Transport-Security "max-age=63072000; includeSubDomains; preload"
        Content-Security-Policy "default-src 'self'; script-src 'self'; style-src 'self'; img-src 'self' blob: data:; media-src 'self' blob:; connect-src 'self' wss://pigeon.example; worker-src 'self'; font-src 'self'; object-src 'none'; base-uri 'none'; form-action 'self'; frame-ancestors 'none'; upgrade-insecure-requests"
        X-Content-Type-Options nosniff
        X-Frame-Options DENY
        Referrer-Policy same-origin
        Permissions-Policy "camera=(self), microphone=(self), display-capture=(self), geolocation=(self), payment=(), usb=()"
        Cross-Origin-Opener-Policy same-origin
        Cross-Origin-Resource-Policy same-origin
        -Server
    }

    @backend path /api/* /ws /ws/* /healthz /rum
    reverse_proxy @backend api:3000     # WebSocket upgrade handled automatically

    handle_path /assets/* {
        root * /srv/spa/assets
        header Cache-Control "public, max-age=31536000, immutable"
        file_server
    }
    handle {
        root * /srv/spa
        header /index.html Cache-Control "no-cache"
        try_files {path} /index.html    # SPA fallback
        file_server
    }
}

media.pigeon.example {
    header {
        Strict-Transport-Security "max-age=63072000; includeSubDomains; preload"
        Content-Security-Policy "default-src 'none'; sandbox"   # neutralizes HTML-ish uploads
        X-Content-Type-Options nosniff
        Cross-Origin-Resource-Policy same-site
        -Server
    }
    reverse_proxy minio:9000            # presigned GET/PUT only; MinIO validates signatures
}
```

Binding decisions:

- The exact security header values are **copied from docs/11 §5.2** and must track that
  document; header changes land there first.
- `/metrics`, `/readyz`, Grafana, Prometheus, Loki, uptime-kuma are **not** routed by
  Caddy. `/readyz` is probed internally by blackbox-exporter; UI access to
  Grafana/uptime-kuma is via SSH tunnel (`ssh -L 3001:localhost:3001 ops@vps`) per
  docs/11 §11.
- `/healthz` is public (Upptime + external checks) and returns
  `{"status":"ok","build_sha":"<gitsha>"}` — the running-version probe used by
  `deploy.sh` (§5.3) and docs/11 §2.6(R).
- Socket.IO path is `/ws` (foundation §6.3); Caddy needs no special WS config beyond
  `reverse_proxy` (upgrade headers pass through automatically).
- `status.pigeon.example` is a DNS CNAME to GitHub Pages (Upptime) — never touches
  the VPS.

---

## 4. Configuration Management

### 4.1 Principles

- **Single `.env` file** at `/opt/pigeon/.env`, mode `0600`, root-owned, rendered at
  deploy time by `sops -d secrets/production.env.sops` (age-encrypted in the private
  repo; two recipients: operator key + printed offline recovery key — docs/11 §6.2).
  CI never holds production secrets. We deliberately do **not** use Docker
  swarm-style secrets: Compose file-based secrets add mounts without adding a real
  security boundary on a single-operator host, and the sops flow already provides
  encrypted-at-rest source control + audited changes. (Recorded as a deviation from
  early drafts; see Open Questions.)
- Compose maps variables **per service** via `env_file` + explicit `environment:`
  allowlists — `api` does not receive the MinIO root key; `worker` does not receive
  the JWT signing secret (docs/11 §6.2).
- App-level variables are **owned by docs/06-tsd.md §17** (zod-validated at boot;
  invalid env crashes the process). The table below reproduces them for one-page ops
  reference; on any conflict the TSD wins.

### 4.2 Application variables (from TSD §17, verbatim)

| Env var | Default / example | Secret | Consumer |
|---|---|---|---|
| `NODE_ENV` | `production` | | api, worker |
| `PIGEON_ROLE` | `api` \| `worker` \| `all` | | api, worker, migrate |
| `PORT` | `3000` | | api |
| `PUBLIC_ORIGIN` | `https://pigeon.example` | | api, worker |
| `DATABASE_URL` | `postgres://pigeon:…@postgres:5432/pigeon` | ✔ | api, worker, migrate |
| `PG_POOL_SIZE` | `20` (api) / `10` (worker) | | api, worker |
| `REDIS_URL` | `redis://:…@redis:6379/0` | ✔ | api, worker |
| `JWT_ACCESS_SECRET` | 256-bit base64 | ✔ | api only |
| `JWT_ACCESS_TTL` | `900` | | api |
| `REFRESH_TOKEN_TTL` | `2592000` | | api |
| `MINIO_ENDPOINT` | `http://minio:9000` | | api, worker |
| `MINIO_PUBLIC_ENDPOINT` | `https://media.pigeon.example` | | api |
| `MINIO_ACCESS_KEY` / `MINIO_SECRET_KEY` | — (service account, not root) | ✔ | api, worker |
| `MEDIA_BUCKET` | `pigeon-media` | | api, worker |
| `PRESIGN_PUT_TTL` / `PRESIGN_GET_TTL` | `3600` / `600` | | api |
| `VAPID_PUBLIC_KEY` / `VAPID_PRIVATE_KEY` | — | ✔ (private) | worker (push), api (public key) |
| `VAPID_SUBJECT` | `mailto:admin@pigeon.example` | | worker |
| `SMTP_URL` | `smtps://user:pass@smtp:465` | ✔ | api |
| `EMAIL_FROM` | `Pigeon <no-reply@pigeon.example>` | | api |
| `LINKPREVIEW_TIMEOUT_MS` / `LINKPREVIEW_MAX_BYTES` | `5000` / `1048576` | | worker |
| `AV_SCAN_CMD` / `AV_FAIL_MODE` | unset / `open` | | worker |
| `LIVEKIT_URL` / `LIVEKIT_API_KEY` / `LIVEKIT_API_SECRET` | — (P2) | ✔ | api |
| `METRICS_PORT` | `9091` | | api, worker |
| `LOG_LEVEL` | `info` | | api, worker |

### 4.3 Ops/infrastructure variables (owned by this document)

| Env var | Default / example | Secret | Consumer |
|---|---|---|---|
| `APP_TAG` | `sha-1a2b3c4` (also recorded with digest in `versions.env`) | | compose interpolation |
| `POSTGRES_USER` / `POSTGRES_DB` | `pigeon` / `pigeon` | | postgres |
| `POSTGRES_PASSWORD` | — (rotates 180 d, docs/11 §6.2) | ✔ | postgres, exporters |
| `REDIS_PASSWORD` | — (rotates 180 d) | ✔ | redis, redis-exporter |
| `MINIO_ROOT_USER` / `MINIO_ROOT_PASSWORD` | — | ✔ | minio, backup |
| `MINIO_KMS_SECRET_KEY` | — (SSE-S3 master key; rotate on compromise only) | ✔ | minio |
| `GF_SECURITY_ADMIN_USER` / `GF_SECURITY_ADMIN_PASSWORD` | `host` / — | ✔ | grafana |
| `LOKI_RETENTION_PERIOD` | `2160h` (90 d, §9) | | loki |
| `RESTIC_REPOSITORY` | `s3:s3.us-west-004.backblazeb2.com/pigeon-backup` | | backup |
| `RESTIC_PASSWORD` | — (rotate = new repo + full reseed) | ✔ | backup |
| `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY` | — (B2 key, bucket-scoped, append-mostly) | ✔ | backup |
| `NTFY_URL` | `https://ntfy.sh/<random-40-char-topic>` (topic name is the secret) | ✔ | alertmanager |
| `HEALTHCHECKS_URL` | `https://hc-ping.com/<uuid>` (dead-man's switch, §8.4) | ✔ | alertmanager, backup |
| `PROBE_A_PASSWORD` / `PROBE_B_PASSWORD` | — (canary accounts `@pigeon_probe_a/b`) | ✔ | pigeon-probe |
| `GRAFANA_ANNOTATION_TOKEN` | — (service-account token; deploy annotations) | ✔ | deploy.sh, CI |

Change procedure: edit `secrets/production.env.sops` in the private repo (PR + review),
deploy renders it; for secret rotation follow the schedule table in docs/11 §6.2.
After any `.env` change: `docker compose up -d` (Compose recreates only services whose
environment changed).

---

## 5. CI/CD Pipeline

### 5.1 Pipeline stages (GitHub Actions)

```mermaid
flowchart LR
    PR["PR / push to main"] --> LINT["lint<br/>(eslint + prettier check)"]
    LINT --> TC["typecheck<br/>(tsc --noEmit, web + server)"]
    TC --> UNIT["unit tests<br/>(vitest/jest)"]
    UNIT --> INT["integration tests<br/>(services: postgres:16,<br/>redis:7, minio)"]
    INT --> SEC["security gates<br/>npm audit + osv-scanner<br/>gitleaks + semgrep"]
    SEC --> BUILD["build images<br/>pigeon-app · pigeon-caddy<br/>pigeon-probe · pigeon-ops"]
    BUILD --> TRIVY["trivy scan<br/>(fail on critical)"]
    TRIVY --> PUSH["push GHCR<br/>tag sha-gitsha,<br/>digest recorded"]
    PUSH --> GATE{"main branch +<br/>environment approval<br/>(operator)"}
    GATE -->|approved| DEPLOY["deploy job<br/>ssh deploy@vps deploy.sh sha-gitsha"]
    DEPLOY --> VERIFY["verify /healthz build_sha<br/>+ smoke probe"]
    VERIFY -->|failure| RB["automatic rollback<br/>to previous tag"]
```

| Stage | Details |
|---|---|
| Triggers | PRs run through `trivy`; only `main` reaches `deploy`, and it requires the GitHub *environment* `production` with the operator as required reviewer (docs/11 §2.6) |
| Integration services | Job containers `postgres:16`, `redis:7`, `minio` — the same pinned digests as prod; migrations run from scratch each job (validates the forward-only chain end-to-end, §6) plus against a seeded ~3 M-row dataset for the < 60 s rule (docs/07 §9) |
| Images | `pigeon-app` (api/worker/migrate), `pigeon-caddy` (Caddy + SPA), `pigeon-probe`, `pigeon-ops`. All tagged `sha-<gitsha>`; digests written to `versions.env` artifact |
| Supply chain | Actions pinned to commit SHA; `npm ci` only; `ignore-scripts=true`; base images pinned by digest, bumped by Renovate (docs/11 §12) |
| Secrets in CI | Only the deploy SSH private key (environment-scoped) and `GRAFANA_ANNOTATION_TOKEN`. No production `.env` values ever (docs/11 §6.2) |

### 5.2 Deploy job

The deploy job SSHes as `deploy` (forced command; the argument is the only input):

```text
deploy.sh <new_tag>                       # /opt/pigeon/bin/deploy.sh, idempotent
 1. CUR=$(grep APP_TAG /opt/pigeon/versions.env)         # remember rollback target
 2. echo "APP_TAG=<new_tag>" > versions.env.next; verify GHCR digest matches CI manifest
 3. docker compose pull                                   # fetch new images by digest
 4. docker compose run --rm migrate                       # prisma migrate deploy (§6)
    - non-zero exit → abort deploy, keep CUR, page via ntfy (deploy never half-applies)
 5. mv versions.env.next versions.env && docker compose up -d
 6. Wait ≤120 s for: api healthy AND /healthz returns build_sha == <new_tag>
 7. Smoke: pigeon-probe forced cycle (send + receive ≤ 5 s)
 8. Success → POST Grafana annotation "deploy <new_tag>" (docs/10 §6.4)
    Failure → automatic rollback: restore APP_TAG=$CUR, compose up -d, verify, page
```

Expected downtime per deploy: **15–45 s** (api restart + healthcheck), inside the
NFR-1 budget (docs/10 §6.1 prices a bad-deploy-plus-rollback at ~12 min). Deploys are
allowed any time in budget state Green; Yellow/Red states restrict deploys per
docs/10 §6.3.

### 5.3 Rollback policy

- **Rollback = previous image tag.** `versions.env` history (git-committed in the ops
  repo) lists every deployed tag; `deploy.sh --rollback` re-deploys the previous entry.
- **Migrations are never rolled back** — the schema is forward-only additive (§6), so
  version N−1 code runs correctly against version N schema. This is the invariant that
  makes tag-only rollback safe; it is CI-enforced (a compatibility job boots the
  previous image against the migrated schema).
- If a migration itself corrupted data (not just failed), rollback is **restore from
  backup** (RB-03) — the disaster path, not the deploy path.

---

## 6. Database Migrations Runbook

Tooling and policy are owned by [docs/07-erd.md](07-erd.md) §9 (Prisma 5,
`prisma migrate deploy`, plain-SQL migrations). Operational rules:

| Rule | Value |
|---|---|
| When | One-shot `migrate` service, after `pull`, **before** the new `api` starts (§5.2 step 4); the app refuses to boot with pending migrations |
| Direction | **Forward-only.** No down migrations exist. A bad migration is corrected by a new forward migration |
| Shape | Additive-first: add nullable column → backfill → constrain; enum values only added; no renames (add + dual-write + drop later); each migration one transaction, < 60 s at docs/07 §8 volumes |
| Verification | `migrate` exits 0 and logs applied migration names; `docker compose run --rm migrate npx prisma migrate status` shows `Database schema is up to date` |
| Manual run | `docker compose run --rm migrate` (same command CI uses — never run prisma from a laptop against prod) |

**If a migration fails mid-deploy:**

1. `deploy.sh` has already aborted; old images still serve traffic against the old
   schema — **users are unaffected**. Because each migration is transactional, a failed
   migration leaves no partial DDL.
2. Read the `migrate` container logs (`docker compose logs migrate`); identify the
   failing migration file.
3. If the failure is environmental (lock timeout from a long-running query, disk):
   clear the cause and re-run `docker compose run --rm migrate` — `prisma migrate
   deploy` is idempotent and resumes at the failed migration.
4. If the migration SQL itself is wrong: mark it rolled back
   (`npx prisma migrate resolve --rolled-back <name>`), write a corrected **new**
   migration on a branch, land it through CI, redeploy. Do not hand-edit the applied
   migration history.
5. If data was mutated incorrectly before the failure (only possible for multi-step
   backfills that were wrongly split across migrations — itself a policy violation):
   treat as SEV2, decide between forward-fix SQL and RB-03 restore within 30 min.

---

## 7. Backup & Restore

Implements NFR-5 (**nightly, RPO 24 h, RTO 4 h**); commitments and verification duties
are owned by docs/10 §9, mechanics live here. All settings below satisfy docs/11 §6.4
and §2.7.

### 7.1 What is backed up

| Data | Method | Notes |
|---|---|---|
| PostgreSQL (all 32 entities incl. `audit_logs`) | Nightly `pg_dump -Fc` (custom format, parallel-restorable) | ~1.5–3.5 GB, < 5 min at 5-year volumes (docs/07 §8.2) |
| MinIO `pigeon-media` bucket | `mc mirror --remove` to `/staging/minio/` then restic snapshot | Object-level mirror; SSE-decrypted content re-encrypted client-side by restic |
| Config & secrets bundle | `/opt/pigeon/{compose.yml,versions.env,Caddyfile}` + sops file reference | The sops-encrypted secrets stay in the git repo; the bundle records *which* commit |
| Redis | **Not backed up.** | AOF survives restarts; content (presence, rate limits, queues) is reconstructable and worthless at RPO 24 h (see RB-07) |
| Prometheus / Loki | **Excluded** | Operational, not user-critical (docs/11 §6.4) |

### 7.2 Nightly job (backup container, supercronic, 02:00 UTC — docs/10 §9)

```text
02:00  backup.sh
  1. pg_dump -Fc -h postgres -U pigeon pigeon > /staging/pg/pigeon-$(date -u +%F).dump
  2. Verify: pg_restore --list <dump> succeeds AND dump size within ±50% of 7-day mean
  3. mc mirror --remove minio/pigeon-media /staging/minio/
  4. Verify: object count delta vs `attachments` row count within tolerance (±1%)
  5. restic backup /staging --tag nightly          # client-side AES-256, dedup
  6. restic forget --keep-daily 7 --keep-weekly 4 --keep-monthly 6 --prune
  7. On full success ONLY: write textfile metrics
       pigeon_backup_last_success_timestamp_seconds{kind="postgres"}  <now>
       pigeon_backup_last_success_timestamp_seconds{kind="minio"}     <now>
     and curl $HEALTHCHECKS_URL (dead-man's switch ping)
Sunday 04:00  restic check --read-data-subset=10%   # weekly integrity read (docs/11 §2.7)
```

| Parameter | Value |
|---|---|
| Offsite target | Backblaze B2, S3-compatible bucket `pigeon-backup`, **different provider + region than the VPS**, object-lock/versioning enabled |
| Credentials | Bucket-scoped, append-mostly key; not stored in plaintext on the VPS outside the rendered `.env` (docs/11 §2.7) |
| Encryption | restic AES-256 client-side; provider sees ciphertext only |
| Retention | **7 daily + 4 weekly + 6 monthly** snapshots (superset of the docs/10 §9 minimum of 3 monthly; see Open Questions) |
| Freshness SLO | Backup age ≤ 30 h always (SLI-9); breach pages immediately at any hour and is an automatic SEV2 (docs/10 §8.1) |

### 7.3 RESTORE procedure (RB-03, the authoritative copy)

Preconditions: a healthy target machine (the repaired VPS or a fresh one built per
§1.2), the restic repo password + B2 credentials, and the age recovery key (all held by
the Host and the deputy — docs/10 §8.3). RTO 4 h starts when recovery starts.

1. **Declare** SEV1, note the time, post to `#pigeon-status` fallback channel
   (docs/10 §7.3). Enable maintenance flag if any stack is half-alive (RB-12).
2. **Provision** the host: §1.2 layout (`/opt/pigeon`, `/data` LUKS2 volume, ufw,
   Docker). Restore `/opt/pigeon` from the ops repo; render `.env` via
   `sops -d` with the recovery age key.
3. **Fetch** newest snapshot: `restic restore latest --target /restore`
   (verify: `restic snapshots` shows age < 30 h; if the newest snapshot is suspect —
   e.g. ransomware timing — pick the last known-good by tag/date).
4. **Start data services only**: `docker compose up -d postgres redis minio`.
5. **Restore Postgres** into the empty cluster:
   `pg_restore -h localhost -U pigeon -d pigeon --clean --if-exists -j 4
   /restore/staging/pg/<newest>.dump` (< 15 min at ≤3.5 GB).
6. **Restore media**: `mc mirror /restore/staging/minio/ minio/pigeon-media`.
7. **Verify data** (drill checklist step 1–2, docs/10 §9.1): row counts of `users`,
   `chats`, `messages`, `attachments` in expected range; spot-download 5 media objects
   and checksum.
8. **Migrate if needed**: `docker compose run --rm migrate` (the dump may predate the
   current image's schema).
9. **Start the stack**: `docker compose up -d`; wait for api healthy; run one probe
   cycle; log in as a canary account and fetch the probe chat's last 50 messages.
10. **Repoint DNS** if the IP changed (TTL is kept at 300 s for exactly this moment);
    confirm Caddy issues certs (watch `logs caddy` for ACME success).
11. **Clear maintenance flag**, post recovery notice, record: detection time, recovery
    start, service restored — compute actual RPO/RTO for the postmortem (mandatory,
    SEV1).
12. **Rotate** any credential that touched an untrusted machine during recovery.

### 7.4 Quarterly restore drill (docs/10 §9.1 owns the commitment)

First maintenance window of **January, April, July, October**; runs on scratch
infrastructure (a throwaway cloud VM or the staging VPS) — production stays up.

Checklist (record results in the ops log; summarized at that month's SLO review):

- [ ] Restore latest nightly dump to scratch Postgres; assert row counts for `users`,
      `chats`, `messages`, `attachments` within expected range.
- [ ] Scratch API + scratch MinIO from the object sync; login as canary; fetch probe
      chat's last 50 messages; checksum 5 media objects.
- [ ] Time the full §7.3 sequence; **assert ≤ 4 h** (expect < 1 h at current volumes).
- [ ] Verify `restic check --read-data-subset=10%` passed within the last 8 days.
- [ ] Confirm the deputy can decrypt the sops file and reach the B2 bucket with their
      own credentials (docs/10 §8.3) — tested at least twice a year.
- [ ] Rotate any credential exposed to scratch infrastructure.
- [ ] File follow-ups for anything manual, undocumented, or slower than last quarter.
- [ ] Missed/failed drill → file as SEV3 against the process (docs/10 §9.1).

---

## 8. Monitoring & Alerting

### 8.1 Prometheus scrape targets (15 s interval)

| Target | Metrics of note |
|---|---|
| `api:9091`, `worker:9091` | `http_request_duration_seconds`, `pigeon_ws_handshake_total`, `pigeon_fanout_delay_seconds`, `pigeon_push_*`, `bullmq_queue_waiting` (docs/10 §3.4) |
| `pigeon-probe:9464` | `pigeon_probe_send_total`, `pigeon_probe_e2e_delivery_seconds`, `pigeon_probe_resync_seconds`, `pigeon_probe_ws_connect_total` (docs/10 §3.2) |
| `blackbox-exporter:9115` | `probe_success` for `api:3000/readyz` (every 15 s), `probe_ssl_earliest_cert_expiry` for `https://pigeon.example` |
| `node-exporter:9100` | `node_filesystem_avail_bytes` (root + `/data`), CPU/mem/IO; **textfile**: `pigeon_backup_last_success_timestamp_seconds`, `pigeon_maintenance_active` |
| `postgres-exporter:9187` | `pg_up`, connections, replication-free basics, table bloat |
| `redis-exporter:9121` | `redis_up`, memory, AOF status |
| `minio:9000/minio/v2/metrics/cluster` | disk usage, request errors |
| `caddy:2019` | request counts/latency at the edge, TLS handshakes |
| `loki:3100`, `prometheus:9090`, `alertmanager:9093`, `grafana:3000` | self-monitoring `up` |

### 8.2 Grafana dashboards

| Dashboard | Content |
|---|---|
| **SLO Overview** (home) | Exactly the 9 panels specified in docs/10 §11.1 — budget gauge, availability, latency, resync, upload/push/search, cold load, backup age, guardrail strip, deploy/incident annotations |
| Host | node-exporter: CPU, RAM, `/data` fill %, IO wait, network |
| Postgres | connections vs `max_connections=60`, TPS, slowest queries (pg_stat_statements), autovacuum lag |
| Queues & Workers | `bullmq_queue_waiting`/failed per queue (`media:process`, `push:dispatch`, `preview:fetch`, `maintenance`, …), job duration, ffmpeg concurrency |
| Realtime | connected sockets, handshake results, fan-out delay, typing/read event rates |
| Logs | Loki explore shortcuts: errors by service, auth failures, rate-limit verdicts |

### 8.3 Alert rules (Alertmanager → ntfy.sh topic → Host's phone)

Burn-rate math, windows, and routing priorities are owned by docs/10 §6.2; this table
is the deployed rule set. "Critical" bypasses quiet hours (00:00–08:00 Host-local);
"normal" holds until morning.

| Alert | Condition | Severity / routing | SLO mapping |
|---|---|---|---|
| `PigeonFastBurn` | Tier-1 bad-minute ratio > 14.4× budget over 1 h AND 5 m | **critical**, any hour | SLI-1/SLI-3 (NFR-1) |
| `PigeonSlowBurn` | > 6× budget over 6 h AND 30 m | normal | SLI-1..4 |
| `PigeonTrickle` | > 1× budget over 3 d AND 6 h | Grafana annotation + daily 09:00 digest | all Tier-1 |
| `BackupStale` | `time() - pigeon_backup_last_success_timestamp_seconds > 30*3600` | **critical**, any hour; auto-SEV2 | SLI-9 (NFR-5) |
| `TargetDown` | `up == 0` for postgres/redis/minio/api exporters, 3 m | **critical** | SLI-1 |
| `ReadyzFailing` | `probe_success == 0` for 2 m (blackbox → `/readyz`) | **critical** | SLI-1 |
| `DiskLow` | `/data` free < 30% (warning), < 20% (normal page), < 10% (**critical**; disk > 95% is auto-SEV2 per docs/10 §8.1) | tiered | guardrail (docs/10 §5.1); RB-05 |
| `CertExpirySoon` | `probe_ssl_earliest_cert_expiry - time() < 14d` | normal; < 3 d escalates critical | guardrail; RB-04 |
| `QueueBacklog` | `bullmq_queue_waiting > 100` for 10 m (any queue) | normal | guardrail |
| `PushFailureRate` | push `accepted` ratio < 98% over 6 h | normal (daytime) | SLI-6 |
| `UploadFailureRate` | upload success < 99% over 6 h | normal (daytime) | SLI-5 (NFR-4) |
| `ProbeSilent` | no probe send success for 5 m | **critical** (either app or probe is broken — both matter) | SLI-2 plumbing |
| `MaintenanceFlagStuck` | `pigeon_maintenance_active == 1` for > 4 h | normal | docs/10 §7.2 cap |

### 8.4 Who watches the watchers

- **Dead-man's switch**: an always-firing `Watchdog` alert routes to a
  healthchecks.io check (`HEALTHCHECKS_URL`); if Alertmanager stops pinging for
  15 min, healthchecks.io (off-instance) pushes to the same ntfy topic. Covers
  Prometheus/Alertmanager death and total VPS death.
- **Upptime** polls `https://pigeon.example/healthz` every 5 min from GitHub's
  infrastructure and both updates the public status page and opens a GitHub issue
  (which emails the Host) on failure.
- The backup job pings healthchecks.io on success (§7.2) — a second, independent
  detector for backup silence.

### 8.5 Maintenance mode

`/opt/pigeon/bin/maintenance.sh on|off` writes
`pigeon_maintenance_active 1|0` to the node-exporter textfile directory. While `1`,
SLI-1/SLI-3 recording rules exclude the window (docs/10 §3.4, §7.2 — announced window
only, capped 4 h/month). The script also posts start/stop annotations to Grafana.

---

## 9. Log Management

- **Pipeline**: all containers log JSON to stdout (app uses pino) → Docker json-file →
  Promtail (Docker service discovery, labels: `service`, `level`) → Loki.
- **Retention: 90 days** (`LOKI_RETENTION_PERIOD=2160h`), matching the forensics
  window mandated by docs/11 §6.3/§11 for IP-bearing logs. (The original ops draft
  proposed 14 d; docs/11 owns this number — see Open Questions.) Estimated volume:
  ~300 MB/day raw ≈ 40 MB/day compressed → **< 5 GB** on disk for 90 d.
- **Content rules are owned by docs/11 §11** and enforced in CI (pino redact paths +
  log-schema test): request id, route/event, status, latency, `user_id`, `session_id`,
  IP, sizes, rate-limit verdicts, error `code`s, job ids are logged; message
  content/captions/drafts, passwords, tokens, cookies, TOTP/recovery/invite codes,
  presigned URL query strings, push payloads, `Authorization` headers, and search
  query strings are **never** logged.
- **Access**: Grafana Explore via SSH tunnel only; Loki has no public route (docs/11
  §11). Loki data is excluded from backups (§7.1) — logs are operational and
  disposable; `audit_logs` in Postgres is the durable security record.
- Promtail also tails `/var/log/auth.log` from the host (SSH auth attempts) into a
  `host` stream for §13.3 review.

---

## 10. Runbooks

Every runbook assumes: SSH as `ops`, `cd /opt/pigeon`, and `docker compose` (alias
`dc`). Times in UTC. If a runbook's actions will cause user-visible downtime outside
the Sunday 03:00–05:00 window, announce in `#pigeon-status` first unless data safety
is at risk.

### RB-01 Deploy (manual, when not using CI)

1. Confirm budget state is Green/Yellow (Grafana home) — Red = reliability fixes only
   (docs/10 §6.3).
2. `gh workflow run deploy.yml -f tag=sha-<gitsha>` — always deploy through the
   pipeline so gates and annotations run. Truly-manual fallback:
   `ssh deploy@vps sha-<gitsha>` (the forced command *is* `deploy.sh`).
3. Watch `dc logs -f migrate api` and the SLO Overview dashboard for 10 min.
4. Verify `/healthz` `build_sha`, probe delivery panel, no new 5xx.

### RB-02 Rollback

1. Identify the previous good tag: `git log -2 --oneline versions.env` in the ops repo
   (or `deploy.sh --list`).
2. `ssh deploy@vps -- --rollback` (redeploys previous tag; **never** touches the
   schema — forward-only migrations make old-code-on-new-schema safe, §5.3).
3. Verify as RB-01 step 3–4. Annotate Grafana with the reason.
4. If the bad deploy involved a data-corrupting migration: stop, treat as SEV2, and
   evaluate RB-03 instead. Do not "roll forward" blind fixes at 02:00.

### RB-03 Restore from backup

Follow **§7.3** verbatim. Do not improvise steps 3–8; the drill exists so this page
works at 04:00 under adrenaline.

### RB-04 Certificate failure

Symptoms: `CertExpirySoon` alert, browser TLS errors, Upptime red.

1. `dc logs caddy | grep -i -E "acme|certificate"` — read the actual error.
2. Common causes, in observed-likelihood order:
   - **Port 80 blocked** (ufw edit, provider firewall): `curl -I http://pigeon.example/.well-known/acme-challenge/x` from outside; fix firewall.
   - **DNS broken** (registrar expiry, bad record change): `dig pigeon.example +short` — must return the VPS IP.
   - **Let's Encrypt outage/rate limit**: Caddy retries with backoff and falls back to
     ZeroSSL automatically; usually needs nothing but patience — confirm fallback in
     the log.
   - **Disk full** (cert storage write fails): run RB-05.
3. Force reissue after fixing the cause: `dc exec caddy caddy reload --config
   /etc/caddy/Caddyfile` (or `dc restart caddy` — ~2 s blip).
4. If certs cannot be issued within 1 h and the old cert has expired: this is SEV1
   (docs/10 §8.1). As a stopgap, do **not** disable TLS; fix issuance — every client
   flow assumes HTTPS/WSS.

### RB-05 Disk full / media growth

Symptoms: `DiskLow` alert. MinIO media is the binding consumer (docs/07 §8.2).

1. Locate: `df -h /data /` then `du -sh /data/pigeon/*` — is it MinIO, Postgres WAL,
   Loki, Prometheus, or backup staging?
2. **MinIO** (usual case):
   - Reclaim aborted uploads: `mc rm --incomplete --recursive --force minio/pigeon-media`.
   - Run the orphan GC now instead of waiting for the nightly `maintenance` queue job:
     `dc exec api node dist/cli.js media:gc --dry-run` then without `--dry-run`
     (deletes objects with no `attachments` row and attachments whose message tombstone
     is > 48 h old; job spec in docs/05 §3.3).
   - Check top consumers: `dc exec api node dist/cli.js media:usage --top 10` (per-chat
     bytes; matches F-SET-6 data) — ask heavy chats to enable per-chat auto-delete
     timers (F-CHAT-12) rather than policing content.
3. **Backup staging**: safe to clear between runs: `rm -rf /data/pigeon/backup_staging/*`.
4. **Loki/Prometheus** overrunning caps: verify retention settings took effect;
   `prometheus` has a hard 15 GB size cap.
5. **Postgres**: sudden `pg_wal` growth means a stuck transaction — see RB-06 causes.
6. Still > 80% after cleanup → resize per §11.2. Below 10% free, uploads start failing
   (SEV2): announce degraded media in `#pigeon-status`.

### RB-06 Postgres won't start

1. `dc logs --tail 200 postgres`. Do **not** delete or re-initialize `pg_data` under
   any circumstances.
2. Match the error:

| Log signature | Cause | Action |
|---|---|---|
| `could not write to file ... No space left` | Disk full | RB-05 first, then start |
| `database system was interrupted; last known up at ...` then recovery lines | Unclean shutdown | Normal WAL crash recovery — wait (minutes at our size); do not interrupt |
| `password authentication failed` in dependents, PG itself up | Rotation drift between `.env` consumers | Re-render `.env` via sops, `dc up -d` |
| `database files are incompatible with server` | Image major bumped by accident | Pin image back to `postgres:16` digest in `versions.env`; majors only via §12.2 |
| `invalid checksum in control file` / `PANIC` page corruption | Real corruption | Stop. Copy `pg_data` aside (`cp -a`), then attempt `pg_resetwal` **only on the copy**; if not recoverable in 60 min, declare SEV1 and go to RB-03 — RTO says restore beats forensics |

3. After any recovery: run `dc exec postgres vacuumdb -U pigeon --analyze pigeon`, and
   verify probe traffic + `pg_stat_database` error counters.

### RB-07 Redis flush / loss impact

Redis is rebuildable state (§7.1). If Redis data is lost or you must `FLUSHALL`:

1. Impact inventory: presence snapshots (rebuilt as sockets reconnect), rate-limit
   counters (reset — brief over-permitting, acceptable), brute-force lockout counters
   (reset — watch auth logs for the next hour), Socket.IO adapter state (self-heals),
   **BullMQ queues** (queued-but-unprocessed jobs are gone: pushes, thumbnails,
   link previews, scheduled publishes).
2. `dc restart api worker` (clean re-subscribe + queue re-registration).
3. Repair lost jobs:
   - Attachments stuck in `processing`: `dc exec api node dist/cli.js media:requeue
     --status processing --since 24h` (re-enqueues `media:process`; idempotent by
     UUIDv7 job keys, docs/05 §3.3).
   - Scheduled messages (P1): the `msg:scheduled` delayed jobs are re-seeded at worker
     boot from `messages.scheduled_at IS NOT NULL` — verify with
     `cli.js scheduled:audit`.
   - Lost push jobs are **not** replayed (stale notifications are worse than missed
     ones).
4. Sessions/auth are unaffected (Postgres-backed). Users notice at most a missed
   notification and briefly stale presence.

### RB-08 WS storm / reconnect loop

Symptoms: `pigeon_ws_handshake_total` rate ≫ 100/min, api CPU high, clients flapping.

1. Identify the loop signature in Grafana Realtime dashboard: which handshake
   `result` dominates?
   - `auth_expired` storm → clients hold expired JWTs and something breaks refresh:
     check `/api/v1/auth` 5xx in logs; a bad deploy of the auth path is the usual
     cause → RB-02.
   - `rate_limited` → the app-level limit (10 conn attempts/min/IP, foundation §6.6)
     is doing its job; find the offending IP in logs. One misbehaving client:
     revoke its session (`session.revoked` forces disconnect); hostile IP: `ufw deny
     from <ip>` + fail2ban entry.
   - `error`/`success` churn with immediate disconnects → server-side crash loop in
     the gateway: `dc logs api | grep -i "ws\|socket"`; roll back if it started at a
     deploy boundary (deploy annotations make this a 30-second check).
2. Socket.IO clients back off exponentially by default — do not restart `api`
   repeatedly, which resets everyone's backoff and amplifies the storm.
3. If overload threatens Postgres (connection pile-up): enable maintenance flag,
   `dc stop worker` (sheds queue load, keeps messaging), fix, then restore.
4. Postmortem must include: which alert fired first, and whether NFR-3 (reconnect
   < 5 s p95) was breached during recovery (probe resync panel).

### RB-09 Forgotten admin password / lost 2FA (instance admin)

Preconditions: shell access. This path exists because a 30-person instance has no
"other admin" to click reset; it is also the deputy's break-glass.

1. Preferred — ops CLI (argon2id, audit-logged as `actor=cli`):
   `dc exec api node dist/cli.js user:set-password <username>` (prompts twice, prints
   nothing to logs), then if TOTP is also lost:
   `dc exec api node dist/cli.js user:disable-totp <username>`.
2. Fallback (CLI broken): generate a hash locally
   (`dc exec api node -e "require('argon2').hash(process.argv[1],{type:2}).then(console.log)" 'newpass'`)
   and `UPDATE users SET password_hash='<hash>' WHERE username='<u>';` via
   `dc exec postgres psql -U pigeon`.
3. Revoke all sessions for the account:
   `dc exec api node dist/cli.js sessions:revoke-all <username>` (defends against the
   scenario where the "forgotten password" is actually a compromise).
4. Log the event in the ops log; both steps 1–3 also write `audit_logs` rows
   (F-ADMIN-6 pipeline).

### RB-10 Onboarding a new friend

1. Sanity: instance is invite-only (D2); confirm the person with the Host directly
   (out-of-band), not via a forwarded request.
2. Create the invite (F-AUTH-12) as an instance admin:
   `POST /api/v1/invites` with `{"max_uses": 1, "expires_at": "<now+7d>"}` — defaults
   and caps per foundation §6.5: default 1 use, ≤ 50 uses, expiry ≤ 30 d. (Admin UI
   path: Settings → Instance → Invites.)
3. Send the invite code over an existing private channel (docs/11 §3.3: codes are
   single-purpose credentials; don't post them in group chats).
4. New user registers (F-AUTH-1: username/email/password + code), gets nudged toward
   TOTP enrollment (F-AUTH-5) at first login.
5. Verify: the invite shows `used_count=1`/exhausted; the registration appears in
   `audit_logs`; welcome them in the group.
6. Capacity note: at ~30 users and cap 200/chat there is no scaling ceremony;
   > 50 total users would warrant revisiting docs/07 volumetrics first.

### RB-11 Decommissioning a user

Friendly departure (self-service exists as F-SET-4 with grace period) or admin-driven
(F-ADMIN-5):

1. Prefer self-service: user runs Settings → Account → Delete (grace period applies,
   docs/11 §9.2). Admin path: `POST /api/v1/admin/users/{user_id}/suspend` first
   (blocks login/WS immediately) if there is any urgency, then deletion.
2. Deletion semantics (foundation §4.2(12), docs/11 §9.2): `users.deleted_at` set,
   display anonymized to "Deleted Account", email nulled, sessions + refresh tokens
   revoked, `push_subscriptions` deleted, avatar objects removed from MinIO; their
   messages **remain** unless individually deleted.
3. Revoke any registration invites they created that are still unused
   (`GET /api/v1/invites?creator=`, then revoke).
4. If they were a group owner anywhere, ownership must be transferred first
   (F-GRP-14) — the API refuses deletion otherwise; coordinate transfers.
5. If they were the *deputy*: rotate deploy SSH keys, sops age recipients, and B2
   credentials (docs/11 §6.2 inventory) — deputy access is credentialed, not nominal.
6. Backups: erased users persist in backup snapshots until retention expiry
   (≤ ~7 months with 6 monthlies); this is documented and accepted (docs/11 §9.2).

### RB-12 Maintenance mode

1. Announce ≥ 24 h ahead in `#pigeon-status` for planned work (docs/10 §7.2).
2. `bin/maintenance.sh on` (sets `pigeon_maintenance_active=1`, Grafana annotation).
3. Do the work inside Sunday 03:00–05:00 UTC when possible; the SLO exclusion is
   capped at 4 h/month and applies to *announced, in-window* work only.
4. `bin/maintenance.sh off`; verify the flag cleared (`MaintenanceFlagStuck` guards
   against forgetting).

---

## 11. Capacity Planning

### 11.1 Growth model (from docs/07-erd.md §8 — the single source for volumetrics)

| Store | Expected | High | 1 TB volume consequence |
|---|---|---|---|
| MinIO media | ~170 MB/day → ~310 GB @ 5 yr | ~430 MB/day → ~780 GB @ 5 yr | Expected: never crosses 70% in 5 yr. High: crosses 70% (700 GB) around **year 3.5** |
| PostgreSQL | ~1.5 GB @ 5 yr | ~3.5 GB @ 5 yr | Noise; RAM-resident working set (`shared_buffers=4GB`) |
| Loki (90 d) + Prometheus (90 d/15 GB cap) | ~5 GB + ≤15 GB | same | Bounded by retention config |
| Backup staging | ≤ 1× nightly footprint | ~10–20 GB transient | Cleared per run |

### 11.2 Thresholds & actions

| `/data` fill | Action |
|---|---|
| 70% | (docs/07 §8.2 trigger) Review MinIO top consumers; promote per-chat auto-delete timers; start resize planning at the monthly SLO review |
| 80% | Order the volume resize (provider block volumes resize online: grow volume → `cryptsetup resize` → `resize2fs`; ~15 min, no downtime) or add a second volume for MinIO |
| 90% | `DiskLow` pages; run RB-05 aggressively; freeze non-essential retention (drop Prometheus cap to 8 GB) |
| 95% | Auto-SEV2 (docs/10 §8.1); expect upload failures; emergency resize |

Other capacity tripwires (reviewed monthly, docs/10 §11.2): sustained api CPU > 60%
of 4 cores, Postgres connections > 45/60, `bullmq_queue_waiting` chronic backlogs,
RAM pressure (node-exporter `MemAvailable` < 2 GB). Two consecutive Red budget months
trigger the architecture/capacity review defined in docs/10 §6.3 ("Chronic" row).
The honest expectation per docs/05 §7: at 30 users **nothing here should trip for
years**; the tripwires exist to catch software regressions, not organic growth.

### 11.3 VPS resize path

CPU/RAM resize = provider plan change: announce window (RB-12), snapshot, resize,
boot, verify LUKS unlock + `dc up -d`, run probe cycle. Budget ~20–30 min downtime
inside the Sunday window.

---

## 12. Upgrade Procedures

Cadence: minor/patch versions ride Renovate PRs weekly (§13.1) and deploy like any
change. **Major versions** follow the procedures below, always inside the maintenance
window, never in budget state Red, and rehearsed on staging (or the drill scratch VM)
first.

### 12.1 Node.js major (22 → next LTS)

1. Renovate opens the base-image bump (`node:22-slim` → new digest); land on a branch.
2. CI runs the full suite on the new base; fix engines/API breaks.
3. Deploy to staging; soak 1 week (probe + ZAP + manual smoke).
4. Deploy to prod as a normal release — the image *is* the runtime, no host work.
5. Rollback = RB-02 (previous image still carries old Node).

### 12.2 PostgreSQL major (16 → 17/18)

Dump-and-restore is the chosen method: at ≤ 3.5 GB the restore takes minutes, and it
sidesteps `pg_upgrade` extension/collation pitfalls entirely.

1. Rehearse on staging/scratch with a copy of the latest nightly dump; record timing.
2. Announce; enter maintenance (RB-12). Nightly backup must be < 24 h old — take an
   extra `pg_dump -Fc` now (belt and braces).
3. `dc stop api worker` (writers off). Final dump: `pg_dump -Fc > /staging/pg/pre-upgrade.dump`.
4. `dc stop postgres`; move volume aside: `mv /data/pigeon/pg_data /data/pigeon/pg_data.16`.
5. Bump `postgres` image major in `versions.env`; `dc up -d postgres` (initializes
   fresh cluster with the same `POSTGRES_*` env); apply `postgresql.conf` overrides.
6. `pg_restore -j 4 --clean --if-exists -d pigeon /staging/pg/pre-upgrade.dump`.
7. `vacuumdb --analyze-in-stages`; `dc run --rm migrate npx prisma migrate status`
   (must be clean); `dc up -d`; probe cycle + manual smoke.
8. Exit maintenance. Keep `pg_data.16` for 14 days, then delete.
9. Abort path at any step before 7: restore the `pg_data.16` directory and the old
   image pin — total fallback time < 10 min.

### 12.3 Redis / MinIO / Caddy / LiveKit majors

Same pattern, lighter weight: staging soak → maintenance window → image bump →
verify. Redis: AOF format compatibility is checked in release notes; worst case
Redis starts empty (RB-07 documents the blast radius — tolerable by design). MinIO:
follow their upstream upgrade notes; never skip multiple years of releases in one
jump; verify with `mc admin info` + object spot-checks. Caddy: config-adapt check
(`caddy validate`) in CI.

### 12.4 Ubuntu LTS

In-place `do-release-upgrade` on the *next* LTS ~3 months after its release, in the
maintenance window, after a full backup + provider snapshot. Docker and the data
volume survive; budget 45 min (counts against the 4 h/month exclusion cap only if
announced).

---

## 13. Security Operations

### 13.1 Patching cadence

| Layer | Mechanism | Cadence |
|---|---|---|
| npm dependencies | Renovate weekly batch PR; security advisories → immediate PR (docs/11 §12) | Weekly; security = ASAP |
| Container base images | Renovate digest bumps; Trivy re-scans running tags weekly (cron workflow) | Weekly |
| Host OS | `unattended-upgrades` (security pocket only) daily; full `apt upgrade` + reboot monthly in the maintenance window | Daily / monthly |
| Kernel reboots | Monthly window, or ≤ 72 h after a critical CVE affecting our exposure | As needed |

### 13.2 npm audit triage

CI fails on `npm audit --audit-level=high` or osv-scanner high/critical (docs/11 §12).
Triage flow for a red build:

1. Fixable → take the Renovate/`npm audit fix` bump; ship same day for critical.
2. No upstream fix → assess reachability (is the vulnerable path actually invoked?).
   Unreachable: add to the **waiver file** (`security/audit-waivers.json`) with CVE
   id, justification, and a **mandatory expiry ≤ 30 d** — CI re-fails when it expires.
   Reachable: mitigate (disable feature flag, input filter) or vendor-patch via
   `patch-package`; track as a `security`-labelled issue with the docs/11 §13 fix SLA
   (critical 7 d, high 30 d).
3. Weekly Trivy-vs-running-tags findings follow the same flow; a critical in a
   *running* image outside CI triggers an out-of-band deploy (counts as emergency
   maintenance, docs/10 §7.2).

### 13.3 SSH & host hardening

| Control | Setting |
|---|---|
| sshd | `PermitRootLogin no`, `PasswordAuthentication no`, `KbdInteractiveAuthentication no`, `AllowUsers ops deploy`, `MaxAuthTries 3` |
| fail2ban | `sshd` jail: 5 failures / 10 min → ban 1 h; recidive jail: 3 bans/day → ban 1 week. Ban events land in Loki (`host` stream) and the daily digest |
| deploy user | No shell; single forced command `deploy.sh`; key rotated 180 d (docs/11 §6.2) |
| ufw | §1.2 rules; `22/tcp` uses ufw's built-in rate limiting (6 conn/30 s) |
| Docker socket | Never exposed over TCP; promtail mounts it read-only; no socket-proxy services |
| Review | Monthly: `last -20`, fail2ban status, `ufw status`, open-ports scan from outside (`nmap` from a non-VPS host), dangling `authorized_keys` audit — 10 minutes, checklisted with the SLO review |

Alert intake, quiet hours, deputy scope, and the annual self-pentest are owned by
docs/10 §8.3 and docs/11 §13 respectively; this doc only provisions the credentials
and access they require.

---

## 14. Postmortem Template

Referenced by docs/10 §8.4 (blameless; SEV1/SEV2 mandatory, ≤ 5 days, published to
`#pigeon-status`).

```markdown
# PM-<yyyy-mm-dd>-<slug>
**SEV:** 1|2|3 · **Detected by:** alert <name> | user report   ← feeds the
"alert-before-friend" KPI (docs/10 §11.2)
**User impact:** <plain language, minutes, who>
**Budget cost:** <n> min of 216 (<n>%) · **Attribution:** self | provider | unknown

## Timeline (UTC)
- hh:mm — first bad signal (graph link)
- hh:mm — alert fired / friend complained
- hh:mm — response started · hh:mm — mitigated · hh:mm — resolved

## Root cause
<one paragraph; the actual mechanism, not "human error">

## What went well / what didn't
## Follow-ups (1–3, each with owner=Host and a date; label `reliability`)
```

---

## 15. Open Questions

1. **JWT signing algorithm discrepancy between siblings.** docs/06-tsd.md §17 defines
   `JWT_ACCESS_SECRET` (HS256); docs/11-security.md §6.2 lists a "JWT ES256 private
   key" with dual-`kid` rotation. This doc provisions the TSD variable as written but
   the two documents need reconciliation (ES256 would add `JWT_PRIVATE_KEY`/`kid`
   handling to §4.2). Change request raised against docs/06/docs/11.
2. **Backup monthly retention: 3 vs 6.** docs/10 §9 commits to "7 daily + 4 weekly +
   3 monthly"; docs/11 §6.4 specifies 6 monthly. This doc implements **6 monthly**
   (a superset of the docs/10 commitment, and the docs/11 §9.2 erased-user statement
   assumes ~7 months). docs/10 should bump its table to match.
3. **Loki retention 90 d vs the ops preference for 14 d.** docs/11 §11/§6.3 mandates
   90 d for IP-bearing forensic logs; disk cost is trivial (< 5 GB). If docs/11 ever
   splits retention classes (security-relevant vs debug chatter), this doc would set
   14 d for the debug stream — parked until then.
4. **Grafana exposure.** docs/05-hld.md shows Grafana "via Caddy (auth-gated)";
   docs/11 §11 requires SSH-tunnel-only. This doc follows the stricter docs/11 rule
   (no Caddy route). HLD deployment view should be updated.
5. **Docker secrets vs sops-rendered `.env`.** The original ops brief suggested Docker
   secrets; docs/11 §6.2 chose sops+age → `/opt/pigeon/.env` with per-service env
   allowlists. This doc follows docs/11. Compose `secrets:` file mounts could still be
   layered later for the highest-value keys (`JWT_ACCESS_SECRET`, `RESTIC_PASSWORD`)
   without changing the sops source of truth.
6. **uptime-kuma value at this scale.** With Upptime (public, off-instance),
   blackbox-exporter (internal), and healthchecks.io (dead-man's switch) in place,
   uptime-kuma is arguably redundant; it stays optional in the inventory and is the
   first candidate to drop under RAM pressure. Decide by P1.
7. **LiveKit port strategy (P2).** This doc reserves single-port UDP mux (7882/udp +
   7881/tcp) to keep the firewall minimal; LiveKit's default ephemeral UDP range
   (50000–60000) gives marginally better NAT traversal for large calls. Revisit with
   real P2 call testing at ≤ 30 participants (F-CALL-4 cap).
8. **Ops CLI surface.** RB-05/07/09 assume `node dist/cli.js` commands
   (`user:set-password`, `user:disable-totp`, `sessions:revoke-all`, `media:gc`,
   `media:usage`, `media:requeue`, `scheduled:audit`). docs/06-tsd.md does not yet
   specify this CLI; raised as a change request so the commands ship with P0 rather
   than being invented during an incident.
9. **Media chunk upload target.** HLD Open Question 1 (presigned PUTs via
   `media.pigeon.example` vs proxying through the API) is resolved *operationally*
   here as presigned-to-MinIO through Caddy (§3); docs/08-api-rest.md must confirm the
   same, or §3's `media.pigeon.example` vhost simplifies to internal-only.
