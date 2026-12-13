# Apex $100K session-model research

**No locked strategy reproduced a 60% monthly evaluation pass rate.**

Scored 7,392 directional signal and contract versions. 327 single legs earned earlier-year eligibility, and 264 single- and multi-leg books were tried on 2022–24. The ridge models were fit on 2020–21. The 2025 and 2026 results below were reserved within this experiment. Both years appeared in previous research, so the archive is retrospective.

Methods tested trend, reversal, overnight continuation, cross-market confirmation and a small ridge regression. Each model uses only completed bars and enters after a full one-minute delay. Risk is capped before entry, with contract quantity sized using four-tick planning costs in both scenarios. Morning, afternoon and overnight legs use distinct windows, with at most three positions per session and at most one open at a time. Micros use full-size prices as proxies where used.

The research hurdle was 60% of first-of-month 30-day attempts at each cost in each recent period, at most 20% drawdown failures, zero unresolved windows, and daily profit factor of at least 1.10. A qualifying month reaches $6,000 within 30 calendar days and survives the $3,000 trailing drawdown.

| Account | Year | Compare | Slippage | Active days | Passes | Drawdown fails | Unresolved | Net | Profit factor |
|---|---:|---|---:|---:|---:|---:|---:|---:|---:|
| EOD | 2025 | locked | 2 ticks | 129 | 0/12 | 1 | 0 | $2,067 | 1.09 |
| EOD | 2025 | locked | 4 ticks | 129 | 0/12 | 1 | 0 | $538 | 1.02 |
| EOD | 2025 | first_leg | 2 ticks | 0 | 0/12 | 0 | 0 | $0 | 0.00 |
| EOD | 2025 | first_leg | 4 ticks | 0 | 0/12 | 0 | 0 | $0 | 0.00 |
| EOD | 2025 | simple_clock_control | 2 ticks | 141 | 0/12 | 1 | 0 | $-3,050 | 0.88 |
| EOD | 2025 | simple_clock_control | 4 ticks | 141 | 0/12 | 1 | 0 | $-4,973 | 0.82 |
| Intraday | 2025 | locked | 2 ticks | 136 | 0/12 | 1 | 0 | $3,972 | 1.15 |
| Intraday | 2025 | locked | 4 ticks | 136 | 0/12 | 1 | 0 | $3,332 | 1.12 |
| Intraday | 2025 | first_leg | 2 ticks | 0 | 0/12 | 0 | 0 | $0 | 0.00 |
| Intraday | 2025 | first_leg | 4 ticks | 0 | 0/12 | 0 | 0 | $0 | 0.00 |
| Intraday | 2025 | simple_clock_control | 2 ticks | 198 | 0/12 | 2 | 0 | $6,618 | 1.17 |
| Intraday | 2025 | simple_clock_control | 4 ticks | 198 | 0/12 | 2 | 0 | $5,064 | 1.13 |
| EOD | 2026 | locked | 2 ticks | 124 | 0/10 | 0 | 0 | $-1,356 | 0.93 |
| EOD | 2026 | locked | 4 ticks | 124 | 0/10 | 0 | 0 | $-2,276 | 0.88 |
| EOD | 2026 | first_leg | 2 ticks | 0 | 0/10 | 0 | 0 | $0 | 0.00 |
| EOD | 2026 | first_leg | 4 ticks | 0 | 0/10 | 0 | 0 | $0 | 0.00 |
| EOD | 2026 | simple_clock_control | 2 ticks | 127 | 0/10 | 0 | 0 | $-3,315 | 0.84 |
| EOD | 2026 | simple_clock_control | 4 ticks | 127 | 0/10 | 0 | 0 | $-4,323 | 0.80 |
| Intraday | 2026 | locked | 2 ticks | 141 | 0/10 | 1 | 0 | $2,007 | 1.08 |
| Intraday | 2026 | locked | 4 ticks | 141 | 0/10 | 2 | 0 | $1,476 | 1.06 |
| Intraday | 2026 | first_leg | 2 ticks | 0 | 0/10 | 0 | 0 | $0 | 0.00 |
| Intraday | 2026 | first_leg | 4 ticks | 0 | 0/10 | 0 | 0 | $0 | 0.00 |
| Intraday | 2026 | simple_clock_control | 2 ticks | 185 | 0/10 | 4 | 0 | $-4,629 | 0.88 |
| Intraday | 2026 | simple_clock_control | 4 ticks | 185 | 0/10 | 4 | 0 | $-5,914 | 0.85 |

## Locked setups

- EOD uses GC full size at 02:31 ET. peer_alignment with threshold 1, stop at 7 times the prior hour's median one-minute range, 2.5R target, 60-minute maximum hold and $300 planned risk per leg.
- EOD uses NQ micro proxy at 08:32 ET. carry_overnight with threshold 0.35, stop at 7 times the prior hour's median one-minute range, 2.5R target, 30-minute maximum hold and $600 planned risk per leg.
- Intraday uses GC full size at 02:31 ET. peer_alignment with threshold 1, stop at 7 times the prior hour's median one-minute range, 2.5R target, 60-minute maximum hold and $300 planned risk per leg.
- Intraday uses NQ micro proxy at 09:47 ET. ridge with threshold 0.05, stop at 7 times the prior hour's median one-minute range, 2.5R target, 60-minute maximum hold and $450 planned risk per leg.
- Intraday uses NQ micro proxy at 15:32 ET. ridge with threshold 0.18, stop at 7 times the prior hour's median one-minute range, 1.5R target, 30-minute maximum hold and $600 planned risk per leg.

Research basis. [Market intraday momentum](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=2440866) describes a historical equity-market pattern. [The New York Fed's 2026 follow-up](https://libertystreeteconomics.newyorkfed.org/2026/07/the-disappearing-overnight-drift/) documents how a previously observed overnight pattern weakened. The controls and recent replay test whether similar ideas survive here.
