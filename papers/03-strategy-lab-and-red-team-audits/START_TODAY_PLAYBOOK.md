# RED-TEAM REMEDIATED: `$1,000` Trading-Only Playbook (`NoFight4H_5m_v2` + `E2` Solo)

> **Red-Team Reality Check (Read First):** Even under backtested 9-year parameters (which include 2020–2024 development data and assume cooperative, static prop-firm rules), starting with `$1,000` on LucidFlex `$50K` produces a **median 24-month net profit of just `+$570` to `+$796`** (~`$24–$33/month`) under 5-day block bootstrap, with a **19.5%–23.9% chance of receiving ZERO payouts in two full years**. Treat this strictly as a low-cost forward-incubation experiment alongside a full-time paycheck — **never** as income replacement.

## 1. Remediated 1,000-Path 24-Month Monte Carlo (`N = 942` Roll-Cleaned 9Y Trades, 2,133 RTH Sessions)

Includes **5-day, 20-day, and 60-day block bootstrap** stress tests (preserving multi-month losing regimes like 2019 and winning runs like 2022/2026), roll-cleaned tape, even integer lots on `E6` (falling back to `E2` at 1 MNQ), and explicit **Zero-Payout %**:

| Playbook (`$1,000` Start, `$0` Living Burn) | Block Size | 24m Survival | Prof @ 24m | **Zero Payouts (24m)** | 24m Median Bank (**Net Profit**) | Cond. Med. Days to 1st Pay* |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| **`P1` LucidFlex `$50K` + `E2` (1t slip)** | 5d | 97.4% | 70.3% | **19.5%** | `$1,796` (**`+$796`**) | 190 td (~9 mo) |
| `P1` LucidFlex `$50K` + `E2` (1t, regime stress) | 20d | 98.3% | 75.6% | 17.4% | `$2,228` (`+$1,228`) | 173 td |
| `P1` LucidFlex `$50K` + `E2` (1t, regime stress) | 60d | 98.2% | 78.9% | 13.0% | `$2,622` (`+$1,622`) | 156 td |
| **`P2` LucidFlex `$50K` + `E2` (2t slip stress)** | 5d | 95.5% | 64.9% | **23.9%** | `$1,570` (**`+$570`**) | 198 td (~9.5 mo) |
| `P2` LucidFlex `$50K` + `E2` (2t, regime stress) | 60d | 95.9% | 73.6% | 17.1% | `$2,226` (`+$1,226`) | 165 td |
| `P3` LucidFlex `$50K` + `E6` (Even Lots, shelved) | 5d | 98.7% | 65.6% | **23.9%** | `$1,513` (`+$513`) | 208 td |
| `P4` LucidFlex `$25K` ×2 + `E2` (1t slip) | 5d | 100.0% | 70.7% | **19.7%** | `$1,657` (`+$657`) | 196 td |
| `P4` LucidFlex `$25K` ×2 + `E2` (1t, regime stress) | 60d | 100.0% | 80.5% | 12.6% | `$2,273` (`+$1,273`) | 167 td |

*\*Conditional on the ~76%–87% of paths that actually receive a payout. Real-world risks NOT modeled: live OOS edge decay (2020–2024 is 55.6% of the tape), 3–10 tick NQ open/news stop slippage, prop-firm rule changes/payout denials, and human missed trades.*

## 2. Step-by-Step Execution Plan (`E2` Solo — Do NOT Stack `K1` or Use `E6`)

- **Phase 0 — Forward Paper Incubation (Cost: `$0`, Realistic Duration: ~6–7 Months for 60 Setups):** At `942` trades over `9` years (~`8.7` trades/month, `61.3%` zero-trade days), logging **60 live paper setups takes ~7 months** (not 30–60 days). Verify your actual 09:35 ET NQ open slippage before spending `$115` on an evaluation.
- **Phase 1 — Single Account Only (`$115` Spent, `$885` Cash Reserve):** Start with **1 LucidFlex `$50K`** (`E2` only) and run `daily_sizer.py` every morning at 9:25 AM ET (`daily_sizer.py` now explicitly warns `NO TRADE` when `lots == 0` and falls back to `E2` if `E6` is ever called at 1 MNQ).
- **Phase 2 — Strict Rules:** Keep your day job covering 100% of living expenses. Never add a 2nd account out of your original `$1,000`; only scale out of withdrawn payouts once bankroll crosses `$1,915` (`$1,800` reserve + `$115` eval) and all existing accounts are funded.
