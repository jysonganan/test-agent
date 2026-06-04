# Architecture — Finance Analysis Agent

## High-Level Diagram

```
Client (HTTP)
    │
    ▼
┌─────────────────────────────────────┐
│           FastAPI App               │
│  ┌──────────────────────────────┐   │
│  │       REST API Layer         │   │
│  │  POST /api/v1/query          │   │
│  │  GET  /api/v1/sessions/{id}  │   │
│  │  GET  /api/v1/health         │   │
│  └──────────────┬───────────────┘   │
│                 │                   │
│  ┌──────────────▼───────────────┐   │
│  │     Agent Orchestrator       │   │
│  │   (OpenAI Agents SDK)        │   │
│  │                              │   │
│  │  Agent: FinanceAnalystAgent  │   │
│  │    ├── tool: get_price_data  │   │
│  │    ├── tool: compute_metrics │   │
│  │    ├── tool: run_simulation  │   │
│  │    ├── tool: search_filings  │   │
│  │    └── tool: summarize_risk  │   │
│  └──────────────┬───────────────┘   │
│                 │                   │
│  ┌──────────────▼───────────────┐   │
│  │        Service Layer         │   │
│  │  FinanceService              │   │
│  │  SimulationService           │   │
│  │  DataService                 │   │
│  └──────────────┬───────────────┘   │
│                 │                   │
│  ┌──────────────▼───────────────┐   │
│  │     SQLAlchemy ORM           │   │
│  │  (SQLite dev / PG prod)      │   │
│  └──────────────────────────────┘   │
└─────────────────────────────────────┘
         │                │
         ▼                ▼
   SQLite / PG      External APIs
   (sessions,       (market data,
    results)         SEC EDGAR)
```

## Component Responsibilities

### FastAPI App (`app/main.py`)
- ASGI entry point.
- Mounts the versioned router.
- Configures middleware: CORS, request ID injection, error handling.
- Lifespan: initialises DB connection pool on startup, closes on shutdown.

### REST API Layer (`app/api/`)
- Thin route handlers; no business logic.
- Validates input with Pydantic request schemas.
- Returns Pydantic response schemas.
- Delegates to the Agent Orchestrator or Service layer.

### Agent Orchestrator (`app/agent/`)
- Single `FinanceAnalystAgent` built with the OpenAI Agents SDK.
- System prompt enforces the safety policy (no advice, no trading, analysis only).
- Receives a natural-language query and a session context dict.
- Calls tools; collects structured tool results; returns a final text summary.
- All tool calls are logged to the DB before and after execution.

### Tools (`app/tools/`)
- Each tool is a plain Python async function decorated with `@function_tool`.
- Tools perform the actual computation or data retrieval.
- Tools return typed Pydantic models; the SDK serialises these for the LLM.
- Tools never call LLM APIs directly — that is the agent's responsibility.

### Service Layer (`app/services/`)
- Houses complex business logic reused across tools or routes.
- `FinanceService`: metric calculations (NPV, IRR, Sharpe, beta, etc.).
- `SimulationService`: Monte Carlo and scenario analysis.
- `DataService`: fetching and caching price history and filings.

### Data Models (`app/models/`)
- SQLAlchemy ORM models.
- `Session`: a conversation thread.
- `Message`: one turn (user or assistant) within a session.
- `ToolCall`: audit record for every tool invocation.
- `AnalysisResult`: persisted structured output of a computation.

### Schemas (`app/schemas/`)
- Pydantic v2 models for request/response validation and tool I/O.

### Config (`app/config.py`)
- `pydantic-settings` `BaseSettings` class.
- Reads from environment variables and `.env`.

## Data Flow — Single Query

```
1. POST /api/v1/query  { session_id?, query }
2. Create or resume Session in DB
3. Persist user Message
4. Agent.run(query, context)
   4a. LLM decides which tool to call
   4b. Tool function executes (pure Python math / external HTTP)
   4c. ToolCall row persisted with inputs + outputs
   4d. LLM receives tool result, may call more tools
   4e. LLM produces final text summary
5. Persist assistant Message + AnalysisResult
6. Return { session_id, response, tool_calls[] }
```

## Database Design Principles

- `session_id` is a UUID; never auto-increment for public-facing IDs.
- All monetary amounts stored as `NUMERIC(20, 8)` (no floats).
- Timestamps always UTC, stored as `TIMESTAMP WITH TIME ZONE`.
- SQLite dev uses `check_same_thread=False` + connection pool size 1.
- PostgreSQL prod: async driver `asyncpg`, pool size via env var.

## External Dependencies

| Dependency | Purpose | Safety Note |
|---|---|---|
| OpenAI API | LLM inference via Agents SDK | Read-only — no action APIs |
| yfinance / Alpha Vantage | Price history | Read-only market data |
| SEC EDGAR API | Company filings | Public, read-only |

## Deployment

- `Dockerfile`: multi-stage build; non-root user; no dev dependencies in final image.
- `docker-compose.yml`: `app` + `db` (PostgreSQL) + optional `adminer`.
- Health check: `GET /api/v1/health` returns `{ status: "ok", db: "ok" }`.

## Key Design Decisions

1. **OpenAI Agents SDK only** — no LangChain, no custom agent loops. Simplifies the agent lifecycle and tool registration.
2. **Deterministic calculations in Python** — the LLM cannot alter financial formulas; it only receives computed outputs.
3. **Async throughout** — FastAPI + SQLAlchemy async + httpx for external calls.
4. **SQLite for local dev** — zero-config; the same ORM models work against PostgreSQL in CI and production.
5. **Pydantic v2 everywhere** — single validation library for both API schemas and tool I/O; avoids dual-library drift.
