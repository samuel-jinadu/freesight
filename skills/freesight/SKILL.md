---
name: freesight
description: Query 74 free, keyless public data sources for competitive research, OSINT, market intelligence, app store analytics, jobs, SEC filings, academic papers, and web scraping using the freesight Python SDK.
---

# FreeSight SDK Usage Guide

Use `freesight` (imported in Python as `freesignt`) to fetch structured data from 74 free, keyless public APIs with built-in token-bucket rate limiting, adaptive 429 cooldowns, TTL caching, and single-flight request coalescing.

## Installation & Import Note

- **PyPI / UV package name:** `freesight`
- **Python import name:** `freesignt` (note the `n` in `signt`)

Install in a project using `uv`:
```bash
uv add freesight
```

## Quickstart Patterns

### 1. One-off Synchronous Calls
Best for quick scripts or single lookups. Uses a process-wide default client.
```python
import freesignt

result = freesignt.fetch("itunes_search", term="notion", country="us", limit=5)
if result.ok:
    print(result.data)
else:
    print(f"Error ({result.status}): {result.error}")
```

### 2. Scoped Synchronous Client
Use a context manager to properly close the underlying background event loop and HTTP connections. **Never use `FreeSight` inside an active `asyncio` event loop** (raises `SyncClientInAsyncContextError`).
```python
from freesignt import FreeSight

with FreeSight(rate_multiplier=0.5) as client:
    # Source names work directly as methods
    res = client.hn_algolia(query="opencode", tags="show_hn")
    if res.ok:
        for hit in res.data.get("hits", []):
            print(hit.get("title"), hit.get("url"))
```

### 3. Asynchronous Client (Recommended for Agents & Concurrency)
Use `AsyncFreeSight` when running inside async applications or fetching multiple sources concurrently.
```python
import asyncio
from freesignt import AsyncFreeSight

async def main():
    async with AsyncFreeSight() as client:
        # Concurrent calls to the same host are automatically rate-limited & coalesced
        r1, r2 = await asyncio.gather(
            client.github_public(repo="astral-sh/uv"),
            client.pypi_metadata(package="httpx"),
        )
        return r1.data, r2.data

asyncio.run(main())
```

## Discovering Sources & Parameters

Do not guess source names or parameters. Introspect them dynamically via Python:

```python
import freesignt

# List all 74 registered sources
for src in freesignt.list_sources():
    print(f"{src.name}: {src.description}")

# Inspect exact JSON Schema & rate limits for a specific source
info = freesignt.fetch.__globals__["_get_default_client"]().describe("sec_form_d")
print(info.input_schema)
print(f"Rate limit: {info.rate_limit} req / {info.rate_period_s}s")
```

## Core API & Pipeline Controls

Every `fetch()` or `client.<source_name>()` call accepts two reserved pipeline keyword arguments alongside the source's own parameters:
- `refresh=True`: Bypass the TTL cache and force a live network request.
- `ttl=300`: Override the source's default cache TTL (in seconds) for this call.

### `FetchResult` Contract
Network and HTTP errors **do not raise exceptions**; they return a `FetchResult` object (only invalid arguments raise `ValueError`, and unknown sources raise `SourceNotFoundError`):
- `result.ok` (`bool`): `True` if HTTP 200 and parsing succeeded.
- `result.data` (`dict | list | str | None`): Normalized payload when `ok=True`.
- `result.error` (`str | None`): Error reason or cooldown notice when `ok=False`.
- `result.status` (`int | None`): HTTP status code (`None` on network/DNS/TLS failure).
- `result.cached` (`bool`): Whether the response came from cache.
- `result.meta` (`dict`): Diagnostics including `rate_key`, `rate_limit` headers, and `cooldown_s`.

## Available Source Categories (74 Total)

- **App Stores & Games:** `itunes_search`, `itunes_reviews`, `itunes_charts`, `steam_store`, `steamspy`, `itchio_feed`, `fdroid`
- **Code & Package Ecosystems:** `github_public` (low anonymous limit—prefer `ecosyste_ms` for bulk repo metadata), `ecosyste_ms`, `npm_registry`, `pypi_metadata`, `pypi_downloads`, `rubygems`, `crates`, `packagist`, `nuget`, `dockerhub`, `repology`, `wordpress_plugins`, `huggingface_hub`
- **Tech & Social Feeds:** `hn_algolia`, `hn_firebase`, `reddit`, `bluesky`, `mastodon_trends`, `v2ex`, `lobsters`, `discourse`, `youtube_rss`, `google_news`, `rsshub`
- **Search & Knowledge:** `ddg_search`, `searxng`, `baidu`, `yahoo`, `mojeek`, `wikipedia`, `wikidata`, `gdelt`
- **Web Fetching & Proxies:** `jina_reader` (renders JS pages to Markdown), `allorigins`, `codetabs`, `corsproxy`
- **Infrastructure & Threat Intel:** `crt_sh` (slow, single-threaded CT logs), `certspotter`, `rapiddns`, `subdomain_center`, `otx_passive_dns`, `hackertarget`, `shodan_internetdb`, `rdap_domain`, `wayback_cdx`, `common_crawl`, `urlscan`, `hudsonrock`
- **Corporate, VC & Jobs:** `sec_edgar`, `sec_form_d`, `yc_companies`, `signal_nfx`, `greenhouse_jobs`, `lever_jobs`, `fr_sirene`, `fr_bodacc`, `no_brreg`, `jp_houjin_bangou`, `fdic_banks`
- **Academic & Macro Stats:** `crossref`, `openalex`, `arxiv`, `worldbank`, `eurostat`, `oecd`, `imf`, `cn_stats`

## Operational Rules & Caveats

1. **SEC EDGAR User-Agent:** When querying `sec_edgar` or `sec_form_d`, pass a real identifying string (`"CompanyName contact@domain.com"`) via `FreeSight(sec_user_agent="...")` to comply with SEC fair-access rules.
2. **Slow / Strict Sources:**
   - `crt_sh` has a 90s timeout and strict serial rate limits; prefer `certspotter` or `subdomain_center` first, or run `crt_sh` asynchronously.
   - `steam_store` triggers a 300s cooldown on HTTP 429; `HttpEngine` will immediately fail fast (`ok=False`) rather than blocking for 5 minutes when cooldown exceeds 30s.
   - `github_public` allows only ~8–10 searches/min unauthenticated; use `ecosyste_ms` for GitHub repository metadata whenever possible.
3. **JS-Rendered Pages:** If a target webpage relies on client-side rendering or blocks standard HTTP clients, use `jina_reader(url="https://...")` to retrieve clean Markdown.
