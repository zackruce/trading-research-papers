# Split exits on the frozen NQ and gold book

Entries, position sizes, initial stops and final time exits use the original book. The first limit reduces the position at 0.75R or 1R. The remaining limit stays at the original target. Some variants move the stop to the entry price on the next minute. One-contract trades stay on the single target. NQ micro trades retain the full-size price proxy.

Retrospective qualifiers: none.

| Account | Exit | Year | Ticks | Passes | Drawdown | Expired | Unresolved | Net | PF | Fees | Slippage |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| EOD | single | 2025 | 2 | 0/12 | 1 | 11 | 0 | $2,067.32 | 1.09 | $953.68 | $1,817.00 |
| EOD | single | 2025 | 4 | 0/12 | 1 | 11 | 0 | $538.32 | 1.02 | $953.68 | $3,634.00 |
| EOD | 0.33-1.00-original | 2025 | 2 | 0/12 | 1 | 11 | 0 | $703.32 | 1.03 | $953.68 | $1,779.00 |
| EOD | 0.33-1.00-original | 2025 | 4 | 0/12 | 1 | 11 | 0 | $-862.68 | 0.96 | $953.68 | $3,566.00 |
| Intraday | single | 2025 | 2 | 0/12 | 1 | 11 | 0 | $3,971.92 | 1.15 | $522.08 | $941.00 |
| Intraday | single | 2025 | 4 | 0/12 | 1 | 11 | 0 | $3,331.92 | 1.12 | $522.08 | $1,882.00 |
| Intraday | 0.50-1.00-original | 2025 | 2 | 0/12 | 0 | 12 | 0 | $2,848.42 | 1.12 | $522.08 | $871.00 |
| Intraday | 0.50-1.00-original | 2025 | 4 | 0/12 | 0 | 12 | 0 | $2,200.42 | 1.09 | $522.08 | $1,746.00 |
| EOD | single | 2026 | 2 | 0/10 | 0 | 10 | 0 | $-1,356.06 | 0.93 | $534.56 | $1,018.00 |
| EOD | single | 2026 | 4 | 0/10 | 0 | 10 | 0 | $-2,276.06 | 0.88 | $534.56 | $2,036.00 |
| EOD | 0.33-1.00-original | 2026 | 2 | 0/10 | 0 | 10 | 0 | $-1,337.06 | 0.93 | $534.56 | $993.00 |
| EOD | 0.33-1.00-original | 2026 | 4 | 0/10 | 0 | 10 | 0 | $-2,208.06 | 0.88 | $534.56 | $1,986.00 |
| Intraday | single | 2026 | 2 | 0/10 | 1 | 9 | 0 | $2,007.14 | 1.08 | $399.36 | $731.00 |
| Intraday | single | 2026 | 4 | 0/10 | 2 | 8 | 0 | $1,476.14 | 1.06 | $399.36 | $1,462.00 |
| Intraday | 0.50-1.00-original | 2026 | 2 | 0/10 | 1 | 9 | 0 | $1,612.64 | 1.07 | $399.36 | $685.00 |
| Intraday | 0.50-1.00-original | 2026 | 4 | 0/10 | 2 | 8 | 0 | $1,167.64 | 1.05 | $399.36 | $1,370.00 |
