---
name: laravel-plugin-discovery
description: Use when finding or evaluating Laravel packages (maintenance health, Laravel/PHP version compatibility, vendor reputation) via the free LaraPlugins.io MCP server. Covers the MCP endpoint config and the exact search-plugin-tool / get-plugin-details-tool parameter schemas and filter values.
---

# Laravel Plugin Discovery (LaraPlugins.io MCP)

Find and evaluate Laravel packages using the LaraPlugins.io MCP server. Free, no API key.

## MCP Configuration

Add to `mcpServers` in `~/.claude.json` (or `.mcp.json`):

```json
"laraplugins": {
  "type": "http",
  "url": "https://laraplugins.io/mcp/plugins"
}
```

## Tools

### search-plugin-tool

Search packages by keyword, health, vendor, and version compatibility.

Parameters (all optional):
- `text_search` (string): keyword, e.g. "permission", "admin", "api"
- `health_score` (string): `healthy`, `medium`, `unhealthy`, or `unrated` (lowercase)
- `laravel_compatibility` (string): Laravel major version as a string — `"5"` through `"13"`
- `php_version` (string): `"5.0"` through `"5.6"`, `"7.0"` through `"7.4"`, `"8.0"` through `"8.5"`
- `vendor_filter` (string): vendor name, e.g. "spatie", "laravel"
- `page` (number): pagination
- `registry` (string): `packagist` (default), `crates_io`, or `go_modules`

### get-plugin-details-tool

Fetch detailed metrics, readme, and version history for one package.

Parameters:
- `package` (string, required): full Composer name, e.g. "spatie/laravel-permission"
- `include_versions` (boolean, optional): include version history
- `registry` (string, optional): as above

Detail responses include health score, last activity, Laravel/PHP compatibility matrix, vendor risk score, security advisories, and version history.

The server also exposes `search-plugin-semantic-tool` (`query`, required; `limit` 1-25) for natural-language use-case search, plus `get-plugin-lists-tool` and `get-curated-tool-recommendations`.

## Health Bands

| Band | Meaning |
| --- | --- |
| `Healthy` | Active maintenance, recent updates |
| `Medium` | Occasional updates |
| `Unhealthy` | Abandoned or rarely maintained |
| `Unrated` | Not yet assessed |

Prefer `healthy` for production; always match `laravel_compatibility` to the target project's version.

## Example Calls

```
search-plugin-tool({ text_search: "authentication", health_score: "healthy" })

search-plugin-tool({ text_search: "admin panel", laravel_compatibility: "12" })

search-plugin-tool({ vendor_filter: "spatie", health_score: "healthy" })

get-plugin-details-tool({ package: "spatie/laravel-permission", include_versions: true })
```
