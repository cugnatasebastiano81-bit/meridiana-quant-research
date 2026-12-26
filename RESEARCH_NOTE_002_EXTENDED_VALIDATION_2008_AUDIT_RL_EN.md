# Meridiana Quant Research — Note #002: 2008 Historical Stress Test, Anti-Overfitting Audit (`DSR`/`PBO`), Multi-Asset Challenger & Level 3 Governance

> 🇮🇹 **[Versione Italiana](RESEARCH_NOTE_002_VALIDAZIONE_ESTESA_2008_AUDIT_RL.md)** | 🇬🇧 **English**

**Publication date:** December 26, 2026  
**Program status:** Frozen configurations — Parallel `2027+` *Paper Shadow* tracking (Primary Champion + Multi-Asset Challenger)  
**Scope:** Independent historical stress validation and statistical audit on a simulated paper account (`$10,000`, zero real capital)

---

## 1. Executive Summary

Following [Note #001](RESEARCH_NOTE_001_QUANTITATIVE_PLATFORM_EN.md), the research program underwent **four high-severity independent audits** designed to uncover hidden weaknesses before launching forward `2027+` tracking:

1. **Independent Historical Stress Test (`2007–2015`, 100% Frozen Rules, Zero Retuning):** the Hybrid Portfolio was tested backward across a previously unseen nine-year decade spanning the **2008 Global Financial Crisis (Lehman collapse)** and the **2011 European Sovereign Debt Crisis**. While the US equity benchmark plunged **`-55.2%`** (and a classic `60/40` portfolio fell `-31.3%`), the frozen Hybrid Portfolio limited crisis losses to **`-7.4%`** (`Max Drawdown 20.1%`), finishing the nine-year period at **`+119.5%`** net of slippage (`+116.6%` net of real commissions) versus `+55.2%` for the benchmark.
2. **Orthogonal Multi-Asset Expansion (`28` Instruments + Defensive Cash-Equivalent Parking):** broadening the universe to sovereign/corporate bonds, inflation protection, international equities, style factors, and commodities lowered average pairwise correlation (`0.515 → 0.447`) and improved resilience during the 2022 inflation/rate shock (`+8.32%` vs. `+3.68%` for the primary champion). This configuration enters parallel forward observation as the **Multi-Asset Challenger**.
3. **Statistical Anti-Overfitting Audit (`DSR` & `CSCV PBO`):** adjusted for all **`34` real experimental trials** across more than six out-of-sample years, the **Deflated Sharpe Ratio** exceeds **`92%`** for both the Primary Champion (**`93.9%`**) and the Multi-Asset Challenger (**`92.6%`**), staying above `90%` even under `100` hypothetical trials. Combinatorial **CSCV PBO (`924` splits)** confirms low overfitting risk for the Multi-Asset family (**`30.1%`**) versus the narrower universe (`61.9%`), validating the decision to track both side by side.
4. **Governance Transparency on Level 3 (GPU *Reinforcement Learning* — Not Promoted):** a continuous GPU-trained exposure overlay using cost/latency *domain randomization* sharply cut tail risk on the sealed two-year window (`Max Drawdown 4.3%`, Sharpe `+1.49`) and eliminated execution-delay fragility (`T+2/T+3`). However, because it fell short of the multi-year OOF Sharpe hurdle (`5/7` gates passed), **it was not promoted** above the frozen reference portfolios.

---

## 2. Independent Historical Validation: 2008 Financial Crisis & 2011 Euro Shock (`2007–2015`)

To test whether `2024–2026` gains were merely an artifact of a supportive bull cycle, the Primary Champion and Multi-Asset Challenger rules were **completely frozen** and executed across nine prior years (`2007-02 → 2016-01`, `15` expanding *walk-forward* folds, zero parameter adjustments):

| Strategy / Benchmark (`2007–2015`, Zero Retuning) | 2008 Lehman Crisis (`2007–2009`) | 2011 Euro Shock | 9-Year Return (Net Slippage) | 9-Year Return (Net Real Comm.) | 9-Year Sharpe | 9-Year Max Drawdown |
|---|---:|---:|---:|---:|---:|---:|
| US Equity Benchmark (Passive) | `-55.2%` | `-6.3%` | `+55.2%` | `+55.2%` | `+0.34` | `55.2%` |
| Classic `60/40` Portfolio (Passive) | `-31.3%` | `+2.3%` | `+72.4%` | `+72.4%` | `+0.57` | `31.4%` |
| Systematic Momentum Baseline (No Regime Shield) | `-9.8%` | `-4.4%` | `+120.8%` | `+121.6%` | `+0.65` | `19.6%` |
| **Primary Hybrid Portfolio (Frozen)** | **`-7.4%`** | **`-3.3%`** | **`+119.5%`** | **`+116.6%`** | **`+0.65`** | **`20.1%`** |
| Multi-Asset Challenger (Frozen) | `-13.0%` | `-10.8%` | `+81.7%` | `+78.9%` | `+0.49` | `25.0%` |

![2008 Financial Crisis and 2011 Historical Stress Test](charts/03_historical_crisis_2008_stress_test.png)

**Critical reading:** adaptive rotation combined with the unsupervised regime shield structurally protects capital during systemic market crashes (`20.1%` Max Drawdown vs. `55.2%` for the equity benchmark). At the same time, the test honestly shows that across `2007–2015` the focused US sector + defensive universe held up better than the broader multi-asset universe, which faced prolonged post-2011 headwinds in international equities and commodities.

---

## 3. Anti-Overfitting Statistical Audit (`DSR`, `CSCV PBO`, Stress & Bootstrap)

To quantify multiple-testing risk across all explored model variants, we applied the Bailey & López de Prado framework over `6+` out-of-sample years (`1,552` trading days, `34` actual laboratory trials):

| Configuration (6-Year Out-of-Sample Horizon) | Annualized Sharpe | Haircut Hurdle `SR0` (`N=34`) | Probabilistic SR (`PSR`) | **Deflated SR (`DSR`)** | **CSCV PBO (`924` splits)** | 2y `P(DD > 20%)` (10k Bootstrap) |
|---|---:|---:|---:|---:|---:|---:|
| Systematic Momentum Baseline | `+0.74` | `0.37` | `96.6%` | `82.2%` | — | `33.4%` |
| **Primary Hybrid Portfolio (`16` instruments)** | **`+1.00`** | `0.37` | **`99.3%`** | **`93.9%`** | `61.9%` *(narrower family)* | **`16.5%`** |
| **Multi-Asset Challenger (`28` instruments + defensive parking)** | **`+0.96`** | `0.37` | **`99.1%`** | **`92.6%`** | **`30.1%`** *(low overfitting)* | **`18.5%`** |

- **Cost & latency stress:** both portfolios remain largely unaffected up to **`3×` slippage** (`30 bps/side`). Execution-delay stress (`T+2`/`T+3`) revealed expected sensitivity during abrupt crash transitions (`2020`) due to fixed monthly rebalancing—directly motivating our Level 3 study.
- **Operational takeaway:** the Primary Hybrid Portfolio remains the primary reference, while the Multi-Asset Challenger—backed by **half the CSCV overfitting risk (`30.1%`)** and stronger 2022 rate-shock resilience—is tracked alongside it in the weekly `2027+` *Paper Shadow* log.

---

## 4. Governance Discipline: Level 3 (GPU *Reinforcement Learning* — Not Promoted)

Next, we evaluated a continuous GPU-trained *Reinforcement Learning* exposure overlay (`6` trials, bringing cumulative lab trials to `N=40`, trained with multi-seed ensembles and execution-cost/latency *domain randomization*):

- **Genuine strengths:** the best RL agent cut multi-year OOF tail risk (`Max Drawdown 10.5%` vs. `14.2%`), resolved `T+2/T+3` delay sensitivity (`DD 15.3%` vs. `29%–33%`), and achieved the **highest Sharpe ratio in the lab on the sealed two-year test (`+1.49`, `Max Drawdown 4.27%`)**, preserving a six-year `DSR` of `88.7%`.
- **Why it was still rejected (`5/7` gates passed):** during `2019–2023` OOF validation, average exposure remained overly defensive (`~50%`), yielding an OOF Sharpe of **`+0.69`** (below the pre-registered `+0.88` hurdle) alongside an intra-family RL `PBO` of `67.2%`.

![Statistical Anti-Overfitting Audit and Level 3 RL Governance](charts/04_statistical_audit_dsr_pbo_and_rl_discipline.png)

> **Note on exploratory uncorrelated research:** in isolated laboratory branches (completely separated from the core program and not promoted to the `2027+` *Paper Shadow*), we also investigated conservative-leverage digital-asset derivatives positioning signals and their multi-strategy combination with the core portfolio. Although near-zero correlation and theoretical risk-adjusted improvements were observed, these tracks remain **quarantined in exploratory research** due to real-world operational reservations (exchange counterparty risk, heightened slippage sensitivity, and multi-venue tax/transfer complexity).

---

## Legal Disclaimer

This document reports experimental quantitative research conducted on historical data and virtual paper accounts (`$10,000`). It does not constitute financial advice, personalized investment recommendations, or a public offering. No source code, proprietary formulas, live instrument lists, or calibration parameters are disclosed herein.
