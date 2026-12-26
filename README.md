<img src="icon-512.png" alt="Stileex" width="96" height="96" align="left">

# Stileex MCP Server: measured server requirements of self-hosted software

How much RAM, CPU and disk does a self-hosted application really need, and which VPS? This **Model Context Protocol (MCP)** server answers with the system requirements measured on a bench: the RAM to plan for the whole server, the smallest VPS size validated by a replay (512 MB, 1 GB, 2 GB and up), and the RAM and CPU of the application at idle and with 10 and 50 simultaneous users.

Every figure comes from a measurement published at **[stileex.xyz/en/apps](https://stileex.xyz/en/apps)**, with the version of the application, the date and the version of the method. The data is open, under the **CC BY 4.0** license.

This is a **remote, hosted MCP server**: connect your agent to the endpoint below, with no key.

- **Endpoint:** `https://mcp.stileex.xyz/mcp/requirements`
- **Registry name:** `xyz.stileex/measured-requirements`
- **Transport:** Streamable HTTP, JSON-RPC 2.0
- **MCP protocol:** `2026-07-28`, `2025-11-25`, `2025-06-18`, `2025-03-26`, `2024-11-05`
- **Sister API:** `GET https://api.stileex.xyz/v1/apps` and `/v1/apps/{slug}`
- **Method:** https://stileex.xyz/en/method · **Open data:** https://stileex.xyz/en/data

## Quick start

```bash
curl -X POST https://mcp.stileex.xyz/mcp/requirements \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

## Client configuration

**Claude** (web, desktop, mobile): in Settings, Connectors, add a custom connector and paste the endpoint.

**Any client that reads an `mcp.json`**:

```json
{
  "mcpServers": {
    "stileex": { "type": "http", "url": "https://mcp.stileex.xyz/mcp/requirements" }
  }
}
```

**Cursor** (`~/.cursor/mcp.json`):

```json
{ "mcpServers": { "stileex": { "url": "https://mcp.stileex.xyz/mcp/requirements" } } }
```

**VS Code** (`.vscode/mcp.json`):

```json
{ "servers": { "stileex": { "type": "http", "url": "https://mcp.stileex.xyz/mcp/requirements" } } }
```

**Claude Code** (CLI):

```bash
claude mcp add --transport http stileex https://mcp.stileex.xyz/mcp/requirements
```

## Tools

| Tool | What it returns |
| --- | --- |
| `stileex_find_server_requirements` | The measured server requirements of the self-hosted apps that match a name or a need (`query`, however it is written: "rocket chat" finds Rocket.Chat, "forum" finds Discourse), a `category` and the VPS size they must fit (`fits_memory_mib`, `fits_vcpu`), sorted by `sort`; a long list comes in parts (`offset`) |
| `stileex_get_server_requirements` | The minimum requirements of one app (`slug`, or its name): a one-sentence answer, then the RAM to plan, the smallest VPS that held it, the RAM, CPU and disk at idle and with 10 and 50 simultaneous users, the installation, and what the official documentation says |
| `stileex_get_measurement_method` | How the figures are measured, with the version of the method |

The same three tools also answer at the root address of the host, `https://mcp.stileex.xyz`. The server is open to assistants that run in a browser (CORS).

## How the figures are measured

1. **Installed the official way**: the method of the project, most of the time its Docker Compose file, its default configuration and the database it recommends, the version pinned by its tag and its digest.
2. **Measured under three profiles**: at idle, then with 10 and 50 simulated users played by k6 from another server; at least two independent runs each, from a clean snapshot, and a third when two runs differ by more than 10%.
3. **Memory to plan**: the highest working memory peak of the whole server, system and Docker included, over every run and the first start, plus 25%.
4. **Replayed at the smallest size**: the smallest server of a neutral scale (memory 512 MiB, 1, 2, 4, 8 or 16 GiB; 1, 2, 4 or 8 vCPU) that holds the memory to plan is confirmed by playing the sustained profile again at exactly that size.

The method in full, versioned: https://stileex.xyz/en/method

## About Stileex

Stileex publishes the measured server requirements of self-hosted software: the RAM, CPU and disk each application really uses, measured on a bench, and the smallest server it was validated on. Every figure carries the application version, the date and the method version, and the data is open, through its pages, a public API and an MCP server that AI assistants can call.

Measured and validated on a [Simafri VPS Pro](https://www.simafri.com/en/vps/), and each page names the Simafri plan that holds the application.

Website: https://stileex.xyz · Contact: contact@stileex.xyz

## License

The measurements are open data under the [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) license: reuse them, citing Stileex and linking to the page of the application. The files of this repository are under the license in `LICENSE`.
