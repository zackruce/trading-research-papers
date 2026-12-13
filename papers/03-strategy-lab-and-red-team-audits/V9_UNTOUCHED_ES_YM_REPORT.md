# Zero-Snooping Out-of-Market Test (`ES` & `YM`) + Final Caveat Verification (`v9`)

## 1. Remaining Re-Auditor Caveats Resolved
- **Exact Databento `instrument_id` Contract Rolls (Zero Heuristic):** Rebuilt `nq_2018_2019_1m.parquet` (9 exact contract IDs) and `gc_2018_2019_1m.parquet` (11 exact contract IDs), and downloaded untouched `es_2018_2026_1m.parquet` (3,113,005 bars, 36 contract IDs, 3.36B real volume) and `ym_2018_2026_1m.parquet` (3,086,334 bars, 36 contract IDs, 366M real volume).
- **`NQ E2` Exact-ID Confirmation:** Matches our prior clean run to the penny (`N = 942`, 1t `+$136,150` PF `1.38`, 2t `+$127,035` PF `1.35`, 8/9 yrs, MaxDD `$24,988`).
- **Non-Overlapping Annual Prop Starts (9 independent Jan-1 starts, LucidFlex `$100K` EOD):** **4/9 (44.4%) passed**, 5 stalled, median `125.0` days (matches 96-window monthly rate `43.8%`).
- **Pooled Multi-Year BH-FDR (`v8_clean`, 278 combos):** Only **7 / 278** combos survive pooled BH-FDR (`q <= 0.05`); **`PA_SessionMom_Cont` (NQ 1H)** is the **ONLY** non-1m concept to pass (`q_fdr = 0.00952`, 9/9 yrs positive).

## 2. Frozen Zero-Snooping Test of `E2` on Untouched `ES` & `YM` (2018–2026, Zero Tuning)

| Market | Slippage | N | 9Y Net USD | Profit Factor | Win % | Pos Years | 9Y MaxDD |
| :--- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| `NQ` (Exact Contract IDs) | 1t / 2t | 942 | `+$136,150` / `+$127,035` | **1.38 / 1.35** | 45.1% / 44.8% | **8/9 / 8/9** | `$24,988` / `$23,888` |
| **`ES` (100% Untouched)** | 1t / 2t | 952 | **`+$51,449` / `+$28,086`** | **1.24 / 1.12** | 43.1% / 42.0% | **6/9 / 5/9** | `$12,403` / `$15,128` |
| **`YM` (100% Untouched)** | 1t / 2t | 945 | `+$13,350` / `+$4,406` | 1.07 / 1.02 | 39.6% / 39.2% | 6/9 / 6/9 | `$18,048` / `$19,605` |

- Daily E2 PnL correlation: `NQ–ES = 0.542`, `NQ–YM = 0.226`, `ES–YM = 0.471`.

## 3. RTH-Only Direction-Matched Null & Net-of-Fees Test of `PA_SessionMom_Cont` (1H RTH-Only)

| Market | Non-Overlap N | 1:1 Hit % | RTH-Only Dir Null % | Excess (pp) | Pooled Z | Pos Yrs | Net-of-Fees `1.5R+BE0.75` (1t / 2t) |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | :--- |
| **`NQ` 1H** | 1,931 | **53.39%** | 49.34% | **`+4.05 pp`** | **`+3.56`** | **9/9** | **`+$233,036` (PF 1.20, 8/9)** / **`+$198,456` (PF 1.17, 8/9)** |
| **`ES` 1H** | 1,977 | 51.19% | 49.38% | `+1.81 pp` | `+1.61` | 6/9 | `+$741` (PF 1.00, 5/9) / `-$60,421` (PF 0.92, 3/9) |
| **`YM` 1H** | 1,990 | 49.85% | 49.29% | `+0.56 pp` | `+0.50` | 5/9 | `+$7,425` (PF 1.01, 4/9) / `-$17,443` (PF 0.97, 4/9) |
