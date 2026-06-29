<img src="icon-512.png" alt="Stileex" width="96" height="96" align="left">

# Stileex MCP Server — Madagascar Economic Data for AI Agents

Authoritative Madagascar economic data over the **Model Context Protocol (MCP)**: official **EUR/MGA** and **USD/MGA** reference exchange rates plus core central-bank indicators (policy rate, consumer price index / inflation, interbank rate, reserve-requirement ratio), all sourced from the **Banque centrale de Madagascar (BFM)**.

This is a **remote, hosted MCP server**. There is nothing to install or run: connect your agent to the endpoint below.

- **Endpoint:** `https://mcp.stileex.xyz`
- **Transport:** Streamable HTTP, JSON-RPC 2.0 (MCP protocol `2025-06-18`)
- **Discovery page:** https://mcp.stileex.xyz
- **Data catalog:** https://stileex.xyz/v1/catalog · **OpenAPI:** https://stileex.xyz/v1/openapi.json

## Quick start

```bash
curl -X POST https://mcp.stileex.xyz \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

## Client configuration

**Claude Desktop** (`mcp.json`):

```json
{
  "mcpServers": {
    "stileex": { "type": "http", "url": "https://mcp.stileex.xyz" }
  }
}
```

**Cursor** (`~/.cursor/mcp.json`):

```json
{ "mcpServers": { "stileex": { "url": "https://mcp.stileex.xyz" } } }
```

**VS Code** (`.vscode/mcp.json`):

```json
{ "servers": { "stileex": { "type": "http", "url": "https://mcp.stileex.xyz" } } }
```

**Claude Code** (CLI):

```bash
claude mcp add --transport http stileex https://mcp.stileex.xyz
```

To unlock paid tools, pass your Stileex API key as a Bearer token:

```json
{
  "mcpServers": {
    "stileex": {
      "type": "http",
      "url": "https://mcp.stileex.xyz",
      "headers": { "Authorization": "Bearer <YOUR_STILEEX_API_KEY>" }
    }
  }
}
```

## Available tools

**Public (no API key required):** latest values, free to query and cite.

| Tool | Data |
| --- | --- |
| `fx_eur_mga_reference_latest` | BFM EUR/MGA reference exchange rate, latest |
| `fx_usd_mga_reference_latest` | BFM USD/MGA reference exchange rate, latest |
| `series_mg_cpi_latest` | Consumer price index (basis of the inflation rate), latest |
| `series_mg_policy_rate_latest` | BFM policy rate, latest |
| `series_mg_interbank_rate_latest` | Interbank money-market rate, latest |
| `series_mg_reserve_requirement_latest` | Reserve-requirement ratio, latest |

**Paid (Stileex API key + entitlement):** historical time series.

| Tool | Data |
| --- | --- |
| `fx_eur_mga_reference_history` | BFM EUR/MGA reference rate, historical series |
| `fx_usd_mga_reference_history` | BFM USD/MGA reference rate, historical series |
| `series_mg_cpi_history` | Consumer price index, historical series |
| `series_mg_policy_rate_history` | BFM policy rate, historical series |
| `series_mg_interbank_rate_history` | Interbank money-market rate, historical series |
| `series_mg_reserve_requirement_history` | Reserve-requirement ratio, historical series |

## Authentication

- **Public tools** require no authentication, so any agent can read and cite current figures.
- **Paid tools** require a Stileex API key (Bearer token) and the matching entitlement. Calling a paid tool without entitlement returns a machine-readable `payment_required` signal that includes the price and a subscribe URL, so an agent can convert on its principal's behalf.

## Data source and freshness

All values originate from the **Banque centrale de Madagascar**. Reference exchange rates refresh every business day; indicators follow their official release cadence.

## Maintainer

Maintained by **Stileex** ([stileex.xyz](https://stileex.xyz)).
Author: **Simon Vasconcelos Lee** ([simonvasconceloslee.com](https://simonvasconceloslee.com)).

## License

The contents of this repository (documentation and configuration) are released under the [MIT License](LICENSE). Use of the data served by the Stileex MCP endpoint is governed by the Stileex terms of service at [stileex.xyz](https://stileex.xyz).
