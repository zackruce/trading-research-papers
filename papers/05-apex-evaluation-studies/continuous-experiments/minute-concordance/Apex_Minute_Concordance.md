# Cross-market minute direction agreement

At 10:00, 11:30 and 14:00 ET, compare the signs of synchronized NQ and GC close-to-close returns over 10 and 20 completed minutes. Ignore pairs with a zero return and require at least half the window to have nonzero returns in both markets. Agreement needs at least two-thirds of those pairs to have the same sign. Disagreement needs at most one-third. The trade follows or fades its own market's net direction one full minute after the decision. The unfiltered control uses the same grids, coverage and own return. It is matched by clock, window, direction and magnitude on 2022-24 only. The ledgers use peer for the agreement screen and own for the control.

3 of 384 rules passed development. 3 portfolios were scored and 2 account books were frozen. The checks reconciled 7,680 development metrics.

36 of 48 control strata met the support and matching rules, with 2,861 executable observations per arm.

Retrospective milestone none.

Report fees and modeled slippage in USD. Trade fills are modeled at full NQ and GC size. Trade win rate uses all simulated fills in each annual group.

| Account | Arm | Year | Ticks | Passes | Profitable attempts | Drawdown | Unresolved | Net USD | Daily PF | Trade PF | Winning trades | Fees USD | Slippage USD |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| EOD | peer | 2025 | 2 | 0/12 | 0/12 | 0 | 0 | -6,025.40 | 0.116 | 0.116 | 1/17 (5.9%) | 105.40 | 660.00 |
| EOD | peer | 2025 | 4 | 0/12 | 0/12 | 0 | 0 | -6,345.40 | 0.111 | 0.111 | 1/17 (5.9%) | 105.40 | 1,320.00 |
| EOD | own | 2025 | 2 | 0/12 | 4/12 | 0 | 0 | -2,850.20 | 0.582 | 0.582 | 5/21 (23.8%) | 130.20 | 740.00 |
| EOD | own | 2025 | 4 | 0/12 | 4/12 | 0 | 0 | -3,170.20 | 0.556 | 0.556 | 5/21 (23.8%) | 130.20 | 1,480.00 |
| Intraday | peer | 2025 | 2 | 0/12 | 0/12 | 0 | 0 | -6,025.40 | 0.116 | 0.116 | 1/17 (5.9%) | 105.40 | 660.00 |
| Intraday | peer | 2025 | 4 | 0/12 | 0/12 | 0 | 0 | -6,345.40 | 0.111 | 0.111 | 1/17 (5.9%) | 105.40 | 1,320.00 |
| Intraday | own | 2025 | 2 | 0/12 | 4/12 | 0 | 0 | -2,850.20 | 0.582 | 0.582 | 5/21 (23.8%) | 130.20 | 740.00 |
| Intraday | own | 2025 | 4 | 0/12 | 4/12 | 0 | 0 | -3,170.20 | 0.556 | 0.556 | 5/21 (23.8%) | 130.20 | 1,480.00 |
| EOD | peer | 2026 | 2 | 0/10 | 2/10 | 0 | 0 | -6,377.00 | 0.466 | 0.466 | 7/35 (20.0%) | 217.00 | 1,260.00 |
| EOD | peer | 2026 | 4 | 0/10 | 1/10 | 0 | 0 | -8,177.00 | 0.368 | 0.368 | 6/35 (17.1%) | 217.00 | 2,560.00 |
| EOD | own | 2026 | 2 | 0/10 | 1/10 | 0 | 0 | -3,042.00 | 0.207 | 0.207 | 1/10 (10.0%) | 62.00 | 380.00 |
| EOD | own | 2026 | 4 | 0/10 | 1/10 | 0 | 0 | -3,222.00 | 0.198 | 0.198 | 1/10 (10.0%) | 62.00 | 760.00 |
| Intraday | peer | 2026 | 2 | 0/10 | 2/10 | 0 | 0 | -6,377.00 | 0.466 | 0.466 | 7/35 (20.0%) | 217.00 | 1,260.00 |
| Intraday | peer | 2026 | 4 | 0/10 | 1/10 | 0 | 0 | -8,177.00 | 0.368 | 0.368 | 6/35 (17.1%) | 217.00 | 2,560.00 |
| Intraday | own | 2026 | 2 | 0/10 | 1/10 | 0 | 0 | -3,042.00 | 0.207 | 0.207 | 1/10 (10.0%) | 62.00 | 380.00 |
| Intraday | own | 2026 | 4 | 0/10 | 1/10 | 0 | 0 | -3,222.00 | 0.198 | 0.198 | 1/10 (10.0%) | 62.00 | 760.00 |
