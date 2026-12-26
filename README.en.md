# Meridiana Quant Research — Public Quantitative Research Log

> 🇮🇹 **[Versione Italiana](README.md)** | 🇬🇧 **English**

> **Integrated three-pillar platform for fundamental-macroeconomic intelligence, scientific validation under real transaction costs, and systematic allocation powered by Machine Learning, unsupervised regime detection, and Deep Learning.**

This repository publishes exclusively **methodological reports, aggregate out-of-sample evidence, and weekly *paper shadow* updates**. To protect intellectual property, **all source code, proprietary formulas, feature sets, hyperparameters, and pre-execution trading signals remain strictly private**.

---

## Integrated Three-Pillar Architecture

```mermaid
flowchart LR
    P1["Pillar I: Fundamental, Sector &\nPoint-in-Time Macro Intelligence"] --> P2["Pillar II: Gate Governance,\nChallenger Systems & 3 Cost Views"]
    P1 --> P3["Pillar III: ML Engine, Unsupervised\nRegimes & GPU Deep Learning"]
    P2 --> P3
    P3 --> PS["Weekly Paper Shadow Log\n(Forward Validation on Unseen Data)"]
```

- **Pillar I — Fundamental, Sector & Macroeconomic Intelligence (*Point-in-Time*):** automated daily pipeline with blocking data-integrity gates, immutable dated snapshot archiving, horizon-separated multi-factor scoring (medium/long-term fundamentals vs. short-term swing), balance-sheet/valuation quality filters, corporate-event safeguards (upcoming earnings), and 5-pillar macroeconomic tracking (growth, labor, inflation, yield curve/real rates, USD/commodities) aligned with official publication lags.
- **Pillar II — Scientific Governance, Shadow Challenger Lab & Real Cost Modeling:** pre-signed experimental *gates* before every test, strict prohibition of retroactive modifications, multi-style shadow challengers (value/quality, momentum, ETF rotation, macro-regime rotation) tracked strictly out-of-sample, and accounting across **three always-separate cost views** (Gross, Net Spread/Slippage, Net Real Commissions with explicit FX conversion).
- **Pillar III — Quantitative ML Engine, Unsupervised Regimes & Deep Learning:** strictly causal features verified by automated anti-leakage sentinel tests, expanding *walk-forward* validation with *purge + embargo* gaps and a sealed two-year final test, promoting only models that beat both passive benchmarks and simple/regularized linear baselines net of real transaction costs.

---

## Core Validated Evidence (Sealed Two-Year Out-of-Sample Test)

Simulated `$10,000` paper account (concentrated Long-Only allocation across a highly liquid universe of US sector, index, and defensive total-return ETFs, monthly rebalancing executed at next-day open, **zero survivorship bias**, sealed two-year test window `2024-12 → 2026-12`):

| Strategy / Model | View 1: Gross | View 2: Net Spread/Slippage | View 3: Net Real Commissions* | Sharpe (Net Friction) | Max Drawdown | Status |
|---|---:|---:|---:|---:|---:|---|
| US Equity Benchmark (Passive) | `+28.09%` | `+28.09%` | `+28.09%` | `+0.79` | `18.76%` | Benchmark |
| Systematic Momentum Baseline | `+42.62%` | `+41.01%` | `+41.35%` | `+1.19` | `13.19%` | Official Baseline |
| Regularized Linear Model (Base) | `+44.90%` | `+40.64%` | `+43.63%` | `+1.17` | `13.57%` | High alpha, elevated turnover |
| Gradient Boosting Models (Ensemble) | `+23.74%` | `+19.92%` | `+22.45%` | `+0.60` | `17.33%` | Not promoted |
| Hybrid Deep Learning Neural Net (GPU) | `+38.58%` | `+34.22%` | `+37.30%` | `+0.91` | `18.06%` | Not promoted (Long-Only)** |
| **Hybrid Portfolio (Momentum + Linear + Turnover Control + Regime Shield)** | **`+46.59%`** | **`+46.15%`** | **`+45.31%`** | **`+1.32`** | **`13.01%`** | **Candidate Champion in Forward Trial** |

*\*View 3 modeled on a European retail zero-ticket profile above minimum order threshold with a fixed monthly subscription fee explicitly converted at the official EUR/USD exchange rate.*  
*\*\*In the secondary market-neutral Long/Short lab view, the hybrid Deep Learning architecture instead ranked first for downside stability (`Max Drawdown 8.09%`).*

![Out-of-Sample Performance and Three Cost Views](charts/01_sealed_test_performance_and_cost_views.png)

![Drawdown Control via Unsupervised Regime Detection](charts/02_unsupervised_regime_drawdown_control_oof.png)

---

## Documents & Weekly Log

- **Full Research Note #001:** [RESEARCH_NOTE_001_QUANTITATIVE_PLATFORM_EN.md](RESEARCH_NOTE_001_QUANTITATIVE_PLATFORM_EN.md)
- **Intellectual Property Notice:** [NOTICE.en.md](NOTICE.en.md)
- **Weekly Update Template:** [WEEKLY_UPDATE_TEMPLATE.en.md](WEEKLY_UPDATE_TEMPLATE.en.md)
- **Published Updates:**
  - [Week 2026-W52 — Paper Shadow Log Launch & Phase 4B Milestone](updates/2026-W52.en.md)

---

## Legal Disclaimer & Risk Notice

All information, analyses, charts, and simulations published in this repository are provided **solely for scientific research, methodological documentation, and experimental transparency**.  
- All reported economic metrics originate from **strictly controlled historical backtests and/or virtual paper-account simulations**, with zero real capital deployed.  
- Past or simulated performance **is in no way a guarantee or reliable indicator of future results**.  
- Nothing in this repository constitutes investment advice, portfolio management, or a solicitation to buy or sell financial instruments (pursuant to MiFID II / CONSOB regulations).
