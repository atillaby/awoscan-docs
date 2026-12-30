# AI Crawler Accessibility Research — Empirical Findings (Dec 2026, EN / TR)

## English

Based on live AwoScan audits of **9,489 active, visible, scored corporate domains** (snapshot queried `2026-12-30`):

| Signal | Mean Score across 9,489 Domains | Practical Takeaway |
|---|---:|---|
| `robots.txt` readiness | **70.4 / 100** | Nearly 30% gap from missing sitemap directives or unintended bot restrictions |
| `sitemap.xml` readiness | **70.8 / 100** | Truncated, stale, or unreachable sitemaps limit discovery |
| `schema.org` JSON-LD | **80.5 / 100** | Strong adoption baseline, though entity disambiguation remains uneven |
| Technical AI Readiness | **77.2 / 100** | Significantly higher than classical technical SEO (`32.0 / 100`) |

### Critical Crawlers Audited
`Googlebot`, `bingbot`, `OAI-SearchBot`, `ChatGPT-User`, `Claude-SearchBot`, and `PerplexityBot` — plus `/llms.txt` and `/llms-full.txt` machine-readable manifests.

## Türkçe

**9.489 aktif ve görünür kurumsal alan adı** üzerinde 30 Aralık 2026 canlı AwoScan verilerinden elde edilen bulgular:
- `robots.txt` ortalaması: **70,4 / 100**
- `sitemap.xml` ortalaması: **70,8 / 100**
- `schema.org` JSON-LD ortalaması: **80,5 / 100**
- Teknik AI Hazırlık ortalaması: **77,2 / 100** (klasik teknik SEO ortalaması **32,0 / 100**!)

Denetlenen kritik botlar: `Googlebot`, `bingbot`, `OAI-SearchBot`, `ChatGPT-User`, `Claude-SearchBot`, `PerplexityBot` ve `/llms.txt` / `/llms-full.txt` manifestleri.
