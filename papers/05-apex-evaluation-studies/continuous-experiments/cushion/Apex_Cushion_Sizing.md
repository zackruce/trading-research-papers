# Multi-leg Apex account-cushion sizing

Positions use only the account equity and peak observed before placing each new order. Planning uses four-tick costs for both scenarios. Each session also has a cap on the sum of planned stop losses. The policy stops entering once the closed balance reaches $6,000, subject to evaluation review.

| Account | Year | Cost | Passes | Drawdowns | Expiries | Unresolved | Average terminal P&L |
|---|---:|---:|---:|---:|---:|---:|---:|
| EOD | 2025 | 2 ticks | 0/12 | 0 | 12 | 0 | $345 |
| EOD | 2025 | 4 ticks | 0/12 | 0 | 12 | 0 | $228 |
| Intraday | 2025 | 2 ticks | 0/12 | 0 | 12 | 0 | $366 |
| Intraday | 2025 | 4 ticks | 0/12 | 0 | 12 | 0 | $244 |
| EOD | 2026 | 2 ticks | 0/10 | 0 | 10 | 0 | $-117 |
| EOD | 2026 | 4 ticks | 0/10 | 0 | 10 | 0 | $-197 |
| Intraday | 2026 | 2 ticks | 0/10 | 0 | 10 | 0 | $-31 |
| Intraday | 2026 | 4 ticks | 0/10 | 0 | 10 | 0 | $-112 |

Any pass-gate hit still needs the independent execution and profitability checks before promotion.
