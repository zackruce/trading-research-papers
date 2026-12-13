# Apex Trader Funding $100K evaluation research

The replay used current Tradovate rules and historical NQ and GC minute bars through October 30, 2026. The data had been studied in earlier research. These are retrospective outcomes. Selection excluded the evaluated years, and the chosen strategies were replayed separately for this report.

## Verdict

**Neither drawdown type cleared the predeclared research gate.**

The gate required at least 50% of first-of-month evaluations to reach the target at two ticks per market fill, at least 40% at four ticks, and at most 20% drawdown failures with zero unresolved fills. Each condition had to hold separately in 2025 and January–October 2026 on the same candidate selected on 2022–24 only.

## Evaluation mechanics

Both accounts use $100,000 starting equity, $6,000 realized net target, $3,000 drawdown, 30 calendar days, and at most 8 minis or 80 micros. Tradovate thresholds keep trailing. Intraday trails open equity, and EOD advances after the session based on closed equity. The EOD daily lock is $1,500. A drawdown touch fails immediately. Evaluation success requires closed P&L of at least $6,000, checked at the end of the session. The replay takes at most one position per session and assumes a trader makes each decision manually.

The strategy uses a protective stop and rounded limit target. It can first enter at 07:00 ET and is flat by 15:45 ET on included sessions. Common holiday sessions and the day on each side are excluded via a fixed calendar before replay. Sizing includes commission and the assumed stop fill cost. The four-tick scenario can therefore use smaller size at the same dollar budget. Intraday drawdown uses a conservative envelope covering possible price orderings within each minute, and may classify ambiguous intervals as failures. Price holes encountered during an open position are unresolved. Minis use observed prices and micros use corresponding full-size contract prices as proxies. A failed attempt's final net uses the worst marked equity in its breach session as a conservative accounting estimate.

For every first-of-month evaluation, the window lasts 30 days. Both the 2025 and the 2026 slices use complete windows only. The report also preserves weekly-start overlapping windows and nonoverlapping 30-day windows in the ledger. One hypothetical attempt is counted per window. Purchase and activation fees are outside the account P&L.

## Frozen candidate and walk-forward results

| Selection | Account | Year | Cost | Passed | Drawdown failures | Expired | Unresolved | Mean final net |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| frozen_2025 | EOD | 2025 | 2 ticks | 1/12 | 7 | 4 | 0 | −$546 |
| frozen_2025 | EOD | 2025 | 4 ticks | 1/12 | 7 | 4 | 0 | −$607 |
| frozen_2025 | EOD | 2026 | 2 ticks | 0/10 | 7 | 3 | 0 | −$2,275 |
| frozen_2025 | EOD | 2026 | 4 ticks | 0/10 | 7 | 3 | 0 | −$2,260 |
| frozen_2025 | Intraday | 2025 | 2 ticks | 0/12 | 11 | 1 | 0 | −$588 |
| frozen_2025 | Intraday | 2025 | 4 ticks | 0/12 | 11 | 1 | 0 | −$630 |
| frozen_2025 | Intraday | 2026 | 2 ticks | 1/10 | 8 | 1 | 0 | $161 |
| frozen_2025 | Intraday | 2026 | 4 ticks | 1/10 | 8 | 1 | 0 | −$125 |
| walk_forward | EOD | 2022 | 2 ticks | 1/12 | 11 | 0 | 0 | −$107 |
| walk_forward | EOD | 2022 | 4 ticks | 1/12 | 11 | 0 | 0 | −$194 |
| walk_forward | EOD | 2023 | 2 ticks | 3/12 | 9 | 0 | 0 | $796 |
| walk_forward | EOD | 2023 | 4 ticks | 3/12 | 9 | 0 | 0 | $710 |
| walk_forward | EOD | 2024 | 2 ticks | 1/12 | 11 | 0 | 0 | −$1,431 |
| walk_forward | EOD | 2024 | 4 ticks | 1/12 | 11 | 0 | 0 | −$1,582 |
| walk_forward | EOD | 2025 | 2 ticks | 1/12 | 7 | 4 | 0 | −$546 |
| walk_forward | EOD | 2025 | 4 ticks | 1/12 | 7 | 4 | 0 | −$607 |
| walk_forward | EOD | 2026 | 2 ticks | 0/10 | 7 | 3 | 0 | −$2,275 |
| walk_forward | EOD | 2026 | 4 ticks | 0/10 | 7 | 3 | 0 | −$2,260 |
| walk_forward | Intraday | 2022 | 2 ticks | 0/12 | 12 | 0 | 0 | −$459 |
| walk_forward | Intraday | 2022 | 4 ticks | 0/12 | 12 | 0 | 0 | −$1,086 |
| walk_forward | Intraday | 2023 | 2 ticks | 3/12 | 9 | 0 | 0 | $507 |
| walk_forward | Intraday | 2023 | 4 ticks | 4/12 | 8 | 0 | 0 | $1,087 |
| walk_forward | Intraday | 2024 | 2 ticks | 1/12 | 11 | 0 | 0 | −$1,200 |
| walk_forward | Intraday | 2024 | 4 ticks | 1/12 | 11 | 0 | 0 | −$1,266 |
| walk_forward | Intraday | 2025 | 2 ticks | 0/12 | 11 | 1 | 0 | −$588 |
| walk_forward | Intraday | 2025 | 4 ticks | 0/12 | 11 | 1 | 0 | −$630 |
| walk_forward | Intraday | 2026 | 2 ticks | 1/10 | 7 | 2 | 0 | $219 |
| walk_forward | Intraday | 2026 | 4 ticks | 1/10 | 7 | 2 | 0 | $148 |

