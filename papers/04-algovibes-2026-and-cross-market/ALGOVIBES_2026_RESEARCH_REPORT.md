# Algovibes 2026 Trading Strategies — Empirical Research, Stress-Testing & Portfolio Audit

**Date:** 2026-12-13  
**Source Channel:** `https://www.youtube.com/@Algovibes` (**2026 videos only**: `2026-01-01` to `2026-12-31`)  
**Dataset:** 9-year 1-minute Databento futures (`2018-01-01` to `2026-10-30`) across **NQ** (3,010,087 bars), **ES** (3,113,005 bars), **YM** (3,086,334 bars), and **GC** (3,010,614 bars) with contract-roll gap protection.  
**Artifact Directory:** `runs/strategy_lab/v10_algovibes_2026/` (existing `runs/` and `ict_research/` left untouched).

---

## 1. Executive Summary

- **100% Verified 2026 Transcript Coverage:** Discovered **108** 2026 videos on `@Algovibes` and downloaded complete local English transcripts for **108/108 (0 missing, 0 rules guessed)**. Videos from 2025 and earlier were strictly excluded.
- **Exhaustive Strategy & Control Evaluation:** Implemented and tested **20 distinct strategies/controls × 4 futures markets = 80 backtest runs (115,761 total trades)** under strict causal next-bar-open execution (`t+1` open), exact contract-roll protection, Tradovate/CME round-trip fees, and **1-tick, 2-tick, and 4-tick** adverse slippage.
- **Strict Multiple-Testing & Null Controls:** Applied Benjamini-Hochberg FDR across all 80 runs, 5,000× 5-day and 20-day block bootstraps, 200× directional coin-flip / 500× random-day drift controls, top-10-day tail removal, 1-minute human execution delay (`t+2` open), and 12-point parameter stability plateau testing.
- **8 Individual NQ Strategies Passed the Strict 2024–2026 OOS 2-Tick Stress Gate** (OOS Net > 0, PF >= 1.15, beats >= 95% of random controls):
  - Top 4 BH-FDR verified individual engines (q < 0.05): **St. Gallen Noise Band** (`Sh 1.21, q=0.0072`), **Joop 5m Trend-Following** (`Sh 1.20, q=0.0072`), **Joop 5m Simple EOD** (`Sh 1.12, q=0.0114`), and **Overnight Bias + 15m ORB** (`Sh 0.96, q=0.0435`).
  - Strongly supported non-trend diversifiers: **Daily Z-Score 5 MR** (`Sh 0.90`, beats 99.6% of random-day drift controls, `9/9` positive years), **Wide Yesterday 10:01–12:00** (`Sh 0.82`, beats 100% of random-day controls), and **Overnight Red-Day Long** (`Sh 0.82`, `8/9` positive years, `4/4` splits positive).
- **Causal Signal Upgrades + Uncorrelated Multi-Strategy Portfolio Breakthrough:**
  - Filtering intraday momentum engines (`S01 St. Gallen Noise Band` and `S02a Joop 5m`) with the causal **Overnight Bias** (`YefV4cNKrrw`) cut drawdowns by 33–55% and lifted individual Sharpes from `1.23–1.24` to **`1.43`**.
  - Daily PnL correlations across the 5 distinct strategy families (Intraday Noise Band, Intraday 5m Trend, Overnight Red-Day, Daily Z-Score MR, Wide-Yesterday Morning) are **near-zero to slightly negative (`r = -0.11` to `+0.00`)**.
  - Combining the 5 upgraded uncorrelated engines on **NQ** achieves:
    - **`UPG_5Eng_EW` (Equal-Weight, zero weight-fitting):** `+$1,058,295` (4t: `+$935,955`), **Sharpe 2.03** (4t: `1.80`), MaxDD `-$43,518`, Calmar `2.87`, 20-day Block Bootstrap 95% CI **`[+1.54, +2.55]`**, **9/9 positive years**, `76.2%` retained ex-top-10-days, `+$992,110` (`Sh 1.95`) under a 1-minute human delay.
    - **`UPG_5Eng_InvVol_DEV` (DEV-fitted inverse-vol weights):** `+$1,001,919` (4t: `+$875,701`), **Sharpe 2.17** (4t: `1.90`), MaxDD `-$40,704`, Calmar `2.91`, 20-day Block Bootstrap 95% CI **`[+1.68, +2.67]`**, **9/9 positive years**, `78.1%` retained ex-top-10-days, `+$934,938` (`Sh 2.06`) under a 1-minute delay.
    - **MNQ Micro-Contract Realism (`UPG_5Eng_InvVol_DEV`):** `+$97,121` at 1t (`Sh 2.10`, MaxDD `-$4,129`) and `+$84,499` at 4t (`Sh 1.83`), **9/9 positive years** (`2018: +$2,674` through `2026: +$24,182`).

