# Apex $100K session-model research

**No locked strategy reproduced a 60% monthly evaluation pass rate.**

Scored 7,392 directional signal and contract versions. 327 single legs earned earlier-year eligibility, and 1,672 single- and multi-leg books were tried on 2022–24. The ridge models were fit on 2020–21. The 2025 and 2026 results below were reserved within this experiment. Both years appeared in previous research, so the archive is retrospective.

Methods tested trend, reversal, overnight continuation, cross-market confirmation and a small ridge regression. Each model uses only completed bars and enters after a full one-minute delay. Risk is capped before entry, with contract quantity sized using four-tick planning costs in both scenarios. Morning, afternoon and overnight legs use distinct windows, with at most three positions per session and at most one open at a time. Micros use full-size prices as proxies where used.

The research hurdle was 60% of first-of-month 30-day attempts at each cost in each recent period, at most 20% drawdown failures, zero unresolved windows, and daily profit factor of at least 1.10. A qualifying month reaches $6,000 within 30 calendar days and survives the $3,000 trailing drawdown.

| Account | Year | Compare | Slippage | Active days | Passes | Drawdown fails | Unresolved | Net | Profit factor |
|---|---:|---|---:|---:|---:|---:|---:|---:|---:|
| EOD | 2025 | locked | 2 ticks | 163 | 0/12 | 2 | 0 | $-7,361 | 0.82 |
| EOD | 2025 | locked | 4 ticks | 163 | 0/12 | 2 | 0 | $-8,688 | 0.79 |
| EOD | 2025 | first_leg | 2 ticks | 25 | 0/12 | 0 | 0 | $-3,877 | 0.46 |
| EOD | 2025 | first_leg | 4 ticks | 25 | 0/12 | 0 | 0 | $-4,170 | 0.44 |
| EOD | 2025 | simple_clock_control | 2 ticks | 222 | 2/12 | 4 | 0 | $-3,706 | 0.94 |
| EOD | 2025 | simple_clock_control | 4 ticks | 222 | 1/12 | 4 | 0 | $-7,279 | 0.89 |
| Intraday | 2025 | locked | 2 ticks | 163 | 0/12 | 2 | 0 | $-7,361 | 0.82 |
| Intraday | 2025 | locked | 4 ticks | 163 | 0/12 | 3 | 0 | $-8,688 | 0.79 |
| Intraday | 2025 | first_leg | 2 ticks | 25 | 0/12 | 0 | 0 | $-3,877 | 0.46 |
| Intraday | 2025 | first_leg | 4 ticks | 25 | 0/12 | 0 | 0 | $-4,170 | 0.44 |
| Intraday | 2025 | simple_clock_control | 2 ticks | 222 | 2/12 | 7 | 0 | $-3,706 | 0.94 |
| Intraday | 2025 | simple_clock_control | 4 ticks | 222 | 1/12 | 8 | 0 | $-7,279 | 0.89 |
| EOD | 2026 | locked | 2 ticks | 143 | 0/10 | 2 | 0 | $-1,666 | 0.95 |
| EOD | 2026 | locked | 4 ticks | 143 | 0/10 | 2 | 0 | $-2,454 | 0.93 |
| EOD | 2026 | first_leg | 2 ticks | 20 | 0/10 | 0 | 0 | $1,534 | 1.43 |
| EOD | 2026 | first_leg | 4 ticks | 20 | 0/10 | 0 | 0 | $1,408 | 1.38 |
| EOD | 2026 | simple_clock_control | 2 ticks | 190 | 0/10 | 4 | 0 | $-14,658 | 0.73 |
| EOD | 2026 | simple_clock_control | 4 ticks | 190 | 0/10 | 5 | 0 | $-17,283 | 0.69 |
| Intraday | 2026 | locked | 2 ticks | 143 | 0/10 | 3 | 0 | $-1,666 | 0.95 |
| Intraday | 2026 | locked | 4 ticks | 143 | 0/10 | 3 | 0 | $-2,454 | 0.93 |
| Intraday | 2026 | first_leg | 2 ticks | 20 | 0/10 | 0 | 0 | $1,534 | 1.43 |
| Intraday | 2026 | first_leg | 4 ticks | 20 | 0/10 | 0 | 0 | $1,408 | 1.38 |
| Intraday | 2026 | simple_clock_control | 2 ticks | 190 | 0/10 | 5 | 0 | $-14,658 | 0.73 |
| Intraday | 2026 | simple_clock_control | 4 ticks | 190 | 0/10 | 6 | 0 | $-17,283 | 0.69 |

## Locked setups

- EOD uses NQ micro proxy at 02:31 ET. peer_alignment with threshold 1, stop at 4 times the prior hour's median one-minute range, 1.5R target, 60-minute maximum hold and $450 planned risk per leg.
- EOD uses NQ micro proxy at 09:32 ET. carry_overnight with threshold 0.35, stop at 7 times the prior hour's median one-minute range, 1.5R target, 60-minute maximum hold and $450 planned risk per leg.
- EOD uses NQ micro proxy at 13:02 ET. ridge with threshold 0.05, stop at 4 times the prior hour's median one-minute range, 2.5R target, 60-minute maximum hold and $450 planned risk per leg.
- Intraday uses NQ micro proxy at 02:31 ET. peer_alignment with threshold 1, stop at 4 times the prior hour's median one-minute range, 1.5R target, 60-minute maximum hold and $450 planned risk per leg.
- Intraday uses NQ micro proxy at 09:32 ET. carry_overnight with threshold 0.35, stop at 7 times the prior hour's median one-minute range, 1.5R target, 60-minute maximum hold and $450 planned risk per leg.
- Intraday uses NQ micro proxy at 13:02 ET. ridge with threshold 0.05, stop at 4 times the prior hour's median one-minute range, 2.5R target, 60-minute maximum hold and $450 planned risk per leg.

Research basis. [Market intraday momentum](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=2440866) describes a historical equity-market pattern. [The New York Fed's 2026 follow-up](https://libertystreeteconomics.newyorkfed.org/2026/07/the-disappearing-overnight-drift/) documents how a previously observed overnight pattern weakened. The controls and recent replay test whether similar ideas survive here.

## Profitability held to the paired control

**No locked setup met the separate repeatable-profit hurdle.**

A qualifying setup had to have positive net and daily profit factor of 1.10 in both recent periods at both costs, with no uncertain fills. Whole blocks of 5, 10 or 20 consecutive sessions were drawn within each year. The family-adjusted lower bands had to be positive both in absolute dollars and relative to a simple 30-minute momentum control traded on the same schedule.

| Account | Slippage | Observed net | Adjusted net lower, 10-session blocks | Increment over control | Adjusted paired lower |
|---|---:|---:|---:|---:|---:|
| EOD | 2 ticks | $-9,027 | $-30,459 | $9,338 | $-25,272 |
| EOD | 4 ticks | $-11,142 | $-32,629 | $13,421 | $-20,607 |
| Intraday | 2 ticks | $-9,027 | $-30,459 | $9,338 | $-25,272 |
| Intraday | 4 ticks | $-11,142 | $-32,629 | $13,421 | $-20,607 |

The archived market data had been explored before this experiment. Verified positive evidence on actual execution data from a new period remains necessary.
