# Prior cash opening gap fill and next-session drift

Compare filled and unfilled prior-session gaps with an unfiltered prior-gap control. The prior gap is the 09:30 ET open less the preceding scheduled 15:59 close. The minimum gap is 40 NQ ticks or 20 GC ticks. A gap is filled when the prior session high or low reaches that close. Both preceding scheduled cash sessions must have exact minute coverage. The traded session requires a complete grid through entry and an unchanged dated contract across all three dates. The first two scheduled dates of each year are reserved for reference warmup.

At 09:50, 11:20 and 14:05 ET, compare the current 09:30 open with the last completed close and follow or fade the resulting direction at the next minute's open. Match the control on market, decision clock, prior gap direction and size, and current return direction and size using only 2022-24. The ledgers use peer for the prior gap-state filter and own for the unfiltered control.

1 of 192 rules passed development. 3 portfolios were scored and 2 account books were frozen. The checks reconciled 3,840 development metrics.

24 of 24 control strata met the support and matching rules, with 3,434 executable observations per arm.

Retrospective milestone none.

Report fees and modeled slippage in USD. Trade fills are modeled at full NQ and GC size. Trade win rate uses all simulated fills in each annual group.

| Account | Arm | Year | Ticks | Passes | Profitable attempts | Drawdown | Unresolved | Net USD | Daily PF | Trade PF | Winning trades | Fees USD | Slippage USD |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| EOD | peer | 2025 | 2 | 0/12 | 3/12 | 0 | 0 | -6,309.10 | 0.583 | 0.583 | 21/61 (34.4%) | 189.10 | 1,150.00 |
| EOD | peer | 2025 | 4 | 0/12 | 3/12 | 0 | 0 | -7,039.10 | 0.549 | 0.549 | 20/61 (32.8%) | 189.10 | 2,300.00 |
| EOD | own | 2025 | 2 | 0/12 | 4/12 | 0 | 0 | -3,898.10 | 0.686 | 0.686 | 18/51 (35.3%) | 158.10 | 940.00 |
| EOD | own | 2025 | 4 | 0/12 | 4/12 | 0 | 0 | -4,993.10 | 0.622 | 0.622 | 17/51 (33.3%) | 158.10 | 1,880.00 |
| Intraday | peer | 2025 | 2 | 0/12 | 3/12 | 1 | 0 | -6,309.10 | 0.583 | 0.583 | 21/61 (34.4%) | 189.10 | 1,150.00 |
| Intraday | peer | 2025 | 4 | 0/12 | 3/12 | 1 | 0 | -7,039.10 | 0.549 | 0.549 | 20/61 (32.8%) | 189.10 | 2,300.00 |
| Intraday | own | 2025 | 2 | 0/12 | 4/12 | 0 | 0 | -3,898.10 | 0.686 | 0.686 | 18/51 (35.3%) | 158.10 | 940.00 |
| Intraday | own | 2025 | 4 | 0/12 | 4/12 | 0 | 0 | -4,993.10 | 0.622 | 0.622 | 17/51 (33.3%) | 158.10 | 1,880.00 |
| EOD | peer | 2026 | 2 | 0/10 | 6/10 | 0 | 0 | 2,182.20 | 1.272 | 1.272 | 18/38 (47.4%) | 117.80 | 660.00 |
| EOD | peer | 2026 | 4 | 0/10 | 5/10 | 0 | 0 | 1,812.20 | 1.220 | 1.220 | 18/38 (47.4%) | 117.80 | 1,320.00 |
| EOD | own | 2026 | 2 | 0/10 | 6/10 | 0 | 0 | 2,442.20 | 1.289 | 1.289 | 17/38 (44.7%) | 117.80 | 640.00 |
| EOD | own | 2026 | 4 | 0/10 | 6/10 | 0 | 0 | 2,122.20 | 1.245 | 1.245 | 17/38 (44.7%) | 117.80 | 1,280.00 |
| Intraday | peer | 2026 | 2 | 0/10 | 6/10 | 0 | 0 | 2,182.20 | 1.272 | 1.272 | 18/38 (47.4%) | 117.80 | 660.00 |
| Intraday | peer | 2026 | 4 | 0/10 | 5/10 | 0 | 0 | 1,812.20 | 1.220 | 1.220 | 18/38 (47.4%) | 117.80 | 1,320.00 |
| Intraday | own | 2026 | 2 | 0/10 | 6/10 | 0 | 0 | 2,442.20 | 1.289 | 1.289 | 17/38 (44.7%) | 117.80 | 640.00 |
| Intraday | own | 2026 | 4 | 0/10 | 6/10 | 0 | 0 | 2,122.20 | 1.245 | 1.245 | 17/38 (44.7%) | 117.80 | 1,280.00 |
