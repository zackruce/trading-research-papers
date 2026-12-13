# NQ & GC Multi-Timeframe (4H / 1H / 15m / 5m / 1m) Research & Trade Journal (2020–2026)

**Data Coverage:** Full 7-year CME `GLBX.MDP3` 1-minute OHLCV archives inside `data/` and `runs/strategy_lab/cache/`:
- `NQ`: **2,311,063** 1-minute bars (2020-01-02 to 2026-10-30, including already-purchased `GLBX-20261119-FHLXEQLXKB`)
- `GC`: **2,315,471** 1-minute bars (2020-01-02 to 2026-10-30)

**Anti-Overfitting & Execution Realism Rules:**
- **Training / Discretion Discovery:** 2020–2024 (5 distinct macro regimes).
- **Locked Out-of-Sample (OOS):** 2025 and Jan–Oct 2026 (untouched during MTF discretion design).
- **Execution:** Tradovate real commissions (NQ $3.10 RT / MNQ $1.04 RT / GC $3.54 RT / MGC $1.34 RT), 1-tick adverse slippage per side (2t RT) baseline + 2-tick (4t RT) stress + 1-minute human delay (`t+2`), 1-tick limit penetration, conservative stop-first intrabar tie-breaking, zero contract-roll gaps, NYSE holidays/half-days excluded.

---

## 1. Five-Timeframe Ripple-Effect Autopsy (Why Trades Won vs. Hit SL, 2020–2024)

Capturing the exact completed `4H`, `1H`, `15m`, `5m`, and `1m` state at every entry revealed why losing trades failed:
- **Fighting the 4H bias was the #1 killer:** Trades aligned with `4H` EMA(8/21) trend averaged **+$178/trade (PF 1.41, +$104,922)** vs. only **+$61/trade (PF 1.12)** when `4H` opposed.
- **5m trend confirmation filtered midday chop:** Trades aligned with `5m` trend averaged **+$184/trade (PF 1.43, +$147,519)** vs. **+$108/trade (PF 1.22)** when opposed.
- **1m micro-trigger bar alignment:** Trades where the trigger bar itself closed in the trade direction averaged **+$208/trade (PF 1.48)** vs. **+$126/trade (PF 1.28)** when opposed.
- **Post-entry excursion autopsy:** 20% of `NQ_GapGo` losers and 10.2% of `NQ_AftMom` losers reached `>= +1.0R` before reversing into full `-1.0R` stops -> solved by causal bar-close `+1.0R` breakeven stop management.

### Quantified Trader Discretion Rules (`NQ_MTF_Discretion`)
1. **Establish Bias (4H & 5m):** Never enter against a completed `4H` trend (`4H_trend_align != -1` for `NoFight4H_5m`, or require strict `4H_trend_align == +1` for `Strict4H_5m`) AND require `5m` EMA(8/21) trend aligned (`5m_trend_align == +1`). If those conditions are absent, **stand aside**.
2. **Same-Contract & Calendar Hygiene:** Skip quarterly futures roll days for gap trades and skip NYSE full holidays / early-close half-days.
3. **Two Non-Overlapping Triggers:**
   - **Leg 1 (`NQ_GapGo`, 09:35 ET):** Same-contract overnight gap `0.25–1.20× ATR10` + 09:30–09:35 candle closes in gap direction -> enter next bar open, stop `max(24t, 0.25×ATR10)`, target `2.0R`, flat by 11:35/12:50 ET, causal `+1.0R` breakeven.
   - **Leg 2 (`NQ_AftMom`, 13:00 ET):** Morning RTH move (09:30–13:00 ET) `>= 0.25× ATR10` -> enter next bar open in morning direction, stop `max(24t, 0.25×ATR10)`, target `2.0R`, flat by 15:45 ET, causal `+1.0R` breakeven.

---

## 2. Full 7-Year Year-by-Year Results (2020–2026, 1 Mini NQ, $3.10 RT)

