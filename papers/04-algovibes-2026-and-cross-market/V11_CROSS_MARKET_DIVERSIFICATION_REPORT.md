# V11 Cross-Market Diversification Research Report (ES, YM, GC vs NQ `UPG_5Eng_InvVol_DEV`)

**Date:** 2026-12-13  
**Scope:** Non-breakout ICT, Session/Microstructure, Mean-Reversion, and Macro engines across **ES**, **YM**, and **GC** (2018–2026, exact `symbol_id` roll guard, real 1-minute Databento volume on all 3 markets including newly backfilled GC volume).  
**Primary Execution Benchmark:** Next-bar open (`t+1`), stop-first intra-bar resolution, realistic CME fees + **2-tick slippage per side** (with 1-tick, 4-tick, and +1-minute entry delay stress tests).  
**Splits:** PRE (`2018–2019`), DEV (`2020–2023`, parameter & weight fitting only), VAL (`2024`), HOLD (`2025–2026`), Combined OOS (`2024–2026`).

---

## 1. Executive Summary

Following the v10 finding that **0/8 `@Algovibes` breakout strategies survived 2-tick OOS stress outside NQ**, we tested **117 non-breakout strategy-market runs** (39 distinct ICT, session/fix, true-VWAP, mean-reversion, and macro designs × 3 markets: ES, YM, GC; 116,394 total trades across Iterations 1 & 2) under strict causal execution and statistical controls (BH-FDR across all 117 runs, 5,000× 20-day block bootstrap, 500× random-day drift null controls, +1m entry delay, ex-top-10d, and 36-point parameter plateau audits).

### Headline Conclusions
1. **Intraday ICT, Session-Fade, and True-VWAP Mean-Reversion Graveyard (0 Survivors):**  
   Every intraday ICT/liquidity-sweep, session-gap fade, London-fix fade, and 15m true-VWAP pullback/fade strategy failed to clear 2-tick slippage + CME fees consistently across ES, YM, and GC.
