---
name: parallax
description: Use when analyzing stocks, ETFs or portfolios with Parallax factor scores, or when calling the Parallax REST API or MCP server. Covers which interface to use, symbol format, endpoints, credits, async jobs and access limits.
---

# Parallax

Parallax is an investment analytics platform provided by Parallax Intelligence, Inc. It scores stocks and ETFs on factors, analyzes portfolios, and generates research reports. Use it through the web console, the REST API or the MCP server.

## Choose an interface

| Need | Use |
|------|-----|
| Work inside Claude, ChatGPT, Cursor or another MCP client | [MCP server](https://docs.chicago.global/mcp/overview) with browser sign-in |
| Build an application or scheduled job | REST API at `https://api.chicago.global` with a Bearer key |
| Explore by hand | Console at https://parallax.chicago.global |

Request an API key from parallax@chicago.global.

## Rules

- **Symbols:** use RIC format, such as `AAPL.O`, `JPM.N` or `2330.TW`. Resolve anything else first with `search_stocks` or `search_etfs` (MCP), or `GET /v1/stock/search`, `GET /v1/etf/search` or `GET /v1/validate-symbol` (REST). These are free.
- **Scores:** stock and ETF scores run from 0 to 10 for Value, Quality, Momentum, Defensive and Tactical, plus a total. They are analytics, not investment advice.
- **Labels:** stock recommendation labels and sell-side recommendations are returned only to [KYC-verified organizations](https://docs.chicago.global/problems/kyc-required). ETF profile, scores and search never return a label. Never infer a buy, hold or sell label from a score.
- **Trading:** Parallax does not place trades or manage orders.
- **Data:** do not treat Parallax as a real-time quote source.
- **Credits:** prices can be fractional, so parse balances as decimals. HTTP `402` means the balance is too low. Failed requests are not charged.

## REST endpoints

| Task | Endpoint | Credits |
|------|----------|---------|
| Company profile | `GET /v1/company-info` | 0.05 per symbol |
| Income statement | `GET /v1/income-statement` | 0.05 per symbol |
| Balance sheet | `GET /v1/balance-sheet` | 0.05 per symbol |
| Cash flow | `GET /v1/cash-flow` | 0.05 per symbol |
| Peer comparison | `GET /v1/peers` | 0.1 |
| Score history | `GET /v1/historical-scores` | 0.1 |
| ETF profile and scores | `GET /v1/etf/profile` | 0.1 |
| ETF holdings | `GET /v1/etf/holdings` | 0.1 |
| Market telemetry | `GET /v1/telemetry` | 0.05 |
| Macro report | `GET /v1/macro-report` | 5 |
| Validate a portfolio | `POST /v1/portfolio/validate` | Free |
| Analyze a portfolio (async) | `POST /v1/portfolio/analyze` | 5 |
| Build a thematic stock universe (async) | `POST /v1/builder` | 5 |
| Stock report (async) | `POST /v1/stock-report` | 10 |
| ETF report (async) | `POST /v1/etf-report` | 10 |
| Poll a job | `GET /v1/jobs/{job_id}` | Free |

See the [full reference](https://docs.chicago.global/api-reference/introduction) for parameters and other endpoints.

## Async jobs

1. Submit the request and keep the `job_id`.
2. Poll `GET /v1/jobs/{job_id}` until `status` is `completed` or `failed`.
3. Read the result from the completed response.

The MCP server normally waits for you. If a tool returns a `job_id` without a result, call `check_job_status`. Do not call the original tool again, because that can start and bill a second job.

## Analyze a portfolio

1. Resolve each holding to a RIC.
2. Check the holdings with `POST /v1/portfolio/validate`.
3. Submit them to `POST /v1/portfolio/analyze`. Each holding needs `date` (`YYYY-MM-DD`), `symbol` and `weight`.
4. Poll the job, then read sections such as `portfolio_summary`, `performance_metrics` and `sector_allocation`.

With MCP, use `quick_portfolio_scores` for a fast check or `analyze_portfolio` for the full analysis.

## More

- [Page index for agents](https://docs.chicago.global/llms.txt)
- [MCP tool reference](https://docs.chicago.global/mcp/tools)
- [Scoring methodology](https://docs.chicago.global/methodology/scoring)
