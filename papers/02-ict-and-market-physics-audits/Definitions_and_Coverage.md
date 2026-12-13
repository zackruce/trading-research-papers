# Definitions used in the ICT terminology audit

These are the mechanical versions used for this study. Different educators and traders apply additional context, and many terms have several common versions. Inputs are complete 1m, 5m, 15m, 1h and 4h candles. The same definition is applied anew each year. A direction means the move being tested. Price levels below are expressed in the instrument's ticks.

## ICT zones and their lifecycle

| CSV term | What starts the test |
| --- | --- |
| fvg | Three consecutive candles. Bullish if candle 3's low exceeds candle 1's high, bearish if candle 3's high is below candle 1's low. The actual distance between those two wick edges is the zone. |
| bisi | Bullish FVG only. Buy-side imbalance, sell-side inefficiency. |
| sibi | Bearish FVG only. Sell-side imbalance, buy-side inefficiency. |
| strict_fvg | An FVG with a directional middle body at least 0.60 times the previous 14-candle median range. |
| placebo_gap | A same-direction middle body of that size without an actual three-candle gap. Place an artificial zone just behind candle 3's corresponding wick, one quarter of a prior median range wide, rounded up to a tick. This checks whether ordinary retracements generate similar outcomes. It is a comparison zone with a different width distribution. |
| ifvg | First close beyond an FVG's far edge within its 12-bar observation window. The same zone becomes an inverted fair value gap and its expected direction flips. If several gaps fail on the same candle, take the latest original gap. |
| order_block | The prior opposite-colored candle's body, when followed by directional displacement and a first close beyond the prior eight-bar range. |
| breaker_block | An order block closed through with a candle body pointing the other way. Test the failed block in the opposite direction. If several fail at once, take the latest origin. |
| mitigation_block | A full opposite structure break with displacement, preceded by an opposite-colored candle. Use that candle's body. Exclude changes preceded by a same-side local sweep within six bars. |
| rejection_block | The wick of a confirmed-swing sweep, with the swept wick covering at least half the bar range. |
| balanced_price_range | Price overlap between a newly formed FVG and the closest earlier opposite FVG within six contiguous bars. Test the newer FVG's direction. |
| liquidity_void | The range from the first open to the third close in a three-candle impulse. All bodies point the same way, the third qualifies as displacement, and the move spans at least three past median ranges. Candle-data interpretation. |
| volume_imbalance | A gap between adjacent candle bodies, measured from the previous close to the current open, with overlapping candle ranges. This ICT name refers here to a price pattern observable in candles. |
| unicorn | The overlap of a new same-side strict FVG and the most recent breaker from the preceding six bars, when that breaker points the same way. |
| sweep_mss_fvg_zone | A strict FVG formed on or within six bars of a same-side sweep-confirmed market structure shift. The table records its retests separately. |
| ote | An impulse anchored from the opposing confirmed swing to the close of a structure-break candle, at least 1.5 median ranges long. The retracement zone is 62–79% of that leg. |
| shallow_retracement | The same impulse and lifecycle, using a 38–50% zone as an alternative. |
| ndog | Gap between the previous regular 16:59 ET minute close and the next 18:00 ET Globex session open, with adjacent assigned session dates and the same contract. Direction points toward the old close. |
| nwog | Gap between the Friday session's last minute close and the Sunday 18:00 ET open for Monday's session, with the same contract. The zone starts at the open. Direction points toward Friday's close. |

Every standard zone starts at the close of its formation bar. Look ahead up to 12 consecutive signal bars in the same Globex session and contract to measure its lifecycle. Start opening gaps at the first print and include the first signal bar in their lifecycle. The midpoint touch is **consequent encroachment**. A full-fill touch requires the future bar's high-low range to include the far edge. For ordinary zones a close-through means a close strictly beyond the invalidation edge. For opening gaps it means a close beyond the old closing price in the gap-fill direction. A tap can still happen after a prior close-through in the raw first-tap column. A valid first tap requires the close-through to be absent both earlier and on the tap candle. A tap-rejection requires the tap candle to close back at or beyond the near edge in the original zone's expected direction. For opening gaps, rejection means closing back outside the new opening price, away from the gap. Same-candle touch/fill sequencing uses the candle range. Rates describe a candle's range overlap with reference levels. They do not infer limit-order fills.

## ICT structure, liquidity and session timing

