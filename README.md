# DocQuest Student Platform (NDA-Sanitized Case Study)

Mobile-first exam preparation platform with timed tests, competition workflows, review analytics, and push-notification driven engagement.

## NDA Scope Disclaimer
This document is intentionally sanitized for public display. It excludes client identity, private infrastructure identifiers, internal URLs, secrets, and user data.

## Problem Statement
Students needed a reliable exam-practice experience with configurable test generation, fair question selection, low-repeat exposure, and stable attempt lifecycles. The system also had to support competition windows, notification deep links, and rapid API iteration without breaking mobile releases.

## Solution Overview
- React Native student app with modular feature flows (auth, dashboard, test builder, attempt runner, review, competitions, support).
- Node.js + TypeScript backend with contract-first APIs.
- PostgreSQL for durable state, Redis for hot-path and recency acceleration, Cloud Run for managed deployment.
- Standardized error envelopes and backward-compatible API behavior for mobile stability.

## Architecture Overview
```mermaid
flowchart TD
    M[Student Mobile App] -->|JWT REST APIs| B[Backend API]
    A[Admin Panel/Tools] -->|Admin APIs| B
    B --> AUTH[Auth + Session]
    B --> TEST[Test Config + Attempt Engine]
    B --> COMP[Competition Service]
    B --> NOTIF[Notification Service]
    B --> HELP[Help/Feedback APIs]
    TEST --> PG[(PostgreSQL)]
    COMP --> PG
    AUTH --> PG
    HELP --> PG
    TEST --> R[(Redis)]
    COMP --> R
    NOTIF --> FCM[Push Provider]
    OBS[Logs + Health + Alerts] --- B
```

## Tech Stack
| Layer | Stack |
| --- | --- |
| Frontend | React Native, TypeScript, Axios |
| Backend | Node.js, TypeScript, Express-style routing |
| Data | PostgreSQL, Redis |
| Infra | Docker, Cloud Run, Cloud Storage, Secret Manager |
| Delivery | GitHub + container deployment pipeline |

## Frontend Engineering Highlights
- Defensive parsing for API shape drift and optional fields.
- Stable navigation and state boundaries for auth, tests, competitions, notifications, and account.
- Contract-aware handling for `409`, `429`, and empty states (`200 + []`) to prevent false crash flows.
- Support surfaces for FAQ and feedback without requiring backend schema coupling on client.

See `showcase/docs/frontend.md`.

## Backend Engineering Highlights
- Multi-step test configuration and attempt lifecycle (start, answer, submit, result, review).
- Competition participation flow with schedule, join-window, and paid-state branching.
- Notification pipeline with device token registration + admin-triggered push fan-out.
- Backward-compatible DB column handling to protect older environments during rollout.
- New APIs:
  - `POST /student/feedback`
  - `GET /student/help/faqs`

See `showcase/docs/backend.md`.

## Reliability and Contract Discipline
- Success envelope: `{ "ok": true, "data": ... }`
- Error envelope: `{ "ok": false, "error": { "message": "..." } }`
- Empty collections use `200` with `[]` instead of `404`.
- Competition join-closed returns `409` with a stable message.

See `showcase/docs/api-contract.md`.

## Performance and Cost Decisions
- Redis for short-lived/high-frequency read paths.
- PostgreSQL-backed recency tracking for durable repeat-control logic.
- Optimized selection path to reduce redundant queries under active attempt load.

See `showcase/docs/ops.md`.

## Testing and Release Readiness
- Closed testing with iterative bug-fix loops across auth, media URLs, dashboard contracts, and competitions.
- Route-level validation and explicit error messaging for mobile recovery.
- Health checks and deployment gating before production rollouts.

## Outcomes (Sanitized)
- Improved stability across critical student journeys.
- Faster resolution for API/frontend contract mismatches.
- Reduced operational friction in competitions and notifications.
- Stronger production readiness evidence for app-store review cycles.

## Roadmap
- Expand FAQ/admin management UX.
- Improve competition result visibility and richer post-attempt insights.
- Add deeper observability dashboards for endpoint SLO tracking.
- Continue cost tuning for cache/database blend as usage scales.

