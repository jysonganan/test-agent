# Task 03 — Finance Tools

## Goal

Implement all five finance tools defined in `docs/specs/tool_contracts.md` as pure Python async functions. Each tool must be fully unit-testable without an LLM or a running agent.

## Requirements

- All arithmetic is deterministic Python (numpy/scipy); no LLM calls inside tools.
- Each tool decorated with `@function_tool` (OpenAI Agents SDK).
- Each tool accepts a Pydantic model as input and returns a Pydantic model as output.
- Tools raise typed exceptions derived from a common `FinanceToolError` base.
- External HTTP calls (yfinance, SEC EDGAR) must be mockable via dependency injection or a thin adapter interface.
- `run_simulation` is reproducible when `random_seed` is provided.

## Files to Create / Edit

| File | Purpose |
|---|---|
| `app/tools/base.py` | `FinanceToolError` and subclasses (`TickerNotFoundError`, `DateRangeError`, `DataUnavailableError`) |
| `app/tools/price_data.py` | `get_price_data` tool; yfinance adapter |
| `app/tools/metrics.py` | `compute_metrics` tool; pure Python calculations |
| `app/tools/simulation.py` | `run_simulation` tool; GBM Monte Carlo |
| `app/tools/risk.py` | `summarize_risk` tool; VaR / CVaR |
| `app/tools/filings.py` | `search_filings` tool; SEC EDGAR HTTP adapter |
| `app/tools/__init__.py` | Export `ALL_TOOLS` list for agent registration |
| `app/services/finance_service.py` | Calculation primitives: `annualised_return`, `annualised_volatility`, `sharpe_ratio`, `max_drawdown`, `beta`, `alpha`, `var_parametric`, `cvar` |
| `app/services/data_service.py` | `fetch_price_history(ticker, start, end, interval)` with caching; `fetch_filings(ticker, form_type, limit)` |

## Acceptance Criteria

1. `compute_metrics` on AAPL daily data (2024-01-01 to 2024-12-31) produces values within ±0.001 of a hand-verified benchmark.
2. `run_simulation` with `random_seed=42` produces identical output on repeated calls.
3. `run_simulation` with `num_paths=1000` and `horizon_days=252` completes in < 1 second.
4. `summarize_risk` VaR at 95% confidence for a normal return series matches scipy norm.ppf result to 6 decimal places.
5. `get_price_data` raises `TickerNotFoundError` for ticker `"XXXX_INVALID"`.
6. `search_filings` returns at most `limit` results.
7. All tools raise `DateRangeError` when `end_date < start_date`.

## Definition of Done

- Every tool has ≥ 5 unit tests; financial calculation functions have 100% branch coverage.
- No tool imports any brokerage SDK.
- All tools pass `mypy` with strict mode.
- `ruff check .` passes.
- `pytest tests/tools/` passes in < 10 seconds (mocked external calls).
