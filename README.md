# TrancheIQ MCP

Deterministic Commercial Real Estate (CRE) and development PF underwriting API and remote MCP server. TrancheIQ sizes debt under DSCR, debt yield, LTV, and LTC constraints, models ground-up development project-finance sensitivity, and screens deal risk with a credit-style memo. The engines are deterministic: the same inputs return the same math, so an LLM does not have to do the arithmetic itself.

Live app: [https://trancheiq.apps.grok.bot](https://trancheiq.apps.grok.bot)

Developer docs: [https://trancheiq.apps.grok.bot/developers](https://trancheiq.apps.grok.bot/developers)

Remote MCP endpoint (Streamable HTTP, JSON-RPC 2.0): `https://trancheiq.apps.grok.bot/api/mcp`

Outputs are screening math under the assumptions you supply. They are not lending, credit, or investment decisions.

## What TrancheIQ does

- **Commercial debt sizing.** Sizes a loan under LTV, DSCR, and debt-yield constraints, identifies the binding constraint, and returns the refinance gap or cash-out plus a rate-shock table.
- **Ground-up development PF.** Underwrites a development capital stack: total development cost, equity, senior and mezzanine sizing, yield on cost, spread, profit on cost, DSCR, debt yield, and a cost-overrun versus exit-cap sensitivity matrix.
- **Deal risk screen.** Returns a 0–100 deal risk score with covenant diagnostics for a development PF or refinance case.

Unauthenticated demo calls work and are rate-limited. A free sandbox API key is available from the developer docs. Paid quota is unlocked by activating a Gumroad license key.

## Free calculators and sample memo

No login required:

- Development PF sensitivity: [https://trancheiq.apps.grok.bot/calculators/development-pf](https://trancheiq.apps.grok.bot/calculators/development-pf)
- Debt sizing (DSCR / debt yield / LTV / LTC): [https://trancheiq.apps.grok.bot/calculators/debt-sizing](https://trancheiq.apps.grok.bot/calculators/debt-sizing)
- Sample credit risk memo: [https://trancheiq.apps.grok.bot/sample-memo](https://trancheiq.apps.grok.bot/sample-memo)

## Remote MCP client setup

Use this remote server URL in Cursor, Claude Desktop, Windsurf, and other clients that support Streamable HTTP MCP:

```json
{
  "mcpServers": {
    "trancheiq": {
      "type": "http",
      "url": "https://trancheiq.apps.grok.bot/api/mcp"
    }
  }
}
```

The same config is in [`mcp-config.json`](mcp-config.json).

Demo MCP calls do not require a key. For metered use, send a sandbox or paid API key as `Authorization: Bearer <key>` or `X-API-Key: <key>`.

Verified handshake (no key):

```bash
curl -sS https://trancheiq.apps.grok.bot/api/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2024-11-05","capabilities":{},"clientInfo":{"name":"example","version":"1.0"}}}'
```

The live server answered `initialize` with `serverInfo.name` `TrancheIQ`, version `1.0.0`, protocol `2024-11-05`.

List tools:

```bash
curl -sS https://trancheiq.apps.grok.bot/api/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}'
```

## MCP tools

These three tools were returned by a live `tools/list` call to `POST https://trancheiq.apps.grok.bot/api/mcp`.

### `underwrite_development_pf`

Underwrite a ground-up development PF capital stack: TDC, equity, senior/mezz sizing, yield on cost, spread, profit on cost, DSCR, debt yield, and sensitivity matrix.

| Parameter | Type | Description |
| --- | --- | --- |
| `landCost` | number | Land cost in USD |
| `hardCost` | number | Hard construction cost in USD |
| `softCostPct` | number | Soft costs as percent of hard cost |
| `contingencyPct` | number | Contingency percent |
| `constructionMonths` | number | Construction months |
| `seniorLtcPct` | number | Senior LTC percent |
| `seniorRatePct` | number | Senior interest rate percent |
| `mezzPct` | number | Mezzanine percent of TDC |
| `stabilizedNoi` | number | Stabilized NOI |
| `exitCapPct` | number | Exit cap rate percent |

### `size_commercial_debt`

Size commercial debt under LTV, DSCR, and debt-yield constraints. Returns the binding constraint, refinance gap or cash-out, and a rate-shock table.

| Parameter | Type |
| --- | --- |
| `stabilizedNoi` | number |
| `interestRatePct` | number |
| `amortizationYears` | number |
| `interestOnly` | boolean |
| `maxLtvPct` | number |
| `minDscr` | number |
| `minDebtYieldPct` | number |
| `propertyValuation` | number |
| `capRatePct` | number |
| `useCapRate` | boolean |
| `existingLoanBalance` | number |

### `screen_cre_deal_risk`

Run the TrancheIQ 0–100 deal risk score with covenant diagnostics for a development PF or refinance case.

| Parameter | Type | Notes |
| --- | --- | --- |
| `dealKind` | string | `development` or `refinance` |
| `dealName` | string | Optional deal label |
| `landCost` | number | Land cost in USD |
| `hardCost` | number | Hard cost or remaining capex in USD |
| `softCostPct` | number | Soft cost percent |
| `contingencyPct` | number | Contingency percent |
| `constructionMonths` | number | Construction or business-plan months |
| `seniorLtcPct` | number | Senior LTC percent |
| `seniorRatePct` | number | Interim interest rate percent |
| `mezzPct` | number | Mezzanine percent of TDC |
| `stabilizedNoi` | number | Stabilized NOI |
| `exitCapPct` | number | Exit or going-in cap percent |
| `stabilizedOccupancyPct` | number | Stabilized occupancy percent |
| `preLeasingPct` | number | Pre-leasing percent |
| `propertyValuation` | number | Refinance valuation |
| `existingLoanBalance` | number | Existing loan balance |
| `takeoutRatePct` | number | Takeout rate percent |
| `takeoutAmortYears` | number | Takeout amortization years |
| `maxLtvPct` | number | Takeout max LTV percent |
| `minDscr` | number | Takeout minimum DSCR |
| `minDebtYieldPct` | number | Takeout minimum debt yield percent |

## REST API

OpenAPI 3.1: [https://trancheiq.apps.grok.bot/api/openapi.json](https://trancheiq.apps.grok.bot/api/openapi.json)

A copy of the live spec is in [`openapi.json`](openapi.json).

| Method | Path | Purpose |
| --- | --- | --- |
| POST | `/api/v1/underwrite/development-pf` | Development PF capital stack |
| POST | `/api/v1/underwrite/debt-sizing` | Commercial debt sizing |
| POST | `/api/v1/underwrite/screener` | Deal risk screener |
| POST | `/api/v1/keys` | Issue a free sandbox API key |
| POST | `/api/billing/activate-license` | Activate a Gumroad license key |
| GET | `/api/mcp` | MCP endpoint metadata |
| POST | `/api/mcp` | MCP JSON-RPC 2.0 |
| GET | `/api/openapi.json` | OpenAPI 3.1 spec |

### curl examples

Development PF:

```bash
curl -sS https://trancheiq.apps.grok.bot/api/v1/underwrite/development-pf \
  -H "Content-Type: application/json" \
  -d '{
    "landCost": 11400000,
    "hardCost": 38600000,
    "softCostPct": 17,
    "contingencyPct": 6,
    "constructionMonths": 28,
    "seniorLtcPct": 57,
    "seniorRatePct": 8.05,
    "mezzPct": 10,
    "stabilizedNoi": 5180000,
    "exitCapPct": 5.85
  }'
```

Debt sizing:

```bash
curl -sS https://trancheiq.apps.grok.bot/api/v1/underwrite/debt-sizing \
  -H "Content-Type: application/json" \
  -d '{
    "stabilizedNoi": 5180000,
    "interestRatePct": 6.45,
    "amortizationYears": 25,
    "interestOnly": false,
    "maxLtvPct": 60,
    "minDscr": 1.25,
    "minDebtYieldPct": 9.25,
    "propertyValuation": 80000000,
    "useCapRate": false,
    "existingLoanBalance": 0
  }'
```

Screener, with an API key:

```bash
curl -sS https://trancheiq.apps.grok.bot/api/v1/underwrite/screener \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $TRANCHEIQ_API_KEY" \
  -d '{
    "dealKind": "development",
    "landCost": 11400000,
    "hardCost": 38600000,
    "softCostPct": 17,
    "contingencyPct": 6,
    "constructionMonths": 28,
    "seniorLtcPct": 57,
    "seniorRatePct": 8.05,
    "mezzPct": 10,
    "stabilizedNoi": 5180000,
    "exitCapPct": 5.85,
    "stabilizedOccupancyPct": 94,
    "preLeasingPct": 62
  }'
```

Both unauthenticated demo calls above returned HTTP 200 with `ok: true`.

## Pricing

Checkout is on Gumroad.

- Analyst, $149/month: [https://mesojunster.gumroad.com/l/trancheiq-analyst](https://mesojunster.gumroad.com/l/trancheiq-analyst)
- Team, $399/month: [https://mesojunster.gumroad.com/l/trancheiq-team](https://mesojunster.gumroad.com/l/trancheiq-team)
- API & MCP credits, $49 for 1,000 calls: [https://mesojunster.gumroad.com/l/trancheiq-credits](https://mesojunster.gumroad.com/l/trancheiq-credits)

After purchase, activate the license key on the [developer page](https://trancheiq.apps.grok.bot/developers).

## Policies

- Terms: [https://trancheiq.apps.grok.bot/terms](https://trancheiq.apps.grok.bot/terms)
- Privacy: [https://trancheiq.apps.grok.bot/privacy](https://trancheiq.apps.grok.bot/privacy)
- Refunds: [https://trancheiq.apps.grok.bot/refund](https://trancheiq.apps.grok.bot/refund)

## License

The documentation and configuration files in this repository are MIT licensed. See [LICENSE](LICENSE). The hosted TrancheIQ service is governed by its own terms.
