# API Contract Standards (NDA-Sanitized)

## Envelope Standard

### Success
```json
{
  "ok": true,
  "data": {}
}
```

### Error
```json
{
  "ok": false,
  "error": {
    "message": "Human-readable error message"
  }
}
```

## Status Semantics
- `200`: successful request (including valid empty list)
- `201`: resource created
- `400`: validation or malformed payload
- `401`: missing/invalid auth
- `403`: authenticated but forbidden
- `404`: specific resource not found
- `409`: domain conflict (for example, join window closed)
- `429`: rate-limited
- `500`: unexpected server error

## Empty-State Rule
List endpoints should return `200` with empty arrays, never `404` for valid queries with no records.

Example:
```json
{
  "ok": true,
  "data": []
}
```

## Competition API Contract

### GET `/student/competitions?status=active|upcoming|ended`
- Always returns `200`.
- Returns arrays for payload consumption (empty allowed).

### POST `/student/competitions/:id/participate`
Possible outcomes:
- scheduled:
```json
{
  "ok": true,
  "status": "scheduled",
  "startsAt": "2026-02-23T16:00:00.000Z"
}
```
- active:
```json
{
  "ok": true,
  "competitionId": 12,
  "attempt": {}
}
```
- paid:
```json
{
  "ok": false,
  "paymentRequired": true,
  "amount": 199,
  "currency": "INR"
}
```
- join closed:
```json
{
  "ok": false,
  "error": { "message": "Join window closed" }
}
```

## Feedback API Contract

### POST `/student/feedback`
- Auth required.
- `201` on success with feedback record id and timestamp.
- `400` for validation errors.
- `429` for rate-limit violation.

## Help API Contract

### GET `/student/help/faqs`
- Auth required.
- `200` with FAQ list.
- `200` with empty `data: []` when no records.

## Backward Compatibility Rules
- Prefer additive fields.
- Preserve old keys through migration windows.
- Keep envelope stable across versions.
- Avoid introducing new error body shapes per endpoint.

