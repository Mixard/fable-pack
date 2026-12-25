---
name: uspto-database
description: Use when querying official US patent or trademark records — granted patents, pre-grant publications, application status, assignments, or trademark status via USPTO systems. Covers Open Data Portal (ODP) file-wrapper search and bulk datasets with x-api-key auth, the paused PatentsView PatentSearch API, TSDR trademark retrieval, and assignment records.
---

# USPTO Database

Use this skill when a task needs official United States patent or trademark records. This is a data-gathering and record-verification workflow — do not use it to give legal advice.

## When to Use

- Searching granted patents or pre-grant publications
- Checking patent application status, file-wrapper data, assignments, or prosecution history
- Looking up trademark status, documents, or assignment history
- Building reproducible prior-art, portfolio, or IP-landscape research

## Source Selection

Prefer official USPTO or USPTO-supported surfaces first:

- **Open Data Portal (ODP)** — current home for migrated USPTO datasets and APIs
- **Patent File Wrapper** — public patent application bibliographic and file-wrapper records
- **PatentsView bulk datasets in ODP** — disambiguated granted-patent and pre-grant publication tables (the PatentSearch API is paused, see below)
- **TSDR Data API** — trademark status and document retrieval
- **Assignment Center** (https://assignmentcenter.uspto.gov/) — ownership transfer records
- **PTAB data in ODP** — Patent Trial and Appeal Board proceedings

Use secondary sources (Google Patents, Lens.org) only as convenience indexes; cross-check the official record when the answer matters.

## Authentication

Many USPTO API flows require an API key. Store keys in environment variables or a secret manager.

```bash
export USPTO_API_KEY="..."        # ODP (api.uspto.gov)
export USPTO_TSDR_API_KEY="..."   # TSDR (tsdrapi.uspto.gov), a separate key
```

- **ODP:** send `x-api-key`. Getting a key needs a USPTO.gov account (with MFA) linked to a verified ID.me account; see https://data.uspto.gov/apis/getting-started. A key unused for 90 days is deleted.
- **TSDR:** register at https://account.uspto.gov/api-manager/ and send `USPTO-API-KEY`.
- **ODP limits:** one request at a time per key (no parallel calls), weekly quotas, HTTP 429 on excess; wait at least 5 seconds before retrying.

## PatentsView / PatentSearch (paused)

The PatentSearch API is unavailable: PatentsView moved to ODP starting 2026-03-20, `search.patentsview.org` no longer resolves, and USPTO gives no estimate for relaunching the API (checked 2026-12-25; recheck the transition guide). Old PatentSearch keys do not work with ODP, and its JSON query DSL has no ODP endpoint.

- Portfolio, assignee, inventor, or classification analysis: download the PatentsView bulk tables (`pvgpatdis` for granted patents, `pvpgpubdis` for pre-grant publications, under https://data.uspto.gov/bulkdata/datasets/) and query them locally. Product metadata, including file URLs: `GET https://api.uspto.gov/api/v1/datasets/products/{productId}`.
- Application search: use Patent File Wrapper search (applications filed from 2001 on).

```python
import os, requests

payload = {
    "q": "applicationMetaData.inventionTitle:Nanobody",
    "rangeFilters": [{"field": "applicationMetaData.filingDate",
                      "valueFrom": "2024-01-01", "valueTo": "2024-12-31"}],
    "sort": [{"field": "applicationMetaData.filingDate", "order": "Desc"}],
    "pagination": {"offset": 0, "limit": 25},
}

response = requests.post(
    "https://api.uspto.gov/api/v1/patent/applications/search",
    headers={"x-api-key": os.environ["USPTO_API_KEY"]},
    json=payload,
    timeout=30,
)
response.raise_for_status()
print(response.json())
```

Verify field names and request parameters in the ODP Swagger UI (https://data.uspto.gov/swagger/index.html) before reusing a query.

## Trademark / TSDR Workflow

Use TSDR when the task needs trademark case status, documents, images, owner history, or prosecution events.

1. Normalize the serial number or registration number.
2. Fetch status first: `GET https://tsdrapi.uspto.gov/ts/cd/casestatus/sn{serial}/info` (`rn{registration}` for registration numbers) with the `USPTO-API-KEY` header.
3. Fetch documents only if needed.
4. Respect the rate limits: 60 requests per key per minute, 4 per minute for PDF, ZIP, and multi-case downloads.

For large trademark pulls, prefer documented bulk-data flows rather than screen-scraping public pages.

## File Wrapper and Assignments

For application status, transaction history, and prosecution documents, start with ODP Patent File Wrapper search using exact identifiers (application number, publication number, patent number, or party name). Record whether the record is a granted patent, pre-grant publication, or pending application.

For ownership, search official assignment data (Assignment Center, or per application `GET https://api.uspto.gov/api/v1/patent/applications/{applicationNumberText}/assignment`) by patent/application/registration number, assignor, assignee, or reel/frame. Record conveyance text, execution date, recordation date, and parties. Distinguish assignment records from current legal-ownership conclusions; if ownership is material, flag for attorney review.

## References

- USPTO Open Data Portal: https://data.uspto.gov/
- ODP API getting started: https://data.uspto.gov/apis/getting-started
- ODP API rate limits: https://data.uspto.gov/apis/api-rate-limits
- PatentsView-to-ODP transition guide: https://data.uspto.gov/support/transition-guide/patentsview
- TSDR FAQ (API key, rate limits): https://tsdr.uspto.gov/faqview