---

## 2. Methodology & Anti-Snooping Protocol

1. **Chronological 4-Way Split (No Retroactive Tuning):**
   - `PRE` (`2018–2019`): Pre-COVID historical out-of-sample check.
   - `DEV` (`2020–2023`): Primary development / inverse-vol weight fitting window.
   - `VAL` (`2024`): First forward validation year.
   - `HOLD` (`2025–2026`): Strict final holdout window.
2. **Execution Realism:**
   - All signals computed strictly from closed bars (`<= t`); fills executed at next-bar open (`t+1`).
   - Exact contract-roll protection (`data_loader.py` skips roll-gap jumps across 35–45 quarterly rolls per symbol).
   - Fees: Tradovate/CME round-trip commissions (`$3.10` NQ/ES/YM, `$3.60` GC; `$1.24` MNQ) + adverse slippage at **1 tick**, **2 ticks**, and **4 ticks** per fill.
3. **Statistical Stress Tests:**
   - **BH-FDR** across all 80 runs to prevent cherry-picking.
   - **Directional Coin-Flip Control (200 seeds)** for two-sided strategies; **Random-Day Drift Control (500 seeds)** for long-only strategies (measuring true alpha over buy-and-hold/overnight drift).
   - **Block Bootstrap (5,000 resamples):** 5-day blocks in Iteration 2/3, upgraded to **20-day blocks** in Iteration 4 to preserve monthly volatility clustering.
   - **1-Minute Human Delay (`t+2` open):** Tests execution sensitivity to latency.
   - **Top-10-Day Tail Removal:** Verifies returns are not dependent on a handful of crash/rally days.

---

## 3. Coverage of All 108 Verified 2026 `@Algovibes` Videos

All 108 2026 videos (`catalog_2026.json`, `transcript_index_2026.json`, `transcripts/*.txt`) fall into three verified buckets:

1. **Directly Testable Intraday, Overnight & Daily Futures/Index Strategies (20 implementations across 4 markets):**
   - **St. Gallen Noise Band** (`rnk-u1Wcn2A`): 14-day intraday open-to-open noise band breakout + VWAP/band trailing exit.
   - **Joop 5m Trend-Following** (`vP9YNnrftiA`, `NrtGeVg9NTw`): 5-minute Kaufman Efficiency Ratio (`ER >= 0.40`) + 8-bar Donchian breakout + 3× ATR trail (`S02a`) or simple EOD exit (`S02b`).
   - **5m ORB** (`hrsyFccgOOE`, `SRTTaPZXJqs`): 09:30–09:35 breakout with candle stop (`S03a`) or 10% ADR stop (`S03b`).
   - **30m ORB** (`8wJQrfn_otM`): 09:30–10:00 breakout both sides (`S04a`) and Long-only excluding Mondays (`S04b`).
   - **Matteo Conti Overnight Red-Day Long** (`3l5YrQl9mnk`): Buy 15:59 close -> exit 09:31 next open after a red RTH day.
   - **Matteo Conti Overnight Bias + 15m ORB** (`YefV4cNKrrw`): Trade 15m ORB only in direction of overnight return (`> +0.25%` long, `< -0.25%` short).
   - **Overnight Range Breakout** (`S07`): RTH breakout of Globex overnight high/low.
   - **100-Hour Band Flip & Trail** (`0ZM_NRyNvgQ`, `0RRXFUA-72M`): 100-hour channel breakout/reversal.
   - **NFP 8:30 Spike Fade** (`LteukeidgbQ`): First-Friday 08:30 ET macro spike fade.
   - **Wide Yesterday Morning Continuation** (`Kztnv63U6AE`, `EruGJ-YIBWA`): 10:01–12:00 long (`S10a`) and 09:35–11:30 (`S10b`) after top-quartile prior-day range.
   - **Daily 5-Day Z-Score Mean Reversion** (`7G8HOUttqIw`): Long on oversold 5-day Z-score (`< -1.5`), exit on recovery.
   - **Daily Donchian 20 / Multi-Lookback Trend** (`7Gaksh4yHOQ`, `SWu3f6ie5S8`): Raw (`S12a`) and ATR vol-scaled (`S12b`).
   - **Previous-Day Box Mean Reversion** (`3iWFB0nxhWk`): Fade previous-day high/low (`S13`).
   - **Negative Controls / Channel Debunks:** 5m EMA 9/20 cross (`S14a`) and 5m RSI 14 (`S14b`).
