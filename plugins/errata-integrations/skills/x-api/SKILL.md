---
name: x-api
description: Use when interacting with the X (Twitter) API programmatically - posting tweets, threads, media, reading timelines, or searching. Covers v2 endpoints including media upload, OAuth 2.0 user context vs Bearer token rules, the OAuth 1.0a retirement, reply restrictions, payload shapes, rate-limit headers, and error handling.
---

# X (Twitter) API

Base URL for v2: `https://api.x.com/2`. Media upload is v2 too (`/2/media/upload`); the v1.1 `upload.twitter.com/1.1/media/upload.json` endpoints were sunset on 2025-06-09.

Confirm the base domain (`api.x.com` vs `api.twitter.com`) against current docs — it can shift as the post-rebrand migration continues.

## Authentication

The choice is dictated by the operation, not preference:

- **OAuth 2.0 Bearer token (app-only)** — read-only public data: search, timelines, user lookup.
- **OAuth 2.0 Authorization Code with PKCE (user context)** — every write: posting tweets, media upload, DMs, account management. Scopes for posting with media: `tweet.read tweet.write users.read media`; access tokens last 2 hours, add `offline.access` to get a refresh token.
- **OAuth 1.0a (user context)** — existing apps only: disabled for newly created apps, retired on 2027-03-31. Stored 1.0a user tokens can be exchanged for OAuth 2.0 tokens without re-consent.

```bash
export X_BEARER_TOKEN="..."
export X_USER_ACCESS_TOKEN="..."   # OAuth 2.0 user context
# OAuth 1.0a credentials (existing apps only):
export X_CONSUMER_KEY="..."
export X_CONSUMER_SECRET="..."
export X_ACCESS_TOKEN="..."
export X_ACCESS_TOKEN_SECRET="..."
```

Legacy env names (`X_API_KEY`, `X_API_SECRET`, `X_ACCESS_SECRET`) may exist in older setups; prefer the `X_CONSUMER_*` / `X_ACCESS_TOKEN_SECRET` names for new wiring. Tokens are regenerated at console.x.com.

```python
import os
import requests

bearer_headers = {"Authorization": f"Bearer {os.environ['X_BEARER_TOKEN']}"}

# `oauth` = user-context session used by all write examples
oauth = requests.Session()
oauth.headers["Authorization"] = f"Bearer {os.environ['X_USER_ACCESS_TOKEN']}"

# Existing OAuth 1.0a apps, until 2027-03-31:
# from requests_oauthlib import OAuth1Session
# oauth = OAuth1Session(os.environ["X_CONSUMER_KEY"],
#     client_secret=os.environ["X_CONSUMER_SECRET"],
#     resource_owner_key=os.environ["X_ACCESS_TOKEN"],
#     resource_owner_secret=os.environ["X_ACCESS_TOKEN_SECRET"])
```

## Posting

`POST https://api.x.com/2/tweets` (user context). Success status is **201**; tweet ID at `resp.json()["data"]["id"]`.

```python
resp = oauth.post("https://api.x.com/2/tweets", json={"text": "Hello"})
tweet_id = resp.json()["data"]["id"]
```

Reply payload shape (also how threads are chained):

```json
{"text": "...", "reply": {"in_reply_to_tweet_id": "<tweet_id>"}}
```

On self-serve (non-Enterprise) access, a programmatic reply is permitted only if the original post's author summoned the replying account (@mention or quote of its post). The docs do not state an exemption for replying to your own posts, so verify a thread on the target account before relying on it.

Thread = sequential posts, each replying to the previous ID:

```python
def post_thread(oauth, tweets: list[str]) -> list[str]:
    ids, reply_to = [], None
    for text in tweets:
        payload = {"text": text}
        if reply_to:
            payload["reply"] = {"in_reply_to_tweet_id": reply_to}
        resp = oauth.post("https://api.x.com/2/tweets", json=payload)
        reply_to = resp.json()["data"]["id"]
        ids.append(reply_to)
    return ids
```

## Media upload

Two steps: upload via `POST /2/media/upload`, then reference the returned `data.id` (a string) in the post. The one-shot call is for images (up to 5 MB) and GIFs; video uses `POST /2/media/upload/initialize`, `/{id}/append`, `/{id}/finalize`, then `GET /2/media/upload` while `processing_info` is returned.

```python
media_resp = oauth.post(
    "https://api.x.com/2/media/upload",
    files={"media": open("image.png", "rb")},
    data={"media_category": "tweet_image"},
)
media_id = media_resp.json()["data"]["id"]

resp = oauth.post(
    "https://api.x.com/2/tweets",
    json={"text": "Check this out", "media": {"media_ids": [media_id]}},
)
```

## Reading (Bearer token)

Search recent tweets — `GET https://api.x.com/2/tweets/search/recent`:

```python
resp = requests.get(
    "https://api.x.com/2/tweets/search/recent",
    headers=bearer_headers,
    params={
        "query": "from:someuser -is:retweet -is:reply",  # standard operators
        "max_results": 25,
        "tweet.fields": "created_at,public_metrics",
    },
)
```

User timeline — `GET https://api.x.com/2/users/{user_id}/tweets`:

```python
resp = requests.get(
    f"https://api.x.com/2/users/{user_id}/tweets",
    headers=bearer_headers,
    params={"max_results": 10, "tweet.fields": "created_at,public_metrics"},
)
```

User lookup — `GET https://api.x.com/2/users/by/username/{username}`:

```python
resp = requests.get(
    "https://api.x.com/2/users/by/username/someuser",
    headers=bearer_headers,
    params={"user.fields": "public_metrics,description,created_at"},
)
```

Expansion params (`tweet.fields`, `user.fields`) are comma-separated; without them responses contain only `id`, `text` and `edit_history_tweet_ids`. Engagement counts come back under `public_metrics`.

## Rate limits

Billing is pay-per-use credits (console.x.com), charged per resource read or per write; a post containing a URL costs far more than a plain one. Rate limits vary by endpoint, auth method, and access level, and change over time — read them from response headers instead of hardcoding tables:

- `x-rate-limit-remaining` — requests left in the window
- `x-rate-limit-reset` — window reset time (Unix timestamp)
- `x-rate-limit-limit` — window cap

```python
import time

remaining = int(resp.headers.get("x-rate-limit-remaining", 0))
if remaining < 5:
    reset = int(resp.headers.get("x-rate-limit-reset", 0))
    wait = max(0, reset - int(time.time()))
    # back off for `wait` seconds
```

## Error handling

```python
resp = oauth.post("https://api.x.com/2/tweets", json={"text": content})
if resp.status_code == 201:
    tweet_id = resp.json()["data"]["id"]
elif resp.status_code == 429:
    reset = int(resp.headers["x-rate-limit-reset"])   # rate limited; retry after reset
elif resp.status_code == 403:
    detail = resp.json().get("detail")  # permissions: app lacks write access, duplicate tweet, etc.
else:
    raise Exception(f"X API error {resp.status_code}: {resp.text}")
```

Common cases: 401 = bad/expired credentials or wrong auth scheme for the endpoint (e.g. Bearer on a write); 402 = credit balance depleted; 403 = app permission level or missing scope (read-only app trying to post), a disallowed reply, or duplicate content; 429 = rate limit, honor `x-rate-limit-reset`. v2 error bodies carry `title`, `detail`, and `errors[]`.
