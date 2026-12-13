# Prior cash-session high-low order and next-session drift

Compare the order in which the previous complete 09:30-16:00 ET cash session first reached its high and low. The primary arm requires the last extreme to align with the prior 15- or 30-minute closing move. The control requires the opposite order. Both arms follow or fade that closing move at 09:40, 11:20 or 14:05 ET after a full minute of latency. Match on the full prior range and closing move magnitude.

Use the immediately preceding scheduled weekday. Strictly require a complete prior cash grid and an unchanged dated contract through entry. Same-minute first extremes are ambiguous and excluded from selection. Tied extremes retain their first occurrence.

1 of 192 primary rules passed development. 3 portfolios were scored and 2 account books were frozen. The checks reconciled 3,840 development metrics.

24 of 24 control strata met the support and matching rules, with 3,048 executable observations per arm.

The 2018-19 and 2022-24 journal records 200,752 executable paths, including skipped entries at the same stops, targets and holding periods. The reference rows retain first high and low clocks and full range, closing move, missing grids and rolls. Join the journal by year, day, market, clock and width. Review rows group wins, losses, flats, ambiguity, exit reasons and net after costs. Exit codes 1 through 6 are stop, gap through stop, target, time limit, missing minute and incomplete path or contract change. Trade fills use full-size NQ or GC.

Retrospective fills with journal context 580.

Retrospective milestone none.

Report fees and modeled slippage in USD. Trade fills are modeled at full NQ and GC size. Trade win rate uses all simulated fills in each annual group.

| Account | Arm | Year | Ticks | Passes | Profitable attempts | Drawdown | Unresolved | Net USD | Daily PF | Trade PF | Winning trades | Fees USD | Slippage USD |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| EOD | peer | 2025 | 2 | 0/12 (0.0%) | 4/12 (33.3%) | 0 | 0 | -137.30 | 0.983 | 0.983 | 12/33 (36.4%) | 102.30 | 580.00 |
| EOD | peer | 2025 | 4 | 0/12 (0.0%) | 4/12 (33.3%) | 0 | 0 | -447.30 | 0.945 | 0.945 | 12/33 (36.4%) | 102.30 | 1,160.00 |
| EOD | own | 2025 | 2 | 0/12 (0.0%) | 5/12 (41.7%) | 0 | 0 | -2,850.90 | 0.739 | 0.739 | 11/39 (28.2%) | 120.90 | 680.00 |
| EOD | own | 2025 | 4 | 0/12 (0.0%) | 5/12 (41.7%) | 0 | 0 | -3,170.90 | 0.718 | 0.718 | 11/39 (28.2%) | 120.90 | 1,360.00 |
| Intraday | peer | 2025 | 2 | 0/12 (0.0%) | 4/12 (33.3%) | 0 | 0 | -137.30 | 0.983 | 0.983 | 12/33 (36.4%) | 102.30 | 580.00 |
| Intraday | peer | 2025 | 4 | 0/12 (0.0%) | 4/12 (33.3%) | 0 | 0 | -447.30 | 0.945 | 0.945 | 12/33 (36.4%) | 102.30 | 1,160.00 |
| Intraday | own | 2025 | 2 | 0/12 (0.0%) | 5/12 (41.7%) | 0 | 0 | -2,850.90 | 0.739 | 0.739 | 11/39 (28.2%) | 120.90 | 680.00 |
| Intraday | own | 2025 | 4 | 0/12 (0.0%) | 5/12 (41.7%) | 0 | 0 | -3,170.90 | 0.718 | 0.718 | 11/39 (28.2%) | 120.90 | 1,360.00 |
| EOD | peer | 2026 | 2 | 0/10 (0.0%) | 6/10 (60.0%) | 0 | 0 | 1,569.60 | 1.181 | 1.181 | 13/34 (38.2%) | 105.40 | 560.00 |
| EOD | peer | 2026 | 4 | 0/10 (0.0%) | 6/10 (60.0%) | 0 | 0 | 1,339.60 | 1.151 | 1.151 | 13/34 (38.2%) | 105.40 | 1,120.00 |
| EOD | own | 2026 | 2 | 0/10 (0.0%) | 4/10 (40.0%) | 0 | 0 | 2,729.10 | 1.287 | 1.287 | 16/39 (41.0%) | 120.90 | 630.00 |
| EOD | own | 2026 | 4 | 0/10 (0.0%) | 4/10 (40.0%) | 0 | 0 | 2,479.10 | 1.255 | 1.255 | 16/39 (41.0%) | 120.90 | 1,260.00 |
| Intraday | peer | 2026 | 2 | 0/10 (0.0%) | 6/10 (60.0%) | 0 | 0 | 1,569.60 | 1.181 | 1.181 | 13/34 (38.2%) | 105.40 | 560.00 |
| Intraday | peer | 2026 | 4 | 0/10 (0.0%) | 6/10 (60.0%) | 0 | 0 | 1,339.60 | 1.151 | 1.151 | 13/34 (38.2%) | 105.40 | 1,120.00 |
| Intraday | own | 2026 | 2 | 0/10 (0.0%) | 4/10 (40.0%) | 0 | 0 | 2,729.10 | 1.287 | 1.287 | 16/39 (41.0%) | 120.90 | 630.00 |
| Intraday | own | 2026 | 4 | 0/10 (0.0%) | 4/10 (40.0%) | 0 | 0 | 2,479.10 | 1.255 | 1.255 | 16/39 (41.0%) | 120.90 | 1,260.00 |