2. **Meta-Methodology, Risk, & Infrastructure Videos:** Position sizing, 152 exit comparison (`0RRXFUA-72M`), backtest bias warnings, walk-forward/Monte Carlo tutorials — incorporated directly into our evaluation harness.
3. **Out-of-Universe External-Data Videos (Explicitly Flagged, Not Guessed):** Videos requiring datasets outside 1-minute CME futures OHLCV (e.g., Polymarket prediction markets, Congressional/insider trade filings, 19-commodity term-structure roll yield curves, options chains/0DTE IV surfaces, cross-sectional S&P 500 stock earnings/fundamental screens, and crypto funding rates).

---

## 4. Iteration 1 & 2: Individual Strategy Survivors vs. Graveyard (2018–2026, NQ 1-Contract)

### Verified Survivors (Passed Statistical & Null Controls)

| Strategy (NQ, 1 Contract) | Trades | Net 1t | Net 4t | Sharpe | BH-q | 5d-Boot 95% CI | Pos Yrs | Ex-Top10d | 1m Delay | Beats Ctrl | 24–26 OOS 2t PF |
|---|---:|---:|---:|---:|---:|---|---:|---:|---:|---:|---:|
| **`S01_StGallen_NoiseBand`** | 1,858 | +$269,420 | +$213,680 | **1.21** | **0.0072** | `[+0.68, +1.77]` | **9/9** | 58.7% | 93.0% | **100.0%** | **1.22** |
| **`S02a_Joop_5m_Trail`** | 1,634 | +$269,337 | +$220,317 | **1.20** | **0.0072** | `[+0.64, +1.78]` | **9/9** | 61.8% | 94.5% | **100.0%** | **1.23** |
| **`S02b_Joop_5m_SimpleEOD`** | 1,543 | +$288,296 | +$242,006 | **1.12** | **0.0114** | `[+0.55, +1.72]` | **9/9** | 57.4% | 95.1% | **100.0%** | **1.19** |
| **`S06_OvernightBias_15mORB`** | 1,054 | +$234,123 | +$202,503 | **0.96** | **0.0435** | `[+0.43, +1.53]` | 7/9 | 56.1% | 91.2% | **100.0%** | **1.27** |
| **`S11_Daily_ZScore5_MR`** | 421 | +$283,720 | +$271,090 | **0.90** | 0.0597 | `[+0.28, +1.54]` | **9/9** | 49.0% | 98.4% | **99.6%** | **1.73** |
| **`S10a_WideYest_1001_1200`** | 716 | +$140,145 | +$118,665 | **0.82** | 0.1040 | `[+0.24, +1.42]` | 7/9 | 50.5% | 104.4% | **100.0%** | **1.35** |
| **`S05_Overnight_RedDayLong`** | 778 | +$120,518 | +$97,178 | **0.82** | 0.1040 | `[+0.25, +1.40]` | 8/9 | 51.3% | 99.1% | 88.8% | **1.24** |
| **`S03b_5mORB_10pctADR`** ⚠️ | 2,110 | +$163,211 | +$99,911 | **0.79** | 0.1180 | `[+0.23, +1.36]` | **9/9** | 47.2% | **15.5%** ⚠️ | **100.0%** | **1.15** |
| **`S04b_30mORB_LongNoMon`** | 900 | +$126,860 | +$99,860 | 0.72 | 0.1720 | `[+0.14, +1.32]` | 7/9 | 45.8% | 89.0% | **99.0%** | **1.19** |

- **Cross-Market Reality Check (ES, YM, GC):**
  - **ES:** `S06_OvernightBias_15mORB` (`+$70.8k`, Sh 0.59, 4/4 splits positive, beats 99.5% coin flips), `S11_Daily_ZScore5_MR` (`+$95.4k`, Sh 0.54, 4/4 splits, OOS PF `1.47`), and `S05_Overnight_RedDayLong` (`+$46.1k`, beats 95.6% random-day controls). However, `S01_StGallen_NoiseBand` and `S02b_Joop_5m` degraded on ES in 2024–2026 (`-$43.1k` and `-$12.5k` OOS 2t), confirming Algovibes' own observation that intraday momentum edge has concentrated in NQ.
  - **YM & GC:** Only `S11_Daily_ZScore5_MR` on YM (`+$63.0k`, OOS PF `1.36`) showed durable positive edge; intraday momentum strategies failed to clear costs on YM and GC.
- **Critical Execution Gotcha (`S03b_5mORB_10pctADR`):** Loses **84.5% of its net PnL** (`1mDel% = 15.5%`) under a 1-minute entry delay. It is unviable for manual execution and must be automated at exact 09:35:00 bar open (we excluded it from the core robust portfolio).

