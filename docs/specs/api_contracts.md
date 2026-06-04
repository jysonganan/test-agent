# API Contracts

Base path: `/api/v1`

All requests and responses use `Content-Type: application/json`.

All timestamps are ISO 8601 UTC (e.g. `2026-06-03T12:00:00Z`).

---

## Endpoints

### POST /api/v1/query

Submit a natural-language financial analysis query. Starts a new session if `session_id` is omitted.

**Request Body**

```json
{
  "session_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",  // optional
  "query": "What is the 1-year Sharpe ratio for AAPL?",
  "context": {}  // optional arbitrary key-value metadata
}
```

| Field | Type | Required | Constraints |
|---|---|---|---|
| `session_id` | UUID string | No | Must reference an existing session if provided |
| `query` | string | Yes | 1–2000 characters |
| `context` | object | No | Max 4 KB serialised |

**Response 200 OK**

```json
{
  "session_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "response": "AAPL's annualised Sharpe ratio over the past year was 1.42, assuming a risk-free rate of 5%. [Analysis only — not financial advice.]",
  "tool_calls": [
    {
      "tool_name": "get_price_data",
      "inputs": { "ticker": "AAPL", "start_date": "2025-06-03", "end_date": "2026-06-03", "interval": "1d" },
      "outputs": { "ticker": "AAPL", "rows": "...", "currency": "USD" },
      "error": null,
      "duration_ms": 312
    },
    {
      "tool_name": "compute_metrics",
      "inputs": { "ticker": "AAPL", "start_date": "2025-06-03", "end_date": "2026-06-03", "risk_free_rate": 0.05 },
      "outputs": { "sharpe_ratio": 1.42, "annualised_return": 0.18, "annualised_volatility": 0.22 },
      "error": null,
      "duration_ms": 4
    }
  ],
  "created_at": "2026-06-03T12:00:00Z"
}
```

**Error Responses**

| Status | Code | Description |
|---|---|---|
| 400 | `INVALID_QUERY` | Query is empty or exceeds 2000 chars |
| 404 | `SESSION_NOT_FOUND` | Provided `session_id` does not exist |
| 422 | `VALIDATION_ERROR` | Pydantic validation failure |
| 500 | `AGENT_ERROR` | Unhandled error from agent run |
| 503 | `LLM_UNAVAILABLE` | OpenAI API unreachable |

---

### GET /api/v1/sessions/{session_id}

Retrieve metadata for a session.

**Path Parameters**

| Param | Type | Description |
|---|---|---|
| `session_id` | UUID | Session identifier |

**Response 200 OK**

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "title": "AAPL Sharpe ratio analysis",
  "created_at": "2026-06-03T12:00:00Z",
  "updated_at": "2026-06-03T12:01:30Z",
  "message_count": 2
}
```

**Error Responses**

| Status | Code | Description |
|---|---|---|
| 404 | `SESSION_NOT_FOUND` | Session does not exist |

---

### GET /api/v1/sessions/{session_id}/messages

List all messages in a session, oldest first.

**Path Parameters**

| Param | Type | Description |
|---|---|---|
| `session_id` | UUID | Session identifier |

**Query Parameters**

| Param | Type | Default | Description |
|---|---|---|---|
| `limit` | int | 50 | 1–200 |
| `offset` | int | 0 | Pagination offset |

**Response 200 OK**

```json
{
  "session_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "total": 4,
  "messages": [
    { "id": "...", "role": "user", "content": "...", "created_at": "..." },
    { "id": "...", "role": "assistant", "content": "...", "created_at": "..." }
  ]
}
```

---

### GET /api/v1/health

Liveness and readiness probe.

**Response 200 OK**

```json
{
  "status": "ok",
  "db": "ok",
  "version": "0.1.0"
}
```

**Response 200 OK (degraded)**

```json
{
  "status": "degraded",
  "db": "error",
  "version": "0.1.0"
}
```

> Returns HTTP 200 even when degraded so load balancers can route; callers check the `status` field.

---

## Error Envelope

All error responses use a consistent envelope:

```json
{
  "error": {
    "code": "SESSION_NOT_FOUND",
    "message": "Session 3fa85f64 does not exist.",
    "request_id": "req_abc123"
  }
}
```

---

## Headers

| Header | Direction | Description |
|---|---|---|
| `X-Request-ID` | Request/Response | UUID echoed back; generated server-side if absent |
| `Content-Type` | Both | `application/json` required |

---

## Versioning

The API is versioned via the URL path (`/api/v1/`). Breaking changes bump the major version.

---

## Safety Disclaimer

All `response` strings returned by `POST /api/v1/query` must include the disclaimer:

> `[Analysis only — not financial advice.]`

This is enforced in the agent system prompt and validated in the response serialiser.
