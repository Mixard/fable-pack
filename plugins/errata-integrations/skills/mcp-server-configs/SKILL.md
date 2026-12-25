---
name: mcp-server-configs
description: Use when configuring MCP servers in .claude.json or .mcp.json. Covers exact launch commands, package names, pinned versions, and hosted HTTP endpoints for common MCP servers (Jira, GitHub, Supabase, Playwright, fal.ai, Cloudflare, Vercel, and others).
---

# MCP Server Configs

Reference snapshot of working MCP server configurations (package names and URLs verified as of 2026-12; versions drift, treat as a lookup aid). Copy entries into the `mcpServers` section of `~/.claude.json` (global) or `.mcp.json` (project).

Pinned versions (e.g. `mcp-atlassian==0.24.11`) and hosted URLs drift monthly; if a config fails, check the package registry or vendor docs for the current version, and prefer `@latest` only where already used above.

Config shapes:
- stdio servers: `{"command": ..., "args": [...], "env": {...}}`
- hosted HTTP servers: `{"type": "http", "url": ..., "headers": {...}}`

Claude Code defers MCP tool definitions by default (tool search): only tool names and server instructions load at session start. Where tool search is off, every enabled server's schemas load into context.

## stdio servers

```json
{
  "jira": {
    "command": "uvx",
    "args": ["mcp-atlassian==0.24.11"],
    "env": {
      "JIRA_URL": "...",
      "JIRA_USERNAME": "you@example.com",
      "JIRA_API_TOKEN": "..."
    }
  },
  "firecrawl": {
    "command": "npx",
    "args": ["-y", "firecrawl-mcp"],
    "env": { "FIRECRAWL_API_KEY": "..." }
  },
  "supabase": {
    "command": "npx",
    "args": ["-y", "@supabase/mcp-server-supabase@latest", "--project-ref=PROJECT_REF"],
    "env": { "SUPABASE_ACCESS_TOKEN": "..." }
  },
  "memory": {
    "command": "npx",
    "args": ["-y", "@modelcontextprotocol/server-memory"]
  },
  "sequential-thinking": {
    "command": "npx",
    "args": ["-y", "@modelcontextprotocol/server-sequential-thinking"]
  },
  "filesystem": {
    "command": "npx",
    "args": ["-y", "@modelcontextprotocol/server-filesystem", "/path/to/projects"]
  },
  "playwright": {
    "command": "npx",
    "args": ["-y", "@playwright/mcp", "--browser", "chrome"]
  },
  "fal-ai": {
    "command": "npx",
    "args": ["-y", "fal-ai-mcp-server"],
    "env": { "FAL_KEY": "..." }
  },
  "exa-web-search": {
    "command": "npx",
    "args": ["-y", "exa-mcp-server"],
    "env": { "EXA_API_KEY": "..." }
  },
  "context7": {
    "command": "npx",
    "args": ["-y", "@upstash/context7-mcp@latest"]
  },
  "railway": {
    "command": "railway",
    "args": ["mcp"]
  },
  "confluence": {
    "command": "npx",
    "args": ["-y", "confluence-mcp-server"],
    "env": {
      "CONF_MODE": "cloud",
      "CONF_BASE_URL": "...",
      "CONF_USERNAME": "...",
      "CONF_TOKEN": "..."
    }
  },
  "magic-ui": {
    "command": "npx",
    "args": ["-y", "@magicuidesign/mcp@latest"]
  }
}
```

Notes:
- `mcp-atlassian` is Python (uvx). Do not pin below 0.22.0: that release fixed a batch of security advisories (file read via attachment tools, SSRF, HTTP-transport auth bypass).
- Supabase server takes the project ref as a CLI flag, not an env var; the personal access token is required (`SUPABASE_ACCESS_TOKEN`). Supabase also hosts `https://mcp.supabase.com/mcp` (OAuth login).
- Playwright MCP without `--browser` defaults to the installed Google Chrome; pass `--browser chromium` for Playwright's own build.
- Railway MCP ships inside the Railway CLI (install it and run `railway login` first); the `@railway/mcp-server` npm package is deprecated.
- `@modelcontextprotocol/server-github` is deprecated and archived; use GitHub's hosted server (below).

## Hosted HTTP servers

```json
{
  "github": {
    "type": "http",
    "url": "https://api.githubcopilot.com/mcp/",
    "headers": { "Authorization": "Bearer YOUR_GITHUB_PAT" }
  },
  "browserbase": { "type": "http", "url": "https://mcp.browserbase.com/mcp?browserbaseApiKey=..." },
  "vercel": { "type": "http", "url": "https://mcp.vercel.com" },
  "cloudflare-docs": { "type": "http", "url": "https://docs.mcp.cloudflare.com/mcp" },
  "cloudflare-workers-builds": { "type": "http", "url": "https://builds.mcp.cloudflare.com/mcp" },
  "cloudflare-workers-bindings": { "type": "http", "url": "https://bindings.mcp.cloudflare.com/mcp" },
  "cloudflare-observability": { "type": "http", "url": "https://observability.mcp.cloudflare.com/mcp" },
  "clickhouse": { "type": "http", "url": "https://mcp.clickhouse.cloud/mcp" },
  "laraplugins": { "type": "http", "url": "https://laraplugins.io/mcp/plugins" },
  "browser-use": {
    "type": "http",
    "url": "https://api.browser-use.com/v3/mcp",
    "headers": { "x-browser-use-api-key": "..." }
  }
}
```

Cloudflare exposes separate MCP endpoints per capability (docs, builds, bindings, observability) rather than one combined server. browser-use authenticates via the `x-browser-use-api-key` header (or `Authorization: Bearer`), not an env var; its docs label the hosted server legacy and point to the local Browser Use MCP server or Playwright MCP for direct browser control. The Browserbase npm packages (`@browserbasehq/mcp-server-browserbase`, `@browserbasehq/mcp`) are deprecated; use the hosted URL.