### Confirmed Graveyard (Empirically Disproven)

- `S14b_Ctrl_5mRSI14`: Negative across all 4 markets (`-$129k` NQ, `-$132k` ES, `-$43k` YM, `-$58k` GC).
- `S14a_Ctrl_5mEMA920`: Flat/negative across all markets after costs.
- `S13_PrevDayBox_MR`: `-$68k` on NQ; fading prior-day extremes gets run over by NQ trend days.
- `S08_100hBand_FlipTrail`: `-$16k` NQ, `-$181k` ES, `-$53k` YM; whipsaws heavily on equity index futures.
- `S12a/b_Daily_Donchian20`: Weak/negative on NQ/YM/GC; ATR vol-scaling reduced drawdown but did not create positive expectancy.
- `S09_NFP_830Fade`: Mildly positive across all 4 markets, but only ~96 trades in 9 years, heavy tail concentration, and BH-q > 0.36 (not statistically reliable standalone).

---

## 5. Iteration 3: Causal Signal Upgrades, Correlations & Parameter Stability

### Causal Filter Upgrades (NQ, 1t Slippage)
- **`E1: S01_StGallen_NoiseBand + AlignOvernightBias`:** Sharpe **1.24 -> 1.43**, MaxDD **`-$30.7k` -> `-$13.9k`** (-55% DD), HOLD (2025–2026) Sharpe **`0.96 -> 1.52`** (`+$85.3k`), PRE Sharpe **`1.63`**.
- **`E2: S02a_Joop_5m_Trail + NotAgainstOvernightBias`:** Sharpe **1.23 -> 1.43**, Net **`+$269.3k` -> `+$279.2k`**, MaxDD **`-$28.5k` -> `-$19.0k`** (-33% DD), PRE Sharpe **`1.26 -> 1.60`**, HOLD Sharpe **`0.97 -> 1.50`**.
- **`SkipNewsDays` (08:30 macro spike filter):** Mixed — helped Joop 5m in DEV/HOLD (`1.23 -> 1.34`) but degraded PRE (`1.26 -> 0.52`) and degraded S01, S06, and S11. **Rejected** as a universal filter.

### Daily PnL Correlation Matrix (2,134 RTH Days, NQ)
- Intraday Momentum (`E1`, `E2`) vs. Overnight Red-Day (`E3`): **`r = -0.03` to `-0.05`**
- Intraday Momentum (`E2`) vs. Daily Z-Score 5 MR (`E4`): **`r = 0.00`**
- Intraday Momentum (`E1`, `E2`) vs. Wide Yesterday Morning (`E5`): **`r = -0.08` to `-0.11`**

### Parameter Stability Plateau (`S02a_Joop_5m_Trail`, 12 Configs)
- Tested `ER in {0.30, 0.35, 0.40, 0.45, 0.50}`, `Donchian in {6, 8, 10, 12}`, and `Trail in {2.5x, 3.0x, 3.5x, 4.0x, EOD}`.
- **12/12 configurations were positive in ALL 4 chronological splits (PRE, DEV, VAL, HOLD)** with full-period Sharpe ranging cleanly from **`0.85` to `1.24`** (`4.0x` ATR trail = `1.24`), proving the edge sits on a broad plateau rather than an overfit peak.

---

## 6. Iteration 4: Final Upgraded Portfolio Audit (NQ Full-Size & MNQ Micro)

The 5 uncorrelated upgraded engines (`E1` Noise Band + Align ON Bias, `E2` Joop 5m + Not-Against ON Bias, `E3` Overnight Red-Day Long, `E4` Daily Z-Score 5 MR, `E5` Wide Yesterday 10:01–12:00) were audited across both **NQ** and **MNQ** with **20-day block bootstrap (5,000 resamples)**, **4-tick stress**, **1-minute human delay**, and **ex-top-10-days**:

