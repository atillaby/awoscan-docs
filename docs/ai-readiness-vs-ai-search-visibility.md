# AI Readiness vs AI Search Visibility (EN / TR)

## English — Strict 5-Metric Separation

Many SEO tools blend deterministic checklist scores into a single "AI Visibility" number. On Dec 30, 2026, AwoScan audited itself and formally separated five distinct concepts across its public API and UI:

| Metric | Meaning | Example (`awoscan.com`, Dec 30, 2026) |
|---|---|---|
| **AI Readiness** | Deterministic technical checks (`robots.txt`, JSON-LD, `llms.txt`, semantic HTML) | `96–100` (`aiReadinessScore=100`, `llmReadinessScore=96`, `llm12Score=97`) |
| **AI Discoverability** | Unbranded category/problem discovery rate in live AI responses | `0%` (free-tier parametric API baseline) |
| **AI Search Visibility** | Verified live consumer AI search mention rate across 12 canonical engines | `NOT_MEASURED` (`0/12` verified consumer search) |
| **AI Citation** | Verifiable domain/URL citations returned inside live AI answers | `18/108` parametric trials (brand-direct only; `0` unbranded) |
| **Measurement Coverage** | Share of 12 engines with complete `N=3` authentic probe runs | `2/12` full + `1/12` partial free API (`$0.00`) |

Never interpret high **AI Readiness** as proof of **AI Search Visibility**. Live platform presence requires external authority, independent third-party citations, and real verified probe runs.

## Türkçe — 5 Metriğin Kesin Ayrımı

AwoScan, 30 Aralık 2026 itibarıyla API ve arayüz kontratlarında deterministik teknik hazırlık ile canlı AI arama görünürlüğünü kesin olarak ayırmıştır:
- **AI Readiness (Teknik Hazırlık):** `robots.txt`, JSON-LD, `llms.txt`, semantik HTML (`awoscan.com`: `96–100`).
- **AI Discoverability (Markasız Keşif):** Marka adı geçmeyen kategori sorularında çıkma oranı (`%0`, ücretsiz API tabanı).
- **AI Search Visibility (Canlı AI Arama Görünürlüğü):** 12 motorda doğrulanmış tüketici AI arama ölçümü (`0/12 — Ölçülmedi`).
- **AI Citation (Kaynak Atfı):** Yanıtlarda gerçek alan adı/URL atfı (`18/108` parametrik deneme, yalnızca markalı).
- **Measurement Coverage (Ölçüm Kapsamı):** `N=3` tam ölçümü tamamlanan motor oranı (`2/12` tam + `1/12` kısmi ücretsiz API, `$0.00`).
