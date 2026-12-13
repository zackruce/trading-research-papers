# Prior-session NQ and gold return correlation

The original market-entry book trades only on sessions selected by the locked correlation regime. The matched-coverage control uses realized volatility from the same past sessions. The unfiltered control uses the original book. All use the original micro price proxies and fixed costs.

Development rows totaled 156. Frozen policies were {'EOD': 'corr-10-low', 'Intraday': 'corr-40-high'}.
Retrospective qualifiers were none.

| Account | Filter | Year | Cost ticks | Passed | Drawdown | Unresolved | Net USD | PF | Fees USD | Slip USD |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| EOD | market | 2025 | 2 | 0/12 | 1 | 0 | 2,067.32 | 1.09 | 953.68 | 1,817.00 |
| EOD | market | 2025 | 4 | 0/12 | 1 | 0 | 538.32 | 1.02 | 953.68 | 3,634.00 |
| EOD | corr-10-low | 2025 | 2 | 0/12 | 0 | 0 | -1,266.94 | 0.84 | 245.44 | 472.00 |
| EOD | corr-10-low | 2025 | 4 | 0/12 | 0 | 0 | -1,651.94 | 0.79 | 245.44 | 944.00 |
| EOD | vol-10-low | 2025 | 2 | 0/12 | 0 | 0 | -1,671.54 | 0.80 | 391.04 | 741.00 |
| EOD | vol-10-low | 2025 | 4 | 0/12 | 0 | 0 | -2,277.54 | 0.73 | 391.04 | 1,482.00 |
| Intraday | market | 2025 | 2 | 0/12 | 1 | 0 | 3,971.92 | 1.15 | 522.08 | 941.00 |
| Intraday | market | 2025 | 4 | 0/12 | 1 | 0 | 3,331.92 | 1.12 | 522.08 | 1,882.00 |
| Intraday | corr-40-high | 2025 | 2 | 0/12 | 0 | 0 | -2,560.42 | 0.21 | 49.92 | 96.00 |
| Intraday | corr-40-high | 2025 | 4 | 0/12 | 0 | 0 | -2,618.42 | 0.20 | 49.92 | 192.00 |
| Intraday | vol-40-high | 2025 | 2 | 0/12 | 0 | 0 | -2,718.84 | 0.35 | 47.84 | 92.00 |
| Intraday | vol-40-high | 2025 | 4 | 0/12 | 0 | 0 | -2,784.84 | 0.34 | 47.84 | 184.00 |
| EOD | market | 2026 | 2 | 0/10 | 0 | 0 | -1,356.06 | 0.93 | 534.56 | 1,018.00 |
| EOD | market | 2026 | 4 | 0/10 | 0 | 0 | -2,276.06 | 0.88 | 534.56 | 2,036.00 |
| EOD | corr-10-low | 2026 | 2 | 0/10 | 0 | 0 | -65.36 | 0.96 | 35.36 | 68.00 |
| EOD | corr-10-low | 2026 | 4 | 0/10 | 0 | 0 | -127.36 | 0.93 | 35.36 | 136.00 |
| EOD | vol-10-low | 2026 | 2 | 0/10 | 0 | 0 | -2,803.96 | 0.05 | 50.96 | 98.00 |
| EOD | vol-10-low | 2026 | 4 | 0/10 | 0 | 0 | -2,884.96 | 0.04 | 50.96 | 196.00 |
| Intraday | market | 2026 | 2 | 0/10 | 1 | 0 | 2,007.14 | 1.08 | 399.36 | 731.00 |
| Intraday | market | 2026 | 4 | 0/10 | 2 | 0 | 1,476.14 | 1.06 | 399.36 | 1,462.00 |
| Intraday | corr-40-high | 2026 | 2 | 0/10 | 1 | 0 | -102.18 | 0.99 | 173.68 | 323.00 |
| Intraday | corr-40-high | 2026 | 4 | 0/10 | 2 | 0 | -340.18 | 0.98 | 173.68 | 646.00 |
| Intraday | vol-40-high | 2026 | 2 | 0/10 | 1 | 0 | 847.28 | 1.11 | 96.72 | 182.00 |
| Intraday | vol-40-high | 2026 | 4 | 0/10 | 1 | 0 | 706.28 | 1.09 | 96.72 | 364.00 |