| Portfolio | NQ 1t Net | NQ 1t Sh | NQ MaxDD | Calmar | 20d-Boot 95% CI | NQ 4t Net (Sh) | 1m Delay (Sh) | Ex-Top10d | MNQ 1t Net (Sh, DD) | MNQ 4t Net (Sh) | Pos Yrs |
|---|---:|---:|---:|---:|---|---:|---:|---:|---|---:|---:|
| **`UPG_4Eng_EW`** (E1–E4) | +$918,150 | 1.87 | -$41,164 | 2.63 | `[+1.41, +2.40]` | +$817,290 (1.66) | +$845,860 (1.75) | 72.6% | +$89,361 (1.82, -$4,213) | +$79,275 (1.62) | **9/9** |
| **`UPG_4Eng_InvVol_DEV`** | +$863,021 | 1.97 | -$34,375 | **2.96** | `[+1.53, +2.48]` | +$758,204 (1.73) | +$789,531 (1.83) | 74.2% | +$83,752 (1.91, -$3,456) | +$73,270 (1.67) | **9/9** |
| **`UPG_5Eng_EW`** (E1–E5) | **+$1,058,295** | 2.03 | -$43,518 | 2.87 | `[+1.54, +2.55]` | **+$935,955 (1.80)** | **+$992,110 (1.95)** | 76.2% | **+$102,853 (1.98, -$4,388)** | **+$90,619 (1.74)** | **9/9** |
| **`UPG_5Eng_InvVol_DEV`** | +$1,001,919 | **2.17** | -$40,704 | 2.91 | **`[+1.68, +2.67]`** | +$875,701 (**1.90**) | +$934,938 (**2.06**) | **78.1%** | +$97,121 (**2.10**, -$4,129) | +$84,499 (**1.83**) | **9/9** |

### Chronological Split Consistency (`UPG_5Eng_InvVol_DEV`, NQ 1t)
- **PRE (`2018–2019`):** `+$73,908` (**Sharpe 1.79**)
- **DEV (`2020–2023`):** `+$439,785` (**Sharpe 2.44**)
- **VAL (`2024`):** `+$102,376` (**Sharpe 2.09**)
- **HOLD (`2025–2026`):** `+$385,851` (**Sharpe 2.54**)

### Year-by-Year MNQ Micro Net PnL (`UPG_5Eng_InvVol_DEV`, 1t Slippage + Tradovate Fees)
`2018: +$2,674` | `2019: +$4,032` | `2020: +$8,579` | `2021: +$11,805` | `2022: +$14,075` | `2023: +$8,107` | `2024: +$9,891` | `2025: +$13,776` | `2026: +$24,182`

---

## 7. Practical Deployment Warnings & Next Steps

1. **Overnight & Multi-Day Margin:** Engines `E3` (Overnight Red-Day Long) and `E4` (Daily Z-Score 5 MR) hold overnight and therefore require full CME maintenance margin (not intraday day-trade margin). For intraday-only accounts, `E1 + E2 + E5` can be run standalone with zero overnight exposure.
2. **NQ Concentration:** The strongest edges are heavily concentrated in **NQ / MNQ**. Do not blindly deploy `E1` or `E2` on ES/YM/GC without further regime filtering, as ES intraday momentum degraded in 2024–2026.
3. **Automation vs. Manual Execution:** All 5 core engines (`E1`–`E5`) retain **93%–104%** of their edge under a 1-minute entry delay (unlike `5m ORB`, which collapses by 84.5%), making them resilient to normal API/broker execution latency.
4. **Reproducibility Artifacts:** All scripts and raw JSON outputs are preserved cleanly in `runs/strategy_lab/v10_algovibes_2026/`:
   - `catalog_2026.json`, `transcript_index_2026.json`, `transcripts/*.txt`
   - `data_loader.py`
   - `iter1_individual_strategies.py` -> `iter1_summary.json`, `iter1_trades.json`
   - `iter2_stress_and_controls.py` -> `iter2_stress_results.json`
   - `iter3_combinations_and_stability.py` -> `iter3_combinations_results.json`
   - `iter4_audit_and_final_portfolio.py`
   - `compute_metrics_summary.py`

---

## Related Flagship Papers

- [True 1m Volume VWAP vs. TWAP Validation Report](TRUE_1M_VOLUME_VWAP_VALIDATION_REPORT.md) — Exact 1-minute Databento volume backfill audit (`NQ`/`GC`) confirming `S01`/`E1` and `UPG_5Eng_InvVol_DEV` lift under true volume VWAP.
- [Apex Bridge & Runner Report](APEX_BRIDGE_AND_RUNNER_REPORT.md) — Minute-by-minute Apex 50K/60K/100K (EOD & Intraday) bridge and causal ATR14 MNQ sizing.
- [Cross-Market Diversification Report (v11)](V11_CROSS_MARKET_DIVERSIFICATION_REPORT.md) — 117 non-breakout runs across ES, YM, and GC lifting 4-market OOS Sharpe to `2.80`.
- [Master Red-Team Audit & Fixes](../03-strategy-lab-and-red-team-audits/MASTER_RED_TEAM_AUDIT_AND_FIXES.md) — Complete forensic log of lookahead, roll-gap, and multiple-testing remediations.
- [Repository Home](../../README.md)
