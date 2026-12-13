# Volume concentration across completed minutes

Compare NQ and GC continuation and fade rules when the four or eight busiest minutes account for a high or low share of reported volume in 20- or 40-minute windows. High and low are relative to the median from prior completed windows at the same market, clock and width. The total-volume control matches executable counts within each direction and uses a fixed date hash to break ties. Both arms use the same net-return direction, entry delay, brackets, risk and costs.

2 primary rules passed the development leg gate. 3 portfolios were scored and 2 account books were frozen. The checks reconciled 3,840 development leg and control metrics.

Control strata matched 48 of 48 counts, with 8,047 executable observations per arm. A session can contribute to multiple windows, clocks or control strata.

Retrospective milestone none.

| Account | Arm | Year | Ticks | Passes | Drawdown | Unresolved | Net USD | Daily PF | Fees USD | Slippage USD |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| EOD | peer | 2025 | 2 | 0/12 | 1 | 0 | 4,757.90 | 1.206 | 282.10 | 1,470.00 |
| EOD | peer | 2025 | 4 | 0/12 | 1 | 0 | 537.90 | 1.022 | 282.10 | 3,000.00 |
| EOD | own | 2025 | 2 | 0/12 | 2 | 0 | -1,807.20 | 0.959 | 502.20 | 2,710.00 |
| EOD | own | 2025 | 4 | 0/12 | 3 | 0 | -4,137.20 | 0.909 | 502.20 | 5,440.00 |
| Intraday | peer | 2025 | 2 | 0/12 | 2 | 0 | 4,757.90 | 1.206 | 282.10 | 1,470.00 |
| Intraday | peer | 2025 | 4 | 0/12 | 2 | 0 | 537.90 | 1.022 | 282.10 | 3,000.00 |
| Intraday | own | 2025 | 2 | 0/12 | 3 | 0 | -1,807.20 | 0.959 | 502.20 | 2,710.00 |
| Intraday | own | 2025 | 4 | 0/12 | 4 | 0 | -4,137.20 | 0.909 | 502.20 | 5,440.00 |
| EOD | peer | 2026 | 2 | 0/10 | 1 | 0 | 1,687.50 | 1.085 | 232.50 | 1,230.00 |
| EOD | peer | 2026 | 4 | 0/10 | 1 | 0 | -12.50 | 0.999 | 232.50 | 2,480.00 |
| EOD | own | 2026 | 2 | 0/10 | 0 | 0 | -641.70 | 0.978 | 331.70 | 1,780.00 |
| EOD | own | 2026 | 4 | 0/10 | 0 | 0 | -2,571.70 | 0.916 | 331.70 | 3,580.00 |
| Intraday | peer | 2026 | 2 | 0/10 | 1 | 0 | 1,687.50 | 1.085 | 232.50 | 1,230.00 |
| Intraday | peer | 2026 | 4 | 0/10 | 1 | 0 | -12.50 | 0.999 | 232.50 | 2,480.00 |
| Intraday | own | 2026 | 2 | 0/10 | 0 | 0 | -641.70 | 0.978 | 331.70 | 1,780.00 |
| Intraday | own | 2026 | 4 | 0/10 | 1 | 0 | -2,571.70 | 0.916 | 331.70 | 3,580.00 |
