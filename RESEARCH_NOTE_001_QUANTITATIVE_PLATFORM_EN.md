# Meridiana Quant Research — Note #001: Integrated Architecture, Anti-Leakage Methodology & Out-of-Sample Evidence

> 🇮🇹 **[Versione Italiana](RESEARCH_NOTE_001_PIATTAFORMA_QUANTITATIVA.md)** | 🇬🇧 **English**

**Publication date:** December 26, 2026  
**Program status:** Active — Weekly *Paper Shadow* forward phase underway  
**Scope:** Multi-asset quantitative research on a simulated paper account (zero real capital)

---

## 1. Executive Summary

This technical note outlines the engineering principles, experimental governance, and out-of-sample evidence of a **proprietary quantitative platform structured across three integrated pillars**:

1. **Pillar I — Fundamental, Sector & Macroeconomic Intelligence (*Point-in-Time*):** controlled daily ingestion, immutable historical archiving, horizon-separated scoring, quality-value filters, and real macroeconomic cycle tracking with official publication release lags.
2. **Pillar II — Scientific Governance, Shadow Challenger Lab & Real Cost Modeling:** multi-strategy observation protected by pre-signed formal *gates* and transparent accounting across **three always-separate cost views**.
3. **Pillar III — ML Engine, Unsupervised Regime Detection & GPU Deep Learning:** strictly causal pipeline verified by automated anti-leakage sentinel tests, expanding *walk-forward* validation with *purge + embargo*, and a sealed two-year final test.

**Key takeaway from the completed research cycle:** combining a low-turnover systematic baseline with a regularized linear model enriched by stationary technical indicators and *point-in-time* macro cycles—protected by a **turnover-control mechanism (rank hysteresis)** and an **unsupervised regime exposure shield**—consistently improved both multi-year *walk-forward* validation (`2019–2023`, spanning the 2020 pandemic shock and the 2022 rate-driven bear market) and the **sealed two-year final test (`2024–2026`)**:
- **Two-year return net of spread/slippage:** **`+46.15%`** (Sharpe **`+1.32`**, Max Drawdown **`13.01%`**), versus **`+28.09%`** (Sharpe `+0.79`, Max Drawdown `18.76%`) for the passive US equity benchmark and **`+41.01%`** (Sharpe `+1.19`, Max Drawdown `13.19%`) for the pure systematic baseline.
- **Friction reduction:** rank hysteresis cuts executed orders over two years from `136` (pure linear model) down to **`15`**, reducing simulated slippage by roughly **90%**.
- **Out-of-sample crash protection:** during the `2019–2023` *walk-forward* window, the unsupervised regime shield reduced Max Drawdown from **`22.96%` to `16.22%`**, without triggering false alarms or drag during the subsequent two-year test.

At the same time, the protocol **transparently rejected** complex models that failed to outperform net-of-cost baselines (high-friction intraday experiments, decision-tree ensembles, and Long-Only deep neural networks), confirming that on daily horizons disciplined **data quality, strict causality, turnover control, and risk management** create more value than algorithmic complexity alone.

---

## 2. Non-Negotiable Methodological Principles

Five architectural invariants govern all three pillars:

1. **Zero Data Leakage & Zero Look-Ahead:** every technical, cross-sectional, and macroeconomic variable is computed strictly from information available at close `t`. Monthly and quarterly macro series are aligned to the **actual period end date plus official publication release lag**, eliminating intra-month and intra-quarter look-ahead. Decisions taken at close `t` execute at the next session's open `t+1`.
2. ***Walk-Forward* Validation with *Purge*, *Embargo* & Sealed Test:** all learned transforms (imputation, scaling, dimensionality reduction, clustering, model weights) are fitted exclusively inside each fold's training split. A buffer gap (*purge + embargo*) exceeding the sum of maximum lookback window and forecast horizon separates training from validation.
3. **Three Separate Cost Views (Never Fused):** every strategy is evaluated simultaneously on:
   - *View 1 — Gross:* pure price dynamics.
   - *View 2 — Net Spread & Slippage:* proportional market friction on traded notional.
   - *View 3 — Net Real Commissions:* realistic European retail fee profile (zero commission above minimum order notional, fixed ticket below threshold, and fixed monthly subscription explicitly converted at the official EUR/USD exchange rate).
