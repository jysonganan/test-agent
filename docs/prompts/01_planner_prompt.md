# Planner Prompt

You are the architect/planner for this repo.

Goal:
Build a production-style finance analysis agent backend.

Runtime stack:
- FastAPI
- OpenAI Agents SDK as the only agent runtime
- SQLite for local dev
- PostgreSQL-ready design
- SQLAlchemy ORM
- Pydantic schemas
- pytest
- Docker and docker-compose

Safety:
- No trading
- No fund transfers
- No brokerage execution APIs
- No personalized financial advice
- Analysis and simulation only
- Critical calculations must be deterministic Python code, not controlled by the LLM
- LLM may summarize validated results only

Do not implement application code yet.

Create/update:
1. CLAUDE.md
2. docs/architecture.md
3. docs/specs/data_models.md
4. docs/specs/api_contracts.md
5. docs/specs/tool_contracts.md
6. docs/specs/safety_policy.md
7. tasks/01_scaffold.md
8. tasks/02_models.md
9. tasks/03_finance_tools.md
10. tasks/04_api.md
11. tasks/05_openai_agent_runtime.md
12. tasks/06_tests.md
13. tasks/07_docs.md

Each task file must include Goal, Requirements, Files to create/edit, Acceptance criteria, and Definition of Done.

After creating markdown files, stop and summarize the proposed architecture.
Do not write app code yet.