| CSV term | What starts the test |
| --- | --- |
| local_sweep | One side of the previous eight-candle high/low is exceeded and the bar closes strictly inside the range. Both-sided sweeps are excluded. Direction points back inside. |
| local_level_break | The first close crossing beyond an edge of that eight-bar range. Direction points outward. |
| swing_sweep | A comparable sweep of the latest confirmed swing high/low range. A strict five-candle pivot becomes usable only after its two right-hand candles finish. |
| swing_sweep_to_opposite | The swing-sweep cohort with a separate outcome count for reaching the opposite confirmed swing during follow-up. |
| equal_high_low_sweep | The two latest same-type confirmed pivots are separated by at most the greater of two ticks and 10% of prior median range. Sweep the outer level and close back inside it. |
| equal_high_low_break | First close through an equal high or low in the direction of the breach. |
| prior_day_sweep, prior_day_break | Sweep/reclaim or closing cross of the previous complete, adjacent, same-contract Globex session high/low. Friday to Monday is allowed. |
| prior_week_sweep, prior_week_break | Comparable test against the prior same-contract week, requiring Monday and Friday session endpoints. |
| asia_sweep | Sweep the completed 20:00–00:00 ET range. |
| london_sweep | Sweep the completed 02:00–05:00 ET range. |
| opening_range_sweep | Sweep the first 30 minutes after 09:30 ET NQ or 08:20 ET GC. |
| bos | Break of structure. A first close beyond a confirmed pivot in the direction of the most recent break within 30 bars of the same session. |
| choch | Change of character. A first close beyond a confirmed pivot opposite the recent break direction. |
| mss | Market structure shift. A change of character with a same-direction displacement candle. |
| sweep_then_mss | A same-side MSS within six bars of a local sweep, with the swept extreme holding through confirmation. |
| sweep_then_mss_fvg | A strict same-side FVG forms on or within six bars after a sweep-confirmed shift. This row measures the reaction right after gap formation. |
| displacement | Candle body at least 1.25 times the median high-low range of the previous 14 bars, closing in its directional outer quartile. |
| raid_then_displacement | Displacement in the direction of a recent local sweep within six bars while the sweep extreme still holds. |
| premium_discount_reversion | A candle pointing toward the previous Globex day's midpoint, from inside the opposite half of that day's range. Track whether it actually reaches the midpoint. |
| daily_open_reclaim | A wick goes through and close crosses the New York midnight open in the direction being tested. |
| weekly_open_reclaim | A wick goes through and close crosses the first 18:00 ET weekly Globex open. |
| turtle_soup_proxy | A one-sided wick beyond the preceding 20-bar high/low followed by a close back inside. |
| silver_bullet_london, silver_bullet_am, silver_bullet_pm | A strict FVG in the direction of completed 4h and 1h context, with the signal candle fully inside 03:00–04:00, 10:00–11:00 or 14:00–15:00 ET, respectively. This is a timing-and-gap proxy. The complete discretionary model can also require a particular liquidity objective and gap entry. |
| ict_2022_proxy | A sweep-confirmed shift followed by a strict same-side FVG, with the gap candle fully inside 08:30–11:00 ET. |
| power_of_three_proxy | Asian range sweep during the London window, followed in the NY morning by both displacement and a closing break in the sweep-reversal direction. Uses 08:30–12:00 ET for the final phase. |
| judas_swing_proxy | An Asian range sweep fully inside 02:00–05:00 ET, tested in the reversal direction. |
| intermarket_nq_gc_divergence | A confirmed-swing sweep in one market while the other market's corresponding candle fails to breach its own corresponding swing. NQ/GC is an exploratory pairing. Standard related-market SMT pairs were unavailable. |

The sweep-to-MSS table starts with all local sweeps and counts a same-side MSS within 3, 6 or 12 bars while the sweep extreme stays intact. Every horizon has its own complete-follow-up denominator. The table based on an **already confirmed** sweep-and-MSS event starts later and describes the price path after confirmation.

## Price action

| CSV term | What starts the test |
| --- | --- |
| range_breakout | Every close beyond the previous eight bars, tested in the break direction. A continued sequence can generate repeated events. |
| breakout_with_4h_1h, breakout_against_4h_1h | First eight-bar breakout crossings, agreeing with or opposing both completed higher frames. The comparison for these two is local_level_break. |
| afternoon_5m_aligned_breakout | First 5m eight-bar breakout closing with 4h and 1h agreement per session. The earlier setup's one-minute delay after confirmation must permit a decision between 12:30 and 15:00 ET for NQ or 11:20 and 15:00 ET for GC. This audit measures subsequent behavior using its common price-path convention. |
| failed_breakout | Within four bars of the most recent breakout crossing, price closes back inside that broken reference. Test the reversal direction. |
| breakout_retest | Within four bars of the breakout crossing, revisit the broken price and close on the breakout side, with the previous close also beyond the level. |
| inside_bar_breakout | An inside candle occurs, followed by a close crossing a boundary of its mother candle. |
| outside_bar_reversal | Current range covers both prior extremes and its body reverses the prior candle's body direction. |
| engulfing | Current body of opposite direction covers the prior candle's entire body. |
| pin_bar | One wick is at least 60% of the candle and the close is in the opposite outer 32%. The candle is at least one prior typical range. |
| double_top_bottom | Approximately equal recent confirmed highs/lows, followed by a closing break through the opposing confirmed swing. |
| trend_pullback | An opposite candle against the eight-bar move, followed by a close beyond that candle in the original direction. |
| compression_breakout | First eight-bar range break when the total eight-bar range is at most 2.5 times the prior 48-bar median range. |
| opening_breakout | First closing cross of the completed 30-minute market-opening range. |
| opening_gap_fade, opening_gap_continuation | Reuse the daily Globex gap formation, testing movement toward or away from the old close after the trigger candle finishes. |
| nr7_breakout | Prior bar's range is at most the smallest of the six before it, followed by a first close beyond the prior range. |

