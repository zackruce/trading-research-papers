# Passive entry on the frozen NQ and gold book

Limits rest 1, 3, or 5 minutes and require one tick of penetration. Entry-bar targets receive no fill credit. The delayed market control uses the fixed expiry clock independently of the limit outcome. NQ micros retain the original full-size price proxy.

Development comparisons totaled 156 annual account, policy and cost rows.
Frozen policies were {'EOD': None, 'Intraday': 'limit-4-5'}.
Retrospective qualifiers were none.

| Account | Order | Year | Ticks | Passes | Drawdown | Expired | Unresolved | Trades | Net USD | PF | Fees USD | Slippage USD |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Intraday | market | 2025 | 2 | 0/12 | 1 | 11 | 0 | 142 | 3,971.92 | 1.15 | 522.08 | 941.00 |
| Intraday | market | 2025 | 4 | 0/12 | 1 | 11 | 0 | 142 | 3,331.92 | 1.12 | 522.08 | 1,882.00 |
| Intraday | delayed-5 | 2025 | 2 | 0/12 | 0 | 12 | 0 | 142 | 5,851.92 | 1.23 | 522.08 | 943.00 |
| Intraday | delayed-5 | 2025 | 4 | 0/12 | 0 | 12 | 0 | 142 | 3,737.92 | 1.14 | 522.08 | 1,886.00 |
| Intraday | limit-4-5 | 2025 | 2 | 0/12 | 0 | 12 | 0 | 128 | 6,146.20 | 1.27 | 462.80 | 382.00 |
| Intraday | limit-4-5 | 2025 | 4 | 0/12 | 0 | 12 | 0 | 128 | 5,764.20 | 1.25 | 462.80 | 764.00 |
| Intraday | market | 2026 | 2 | 0/10 | 1 | 9 | 0 | 161 | 2,007.14 | 1.08 | 399.36 | 731.00 |
| Intraday | market | 2026 | 4 | 0/10 | 2 | 8 | 0 | 161 | 1,476.14 | 1.06 | 399.36 | 1,462.00 |
| Intraday | delayed-5 | 2026 | 2 | 0/10 | 2 | 8 | 0 | 161 | 1,931.14 | 1.08 | 399.36 | 746.00 |
| Intraday | delayed-5 | 2026 | 4 | 0/10 | 2 | 8 | 0 | 161 | 1,347.14 | 1.05 | 399.36 | 1,492.00 |
| Intraday | limit-4-5 | 2026 | 2 | 0/10 | 1 | 9 | 0 | 157 | 141.20 | 1.01 | 384.80 | 335.00 |
| Intraday | limit-4-5 | 2026 | 4 | 0/10 | 2 | 8 | 0 | 157 | -193.80 | 0.99 | 384.80 | 670.00 |
