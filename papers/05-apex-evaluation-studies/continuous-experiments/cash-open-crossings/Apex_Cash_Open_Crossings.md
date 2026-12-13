# Repeated crossings of the cash opening print

At 10:30, 11:30 and 14:00 ET, compare the last six or twelve completed five-minute closes with the 09:30 opening print. A close equal to the open does not reset the prior side. Count crossings only when the next nonzero side changes. The primary arm requires two or more crossings and the control requires zero. One crossing stays in the journal. The final close must be at least 20 NQ ticks or 10 GC ticks from the open. Entry follows a full pause minute on the same dated contract. Both arms can follow or fade the final side.

1 of 192 primary rules passed development. 3 portfolios were scored and 2 account books were frozen. The checks reconciled 3,840 development metrics.

10 of 24 control strata met the support and matching rules, with 536 executable observations per arm.

The separate journal replayed 33,424 fixed-bracket paths in 2022-24. It includes executable skips due to crossing count, displacement or matching and shows each modeled win, loss, flat or unresolved exit, with costs and same-bar ambiguity. Join paths to references using year, day, market, clock, width and arm. The review groups outcomes by year, market, rule, trade direction policy, cost and match decision.

In the ledgers, peer means repeated crossings and own means zero crossings. The journal uses numeric minutes after midnight ET for crossing closes. Its exit codes are 1 for a stop, 2 for a gap through the stop, 3 for a target, 4 for the time limit, 5 for a missing minute and 6 for an incomplete path or contract change.

Retrospective milestone none.

Report fees and modeled slippage in USD. Trade fills are modeled at full NQ and GC size. Trade win rate uses all simulated fills in each annual group.

| Account | Arm | Year | Ticks | Passes | Profitable attempts | Drawdown | Unresolved | Net USD | Daily PF | Trade PF | Winning trades | Fees USD | Slippage USD |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| EOD | peer | 2025 | 2 | 0/12 (0.0%) | 5/12 (41.7%) | 0 | 0 | 1,795.10 | 1.256 | 1.256 | 12/29 (41.4%) | 89.90 | 470.00 |
| EOD | peer | 2025 | 4 | 0/12 (0.0%) | 5/12 (41.7%) | 0 | 0 | 1,605.10 | 1.223 | 1.223 | 12/29 (41.4%) | 89.90 | 940.00 |
| EOD | own | 2025 | 2 | 0/12 (0.0%) | 3/12 (25.0%) | 0 | 0 | 104.90 | 1.021 | 1.021 | 8/21 (38.1%) | 65.10 | 360.00 |
| EOD | own | 2025 | 4 | 0/12 (0.0%) | 2/12 (16.7%) | 0 | 0 | -895.10 | 0.842 | 0.842 | 6/21 (28.6%) | 65.10 | 720.00 |
| Intraday | peer | 2025 | 2 | 0/12 (0.0%) | 5/12 (41.7%) | 0 | 0 | 1,795.10 | 1.256 | 1.256 | 12/29 (41.4%) | 89.90 | 470.00 |
| Intraday | peer | 2025 | 4 | 0/12 (0.0%) | 5/12 (41.7%) | 0 | 0 | 1,605.10 | 1.223 | 1.223 | 12/29 (41.4%) | 89.90 | 940.00 |
| Intraday | own | 2025 | 2 | 0/12 (0.0%) | 3/12 (25.0%) | 0 | 0 | 104.90 | 1.021 | 1.021 | 8/21 (38.1%) | 65.10 | 360.00 |
| Intraday | own | 2025 | 4 | 0/12 (0.0%) | 2/12 (16.7%) | 0 | 0 | -895.10 | 0.842 | 0.842 | 6/21 (28.6%) | 65.10 | 720.00 |
| EOD | peer | 2026 | 2 | 0/10 (0.0%) | 7/10 (70.0%) | 0 | 0 | 2,185.60 | 1.378 | 1.378 | 10/24 (41.7%) | 74.40 | 380.00 |
| EOD | peer | 2026 | 4 | 0/10 (0.0%) | 6/10 (60.0%) | 0 | 0 | 825.60 | 1.130 | 1.130 | 9/24 (37.5%) | 74.40 | 780.00 |
| EOD | own | 2026 | 2 | 0/10 (0.0%) | 1/10 (10.0%) | 0 | 0 | -2,124.10 | 0.429 | 0.429 | 2/11 (18.2%) | 34.10 | 200.00 |
| EOD | own | 2026 | 4 | 0/10 (0.0%) | 1/10 (10.0%) | 0 | 0 | -2,214.10 | 0.419 | 0.419 | 2/11 (18.2%) | 34.10 | 400.00 |
| Intraday | peer | 2026 | 2 | 0/10 (0.0%) | 7/10 (70.0%) | 0 | 0 | 2,185.60 | 1.378 | 1.378 | 10/24 (41.7%) | 74.40 | 380.00 |
| Intraday | peer | 2026 | 4 | 0/10 (0.0%) | 6/10 (60.0%) | 0 | 0 | 825.60 | 1.130 | 1.130 | 9/24 (37.5%) | 74.40 | 780.00 |
| Intraday | own | 2026 | 2 | 0/10 (0.0%) | 1/10 (10.0%) | 0 | 0 | -2,124.10 | 0.429 | 0.429 | 2/11 (18.2%) | 34.10 | 200.00 |
| Intraday | own | 2026 | 4 | 0/10 (0.0%) | 1/10 (10.0%) | 0 | 0 | -2,214.10 | 0.419 | 0.419 | 2/11 (18.2%) | 34.10 | 400.00 |
