# Mixed NQ and gold execution win rates

Reconciled 24 scenarios, 264 monthly account attempts and 3,636 modeled trade rows from the frozen audit.
Trade win rate is the share of executed trades with positive net P&L after modeled costs. Break-even trades stay in the denominator.
Trade counts reflect the annual strategy replay with the original daily loss filter. The monthly accounts reset at each attempt and stop at a terminal result.
Annual net is the strategy replay total. A profitable attempt still needs to reach $6,000 within 30 calendar days and satisfy the replay rules to count as a pass.
2026 covers January through October. Micro fills use full-size contract prices as a proxy.

| Year | Delay in minutes | Ticks per market fill | Trade wins | Win rate | Profitable attempts | Apex passes | Drawdown breaches | Annual net |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 2025 | 1 | 2 | 62/142 | 43.7% | 7/12 | 0/12 | 1 | $3,971.92 |
| 2025 | 1 | 4 | 62/142 | 43.7% | 6/12 | 0/12 | 1 | $3,331.92 |
| 2025 | 1 | 6 | 62/142 | 43.7% | 6/12 | 0/12 | 1 | $2,691.92 |
| 2025 | 1 | 8 | 62/142 | 43.7% | 6/12 | 0/12 | 1 | $2,051.92 |
| 2025 | 2 | 2 | 60/142 | 42.3% | 5/12 | 0/12 | 0 | $1,628.42 |
| 2025 | 2 | 4 | 60/142 | 42.3% | 5/12 | 0/12 | 0 | $832.42 |
| 2025 | 2 | 6 | 60/142 | 42.3% | 4/12 | 0/12 | 0 | $-56.58 |
| 2025 | 2 | 8 | 58/142 | 40.8% | 4/12 | 0/12 | 1 | $-735.58 |
| 2025 | 4 | 2 | 63/142 | 44.4% | 4/12 | 0/12 | 0 | $3,562.42 |
| 2025 | 4 | 4 | 62/142 | 43.7% | 4/12 | 0/12 | 0 | $2,028.42 |
| 2025 | 4 | 6 | 61/142 | 43.0% | 4/12 | 0/12 | 0 | $1,372.42 |
| 2025 | 4 | 8 | 60/142 | 42.3% | 4/12 | 0/12 | 0 | $716.42 |
| 2026 | 1 | 2 | 73/161 | 45.3% | 5/10 | 0/10 | 1 | $2,007.14 |
| 2026 | 1 | 4 | 72/161 | 44.7% | 5/10 | 0/10 | 2 | $1,476.14 |
| 2026 | 1 | 6 | 70/161 | 43.5% | 5/10 | 0/10 | 3 | $498.14 |
| 2026 | 1 | 8 | 68/161 | 42.2% | 5/10 | 0/10 | 3 | $-569.86 |
| 2026 | 2 | 2 | 79/161 | 49.1% | 7/10 | 0/10 | 2 | $8,119.14 |
| 2026 | 2 | 4 | 79/161 | 49.1% | 7/10 | 0/10 | 2 | $7,543.14 |
| 2026 | 2 | 6 | 79/161 | 49.1% | 7/10 | 0/10 | 2 | $7,007.14 |
| 2026 | 2 | 8 | 78/161 | 48.4% | 7/10 | 0/10 | 2 | $6,471.14 |
| 2026 | 4 | 2 | 75/161 | 46.6% | 6/10 | 0/10 | 2 | $2,665.64 |
| 2026 | 4 | 4 | 75/161 | 46.6% | 6/10 | 0/10 | 2 | $2,033.64 |
| 2026 | 4 | 6 | 73/161 | 45.3% | 5/10 | 0/10 | 2 | $1,021.64 |
| 2026 | 4 | 8 | 73/161 | 45.3% | 5/10 | 0/10 | 2 | $475.64 |