Higher-frame trend is the most recent complete close versus the close three frame bars earlier. Bars used as higher-frame context finish before the signal candle begins. Context splits are published for 1m, 5m and 15m. The full-size profile and trading results from earlier studies have a separate purpose and were not used to adapt these definitions.

## Measured volume and profile estimates

| CSV term | What starts the test |
| --- | --- |
| relative_volume_breakout, normal_volume_breakout | First eight-bar break, volume at least 1.5× the previous 14 trigger bars' median or between 0.75× and 1.25× for normal volume. |
| volume_climax_reversal | Local sweep with volume at least 2.5× that median. |
| vwap_reclaim | Candle touches and closes across the developing Globex typical-price VWAP, with the previous close on the other side of the prior VWAP. |
| vwap_mean_reversion | Candle closes at least one prior median range away from developing VWAP with its body pointing toward VWAP. |
| proxy_poc_attraction | Typical range approach toward the most populated **estimated** previous-session price bin. The close enters the band between 0.15 and one median range away, from farther than one median range away. |
| typical_poc_attraction | Same approach using a different estimate that assigns each minute's entire volume to its typical price. |
| tpo_poc_attraction | Same approach using counts of one-minute candle ranges touching each bin, as an approximate time-at-price profile. This is distinct from volume and from a traditional 30-minute TPO chart. |
| midrange_attraction | Same approach to the previous session's simple high-low midpoint, with no volume information. |
| proxy_value_reentry, tpo_value_reentry | First close back within the estimated prior value area after a close outside, tested toward the corresponding point of control. |
| proxy_value_rejection, tpo_value_rejection | One-sided wick beyond a value-area edge and strict close back inside, tested toward the area. |
| proxy_value_acceptance, tpo_value_acceptance | Two consecutive closes outside an area after a close at or inside the breached edge, tested in the outward direction. |
| proxy_low_volume_cross | Closing cross through the nearest nonzero valley bin on the appropriate side of estimated POC. The bin is lower in estimated volume than both its neighbors and below half the POC bin count. |

The main volume estimate splits each minute's entire contract volume uniformly across the bins touched by that candle. Bin widths are 20 NQ ticks (5 points) and 10 GC ticks ($1 per ounce). From the most populated bin, expand toward the larger adjacent bin until reaching 70% of the total. Use only the previous complete same-contract session, with at least 90% of the expected 1,380 Globex minutes. Date gaps of up to four days are allowed for this estimate.

## Claims the archives cannot establish

- Real volume-at-price point of control, value-area boundaries, high- and low-volume nodes, footprint imbalance, cumulative delta, stacked imbalance, or order-book absorption. Exact volume-at-price needs individual executions with price and size. Aggressor-side claims also need reliable trade-side information.
- Related-market SMT on usual pairings such as NQ/ES or GC/SI. The purchased files contain only NQ and GC.
- Institutional identity or intent, the actual number of stops behind levels, iceberg activity, and whether a series of price moves was engineered.
- Discretionary ICT concepts that remain unbounded unless one fixes a precise context, for example full market-maker buy/sell models, IPDA lookbacks and discretionary draw on liquidity, macros with a scheduled-news filter, reclaimed blocks or propulsion blocks under other definitions, and custom kill-zone/PD array combinations. This audit uses the published set of mechanical definitions above.
- All other chart formations and choices of thresholds. Results describe the instruments, resolutions, observation windows, and definitions recorded here.

Sources for terminology and data capabilities. [ICT FVG/MSS lesson](https://www.youtube.com/watch?v=Bkt8B3kLATQ), [ICT market structure lesson](https://www.youtube.com/watch?v=nQfHZ2DEJ8c), [ICT Silver Bullet lesson](https://www.youtube.com/watch?v=tRq1hyGGtl4), [ICT OTE primer](https://www.youtube.com/watch?v=Cg0-CFJOJvg), [ICT NWOG lesson](https://www.youtube.com/watch?v=WKKnlIIkBTk), [Databento aggregate bar schema](https://databento.com/docs/schemas/ohlcv), [TradingView profile definitions](https://www.tradingview.com/support/solutions/43000502040-volume-profile-indicators-basic-concepts/).

