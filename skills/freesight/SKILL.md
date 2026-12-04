---
name: freesight
description: Query 74 free, keyless public data sources for competitive research, OSINT, market intelligence, app store analytics, jobs, SEC filings, academic papers, and web scraping using the freesight Python SDK.
---

# FreeSight SDK Usage Guide

Use `freesight` (imported in Python as `freesignt`) to fetch structured data from 74 free, keyless public APIs with built-in token-bucket rate limiting (`RateGovernor`), adaptive 429 cooldowns (`penalize_until`), TTL caching (`TTLCache`), and single-flight request coalescing (`SingleFlight`).

See [references/sources.md](references/sources.md) for the exact parameter table of all 74 sources.

## Execution & Environment Rules

- **PyPI package:** `freesight` | **Python import:** `freesignt` (note the `n` in `signt`).
- **Keep target projects clean:** Do **NOT** run `uv add freesight` or `pip install freesight` in a user's repository or worktree unless explicitly requested.
- **Run ephemerally with `uv`:** Always execute queries via `uv run --with freesight` so fresh git worktrees work immediately without modifying `pyproject.toml`:
  ```bash
  uv run --with freesight python -c "import freesignt; ..."
  ```

## Quickstart Patterns

### 1. One-off Synchronous Calls
Best for quick CLI commands or single lookups using the process-wide default client.
```python
import freesignt

result = freesignt.fetch("itunes_search", term="notion", country="us", limit=5)
if result.ok:
    print(result.data)
else:
    print(f"Error ({result.status}): {result.error}")
```

### 2. Scoped Synchronous Client
Use a context manager to cleanly shut down the underlying `_SyncBridge` daemon thread and `HttpEngine`. **Never use `FreeSight` inside an active `asyncio` event loop** (raises `SyncClientInAsyncContextError`).
```python
from freesignt import FreeSight

with FreeSight(rate_multiplier=0.5) as client:
    # Source names work directly as methods via __getattr__
    res = client.hn_algolia(query="opencode", tags="show_hn")
    if res.ok:
        for hit in res.data.get("hits", []):
            print(hit.get("title"), hit.get("url"))
```

### 3. Asynchronous Client (Recommended for Multi-Source & Bulk Queries)
Use `AsyncFreeSight` when fetching across multiple sources or company boards concurrently. Concurrent identical requests are automatically coalesced via `SingleFlight`.
```python
import asyncio
from freesignt import AsyncFreeSight

async def main():
    async with AsyncFreeSight() as client:
        r1, r2 = await asyncio.gather(
            client.ecosyste_ms(owner="astral-sh", repo="uv"),
            client.pypi_metadata(package="httpx"),
        )
        # Inspect active host rate limits and 429 cooldowns
        print(client.rate_snapshot())
        return r1.data, r2.data

asyncio.run(main())
```

## Discovering Sources & Schemas

Read `references/sources.md` or introspect dynamically via Python:

```python
from freesignt import FreeSight

with FreeSight() as client:
    # List all 74 registered sources
    for src in client.list_sources():
        print(f"{src.name}: {src.description}")

    # Inspect derived JSON Schema & rate limits for any source
    info = client.describe("greenhouse_jobs")
    print(info.input_schema)
    print(f"Rate limit: {info.rate_limit} req / {info.rate_period_s}s")
```

## Core API & Pipeline Controls

Every `fetch()` or `client.<source_name>()` call accepts two reserved pipeline keyword arguments alongside the source's own parameters:
- `refresh=True`: Bypass `TTLCache` and force a live network request.
- `ttl=300`: Override the source's default cache TTL (in seconds) for this call.

