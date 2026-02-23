# Frontend Deep Dive (NDA-Sanitized)

## Scope
This document summarizes frontend architecture and implementation patterns for the student app.

## App Structure
- React Native app with feature-first modules.
- Core flows:
  - Authentication and account setup
  - Dashboard and test discovery
  - Test configuration and attempt runner
  - Results/review
  - Competitions
  - Notifications
  - Help/feedback

## Contract Handling
- Frontend assumes server envelope semantics and maps errors to user-safe messages.
- Empty-state APIs are treated as successful states, not exceptions.
- Known state branches handled explicitly:
  - competition `scheduled`
  - competition `paymentRequired`
  - competition `join closed` conflict
  - rate limited actions (`429`)

## UX Reliability Patterns
- Defensive rendering for partial payloads.
- Controlled retries and timeout messaging for network volatility.
- Stable handling of `401` token expiry and re-auth transitions.
- Validation surfaced near form fields to reduce submission churn.

## Support and Feedback
- FAQ screen consumes `GET /student/help/faqs`.
- Feedback form posts to `POST /student/feedback` with typed categories and metadata (`appVersion`, `device`, `screen`).

## Frontend Metrics to Track
- Crash-free sessions: `[Metric Placeholder]`
- API failure rate by screen: `[Metric Placeholder]`
- Completion rate for test attempt flow: `[Metric Placeholder]`
- Competition participation conversion: `[Metric Placeholder]`

