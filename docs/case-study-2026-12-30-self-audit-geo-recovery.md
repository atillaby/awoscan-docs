# AwoScan Self-Improvement Case Study — Evidence-First SEO, GEO & Reliability Recovery (`2026-12-30`)

> **Transparency Principle:** Every metric in this case study is reproducible directly from live HTTP responses, SHA-256-backed PostgreSQL records, and committed CI/audit logs. Where measurements failed, timed out, or revealed weaknesses, we publish them honestly rather than smoothing or hiding results.

---

## 1. Executive Summary

On December 30, 2026, AwoScan audited **itself** (`awoscan.com`) using the exact same rules, scoring formulas, and verification gates applied to external B2B domains. Rather than inflating scores, we fixed root causes across technical SEO, semantic HTML, self-audit reliability, and GEO measurement integrity:

| Metric | Before | After | Evidence / Root Cause |
|---|---:|---:|---|
| **`awoscan.com` Technical `seoScore`** | `75` (`2026-12-17`) | **`80`** (`2026-12-30`, **`+5`**) | Fresh single-domain rescan (`analyze_awoscan.com_full_1798652874147`, `$0.00` paid API) |
| **`awoscan.com` `awoScore`** | `93` | **`93`** | Preserved unchanged; no threshold edits |
| **Schema / Indexability / A11y / Mobile UX** | Legacy snapshot | **`100 / 100 / 100 / 100`** | Live JSON-LD (`Organization`, `WebSite`, `SoftwareApplication`, `BreadcrumbList`, `WebPage`) |
| **Sampled `/report/*` Semantic HTML** | Unverified H1/`<main>` | **`5/5 PASS`** (`H1=1`, `<main>`, `hreflang=3`, valid JSON-LD `WebPage`) | External HTTPS check across 19,186 report pages |
| **Self-Audit Cron Execution** | **`124.9s` (`HTTP 504` > Nginx `120s`)** | **`HTTP 202` (`412ms`) + `COMPLETED` (`76.9s`)** | Live `GREEN release-v64-4f1dfe7c2`: `jobId=self_audit_cmyaion0w0000t40pewnltto8`, `deduplicated=true`, `isStale=false` |
| **Security Dependency Remediation** | `14` open Dependabot alerts (`4H / 9M / 1L`) | **`12` open alerts (`4H / 8M / 0L`)** | PR `#568` (`2839fc39a`) fixed `#142` low (`@grpc/grpc-js`) & `#130` med (`semver@6`); remaining 12 disclosed openly |
| **Real Free-Tier GEO Baseline (`$0.00`)** | Legacy synthetic batch (`100/100`, `1ms`, quarantined) | **`108` authentic trials** (`llmVisibilityScore=31`, `overall=86`) | `batch_v2_1798654795581`: `0%` unbranded discovery, `50%` competitor-vs, `100%` brand-direct |
| **Transparency Gate (`v2.0.0`)** | Legacy `v1.0.0` quarantined | **`integrityGatePassed=false`** (`2/12 < 8/12`) | Strictly enforced; never weakened to pass |

---

## 2. Finding & Fixing Synthetic Data in Our Own History

While auditing `awoscan.com`'s GEO transparency snapshot (`v1.0.0`, `2026-11-11`, `batch_v1_1794419817634`), forensic inspection confirmed:
- Every completed engine recorded `latencyMs = 1` and a byte-identical Turkish response excerpt across 9 platforms.
- All completed engines reported uniform `avg_mention = 1.000` and `avg_score = 100.0`.
- **Action taken:** Quarantined `batch_v1_1794419817634` and `batch_20261108_v2` in `KNOWN_QUARANTINED_TRANSPARENCY_BATCH_IDS`, added read-time fail-closed validation (`isTransparencySnapshotSuspicious()`), and re-ran a strictly neutral 20-scenario TR/EN probe (`batch_v2_1798654795581`, `$0.00` spend).

### Honest Parametric API Baseline (`batch_v2_1798654795581`, `2026-12-30`)

| Platform | Model | Mode | Authentic Trials | Mentions | `citedDomain` | Unbranded Discovery | Brand Direct |
|---|---|---|---:|---:|---:|---:|---:|
| `gemini` | `gemini-3.5-flash-lite` | `NATIVE_API_PARAMETRIC` | `44` | `11` | `5` | **`0%`** | `100%` |
| `meta` | `openai/gpt-oss-20b` (Groq) | `NATIVE_API_PARAMETRIC` | `40` | `18` | `12` | **`0%`** | `100%` |
| `mistral` | `ministral-8b-latest` | `NATIVE_API_PARAMETRIC` | `24` | `4` | `1` | **`0%`** | `100%` |

*Key insight:* AwoScan is recognized when queried **directly by brand name**, and appears in `50%` of named competitor comparisons on Gemini/Meta — yet scores **`0%` in unbranded category discovery**, `TECHNICAL_GEO_HOWTO`, and `TURKEY_SECTOR_BENCHMARK`. Note that these are **parametric API responses**, strictly distinct from consumer AI web search visibility.

---

## 3. Turning a `504` Self-Audit Into a Real Defect Detector

1. **Root cause:** Sequential inspection of 24+ routes took `124.9s` (`cmy9fjx5p0o6qmu0oedc3inmc`), exceeding Nginx's `120s` timeout.
2. **Fixes:** Bounded parallel inspection (`ROUTE_CONCURRENCY=6`), per-route `12s` timeout + 1 retry, semantic assertions (`H1`, `<main>`, `metaDescriptionLength`), and separate `Last Successful` vs `Latest Failed` rendering on `/[locale]/transparency` — followed by durable BullMQ asynchronous execution returning `HTTP 202` + `jobId` with idempotency, stale-job recovery, and failure alerts.
3. **Result:** The stricter self-audit immediately dropped `awoscan.com`'s own `technicalSeoScore` from `100` to **`98`** by catching a real `LOW` finding (`SELF_META_DESCRIPTION_TOO_LONG` >165 chars on `/en/technology` and `/report/experix.com.tr`). It also exposed a real `10.5 MB` `unstable_cache` miss causing `4.5–6.4s` latency on `/tr/league` and `/en/league`.

---

## 4. What Anyone Can Reproduce Right Now

1. `GET https://awoscan.com/api/health` — verify live release version & worker alignment (`versionDrift.aligned: true`).
2. `GET https://awoscan.com/tr/transparency` & `https://awoscan.com/en/transparency` — inspect last successful self-audit, open findings, and disclosed `0/12` / `NOT_MEASURED` consumer AI search status.
3. `GET https://awoscan.com/llms.txt`, `/llms-full.txt`, `/openapi.json`, `/.well-known/ai-plugin.json` — inspect SSOT machine-readable documentation (`480` rules, `173+5=178` sectors, `175/162` regulatory matrix).
4. `GET https://awoscan.com/tr/report/awoscan.com` & `https://awoscan.com/en/report/awoscan.com` — inspect live semantic HTML and JSON-LD `WebPage` output.
5. `https://github.com/awoscan` — inspect public organization profile and `AwoSuite` repository.
