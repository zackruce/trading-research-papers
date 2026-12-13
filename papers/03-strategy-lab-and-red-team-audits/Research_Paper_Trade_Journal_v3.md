# RED-TEAM REMEDIATED: Audited Intraday Nasdaq (`NQ`/`MNQ`) Research Paper & Trade Management Journal (2018–2026)

> **Red-Team Remediation Applied:** Stripped the 3 phantom 2018–2019 `NQ.v.0` quarterly roll-gap `NQ_GapGo` trades (`N = 945 -> 942`), fixed the Section 4 zombie-account bug (`lots == 0` now counts as `FAILED_STALLED`), enforced even integer MNQ lots on `E6`, and added full 9-year MaxDD + 2-tick slippage tables.

## 1. Study Scope, Data & Audit Disclosures
- **Dataset (9 Years, 3,010,087 1-minute CME `NQ` bars):**
  - **2018–2019 (Historical Test, Roll-Cleaned):** `nq_2018_2019_1m.parquet` (699,024 bars). Dynamically detected 7 Sunday-evening quarterly roll jumps (`>=15 pts` on `dt=1m`) and stripped **3 phantom roll-gap `NQ_GapGo` signals** (`2018-06-11`, `2019-03-11`, `2019-12-16`), removing `+$1,081` (`E2`) / `+$1,441` (`E6`) of roll artifacts.
  - **2020–2024 (Development & Exit Science):** `runs/nq-2020-2024-study/normalized.csv` (1,691,583 bars). *Warmup note:* Standalone 2020–2024 (`exit_science.py`) had 514 trades vs. 516 in the stitched 2018–2026 run due to warm `ATR10`/EMAs in early Jan 2020.
  - **2025–2026 (Retrospective OOS):** 619,480 bars through Oct 30, 2026. *Statistical caveat:* `v2` 2025–2026 OOS alone has `p = 0.0605` (2025 was weak/negative on `v2`; `E2` made `+$7,920` in 2025 and `+$32,655` in 2026).
- **Execution Note on `E6`:** Taking a 50% partial at `+1.0R` is **physically impossible on 1 single mini NQ contract** — `E6` requires **even integer MNQ micro lots (`>= 2 MNQ`)**. Accordingly, `E6` is **shelved** in favor of `E2` (which also outperformed `E6` in net P&L, PF, and prop-firm pass rate).

## 2. Clean 9-Year Performance & 2-Tick Slippage Stress (`N = 942` Roll-Cleaned Trades, 1 Mini NQ, `$3.10` RT)

| Model | Slippage | Clean N | 9Y Net USD | Profit Factor | Win % | Pos Years | 9Y MaxDD |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| **`E2_Fixed_1.5R_BE0.75R`** | 1 tick | 942 | **+$136,150** | **1.38** | 45.1% | **8/9** | $24,988 |
| **`E2_Fixed_1.5R_BE0.75R`** | 2 ticks | 942 | **+$127,035** | **1.35** | 44.8% | **8/9** | $23,888 |
| `E6_Part50@1R_BE_Trail1R` *(MNQ even-lot only; shelved)* | 1 tick | 942 | +$118,702 | 1.31 | 55.4% | 8/9 | $23,483 |
| `E6_Part50@1R_BE_Trail1R` *(MNQ even-lot only; shelved)* | 2 ticks | 942 | +$110,752 | 1.29 | 55.1% | 7/9 | $23,835 |

## 3. Remediated 4-Prop-Firm `$100K` Comparison (96 Monthly Starts, 2018–2025, `$800` Base Risk, Zombie-Stall = FAILED)

Any start whose drawdown buffer shrinks until `lots == 0` is now counted strictly as **`FAILED_STALLED`** (requiring a reset), and `E6` enforces even integer MNQ lots:

| Prop Firm (`$100K` EOD) | `E2` Raw 1-Yr Pass Rate | `E2` Failed (Breach / Stalled) | `E2` Med Days (Passers) | `E6` (Even Lots) Raw Pass Rate | `E6` Failed |
| --- | ---: | ---: | ---: | ---: | ---: |
| **Apex `$100K` EOD** | **42/96 (43.8%)** | 54 (0 / 54) | 103.5d | 26/96 (27.1%) | 70 (0 / 70) |
| **Topstep `$100K` Combine** | **42/96 (43.8%)** | 54 (0 / 54) | 103.5d | 26/96 (27.1%) | 70 (0 / 70) |
| **Tradeify `$100K` Select** | **42/96 (43.8%)** | 54 (0 / 54) | 103.5d | 26/96 (27.1%) | 70 (0 / 70) |
| **Tradeify `$100K` Growth** | **42/96 (43.8%)** | 54 (0 / 54) | 103.5d | 26/96 (27.1%) | 70 (0 / 70) |
| **LucidFlex `$100K` EOD** | **42/96 (43.8%)** | 54 (0 / 54) | 103.5d | 26/96 (27.1%) | 70 (0 / 70) |

- **Honest Takeaway:** With zombie stalls properly classified as failures, `E2`'s true 1-year continuous pass rate is **43.8%** (not "100%"), and `E6` collapses to **27.1%** once even-lot rounding is enforced. **Retract `E6`; incubate `E2` solo on micro size.**
