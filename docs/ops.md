# Operations and Reliability (NDA-Sanitized)

## Deployment Model
- Containerized backend deployed on managed cloud runtime.
- Environment-driven configuration for DB, cache, CORS, and messaging credentials.
- Health endpoint used for quick release validation and post-deploy smoke checks.

## Pre-Deploy Checklist
1. Build TypeScript artifacts.
2. Verify critical route contracts:
   - auth/register/login
   - test start/answer/submit/review
   - competitions list/participate
   - notifications token/register/list
   - feedback/help APIs
3. Validate CORS allowlist values for admin and student surfaces.
4. Confirm secret availability for push/messaging provider.

## Observability
- Monitor:
  - 5xx rate
  - p95 latency
  - auth failures
  - rate-limit spikes
  - push delivery failures
- Use endpoint-level logs during rollout windows for competition and notification paths.

## Incident Response Basics
1. Identify route and status-code spike.
2. Classify as contract, validation, data, or infra issue.
3. Apply quick mitigation (rollback/feature disable/degrade path).
4. Patch and redeploy.
5. Verify with targeted smoke tests and telemetry.

## Cost Controls
- Keep Redis usage bounded to hot paths.
- Use PostgreSQL for durable recency/repeat-control windows.
- Avoid over-fetching in high-frequency endpoints.
- Periodically prune stale auxiliary records.

## Release Readiness Signals
- Critical user journeys pass smoke test.
- Error envelope consistency verified.
- No blocking 5xx in last validation window.
- App-store testing responses aligned with current shipped features only.