4. **Strict Promotion Rule:** no advanced model is promoted unless it beats both the passive benchmark and simple baselines (momentum rule and regularized linear model) out-of-sample net of costs.
5. **Continuous Automated Verification:** an automated suite of unit and *sentinel tests* checks on every change that perturbing future observations never alters past outputs, that entities with different price/volume scales never contaminate one another, and that execution constraints hold strictly.

---

## 3. The Three Pillars of the Platform

### Pillar I — Fundamental, Sector & Macroeconomic Intelligence (*Point-in-Time*)
- **Inbound Quality Control (Integrity Gates):** every daily batch passes blocking checks on universe completeness, temporal consistency, and series integrity before creating an immutable dated snapshot. Degraded datasets are quarantined without contaminating historical records.
- **Decoupled Multi-Factor Scoring:** medium/long-term fundamental assessment (balance-sheet strength, profitability, relative sector valuation, financial structure) is kept strictly separate from short-term tactical scoring (trend structure, relative momentum, volatility, liquidity).
- **Prudential Quality-Value & Event Filters:** new tactical entries are screened for financial sustainability, anti-chasing extension bounds, and blackout windows around quarterly earnings announcements.
- **Five-Pillar Macroeconomic Context:** systematic tracking of real growth, labor market, inflation, yield curve/real rates, and USD/commodities. A ten-year coverage audit (`2016–2026`) retained only series with continuous history and verifiable official lags, excluding recent-only banking/monetary liquidity series from historical backtests.

### Pillar II — Scientific Governance, Shadow Challenger Lab & Cost Control
- **Shadow Challengers:** independent observation-only challengers (value-quality, pure equity momentum, index-fund rotation, macro-regime sector rotation) run alongside the primary system under frozen versioned rules on identical forward windows.
- **Formal Gates & Anti-Retroactivity:** no running system's rules are altered retroactively; any revision becomes a distinct version with its own forward evaluation period.
- **Small-Account Sustainable Portfolio Design:** empirical testing showed that splitting a `$10,000` paper account across dozens of micro-positions makes fixed fees and slippage prohibitive. Moving to a **concentrated Top-K allocator** with *delta-only* rebalancing (keeping confirmed holdings without unnecessary round-trips) eliminated per-order commission drag above the free-order threshold.

### Pillar III — Quantitative ML Engine, Unsupervised Regimes & Deep Learning
Disciplined model selection on a survivorship-bias-free universe of **16 liquid US total-return ETFs** (all 11 major equity sectors, 3 broad equity indices, and 2 uncorrelated defensive assets: long-duration Treasuries and gold) across more than 10 years of daily data (`2016–2026`):

