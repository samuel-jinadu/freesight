# FreeSight Source Parameter Reference (74 Sources)

All sources also accept pipeline controls `refresh: bool = False` and `ttl: float | None = None`.  
`*` indicates a required parameter.

## App Stores & Games (5)

| Source | Parameters | Notes |
| :--- | :--- | :--- |
| `itunes_search` | `term*` (str), `country` (str = `"us"`), `entity` (str = `"software"`), `limit` (int = `20`) | App Store metadata search |
| `itunes_reviews` | `app_id*` (int \| str), `country` (str = `"us"`), `page` (int = `1`) | Numeric Apple ID; max ~10 pages |
| `itunes_charts` | `country` (str = `"us"`), `chart` (str = `"topfreeapplications"`), `limit` (int = `100`), `genre` (int \| None) | `chart`: `topfreeapplications`, `toppaidapplications`, `topgrossingapplications` |
| `steam_store` | `term` (str \| None), `appid` (int \| None), `cc` (str = `"us"`), `lang` (str = `"en"`) | Provide `appid` (priority) or `term`; 300s cooldown on 429 |
| `steamspy` | `request` (str = `"top100in2weeks"`), `appid` (int \| None) | `request`: `top100in2weeks`, `top100forever`, `top100weekly`, `all`, `appdetails` |
| `itchio_feed` | `feed` (str = `"newest"`) | `feed`: `newest`, `popular`, `free`; returns raw XML |
| `fdroid` | `package*` (str) | Android package ID (e.g., `"org.fdroid.fdroid"`) |

## Code & Package Ecosystems (12)

| Source | Parameters | Notes |
| :--- | :--- | :--- |
| `github_public` | `repo` (str \| None), `query` (str \| None), `per_page` (int = `10`) | `repo` = `"owner/name"`; low anonymous limit (8/min) |
| `ecosyste_ms` | `host` (str = `"GitHub"`), `owner` (str = `""`), `repo` (str = `""`) | Requires `owner` and `repo`; 100/min alternative to GitHub |
| `npm_registry` | `text*` (str), `size` (int = `20`) | Max `size` 250 |
| `pypi_metadata` | `package*` (str) | Package metadata & releases |
| `pypi_downloads` | `package*` (str) | Recent 30-day download stats |
| `rubygems` | `name` (str \| None), `search` (str \| None) | Provide `name` (exact gem) or `search` |
| `crates` | `crate` (str \| None), `search` (str \| None), `limit` (int = `10`) | Provide `crate` (exact) or `search` |
| `packagist` | `package` (str \| None), `search` (str \| None), `limit` (int = `10`) | `package` = `"vendor/name"` |
| `nuget` | `package_id` (str \| None), `search` (str \| None), `take` (int = `10`) | Provide `package_id` or `search` |
| `dockerhub` | `repo` (str \| None), `search` (str \| None), `limit` (int = `10`) | Official repos need `library/` prefix (e.g., `"library/nginx"`) |
| `repology` | `project*` (str) | Cross-distro package versions (TLS may fail in some regions) |
| `wordpress_plugins` | `page` (int = `1`), `per_page` (int = `50`), `browse` (str = `"popular"`) | `browse`: `popular`, `new`, `updated`, `top-rated` |
| `huggingface_hub` | `kind` (str = `"models"`), `search` (str = `""`), `sort` (str = `""`), `limit` (int = `20`) | `kind`: `models`, `datasets`, `spaces`; `sort` e.g. `"likes"` |

## Tech, Social & Content Feeds (11)

