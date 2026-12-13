# Prior-session volatility regime study

**No prior-session volatility portfolio met the 60% target.**

The earlier-only selection considered 295 eligible legs and 921 books. A quiet regime requires the preceding complete session’s range and volume to be at most 85% and 95% of their 20-session medians. An active regime requires at least 115% and 105%, respectively. The prior session and median inputs are known before any current entry. The report compares the same locked positions with the range and volume filter disabled.

| Account | Case | Year | Slippage | Passes | Drawdown failures | Net | Daily profit factor |
|---|---|---:|---:|---:|---:|---:|---:|
| EOD | locked | 2025 | 2 ticks | 0/12 | 0 | $-1,956 | 0.79 |
| EOD | locked | 2025 | 4 ticks | 0/12 | 0 | $-2,532 | 0.74 |
| EOD | without_regime_filter | 2025 | 2 ticks | 0/12 | 2 | $-4,076 | 0.89 |
| EOD | without_regime_filter | 2025 | 4 ticks | 0/12 | 2 | $-6,561 | 0.83 |
| Intraday | locked | 2025 | 2 ticks | 0/12 | 0 | $-1,956 | 0.79 |
| Intraday | locked | 2025 | 4 ticks | 0/12 | 0 | $-2,532 | 0.74 |
| Intraday | without_regime_filter | 2025 | 2 ticks | 0/12 | 2 | $-4,076 | 0.89 |
| Intraday | without_regime_filter | 2025 | 4 ticks | 0/12 | 2 | $-6,561 | 0.83 |
| EOD | locked | 2026 | 2 ticks | 0/10 | 1 | $1,443 | 1.26 |
| EOD | locked | 2026 | 4 ticks | 0/10 | 1 | $1,070 | 1.19 |
| EOD | without_regime_filter | 2026 | 2 ticks | 0/10 | 4 | $4,627 | 1.13 |
| EOD | without_regime_filter | 2026 | 4 ticks | 0/10 | 4 | $2,621 | 1.07 |
| Intraday | locked | 2026 | 2 ticks | 0/10 | 1 | $1,443 | 1.26 |
| Intraday | locked | 2026 | 4 ticks | 0/10 | 1 | $1,070 | 1.19 |
| Intraday | without_regime_filter | 2026 | 2 ticks | 0/10 | 6 | $4,627 | 1.13 |
| Intraday | without_regime_filter | 2026 | 4 ticks | 0/10 | 6 | $2,621 | 1.07 |

Selection used 2022–24. Recent archives were inspected in prior research. Micro variants use full-size price paths as proxies. Exact rules and individual evaluation starts are included in the evidence package.
