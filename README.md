# Hackbait MCP server

Connect your AI tool to [Hackbait](https://hackbait.com/developers?utm_source=github&utm_medium=repo&utm_campaign=mcp_listing) and run outside-only website checks from chat. Each check returns a grade, the issues found in plain words, and the fix steps a developer applies. Hackbait shows how to fix each issue; you or your developer make the change. It works with any AI tool that supports MCP (Model Context Protocol), and one call costs less than having your AI run the check itself.

This repository holds connection details only. The server is hosted by Hackbait; there is nothing to install or run locally.

- **Server URL:** `https://hackbait.com/mcp`
- **Transport:** Streamable HTTP (JSON-RPC 2.0)
- **Sign-in:** OAuth 2.1 with PKCE and dynamic client registration. Your AI tool opens a Hackbait page where you approve the connection. You can also send an API key from the dashboard as `Authorization: Bearer <key>`.
- **Registry name:** `com.hackbait/website-checks` (see [`server.json`](./server.json))

## Tools

| Tool | What it does |
| --- | --- |
| `surface_scan` | An outside-only check of a public website. Returns a grade, the issues found and the fix steps for each one. |
| `vulnerability_scan` | A deeper outside-only assessment of a site you have verified you own. Returns a job id right away; the report link follows when it finishes. |
| `get_scan_job` | Checks on a Vulnerability Scan job by its id and returns the result when it's done. |

The two scan tools use prepaid credits from your Hackbait account. Current costs are listed in each tool's description and on [hackbait.com/developers](https://hackbait.com/developers?utm_source=github&utm_medium=repo&utm_campaign=mcp_listing). Looking up a job with `get_scan_job` does not spend credits. Scan only sites you own or are allowed to test.

Listing the tools does not need sign-in. Running a scan does.

## Add it to your AI tool

### Claude (claude.ai, Desktop, mobile)

Settings → Connectors → **Add custom connector**, then paste `https://hackbait.com/mcp` and sign in when asked.

### Claude Code

```bash
claude mcp add --transport http hackbait https://hackbait.com/mcp
```

### Cursor

Add to `~/.cursor/mcp.json` (or `.cursor/mcp.json` in a project):

```json
{
  "mcpServers": {
    "hackbait": {
      "url": "https://hackbait.com/mcp"
    }
  }
}
```

### VS Code (GitHub Copilot)

Add to `.vscode/mcp.json`:

```json
{
  "servers": {
    "hackbait": {
      "type": "http",
      "url": "https://hackbait.com/mcp"
    }
  }
}
```

### Cline

Add to `cline_mcp_settings.json`:

```json
{
  "mcpServers": {
    "hackbait": {
      "type": "streamableHttp",
      "url": "https://hackbait.com/mcp",
      "disabled": false
    }
  }
}
```

### Windsurf

Add to `~/.codeium/windsurf/mcp_config.json`:

```json
{
  "mcpServers": {
    "hackbait": {
      "serverUrl": "https://hackbait.com/mcp"
    }
  }
}
```

### Using an API key instead of sign-in

Create a key in the [Hackbait dashboard](https://hackbait.com/developers) and keep it in an environment variable. Never commit it. See [`configs/api-key-header.example.json`](./configs/api-key-header.example.json).

All snippets are also in [`configs/`](./configs).

## REST API

The same checks are available over HTTPS. The OpenAPI 3.1 document is at `https://hackbait.com/openapi.json`.

## Links

- Developer docs and dashboard: https://hackbait.com/developers?utm_source=github&utm_medium=repo&utm_campaign=mcp_listing
- Developer terms: https://hackbait.com/developers/terms
- Privacy: https://hackbait.com/privacy
- Support: support@hackbait.com

## License

[MIT](./LICENSE). This license covers the files in this repository. The hosted Hackbait service is covered by the developer terms.
