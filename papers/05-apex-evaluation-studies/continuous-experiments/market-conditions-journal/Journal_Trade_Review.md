# What the market-condition filter changed

The comparison uses the earlier-frozen one-stop screen. A removed trade was executed by the original annual replay and absent from the filtered replay. An added trade was released by a change in the simulated account path. All costs are modeled USD. The last two columns are the best single 30-day attempt.

| Account | Year | Ticks | Removed wins/losses | Removed net | Added wins/losses | Added net | Fees | Slippage | Best original | Best filtered |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| EOD | 2025 | 2 | 3/3 | $401.86 | 0/0 | $0.00 | $911.04 | $1,735.00 | $3,641.80 | $3,054.88 |
| EOD | 2025 | 4 | 3/3 | $328.86 | 0/0 | $0.00 | $911.04 | $3,470.00 | $3,581.80 | $2,998.88 |
| Intraday | 2025 | 2 | 18/32 | $-2,603.20 | 0/0 | $0.00 | $334.88 | $595.00 | $3,102.68 | $2,585.42 |
| Intraday | 2025 | 4 | 18/32 | $-2,824.20 | 0/0 | $0.00 | $334.88 | $1,190.00 | $3,063.68 | $2,556.42 |
| EOD | 2026 | 2 | 3/4 | $379.72 | 0/0 | $0.00 | $501.28 | $959.00 | $1,499.42 | $1,499.42 |
| EOD | 2026 | 4 | 3/4 | $341.72 | 0/0 | $0.00 | $501.28 | $1,918.00 | $1,398.42 | $1,398.42 |
| Intraday | 2026 | 2 | 22/26 | $1,991.42 | 0/0 | $0.00 | $293.28 | $541.00 | $2,809.02 | $2,875.50 |
| Intraday | 2026 | 4 | 22/26 | $1,865.42 | 0/0 | $0.00 | $293.28 | $1,082.00 | $2,754.02 | $2,848.50 |

## Individual examples at four ticks

For each year, these are the earliest skipped winner and loser with independently verified pre-entry context and an unfiltered fill. A ratio of 1.10 means the largest adverse move among the completed minute closes was 110% of the proposed stop distance.

| Session | Market | Side | Counter-move/stop | Planned stop (ticks) | Modeled exit | Original net |
|---|---|---|---:|---:|---|---:|
| 2025-01-28 | NQ | long | 1.62 | 301 | target | $750.92 |
| 2025-01-23 | NQ | short | 1.06 | 175 | time exit | $-244.16 |
| 2026-01-05 | NQ | long | 1.58 | 263 | time exit | $241.38 |
| 2026-01-09 | NQ | short | 1.16 | 333 | stop | $-339.08 |
