# Task 01 — Project Scaffold

## Goal

Create the full project directory structure, dependency manifest, configuration layer, Docker files, and database initialisation so that subsequent tasks have a working skeleton to build on.

## Requirements

- Python 3.12+
- FastAPI + uvicorn[standard]
- OpenAI Agents SDK (`openai-agents`)
- SQLAlchemy 2.x with async support (`sqlalchemy[asyncio]`, `aiosqlite` for dev, `asyncpg` for prod)
- Pydantic v2 + `pydantic-settings`
- httpx (for external data fetches)
- yfinance (price data)
- numpy, scipy (financial calculations)
- pytest + pytest-asyncio + httpx (test client)
- Docker multi-stage build; non-root runtime user

## Files to Create / Edit

| File | Purpose |
|---|---|
| `pyproject.toml` | PEP 517 build config; all dependencies; `[dev]` extras for test/lint |
| `.env.example` | All required env vars with placeholder values |
| `app/__init__.py` | Package marker |
| `app/config.py` | `pydantic-settings` `Settings` class; reads `.env` |
| `app/main.py` | FastAPI app factory; lifespan; mounts router; health check stub |
| `app/db/__init__.py` | Package marker |
| `app/db/session.py` | Async SQLAlchemy engine + `AsyncSession` factory; `get_db` dependency |
| `app/db/base.py` | Declarative `Base`; imports all models so Alembic sees them |
| `app/models/__init__.py` | Package marker |
| `app/schemas/__init__.py` | Package marker |
| `app/tools/__init__.py` | Package marker |
| `app/agent/__init__.py` | Package marker |
| `app/api/__init__.py` | Package marker |
| `app/services/__init__.py` | Package marker |
| `Dockerfile` | Multi-stage; builder + runtime; non-root user |
| `docker-compose.yml` | `app` + `db` (postgres:16-alpine) services |
| `.dockerignore` | Excludes `.git`, `__pycache__`, `.env`, `tests/` |
| `alembic.ini` | Alembic config pointing to `app/db/migrations/` |
| `app/db/migrations/env.py` | Async Alembic env using the app's engine |

## Acceptance Criteria

1. `pip install -e ".[dev]"` succeeds with no dependency conflicts.
2. `uvicorn app.main:app --reload` starts without errors.
3. `GET /api/v1/health` returns `{"status": "ok", "db": "ok", "version": "0.1.0"}` with HTTP 200.
4. `docker-compose up --build` starts both `app` and `db` containers; `app` passes its health check.
5. `pytest` runs with zero test files and exits 0 (no collection errors).
6. `alembic upgrade head` runs against an empty SQLite DB without error.

## Definition of Done

- All files listed above exist and are importable.
- No hardcoded secrets; all credentials come from env vars.
- `ruff check .` and `mypy app/` pass with zero errors.
- Docker image size < 400 MB.
