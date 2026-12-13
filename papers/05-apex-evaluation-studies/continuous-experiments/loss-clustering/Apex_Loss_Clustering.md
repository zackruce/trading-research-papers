# Trading risk after consecutive losing sessions

Development locked 2 matched account comparisons. Retrospective qualifiers: none.

The frozen NQ/GC signals, brackets and clocks are shared by the fixed-risk book, the losing-session rule and the control. The control cuts risk after a closed-equity drawdown, with the same size reduction and cooldown. Its threshold was matched on development trade coverage. State uses the four-tick simulated book through the prior completed session and starts fresh each calendar year. Monthly attempts use the same simulated sizing decisions and start with separate Apex trailing limits.

NQ micro pricing uses the original full-size price proxy. Net includes commissions and modeled slippage, and profit factor uses daily net gains divided by daily net losses. The 2025 and 2026 archives have already been studied.

| Policy | Account | Year | Ticks | Passes | Drawdown | Unresolved | Net | Profit factor | Fees | Slippage |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| fixed_risk | EOD | 2025 | 2 | 0/12 | 1 | 0 | $2,067.32 | 1.091 | $953.68 | $1,817.00 |
| fixed_risk | EOD | 2025 | 4 | 0/12 | 1 | 0 | $538.32 | 1.023 | $953.68 | $3,634.00 |
| loss_streak | EOD | 2025 | 2 | 0/12 | 0 | 0 | $3,250.54 | 1.161 | $856.96 | $1,631.00 |
| loss_streak | EOD | 2025 | 4 | 0/12 | 0 | 0 | $1,875.54 | 1.091 | $856.96 | $3,262.00 |
| closed_drawdown_control | EOD | 2025 | 2 | 0/12 | 0 | 0 | $2,245.60 | 1.122 | $764.40 | $1,460.00 |
| closed_drawdown_control | EOD | 2025 | 4 | 0/12 | 0 | 0 | $1,013.60 | 1.054 | $764.40 | $2,920.00 |
| fixed_risk | Intraday | 2025 | 2 | 0/12 | 1 | 0 | $3,971.92 | 1.150 | $522.08 | $941.00 |
| fixed_risk | Intraday | 2025 | 4 | 0/12 | 1 | 0 | $3,331.92 | 1.124 | $522.08 | $1,882.00 |
| loss_streak | Intraday | 2025 | 2 | 0/12 | 0 | 0 | $-502.46 | 0.979 | $440.96 | $806.00 |
| loss_streak | Intraday | 2025 | 4 | 0/12 | 0 | 0 | $-1,049.46 | 0.957 | $440.96 | $1,612.00 |
| closed_drawdown_control | Intraday | 2025 | 2 | 0/12 | 0 | 0 | $3,032.64 | 1.162 | $347.36 | $620.00 |
| closed_drawdown_control | Intraday | 2025 | 4 | 0/12 | 0 | 0 | $2,615.64 | 1.138 | $347.36 | $1,240.00 |
| fixed_risk | EOD | 2026 | 2 | 0/10 | 0 | 0 | $-1,356.06 | 0.925 | $534.56 | $1,018.00 |
| fixed_risk | EOD | 2026 | 4 | 0/10 | 0 | 0 | $-2,276.06 | 0.878 | $534.56 | $2,036.00 |
| loss_streak | EOD | 2026 | 2 | 0/10 | 0 | 0 | $1,494.78 | 1.106 | $460.72 | $876.00 |
| loss_streak | EOD | 2026 | 4 | 0/10 | 0 | 0 | $696.78 | 1.048 | $460.72 | $1,752.00 |
| closed_drawdown_control | EOD | 2026 | 2 | 0/10 | 0 | 0 | $630.04 | 1.045 | $440.96 | $838.00 |
| closed_drawdown_control | EOD | 2026 | 4 | 0/10 | 0 | 0 | $-128.96 | 0.991 | $440.96 | $1,676.00 |
| fixed_risk | Intraday | 2026 | 2 | 0/10 | 1 | 0 | $2,007.14 | 1.077 | $399.36 | $731.00 |
| fixed_risk | Intraday | 2026 | 4 | 0/10 | 2 | 0 | $1,476.14 | 1.056 | $399.36 | $1,462.00 |
| loss_streak | Intraday | 2026 | 2 | 0/10 | 1 | 0 | $124.60 | 1.005 | $348.40 | $640.00 |
| loss_streak | Intraday | 2026 | 4 | 0/10 | 1 | 0 | $-339.40 | 0.985 | $348.40 | $1,280.00 |
| closed_drawdown_control | Intraday | 2026 | 2 | 0/10 | 0 | 0 | $-150.14 | 0.990 | $250.64 | $463.00 |
| closed_drawdown_control | Intraday | 2026 | 4 | 0/10 | 1 | 0 | $-493.14 | 0.968 | $250.64 | $926.00 |
