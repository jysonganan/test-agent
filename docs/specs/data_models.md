# Data Models Specification

## SQLAlchemy ORM Models

### Session

Represents a conversation thread with the agent.

| Column | Type | Constraints | Notes |
|---|---|---|---|
| `id` | UUID | PK, default gen | Public-facing identifier |
| `created_at` | TIMESTAMPTZ | NOT NULL, default now | UTC |
| `updated_at` | TIMESTAMPTZ | NOT NULL, default now | Updated on each turn |
| `title` | VARCHAR(255) | nullable | Auto-derived from first query |
| `meta` | JSONB / TEXT | nullable | Arbitrary client metadata |

### Message

One turn within a session (user query or assistant response).

| Column | Type | Constraints | Notes |
|---|---|---|---|
| `id` | UUID | PK, default gen | |
| `session_id` | UUID | FK → Session.id, NOT NULL | Cascade delete |
| `role` | VARCHAR(16) | NOT NULL | `"user"` or `"assistant"` |
| `content` | TEXT | NOT NULL | Raw text |
| `created_at` | TIMESTAMPTZ | NOT NULL, default now | UTC |
| `token_count` | INTEGER | nullable | Filled after inference |

### ToolCall

Audit record for every tool invocation made during an agent run.

| Column | Type | Constraints | Notes |
|---|---|---|---|
| `id` | UUID | PK, default gen | |
| `session_id` | UUID | FK → Session.id, NOT NULL | |
| `message_id` | UUID | FK → Message.id, nullable | The assistant turn that triggered this |
| `tool_name` | VARCHAR(64) | NOT NULL | e.g. `"compute_metrics"` |
| `inputs` | JSONB / TEXT | NOT NULL | Serialised tool arguments |
| `outputs` | JSONB / TEXT | nullable | Serialised tool result; null if errored |
| `error` | TEXT | nullable | Error message if tool raised |
| `started_at` | TIMESTAMPTZ | NOT NULL | |
| `finished_at` | TIMESTAMPTZ | nullable | Null until tool returns |
| `duration_ms` | INTEGER | nullable | Computed on finish |

### AnalysisResult

Persisted structured output of a financial computation.

| Column | Type | Constraints | Notes |
|---|---|---|---|
| `id` | UUID | PK, default gen | |
| `session_id` | UUID | FK → Session.id, NOT NULL | |
| `tool_call_id` | UUID | FK → ToolCall.id, nullable | Source tool call |
| `result_type` | VARCHAR(64) | NOT NULL | e.g. `"metrics"`, `"simulation"`, `"risk"` |
| `ticker` | VARCHAR(16) | nullable | Primary security analysed |
| `period_start` | DATE | nullable | |
| `period_end` | DATE | nullable | |
| `payload` | JSONB / TEXT | NOT NULL | Full structured result |
| `created_at` | TIMESTAMPTZ | NOT NULL, default now | |

---

## Pydantic Schemas

### Request Schemas

#### `QueryRequest`
```
session_id: UUID | None      # omit to start a new session
query: str                   # 1–2000 chars
context: dict[str, Any] | None
```

### Response Schemas

#### `QueryResponse`
```
session_id: UUID
response: str                # LLM summary text
tool_calls: list[ToolCallSummary]
created_at: datetime
```

#### `ToolCallSummary`
```
tool_name: str
inputs: dict[str, Any]
outputs: dict[str, Any] | None
error: str | None
duration_ms: int | None
```

#### `SessionResponse`
```
id: UUID
title: str | None
created_at: datetime
updated_at: datetime
message_count: int
```

#### `HealthResponse`
```
status: Literal["ok", "degraded"]
db: Literal["ok", "error"]
version: str
```

---

## Tool I/O Schemas

### `PriceDataRequest`
```
ticker: str
start_date: date
end_date: date
interval: Literal["1d", "1wk", "1mo"]
```

### `PriceDataResult`
```
ticker: str
interval: str
rows: list[PriceRow]   # date, open, high, low, close, volume, adj_close
currency: str
```

### `MetricsRequest`
```
ticker: str
start_date: date
end_date: date
benchmark_ticker: str | None   # for beta / alpha
risk_free_rate: float           # annualised decimal, e.g. 0.05
```

### `MetricsResult`
```
ticker: str
period_start: date
period_end: date
annualised_return: float
annualised_volatility: float
sharpe_ratio: float
max_drawdown: float
beta: float | None
alpha: float | None
```

### `SimulationRequest`
```
ticker: str
horizon_days: int              # 1–1825
num_paths: int                 # 100–10000
initial_price: float | None    # defaults to last close
random_seed: int | None
```

### `SimulationResult`
```
ticker: str
horizon_days: int
num_paths: int
percentile_5: float
percentile_50: float
percentile_95: float
expected_return: float
probability_of_loss: float
```

### `RiskSummaryRequest`
```
ticker: str
start_date: date
end_date: date
confidence_level: float   # e.g. 0.95
```

### `RiskSummaryResult`
```
ticker: str
var_1d: float            # Value at Risk, 1-day
cvar_1d: float           # Conditional VaR
annualised_volatility: float
skewness: float
kurtosis: float
```

---

## Monetary Precision

- All monetary values stored as `NUMERIC(20, 8)` in the DB; passed as `float` in Python (precision is in the DB layer).
- Ratios and percentages stored as decimals (0.05 = 5%), not percentage points.
- All dates and timestamps are UTC.