### `FetchResult` Contract
Network and HTTP errors **do not raise exceptions**; `HttpEngine.request()` catches them and returns a `FetchResult` object (only invalid arguments raise `ValueError`, and unknown sources raise `SourceNotFoundError`):
- `result.ok` (`bool`): `True` if HTTP 200 and parsing succeeded.
- `result.data` (`dict | list | str | None`): Normalized payload when `ok=True`.
- `result.error` (`str | None`): Error reason or cooldown notice when `ok=False`.
- `result.status` (`int | None`): HTTP status code (`None` on network/DNS/TLS failure).
- `result.cached` (`bool`): Whether the response came from `TTLCache`.
- `result.meta` (`dict`): Diagnostics including `rate_key`, `rate_limit` headers, and `cooldown_s`.

## Multi-Step Research Playbooks

### 1. Finding Job Postings Across Companies
`greenhouse_jobs(company=...)` and `lever_jobs(company=...)` query **single company job boards** using a company slug—they are not global job search engines. When asked to find roles (e.g., *"remote data analyst jobs"*):
1. **Discover boards & listings via search:** Query `ddg_search` or `google_news` with `site:boards.greenhouse.io` or `site:jobs.lever.co` plus role/location keywords (e.g., `ddg_search(query='site:boards.greenhouse.io "data analyst" "remote"', max_results=20)`).
2. **Check HN hiring threads & YC startups:** Query `hn_algolia(query="Who is hiring", tags="ask_hn")` and `yc_companies(kind="hiring")` for hiring companies.
3. **Pull structured board details:** Extract company slugs from the discovered URLs, then fetch full job listings concurrently via `AsyncFreeSight` using `greenhouse_jobs(company=slug)` and `lever_jobs(company=slug)`, filtering results by title, location, and timezone requirements.

### 2. Domain OSINT & Infrastructure Recon
1. **Subdomains & IPs:** Run `certspotter(domain=...)`, `subdomain_center(domain=...)`, `otx_passive_dns(domain=...)`, and `rapiddns(domain=...)` concurrently (`rapiddns` and `hackertarget` also return an `ip_map`).
2. **Port & Vulnerability Scan:** Pass resolved IPv4/IPv6 addresses from `ip_map` into `shodan_internetdb(ip=...)` (it does not accept domain names).
3. **Historical Pages & Registration:** Combine `rdap_domain(domain=...)` (`.com`/`.net` default; pass `tld_api` for other TLDs), `wayback_cdx(domain=...)`, and `urlscan(domain=...)`.

## Operational Rules & Caveats

1. **SEC EDGAR User-Agent:** When querying `sec_edgar` or `sec_form_d`, pass a real identifying string (`"CompanyName contact@domain.com"`) via `FreeSight(sec_user_agent="...")` to comply with SEC fair-access rules.
2. **Slow, Strict & Fragile Sources:**
   - **GitHub bulk queries:** `github_public` is capped at 8 req/min anonymous; use `ecosyste_ms(owner=..., repo=...)` (100 req/min) for repo metadata whenever possible.
   - **Slow / serial sources:** `crt_sh` (90s timeout, 1 req/20s) and `steamspy` (1 req/2s) are strictly throttled; prefer `certspotter` / `subdomain_center` before `crt_sh`.
   - **Long 429 cooldowns:** `steam_store` enforces a 300s cooldown on 429. `HttpEngine` fails fast (`ok=False`) whenever cooldown > 30s (`rate_retry_cap_s`).
   - **Anti-bot / network-sensitive sources:** `ddg_search` (uses `ddgs` browser fingerprinting) is the most reliable web search source; `baidu` frequently triggers CAPTCHA, `mojeek` often returns empty HTML over `httpx`, `cn_stats` often returns 403, and `repology` / `jp_houjin_bangou` / `imf` may fail TLS handshakes depending on network region.
   - **Large payloads:** `yc_companies(kind="all")` returns several megabytes; prefer `kind="hiring"`, `"top"`, `"batch"`, `"industry"`, or `"tag"` when possible.
3. **Full URLs Required:** `jina_reader`, `allorigins`, `codetabs`, `corsproxy`, and `discourse` (`base_url`) validate that URLs start with `http://` or `https://`.
