---
name: n8n-selfhosted-ops
description: Use when operating a self-hosted n8n instance (npm/systemd, no Docker) - importing workflows via CLI without an API key, exposing env vars to workflow expressions, credential export/import that keeps node links, and the Telegram human-in-the-loop pattern that avoids the broken sendAndWait node. Verified on n8n 2.8.
---

# Self-hosted n8n operations

Verified on n8n 2.8 (global npm install, systemd service, sqlite backend). The facts
below are the ones models reliably get wrong: they assume the REST API is the only
import path, that .env files load automatically, and that sendAndWait works.

n8n 3.0 (stable since 2026-11-26) requires Docker: npm installs are no longer supported and no runnable 3.x
package is published to npm. Everything below applies to 2.x npm installs.

## Workflow import without an API key

`n8n import:workflow --input=/path/to/workflow.json` writes directly into the sqlite
DB, bypassing the REST API entirely - no API key, no running UI session needed.
Safe to run repeatedly: the command also applies pending DB migrations on start.
Success output: `Successfully imported 1 workflow.` / `Successfully imported N workflows.`

On 2.x, import deactivates every imported workflow, including ones that were active; publish again with
`n8n publish:workflow --id=<ID>`. A running instance may need a restart to apply the change.

- List workflows and recover IDs: `n8n list:workflow` (returns `ID|Name` rows).
- Gotcha: running import via `sudo -u OTHER_USER` fails with `EACCES` when the JSON
  is root-owned mode 600. Keep the file readable or run as the service user.

## Env vars in workflow expressions

n8n does NOT read a project `.env` automatically. For `{{$env.FOO}}` to resolve,
the variable must be in the service environment, and since 2.0 env access from expressions and
the Code node is blocked unless `N8N_BLOCK_ENV_ACCESS_IN_NODE=false`. With systemd:

```
sudo systemctl edit n8n
# add:
[Service]
EnvironmentFile=/path/to/.env
Environment=N8N_BLOCK_ENV_ACCESS_IN_NODE=false
# then:
systemctl daemon-reload && systemctl restart n8n
```

## Credentials travel separately

Workflow JSON exports reference credentials by ID only - the secrets themselves are
not in the file, so a workflow imported alone points every credentialed node at a
dangling ID. Export them on the source with
`n8n export:credentials --all --decrypted --output=creds.json` and import with
`n8n import:credentials --input=creds.json`; ids are preserved, so nodes re-link
without UI work. Across instances with different encryption keys keep `--decrypted`
on export (the target re-encrypts). Only credentials that never existed on the
source need manual creation (Settings > Credentials > New).

## Webhook URLs

Public format: `{WEBHOOK_URL}/webhook/{path}` with `path` from the Webhook node. Behind a proxy set
`WEBHOOK_URL`; from n8n 2.35 it is deprecated in favor of `N8N_WEBHOOK_URL` (available from 2.30).
Meta, Google Business Profile, and Telegram all reject plain HTTP callbacks -
a reverse proxy with TLS (or n8n's built-in SSL config) is a hard prerequisite.

## Telegram human-in-the-loop: do not use sendAndWait

`Telegram.sendAndWait` has long-standing bugs (n8n issues #13331, #15492). As of
n8n 2.31 (July 2026) both issues were closed "not planned" by the stale-bot without
a fix, so the workaround below remains necessary; re-check only if n8n ships an
explicit fix. Working pattern:

1. `Telegram: sendMessage` with an `inline_keyboard` whose button URLs embed the
   execution resume URL: `{{$execution.resumeUrl}}?answer=approve` / `?answer=reject`.
2. A `Wait` node in `webhook` mode listens on that resume URL.
3. Downstream nodes read the choice from `$json.query.answer`.

For dynamic inline keyboards (button list built at runtime), the native Telegram node
cannot express them - call `https://api.telegram.org/bot{token}/sendMessage` directly
with an HTTP Request node and build `reply_markup` yourself.
