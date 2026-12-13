# Year-by-year ICT, price action and volume research

**No rule cleared the promotion gate. The strongest 2025 lead was a 5-minute NQ breakout aligned with the 4-hour and 1-hour trend.**

The archive contains 4,626,534 selected-contract CME minute bars with matched minute volume, covering 2020 through October 2026. The same tape supplied 1m, 5m, 15m, 1h and 4h bars. The study tested 6,144 configurations across NQ and GC. Entries used 1m, 5m, 15m or 1h triggers. Context used completed 4h and 1h bars, with 15m and 5m confirmation in the strictest short-trigger combinations. Unfiltered rules were kept as a separate comparison. The signal catalog and look-ahead controls are in the frozen specification.

Twelve defined patterns covered prior-session and opening-range sweeps, opening breakouts, sweeps with confirmed structure shifts, fair-value-gap retests with or without a prior shift, order-block retests, range breakouts, inside bars, trend pullbacks, approximate VWAP reclaims and relative-volume breakouts. Targets were 1.25R, 2R, 3R, or a fixed higher-timeframe level with one to four estimated R of room. R is the initial stop distance. A strategy was allowed only one trade per session in its specified window.

## Year-by-year results with higher-timeframe context required

Each ranked rule used the prior two or three complete years only. 2020 and 2021 supplied warm-up data. The number of configurations that were profitable at two ticks on at least 20 trades within each warm-up year is descriptive and serves only to show coverage. Different winners can be selected in later years.

| Warm-up year | NQ sessions | NQ positive configurations | GC sessions | GC positive configurations |
| --- | ---: | ---: | ---: | ---: |
| 2020 | 248 | 535 | 246 | 204 |
| 2021 | 249 | 440 | 248 | 77 |

| Year | Market | Selected rule | Trades | Net 1 tick | Net 2 ticks | Net 4 ticks | Drawdown 2 ticks | Win rate 2 ticks | Realized payoff 2 ticks |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 2022 | NQ | 60m, range breakout, 4h, first 3h, recent range, 3R | 127 | $7,630 | $6,940 | $2,155 | $5,915 | 38.6% | 1.80:1 |
| 2022 | GC | 15m, vwap reclaim, 4h+1h+local, first 3h, trigger extreme, 3R | 46 | -$6,710 | -$7,930 | -$9,150 | $7,930 | 26.1% | 0.85:1 |
| 2023 | NQ | 60m, relative volume breakout, 4h, first 3h, recent range, 3R | 126 | -$8,735 | -$9,845 | -$12,145 | $11,725 | 23.8% | 2.39:1 |
| 2023 | GC | No rule qualified | - | - | - | - | - | - | - |
| 2024 | NQ | 5m, opening breakout, 4h+1h, later, recent range, 3R | 63 | -$6,430 | -$7,730 | -$8,280 | $9,665 | 15.9% | 2.70:1 |
| 2024 | GC | No rule qualified | - | - | - | - | - | - | - |
| 2025 | NQ | 5m, range breakout, 4h+1h, later, recent range, 3R | 152 | $8,600 | $7,470 | $4,830 | $5,715 | 27.6% | 3.09:1 |
| 2025 | GC | No rule qualified | - | - | - | - | - | - | - |

The 2025 screen was preliminary because earlier 2025 strategy results informed the research pivot. The 2026 performance holdout stayed reserved. In the separate comparison that allowed unfiltered entries, NQ 2024 selected a 15m opening breakout with +$14,335 at two ticks. It failed the uncertainty gate. GC 2025 selected an unfiltered 15m order-block retest with 23 trades and -$3,595 at two ticks.

## ICT and volume lanes

Each lane chose up to one aligned rule per market using prior years only. These are category diagnostics added to the broader study. They did not govern the 2026 holdout. Figures are one full-size contract at two ticks.

