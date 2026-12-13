# Prior-session range forecasts for Apex position sizing

The development screen locked 2 adaptive sizing policies. Retrospective qualifiers: none.

The direction, clock, exit and contract come from the existing diversified strategy. The sizing model predicts the next scheduled holding period's price range in either direction using only the previous completed session's range and volume. The models were trained on 2020–21 and the sizing policies were selected on 2022–24.

Both books use the original full-size price proxy for micros. Reported net includes modeled slippage and Tradovate fees. The 2025 and 2026 archives have already been studied.

| Book | Account | Year | Ticks | Passes | Drawdown | Unresolved | Net | Daily profit factor | Fees | Slippage |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| fixed_risk | EOD | 2025 | 2 | 0/12 | 1 | 0 | $2,067.32 | 1.09 | $953.68 | $1,817.00 |
| fixed_risk | EOD | 2025 | 4 | 0/12 | 1 | 0 | $538.32 | 1.02 | $953.68 | $3,634.00 |
| prior_session_sizing | EOD | 2025 | 2 | 0/12 | 1 | 0 | $103.60 | 1.01 | $790.40 | $1,503.00 |
| prior_session_sizing | EOD | 2025 | 4 | 0/12 | 1 | 0 | $-1,131.40 | 0.95 | $790.40 | $3,006.00 |
| fixed_risk | Intraday | 2025 | 2 | 0/12 | 1 | 0 | $3,971.92 | 1.15 | $522.08 | $941.00 |
| fixed_risk | Intraday | 2025 | 4 | 0/12 | 1 | 0 | $3,331.92 | 1.12 | $522.08 | $1,882.00 |
| prior_session_sizing | Intraday | 2025 | 2 | 0/12 | 0 | 0 | $5,077.88 | 1.22 | $445.12 | $799.00 |
| prior_session_sizing | Intraday | 2025 | 4 | 0/12 | 0 | 0 | $4,538.88 | 1.20 | $445.12 | $1,598.00 |
| fixed_risk | EOD | 2026 | 2 | 0/10 | 0 | 0 | $-1,356.06 | 0.93 | $534.56 | $1,018.00 |
| fixed_risk | EOD | 2026 | 4 | 0/10 | 0 | 0 | $-2,276.06 | 0.88 | $534.56 | $2,036.00 |
| prior_session_sizing | EOD | 2026 | 2 | 0/10 | 0 | 0 | $-1,187.66 | 0.92 | $446.16 | $848.00 |
| prior_session_sizing | EOD | 2026 | 4 | 0/10 | 0 | 0 | $-1,949.66 | 0.88 | $446.16 | $1,696.00 |
| fixed_risk | Intraday | 2026 | 2 | 0/10 | 1 | 0 | $2,007.14 | 1.08 | $399.36 | $731.00 |
| fixed_risk | Intraday | 2026 | 4 | 0/10 | 2 | 0 | $1,476.14 | 1.06 | $399.36 | $1,462.00 |
| prior_session_sizing | Intraday | 2026 | 2 | 0/10 | 1 | 0 | $1,626.44 | 1.07 | $352.56 | $645.00 |
| prior_session_sizing | Intraday | 2026 | 4 | 0/10 | 1 | 0 | $1,164.44 | 1.05 | $352.56 | $1,290.00 |
