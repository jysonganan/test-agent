# Safety Policy

## Scope

This policy applies to all components of the Finance Analysis Agent: the API, the agent runtime, all tools, and the database layer.

## Core Prohibitions

### 1. No Trading

The system must never:
- Place, simulate placing, or prepare an order on any brokerage or exchange.
- Call any brokerage execution API (Alpaca, IBKR, TD Ameritrade, Robinhood, Coinbase Pro, etc.).
- Generate output that a downstream system could directly use as a trade instruction without human review.

### 2. No Fund Transfers

The system must never:
- Initiate or simulate ACH, wire, or crypto transfers.
- Call any payment API (Stripe, Plaid payment initiation, PayPal, etc.).
- Generate output formatted as a payment instruction.

### 3. No Personalized Financial Advice

The system must never:
- Recommend specific securities for a named user's portfolio.
- Suggest how much capital a user should allocate to any asset.
- Make buy/sell/hold recommendations framed as advice for the user's situation.

All analysis output must be clearly labelled as analysis, not advice, using the standard disclaimer:

> **"[Analysis only — not financial advice.]"**

This disclaimer must appear:
- At the end of every `response` field in `POST /api/v1/query` responses.
- In the agent system prompt.
- In all tool docstrings visible to the LLM.

### 4. No Brokerage Execution APIs

No brokerage SDK or credential may be imported anywhere in the codebase. CI must fail if any of the following packages are found in `pyproject.toml` or `requirements*.txt`:

```
alpaca-trade-api, alpaca-py, ib_insync, td-ameritrade-python-api,
robin_stocks, coinbase-advanced-py, kraken-api
```

### 5. Deterministic Calculations Only

Financial metrics (returns, volatility, Sharpe, VaR, beta, NPV, IRR, etc.) must be computed by deterministic Python functions, not by the LLM.

The LLM:
- May decide **which** tool to call and **with what parameters**.
- Receives **only the structured result** of the tool call.
- May summarise, explain, and contextualise tool results in natural language.

The LLM must never:
- Be asked to perform arithmetic on financial data.
- Be prompted to "calculate" a metric directly.
- Generate numbers that are presented as computed financial results without a corresponding tool call.

---

## Enforcement Mechanisms

### Agent System Prompt

The `FinanceAnalystAgent` system prompt includes a hard-coded safety section:

```
You are a finance analysis assistant. You may only:
- Call the registered tools to retrieve data and compute metrics.
- Summarise and explain the tool results.

You must never:
- Recommend specific securities as suitable for a user's portfolio.
- Suggest buy, sell, or hold actions.
- Perform arithmetic on financial data yourself — always use a tool.
- Reference, simulate, or describe trading or fund-transfer operations.

Every response must end with: [Analysis only — not financial advice.]
```

### Response Validation

The API layer validates that every assistant response string contains the disclaimer before returning it to the client. Responses that fail this check are flagged in logs and the disclaimer is appended.

### Tool Allowlist

The `Agent` constructor receives an explicit list of allowed tools. The OpenAI Agents SDK will refuse to call any function not in that list.

### Dependency Scanning

CI runs `pip-audit` and a custom script that greps `pyproject.toml` for forbidden brokerage packages. Any match fails the build.

### Audit Logging

Every tool call — including its inputs, outputs, and duration — is persisted in the `ToolCall` table before the response is returned to the client. This provides a full audit trail for review.

---

## Incident Response

If a response is found that violates this policy:

1. Log the `session_id`, `message_id`, and full `ToolCall` chain.
2. Immediately invalidate the session.
3. Review the agent system prompt and tool docstrings for the prompt injection vector.
4. Patch before re-enabling the endpoint.

---

## Limitations Disclosure

Users interacting with the API should be made aware:

- Simulations are probabilistic; past performance does not guarantee future results.
- Price data may be delayed or incomplete.
- The system does not have access to real-time order books or insider information.
- The system is not a registered investment adviser.
