# Production v2 Audited Research Report: `NoFight4H_5m_v2` (2020–2026)

## 1. Executive Summary & Audit Status
- **Production System (`NoFight4H_5m_v2`):** Strictly causal, CME `18:00 ET`-anchored 5-timeframe (`4H`, `1H`, `15m`, `5m`, `1m`) intraday Nasdaq (`NQ`/`MNQ`) momentum system with zero DST drift, `<60`-bar partial 4H bucket filtering, causal roll-adjusted EMAs, full NYSE holiday/half-day exclusions (including `2025-01-09`), and zero retuning to 2025–2026.
- **7-Year Performance (1 Mini NQ, $3.10 RT Tradovate fee, 1-tick limit penetration, 0 data gaps):**
  - **Base (1-tick slip/side):** **+$138,612** across **714 trades** (6/7 years profitable; 2025–2026: **+$44,305**).
  - **Stress (2-tick slip/side):** **+$131,162** (6/7 years profitable; 2025–2026: **+$41,740**).
  - **Worst-Case (2-tick slip + 1-minute human delay):** **+$158,532** (6/7 years profitable; 2025–2026: **+$45,960**).
- **Apex $100K Evaluation Verdict (Honest Assessment):**
  - At `$1,150` base risk (with hard intrabar MAE `$1,500` DLL enforcement, uncapped Eval trailing drawdown, and `$750`/45%-cushion defense below `$1,800` buffer), the system achieved **0/82 monthly breaches** and **0/353 rolling 7-day breaches** even at **4-tick slippage**.
  - However, single-month pass rate is **8.5% (7/82)** EOD and **7.3% (6/82)** Intraday — **far below the 60%/month target**. As documented across all prior campaigns, a genuine un-cheated 60% single-month pass rate in both 2025 and 2026 does not exist on 1-minute OHLC futures bars.
  - **PA Consistency Note:** On a funded PA account, risking `$1,150` with a `2R` target (`+$2,300`) exceeds Apex's 30% single-day profit consistency threshold on a `$6,000` cycle (`$1,800`), so `0/7` monthly passes satisfied PA 30% consistency at `$1,150` risk; funded PA trading should cap per-trade risk at `<= $850` (or daily target at `<= $1,700`).

## 2. Year-by-Year Results (`NoFight4H_5m_v2`, 1 Mini NQ)

| Year | Trades | Win Rate | Base (1t slip) Net (PF) | Stress (2t slip) Net (PF) | Worst (2t + 1m lag) Net (PF) |
| --- | ---: | ---: | ---: | ---: | ---: |
| 2020 | 94 | 47.9% | +$11,564 (1.38) | +$10,969 (1.36) | +$9,769 (1.32) |
| 2021 | 114 | 51.8% | +$21,137 (1.61) | +$18,652 (1.51) | +$22,712 (1.71) |
| 2022 | 104 | 52.9% | +$38,613 (1.65) | +$37,968 (1.63) | +$54,283 (1.99) |
| 2023 | 103 | 40.8% | +$7,626 (1.17) | +$7,031 (1.16) | +$8,796 (1.19) |
| 2024 | 99 | 43.4% | +$15,368 (1.32) | +$14,803 (1.31) | +$17,013 (1.37) |
| 2025 | 108 | 38.0% | -$2,570 (0.96) | -$4,565 (0.92) | -$2,130 (0.96) |
| 2026 | 92 | 55.4% | +$46,875 (1.81) | +$46,305 (1.80) | +$48,090 (1.79) |
| **7Y Total** | **714** | — | **+$138,612** | **+$131,162** | **+$158,532** |

## 3. Apex $100K Evaluation Stress & Unit Economics (`MNQ` Micros, `$1,150` Base Risk)

| Scenario | Windows | Passed | Pass Rate | Breaches | MAE DLL Hits | Est. Promo Cost ($35/mo) | Est. Std Cost ($167/mo) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| EOD Monthly (1t slip) | 82 | 7 | 8.5% | 0 | 0 | $410.00 | $1,956.29 |
| EOD Monthly (2t slip) | 82 | 7 | 8.5% | 0 | 0 | $410.00 | $1,956.29 |
| EOD Monthly (4t slip) | 82 | 7 | 8.5% | 0 | 0 | $410.00 | $1,956.29 |
| EOD Rolling 7-Day (1t slip) | 353 | 28 | 7.9% | 0 | 0 | $441.25 | $2,105.39 |
| EOD Rolling 7-Day (2t slip) | 353 | 27 | 7.6% | 0 | 0 | $457.59 | $2,183.37 |
| Intraday Monthly (1t & 2t slip) | 82 | 6 | 7.3% | 0 | 0 | $478.33 | $2,282.33 |

## 4. Transparent Disclosures & OOS Caveats
- **Prior Inspection Disclosure:** Because 2025–2026 was previously inspected during v1 exploration (`iter5`–`iter7`), the 2025–2026 figures here are **retrospective fixed-rule checks** (zero parameters were retuned in v2), not fresh untouched OOS. True forward validation requires logging 60–90 live/sim trades on future dates after November 2026.
- **Gold (`GC`) Status:** Retained out of production after 37 tested strategies showed regime flips (2020–2023 range vs. 2024–2026 trend) with no single all-weather intraday rule.
- **Artifacts:** `v2_production/mtf_engine_v2.py`, `v2_production/nq_mtf_v2_runner.py`, `v2_production/NQ_MTF_v2_Trade_Journal_2020_2026.csv`, `v2_production/v2_results.json`.
