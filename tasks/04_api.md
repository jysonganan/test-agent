# Task 04 — REST API Layer

## Goal

Implement all FastAPI route handlers defined in `docs/specs/api_contracts.md`. Route handlers must be thin: validate input, delegate to services or the agent, persist results, and return typed responses.

## Requirements

- Versioned router prefix `/api/v1`.
- All routes are `async def`.
- SQLAlchemy sessions injected via `Depends(get_db)`.
- `X-Request-ID` header generated server-side (UUID4) if not provided by client; echoed in response.
- Global exception handlers map `FinanceToolError` subclasses and `ValidationError` to structured error envelopes.
- Response disclaimer enforcement: middleware or serialiser checks that all `QueryResponse.response` strings contain the safety disclaimer.
- Pagination on `GET /sessions/{id}/messages`.

## Files to Create / Edit

| File | Purpose |
|---|---|
| `app/api/v1/__init__.py` | Package marker |
| `app/api/v1/router.py` | Aggregates all v1 sub-routers |
| `app/api/v1/query.py` | `POST /query` handler |
| `app/api/v1/sessions.py` | `GET /sessions/{id}`, `GET /sessions/{id}/messages` handlers |
| `app/api/v1/health.py` | `GET /health` handler; checks DB connectivity |
| `app/api/dependencies.py` | `get_db`, `get_request_id` FastAPI dependencies |
| `app/api/middleware.py` | Request ID injection; disclaimer enforcement middleware |
| `app/api/errors.py` | Exception handlers; `ErrorEnvelope` schema |
| `app/main.py` | Mount v1 router; register middleware and exception handlers |
| `app/services/session_service.py` | `get_or_create_session`, `save_message`, `save_tool_calls`, `save_analysis_result` |

## Acceptance Criteria

1. `POST /api/v1/query` with a valid body returns 200 with the correct response schema.
2. `POST /api/v1/query` with an unknown `session_id` returns 404 with `SESSION_NOT_FOUND` code.
3. `POST /api/v1/query` with `query=""` returns 400 with `INVALID_QUERY` code.
4. `GET /api/v1/sessions/{id}` returns 200 with correct fields.
5. `GET /api/v1/sessions/{id}` for non-existent ID returns 404.
6. `GET /api/v1/sessions/{id}/messages?limit=2&offset=0` returns at most 2 messages.
7. `GET /api/v1/health` returns 200 with `{"status": "ok", "db": "ok"}` when DB is reachable.
8. All responses include the `X-Request-ID` header.
9. Any `QueryResponse.response` that lacks the disclaimer is automatically appended before returning.
10. `pytest tests/api/` passes against a test SQLite DB.

## Definition of Done

- No business logic in route handlers; all delegated to services or agent.
- `mypy app/api/` passes.
- `ruff check .` passes.
- Integration tests cover all endpoints and error cases listed above.
- Test client uses `pytest-asyncio` and an in-memory SQLite database (no mocking of the ORM layer).
