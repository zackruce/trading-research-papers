# Apex $100K monthly retraining challenge

**No monthly retraining portfolio met the 60% pass gate.**

Tested 147 books in 2022–24. Each month the directional model fits on the latest 126 or 252 completed observations. A model for a given month can use previous months, including prior months from verification years, under the same predeclared update rule. Recipe, lookback, planned risk and score threshold are locked before the 2025–26 replay. Both periods appeared in prior research.

| Model | Year | Slippage | Net | Profit factor by day | Monthly passes | Drawdown fails | Unresolved |
|---|---:|---:|---:|---:|---:|---:|---:|
| EOD | 2025 | 2 ticks | $-5,753 | 0.78 | 0/12 | 2 | 0 |
| EOD | 2025 | 4 ticks | $-7,193 | 0.74 | 0/12 | 2 | 0 |
| Intraday | 2025 | 2 ticks | $-5,118 | 0.77 | 0/12 | 2 | 0 |
| Intraday | 2025 | 4 ticks | $-6,228 | 0.74 | 0/12 | 2 | 0 |
| EOD | 2026 | 2 ticks | $467 | 1.02 | 0/10 | 1 | 0 |
| EOD | 2026 | 4 ticks | $-136 | 0.99 | 0/10 | 1 | 0 |
| Intraday | 2026 | 2 ticks | $-1,063 | 0.94 | 0/10 | 1 | 0 |
| Intraday | 2026 | 4 ticks | $-1,440 | 0.92 | 0/10 | 1 | 0 |

## Selected rules

- EOD uses NQ micro proxy at 08:32 ET. Fit over 252 completed observations. Threshold 0.18, stop 4 times the prior hour's median minute range, target 2.5R and $600 planned risk.
- EOD uses NQ micro proxy at 15:32 ET. Fit over 126 completed observations. Threshold 0.18, stop 7 times the prior hour's median minute range, target 1.5R and $600 planned risk.
- Intraday uses NQ micro proxy at 08:32 ET. Fit over 252 completed observations. Threshold 0.18, stop 4 times the prior hour's median minute range, target 2.5R and $600 planned risk.
