# Filter later trades using completed earlier legs

The gate observes only completed earlier trades and keeps the existing bracket, schedule and size. The matched control uses completed 30-minute prices from the earlier leg's market. Original micro fills use full-size price proxies.

Retrospective qualifiers: none.

| Account | Rule | Year | Ticks | Passes | Drawdown | Expired | Unresolved | Net | PF | Fees | Slippage | Filtered |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| EOD | single | 2025 | 2 | 0/12 | 1 | 11 | 0 | $2,067.32 | 1.09 | $953.68 | $1,817.00 | 0 |
| EOD | single | 2025 | 4 | 0/12 | 1 | 11 | 0 | $538.32 | 1.02 | $953.68 | $3,634.00 | 0 |
| EOD | realized/require/-1/0.50 | 2025 | 2 | 0/12 | 1 | 11 | 0 | $2,067.32 | 1.09 | $953.68 | $1,817.00 | 0 |
| EOD | realized/require/-1/0.50 | 2025 | 4 | 0/12 | 1 | 11 | 0 | $538.32 | 1.02 | $953.68 | $3,634.00 | 0 |
| EOD | market_30m/block/+1/0.50 | 2025 | 2 | 0/12 | 1 | 11 | 0 | $2,067.32 | 1.09 | $953.68 | $1,817.00 | 0 |
| EOD | market_30m/block/+1/0.50 | 2025 | 4 | 0/12 | 1 | 11 | 0 | $538.32 | 1.02 | $953.68 | $3,634.00 | 0 |
| Intraday | single | 2025 | 2 | 0/12 | 1 | 11 | 0 | $3,971.92 | 1.15 | $522.08 | $941.00 | 0 |
| Intraday | single | 2025 | 4 | 0/12 | 1 | 11 | 0 | $3,331.92 | 1.12 | $522.08 | $1,882.00 | 0 |
| Intraday | realized/require/+1/1.00 | 2025 | 2 | 0/12 | 1 | 11 | 0 | $4,614.12 | 1.18 | $490.88 | $881.00 | 5 |
| Intraday | realized/require/+1/1.00 | 2025 | 4 | 0/12 | 1 | 11 | 0 | $4,022.12 | 1.16 | $490.88 | $1,762.00 | 5 |
| Intraday | market_30m/require/-1/0.50 | 2025 | 2 | 0/12 | 1 | 11 | 0 | $3,511.64 | 1.13 | $503.36 | $905.00 | 3 |
| Intraday | market_30m/require/-1/0.50 | 2025 | 4 | 0/12 | 1 | 11 | 0 | $2,907.64 | 1.11 | $503.36 | $1,810.00 | 3 |
| EOD | single | 2026 | 2 | 0/10 | 0 | 10 | 0 | $-1,356.06 | 0.93 | $534.56 | $1,018.00 | 0 |
| EOD | single | 2026 | 4 | 0/10 | 0 | 10 | 0 | $-2,276.06 | 0.88 | $534.56 | $2,036.00 | 0 |
| EOD | realized/require/-1/0.50 | 2026 | 2 | 0/10 | 0 | 10 | 0 | $-1,356.06 | 0.93 | $534.56 | $1,018.00 | 0 |
| EOD | realized/require/-1/0.50 | 2026 | 4 | 0/10 | 0 | 10 | 0 | $-2,276.06 | 0.88 | $534.56 | $2,036.00 | 0 |
| EOD | market_30m/block/+1/0.50 | 2026 | 2 | 0/10 | 0 | 10 | 0 | $-1,356.06 | 0.93 | $534.56 | $1,018.00 | 0 |
| EOD | market_30m/block/+1/0.50 | 2026 | 4 | 0/10 | 0 | 10 | 0 | $-2,276.06 | 0.88 | $534.56 | $2,036.00 | 0 |
| Intraday | single | 2026 | 2 | 0/10 | 1 | 9 | 0 | $2,007.14 | 1.08 | $399.36 | $731.00 | 0 |
| Intraday | single | 2026 | 4 | 0/10 | 2 | 8 | 0 | $1,476.14 | 1.06 | $399.36 | $1,462.00 | 0 |
| Intraday | realized/require/+1/1.00 | 2026 | 2 | 0/10 | 1 | 9 | 0 | $1,758.26 | 1.07 | $344.24 | $627.00 | 16 |
| Intraday | realized/require/+1/1.00 | 2026 | 4 | 0/10 | 1 | 9 | 0 | $1,321.26 | 1.05 | $344.24 | $1,254.00 | 16 |
| Intraday | market_30m/require/-1/0.50 | 2026 | 2 | 0/10 | 1 | 9 | 0 | $1,759.70 | 1.07 | $358.80 | $655.00 | 11 |
| Intraday | market_30m/require/-1/0.50 | 2026 | 4 | 0/10 | 2 | 8 | 0 | $1,291.70 | 1.05 | $358.80 | $1,310.00 | 11 |
