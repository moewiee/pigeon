# Pigeon Documentation

| Field   | Value      |
|---------|------------|
| Version | 0.1        |
| Status  | Draft      |
| Date    | 2026-07-03 |
| Product | Pigeon     |

**Pigeon** is a self-hosted Telegram Web clone built for a single, private friend group of about 30 people. It reproduces the Telegram Web chat experience — direct messages, groups, channels, media, reactions, search, and realtime presence — as a small, operable single-node deployment that the Host runs and maintains, with 11 documented, deliberate deviations from real Telegram. This suite is the complete, decision-level specification for that product: scope, requirements, design, data model, APIs, operations, and delivery plan.

## How to read this suite

Every document is self-contained but leans on `00-foundation.md` as the single source of truth for feature IDs (F-IDs), entities, limits, conventions, and the NFR-1..6 SLO anchors. Start with the foundation if you plan to read more than one doc. Otherwise pick the path that matches your role:

- **Product / stakeholder:** `01-prd.md` → `03-use-cases.md` → `14-roadmap.md` — the "what and why," the user-facing flows, and when it ships.
- **Implementer:** `00-foundation.md` → `05-hld.md` → `06-tsd.md` → `07-erd.md` → `08-api-rest.md` → `09-api-realtime.md` — canonical scope, then architecture down to code-level and wire-level contracts.
- **Operator / SRE:** `10-sla-slo.md` → `13-deployment-ops.md` → `11-security.md` — reliability targets, how to run and recover it, and how it's hardened.

## Document index

| # | File | Title | Purpose | Primary audience |
|---|------|-------|---------|------------------|
| 00 | [00-foundation.md](00-foundation.md) | Foundation & Conventions | Canonical scope, 142-feature inventory, 32-entity model, stack, conventions, glossary | Everyone |
| 01 | [01-prd.md](01-prd.md) | Product Requirements Document | Problem, personas, journeys, prioritized features, success metrics, release gates | Product |
| 02 | [02-srs.md](02-srs.md) | Software Requirements Specification | 156 functional + 37 non-functional requirements with acceptance criteria | Product, QA, Implementers |
| 03 | [03-use-cases.md](03-use-cases.md) | Use Cases | Actor catalogue, use-case diagram, 30 detailed use cases + sequence diagrams | Product, QA |
| 04 | [04-fsd.md](04-fsd.md) | Functional Specification Document | Behavioral contract: screens, states, validation, permissions, error copy | Implementers, QA |
| 05 | [05-hld.md](05-hld.md) | High Level Design | Architecture, container/component views, key sequence flows | Implementers, Operators |
| 06 | [06-tsd.md](06-tsd.md) | Technical Specification Document | Low-level design: module layout, write path, sync protocol, pipelines | Implementers |
| 07 | [07-erd.md](07-erd.md) | ERD & Data Dictionary | Entity diagrams, column-level dictionary, indexes, retention, migrations | Implementers |
| 08 | [08-api-rest.md](08-api-rest.md) | REST API Reference | Conventions + all endpoint operations (see also `api/openapi.yaml`) | Implementers |
| 09 | [09-api-realtime.md](09-api-realtime.md) | Realtime WebSocket Protocol | Socket.IO transport, connection lifecycle, event catalogue, gap recovery | Implementers |
| 10 | [10-sla-slo.md](10-sla-slo.md) | SLA, SLOs & Error Budgets | SLIs, targets, burn-rate alerting, incident matrix, backup RPO/RTO | Operators |
| 11 | [11-security.md](11-security.md) | Security & Privacy Design | Trust model, STRIDE threats, auth, authz, hardening, privacy, E2EE roadmap | Operators, Implementers |
| 12 | [12-test-plan.md](12-test-plan.md) | Test Plan | Strategy, test levels, 124 test cases, traceability matrix, release checklist | QA, Implementers |
| 13 | [13-deployment-ops.md](13-deployment-ops.md) | Deployment & Operations Runbook | Topology, Compose inventory, CI/CD, backups, 12 operational runbooks | Operators |
| 14 | [14-roadmap.md](14-roadmap.md) | Roadmap & Milestones | Phases P0–P3, M0–M5 milestones, critical path, risk register | Product, Implementers |
| — | [../api/openapi.yaml](../api/openapi.yaml) | OpenAPI 3.1 Spec | Machine-readable REST contract, companion to `08-api-rest.md` | Implementers, tooling |

## Document conventions

- **Versioning.** Each document carries an independent `Version` (currently all `0.1`) in its header table. Breaking changes to canonical items in `00-foundation.md` bump the foundation and cascade to siblings on their next revision.
- **Status.** `Draft` = under active authoring, not yet reviewed. `Review` = feature-complete, awaiting Host sign-off. `Approved` = accepted as the baseline for implementation.
- **ID schemes.** F-IDs (features), FR-/NFR-* (requirements), UC-* (use cases), TC-* (test cases), RB-* (runbooks), SM-* (success metrics), SLI-* (indicators). All F-IDs, entity names, WS event names, error codes, limits, and NFR-1..6 originate in `00-foundation.md`; other docs reuse them verbatim rather than redefine them. See the foundation's conventions and glossary for the authoritative list.

## Current status

All 15 documents plus `api/openapi.yaml` are **Version 0.1, Draft, dated 2026-07-03**. The next step is review by the Host; once approved, work begins on P0 milestone **M0** as defined in [14-roadmap.md](14-roadmap.md).
