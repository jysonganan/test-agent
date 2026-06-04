# Tool Contracts

Tools are Python async functions registered with the OpenAI Agents SDK via `@function_tool`. Each tool performs a single, well-defined operation. The LLM receives the tool's docstring and the typed signature as its specification.

All tools return Pydantic models. All financial calculations are performed in pure Python — the LLM is never asked to compute numbers.

---

## Tool: `get_price_data`

Fetches historical OHLCV price data for a ticker.

**Function signature**
```python
async def get_price_data(request: PriceDataRequest) -> PriceDataResult
```

**Input: `PriceDataRequest`**

| Field | Type | Required | Constraints |
|---|---|---|---|
| `ticker` | str | Yes | 1–10 uppercase letters |
| `start_date` | date | Yes | Must be in the past |
| `end_date` | date | Yes | Must be ≥ `start_date`, ≤ today |
| `interval` | Literal["1d","1wk","1mo"] | Yes | |

**Output: `PriceDataResult`**

| Field | Type | Notes |
|---|---|---|
| `ticker` | str | |
| `interval` | str | |
| `rows` | list[PriceRow] | Sorted ascending by date |
| `currency` | str | ISO 4217 code, e.g. "USD" |

`PriceRow` fields: `date`, `open`, `high`, `low`, `close`, `volume`, `adj_close`

**Error conditions**

- `TickerNotFoundError` — ticker not recognised by data provider
- `DateRangeError` — end before start, or future date

**Safety constraints** — none (read-only data fetch).

---

## Tool: `compute_metrics`

Computes standard return and risk metrics for a ticker over a period.

**Function signature**
```python
async def compute_metrics(request: MetricsRequest) -> MetricsResult
```

**Input: `MetricsRequest`**

| Field | Type | Required | Constraints |
|---|---|---|---|
| `ticker` | str | Yes | |
| `start_date` | date | Yes | |
| `end_date` | date | Yes | |
| `benchmark_ticker` | str | No | Required for beta/alpha |
| `risk_free_rate` | float | Yes | Annualised decimal, e.g. 0.05 |

**Output: `MetricsResult`**

| Field | Type | Notes |
|---|---|---|
| `ticker` | str | |
| `period_start` | date | |
| `period_end` | date | |
| `annualised_return` | float | Geometric, decimal |
| `annualised_volatility` | float | Decimal |
| `sharpe_ratio` | float | |
| `max_drawdown` | float | Negative decimal |
| `beta` | float \| None | Null if no benchmark |
| `alpha` | float \| None | Null if no benchmark |

**Implementation notes**
- Daily log returns; annualise by ×√252.
- Sharpe = (annualised_return − risk_free_rate) / annualised_volatility.
- Max drawdown from adjusted close.

**Safety constraints** — all arithmetic in Python; LLM receives only the result object.

---

## Tool: `run_simulation`

Runs a Monte Carlo simulation of future price paths using geometric Brownian motion.

**Function signature**
```python
async def run_simulation(request: SimulationRequest) -> SimulationResult
```

**Input: `SimulationRequest`**

| Field | Type | Required | Constraints |
|---|---|---|---|
| `ticker` | str | Yes | |
| `horizon_days` | int | Yes | 1–1825 |
| `num_paths` | int | Yes | 100–10000 |
| `initial_price` | float | No | Defaults to last close |
| `random_seed` | int | No | For reproducibility |

**Output: `SimulationResult`**

| Field | Type | Notes |
|---|---|---|
| `ticker` | str | |
| `horizon_days` | int | |
| `num_paths` | int | |
| `percentile_5` | float | 5th percentile final price |
| `percentile_50` | float | Median final price |
| `percentile_95` | float | 95th percentile final price |
| `expected_return` | float | Mean return across paths |
| `probability_of_loss` | float | Fraction of paths ending below initial |

**Implementation notes**
- Drift (μ) and volatility (σ) estimated from last 252 trading days of historical data.
- GBM: S(t+1) = S(t) × exp((μ − σ²/2)Δt + σ√Δt × Z), Z ~ N(0,1).
- Use numpy for vectorised path generation.

**Safety constraints** — simulation only; no price forecasts presented as predictions. LLM must qualify results as probabilistic.

---

## Tool: `summarize_risk`

Computes Value at Risk (VaR) and Conditional VaR for a ticker.

**Function signature**
```python
async def summarize_risk(request: RiskSummaryRequest) -> RiskSummaryResult
```

**Input: `RiskSummaryRequest`**

| Field | Type | Required | Constraints |
|---|---|---|---|
| `ticker` | str | Yes | |
| `start_date` | date | Yes | |
| `end_date` | date | Yes | |
| `confidence_level` | float | Yes | 0.80–0.99 |

**Output: `RiskSummaryResult`**

| Field | Type | Notes |
|---|---|---|
| `ticker` | str | |
| `var_1d` | float | Parametric 1-day VaR (negative = loss) |
| `cvar_1d` | float | Expected loss beyond VaR |
| `annualised_volatility` | float | |
| `skewness` | float | |
| `kurtosis` | float | Excess kurtosis |

**Implementation notes**
- Parametric VaR: μ − z_α × σ (using daily returns).
- CVaR: E[R | R < VaR].

**Safety constraints** — read-only analysis; no portfolio-specific advice.

---

## Tool: `search_filings`

Searches SEC EDGAR for a company's recent filings.

**Function signature**
```python
async def search_filings(ticker: str, form_type: str, limit: int = 5) -> FilingsResult
```

**Input**

| Field | Type | Required | Constraints |
|---|---|---|---|
| `ticker` | str | Yes | |
| `form_type` | str | Yes | e.g. "10-K", "10-Q", "8-K" |
| `limit` | int | No | 1–20, default 5 |

**Output: `FilingsResult`**

| Field | Type | Notes |
|---|---|---|
| `ticker` | str | |
| `form_type` | str | |
| `filings` | list[FilingSummary] | |

`FilingSummary` fields: `accession_number`, `filed_date`, `period_of_report`, `form_type`, `url`

**Safety constraints** — read-only public data from SEC EDGAR.

---

## Tool Registration

Tools are registered in `app/agent/tools.py` and passed to the `Agent` constructor:

```python
agent = Agent(
    name="FinanceAnalystAgent",
    instructions=SYSTEM_PROMPT,
    tools=[get_price_data, compute_metrics, run_simulation, summarize_risk, search_filings],
)
```

---

## Tool Error Handling

- Tools raise typed exceptions derived from `FinanceToolError`.
- The agent catches these, logs them to the `ToolCall` table, and includes the error in the tool result so the LLM can report it to the user.
- Tools must never swallow exceptions silently.

---

## Forbidden Tool Behaviours

- Tools must not call any brokerage, payment, or trading API.
- Tools must not store or log API keys or user PII beyond session scope.
- Tools must not accept free-form code strings and execute them (no `eval`).
- Tools must not write to the filesystem outside the DB layer.