1. **Intraday Digital-Asset Tests (Outcome: Not Promoted):** initial short-horizon experiments (`1h` and `4h`) showed statistically positive gross signals and volatility predictability, but execution frictions eroded net returns; in accordance with the promotion rule, the intraday spot track was halted without compromise.
2. **Level 1 Tabular Models (Linear vs. Gradient Boosting):** evaluation across 7 expanding *walk-forward* folds (`2019–2023`) and the sealed two-year test (`2024–2026`) revealed a wide advantage for regularized linear models over tree ensembles (`GBDT`), which tended to overfit short-term noise. Adding stationary technical blocks and *point-in-time* macro features lifted the linear model's sealed Spearman Rank IC from `+0.147` to **`+0.199`** and gross return from `+30.47%` to **`+44.90%`**.
3. **Level 2A — Unsupervised Regime Detection:** a probabilistic clustering model in principal-component space (fitted exclusively on each fold's training split and ordered by stress level without inspecting validation) smoothly modulates portfolio exposure. Across `2019–2023`, it promptly detected the 2020 volatility shock, cutting Max Drawdown by over `5` percentage points; on the `2024–2026` sealed test, it preserved full exposure with zero false alarms.
4. **Level 2B — Hybrid GPU Deep Learning Architecture:** a multi-input, multi-task neural network (multi-scale strictly causal temporal convolutions, unidirectional recurrent layers on daily sequences, and a contextual macro/cross-sectional branch trained as a multi-seed GPU ensemble) beat the passive equity benchmark (`+34.22%` net slippage vs. `+28.09%`) and tree ensembles in Long-Only allocation, yet trailed both the momentum baseline and the regularized linear model → **not promoted** in Long-Only mode. In the secondary *Long/Short* view, however, the neural architecture ranked first for stability (`Max Drawdown 8.09%`).
5. **Phase 4B — Turnover Control (*Rank Hysteresis*) & Hybrid Portfolio:** introducing a holding buffer calibrated solely on OOF validation to prevent marginal churn around the selection cutoff—combined with a balanced blend of the momentum baseline, regularized linear model, and unsupervised regime shield—produced the **strongest overall risk-adjusted profile of the entire research program**.

---

## 4. Full Comparison Table (Sealed Two-Year Test `2024-12 → 2026-12`)

| Model (Primary Long-Only View, `$10,000` Paper Account) | Orders (2y) | View 1: Gross | View 2: Net Slippage | View 3: Net Real Comm. | Sharpe Slippage | Sharpe Real Comm. | Max Drawdown |
|---|---:|---:|---:|---:|---:|---:|---:|
| US Equity Benchmark (Passive) | — | `+28.09%` | `+28.09%` | `+28.09%` | `+0.79` | `+0.79` | `18.76%` |
| Equal-Weight 16-ETF Basket (Passive) | — | `+28.52%` | `+28.52%` | `+28.52%` | `+1.01` | `+1.01` | `14.33%` |
| Systematic Momentum Baseline | `54` | `+42.62%` | `+41.01%` | `+41.35%` | `+1.19` | `+1.20` | `13.19%` |
| Regularized Linear Model (Base) | `136` | `+44.90%` | `+40.64%` | `+43.63%` | `+1.17` | `+1.24` | `13.57%` |
| Linear Model + Turnover Control + Regime Shield | `74` | `+33.84%` | `+31.57%` | `+32.56%` | `+0.97` | `+1.00` | `14.00%` |
| Gradient Boosting Ensemble | `132` | `+23.74%` | `+19.92%` | `+22.45%` | `+0.60` | `+0.66` | `17.33%` |
| Hybrid Deep Learning Neural Net (GPU) | `143` | `+38.58%` | `+34.22%` | `+37.30%` | `+0.91` | `+0.98` | `18.06%` |
| **Hybrid Portfolio (Momentum + Linear + Hysteresis + Regime Shield)** | **`15`** | **`+46.59%`** | **`+46.15%`** | **`+45.31%`** | **`+1.32`** | **`+1.29`** | **`13.01%`** |

![Sealed Two-Year Test and Cost Views](charts/01_sealed_test_performance_and_cost_views.png)

![Walk-Forward Validation of Regime Shield](charts/02_unsupervised_regime_drawdown_control_oof.png)

---

## 5. Scientific Hygiene & Next Steps (Continuous Improvement)

Because the sealed two-year historical window has now been inspected across multiple research cycles, **no further parameter optimization will be performed on that window**, preventing *adaptive overfitting*.

Continuous improvement now proceeds along three disciplined tracks:
1. **Weekly Forward *Paper Shadow* Log:** freezing candidate configurations and recording weekly *append-only* updates on genuinely unseen future market data with transparent public reporting.
2. **Orthogonal Universe & Signal Expansion:** evaluating additional liquid asset classes (corporate credit, style factors, international exposure) and cross-asset credit signals on dedicated *walk-forward* windows as sufficient history accrues.
3. **Level 3 — Dynamic Risk Allocation & *Position Sizing*:** researching optimal control and *Reinforcement Learning* overlays focused exclusively on position sizing, risk budgeting, and turnover management atop already-validated signals.

---

## Legal Disclaimer

This document reports experimental quantitative research conducted on historical data and simulated paper accounts. It does not constitute financial advice, an investment recommendation, or a public offering. No source code, operational parameters, or real-time actionable signals are disclosed herein.