## Exact selected recipes

| Selection | Account | Year | Instrument | Trigger and context | Target R | Stop scale | Minutes | Delay | Session | Risk budget |
|---|---|---:|---|---|---:|---:|---:|---:|---|---:|
| walk_forward | EOD | 2022 | MNQ | range_breakout on 15m | 3.0 | 1.0 | 180 | 1 | all | $1,050 |
| walk_forward | Intraday | 2022 | NQ | displacement on 15m | 3.0 | 0.75 | 45 | 1 | all | $900 |
| walk_forward | EOD | 2023 | NQ | displacement on 15m | 3.0 | 0.75 | 90 | 1 | all | $1,050 |
| walk_forward | Intraday | 2023 | MNQ | displacement on 15m | 2.0 | 1.0 | 180 | 1 | all | $1,050 |
| walk_forward | EOD | 2024 | MNQ | displacement on 15m | 2.0 | 1.0 | 180 | 1 | all | $1,050 |
| walk_forward | Intraday | 2024 | MNQ | displacement on 15m | 2.0 | 1.0 | 180 | 1 | all | $1,050 |
| walk_forward | EOD | 2025 | NQ | afternoon_5m_aligned_breakout on 5m, relative_volume_breakout on 90m | 3.0 | 0.75 | 90 | 1 | all | $1,050 |
| frozen_2025 | EOD | 2025 | NQ | afternoon_5m_aligned_breakout on 5m, relative_volume_breakout on 90m | 3.0 | 0.75 | 90 | 1 | all | $1,050 |
| frozen_2025 | EOD | 2026 | NQ | afternoon_5m_aligned_breakout on 5m, relative_volume_breakout on 90m | 3.0 | 0.75 | 90 | 1 | all | $1,050 |
| walk_forward | Intraday | 2025 | MNQ | afternoon_5m_aligned_breakout on 5m | 2.0 | 1.0 | 180 | 3 | all | $1,050 |
| frozen_2025 | Intraday | 2025 | MNQ | afternoon_5m_aligned_breakout on 5m | 2.0 | 1.0 | 180 | 3 | all | $1,050 |
| frozen_2025 | Intraday | 2026 | MNQ | afternoon_5m_aligned_breakout on 5m | 2.0 | 1.0 | 180 | 3 | all | $1,050 |
| walk_forward | EOD | 2026 | NQ | afternoon_5m_aligned_breakout on 5m, relative_volume_breakout on 90m | 3.0 | 0.75 | 90 | 1 | all | $1,050 |
| walk_forward | Intraday | 2026 | MNQ | breakout_retest on 52m | 1.5 | 1.0 | 90 | 3 | all | $1,050 |

