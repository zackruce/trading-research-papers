# Apex $100K session-model research

**No locked strategy reproduced a 60% monthly evaluation pass rate.**

Scored 7,392 directional signal and contract versions. 327 single legs earned earlier-year eligibility, and 19 single- and multi-leg books were tried on 2022–24. The ridge models were fit on 2020–21. The 2025 and 2026 results below were reserved within this experiment. Both years appeared in previous research, so the archive is retrospective.

Methods tested trend, reversal, overnight continuation, cross-market confirmation and a small ridge regression. Each model uses only completed bars and enters after a full one-minute delay. Risk is capped before entry, with contract quantity sized using four-tick planning costs in both scenarios. Morning, afternoon and overnight legs use distinct windows, with at most three positions per session and at most one open at a time. Micros use full-size prices as proxies where used.

The research hurdle was 60% of first-of-month 30-day attempts at each cost in each recent period, at most 20% drawdown failures, zero unresolved windows, and daily profit factor of at least 1.10. A qualifying month reaches $6,000 within 30 calendar days and survives the $3,000 trailing drawdown.

| Account | Year | Compare | Slippage | Active days | Passes | Drawdown fails | Unresolved | Net | Profit factor |
|---|---:|---|---:|---:|---:|---:|---:|---:|---:|
| EOD | 2025 | locked | 2 ticks | 132 | 0/12 | 1 | 0 | $2,453 | 1.11 |
| EOD | 2025 | locked | 4 ticks | 132 | 0/12 | 1 | 0 | $784 | 1.03 |
| EOD | 2025 | first_leg | 2 ticks | 4 | 0/12 | 0 | 0 | $386 | 1.80 |
| EOD | 2025 | first_leg | 4 ticks | 4 | 0/12 | 0 | 0 | $246 | 1.49 |
| EOD | 2025 | simple_clock_control | 2 ticks | 148 | 0/12 | 0 | 0 | $-5,935 | 0.80 |
| EOD | 2025 | simple_clock_control | 4 ticks | 148 | 0/12 | 1 | 0 | $-9,049 | 0.72 |
| Intraday | 2025 | locked | 2 ticks | 132 | 0/12 | 1 | 0 | $2,453 | 1.11 |
| Intraday | 2025 | locked | 4 ticks | 132 | 0/12 | 2 | 0 | $784 | 1.03 |
| Intraday | 2025 | first_leg | 2 ticks | 4 | 0/12 | 0 | 0 | $386 | 1.80 |
| Intraday | 2025 | first_leg | 4 ticks | 4 | 0/12 | 0 | 0 | $246 | 1.49 |
| Intraday | 2025 | simple_clock_control | 2 ticks | 148 | 0/12 | 2 | 0 | $-5,935 | 0.80 |
| Intraday | 2025 | simple_clock_control | 4 ticks | 148 | 0/12 | 2 | 0 | $-9,049 | 0.72 |
| EOD | 2026 | locked | 2 ticks | 124 | 0/10 | 0 | 0 | $-1,356 | 0.93 |
| EOD | 2026 | locked | 4 ticks | 124 | 0/10 | 0 | 0 | $-2,276 | 0.88 |
| EOD | 2026 | first_leg | 2 ticks | 0 | 0/10 | 0 | 0 | $0 | 0.00 |
| EOD | 2026 | first_leg | 4 ticks | 0 | 0/10 | 0 | 0 | $0 | 0.00 |
| EOD | 2026 | simple_clock_control | 2 ticks | 127 | 0/10 | 0 | 0 | $-3,315 | 0.84 |
| EOD | 2026 | simple_clock_control | 4 ticks | 127 | 0/10 | 0 | 0 | $-4,323 | 0.80 |
| Intraday | 2026 | locked | 2 ticks | 124 | 0/10 | 2 | 0 | $-1,356 | 0.93 |
| Intraday | 2026 | locked | 4 ticks | 124 | 0/10 | 2 | 0 | $-2,276 | 0.88 |
| Intraday | 2026 | first_leg | 2 ticks | 0 | 0/10 | 0 | 0 | $0 | 0.00 |
| Intraday | 2026 | first_leg | 4 ticks | 0 | 0/10 | 0 | 0 | $0 | 0.00 |
| Intraday | 2026 | simple_clock_control | 2 ticks | 127 | 0/10 | 1 | 0 | $-3,315 | 0.84 |
| Intraday | 2026 | simple_clock_control | 4 ticks | 127 | 0/10 | 1 | 0 | $-4,323 | 0.80 |

## Locked setups

- EOD uses GC full size at 02:31 ET. peer_alignment with threshold 1, stop at 7 times the prior hour's median one-minute range, 2.5R target, 60-minute maximum hold and $600 planned risk per leg.
- EOD uses NQ micro proxy at 08:32 ET. carry_overnight with threshold 0.35, stop at 7 times the prior hour's median one-minute range, 2.5R target, 30-minute maximum hold and $600 planned risk per leg.
- Intraday uses GC full size at 02:31 ET. peer_alignment with threshold 1, stop at 7 times the prior hour's median one-minute range, 2.5R target, 60-minute maximum hold and $600 planned risk per leg.
- Intraday uses NQ micro proxy at 08:32 ET. carry_overnight with threshold 0.35, stop at 7 times the prior hour's median one-minute range, 2.5R target, 30-minute maximum hold and $600 planned risk per leg.

Research basis. [Market intraday momentum](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=2440866) describes a historical equity-market pattern. [The New York Fed's 2026 follow-up](https://libertystreeteconomics.newyorkfed.org/2026/07/the-disappearing-overnight-drift/) documents how a previously observed overnight pattern weakened. The controls and recent replay test whether similar ideas survive here.
