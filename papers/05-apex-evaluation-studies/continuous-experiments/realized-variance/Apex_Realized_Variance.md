# Realized variance acceleration and deceleration

At 10:15, 11:45 and 14:15 ET, compare the mean squared log return of the latest 10 or 20 completed minute returns with the preceding 40 returns. The acceleration threshold is 1.5 and the deceleration threshold is two-thirds, both inclusive. The unfiltered same-clock control uses the same complete dated grid, positive prior variance requirement and recent net direction. Both arms wait a full minute before entry. Matching uses only 2022?24, separately for each variance regime. The saved width is positive for acceleration and negative for deceleration. The ledgers use peer for the variance filter and own for its unfiltered control.

3 of 384 rules passed development. 9 portfolios were scored and 2 account books were frozen. The checks reconciled 7,680 development metrics.

45 of 48 control strata met the support and matching rules, with 4,249 executable observations per arm.

Retrospective milestone none.

Report fees and modeled slippage in USD. Trade fills are modeled at full NQ and GC size. Trade win rate uses all simulated fills in each annual group.

| Account | Arm | Year | Ticks | Passes | Profitable attempts | Drawdown | Unresolved | Net USD | Daily PF | Trade PF | Winning trades | Fees USD | Slippage USD |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| EOD | peer | 2025 | 2 | 0/12 | 3/12 | 0 | 0 | -1,292.60 | 0.866 | 0.866 | 18/46 (39.1%) | 142.60 | 860.00 |
| EOD | peer | 2025 | 4 | 0/12 | 2/12 | 0 | 0 | -1,872.60 | 0.812 | 0.812 | 18/46 (39.1%) | 142.60 | 1,720.00 |
| EOD | own | 2025 | 2 | 0/12 | 4/12 | 0 | 0 | 616.40 | 1.070 | 1.055 | 25/56 (44.6%) | 173.60 | 1,000.00 |
| EOD | own | 2025 | 4 | 0/12 | 4/12 | 0 | 0 | -3.60 | 1.000 | 1.000 | 25/56 (44.6%) | 173.60 | 2,000.00 |
| Intraday | peer | 2025 | 2 | 0/12 | 3/12 | 0 | 0 | -1,292.60 | 0.866 | 0.866 | 18/46 (39.1%) | 142.60 | 860.00 |
| Intraday | peer | 2025 | 4 | 0/12 | 2/12 | 0 | 0 | -1,872.60 | 0.812 | 0.812 | 18/46 (39.1%) | 142.60 | 1,720.00 |
| Intraday | own | 2025 | 2 | 0/12 | 4/12 | 0 | 0 | 616.40 | 1.070 | 1.055 | 25/56 (44.6%) | 173.60 | 1,000.00 |
| Intraday | own | 2025 | 4 | 0/12 | 4/12 | 0 | 0 | -3.60 | 1.000 | 1.000 | 25/56 (44.6%) | 173.60 | 2,000.00 |
| EOD | peer | 2026 | 2 | 0/10 | 3/10 | 0 | 0 | -5,560.70 | 0.552 | 0.566 | 14/47 (29.8%) | 145.70 | 860.00 |
| EOD | peer | 2026 | 4 | 0/10 | 3/10 | 0 | 0 | -7,260.70 | 0.450 | 0.467 | 12/47 (25.5%) | 145.70 | 1,740.00 |
| EOD | own | 2026 | 2 | 0/10 | 3/10 | 0 | 0 | 3,057.40 | 1.397 | 1.327 | 22/46 (47.8%) | 142.60 | 780.00 |
| EOD | own | 2026 | 4 | 0/10 | 3/10 | 0 | 0 | 1,417.40 | 1.170 | 1.141 | 21/46 (45.7%) | 142.60 | 1,580.00 |
| Intraday | peer | 2026 | 2 | 0/10 | 3/10 | 0 | 0 | -5,560.70 | 0.552 | 0.566 | 14/47 (29.8%) | 145.70 | 860.00 |
| Intraday | peer | 2026 | 4 | 0/10 | 3/10 | 0 | 0 | -7,260.70 | 0.450 | 0.467 | 12/47 (25.5%) | 145.70 | 1,740.00 |
| Intraday | own | 2026 | 2 | 0/10 | 3/10 | 0 | 0 | 3,057.40 | 1.397 | 1.327 | 22/46 (47.8%) | 142.60 | 780.00 |
| Intraday | own | 2026 | 4 | 0/10 | 3/10 | 0 | 0 | 1,417.40 | 1.170 | 1.141 | 21/46 (45.7%) | 142.60 | 1,580.00 |
