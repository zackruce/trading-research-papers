# Signed minute volume versus unweighted minute direction count

At 10:10, 11:40 and 14:10 ET, compare two measures over 10 or 20 completed close-to-close returns. The primary rule assigns each return-ending minute's reported volume to the sign of its price change and divides by total window volume. The control gives each minute equal weight. Unchanged closes contribute zero to either numerator and stay in both denominators. Each arm requires an imbalance of at least one third in either direction. The strategies follow or fade their market's net return one full minute after the decision. Match by market, clock, width, imbalance sign, net direction and magnitude on 2022-24. The volume measure is an aggregate minute-price proxy for direction. The ledgers use peer for the volume-weighted arm and own for the count arm.

1 of 384 rules passed development. 3 portfolios were scored and 2 account books were frozen. The checks reconciled 7,680 development metrics.

24 of 48 control strata met the support and matching rules, with 1,550 executable observations per arm.

Retrospective milestone none.

Report fees and modeled slippage in USD. Trade fills are modeled at full NQ and GC size. Trade win rate uses all simulated fills in each annual group.

| Account | Arm | Year | Ticks | Passes | Profitable attempts | Drawdown | Unresolved | Net USD | Daily PF | Trade PF | Winning trades | Fees USD | Slippage USD |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| EOD | peer | 2025 | 2 | 0/12 (0.0%) | 5/12 (41.7%) | 0 | 0 | 3,278.40 | 1.378 | 1.378 | 15/36 (41.7%) | 111.60 | 570.00 |
| EOD | peer | 2025 | 4 | 0/12 (0.0%) | 5/12 (41.7%) | 0 | 0 | 1,848.40 | 1.199 | 1.199 | 14/36 (38.9%) | 111.60 | 1,160.00 |
| EOD | own | 2025 | 2 | 0/12 (0.0%) | 6/12 (50.0%) | 0 | 0 | 2,289.80 | 1.219 | 1.219 | 16/42 (38.1%) | 130.20 | 680.00 |
| EOD | own | 2025 | 4 | 0/12 (0.0%) | 5/12 (41.7%) | 0 | 0 | 799.80 | 1.072 | 1.072 | 15/42 (35.7%) | 130.20 | 1,380.00 |
| Intraday | peer | 2025 | 2 | 0/12 (0.0%) | 5/12 (41.7%) | 0 | 0 | 3,278.40 | 1.378 | 1.378 | 15/36 (41.7%) | 111.60 | 570.00 |
| Intraday | peer | 2025 | 4 | 0/12 (0.0%) | 5/12 (41.7%) | 0 | 0 | 1,848.40 | 1.199 | 1.199 | 14/36 (38.9%) | 111.60 | 1,160.00 |
| Intraday | own | 2025 | 2 | 0/12 (0.0%) | 6/12 (50.0%) | 0 | 0 | 2,289.80 | 1.219 | 1.219 | 16/42 (38.1%) | 130.20 | 680.00 |
| Intraday | own | 2025 | 4 | 0/12 (0.0%) | 5/12 (41.7%) | 0 | 0 | 799.80 | 1.072 | 1.072 | 15/42 (35.7%) | 130.20 | 1,380.00 |
| EOD | peer | 2026 | 2 | 0/10 (0.0%) | 2/10 (20.0%) | 0 | 0 | -2,212.00 | 0.643 | 0.643 | 5/20 (25.0%) | 62.00 | 350.00 |
| EOD | peer | 2026 | 4 | 0/10 (0.0%) | 2/10 (20.0%) | 0 | 0 | -2,362.00 | 0.628 | 0.628 | 5/20 (25.0%) | 62.00 | 700.00 |
| EOD | own | 2026 | 2 | 0/10 (0.0%) | 4/10 (40.0%) | 0 | 0 | 149.40 | 1.021 | 1.021 | 9/26 (34.6%) | 80.60 | 430.00 |
| EOD | own | 2026 | 4 | 0/10 (0.0%) | 3/10 (30.0%) | 0 | 0 | -1,240.60 | 0.837 | 0.837 | 8/26 (30.8%) | 80.60 | 880.00 |
| Intraday | peer | 2026 | 2 | 0/10 (0.0%) | 2/10 (20.0%) | 0 | 0 | -2,212.00 | 0.643 | 0.643 | 5/20 (25.0%) | 62.00 | 350.00 |
| Intraday | peer | 2026 | 4 | 0/10 (0.0%) | 2/10 (20.0%) | 0 | 0 | -2,362.00 | 0.628 | 0.628 | 5/20 (25.0%) | 62.00 | 700.00 |
| Intraday | own | 2026 | 2 | 0/10 (0.0%) | 4/10 (40.0%) | 0 | 0 | 149.40 | 1.021 | 1.021 | 9/26 (34.6%) | 80.60 | 430.00 |
| Intraday | own | 2026 | 4 | 0/10 (0.0%) | 3/10 (30.0%) | 0 | 0 | -1,240.60 | 0.837 | 0.837 | 8/26 (30.8%) | 80.60 | 880.00 |
