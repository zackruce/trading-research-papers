# Fixed 2-to-1 Nasdaq-100 and gold futures search

**No strategy passed. The 2026 holdout stayed untouched.**

The development search ran 1,152 variants across NQ and GC. It covered 5-minute, 15-minute, hourly and 4-hour triggers across breakout, sweep/reclaim, trend pullback and range snapback signals. Every trade had a target set at twice the stop distance, with one simulated contract, $5 in round-trip fees, and one, two or four ticks of adverse slippage per market fill. A limit target required one tick of penetration. Time exits, fees and the actual entry and exit prices determined realized payoff.

| 2020-24 search | Variants | Positive net at 2 ticks | Cleared development gate |
| --- | ---: | ---: | ---: |
| NQ | 576 | 145 | 14 |
| GC | 576 | 20 | 0 |

The development gate required at least 200 trades with at least 25 per year, positive results at two ticks in four of five years, positive pooled results at four ticks and at most 1% inferred gap exits. One rule per market could advance, ranked by net return in initial stop-risk units per session. The separate 2025 screening result is preliminary because previous 2025 results informed the decision to launch this search.

## NQ finalist

Trade the first eligible signal of the day after a completed 4-hour bar closes beyond the prior four completed 4-hour bars. Take the breakout direction. Enter one minute after the signal bar closes, stop at half the median range of the preceding 14 bars with a 12-tick minimum, target 2x the stop distance, and exit within three hours or by 16:00 New York time. In 2020-24 it made $48,280 on 727 trades at two ticks. 

| 2025 result | Trades | Win rate | Realized average win / loss | Net | Max drawdown |
| --- | ---: | ---: | ---: | ---: | ---: |
| 1 tick(s) | 147 | 37.4% | 1.40:1 | -$14,830 | $22,380 |
| 2 tick(s) | 147 | 36.1% | 1.44:1 | -$18,820 | $22,970 |
| 4 tick(s) | 147 | 35.4% | 1.42:1 | -$22,700 | $24,535 |

## Gold development lead

The highest-ranked GC rule was a 4-hour range snapback. At two ticks it won 55.7% of 61 trades and made $10,745 from 2020-24. Its realized payoff was 1.48:1. It failed the minimum trade count, so it did not advance to 2025.

Execution cross-check: 56,214 simulated trade outcomes agreed in net P&L, stop-risk units and gap flags with the existing scalar simulator adapted to the same brackets and time limits. This checks the two implementations against one another on minute bars. Actual bid/ask fills were outside this study.

[Frozen plan](plan.json) | [2025 and holdout decisions](results.json) | [NQ development](nq-development.json) | [GC development](gc-development.json)