| Source | Parameters | Notes |
| :--- | :--- | :--- |
| `hn_algolia` | `query*` (str), `tags` (str = `"story"`), `hits_per_page` (int = `30`), `page` (int = `0`) | `tags`: `story`, `show_hn`, `ask_hn`, `comment` |
| `hn_firebase` | `kind` (str = `"topstories"`), `item_id` (int \| None) | `kind`: `topstories`, `newstories`, `beststories` |
| `reddit` | `subreddit` (str = `"all"`), `listing` (str = `"hot"`), `limit` (int = `25`), `fmt` (str = `"json"`) | `listing`: `hot`, `new`, `top`, `rising`; `fmt`: `json`, `rss` |
| `bluesky` | `q*` (str), `method` (str = `"actor_search"`), `limit` (int = `10`) | `method`: `actor_search`, `post_search` |
| `mastodon_trends` | `kind` (str = `"tags"`), `limit` (int = `20`) | `kind`: `tags`, `statuses`, `links` (max 40) |
| `v2ex` | `kind` (str = `"hot"`) | `kind`: `hot`, `latest` |
| `lobsters` | `category` (str = `"hottest"`), `limit` (int = `20`) | `category`: `hottest`, `newest`, `recent` |
| `discourse` | `base_url*` (str), `resource` (str = `"latest"`), `page` (int = `1`) | `base_url` requires `http(s)://`; `resource` e.g. `"latest"`, `"top"`, `"c/feedback"` |
| `youtube_rss` | `channel_id` (str \| None), `playlist_id` (str \| None), `limit` (int = `15`) | Provide `playlist_id` (priority) or `channel_id` (`UC...`) |
| `google_news` | `query*` (str), `hl` (str = `"en-US"`), `gl` (str = `"US"`), `ceid` (str = `"US:en"`), `limit` (int = `20`) | Supports `site:` operators |
| `rsshub` | `route*` (str), `instance` (str = `"https://rsshub.app"`), `limit` (int = `20`) | `route` must start with `/` |

## Search & Knowledge (8)

| Source | Parameters | Notes |
| :--- | :--- | :--- |
| `ddg_search` | `query*` (str), `max_results` (int = `10`), `region` (str = `"wt-wt"`), `kind` (str = `"text"`) | `kind`: `text`, `news`; uses `ddgs` browser fingerprinting |
| `searxng` | `query*` (str), `instance` (str = `"https://searx.be"`), `limit` (int = `10`), `categories` (str = `"general"`) | JSON with HTML fallback |
| `baidu` | `query*` (str), `limit` (int = `10`) | May trigger CAPTCHA on anonymous IPs |
| `yahoo` | `query*` (str), `limit` (int = `10`) | Regex SERP parser |
| `mojeek` | `query*` (str), `limit` (int = `10`) | May return empty shell without browser session |
| `wikipedia` | `query` (str = `""`), `language` (str = `"en"`), `limit` (int = `10`), `title` (str \| None) | Provide `title` (page summary) or `query` (search) |
| `wikidata` | `sparql*` (str) | Full SPARQL `SELECT`/`ASK` query |
| `gdelt` | `query*` (str), `timespan` (str = `"1w"`), `limit` (int = `30`), `mode` (str = `"artlist"`) | `mode`: `artlist`, `timelinevol`; strict 1 req/5s rate limit |

## Web Fetching & Proxies (4)

| Source | Parameters | Notes |
| :--- | :--- | :--- |
| `jina_reader` | `url*` (str) | Headless JS rendering to Markdown; requires `http(s)://` |
| `allorigins` | `url*` (str) | Raw content proxy (no JS); requires `http(s)://` |
| `codetabs` | `url*` (str) | Raw content proxy (no JS); requires `http(s)://` |
| `corsproxy` | `url*` (str) | Raw content proxy (no JS); requires `http(s)://` |

## Infrastructure & Threat Intel (12)

| Source | Parameters | Notes |
| :--- | :--- | :--- |
| `crt_sh` | `domain*` (str) | Slow (90s timeout, 1 req/20s); returns `subdomains` |
| `certspotter` | `domain*` (str) | Fast CT log alternative to `crt_sh` |
| `rapiddns` | `domain*` (str) | Returns `subdomains` and `ip_map` |
| `subdomain_center` | `domain*` (str) | Fast JSON subdomain list |
| `otx_passive_dns` | `domain*` (str) | AlienVault OTX historical DNS hostnames |
| `hackertarget` | `domain*` (str) | Returns `ip_map`; ~50/day free quota |
| `shodan_internetdb` | `ip*` (str) | Requires valid IPv4/IPv6 string (not domain) |
| `rdap_domain` | `domain*` (str), `tld_api` (str \| None) | Defaults to Verisign for `.com`/`.net`; pass `tld_api` for others |
| `wayback_cdx` | `domain*` (str), `limit` (int = `100`) | Archived URLs with ISO timestamps |
| `common_crawl` | `url*` (str), `snapshot` (str = `"CC-MAIN-2024-33"`), `limit` (int = `10`) | Supports wildcard e.g. `"https://example.com*"` |
| `urlscan` | `domain*` (str), `limit` (int = `20`) | Public scan history (URL/IP/ASN) |
| `hudsonrock` | `domain*` (str) | Infostealer credential exposure summary |

