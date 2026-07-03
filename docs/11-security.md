# Security & Privacy Design

| Field   | Value      |
|---------|------------|
| Version | 0.1        |
| Status  | Draft      |
| Date    | 2026-07-03 |
| Product | Pigeon     |

**Owner:** this document owns the threat model, authentication/authorization detail, and
cryptographic decisions for Pigeon. It builds on [docs/00-foundation.md](00-foundation.md)
(token model §6.2, deviations D1–D3, limits §6.5, rate limits §6.6) and never overrides
it. Sibling references: permission matrix in [docs/04-fsd.md](04-fsd.md), architecture in
[docs/05-hld.md](05-hld.md), schema in [docs/07-erd.md](07-erd.md), endpoint schemas in
[docs/08-api-rest.md](08-api-rest.md), WS protocol in [docs/09-api-realtime.md](09-api-realtime.md),
test cases in [docs/12-test-plan.md](12-test-plan.md), ops runbooks in
[docs/13-deployment-ops.md](13-deployment-ops.md).

---

## Table of Contents

1. [Security Objectives & Trust Model](#1-security-objectives--trust-model)
2. [Threat Model (STRIDE per Surface)](#2-threat-model-stride-per-surface)
3. [Authentication Design](#3-authentication-design)
4. [Authorization](#4-authorization)
5. [Transport Security & Browser Headers](#5-transport-security--browser-headers)
6. [Data Protection](#6-data-protection)
7. [Input Handling & Injection Defenses](#7-input-handling--injection-defenses)
8. [Abuse, Moderation & Audit Log](#8-abuse-moderation--audit-log)
9. [Privacy](#9-privacy)
10. [E2EE Roadmap (P3)](#10-e2ee-roadmap-p3)
11. [Logging & Audit Rules](#11-logging--audit-rules)
12. [Dependency & Supply-Chain Security](#12-dependency--supply-chain-security)
13. [Security Testing](#13-security-testing)
14. [Open Questions](#14-open-questions)

---

## 1. Security Objectives & Trust Model

### 1.1 Objectives (priority order)

| # | Objective | Rationale at Pigeon's scale |
|---|---|---|
| O1 | **Confidentiality of messages and media against outsiders.** Nothing readable without a valid session; TLS everywhere (deviation D1). | The instance holds years of private conversation for ~30 friends; it is the highest-value asset. |
| O2 | **Account integrity.** A stolen password alone should not silently take over an account when 2FA is on; a stolen access token should expire in ≤15 min; sessions are visible and revocable. | Friends reuse passwords; assume credential leaks happen. |
| O3 | **Containment of a compromised member account.** A hostile insider can read what that member can read — nothing more. No lateral movement to other accounts, no privilege escalation to instance admin, no server compromise. | The "trusted friends" assumption must not become the security boundary. |
| O4 | **Availability within NFR-1 (99.5%).** Abuse (flooding, oversized uploads, SSRF loops) must not take the single VPS down. | One box serves everyone; there is no failover region (D5). |
| O5 | **Recoverability.** Encrypted offsite backups meeting NFR-5 (RPO 24 h, RTO 4 h) survive full-host compromise or loss. | The VPS is a single point of failure. |
| O6 | **Privacy by minimization.** Collect only what features need (no phone numbers — D2); make retention explicit (§6.3, §9). | Small instance, but it still holds real PII. |

### 1.2 Trust model

| Actor | Trust level | Assumed capabilities of an attacker in this role |
|---|---|---|
| Anonymous internet | **Untrusted, hostile.** | Port scans, credential stuffing, WS connect floods, invite-code guessing, exploit attempts against Caddy/NestJS/MinIO. |
| Instance member (any of ~30 users) | **Socially trusted, technically untrusted.** Assume any account can be phished or its device stolen. | Full API access as that user; malicious payloads in messages/media/filenames; attempts to read chats they are not a member of; API abuse within rate limits. |
| Chat owner/admin | Member + per-chat privileges (§4.2(8–9) of foundation). | Abuse of moderation powers inside their chat only. |
| Instance admin | High trust; can suspend accounts, manage invites, review reports (F-ADMIN-1..7). | A compromised instance-admin account is a severe event: all admin actions are audit-logged (§8.3) and 2FA is **mandatory** for instance admins. |
| Server operator (owner of the VPS) | **Fully trusted** (deviation D3). Can read the database and MinIO. | Out of scope until E2EE secret chats (P3, §10). This is disclosed to all members in the instance's privacy notice. |
| Bot (P2, F-BOT-1..6) | Untrusted code operated by a member. | Only what its token grants: the chats it was added to, subject to privacy mode; bot tokens are revocable and scoped. |
| CI/CD (GitHub Actions) | Semi-trusted automation. | Compromise = malicious image deployed; mitigations in §2.7 and §12. |

**Core stance:** *invited does not mean safe.* Every request is authenticated and
object-level authorized (§4.2) regardless of the friendly user base. The only deliberate
trust concession is the server operator (D3), which E2EE (P3) later removes for secret
chats.

### 1.3 Assets

Primary: message rows (`messages`), media objects (MinIO buckets), credential material
(`users.password_hash`, TOTP secrets, refresh-token hashes in `sessions`), `invites`,
`audit_logs`, backups. Secondary: presence/last-seen data, push subscription endpoints,
Redis session/presence state, JWT signing key, VAPID private key, sops/age keys.

---

## 2. Threat Model (STRIDE per Surface)

Legend: **S**poofing, **T**ampering, **R**epudiation, **I**nformation disclosure,
**D**enial of service, **E**levation of privilege. Each row lists the dominant threat and
its binding mitigation. Rate-limit figures are the canonical values from foundation §6.6.

### 2.1 Surface: Auth endpoints (`/api/v1/auth/*`)

| STRIDE | Threat | Mitigation |
|---|---|---|
| S | Credential stuffing / password spraying | argon2id (§3.1); lockout 5 fails/15 min per account → 15 min lockout, 20/h per IP (F-AUTH-11); optional TOTP (F-AUTH-5/6); suspicious-login notification (§3.6). |
| T | Refresh token replay after theft | Rotating refresh tokens with reuse detection → whole-session revocation (§3.5, F-AUTH-4). |
| R | "I never logged in from there" disputes | `audit_logs` rows `auth.login_success` / `auth.login_failed` with IP + device label (§8.3); session list with IP/last-active (F-AUTH-10). |
| I | User enumeration via login/reset responses | Uniform `INVALID_CREDENTIALS` error for wrong user *or* wrong password; password-reset endpoint always returns 202 regardless of email existence; timing equalized by always running argon2id against a dummy hash. |
| D | argon2id CPU exhaustion via login floods | Login rate limits above; argon2id params sized so worst-case burst (20 concurrent verifies) ≤ 1.3 GiB RAM / <1 s CPU each (§3.1); 429 + `Retry-After`. |
| E | TOTP bypass via ticket abuse | `totp_ticket` is single-use, 5 min TTL, bound to (user, IP hash); 5 code attempts per ticket then ticket invalidated (§3.4). |

### 2.2 Surface: WS gateway (Socket.IO at `/ws`)

| STRIDE | Threat | Mitigation |
|---|---|---|
| S | Connecting with a stolen/expired JWT | Handshake validates JWT signature + `exp` + session liveness (Redis check that `sid` is not revoked); server disconnects sockets within 5 s of `session.revoked`. |
| T | Client forging events for other users (e.g. `chat.typing` as someone else) | Server derives `user_id`/`session_id` solely from the authenticated socket; client payload identity fields are ignored. State changes go through REST (foundation §6.3). |
| R | Untracked realtime abuse | C→S events counted in Prometheus per user; typing throttled 1/4 s per chat (excess silently dropped). |
| I | Receiving events for chats one is not in | Room membership (`chat:{chat_id}`) is granted only from `chat_members` rows and revoked on leave/kick/ban in the same transaction's afterCommit hook; presence fan-out respects blocks and F-SET-5 privacy. |
| D | Connect floods / zombie sockets | 10 WS connects/min per IP; 1 connection per session, max 10 sessions per user; heartbeat timeout 60 s drops dead sockets; Socket.IO `maxHttpBufferSize` 1 MiB. |
| E | Using WS acks to mutate state bypassing REST authz | Only `chat.typing` and `chat.read` are accepted C→S (foundation §6.3); both re-check chat membership server-side per event. |

### 2.3 Surface: Media pipeline (upload API, MinIO, sharp/ffmpeg workers)

| STRIDE | Threat | Mitigation |
|---|---|---|
| S | Fetching another chat's media by guessing object keys | Object keys are UUIDv7-based and **never sufficient**: downloads require a presigned URL issued only after a chat-membership check (§4.3). MinIO buckets are private; no anonymous policy. |
| T | Malicious file masquerading as image/video to exploit sharp/ffmpeg | Magic-byte sniffing; images fully re-encoded, videos remuxed/transcoded by ffmpeg in a locked-down worker container (no network, read-only rootfs, 2 GiB memory cgroup, 10 min job timeout) (§7.2). |
| R | Disputed uploads ("that wasn't me") | Attachment rows carry uploader `user_id` + timestamps; upload completion audit-metered per user. |
| I | EXIF GPS leakage; media URLs shared outside the instance | EXIF (incl. GPS) stripped on photo re-encode; presigned URLs expire in 10 min; URLs excluded from logs (§11). |
| D | 2 GiB uploads exhausting disk/CPU | Limits: 2 GiB/file, 30 files/10 min per user, ≤3 concurrent uploads per client (foundation §6.5/6.6); MinIO on a dedicated volume with 85% usage alert; transcodes queued in BullMQ with concurrency 2. |
| E | Polyglot/SVG/HTML files executing script in viewers' browsers | SVG/HTML never rendered inline: forced `Content-Disposition: attachment` + `X-Content-Type-Options: nosniff` (§7.2); CSP forbids inline script (§5.2). |

### 2.4 Surface: Invite system (registration invites F-AUTH-12, chat invite links F-GRP-12)

| STRIDE | Threat | Mitigation |
|---|---|---|
| S | Outsider forging/guessing a registration code | Codes are 80-bit random (16-char Crockford base32); registration limited to 5/h per IP; `INVITE_INVALID` is uniform for unknown/expired/exhausted codes. |
| T | Redeeming an exhausted code via race | Redemption is a single transaction: `SELECT … FOR UPDATE` on the `invites` row, check `use_count < max_uses` and `expires_at`, increment atomically. |
| R | "Who invited this account?" | `invites` records creator; redemption writes `invite.redeemed` audit event linking invite → new user. |
| I | Invite codes leaking via URLs/referrers | Codes are POST-body only, never in GET query strings; registration page sends `Referrer-Policy: same-origin`. |
| D | Mass registration inflating the instance | Default 1 use, max 50 uses, expiry ≤30 d (foundation §6.5); only instance admins create registration invites; admins can revoke (F-AUTH-12). |
| E | Chat invite link granting more than membership | Joining via ChatInviteLink always creates a plain `member` role row; link creation gated by `can_manage_links`. |

### 2.5 Surface: Admin panel (`/api/v1/admin/*`, F-ADMIN-1..7)

| STRIDE | Threat | Mitigation |
|---|---|---|
| S | Session theft of an instance admin | 2FA mandatory for instance admins (enforced at admin-route middleware: reject if `totp_enabled = false`); admin routes additionally require an access token issued ≤24 h after a full (password) login — refresh chains older than that force re-auth for admin actions. |
| T | Tampering with the audit trail | `audit_logs` is append-only at the application layer; the DB role used by the app has no UPDATE/DELETE grant on that table; nightly backup preserves history offsite. |
| R | Admin denies performing a moderation action | Every F-ADMIN action writes an `audit_logs` row with actor, action, target, metadata, IP (§8.3). |
| I | Admin panel exposing message content wholesale | Report review (F-ADMIN-4) shows only the reported message(s) ±0 context by default; there is **no** general "browse any chat" admin endpoint. Instance admins read chats only via DB access as operator (disclosed, D3). |
| D | — (admin panel shares the API rate limits) | 300 req/min per session applies. |
| E | Member reaching admin routes | Instance-admin flag lives on the User entity (column owned by [docs/07-erd.md](07-erd.md)); a NestJS guard checks it on every `/admin` route; the flag is settable only via CLI on the host (`pigeon-cli admin grant <username>`), never via API. |

### 2.6 Surface: CI/CD (GitHub Actions → VPS)

| STRIDE | Threat | Mitigation |
|---|---|---|
| S | Malicious PR triggering deploy | Deploys run only from `main` with environment protection (required reviewer = operator); fork PRs get no secrets. |
| T | Compromised action injecting code into images | All third-party actions pinned to commit SHA; base images pinned by digest; `npm ci` from committed lockfiles only (§12). |
| R | "Which commit is running?" | Images tagged with git SHA; `/api/v1/health` (doc 08) exposes build SHA; deploy events logged in Actions history. |
| I | Secret exfiltration from CI | GitHub encrypted secrets scoped to the deploy environment; deploy uses a dedicated SSH key restricted in `authorized_keys` to a single `deploy.sh` forced command; no production `.env` in CI — secrets live on the VPS (§6.2). |
| D | Broken image bricking the instance | `deploy.sh` health-checks the new stack and rolls back to the previous image tag on failure (runbook in docs/13). |
| E | CI escalating on the VPS | Deploy SSH user is non-root with docker-group access only; no shell (forced command). |

### 2.7 Surface: Backups

| STRIDE | Threat | Mitigation |
|---|---|---|
| S | Attacker restoring a backup elsewhere | Backups are restic repositories encrypted with AES-256 (repo password from sops); useless without the key (§6.4). |
| T | Silent backup corruption | `restic check --read-data-subset=10%` weekly; restore drill quarterly (docs/13). |
| R | Undetected deletion of backups | Offsite bucket has object-lock/versioning; restic `forget` policy runs from the VPS with an append-mostly key; deletion alerts via Prometheus job status. |
| I | Offsite provider reading backups | Client-side restic encryption before upload; provider sees ciphertext only. |
| D | Ransomware wiping VPS + backups | Offsite copy on an independent provider with separate credentials not stored on the VPS in plaintext (append-only token); RPO 24 h / RTO 4 h (NFR-5). |
| E | Backup credentials granting broader cloud access | Offsite credentials are bucket-scoped, write/append-only where the provider supports it. |

---

## 3. Authentication Design

Covers F-AUTH-1..12. Endpoint schemas live in [docs/08-api-rest.md](08-api-rest.md); this
section owns the security parameters.

### 3.1 Password storage — argon2id

| Parameter | Value | Note |
|---|---|---|
| Algorithm | **argon2id** (RFC 9106) via `argon2` npm package | Side-channel + GPU resistant. |
| Memory (`m`) | **64 MiB** (65536 KiB) | Well above OWASP minimum; fine for ~30 users on 16 GiB host. |
| Iterations (`t`) | **3** | |
| Parallelism (`p`) | **4** | |
| Salt | 16 bytes CSPRNG, per hash | Generated by the library. |
| Output | 32 bytes | |
| Encoding | PHC string in `users.password_hash` | Self-describing; enables transparent parameter upgrades. |

Verification takes ≈80–150 ms on the target VPS — acceptable UX, hostile to offline
cracking. On successful login, if the stored PHC parameters differ from the current
policy, the password is transparently re-hashed (**rehash-on-login**). The same argon2id
profile protects nothing else; high-entropy machine secrets (refresh tokens, reset
tokens, recovery codes, bot tokens) use plain SHA-256 because they are ≥80-bit random
and need constant-time bulk lookup, not stretching.

### 3.2 Password policy

Per foundation §6.5: length **8–128 chars**, checked against a bundled **top-10k common
password denylist** (case-insensitive). Additional rules: reject passwords containing the
user's username or email local-part (case-insensitive substring ≥5 chars); no composition
rules (no forced digits/symbols) and **no periodic expiry**, per NIST SP 800-63B. A
zxcvbn strength meter guides users client-side but only the two hard rules block.

Password change (F-AUTH-7) requires the current password; the UI offers "log out other
devices" (default **on**), which revokes all sessions except the current one. Password
reset (F-AUTH-8) emails a link with a 256-bit single-use token (SHA-256 stored,
TTL 30 min); completing a reset revokes **all** sessions and 2FA remains enabled.

### 3.3 Invite-code onboarding (F-AUTH-1, F-AUTH-12)

1. Instance admin creates an invite: `POST /api/v1/invites` → server generates a 16-char
   Crockford-base32 code (80 bits entropy), stores it in `invites` with `max_uses`
   (default 1, ≤50), `expires_at` (≤30 d), creator.
2. Code is stored **plaintext** in `invites` — a deliberate trade-off so admins can
   re-display/share it later; compensations: 80-bit entropy, registration rate limit
   5/h per IP, expiry, and revocation.
3. Registration: `POST /api/v1/auth/register` with `{username, email, password,
   invite_code}`. Validation order: rate limit → invite (locked row, expiry, uses) →
   username/email uniqueness → password policy. Failures return `INVITE_INVALID` or
   `VALIDATION_FAILED` without revealing which sub-check failed for the invite.
4. Success: `use_count` incremented in the same transaction; `invite.redeemed` audit
   event; a session is issued immediately (no email verification gate at P0 — the invite
   *is* the admission control; email is verified lazily before it can be used for
   password reset, via a one-time confirmation link).

### 3.4 TOTP 2FA (F-AUTH-5, F-AUTH-6)

- **Parameters:** RFC 6238, SHA-1, 6 digits, 30 s period, verification window ±1 step.
  Secret: 20 bytes CSPRNG, provisioned via `otpauth://totp/Pigeon:<username>?secret=…&issuer=Pigeon`
  QR + manual key.
- **Enrollment:** requires password re-auth ≤5 min old → server returns secret + QR →
  user must submit one valid code to activate. On activation the server returns **10
  recovery codes** (format `XXXXX-XXXXX`, Crockford base32, 50 bits each), shown exactly
  once; stored as SHA-256 hashes, each single-use. Enrollment/disable both write audit
  events and notify all sessions.
- **Login challenge:** `POST /auth/login` with valid credentials and `totp_enabled`
  returns HTTP 401 problem+json `code: TOTP_REQUIRED` plus a `totp_ticket` (128-bit
  random, Redis, TTL 5 min, single use, bound to user + IP-hash). Client submits
  `POST /auth/totp {ticket, code}`. Wrong codes → `TOTP_INVALID`; **5 attempts per
  ticket**, then the ticket dies and login restarts (counting toward the account lockout).
- **Recovery codes** are accepted in place of a TOTP code; using one notifies all
  sessions + email ("recovery code used; N remaining") and, at 0 remaining, prompts
  regeneration (which requires password + TOTP).
- TOTP secrets and remaining recovery-code hashes are encrypted at rest with the
  application data key (§6.4) before storage.
- Replay guard: the last accepted TOTP counter value is stored per user; a code for the
  same or earlier counter is rejected.

### 3.5 Session model (F-AUTH-2/3/4/9/10)

Verbatim from foundation §6.2 and extended here:

| Element | Decision |
|---|---|
| Access token | JWT, **TTL 15 min**, signed **ES256** (P-256). Claims: `iss:"pigeon"`, `aud:"pigeon-api"`, `sub` (user_id), `sid` (session_id), `iat`, `exp`, `jti`. No roles/permissions in the JWT — always read live from DB/Redis so revocations and role changes apply within one token lifetime. Delivered in `Authorization: Bearer`; stored by the SPA **in memory only** (never localStorage). |
| Refresh token | 256-bit CSPRNG, base64url. Cookie `pigeon_rt`: `HttpOnly; Secure; SameSite=Strict; Path=/api/v1/auth; Max-Age=2592000` (30 d). DB stores SHA-256 of the current and immediately-previous token per session. |
| Rotation | Every `POST /auth/refresh` issues a new refresh token and invalidates the old (previous kept for a **10 s race-grace window** to tolerate parallel tabs). |
| Reuse detection | Presenting a token older than the previous one (i.e. already rotated out) ⇒ assume theft: revoke the entire session, emit `session.revoked`, error `SESSION_REVOKED`, audit `auth.refresh_reuse_detected`, notify user's other sessions. |
| Session records | `sessions` row per login: device label (parsed User-Agent), first/last IP, `created_at`, `last_active_at`, `revoked_at`. Max **10 sessions/user**, oldest evicted (its refresh token revoked). |
| Revocation | `DELETE /api/v1/sessions/{id}` (or "terminate all others"). Revocation is effective ≤15 min for REST (JWT expiry) and ≤5 s for WS: the gateway subscribes to a Redis `session.revoked` channel and force-disconnects the socket. Sensitive routes (password change, session revoke, export, deletion, admin) additionally check session liveness in Redis per request, closing the 15 min window to ~0 for those. |
| JWT key | ES256 keypair with `kid` header; rotation every 90 days with a 30 min dual-key acceptance overlap (2× access TTL). Private key delivered via sops (§6.2). |

```mermaid
sequenceDiagram
    autonumber
    participant C as Client (SPA)
    participant A as API (/api/v1/auth)
    participant DB as Postgres (sessions)
    C->>A: POST /auth/refresh (cookie pigeon_rt = T1)
    A->>DB: lookup SHA-256(T1) in session
    alt T1 is current
        A->>DB: current := T2, previous := T1 (10 s grace)
        A-->>C: 200 {access_jwt} + Set-Cookie pigeon_rt=T2
    else T1 already rotated out (reuse)
        A->>DB: revoke session, audit auth.refresh_reuse_detected
        A-->>C: 401 code=SESSION_REVOKED (cookie cleared)
        Note over A: emit WS session.revoked to user's sessions
    end
```

### 3.6 Suspicious login notification

On every new session (`session.created`): WS event to the user's other sessions and a Web
Push "New login: Chrome on Windows · 203.0.113.7 · Berlin(GeoIP)". Additionally an
**email** is sent when the login comes from an IP whose /24 (or /48 for IPv6) has never
been seen for this user, or when a recovery code was used. Each notification deep-links
to Settings → Sessions for one-tap revocation (F-AUTH-10).

### 3.7 QR login for a second device

> **Status: out-of-inventory proposal — do not implement.** QR login has no F-ID in
> [docs/00-foundation.md](00-foundation.md) §3, and the endpoints below (`POST /auth/qr`,
> `GET /auth/qr/{qr_token}`, `POST /auth/qr/approve`) are not part of
> [docs/08-api-rest.md](08-api-rest.md) or `api/openapi.yaml`. This section is a design
> sketch pending a change request against the foundation (proposed F-AUTH-13, phase P1+;
> see §14 OQ-1). Not committed scope; no other document should implement or trace to this
> section until the foundation ratifies it.

Extension of multi-session support (F-AUTH-9/10): log a new browser in by scanning a QR
with an already-authenticated device — no password retyping on shared/kiosk screens.
Flow (signed nonce):

1. New device: `POST /api/v1/auth/qr` (unauthenticated, 10/min per IP) → server creates
   `qr_token` (128-bit, Redis, TTL 60 s, state `pending`) and returns it with a server
   **Ed25519 signature** over `qr_token || expiry`.
2. New device renders QR: `https://pigeon.example/login/qr#<qr_token>.<sig>` and polls
   `GET /auth/qr/{qr_token}` every 2 s (long-poll, since it has no authenticated WS).
3. Authenticated device scans, verifies the signature against the instance public key
   (pinned in the SPA bundle — defeats QR substitution phishing that points at a
   look-alike host), shows "Log in <browser> on <OS>? " confirmation.
4. On confirm: `POST /auth/qr/approve {qr_token}` (requires an access token from a
   session that itself did a full password (+TOTP) login — refresh-only chains cannot
   approve). Server marks the token `approved`, bound to the approving user.
5. New device's next poll receives a one-time session grant: a full session is created
   (normal cookie + JWT issuance) flagged `via_qr` with approver session recorded;
   `session.created` notifications fire as in §3.6. TOTP is **not** re-challenged — the
   approving session already satisfied it.
6. Any state ≠ expected, expiry, or second approval attempt ⇒ token destroyed.

```mermaid
sequenceDiagram
    autonumber
    participant N as New device
    participant S as Server
    participant P as Authenticated device
    N->>S: POST /auth/qr
    S-->>N: qr_token + Ed25519 sig (TTL 60 s)
    N->>N: render QR, poll GET /auth/qr/{token}
    P->>P: scan QR, verify sig vs pinned pubkey
    P->>S: POST /auth/qr/approve {qr_token} (Bearer)
    S-->>P: 200 ok
    N->>S: GET /auth/qr/{token}
    S-->>N: session grant (Set-Cookie pigeon_rt, access JWT)
    Note over S: audit auth.qr_login + session.created fan-out
```

---

## 4. Authorization

### 4.1 Model

Three layers, all enforced server-side in NestJS guards/services (client-side hiding is
UX only):

1. **Instance layer:** authenticated member vs instance admin (admin routes, §2.5) vs
   suspended (`ACCOUNT_SUSPENDED` blocks everything but logout).
2. **Chat layer:** roles `owner`/`admin`/`member` and the ten canonical permission flags
   (foundation §4.2(9)): `can_send_messages`, `can_send_media`, `can_add_members`,
   `can_pin_messages`, `can_change_info`, `can_delete_messages`, `can_ban_members`,
   `can_manage_calls`, `can_post`, `can_manage_links`. The full action × role matrix is
   owned by [docs/04-fsd.md](04-fsd.md); resolution order is: per-member restriction
   (F-ADMIN-2) → per-admin grant (F-GRP-6) → group defaults (F-GRP-7) → role baseline.
3. **Object layer:** below.

### 4.2 Object-level checks (mandatory, no exceptions)

Every read or mutation of a chat-scoped object re-derives access from `chat_members` in
the same request — never from client-supplied context and never cached beyond the request:

| Object touched | Check |
|---|---|
| Message read/history/search | requester has an active `chat_members` row for `messages.chat_id`; results also respect `cleared_up_to_seq`, `message_hides`, and join-date visibility rules for groups (doc 04). Search (F-SRCH-1/3) filters by membership **inside the SQL query**, not post-hoc. |
| Message mutation (edit/delete/pin/react) | membership **plus** ownership-or-permission (e.g. edit: author + ≤48 h; delete-for-everyone: author ≤48 h or `can_delete_messages`). Violations → `CHAT_ACCESS_DENIED` / `FORBIDDEN`. |
| Attachment / media download | membership in the chat of the attachment's message (or ownership for avatars/stories rules) checked at presign time (§4.3). |
| ChatMember mutations | acting member's role/flags per the doc 04 matrix; bans (F-ADMIN-1) block re-join via any invite link. |
| Drafts, folders, read markers, sessions, push subscriptions | strictly owner-only (`user_id = sub`). |
| Blocks (F-USER-8) | enforced at send time (`USER_BLOCKED`), presence fan-out, profile detail, and call initiation. |

IDOR is the top realistic risk from a compromised account; TC coverage for cross-chat
access attempts is mandatory in docs/12 (negative tests per module).

### 4.3 Signed media URLs

- All MinIO buckets are private. Downloads use **presigned GET URLs, TTL 10 min**,
  scoped to a single object key, issued by `GET /api/v1/media/{attachment_id}/{variant}`
  (08 §9.5) only after the §4.2 membership check. Variants
  (thumbnail/original/transcode) are separate keys, each individually signed.
- MinIO is reachable **only** via Caddy at the same origin under `/s3/` (MinIO signs
  against the public URL so signatures validate through the proxy). Benefits: one TLS
  cert, tight CSP (`img-src 'self'`), MinIO ports never exposed.
- Presigned URLs are treated as bearer secrets: never written to logs (§11) and short
  enough that a leaked chat screenshot with a URL is dead within minutes. The download
  endpoint returns a **`302` redirect** to the presigned URL (08 §9.5, 06-tsd §12.2);
  compensating controls: 10-min GET TTL, `Referrer-Policy: same-origin` (§5.2), and URLs
  excluded from logs (§11, query string dropped).
- Upload URLs (chunk PUTs, foundation §6.2 media flow) are likewise presigned per chunk,
  TTL **3600 s** (foundation-aligned `PRESIGN_PUT_TTL`, 06-tsd §17), bound to the upload
  session created by `POST /api/v1/media/uploads`.

---

## 5. Transport Security & Browser Headers

### 5.1 TLS (Caddy)

| Setting | Value |
|---|---|
| Protocols | TLS 1.3 preferred, TLS 1.2 minimum (modern browsers only; no 1.0/1.1). |
| Certificates | Let's Encrypt via Caddy ACME, auto-renewed; ECDSA P-256. |
| HTTP | Port 80 only 301-redirects to HTTPS; ACME challenges excepted. |
| Internal traffic | Compose network is host-internal; Postgres/Redis/MinIO listen only on the internal network, never on public interfaces (docs/13 owns firewall rules). |

### 5.2 Response headers (set by Caddy for all responses)

| Header | Value |
|---|---|
| `Strict-Transport-Security` | `max-age=63072000; includeSubDomains; preload` |
| `Content-Security-Policy` | `default-src 'self'; script-src 'self'; style-src 'self'; img-src 'self' blob: data:; media-src 'self' blob:; connect-src 'self' wss://<host>; worker-src 'self'; font-src 'self'; object-src 'none'; base-uri 'none'; form-action 'self'; frame-ancestors 'none'; upgrade-insecure-requests` — no `unsafe-inline`, no `unsafe-eval`; Vite build is configured for external scripts/styles only. |
| `X-Content-Type-Options` | `nosniff` |
| `X-Frame-Options` | `DENY` (redundant with `frame-ancestors`, kept for old UAs) |
| `Referrer-Policy` | `same-origin` |
| `Permissions-Policy` | `camera=(self), microphone=(self), display-capture=(self), geolocation=(self), payment=(), usb=()` — camera/mic/screen needed for F-CALL-\*, geolocation for F-MSG-22. |
| `Cross-Origin-Opener-Policy` | `same-origin` |
| `Cross-Origin-Resource-Policy` | `same-origin` |

### 5.3 CORS

The SPA is served from the same origin as the API — **no cross-origin use case exists**.
CORS therefore allows exactly one origin (the canonical `https://pigeon.example`),
`credentials: true` (for the refresh cookie), and nothing else; requests from other
origins receive no CORS headers. The Socket.IO server enforces the same single-origin
check on the handshake `Origin` header. Bot webhooks (P2) are outbound-only and
unaffected.

---

## 6. Data Protection

### 6.1 Encryption at rest

| Layer | Mechanism |
|---|---|
| VPS disks | Full-disk encryption: LUKS2 (aes-xts-plain64) on the data volume, or the provider's equivalent volume encryption. Protects against disk disposal/snapshot theft. |
| PostgreSQL | Relies on disk encryption (no TDE). **Field-level extra layer** (AES-256-GCM with the application data key, random 12-byte nonce, key id prefix): TOTP secrets, recovery-code hashes, webhook secrets (P2). Credential-adjacent values that only need lookup (refresh tokens, reset tokens, bot tokens) are SHA-256 hashed instead. |
| MinIO | SSE-S3 enabled with a static master key (`MINIO_KMS_SECRET_KEY`); objects encrypted server-side in addition to disk encryption. |
| Redis | Ephemeral (presence, rate limits, tickets, queues); no persistence of secrets beyond TTL; `appendonly no` for secret-bearing keys via separate logical DB with RDB disabled. |
| Backups | restic AES-256 client-side encryption before leaving the host (§6.4). |

### 6.2 Secrets management

- **Source of truth:** a sops-encrypted env file (`secrets/production.env.sops`) in the
  private repo, encrypted to two **age** recipients: the operator's key and a printed
  offline recovery key. CI never holds production secrets.
- **On the VPS:** `sops -d` at deploy time renders the env file to `/opt/pigeon/.env`
  (mode 0600, root-owned); Compose injects values per service via `env_file` — each
  container receives only its own variables (API does not get the MinIO root key; workers
  do not get the JWT signing key).
- **Inventory & rotation:**

| Secret | Where used | Rotation |
|---|---|---|
| JWT ES256 private key | API | 90 d, dual-`kid` overlap (§3.5) |
| Application data key (AES-256-GCM) | API (TOTP secrets etc.) | Yearly; versioned key ids, lazy re-encrypt on read |
| Postgres password | API, workers | 180 d |
| Redis password | API, workers | 180 d |
| MinIO root + service credentials | API, workers | 180 d; service account per component |
| `MINIO_KMS_SECRET_KEY` | MinIO | On compromise only (re-encryption sweep required) |
| VAPID keypair | Push sender | On compromise only (rotating silently kills all `push_subscriptions`; clients must re-subscribe) |
| SMTP credentials | API (email) | 180 d |
| restic repo password | Backup job | On compromise only (new repo + full reseed) |
| age private keys | Operator | On compromise; recovery copy offline |
| Deploy SSH key | GitHub Actions | 180 d |
| Bot API tokens (P2) | Bot owners | Owner-initiated regeneration anytime |

### 6.3 PII inventory & minimization

Deviation D2 means **no phone numbers anywhere**. What we do hold:

| Data | Table/store | Purpose | Retention |
|---|---|---|---|
| Email address | `users` | Login, reset, security notices | Until account deletion (then nulled) |
| Username, display name, bio, avatar | `users`, MinIO | Product feature | Until deletion (§9.2) |
| Password hash (argon2id) | `users` | Auth | Until deletion |
| TOTP secret, recovery hashes (encrypted) | `users` | 2FA | Until 2FA disable / deletion |
| IP addresses | `sessions` (first/last), `audit_logs`, Loki logs | Session review, abuse forensics | Sessions: life of session; audit: 365 d; logs: 90 d |
| Device labels (UA-derived) | `sessions` | F-AUTH-10 | Life of session |
| Message content & media | `messages`, `attachments`, MinIO | Product | Until deleted per §4.2(4) of foundation / auto-delete timers |
| Presence & last seen | Redis + `users.last_seen_at` | F-USER-5/6 | Snapshot only; no history kept |
| Push endpoints + keys | `push_subscriptions` | F-NOTIF-1 | Until session revoked/expired |
| Invite redemptions | `invites`, `audit_logs` | Admission audit | 365 d |
| Reports | `reports` | Moderation | 365 d after resolution |
| GeoIP city (derived, not stored) | computed for login emails only | §3.6 | Not persisted |

Minimization rules: no analytics/telemetry beyond Prometheus operational metrics (which
contain no user identifiers other than numeric IDs in low-cardinality form — never in
metric labels); no third-party CDNs/fonts/trackers (CSP enforces); GeoIP lookups run
locally against a bundled database, no external calls.

### 6.4 Backups (ties to NFR-5; procedure owned by docs/13)

Nightly `pg_dump` (custom format) + MinIO bucket sync staged locally, then pushed by
**restic** to an offsite S3-compatible bucket. restic provides client-side AES-256
encryption and dedup; repo password via sops. Retention: 7 daily, 4 weekly, 6 monthly.
Weekly `restic check --read-data-subset=10%`; quarterly timed restore drill must meet
RTO 4 h. Loki/Prometheus data is **excluded** from backups (operational, not
user-critical); `audit_logs` ride along inside pg_dump.

---

## 7. Input Handling & Injection Defenses

### 7.1 Validation strategy

- Global NestJS `ValidationPipe` with class-validator DTOs: `whitelist: true`,
  `forbidNonWhitelisted: true`, `transform: true`. Every REST body/query/param and every
  C→S WS payload passes a DTO; unknown fields are rejected (`VALIDATION_FAILED` with
  `errors[]` per foundation §6.2).
- Canonical limits (foundation §6.5) are enforced in DTOs *and* as DB `CHECK`/length
  constraints (defense in depth): message text ≤4096 UTF-16 units, caption ≤1024,
  username `^[a-z][a-z0-9_]{4,31}$`, etc.
- JSON body cap **64 KiB** on all routes except media upload endpoints; multipart is not
  used (chunks are raw PUT bodies, capped 8 MiB + 1 KiB framing).
- Entity ranges (F-MSG-2) are validated server-side: offsets/lengths within text bounds,
  no overlaps of the same type, `url` entities must parse as `http(s)` URLs.
- Unicode hygiene: usernames NFC-normalized and lowercased; zero-width/bidi control
  characters stripped from display names and chat titles (spoofing guard); message text
  preserved verbatim (it's content), but bidi controls are neutralized at render.

### 7.2 File upload hardening (F-MEDIA-1..7)

```mermaid
flowchart LR
    U[Chunked upload<br/>8 MiB chunks] --> A[Assemble + size check<br/>≤2 GiB]
    A --> B[Magic-byte sniff<br/>file-type lib]
    B -->|photo| C[sharp re-encode<br/>≤2560px JPEG/WebP<br/>EXIF/GPS stripped]
    B -->|video/gif| D[ffmpeg remux/transcode<br/>H.264/AAC MP4<br/>metadata stripped]
    B -->|other file| E[Stored verbatim<br/>download-only headers]
    C --> F[Thumbnail + blurhash]
    D --> F
    E --> G{ClamAV enabled?}
    F --> H[(MinIO<br/>private bucket, SSE-S3)]
    G -->|yes: clamd scan| H
    G -->|no| H
```

| Control | Decision |
|---|---|
| Type detection | Magic-byte sniffing (`file-type`); declared MIME and filename extension are advisory only. Mismatch on photo/video paths ⇒ `UNSUPPORTED_MEDIA_TYPE`. |
| Images sent "as photo" | Always fully re-encoded by sharp (longest side ≤2560 px, foundation §6.5). Re-encode destroys embedded exploits and strips **all** metadata including EXIF GPS. Animated images >1 frame routed to the GIF path. |
| Video/GIF | ffmpeg transcode/remux to H.264/AAC MP4 (F-MEDIA-2, F-MEDIA-12); container metadata dropped (`-map_metadata -1`). Workers run in a container with **no network**, read-only rootfs, non-root UID, 2 GiB memory limit, 10 min timeout. |
| "Send as file" originals | Stored verbatim (users expect byte-exact documents) — **but** always served with `Content-Disposition: attachment` and `Content-Type: application/octet-stream` for risky types (svg, html, xml, js, pdf served as attachment too). The client never inlines document previews except server-generated thumbnails. Users are warned that files sent as documents keep their metadata (incl. EXIF). |
| SVG | Never rendered inline anywhere (no sanitization attempted — download-only). Sticker pipeline accepts raster WebP only (foundation §6.5), so no SVG reaches an `<img>` context from stickers. |
| Size limits | 2 GiB/file; sticker 512 KiB; custom emoji 256 KiB; avatar 10 MiB pre-re-encode. Upload quotas per foundation §6.6. |
| Antivirus (optional) | `clamd` container behind a feature flag (`MEDIA_CLAMAV=on`), scanning document-type files ≤500 MiB asynchronously post-upload; positives quarantine the Attachment (download blocked, uploader + instance admins notified, audit `media.quarantined`). Off by default on the 16 GiB host; recommended if the instance grows. |
| Filenames | Stored as data, returned via `Content-Disposition` RFC 5987-encoded; path separators and control chars stripped; never used in filesystem paths (object keys are UUIDs). |

### 7.3 Link preview SSRF protections (F-MSG-14)

The preview fetcher (BullMQ worker) is the only component that fetches arbitrary
user-influenced URLs. Guards:

| Guard | Value |
|---|---|
| Scheme/port | `http`/`https` only; ports 80/443 only. |
| DNS pinning | Resolve first; **connect to the resolved IP** (defeats DNS rebinding); re-validate on every redirect hop. |
| IP denylist | Reject RFC 1918 (`10/8`, `172.16/12`, `192.168/16`), loopback `127/8`, link-local `169.254/16`, CGNAT `100.64/10`, `0.0.0.0/8`, multicast/reserved, and IPv6 `::1`, `fc00::/7`, `fe80::/10`, IPv4-mapped forms. Also reject the instance's own public IP. |
| Redirects | Max 3, each re-checked against all rules. |
| Timeouts / size | 5 s total per fetch; HTML read capped at 2 MiB; preview image download capped at 5 MiB and re-encoded via the §7.2 image path before storage. |
| Rate/cache | Previews cached in `link_previews` for 24 h keyed by normalized URL; ≤10 fetches/min per user; ≤2 preview fetch workers. |
| Identity | `User-Agent: PigeonLinkPreview/1.0 (+https://pigeon.example)`; no cookies, no auth headers, no non-idempotent methods. |

The same egress guard module is reused for bot webhook deliveries (P2, F-BOT-3) and
translation hooks (F-MSG-24), except webhooks additionally require HTTPS.

### 7.4 XSS strategy

- **No HTML anywhere in user content.** Message formatting is entity-based (F-MSG-2):
  plain text + `{type, offset, length}` ranges. React renders text nodes and builds
  elements from entities — there is no `dangerouslySetInnerHTML` in the codebase (ESLint
  rule `react/no-danger` set to `error`; CI-enforced).
- Link preview titles/descriptions, filenames, poll options, chat titles, bios: all
  rendered as text nodes; URLs validated to `http(s)` before becoming `href`
  (`javascript:` impossible); all outbound links get `rel="noopener noreferrer"
  target="_blank"`.
- CSP (§5.2) is the backstop: even an injected `<script>` string cannot execute
  (no inline script allowed).
- Service worker and push handlers treat payload fields as text (`textContent`, never
  `innerHTML`).

### 7.5 SQL injection & query safety

All data access goes through the ORM/query layer selected in
[docs/06-tsd.md](06-tsd.md) with **parameterized queries only**; string-built SQL is
banned by lint rule and code review. Postgres FTS (F-SRCH-1/3, D11) uses
`websearch_to_tsquery($1)` with the raw user string bound as a parameter (it safely
parses arbitrary input); search input additionally capped at 256 chars (foundation §6.5).
`LIKE`/prefix lookups escape `%_\`. The application DB role has table-level privileges
only (no DDL, no superuser, no UPDATE/DELETE on `audit_logs` per §2.5).

### 7.6 Rate limiting & brute force

Canonical values in foundation §6.6 are binding; implementation: Redis sliding-window
counters keyed per user/session/IP, enforced in a NestJS guard before business logic,
`429` + `Retry-After` + `RATE_LIMITED`. Lockout specifics: 5 failed logins/15 min per
account ⇒ 15 min account lockout (uniform error, resets on success); 20 failed/h per IP
⇒ IP-scoped block on auth routes; lockout events audit-logged. WS connect attempts
10/min per IP enforced at handshake.

### 7.7 CSRF stance

- REST mutations authenticate via `Authorization: Bearer` — a header a cross-site form
  cannot set ⇒ CSRF-immune by construction.
- The only cookie-authenticated endpoints are `POST /api/v1/auth/refresh` and
  `POST /api/v1/auth/logout`. Protections: `SameSite=Strict` + `Path=/api/v1/auth`
  cookie, plus server-side `Origin` header check (must equal the canonical origin or be
  absent for non-browser clients... absent-Origin browser requests to these routes are
  rejected). No state-changing GETs exist anywhere in the API (foundation §6.2 methods).
- Refresh returns a new access token in the JSON body only — no token in URLs, ever.

---

## 8. Abuse, Moderation & Audit Log

### 8.1 Report flow (F-ADMIN-3, F-ADMIN-4 — P2)

1. Member reports a message or user: `POST /api/v1/admin/reports` with reason ∈
   `spam` | `harassment` | `illegal_content` | `other` (+ ≤500-char note). Creates a
   `reports` row (`status = open`); reporter identity is stored but **not revealed** to
   the reported user.
2. Instance admins triage the queue (F-ADMIN-4): view the reported message (±0 context,
   §2.5), then `dismiss`, `delete_content` (delete-for-everyone tombstone), and/or
   sanction: group-level ban/restrict (F-ADMIN-1/2) or instance-level suspend
   (F-ADMIN-5).
3. Every transition writes an audit event; resolved reports retain resolver + timestamp;
   retention 365 d after resolution (§6.3).

Pre-P2, moderation inside chats already exists via chat-admin powers (F-GRP-6/8,
delete-for-everyone); instance-level issues are handled by the operator out-of-band.

### 8.2 Admin tools summary

| Tool | F-ID | Guard |
|---|---|---|
| Kick / ban from group | F-GRP-8 / F-ADMIN-1 | `can_ban_members` |
| Restrict member (read-only etc., optional expiry) | F-ADMIN-2 | `can_ban_members` |
| Delete any message in chat | F-MSG-9 (admin path) | `can_delete_messages` |
| Suspend / reactivate / delete account | F-ADMIN-5 | instance admin (+2FA, §2.5) |
| Invite management | F-AUTH-12 | instance admin |
| Report queue | F-ADMIN-4 | instance admin |
| Group "recent actions" log | F-ADMIN-7 | chat admins, last 48 h of that chat's admin actions |

### 8.3 Audit log events (`audit_logs`, F-ADMIN-6)

Append-only (DB grants per §2.5). Row shape: `id` (UUIDv7), `actor_user_id`, `action`,
`target_type` + `target_id`, `metadata` (JSONB, **never message text**), `ip`,
`created_at`. Retention 365 d, then pruned by a nightly job. Canonical event names:

| Action | Emitted when | Key metadata |
|---|---|---|
| `auth.login_success` / `auth.login_failed` | Login attempt resolved | device label, 2FA used |
| `auth.lockout` | Account or IP lockout triggered | scope, window |
| `auth.refresh_reuse_detected` | §3.5 reuse detection fired | session_id |
| `auth.password_changed` / `auth.password_reset` | F-AUTH-7/8 | sessions revoked count |
| `auth.totp_enabled` / `auth.totp_disabled` | F-AUTH-5 | — |
| `auth.recovery_code_used` | §3.4 | remaining count |
| `auth.qr_login` | §3.7 grant issued | approver session_id |
| `session.revoked` | Manual or security revocation | revoked_by (self/system) |
| `invite.created` / `invite.revoked` / `invite.redeemed` | F-AUTH-12 / F-AUTH-1 | invite_id, new user_id |
| `chat.member_banned` / `chat.member_restricted` | F-ADMIN-1/2 | chat_id, flags, expiry |
| `message.deleted_by_admin` | Admin delete-for-everyone | chat_id, message_id (no content) |
| `report.filed` / `report.resolved` | F-ADMIN-3/4 | reason, resolution |
| `admin.user_suspended` / `admin.user_reactivated` / `admin.user_deleted` | F-ADMIN-5 | target user_id |
| `media.quarantined` | ClamAV positive (§7.2) | attachment_id, signature name |
| `privacy.export_requested` / `privacy.export_downloaded` | F-SET-7 | export_id |
| `account.deletion_requested` / `account.deletion_cancelled` / `account.deletion_completed` | F-SET-4 | grace deadline |

Group-scoped moderation events are additionally surfaced to that group's admins as the
"recent actions" view (F-ADMIN-7); instance-wide events are visible only to instance
admins.

---

## 9. Privacy

### 9.1 Data export (F-SET-7, P2)

- `POST /api/v1/me/export` requires password re-auth (+TOTP if enabled). Async BullMQ
  job builds a ZIP: `profile.json`, `contacts.json`, `sessions.json`, per-chat
  `messages/<chat_id>.json` (all messages **visible to the user at export time** — the
  same set the app would show, including others' messages in their chats, since the UI
  already exposes them), and `media/` for attachments in those messages.
- Scope exclusions: other users' hidden/cleared state, secret-chat content (P3 —
  server cannot export what it cannot read), `audit_logs` of other actors.
- Limits: 1 export per 7 days per user; download via a single-use link valid 48 h;
  the ZIP is stored encrypted in a private MinIO bucket and deleted after download or
  72 h. Both request and download are audit-logged (§8.3).

### 9.2 Account deletion semantics (F-SET-4)

Grace period **7 days**: `account.deletion_requested` marks the account; logging in
during grace shows a cancel prompt (`account.deletion_cancelled`). After grace, per
foundation §4.2(12) (soft deletion, messages remain):

| Data | Outcome |
|---|---|
| `users` row | Retained with `deleted_at` set; `email`, `password_hash`, TOTP fields **nulled**; username released after 90 d quarantine (prevents immediate impersonation); display name replaced by "Deleted Account"; bio cleared. |
| Avatar, stories | Deleted from MinIO. |
| Sessions, push subscriptions, drafts, folders, notification settings, contacts (both directions), blocks (both directions), read markers | Hard-deleted. |
| Messages & attachments they sent | **Retained** (other members' conversation integrity), attributed to "Deleted Account". Users are told before confirming; they may bulk delete-for-everyone within the 48 h window (or ask chat admins) beforehand. |
| Reactions, poll votes | Retained but anonymized in aggregate displays (who-reacted lists omit deleted accounts). |
| Owned groups/channels | Deletion is blocked until ownership is transferred (F-GRP-14) or the chat is deleted. |
| `audit_logs`, `reports`, `invites` referencing them | Retained for their own retention windows (pseudonymous user_id remains as actor/target). |
| Backups | Deleted data ages out of backups with retention (≤6 months, §6.4); no selective backup rewriting. |

Instance-admin deletion of an account (F-ADMIN-5) follows the same pipeline without the
grace period.

### 9.3 Presence & read-receipt privacy

- **Last seen / online (F-USER-6, F-SET-5 P1):** visibility setting `everyone` |
  `contacts` | `nobody`. Reciprocity: users hiding their last seen get only coarse
  buckets for others ("recently", "within a week", "within a month"). Until P1 ships,
  P0 behavior is `everyone` (instance is a closed friend group). Blocks always hide
  presence regardless of settings (F-USER-8).
- **Read receipts (F-MSG-11):** cannot be disabled. `last_read_seq` is functional
  infrastructure (unread counts, D10 delivery model); concealing it would break sync
  semantics. This is documented user-facing. Only chat members see read state, and only
  for their own sent messages.
- **Typing indicators:** suppressed toward users you blocked / who blocked you.
- **Profile photo & group-add privacy** follow F-SET-5 (`everyone`/`contacts`/`nobody`)
  in P1.
- **Stories (P2):** viewer lists (F-STORY-4) are visible to the author only.

---

## 10. E2EE Roadmap (P3)

Per deviations D3 and F-MSG-25: **roadmap only** — no implementation before P3. Sketch
so earlier phases don't paint us into a corner:

- **Protocol:** X3DH for session establishment + Double Ratchet for message keys
  (Signal-style), 1:1 secret chats only (no group E2EE — sender-key complexity is out of
  scope at 30 users). Identity keys Ed25519; prekeys X25519; AEAD AES-256-GCM;
  libsignal-compatible primitives via `libsignal-client` WASM or audited equivalents.
- **Server role shrinks to:** prekey directory (identity key, signed prekey, one-time
  prekey bundles per device), ciphertext relay reusing the existing `seq` transport, and
  encrypted-attachment blob store (client encrypts media with a random key sent inside
  the ratchet, server stores opaque blobs).
- **What breaks and is accepted:** no server-side FTS for secret chats (client-side
  Dexie search only); no server thumbnails/transcodes/link previews (client-generated);
  no multi-device history sync (sessions are per-device; new devices start empty); no
  export of secret-chat content via §9.1.
- **Device key management:** per-device key pairs stored in IndexedDB
  (non-extractable where WebCrypto allows); safety-number verification UI (QR + 60-digit
  code); key-change warnings in-chat.
- **Why deferred:** (a) the operator-trust model (D3) already covers the group's actual
  threat perception; (b) web-only clients cannot store keys in hardware — an XSS or
  malicious deploy can exfiltrate keys, so E2EE on a self-hosted web app defends mainly
  against *post-hoc* server seizure, a modest gain for very high complexity; (c) it
  invalidates search/preview/export features users rely on daily. Decision: revisit at
  P3 with a dedicated design doc.

Pre-P3 accommodations already in this design: per-device sessions (§3.5) map cleanly to
per-device key stores; `Message.type` enum can gain `encrypted`; attachments already
support opaque blobs.

---

## 11. Logging & Audit Rules

Structured JSON logs (pino) → Loki; 90 d retention (§6.3).

**Always logged (API/WS/workers):** request id, route/event name, method, status,
latency, `user_id`, `session_id`, IP, byte sizes, rate-limit verdicts, error `code`
constants, job ids.

**Never logged — CI-enforced redaction list** (pino `redact` paths + log-schema test in
docs/12): message text/captions/drafts (**message content in logs is forbidden, no
exceptions — including in error/debug paths and stack-trace context**), passwords, access/refresh
tokens, `pigeon_rt` cookie (all `Cookie`/`Set-Cookie` headers dropped), TOTP secrets and
codes, recovery codes, invite codes, presigned URL query strings (URL logged only up to
`?`), push payload bodies, `Authorization` headers, email bodies, export ZIP paths,
search query strings (logged as length + result count only).

Crash reporting: unhandled-exception stack traces pass the same redaction serializer;
request bodies are never attached to error logs. Prometheus metrics use bounded label
sets (route template, status class) — never user ids, chat ids, usernames, or free text
in labels. Grafana/Loki/Prometheus UIs are not exposed publicly (VPN/SSH tunnel only —
docs/13).

The `audit_logs` table (§8.3) is the durable security record; Loki is operational and
disposable.

---

## 12. Dependency & Supply-Chain Security

| Control | Decision |
|---|---|
| Lockfiles | `package-lock.json` committed for web + server; CI uses `npm ci` only; lockfile changes require review. |
| Vulnerability scanning | `npm audit --audit-level=high` + **osv-scanner** in CI on every PR; high/critical fail the build (documented waiver file with expiry for false positives). |
| Image scanning | **Trivy** scans built images in CI (fail on critical) and weekly against the running tags (cron workflow) to catch newly disclosed CVEs. |
| Updates | **Renovate** weekly batch PRs; security advisories raise immediate PRs; Docker base images (`node:22-slim`, `postgres:16`, `redis:7`, `minio`, `caddy:2`) pinned by digest and bumped via Renovate. |
| Actions hygiene | All GitHub Actions pinned to full commit SHA; `GITHUB_TOKEN` permissions default `contents: read`; deploy environment requires operator approval (§2.6). |
| Runtime hardening | Containers run non-root with `no-new-privileges`; read-only rootfs + tmpfs where possible (API, workers, Caddy); no `latest` tags in production Compose; inter-service ports on the internal network only. |
| Provenance | Images built only from `main` in CI, tagged `sha-<gitsha>`; the VPS pulls from GHCR by digest recorded in the deploy manifest. |
| Repo access | GitHub org 2FA required; branch protection on `main` (PR + 1 review + green CI); secret-scanning + push protection enabled. |
| npm publish surface | Private packages none; `ignore-scripts=true` in CI `.npmrc` for install (build scripts explicitly allowed per-package via `@lavamoat/allow-scripts` allowlist). |

---

## 13. Security Testing

Owned execution-wise by [docs/12-test-plan.md](12-test-plan.md); this section defines
the program. Security TCs use the standard `TC-<MOD>-<n>` scheme and trace to the FRs
derived from F-AUTH-\*, F-ADMIN-\*, and the NFRs.

| Activity | Tooling / cadence |
|---|---|
| SAST | Semgrep (`p/typescript`, `p/nodejs`, custom rules: no `dangerouslySetInnerHTML`, no string-built SQL, no `child_process` with user input) on every PR; ESLint security rules as fast pre-commit layer. |
| Dependency scan | §12 (npm audit + osv-scanner per PR; Trivy weekly). |
| Secret scanning | gitleaks in CI + GitHub push protection. |
| DAST | OWASP ZAP baseline scan against the staging stack in the nightly CI pipeline (spidering authenticated with a seeded test user). |
| Negative authz tests | Mandatory per module in docs/12: every chat-scoped endpoint has a "non-member requests it" TC expecting `CHAT_ACCESS_DENIED`/`FORBIDDEN`; every owner-scoped resource has a cross-user TC. |
| Abuse tests | Rate-limit conformance TCs against §6.6 values; upload-type-confusion TCs (polyglot files, mislabeled MIME); SSRF TCs against §7.3 denylist incl. redirect and DNS-rebinding cases. |
| Log hygiene test | Automated TC greps captured logs from an E2E run for seeded message text, tokens, and codes — any hit fails (enforces §11). |
| Restore drill | Quarterly, per §6.4 / docs/13; validates NFR-5. |
| Annual self-pentest | One-day checklist run by the operator + one technical member each January, covering: auth flows (stuffing, lockout, reuse detection, TOTP ticket abuse, QR flow (if F-AUTH-13 accepted)), IDOR sweep with two accounts, upload polyglots, SSRF probes (incl. `169.254.169.254` and rebinding), header/CSP verification (Mozilla Observatory), session fixation/logout completeness, invite brute-force feasibility, admin-route access as plain member, dependency/image scan review, backup restore + key inventory check (§6.2 rotation dates). Findings filed as issues with severity + fix SLA (critical 7 d, high 30 d). |

---

## 14. Open Questions

1. **QR login lacks a dedicated F-ID.** §3.7 is required by this design but foundation
   §3.1 has no `F-AUTH-13`; it currently shelters under F-AUTH-9/10. Change request:
   add `F-AUTH-13 QR login (second device)` (suggested phase P1) so SRS/UC/TC can trace
   to it cleanly.
2. **Instance-admin flag column name.** §2.5/§4.1 assume a boolean instance-admin flag
   on User; docs/07-erd.md owns the column name. Needs confirmation there (suggested:
   `users.is_instance_admin`) — flag creation is CLI-only per this doc.
3. **Read-receipt opt-out.** §9.3 declares read receipts non-concealable, matching D10
   and the ReadMarker model, but F-SET-5's wording ("privacy settings") could be read to
   include them. Foundation should confirm read receipts are excluded from F-SET-5 scope.
4. **Mandatory 2FA for instance admins** (§2.5) is a policy this doc introduces; it is
   not stated in foundation F-AUTH-5 (optional TOTP). Needs ratification, since it
   affects onboarding of the first admin account.
5. **Email verification is lazy** (§3.3): unverified emails can't be used for password
   reset. If the SRS instead requires verified email at registration, the onboarding
   flow gains a step — confirm which way doc 02 specifies it.
6. **ClamAV default-off** (§7.2) trades memory (~1.3 GiB resident) for malware scanning
   in a trusted group. Revisit if the instance federates or membership policy loosens.
7. **Plaintext registration invite codes** (§3.3): accepted risk for re-display
   convenience. If doc 02 classifies invite codes as credentials, switch to
   hash-at-rest + show-once and update F-AUTH-12 UX accordingly.

---

*End of Security & Privacy Design v0.1.*
