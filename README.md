<img src="icon-512.png" alt="Stileex" width="96" height="96" align="left">

# Stileex MCP Server: measured server requirements of self-hosted software

How much memory and CPU does a self-hosted application really need? This **Model Context Protocol (MCP)** server answers with figures measured on a bench: the memory to plan for the whole server, the smallest server size validated by a replay, and the working memory and CPU of the application at idle, under light use and under sustained use.

Every figure comes from a measurement published at **[stileex.xyz/en/apps](https://stileex.xyz/en/apps)**, with the version of the application, the date and the version of the method. The data is open, under the **CC BY 4.0** license.

This is a **remote, hosted MCP server**: connect your agent to the endpoint below, with no key.

- **Endpoint:** `https://mcp.stileex.xyz/mcp/requirements`
- **Registry name:** `xyz.stileex/measured-requirements`
- **Transport:** Streamable HTTP, JSON-RPC 2.0 (MCP protocol `2025-06-18`)
- **Sister API:** `GET https://api.stileex.xyz/v1/apps` and `/v1/apps/{slug}`
- **Method:** https://stileex.xyz/en/method · **Open data:** https://stileex.xyz/en/data

## Quick start

```bash
curl -X POST https://mcp.stileex.xyz/mcp/requirements \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

## Client configuration

**Claude Desktop** (`mcp.json`):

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
| `find_apps` | The measured applications that match a name (`query`), a `category`, a server size (`fits_memory_mib`, `fits_vcpu`), sorted by `sort` |
| `get_app_requirements` | The full measurement of one application (`slug`): a one-sentence answer, then the memory to plan, the validated size, the resources per profile, the installation and the disk |
| `get_method` | The method the figures follow, with its version |

## How the figures are measured

1. **Installed the official way**: the method of the project, most of the time its Docker Compose file, its default configuration and the database it recommends, the version pinned by its tag and its digest.
2. **Measured under three profiles**: at idle, then with 10 and 50 simulated users played by k6 from another server; at least two independent runs each, from a clean snapshot, and a third when two runs differ by more than 10%.
3. **Memory to plan**: the highest working memory peak of the whole server, system and Docker included, over every run and the first start, plus 25%.
4. **Replayed at the smallest size**: the smallest server of a neutral scale (memory 512 MiB, 1, 2, 4, 8 or 16 GiB; 1, 2, 4 or 8 vCPU) that holds the memory to plan is confirmed by playing the sustained profile again at exactly that size.

The method in full, versioned: https://stileex.xyz/en/method

## License

The measurements are open data under the [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) license: reuse them, citing Stileex and linking to the page of the application. The files of this repository are under the license in `LICENSE`.