| Market and lane | 2022 trades / net | 2023 trades / net | 2024 trades / net | 2025 trades / net |
| --- | --- | --- | --- | --- |
| NQ ICT | 107 / -$12,780 | 82 / -$2,205 | 44 / -$40 | 47 / -$3,470 |
| NQ Volume | 125 / $5,995 | 126 / -$9,845 | 102 / -$1,120 | 88 / $3,840 |
| GC ICT | No qualifier | No qualifier | No qualifier | No qualifier |
| GC Volume | 46 / -$7,930 | No qualifier | No qualifier | No qualifier |

The selected NQ relative-volume breakout in 2023 had exactly the same orders as its matched version without the volume filter. The volume tests used total volume per minute and a typical-price VWAP estimate. OHLCV bars cannot establish volume at each price, so point of control, value-area levels, delta and footprint data were outside this study. [Databento schemas](https://databento.com/docs/schemas)

## NQ setup worth watching in simulation

Look from 12:30 to before 15:00 New York time. Require the last completed 4h and 1h bars to agree, each using its close versus the close three bars earlier. Wait for a complete 5m close beyond the prior eight 5m highs or lows in that direction. Enter after the next full minute, with one trade that day. Set the stop to 0.75 times the median range of the prior 14 complete 5-minute bars with a 12-tick minimum. The selected target was 3R. Exit within 90 minutes or by 16:00 ET.

The 97.5% interval on mean daily return at two ticks was -0.178R to +0.180R per session. The interval versus the same times traded in reverse was -0.227R to +0.371R. Both included zero, which kept the rule from advancing.

| 2025 comparison of the same 5m breakout | Trades | Net 2 ticks | Drawdown 2 ticks | One-micro overlay at 4 ticks |
| --- | ---: | ---: | ---: | ---: |
| unfiltered, 3R | 239 | -$12,885 | $15,315 | -$1,804 |
| 4h, 3R | 204 | $8,225 | $6,800 | -$304 |
| 4h+1h, 3R | 152 | $7,470 | $5,715 | -$350 |
| 4h+1h+local, 3R | 6 | -$1,680 | $1,680 | -$180 |
| 4h+1h, 1.25R | 152 | $5,410 | $3,725 | -$54 |
| 4h+1h, 2R | 152 | $8,720 | $4,245 | -$20 |
| 4h+1h, 4h_level | 44 | $485 | $2,735 | -$40 |

These are diagnostics from the already viewed comparison year. A higher result from changing the filters or target does not advance a revised rule. The 4h-level target also changes which trades qualify.

## Prop-style discipline and its limits

The illustrative replay used one micro at most, one trade per day, a $100 planned stop cap including estimated fees and four ticks of adverse stop slippage, and a $2,000 maximum loss floor trailing end-of-day balances. A trade was skipped when the calculated stop did not fit the cap. The floor was checked against a conservative estimate of intratrade loss. The NQ 2025 lead skipped two trades, took 150 and lost $350. No selected market-year path reached $3,000 in the one-micro replay.

The replay used standard NQ and GC price paths at micro tick values with an assumed $1.50 round-trip fee. It did not model actual MNQ/MGC order books, actual firm fees, evaluation resets, consistency tests, payout eligibility or withdrawals. The $100 cap is a research choice. A stop can fill beyond it.

As an example, Topstep currently lists a $2,000 trailing loss limit on its $50K Combine, a $3,000 profit target, and a 55% consistency rule. The Combine is a simulated evaluation. Payout requirements apply after qualification and depend on the funded path. [Maximum loss limit](https://help.topstep.com/en/articles/8284204-what-is-the-maximum-loss-limit) | [Consistency and targets](https://help.topstep.com/en/articles/8284208-consistency-at-topstep) | [Payout policy](https://help.topstep.com/en/articles/8284233-topstep-payout-policy)

The price-action definitions were explicit approximations to named trading concepts. No test covered every discretionary interpretation. The prior-session sweep checks the preceding observed session endpoints. Minutes with no print may still be absent. Sampled signals matched after truncating future data. An execution comparison matched 18,960 sampled 2R trade outcomes to the earlier engine. Flexible target and mark-to-market heat fixtures also passed.

[Frozen plan](plan.json) | [Annual results](results.json) | [Context diagnostics](diagnostics.json) | [ICT and volume lane results](ict-volume-lanes.json)
