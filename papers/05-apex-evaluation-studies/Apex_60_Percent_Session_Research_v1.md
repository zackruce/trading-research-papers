# Apex $100K session-model research

**No locked strategy reproduced a 60% monthly evaluation pass rate.**

Scored 7,392 directional signal and contract versions. 330 single legs earned earlier-year eligibility, and 1,672 single- and multi-leg books were tried on 2022–24. The ridge models were fit on 2020–21. The 2025 and 2026 results below were reserved within this experiment. Both years appeared in previous research, so the archive is retrospective.

Methods tested trend, reversal, overnight continuation, cross-market confirmation and a small ridge regression. Each model uses only completed bars. Risk is capped before entry, with contract quantity sized using four-tick planning costs in both scenarios. Morning, afternoon and overnight legs use distinct windows, with at most three positions per session and at most one open at a time. Micros use full-size prices as proxies where used.

The research hurdle was 60% of first-of-month 30-day attempts at each cost in each recent period, at most 20% drawdown failures, zero unresolved windows, and profit factor of at least 1.10. A qualifying month reaches $6,000 within 30 calendar days and survives the $3,000 trailing drawdown.

| Account | Year | Compare | Slippage | Active days | Passes | Drawdown fails | Unresolved | Net | Profit factor |
|---|---:|---|---:|---:|---:|---:|---:|---:|---:|
| EOD | 2025 | locked | 2 ticks | 146 | 1/12 | 4 | 0 | $-798 | 0.98 |
| EOD | 2025 | locked | 4 ticks | 146 | 1/12 | 5 | 0 | $-4,072 | 0.90 |
| EOD | 2025 | first_leg | 2 ticks | 129 | 0/12 | 2 | 0 | $-708 | 0.98 |
| EOD | 2025 | first_leg | 4 ticks | 129 | 0/12 | 2 | 0 | $-3,678 | 0.89 |
| EOD | 2025 | simple_clock_control | 2 ticks | 193 | 1/12 | 6 | 0 | $-8,308 | 0.87 |
| EOD | 2025 | simple_clock_control | 4 ticks | 193 | 1/12 | 7 | 0 | $-12,855 | 0.80 |
| Intraday | 2025 | locked | 2 ticks | 146 | 1/12 | 5 | 0 | $-798 | 0.98 |
| Intraday | 2025 | locked | 4 ticks | 146 | 1/12 | 6 | 0 | $-4,072 | 0.90 |
| Intraday | 2025 | first_leg | 2 ticks | 129 | 0/12 | 3 | 0 | $-708 | 0.98 |
| Intraday | 2025 | first_leg | 4 ticks | 129 | 0/12 | 3 | 0 | $-3,678 | 0.89 |
| Intraday | 2025 | simple_clock_control | 2 ticks | 193 | 1/12 | 8 | 0 | $-8,308 | 0.87 |
| Intraday | 2025 | simple_clock_control | 4 ticks | 193 | 1/12 | 8 | 0 | $-12,855 | 0.80 |
| EOD | 2026 | locked | 2 ticks | 133 | 0/10 | 2 | 0 | $-2,559 | 0.92 |
| EOD | 2026 | locked | 4 ticks | 133 | 0/10 | 2 | 0 | $-3,489 | 0.89 |
| EOD | 2026 | first_leg | 2 ticks | 124 | 0/10 | 1 | 0 | $743 | 1.03 |
| EOD | 2026 | first_leg | 4 ticks | 124 | 0/10 | 1 | 0 | $-45 | 1.00 |
| EOD | 2026 | simple_clock_control | 2 ticks | 173 | 0/10 | 5 | 0 | $-19,990 | 0.64 |
| EOD | 2026 | simple_clock_control | 4 ticks | 173 | 0/10 | 5 | 0 | $-21,877 | 0.62 |
| Intraday | 2026 | locked | 2 ticks | 133 | 0/10 | 3 | 0 | $-2,559 | 0.92 |
| Intraday | 2026 | locked | 4 ticks | 133 | 0/10 | 3 | 0 | $-3,489 | 0.89 |
| Intraday | 2026 | first_leg | 2 ticks | 124 | 0/10 | 1 | 0 | $743 | 1.03 |
| Intraday | 2026 | first_leg | 4 ticks | 124 | 0/10 | 1 | 0 | $-45 | 1.00 |
| Intraday | 2026 | simple_clock_control | 2 ticks | 173 | 0/10 | 7 | 0 | $-19,990 | 0.64 |
| Intraday | 2026 | simple_clock_control | 4 ticks | 173 | 0/10 | 7 | 0 | $-21,877 | 0.62 |

## Locked setups

- EOD uses NQ micro proxy at 08:31 ET. carry_overnight with threshold 0.35, stop at 7 times the prior hour's median one-minute range, 2.5R target, 60-minute maximum hold and $600 planned risk per leg.
- EOD uses NQ micro proxy at 13:01 ET. fade15 with threshold 1, stop at 4 times the prior hour's median one-minute range, 2.5R target, 60-minute maximum hold and $600 planned risk per leg.
- Intraday uses NQ micro proxy at 08:31 ET. carry_overnight with threshold 0.35, stop at 7 times the prior hour's median one-minute range, 2.5R target, 60-minute maximum hold and $600 planned risk per leg.
- Intraday uses NQ micro proxy at 13:01 ET. fade15 with threshold 1, stop at 4 times the prior hour's median one-minute range, 2.5R target, 60-minute maximum hold and $600 planned risk per leg.

Research basis. [Market intraday momentum](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=2440866) describes a historical equity-market pattern. [The New York Fed's 2026 follow-up](https://libertystreeteconomics.newyorkfed.org/2026/07/the-disappearing-overnight-drift/) documents how a previously observed overnight pattern weakened. The controls and recent replay test whether similar ideas survive here.
