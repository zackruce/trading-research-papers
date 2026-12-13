# Cross-market relative volume

Compare peer and own relative volume at 10:05, 11:35 and 14:05 ET using completed 10- and 20-minute windows. Each arm requires at least 1.25 times its own market's median over the last 20 complete paired windows within 30 prior scheduled dates. Both arms use the traded market's price move and enter after a full minute. The comparison matches executable entries by clock, market, width and return magnitude and direction on 2022-24 only.

2 of 192 rules passed development. 3 portfolios were scored and 2 account books were frozen. The checks reconciled 3,840 development metrics.

24 of 24 control strata met the support and matching rules, with 1,748 executable observations per arm.

Retrospective milestone none.

Report fees and modeled slippage in USD. Trade fills are modeled at full NQ and GC size. Trade win rate uses all simulated fills in each annual group.

| Account | Arm | Year | Ticks | Passes | Profitable attempts | Drawdown | Unresolved | Net USD | Daily PF | Trade PF | Winning trades | Fees USD | Slippage USD |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| EOD | peer | 2025 | 2 | 0/12 | 0/12 | 0 | 0 | -3,835.80 | 0.000 | 0.000 | 0/9 (0.0%) | 55.80 | 360.00 |
| EOD | peer | 2025 | 4 | 0/12 | 0/12 | 0 | 0 | -4,015.80 | 0.000 | 0.000 | 0/9 (0.0%) | 55.80 | 720.00 |
| EOD | own | 2025 | 2 | 0/12 | 2/12 | 0 | 0 | -3,100.60 | 0.339 | 0.339 | 2/13 (15.4%) | 80.60 | 480.00 |
| EOD | own | 2025 | 4 | 0/12 | 2/12 | 0 | 0 | -3,320.60 | 0.323 | 0.323 | 2/13 (15.4%) | 80.60 | 960.00 |
| Intraday | peer | 2025 | 2 | 0/12 | 0/12 | 0 | 0 | -3,835.80 | 0.000 | 0.000 | 0/9 (0.0%) | 55.80 | 360.00 |
| Intraday | peer | 2025 | 4 | 0/12 | 0/12 | 0 | 0 | -4,015.80 | 0.000 | 0.000 | 0/9 (0.0%) | 55.80 | 720.00 |
| Intraday | own | 2025 | 2 | 0/12 | 2/12 | 0 | 0 | -3,100.60 | 0.339 | 0.339 | 2/13 (15.4%) | 80.60 | 480.00 |
| Intraday | own | 2025 | 4 | 0/12 | 2/12 | 0 | 0 | -3,320.60 | 0.323 | 0.323 | 2/13 (15.4%) | 80.60 | 960.00 |
| EOD | peer | 2026 | 2 | 0/10 | 2/10 | 0 | 0 | -543.40 | 0.745 | 0.745 | 2/7 (28.6%) | 43.40 | 240.00 |
| EOD | peer | 2026 | 4 | 0/10 | 2/10 | 0 | 0 | -643.40 | 0.712 | 0.712 | 2/7 (28.6%) | 43.40 | 480.00 |
| EOD | own | 2026 | 2 | 0/10 | 3/10 | 0 | 0 | -1,513.00 | 0.677 | 0.677 | 4/15 (26.7%) | 93.00 | 520.00 |
| EOD | own | 2026 | 4 | 0/10 | 3/10 | 0 | 0 | -1,733.00 | 0.647 | 0.647 | 4/15 (26.7%) | 93.00 | 1,040.00 |
| Intraday | peer | 2026 | 2 | 0/10 | 2/10 | 0 | 0 | -543.40 | 0.745 | 0.745 | 2/7 (28.6%) | 43.40 | 240.00 |
| Intraday | peer | 2026 | 4 | 0/10 | 2/10 | 0 | 0 | -643.40 | 0.712 | 0.712 | 2/7 (28.6%) | 43.40 | 480.00 |
| Intraday | own | 2026 | 2 | 0/10 | 3/10 | 0 | 0 | -1,513.00 | 0.677 | 0.677 | 4/15 (26.7%) | 93.00 | 520.00 |
| Intraday | own | 2026 | 4 | 0/10 | 3/10 | 0 | 0 | -1,733.00 | 0.647 | 0.647 | 4/15 (26.7%) | 93.00 | 1,040.00 |
