# CLAUDE.md — Finance Analysis Agent

## Project Overview

A production-style finance analysis agent backend. The agent answers financial questions, runs simulations, and summarizes validated results. It does **not** trade, transfer funds, or give personalized advice.

## Runtime Stack

| Layer | Technology |
|---|---|
| Web framework | FastAPI |
| Agent runtime | OpenAI Agents SDK (only) |
| Database (dev) | SQLite |
| Database (prod) | PostgreSQL-compatible via SQLAlchemy |
| ORM | SQLAlchemy 2.x (async) |
| Schemas | Pydantic v2 |
| Tests | pytest + pytest-asyncio |
| Containerization | Docker + docker-compose |

## Repository Layout

```
.
├── CLAUDE.md
├── docs/
│   ├── architecture.md
│   ├── prompts/
│   └── specs/
│       ├── api_contracts.md
│       ├── data_models.md
│       ├── safety_policy.md
│       └── tool_contracts.md
├── tasks/
│   ├── 01_scaffold.md
│   ├── 02_models.md
│   ├── 03_finance_tools.md
│   ├── 04_api.md
│   ├── 05_openai_agent_runtime.md
│   ├── 06_tests.md
│   └── 07_docs.md
├── app/
│   ├── main.py
│   ├── config.py
│   ├── db/
│   ├── models/
│   ├── schemas/
│   ├── tools/
│   ├── agent/
│   ├── api/
│   └── services/
├── tests/
├── docker-compose.yml
├── Dockerfile
├── pyproject.toml
└── .env.example
```

## Safety Rules (non-negotiable)

1. **No trading.** The system must never place, simulate placing, or recommend placing trades through any brokerage API.
2. **No fund transfers.** No calls to payment, ACH, wire, or wallet APIs.
3. **No brokerage execution APIs.** Alpaca, IBKR, Robinhood, etc. are forbidden at the network level.
4. **No personalized financial advice.** All output must carry a disclaimer. The LLM must not recommend specific securities for a user's portfolio.
5. **Deterministic calculations.** NPV, IRR, volatility, Sharpe, etc. are computed in pure Python. The LLM receives the result, not the formula inputs.
6. **LLM summarizes only.** The LLM calls tools and summarizes their validated output; it does not compute financial numbers directly.

See `docs/specs/safety_policy.md` for the full policy.

## Development Commands

```bash
# Install dependencies
pip install -e ".[dev]"

# Run dev server
uvicorn app.main:app --reload

# Run tests
pytest

# Run with docker-compose
docker-compose up --build
```

## Conventions

- All async routes use `async def`.
- SQLAlchemy sessions injected via FastAPI `Depends`.
- Pydantic models live in `app/schemas/`; ORM models in `app/models/`.
- Tools are registered in `app/tools/` and imported by the agent in `app/agent/`.
- Env vars loaded via `pydantic-settings`; never hardcode secrets.
- All financial tool functions must have 100% unit-test coverage.
