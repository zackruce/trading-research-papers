# Failed opening breakout on Nasdaq-100 and gold futures

**No variant qualified. All eight variants lost money after costs in 2020-24.**

The study marked the first 30 or 60 minutes from 09:30 ET for NQ and 08:20 ET for GC. A complete 5- or 15-minute bar had to open inside or on the range and close outside it. If the next complete bar closed strictly back inside, the simulation traded toward the range after one full minute. Each variant took at most one trade a day.

| Market | Trigger | Opening range | Trades | Net at one tick | Net at two ticks |
| --- | ---: | ---: | ---: | ---: | ---: |
| NQ | 5 min | 30 min | 463 | -$28,555 | -$31,990 |
| NQ | 5 min | 60 min | 322 | -$36,890 | -$39,840 |
| NQ | 15 min | 30 min | 310 | -$9,440 | -$11,810 |
| NQ | 15 min | 60 min | 230 | -$23,255 | -$25,320 |
| GC | 5 min | 30 min | 505 | -$11,235 | -$20,445 |
| GC | 5 min | 60 min | 423 | -$5,825 | -$13,575 |
| GC | 15 min | 30 min | 318 | -$7,090 | -$11,550 |
| GC | 15 min | 60 min | 248 | -$9,590 | -$14,710 |

Results are for one contract per trade, a $5 round-trip fee, and one or two ticks of adverse slippage per market fill. The stop was half the opening range subject to a minimum, the target was 1.5 times the stop distance, and trades exited within 45 minutes.

No variant advanced to the 2025 screen. The January-October 2026 holdout stayed untouched.

[Frozen rules](plan.json) | [Year-by-year results](results.json)
