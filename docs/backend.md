# Backend Deep Dive (NDA-Sanitized)

## Service Overview
Backend is a TypeScript Node.js API layer with modular route groups for auth, tests, competitions, notifications, analytics, and support.

## Key Flows

### 1) Test Engine Lifecycle
- Start config session
- Save constraints (subjects/chapters/topics/count/difficulty)
- Finalize and issue attempt
- Record answers
- Submit attempt and compute analytics
- Serve result and review

### 2) Competition Lifecycle
- Admin creates competition (schedule + constraints + optional paid flag)
- Student lists competitions by status (`active|upcoming|ended`)
- Student participates with deterministic branching:
  - scheduled
  - active attempt
  - payment required
  - join closed (`409`)
- Leaderboard endpoint provides ranked results

### 3) Notification Lifecycle
- Student registers device token
- Admin creates broadcast/targeted notifications
- Backend resolves target token list and dispatches push batches
- Invalid tokens are cleaned up

## API Additions for Frontend

### POST `/student/feedback`
Auth required.

Request:
```json
{
  "category": "bug|ui|feature|other",
  "subject": "short title",
  "message": "detailed feedback",
  "screen": "optional screen name",
  "appVersion": "1.0.0.7",
  "device": "optional"
}
```

Success (`201`):
```json
{
  "ok": true,
  "data": { "id": 123, "createdAt": "2026-02-23T10:00:00.000Z" }
}
```

Validation (`400`) and rate limit (`429`) return standard error envelope.

### GET `/student/help/faqs`
Auth required.

Success (`200`):
```json
{
  "ok": true,
  "data": [
    {
      "id": 1,
      "category": "Account",
      "question": "How do I reset my password?",
      "answer": "Use forgot password on login.",
      "order": 1,
      "isActive": true
    }
  ]
}
```

No data returns `200` with `data: []`.

## Contract and Compatibility Decisions
- `ok/data` and `ok/error.message` envelope standard.
- Empty lists return `200`.
- Competition list now includes stable arrays.
- DB schema variation is tolerated using column-existence checks for optional fields.

## Data and Selection Logic
- Question selection respects subject/chapter/topic constraints and difficulty distribution.
- Shortfall is surfaced when strict constraints cannot satisfy target count.
- Recency control combines durable DB records with cache acceleration.

## Operational Notes
- Cloud Run deployment model with health checks.
- Redis and DB health exposed by health status endpoint.
- Structured logging used for push delivery and token lifecycle visibility.

