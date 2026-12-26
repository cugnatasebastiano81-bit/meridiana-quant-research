# Meridiana Quant Research — Public Quantitative Research Log

> 🇮🇹 **[Versione Italiana](README.md)** | 🇬🇧 **English**

> **Integrated three-pillar platform for fundamental-macroeconomic intelligence, scientific validation under real transaction costs, and systematic allocation powered by Machine Learning, unsupervised regime detection, and Deep Learning.**

This repository publishes exclusively **methodological reports, aggregate out-of-sample evidence, and weekly *paper shadow* updates**. To protect intellectual property, **all source code, proprietary formulas, feature sets, hyperparameters, and pre-execution trading signals remain strictly private**.

---

## Integrated Three-Pillar Architecture

| Layer | Role in the Platform |
|---|---|
| **Pillar I — Fundamental, Sector & Macro Intelligence (*Point-in-Time*)** | Automated daily pipeline with blocking data-integrity gates and immutable dated snapshots. Horizon-separated multi-factor scoring (medium/long-term fundamentals vs. short-term swing), balance-sheet/valuation quality filters, corporate-event safeguards (upcoming earnings), and 5-pillar macroeconomic tracking (growth, labor, inflation, yield curve/real rates, USD/commodities) aligned with official publication lags. |
| **Pillar II — Scientific Governance, Shadow Challengers & Real Cost Modeling** | Pre-signed experimental *gates* before every test and strict prohibition of retroactive modifications. Multi-style shadow challengers (value/quality, momentum, ETF rotation, macro-regime rotation) tracked strictly out-of-sample and accounted across **three always-separate cost views** (Gross, Net Spread/Slippage, Net Real Commissions with explicit FX conversion). |
| **Pillar III — Quantitative ML Engine, Unsupervised Regimes & Deep Learning** | Strictly causal features verified by automated anti-leakage sentinel tests, expanding *walk-forward* validation with *purge + embargo* gaps, and a sealed two-year final test. Promotion is allowed only for models beating both passive benchmarks and simple/regularized linear baselines net of real transaction costs. |
| **Output — Weekly *Paper Shadow* Log** | *Append-only* forward tracking on genuinely unseen future data, with aggregate public reporting and automated IP-leak auditing. |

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

## Extended Validation: 2008 Crisis, Anti-Overfitting Audit & Governance Discipline

To rule out the hypothesis that `2024–2026` results depended on a single favorable market cycle, the frozen configurations underwent **three independent audits** (full details in [Research Note #002](RESEARCH_NOTE_002_EXTENDED_VALIDATION_2008_AUDIT_RL_EN.md)):

| Independent Verification | Key Evidence | Governance Outcome |
|---|---|---|
| **2008 Historical Stress Test (`2007–2015`, zero retuning)** | During the Lehman collapse (`-55.2%` equity benchmark, `-31.3%` `60/40`), the frozen Hybrid Portfolio limited losses to **`-7.4%`** (`Max DD 20.1%`) and closed the 9-year window at **`+119.5%`** vs. `+55.2%` benchmark. | **Historical validation passed** |
| **Statistical Audit (`6y DSR` & `CSCV PBO`) + Multi-Asset Challenger (`28` instruments)** | `DSR` adjusted for `34` real trials: **`93.9%`** (Primary Champion) and **`92.6%`** (Multi-Asset Challenger, `PBO 30.1%` — low overfitting, stronger `2022` rate-shock defense). | **Parallel `2027+` tracking** |
| **Level 3 — GPU *Reinforcement Learning* Overlay (`N=40`)** | Cut two-year sealed tail risk (`Max DD 4.27%`, Sharpe `+1.49`), yet remained below the multi-year OOF Sharpe hurdle (`5/7` gates). | **Not promoted** *(gate discipline)* |

![2008 Financial Crisis and 2011 Historical Stress Test](charts/03_historical_crisis_2008_stress_test.png)

![Statistical Anti-Overfitting Audit and Level 3 Governance](charts/04_statistical_audit_dsr_pbo_and_rl_discipline.png)

---

## Documents & Weekly Log

- **Full Research Note #001 (Architecture & Two-Year Test):** [RESEARCH_NOTE_001_QUANTITATIVE_PLATFORM_EN.md](RESEARCH_NOTE_001_QUANTITATIVE_PLATFORM_EN.md)
- **Full Research Note #002 (2008 Crisis, DSR/PBO Audit & Level 3 RL):** [RESEARCH_NOTE_002_EXTENDED_VALIDATION_2008_AUDIT_RL_EN.md](RESEARCH_NOTE_002_EXTENDED_VALIDATION_2008_AUDIT_RL_EN.md)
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