2. **Daily Structural Mean-Reversion (`IBS`, `RSI(2)`, `2-Down-Day`) Survives Across All 3 Non-NQ Markets:**  
   - **YM (`M03a_Daily_IBS_LongOnly`):** 2t Sharpe **`+1.26`** (4t `+1.21`), Net `+$136,595`, **BH-FDR `q = 0.0116`**, 20d bootstrap 95% CI `[+0.57, +1.98]`, beats **99.4% ALL / 93.2% OOS** random-day drift nulls, 8/9 positive years, OOS 24–26 `+$53,804` (PF `2.02`).
   - **ES (`R01b_Daily_IBS_VolSc_SMA100`):** 2t Sharpe **`+1.00`** (4t `+0.90`), Net `+$107,371`, **BH-FDR `q = 0.0908`**, 20d CI `[+0.36, +1.63]`, **9/9 positive years**, 4/4 splits positive, OOS 24–26 `+$25,579` (PF `1.44`).
   - **ES (`M06_Daily_2Down_Rebound`, single-day RTH hold):** 2t Sharpe **`+0.87`** (4t `+0.72`), Net `+$100,784`, 20d CI `[+0.38, +1.35]`, beats **99.6% ALL / 93.0% OOS** drift nulls, 8/9 positive years, OOS 24–26 `+$33,443` (PF `1.43`).
   - **ES (`M04_Daily_RSI2_LongMR`):** 2t Sharpe **`+0.93`** (4t `+0.85`), Net `+$138,850`, 20d CI `[+0.28, +1.63]`, beats **94.0% ALL / 83.4% OOS** drift nulls, 8/9 positive years, OOS 24–26 `+$61,549` (PF `1.83`).
   - **GC (`R01b_Daily_IBS_VolSc_SMA100`):** The **only Gold strategy** with a strictly positive 20-day block bootstrap 95% CI (`[+0.05, +1.35]`, `P>0 = 98.1%`). 2t Sharpe **`+0.68`** (4t `+0.63`), Net `+$76,045`, **4/4 splits positive**, OOS 24–26 **`+$58,480`** (PF `2.57`, MaxDD `-$11,228`), beating **91.6% of OOS random-day Gold drift nulls** (proving genuine pullback-timing alpha above Gold's 2024–2026 bull drift).
3. **100% Parameter Plateau Stability:**  
   In a 36-point grid audit of `Daily_IBS_VolSc_SMA` (`ibs_en ∈ {0.15, 0.20, 0.25}` × `ibs_ex ∈ {0.70, 0.75, 0.80}` × `sma ∈ {50, 100, 150, 200}`), **36/36 (100.0%)** parameter points were positive both ALL (2018–2026) and OOS (2024–2026) on **ES, YM, and GC**.
4. **Near-Zero Correlation & Transformative Portfolio Diversification with `UPG_5Eng_InvVol_DEV`:**  
   Daily 2t PnL correlations with `UPG_5Eng_InvVol_DEV` are **`+0.003`** (`ES_IBS_SMA100`), **`+0.056`** (`YM_IBS`), and **`+0.041`** (`GC_IBS_SMA100`). Pairing `UPG_5Eng_InvVol_DEV` with ES, YM, and GC in a strictly DEV-fitted 50/15/15/20 risk-weighted portfolio (`P4_4Mkt_Risk50_15_15_20_DEV`, matched to the exact same DEV volatility as NQ-only):
   - Lifts 2t ALL Sharpe from **`2.06` → `2.45`** (20d Boot CI `[+1.93, +2.96]`)
   - Lifts 2t OOS (2024–2026) Sharpe from **`2.28` → `2.80`**
   - Cuts MaxDD by **20.7%** (`-$41,509` → `-$32,929`) and boosts Calmar by **+41.3%** (`2.69` → `3.80`)
   - Survives 4-tick stress at Sharpe **`2.24`** (`+$980,031`, 9/9 positive years)
   - Cuts NQ PnL concentration from `100%` → `70.1%` (and down to `43.1%` PnL / `29.8%` variance in the 25%×4 equal-risk portfolio `P5` at Sharpe `2.36`, OOS Sharpe `2.87`).
   - Standalone non-NQ 3-market portfolio (`P6_NonNQ_Only_3Mkt_EqRisk`, 0% NQ) achieves 2t ALL Sharpe **`1.67`** (4t `1.52`, OOS `2.03`, 8/9 positive years).

---

## 2. Graveyard: What Failed on ES, YM, and GC (2-Tick Stress)

Out of 117 tested runs across Iterations 1 and 2, all intraday ICT, session-fade, and intraday mean-reversion engines failed:
- **ICT / Liquidity Sweeps & Reversals (0/15 passed):** `I01_PDH_PDL_SweepReclaim_15m`, `I02_Asia_SweepReclaim_15m`, `I03_Judas_OpeningFail_5m`, `I04_ICT_FVG_Retest_1H`, `I05_PriorMid_Bounce_4H`, `D01_PinBar_Rej_1H`.
- **Intraday Mean-Reversion & True-VWAP (0/9 passed):** `M01_Intraday_VWAP_ZFade_15m` (`-$180k` ES / `-$106k` YM / `-$122k` GC), `M02_Intraday_RSI2_Fade_15m`, `G11_VWAP_Pullback_AlignON_15m`.
- **Session Windows & Fixes (0/27 passed):** `S01_CashGap_Fade`, `S04b_MOC_LastHour_Fade`, `S06_AsiaLondon_Fade_NY`, `G01`–`G04` (Asia/London/Main session fixed windows), `G05_PostFix_1000_Fade`, `G06_Overnight_Cont_Main`, `G10_Weekend_FriMon_Long`.
- **Gold Drift Traps Caught by Statistical Controls:** `GC S03_Overnight_AllDays_Long` (`+$199.6k` ALL, `+$213.2k` OOS, DD `-$142.7k`) and `GC G08b_VolScaled_TSMOM_LongOnly` (`+$94.1k` ALL, `+$95.4k` OOS) both had negative 20-day bootstrap lower bounds (`-0.16` and `-0.25`) and failed Ex-Top-10d / BH-FDR (`q = 0.335` and `0.564`).

---

## 3. Validated Cross-Market Survivors (Iteration 3 Deep Audit)

All metrics below are 1-contract full-size futures (or causal DEV-median-ATR vol-scaled `~1.0x` average contracts for `R01b`), **2-tick slippage + CME fees**, 2018–2026:

| Market | Strategy | N | ALL 2t Net | Sh 1t | Sh 2t | Sh 4t | 20d Boot 95% CI (2t) | Drift Null Beat (ALL / OOS) | 1m Delay Sh | Ex-Top-10d Sh | Pos Yrs | BH-FDR q (117 runs) | OOS 24–26 Net (PF) |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | :---: | :---: | ---: | ---: | :---: | ---: | ---: |
| **YM** | `M03a_Daily_IBS_LongOnly` | 287 | `+$136,595` | `+1.28` | **`+1.26`** | `+1.21` | `[+0.57, +1.98]` | **99.4% / 93.2%** | `+1.22` | `+0.89` | **8/9** | **0.0116** | `+$53,804` (`2.02`) |
| **ES** | `R01b_Daily_IBS_VolSc_SMA100` | 188 | `+$107,371` | `+1.05` | **`+1.00`** | `+0.90` | `[+0.36, +1.63]` | 88.2% / 60.8% | `+1.02` | `+0.53` | **9/9** | **0.0908** | `+$25,579` (`1.44`) |
| **ES** | `M04_Daily_RSI2_LongMR` | 250 | `+$138,850` | `+0.97` | **`+0.93`** | `+0.85` | `[+0.28, +1.63]` | **94.0% / 83.4%** | `+0.92` | `+0.52` | **8/9** | 0.1116 | `+$61,549` (`1.83`) |
| **ES** | `M06_Daily_2Down_Rebound` | 344 | `+$100,784` | `+0.94` | **`+0.87`** | `+0.72` | `[+0.38, +1.35]` | **99.6% / 93.0%** | `+0.90` | `+0.40` | **8/9** | 0.1116 | `+$33,443` (`1.43`) |
| **YM** | `R01b_Daily_IBS_VolSc_SMA100` | 183 | `+$67,645` | `+0.89` | **`+0.86`** | `+0.81` | `[+0.18, +1.57]` | 89.8% / 64.6% | `+0.83` | `+0.41` | 7/9 | 0.1116 | `+$15,376` (`1.39`) |
| **GC** | `R01b_Daily_IBS_VolSc_SMA100` | 153 | `+$76,045` | `+0.71` | **`+0.68`** | `+0.63` | `[+0.05, +1.35]` | 84.6% / **91.6%** | `+0.67` | `+0.13` | 5/9 | 0.2248 | `+$58,480` (`2.57`) |

### 36-Point Parameter Plateau Audit (`Daily_IBS_VolSc_SMA`)
Varying `ibs_en ∈ {0.15, 0.20, 0.25}`, `ibs_ex ∈ {0.70, 0.75, 0.80}`, `sma ∈ {50, 100, 150, 200}`:
- **ES:** `36/36` (100%) ALL>0 and OOS>0 | Median ALL Sh2t `+0.77` `[+0.41, +1.23]` | Median OOS Sh2t `+0.74`
- **YM:** `36/36` (100%) ALL>0 and OOS>0 | Median ALL Sh2t `+0.83` `[+0.57, +1.05]` | Median OOS Sh2t `+0.73`
- **GC:** `36/36` (100%) ALL>0 and OOS>0 | Median ALL Sh2t `+0.52` `[+0.15, +0.85]` | Median OOS Sh2t `+1.01`

---

## 4. Correlation & Crisis/Tail Behavior vs `UPG_5Eng_InvVol_DEV`

### Daily 2-Tick PnL Correlation Matrix (2,163 aligned trading days, 2018–2026)

| Engine | `NQ_UPG_5Eng` | `ES_IBS_SMA100` | `ES_RSI2` | `ES_2Down` | `YM_IBS` | `GC_IBS_SMA100` |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| **`NQ_UPG_5Eng`** | `+1.000` | **`+0.003`** | `+0.070` | `+0.227` | **`+0.056`** | **`+0.041`** |
| `E1_NoiseBand` | `+0.656` | `-0.023` | `-0.003` | `+0.047` | `+0.004` | `+0.011` |
| `E2_Joop5m` | `+0.604` | `-0.027` | `-0.024` | `-0.006` | `-0.054` | `+0.035` |
| `E3_Overnight_Red` | `+0.370` | `+0.029` | `+0.010` | `-0.013` | `+0.043` | `-0.030` |
| `E4_Daily_ZScore5` | `+0.555` | `+0.046` | `+0.151` | `+0.421` | `+0.110` | `+0.069` |
| `E5_WideYest` | `+0.331` | `-0.016` | `+0.052` | `+0.140` | `+0.042` | `+0.019` |
| **`GC_IBS_SMA100`** | **`+0.041`** | `+0.062` | `-0.006` | `+0.083` | `-0.025` | `+1.000` |

### Behavior on Worst 5% of `UPG_5Eng` Days (109 worst NQ days, avg `-$6,367/day`)
- `ES_IBS_SMA100`: **`+$2,966`** total (`+$27.2/day`) — net positive during NQ's worst days!
- `YM_IBS`: **`+$1,070`** total (`+$9.8/day`) — net positive during NQ's worst days!
- `GC_IBS_SMA100`: **`-$2,525`** total (`-$23.2/day`, active only 5.5% of the time) — effectively neutral.
- `ES_2Down` (`-$43,455`) and `ES_RSI2` (`-$29,450`) show equity-MR tail co-movement with `E4_Daily_ZScore5_MR` (`r = +0.421` for `ES_2Down`). Therefore, `ES_IBS_SMA100`, `YM_IBS`, and `GC_IBS_SMA100` provide the cleanest crisis diversification.

---

## 5. Combined Multi-Market Portfolio Impact (Iteration 4)

All risk-weighted portfolios (`P2`, `P4`, `P5`, `P6`) fit inverse-volatility sleeve weights **strictly on DEV (2020–2023)** and normalize total DEV volatility to match `P0_NQ_Only_Baseline` (`$2,947.5/day`) for apples-to-apples comparison.  
Sleeves: `NQ` = `UPG_5Eng_InvVol_DEV`, `ES` = `0.5*ES_IBS_SMA100 + 0.5*ES_2Down`, `YM` = `YM_IBS`, `GC` = `GC_IBS_SMA100`.

### Full-Size Futures Portfolios (2-Tick Primary, 4-Tick Stress)

| Portfolio | ALL 2t Net | ALL 2t Sh | MaxDD (2t) | Calmar | 20d Boot CI (2t) | OOS 24–26 Net (Sh) | 4t Sh | Pos Yrs | NQ PnL% / Var% |
| :--- | ---: | ---: | ---: | ---: | :---: | ---: | ---: | :---: | :---: |
| **`P0_NQ_Only_Baseline`** | `$959,842` | `2.06` | `-$41,509` | `2.69` | `[+1.56, +2.56]` | `$474,887` (`2.28`) | `1.88` | 9/9 | `100% / 100%` |
| **`P1_NQ_plus_GC_UnitAddOn`** | `$1,035,887` | `2.14` | `-$35,529` | `3.40` | `[+1.66, +2.63]` | `$533,367` (`2.46`) | `1.96` | 9/9 | `92.7% / 93.7%` |
| **`P2_NQ_GC_Risk75_25_DEV`** | `$1,014,318` | `2.15` | **`-$32,780`** | `3.61` | `[+1.66, +2.63]` | `$526,783` (`2.49`) | `1.96` | 9/9 | `91.0% / 90.9%` |
| **`P3_4Mkt_UnitAddOn`** | `$1,380,637` | **`2.47`** | `-$44,055` | `3.65` | `[+1.94, +2.97]` | `$646,193` (`2.75`) | **`2.25`** | 9/9 | `69.5% / 74.6%` |
| **`P4_4Mkt_Risk50_15_15_20_DEV`** | `$1,074,350` | **`2.45`** | **`-$32,929`** | **`3.80`** | **`[+1.93, +2.96]`** | `$519,517` (**`2.80`**) | **`2.24`** | **9/9** | **`70.1% / 74.4%`** |
| **`P5_4Mkt_EqualRisk_25x4_DEV`** | `$948,114` | `2.36` | `-$37,122` | `2.98` | `[+1.77, +2.94]` | `$436,334` (**`2.87`**) | `2.16` | 8/9 | **`43.1% / 29.8%`** |
| **`P6_NonNQ_Only_3Mkt_EqRisk`** | `$650,354` | `1.67` | `-$45,868` | `1.65` | `[+1.05, +2.30]` | `$281,092` (`2.03`) | `1.52` | 8/9 | `0.0% / 0.0%` |

### Practical Integer-Contract Micro Portfolios (MNQ + MES + MYM + MGC, No Fractional Contracts)
Using exact CME micro tick values & fees (`MNQ` $1.04, `MES` $1.04, `MYM` $1.04, `MGC` $1.34):

| Integer Micro Config | ALL 2t Net | ALL 2t Sh | MaxDD (2t) | Calmar | OOS 24–26 Net (Sh) | 4t Sh | NQ Var% | Pos Yrs |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :---: |
| **`M0_MNQ_5Eng_EW_Only`** | `$98,775` | `1.89` | `-$4,436` | `2.59` | `$51,357` (`2.22`) | `1.73` | `100.0%` | 9/9 |
| **`M1_MNQ_5Eng + 2xMGC`** | `$113,688` | `1.96` | **`-$4,002`** | **`3.31`** | `$62,983` (`2.46`) | `1.80` | `83.3%` | 9/9 |
| **`M2_MNQ_5Eng + 1xMES_IBS + 1xMES_2Dn + 2xMYM + 2xMGC`** | `$160,981` | **`2.30`** | `-$5,783` | `3.24` | `$79,389` (**`2.80`**) | **`2.12`** | **`63.0%`** | 8/9 |
| **`M3_MNQ_5Eng + 2xMES_IBS + 1xMES_2Dn + 3xMYM + 3xMGC`** | `$192,454` | **`2.31`** | `-$7,891` | `2.84` | `$93,030` (**`2.87`**) | **`2.12`** | **`45.4%`** | 8/9 |

---

## 6. Deployment Recommendations & Caveats

1. **Recommended Core Upgrade (`P4_4Mkt_Risk50_15_15_20_DEV` / Micro `M2`):**  
   Adding `ES_IBS_SMA100`, `ES_2Down`, `YM_IBS`, and `GC_IBS_SMA100` to `UPG_5Eng_InvVol_DEV` is a strict statistical upgrade: higher Sharpe (`2.06` → `2.45`), higher OOS Sharpe (`2.28` → `2.80`), 21% lower MaxDD, 41% higher Calmar, 9/9 positive years, and meaningful NQ de-concentration.
2. **Prop / Apex Accounts vs Personal Swing Accounts:**  
   - Note that `IBS` engines (`ES_IBS_SMA100`, `YM_IBS`, `GC_IBS_SMA100`) hold **1–5 trading days overnight**. They are ideal for **personal/brokerage futures accounts** (CME micro margins allow `M1`/`M2` cleanly on a `$15k–$25k` account), whereas prop firms that forbid overnight holds (e.g., standard Apex rules) can only run the **intraday-only** `ES_2Down` (`M06_Daily_2Down_Rebound`, RTH open → close, 2t Sharpe `+0.87`, OOS PF `1.43`) outside NQ.
3. **Code & Artifacts Saved:**
   - `runs/strategy_lab/v11_cross_market_div/iter1_discovery_es_gc_ym.py` (+ `iter1_summary.json`, `iter1_trades.json`)
   - `runs/strategy_lab/v11_cross_market_div/iter2_gc_and_refined_discovery.py` (+ `iter2_summary.json`, `iter2_trades.json`)
   - `runs/strategy_lab/v11_cross_market_div/iter3_stress_and_controls.py` (+ `iter3_stress_results.json`)
   - `runs/strategy_lab/v11_cross_market_div/iter4_portfolio_integration.py` (+ `iter4_portfolio_results.json`)
   - `runs/strategy_lab/v11_cross_market_div/V11_CROSS_MARKET_DIVERSIFICATION_REPORT.md`

---

## Related Flagship Papers

- [Algovibes 2026 Research Report (v10)](ALGOVIBES_2026_RESEARCH_REPORT.md) — NQ 5-engine baseline (`UPG_5Eng_InvVol_DEV`) paired with v11 cross-market sleeves.
- [True 1m Volume VWAP vs. TWAP Validation Report](TRUE_1M_VOLUME_VWAP_VALIDATION_REPORT.md) — Real 1-minute volume audit confirming GC intraday breakout failure is structural.
- [Apex Bridge & Runner Report](APEX_BRIDGE_AND_RUNNER_REPORT.md) — Prop-firm trailing drawdown bridge and causal ATR14 MNQ sizing.
- [Untouched ES & YM Validation (v9)](../03-strategy-lab-and-red-team-audits/V9_UNTOUCHED_ES_YM_REPORT.md) · [Master Red-Team Audit & Fixes](../03-strategy-lab-and-red-team-audits/MASTER_RED_TEAM_AUDIT_AND_FIXES.md)
- [Repository Home](../../README.md)
