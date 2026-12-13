# One-minute cross-market return lead

At 10:15 and 11:45 ET, measure both Pearson correlations on the same interior traded-market minutes from complete 20- and 40-minute return windows. Pair them with the peer's preceding minute for peer lead and following minute for traded-market lead. Both must be defined. The primary requires peer lead of at least 0.15 and a margin of 0.10 or more. The control applies the same thresholds to traded-market lead.

Follow or fade the traded market's nonzero window move after one full minute. Match market, clock, window, traded market move direction and power-of-two tick bucket, peer endpoint sign and the stronger correlation's 0.20-wide bucket.

2 of 128 primary rules passed development. 3 portfolios were scored and 2 account books were frozen. The checks reconciled 2,560 development metrics.

9 of 16 control strata met the support and matching rules, with 376 executable observations per arm.

The 2018-19 and 2022-24 journal records 145,824 executable paths, including skips at the same full-size brackets and costs. It retains both lead correlations and the peer endpoint direction. Exit codes 1 through 6 are stop, gap through stop, target, time limit, missing minute and incomplete path or contract change.

Retrospective fills with journal context 156.

Retrospective milestone none.

Report fees and modeled slippage in USD. Trade fills are modeled at full NQ and GC size. Trade win rate uses all simulated fills in each annual group.

| Account | Arm | Year | Ticks | Passes | Profitable attempts | Drawdown | Unresolved | Net USD | Daily PF | Trade PF | Winning trades | Fees USD | Slippage USD |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| EOD | peer | 2025 | 2 | 0/12 (0.0%) | 1/12 (8.3%) | 0 | 0 | -1,247.90 | 0.358 | 0.358 | 3/9 (33.3%) | 27.90 | 180.00 |
| EOD | peer | 2025 | 4 | 0/12 (0.0%) | 1/12 (8.3%) | 0 | 0 | -1,387.90 | 0.314 | 0.314 | 3/9 (33.3%) | 27.90 | 360.00 |
| EOD | own | 2025 | 2 | 0/12 (0.0%) | 3/12 (25.0%) | 0 | 0 | -1,361.00 | 0.494 | 0.494 | 3/10 (30.0%) | 31.00 | 190.00 |
| EOD | own | 2025 | 4 | 0/12 (0.0%) | 2/12 (16.7%) | 0 | 0 | -1,481.00 | 0.468 | 0.468 | 2/10 (20.0%) | 31.00 | 380.00 |
| Intraday | peer | 2025 | 2 | 0/12 (0.0%) | 1/12 (8.3%) | 0 | 0 | -1,247.90 | 0.358 | 0.358 | 3/9 (33.3%) | 27.90 | 180.00 |
| Intraday | peer | 2025 | 4 | 0/12 (0.0%) | 1/12 (8.3%) | 0 | 0 | -1,387.90 | 0.314 | 0.314 | 3/9 (33.3%) | 27.90 | 360.00 |
| Intraday | own | 2025 | 2 | 0/12 (0.0%) | 3/12 (25.0%) | 0 | 0 | -1,361.00 | 0.494 | 0.494 | 3/10 (30.0%) | 31.00 | 190.00 |
| Intraday | own | 2025 | 4 | 0/12 (0.0%) | 2/12 (16.7%) | 0 | 0 | -1,481.00 | 0.468 | 0.468 | 2/10 (20.0%) | 31.00 | 380.00 |
| EOD | peer | 2026 | 2 | 0/10 (0.0%) | 4/10 (40.0%) | 0 | 0 | -502.20 | 0.848 | 0.848 | 4/12 (33.3%) | 37.20 | 210.00 |
| EOD | peer | 2026 | 4 | 0/10 (0.0%) | 4/10 (40.0%) | 0 | 0 | -602.20 | 0.822 | 0.822 | 4/12 (33.3%) | 37.20 | 420.00 |
| EOD | own | 2026 | 2 | 0/10 (0.0%) | 1/10 (10.0%) | 0 | 0 | -2,449.80 | 0.097 | 0.097 | 1/8 (12.5%) | 24.80 | 160.00 |
| EOD | own | 2026 | 4 | 0/10 (0.0%) | 1/10 (10.0%) | 0 | 0 | -2,549.80 | 0.087 | 0.087 | 1/8 (12.5%) | 24.80 | 320.00 |
| Intraday | peer | 2026 | 2 | 0/10 (0.0%) | 4/10 (40.0%) | 0 | 0 | -502.20 | 0.848 | 0.848 | 4/12 (33.3%) | 37.20 | 210.00 |
| Intraday | peer | 2026 | 4 | 0/10 (0.0%) | 4/10 (40.0%) | 0 | 0 | -602.20 | 0.822 | 0.822 | 4/12 (33.3%) | 37.20 | 420.00 |
| Intraday | own | 2026 | 2 | 0/10 (0.0%) | 1/10 (10.0%) | 0 | 0 | -2,449.80 | 0.097 | 0.097 | 1/8 (12.5%) | 24.80 | 160.00 |
| Intraday | own | 2026 | 4 | 0/10 (0.0%) | 1/10 (10.0%) | 0 | 0 | -2,549.80 | 0.087 | 0.087 | 1/8 (12.5%) | 24.80 | 320.00 |