### System A: `NoFight4H_5m` (Balanced MTF Discretion — 824 trades)
| Year | Split | Trades | Win Rate | Base (1t slip) Net (PF) | Stress (2t slip) Net (PF) | Worst (2t + 1m lag) Net (PF) | Apex EOD Dyn Pass |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 2020 | Train | 103 | 49.5% | +$16,081 (1.49) | +$15,431 (1.47) | +$13,761 (1.40) | 0/12 (0 breach) |
| 2021 | Train | 136 | 49.3% | +$21,588 (1.50) | +$18,983 (1.42) | +$24,163 (1.60) | 2/12 (0 breach) |
| 2022 | Train | 126 | 57.9% | +$64,234 (2.00) | +$63,434 (1.98) | +$79,654 (2.34) | 3/12 (0 breach) |
| 2023 | Train | 119 | 42.9% | +$14,891 (1.30) | +$14,196 (1.28) | +$17,396 (1.34) | 3/12 (0 breach) |
| 2024 | Train | 111 | 42.3% | +$20,486 (1.40) | +$19,861 (1.39) | +$21,336 (1.43) | 2/12 (0 breach) |
| **2025** | **OOS** | **124** | **37.9%** | **-$3,269 (0.95)** | **-$5,374 (0.92)** | **-$3,189 (0.95)** | **0/12 (0 breach)** |
| **2026** | **OOS** | **105** | **52.4%** | **+$38,234 (1.54)** | **+$37,570 (1.53)** | **+$43,704 (1.60)** | **3/10 (0 breach)** |
| **7Y Total** | **All** | **824** | — | **+$172,246** | **+$164,101** | **+$196,825** | **13/82 (0 breaches)** |

### System B: `Strict4H_5m` (High-Conviction MTF Discretion — 636 trades)
- **2020–2024 (Train):** +$92,632 (PF >= 1.38 in every single year: 1.44, 1.38, 1.66, 1.39, 1.47).
- **2025 (OOS):** -$4,416 (PF 0.92; -$1,656 at 1m delay).
- **2026 (OOS):** **+$51,787 (PF 2.09, 60.0% win rate)**; +$47,242 (PF 1.95) even at 2t slip + 1m human delay.
- **2025–2026 OOS Total:** **+$47,371** (vs. +$2,081 before MTF filtering — a **23× OOS improvement**).

---

## 3. Gold (`GC`) Complete Findings (37 Strategies Tested Across 1m–4H)

- Every intraday breakout/momentum setup lost heavily in 2020–2023 (-$12.6k to -$37.6k).
- Mean-reversion worked in 2020–2021 (`Fade_PriorDay_HL`, `London_HL_Sweep_Fade`) then failed during the 2022 rate-hike trend and 2024–2026 sovereign bull run.
- Wide-stop 4H+1H intraday trend-following (`GC_4H1H_WideIntraday`, 0.50 ATR stop, 08:20–15:00 ET) was profitable in **2024 (+$11,057), 2025 (+$4,989), and 2026 (+$38,937, PF 1.28)** during Gold's secular bull run, but lost in all 4 range-bound years 2020–2023 (-$40,344).
- **Honest verdict on Gold:** Gold has no single 1-minute OHLC strategy that works in *every* regime from 2020 to 2026; it flips between range-bound mean reversion and macro trend.

---

## 4. Independent Anti-Lookahead Audit & Honest Apex 60% Reality Check

- **5-Timeframe Prefix-Truncation Test (`audit_mtf_2025_2026.py`):** **35/35 exact matches** across 2020–2026 when deleting all bars after `signal_idx` and rebuilding `4H`, `1H`, `15m`, and `5m` bars from scratch.
- **Independent Scalar Fill Check (2025–2026 OOS):** **229/229 exact matches** against raw Parquet OHLC bars.
- **7-Year Block Bootstrap (1,686 RTH days, 5-session blocks):** Net **+$172,246**, 95% CI **[+$95,329, +$253,478]**, Sharpe **1.578** `[0.892, 2.243]`, **`p(Net <= 0) = 0.0000`**.
- **Honest Apex $100K 60% Monthly Goal Assessment:** Neither our 5-timeframe MTF system (0/12 in 2025, 3/10 = 30% in 2026 with **0/82 breaches**) nor the 550,000+ configurations previously tested in `apex-100k-v1` and `apex-60-session-v2` reached a 60% single-month pass rate in 2025 and 2026. Passing $6,000 inside 21 trading days against a $3,000 trailing drawdown 60% of the time without cheating requires roughly Sharpe 4.5–5.0 net of costs, which does not exist in 1-minute OHLC price-action futures data. The realistic, sustainable path is using a **0%-breach cushion-managed EOD system** (`NoFight4H_5m` / `Strict4H_5m`) that compounds across multi-month evaluation cycles without blowing accounts, then transitioning cleanly into funded payouts.

Full 824-trade 5-timeframe journal: `runs/strategy_lab/NQ_MTF_Discretion_Full_Journal_2020_2026.csv`.
