---
name: free-tier-scraper-apis
description: Use when building zero-cost scraping or data-enrichment pipelines on free API tiers. Covers Gemini free-tier model IDs and where to read rate limits, the generativelanguage REST endpoint and payload, Notion API property JSON shapes, model fallback, and scraping-method choice.
---

# Free-Tier APIs for Scraper Pipelines

Reference for the common free stack: `requests`/BeautifulSoup or Playwright for collection, Gemini free tier for enrichment, Notion API for storage.

## Gemini free tier

Model IDs with a free tier (API key from AI Studio, no billing), as of December 2026:

| Model | Notes |
|---|---|
| `gemini-3.5-flash-lite` | stable; replacement for `gemini-2.5-flash` |
| `gemini-3.1-flash-lite` | stable; shutdown date May 7, 2027 |
| `gemini-3.6-flash` | stable |
| `gemini-3.8-flash` | stable |
| `gemini-flash-latest` | alias, hot-swapped to newer releases (2-week email notice) |

Google does not publish a static free-tier RPM/RPD table: read your project's active limits at https://aistudio.google.com/rate-limit. Limits apply per project, not per key; RPD resets at midnight Pacific. Model availability and free-tier status: https://ai.google.dev/gemini-api/docs/pricing and https://ai.google.dev/gemini-api/docs/deprecations

All `gemini-2.0-*` models were shut down on June 1, 2026. `gemini-2.5-flash` requests are now routed to `gemini-3.5-flash-lite`.

### REST endpoint

```
POST https://generativelanguage.googleapis.com/v1beta/models/{MODEL}:generateContent?key={API_KEY}
```

Payload for JSON-out enrichment:

```json
{
  "contents": [{"parts": [{"text": "your prompt"}]}],
  "generationConfig": {
    "responseMimeType": "application/json",
    "maxOutputTokens": 2048
  }
}
```

Response text lives at `candidates[0].content.parts[0].text`. Even with `responseMimeType: application/json` some models wrap output in ` ```json ` fences; strip them before `json.loads`. Do not send `temperature`, `topP` or `topK`: deprecated on Gemini 3.5 and newer Flash models. Keep `maxOutputTokens` at 2048+ for batch responses, otherwise truncated JSON fails to parse.

### Fallback chain and batching

- On HTTP 429 (quota) or 404 (model retired), retry the same prompt on the next model: `gemini-3.5-flash-lite -> gemini-3.1-flash-lite -> gemini-3.6-flash -> gemini-flash-latest`. Model IDs churn; the `-latest` alias survives retirements.
- Batch items into one prompt (about 5 per call, response as `{"analyses": [...]}` in input order) instead of one call per item; per-item calls exhaust RPM immediately.
- Self-throttle: sleep at least `60 / RPM` seconds between calls, using the lowest RPM in the chain as shown in AI Studio.

## Notion API property shapes

Writing rows via `pages.create(parent={"data_source_id": ds_id}, properties=...)` (Notion API `2025-09-03`+; get `ds_id` from `databases.retrieve(db_id)["data_sources"][0]["id"]`). Each property type has its own JSON wrapper:

```json
{
  "Name":       {"title": [{"text": {"content": "Item name"}}]},
  "Summary":    {"rich_text": [{"text": {"content": "text, max 2000 chars per block"}}]},
  "URL":        {"url": "https://example.com/item"},
  "Status":     {"select": {"name": "New"}},
  "Tags":       {"multi_select": [{"name": "backend"}, {"name": "remote"}]},
  "Score":      {"number": 87},
  "Date Found": {"date": {"start": "2026-07-21"}},
  "Done":       {"checkbox": true}
}
```

Gotchas:
- `title` and `rich_text` are arrays of blocks; a single `text.content` block is capped at 2000 characters — truncate before writing.
- `select`/`multi_select` options are auto-created on write if the `name` is new.
- Reading back: a `url` property is at `page["properties"]["URL"]["url"]`; title text at `["Name"]["title"][0]["plain_text"]`.
- `data_sources.query` (replaces `databases.query`, removed from `notion-client` 3.x) paginates at `page_size` max 100; loop with `start_cursor` = `next_cursor` while `has_more`. Query all existing URLs first to deduplicate before pushing.

## BeautifulSoup vs Playwright

Start with `requests` + BeautifulSoup (`lxml` parser) — it covers most public sites at zero overhead. If the response HTML is empty or missing the data, the page is JS-rendered: first check DevTools for the underlying JSON API the page calls (scraping that is faster and more stable), and only fall back to Playwright (`page.goto` + `wait_for_selector` + `page.content()`, then parse with BeautifulSoup) when no API exists. Playwright in CI needs a browser install step (`python -m playwright install chromium --with-deps`).
