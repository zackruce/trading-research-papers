# NQ and GC edge research

**No strategy passed the frozen selection and holdout requirements.**

## Four-timeframe study

The study tested 34 breakout and sweep-and-reclaim rules per market on 5-minute, 15-minute, 1-hour, and 4-hour bars. Some rules required agreement between the last completed 1-hour and 4-hour bars. The bars came from complete minute intervals within the actual traded contract. Signals came from closed bars and market orders waited one additional minute.

Training used 2020–22. Confirmation used 2023. Only the first confirmed recipe per market could enter the 2024 holdout.

| Market | Trigger | Rules tested | Passed training |
| --- | --- | ---: | ---: |
| NQ | 5 minutes | 10 | 0 |
| NQ | 15 minutes | 8 | 0 |
| NQ | 1 hour | 8 | 4 |
| NQ | 4 hours | 8 | 4 |
| GC | 5 minutes | 10 | 0 |
| GC | 15 minutes | 8 | 0 |
| GC | 1 hour | 8 | 0 |
| GC | 4 hours | 8 | 0 |

The NQ finalist traded a close beyond the previous twelve completed hourly bars. It finished 2024 at $970 on 454 trades at one tick of slippage per market fill, −$2,600 at two ticks, and −$9,165 at four ticks. Its base drawdown was $16,150. GC had no confirmed finalist.

The independent audit reproduced all 1,825 simulated trades across the base case, direction control and cost scenarios.

The strongest NQ 4-hour training rule received a separate 2023 diagnostic. It made $4,385 at one tick and $330 at four ticks on 199 base trades. It remained outside the locked 2024 comparison.

[2023 comparison by timeframe](mtf-v1/frame-confirmation-diagnostic.json)

[Four-timeframe plan](mtf-v1/plan.json) · [NQ detail](mtf-v1/nq-results.json) · [GC detail](mtf-v1/gc-results.json)

## Session-pattern study

The study tested opening breakouts using 30- and 60-minute ranges, with 5- or 15-minute entry bars. It also tested whether NQ’s early or full-day direction predicted its last half hour. The new archive reserves 2025 for confirming the older-data shortlist and January–October 2026 for the final test of at most one candidate per market.

| NQ rule selected for 2025 | 2020–24 trades | Net at one tick | Net at two ticks |
| --- | ---: | ---: | ---: |
| 15m breakout, 60m range, opening direction | 684 | $14,235 | $8,395 |
| 15m breakout, 30m range, opening direction | 787 | $11,600 | $1,730 |
| 5m breakout, 60m range, opening direction | 766 | $11,045 | $4,560 |

For the lead NQ rule, mark the high and low from 09:30 through 10:29 New York time. A qualifying 15-minute candle closes outside that range in the same direction as the opening-hour candle. The simulation takes the first qualifying signal of the day, waits a full minute, risks half the opening range subject to a tick minimum, uses a 1.5-to-1 target, and exits by 45 minutes. The table shows development results. GC and NQ late-session momentum produced no shortlist entries.

Both studies use one contract, $5 in round-trip fees, a one-tick limit penetration requirement, and adverse slippage on market fills. A minute reaching stop and target is scored at the stop unless an opening fill establishes the order. The model still needs separate execution verification using finer data before paper alerts.

At two ticks of slippage the lead one-contract rule averaged $12.27 per development trade. The median planned loss at its stop before fees and slippage was $1,192 and its worst closed-trade drawdown was $20,545.

### Newer-data results

Drawdown is the largest peak-to-trough drop in cumulative closed-trade P&L.

| Market | 2025 rule | Trades | Net at one tick | Net at two ticks | Drawdown at one tick | Drawdown at two ticks | 2025 gate |
| --- | --- | ---: | ---: | ---: | ---: | ---: | --- |
| NQ | 15m breakout, 60m range, opening direction | 134 | −$17,005 | −$18,135 | $25,255 | $26,085 | Failed |
| NQ | 15m breakout, 30m range, opening direction | 157 | −$13,830 | −$15,295 | $21,445 | $22,210 | Failed |
| NQ | 5m breakout, 60m range, opening direction | 151 | −$7,620 | −$8,915 | $17,670 | $17,970 | Failed |
| GC | No development finalist | — | — | — | — | — | — |

NQ had no qualifying 2025 setup, so the 2026 performance comparison stayed closed.
GC had no qualifying 2025 setup, so the 2026 performance comparison stayed closed.

[NQ recent detail](session-edge-v1/nq-results.json) · [GC recent detail](session-edge-v1/gc-results.json)

[Session study plan](session-edge-v1/plan.json) · [NQ development](session-edge-v1/nq-development.json) · [GC development](session-edge-v1/gc-development.json)
