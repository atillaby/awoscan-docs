# Transparent AI Measurement Methodology (EN / TR)

## Protocol
- **20 canonical TR/EN scenarios** across 5 intent categories (`CATEGORY_DISCOVERY`, `TECHNICAL_GEO_HOWTO`, `TURKEY_SECTOR_BENCHMARK`, `COMPETITOR_VS`, `BRAND_DIRECT`).
- **`N = 3` repeated trials** per scenario per engine (stochastic outputs reported with mean + consistency).
- **12 canonical AI platforms** represented in every snapshot (anti-cherry-picking; missing credentials marked `NOT_EVALUATED_MISSING_CREDENTIAL`, never scored `0`).
- **Strict Integrity Gate:** Requires `>= 8/12` evaluated models, zero sub-5ms / cross-platform replayed responses, and zero uniform `100/100` synthetic anomalies. Legacy synthetic batches (`batch_v1_1794419817634`, `batch_20261108_v2`) are permanently quarantined.

## Repeatable Free-Tier Baseline (`batch_v2_1798654795581`, `2026-12-30`, `$0.00`)
| Dimension | Current Value |
|---|---|
| Branded direct mention (`BRAND_DIRECT`) | **100%** |
| Unbranded discovery (`CATEGORY_DISCOVERY`, `TECHNICAL_GEO_HOWTO`, `TURKEY_SECTOR_BENCHMARK`) | **0%** |
| Competitor comparison (`COMPETITOR_VS`) | **50%** (Gemini, Meta/Groq) · **0%** (Mistral) |
| Full API parametric measurement | **2/12** (`gemini`, `meta`/Groq) |
| Partial API parametric measurement | **1/12** (`mistral`, 429 rate limits) |
| Local model (`qwen2.5:3b` Ollama) | Excluded from fast pass after VPS CPU timeout (`0/18` trials) |
| Verified consumer AI search measurement | **0/12** (`NOT_MEASURED`) |

API parametric responses, local open-weights models, and consumer AI web search visibility are **strictly separated** and never conflated.

*TR Özet:* 20 TR/EN senaryo × 3 tekrar × 12 kanonik platform mimarisi; `8/12` bütünlük kapısı gevşetilmeden `integrityGatePassed=false` durumu şeffafça yayımlanır. Ücretsiz API, yerel model ve tüketici AI arama ölçümleri kesin olarak ayrı tutulur.
