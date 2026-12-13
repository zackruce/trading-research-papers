# Cross-market directional impulse ordering

Allow only synchronized completed 20- or 40-minute windows with the same nonzero open-to-close direction on NQ and GC. Identify the first largest directional minute in each market, using the opening price as the first baseline and then close to close. Compare whether the other market's impulse printed earlier or later. Simultaneous impulses are excluded. Both arms follow or fade the common direction after one minute.

Match market, clock, width, direction and separate power-of-two buckets for both net moves. Use exact dated-contract grids and reject adverse coverage at entry.

1 of 192 primary rules passed development. 3 portfolios were scored and 2 account books were frozen. The checks reconciled 3,840 development metrics.

24 of 24 control strata met the support and matching rules, with 1,268 executable observations per arm.

The 2018-19 and 2022-24 journal records 102,432 executable paths, including skipped entries at the same stops, targets and holding periods. The reference rows retain both market windows, impulse clocks and signed moves, missing grids and rolls. Join the journal by year, day, market, clock and width. Review rows group wins, losses, flats, ambiguity, exit reasons and net after costs. Exit codes 1 through 6 are stop, gap through stop, target, time limit, missing minute and incomplete path or contract change. Trade fills use full-size NQ or GC.

Retrospective fills with journal context 144.

Retrospective milestone none.

Report fees and modeled slippage in USD. Trade fills are modeled at full NQ and GC size. Trade win rate uses all simulated fills in each annual group.

| Account | Arm | Year | Ticks | Passes | Profitable attempts | Drawdown | Unresolved | Net USD | Daily PF | Trade PF | Winning trades | Fees USD | Slippage USD |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| EOD | peer | 2025 | 2 | 0/12 (0.0%) | 5/12 (41.7%) | 0 | 0 | 1,462.10 | 1.885 | 1.885 | 5/9 (55.6%) | 27.90 | 150.00 |
| EOD | peer | 2025 | 4 | 0/12 (0.0%) | 5/12 (41.7%) | 0 | 0 | 1,382.10 | 1.817 | 1.817 | 5/9 (55.6%) | 27.90 | 300.00 |
| EOD | own | 2025 | 2 | 0/12 (0.0%) | 3/12 (25.0%) | 0 | 0 | -821.00 | 0.689 | 0.689 | 3/10 (30.0%) | 31.00 | 180.00 |
| EOD | own | 2025 | 4 | 0/12 (0.0%) | 3/12 (25.0%) | 0 | 0 | -921.00 | 0.662 | 0.662 | 3/10 (30.0%) | 31.00 | 360.00 |
| Intraday | peer | 2025 | 2 | 0/12 (0.0%) | 5/12 (41.7%) | 0 | 0 | 1,462.10 | 1.885 | 1.885 | 5/9 (55.6%) | 27.90 | 150.00 |
| Intraday | peer | 2025 | 4 | 0/12 (0.0%) | 5/12 (41.7%) | 0 | 0 | 1,382.10 | 1.817 | 1.817 | 5/9 (55.6%) | 27.90 | 300.00 |
| Intraday | own | 2025 | 2 | 0/12 (0.0%) | 3/12 (25.0%) | 0 | 0 | -821.00 | 0.689 | 0.689 | 3/10 (30.0%) | 31.00 | 180.00 |
| Intraday | own | 2025 | 4 | 0/12 (0.0%) | 3/12 (25.0%) | 0 | 0 | -921.00 | 0.662 | 0.662 | 3/10 (30.0%) | 31.00 | 360.00 |
| EOD | peer | 2026 | 2 | 0/10 (0.0%) | 1/10 (10.0%) | 0 | 0 | 262.10 | 1.123 | 1.123 | 3/9 (33.3%) | 27.90 | 150.00 |
| EOD | peer | 2026 | 4 | 0/10 (0.0%) | 1/10 (10.0%) | 0 | 0 | 192.10 | 1.087 | 1.087 | 3/9 (33.3%) | 27.90 | 300.00 |
| EOD | own | 2026 | 2 | 0/10 (0.0%) | 0/10 (0.0%) | 0 | 0 | -3,304.80 | 0.000 | 0.000 | 0/8 (0.0%) | 24.80 | 160.00 |
| EOD | own | 2026 | 4 | 0/10 (0.0%) | 0/10 (0.0%) | 0 | 0 | -3,384.80 | 0.000 | 0.000 | 0/8 (0.0%) | 24.80 | 320.00 |
| Intraday | peer | 2026 | 2 | 0/10 (0.0%) | 1/10 (10.0%) | 0 | 0 | 262.10 | 1.123 | 1.123 | 3/9 (33.3%) | 27.90 | 150.00 |
| Intraday | peer | 2026 | 4 | 0/10 (0.0%) | 1/10 (10.0%) | 0 | 0 | 192.10 | 1.087 | 1.087 | 3/9 (33.3%) | 27.90 | 300.00 |
| Intraday | own | 2026 | 2 | 0/10 (0.0%) | 0/10 (0.0%) | 0 | 0 | -3,304.80 | 0.000 | 0.000 | 0/8 (0.0%) | 24.80 | 160.00 |
| Intraday | own | 2026 | 4 | 0/10 (0.0%) | 0/10 (0.0%) | 0 | 0 | -3,384.80 | 0.000 | 0.000 | 0/8 (0.0%) | 24.80 | 320.00 |