## Corporate, VC & Jobs (11)

| Source | Parameters | Notes |
| :--- | :--- | :--- |
| `sec_edgar` | `cik` (str \| None), `query` (str \| None), `forms` (str \| None) | 10-digit `cik` or full-text `query`; set `sec_user_agent` on client |
| `sec_form_d` | `query*` (str), `date_range` (str \| None), `limit` (int = `30`) | Private Reg D filings (`forms=D`); `date_range` e.g. `"10d"`, `"1y"` |
| `yc_companies` | `kind` (str = `"meta"`), `slug` (str = `""`) | `kind`: `meta`, `all`, `top`, `hiring`, `nonprofit`, `batch`, `industry`, `tag`, `changes` |
| `signal_nfx` | `list_slug` (str = `"fin-tech"`) | Investor list slug (e.g., `"fin-tech"`, `"ai-ml"`, `"b2b"`) |
| `greenhouse_jobs` | `company*` (str) | Company Greenhouse board slug (e.g., `"anthropic"`) |
| `lever_jobs` | `company*` (str) | Company Lever board slug (e.g., `"palantir"`) |
| `fr_sirene` | `query*` (str), `page` (int = `1`), `limit` (int = `10`) | French enterprise registry (max `limit` 20) |
| `fr_bodacc` | `query*` (str), `limit` (int = `20`), `start` (int = `0`) | French commercial legal notices |
| `no_brreg` | `orgnr` (str \| None), `name` (str \| None) | Norwegian registry (`orgnr` = 9-digit string) |
| `jp_houjin_bangou` | `name` (str \| None), `number` (str \| None) | Japanese corporate registry (`number` = 13-digit string) |
| `fdic_banks` | `name` (str \| None), `filters` (str \| None), `fields` (str = `"NAME,CERT,CITY,STALP,ASSET,ACTIVE"`), `limit` (int = `20`) | US bank institutions |

## Academic & Macro Stats (8)

| Source | Parameters | Notes |
| :--- | :--- | :--- |
| `crossref` | `query*` (str), `rows` (int = `20`), `mailto` (str = `""`) | Pass `mailto` for polite pool |
| `openalex` | `search*` (str), `entity` (str = `"works"`), `limit` (int = `20`), `mailto` (str = `""`) | `entity`: `works`, `authors`, `sources`, `institutions`, `topics` |
| `arxiv` | `search_query*` (str), `max_results` (int = `20`), `sort` (str = `"relevance"`) | `sort`: `relevance`, `submittedDate`, `lastUpdatedDate` |
| `worldbank` | `indicator` (str = `"NY.GDP.MKTP.CD"`), `country` (str = `"all"`), `date` (str \| None), `limit` (int = `100`) | `date` e.g. `"2020:2025"`; `country` e.g. `"US;CN;NG"` |
| `eurostat` | `dataset*` (str), `filters` (dict[str, str] \| None), `limit` (int = `100`) | JSON-stat 2.0 output |
| `oecd` | `dataset*` (str), `filter` (str = `"all"`), `start` (str \| None), `end` (str \| None) | SDMX-JSON output |
| `imf` | `dataset` (str = `"IFS"`), `key` (str = `"A.US.NGDP"`), `start` (str \| None), `end` (str \| None) | SDMX CompactData JSON |
| `cn_stats` | `zb_code` (str = `"A0201"`), `dbcode` (str = `"hgnd"`) | `dbcode`: `hgnd`, `hgyd`, `hgjd` (often 403 due to anti-bot) |
