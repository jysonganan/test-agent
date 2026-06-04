# Task 07 — Documentation

## Goal

Produce developer-facing documentation that allows a new contributor to understand the system, run it locally, and contribute safely.

## Requirements

- All docs written in Markdown.
- No auto-generated API docs pages checked in; FastAPI's `/docs` (Swagger UI) and `/redoc` serve those at runtime.
- Docs must stay in sync with actual code; any doc that references a file path or function name must be verified to exist.
- No documentation of in-progress or future features unless clearly marked `[planned]`.

## Files to Create / Edit

| File | Purpose |
|---|---|
| `README.md` | Project overview, quick-start, environment variables, test instructions |
| `docs/architecture.md` | Already exists (Task 01 created it); update if implementation diverged |
| `docs/runbook.md` | How to run in dev, docker-compose, and prod; how to apply migrations; how to rotate the OpenAI API key |
| `docs/contributing.md` | Branching strategy, commit style, PR checklist, how to add a new tool |
| `docs/prompts/README.md` | Explains the role of each prompt file in `docs/prompts/` |

## README.md Sections

1. **What this is** — one paragraph.
2. **Safety notice** — brief statement that this is analysis only; links to `docs/specs/safety_policy.md`.
3. **Quick start** — numbered steps: clone, copy `.env.example` → `.env`, fill in `OPENAI_API_KEY`, `pip install -e ".[dev]"`, `uvicorn app.main:app --reload`, curl example against `POST /api/v1/query`.
4. **Environment variables** — table of all vars from `.env.example` with descriptions and whether they are required.
5. **Running tests** — `pytest` command; note that no env vars are needed for tests.
6. **Docker** — `docker-compose up --build`; note that `OPENAI_API_KEY` must be set in `.env`.
7. **Project structure** — abbreviated directory tree (top 2 levels).
8. **Contributing** — link to `docs/contributing.md`.

## docs/runbook.md Sections

1. **Local development** — prerequisites, install, run, hot reload.
2. **Database migrations** — `alembic upgrade head`; how to create a new migration.
3. **Docker Compose** — start, stop, view logs, reset DB volume.
4. **Environment variables** — all vars, their sources, and safe defaults.
5. **Rotating the OpenAI API key** — update `.env`, restart app; no migration needed.
6. **Health check** — what `GET /health` returns and how to interpret `"degraded"`.
7. **Monitoring** — structured log format; what to alert on.

## docs/contributing.md Sections

1. **Branching** — `main` is protected; feature branches off `main`; PR required.
2. **Commit style** — Conventional Commits (`feat:`, `fix:`, `test:`, `docs:`).
3. **PR checklist** — tests pass, mypy passes, ruff passes, docs updated, safety policy not violated.
4. **Adding a new tool** — step-by-step: write the Pydantic I/O schemas, implement the function in `app/tools/`, add `@function_tool`, add to `ALL_TOOLS`, write unit tests, update `docs/specs/tool_contracts.md`.
5. **Forbidden changes** — list of things that will be rejected: brokerage imports, LLM arithmetic, personalized advice, removing the disclaimer.

## Acceptance Criteria

1. A developer with no prior context can follow the README quick-start and get a running server in < 5 minutes.
2. All file paths referenced in documentation exist in the repository.
3. All function names and env var names referenced in documentation match the implementation.
4. `docs/architecture.md` matches the actual implemented structure (updated if needed).
5. README passes `markdownlint` with default rules.

## Definition of Done

- All files listed above exist and are complete.
- No broken links within the docs directory.
- `docs/specs/safety_policy.md` is linked from the README safety notice.
- Reviewed by at least one other contributor before merge.