## Monte Carlo

For each frozen candidate, cost and year, the simulator resampled 3,000 paths per block size of 3, 5 and 10 sessions. It resampled whole session paths, preserving open-position drawdown and zero-trade days, and reran the account rules from a fresh balance for every sampled attempt. The resulting frequencies are conditional on these historical paths.

| Account | Year | Cost | Session block | Pass frequency | Drawdown-failure frequency |
|---|---:|---:|---:|---:|---:|
| EOD | 2025 | 2 | 3 | 8.8% | 60.1% |
| EOD | 2025 | 2 | 5 | 8.0% | 58.4% |
| EOD | 2025 | 2 | 10 | 4.9% | 57.4% |
| EOD | 2025 | 4 | 3 | 8.0% | 63.6% |
| EOD | 2025 | 4 | 5 | 7.3% | 61.2% |
| EOD | 2025 | 4 | 10 | 4.1% | 61.8% |
| Intraday | 2025 | 2 | 3 | 7.4% | 91.0% |
| Intraday | 2025 | 2 | 5 | 5.8% | 91.9% |
| Intraday | 2025 | 2 | 10 | 6.0% | 92.2% |
| Intraday | 2025 | 4 | 3 | 7.0% | 91.3% |
| Intraday | 2025 | 4 | 5 | 5.2% | 92.4% |
| Intraday | 2025 | 4 | 10 | 5.9% | 92.5% |
| EOD | 2026 | 2 | 3 | 0.4% | 80.6% |
| EOD | 2026 | 2 | 5 | 0.3% | 80.5% |
| EOD | 2026 | 2 | 10 | 0.4% | 82.2% |
| EOD | 2026 | 4 | 3 | 0.3% | 80.1% |
| EOD | 2026 | 4 | 5 | 0.2% | 80.4% |
| EOD | 2026 | 4 | 10 | 0.3% | 81.6% |
| Intraday | 2026 | 2 | 3 | 7.8% | 89.5% |
| Intraday | 2026 | 2 | 5 | 8.7% | 88.7% |
| Intraday | 2026 | 2 | 10 | 9.0% | 88.8% |
| Intraday | 2026 | 4 | 3 | 6.5% | 90.6% |
| Intraday | 2026 | 4 | 5 | 6.4% | 90.9% |
| Intraday | 2026 | 4 | 10 | 6.1% | 91.7% |

## Evidence

- [Exact monthly attempts, weekly starts and nonoverlapping windows](Apex_Window_Ledger.csv)
- [Walk-forward winners and selection ranks](Earlier_Only_Selections.csv)
- [Monte Carlo results](Apex_Monte_Carlo.csv)
- [Frozen research design](Apex_Frozen_Design.json)

- [Apex EOD](https://apextraderfunding.com/help-center/eod-trailing-drawdown-accounts/eod-evaluations/)
- [Apex Intraday](https://apextraderfunding.com/help-center/evaluation-accounts/ea/intraday-trailing-drawdown-evaluations/)
- [Apex Trailing](https://apextraderfunding.com/help-center/intraday-trailing-drawdown-accounts/intraday-trailing-drawdown-explained/)
- [Apex EOD threshold](https://apextraderfunding.com/help-center/eod-trailing-drawdown-accounts/eod-drawdown-explained/)
- [Apex Timing](https://apextraderfunding.com/help-center/billing/evaluation-plan-fees-and-access-explained/)
- [Apex Fees](https://apextraderfunding.com/help-center/tradovate/tradovate-commission-instruments/)
- [Apex Position limit](https://apextraderfunding.com/help-center/additional-helpful-items/position-sizing-evaluation/)
- [Apex Manual execution](https://dashboard.apextraderfunding.com/agreement/user-agreement)
