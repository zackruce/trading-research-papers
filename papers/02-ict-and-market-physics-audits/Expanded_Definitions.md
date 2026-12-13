# Concept definitions and coverage

The original candle definitions are included separately. The additions below are mechanical versions of named patterns. Tests for similar concepts can overlap.

## Additional definitions

| Term | Group | Applicable frame | Definition |
| --- | --- | --- | --- |
| internal_pivot_confirmed | ICT | all | Strict five-candle swing is revealed at the second right-hand close. Direction points away from the swing. |
| external_pivot_confirmed | ICT | all | Strict eleven-candle swing, revealed at the fifth right-hand close. |
| external_bos | ICT | all | Close crosses an eleven-candle confirmed swing in the direction of the prior external break. |
| external_choch | ICT | all | Close crosses an eleven-candle confirmed swing opposite the prior external break. |
| higher_high_higher_low | ICT | all | New confirmed high above the previous confirmed high while the latest confirmed low exceeds the previous low. Short uses lower-low/lower-high. |
| protected_swing_raid | ICT | all | A wick exceeds the most recent opposing confirmed swing in the direction against the last internal break, then closes back across it. |
| weak_swing_break | ICT | all | A close exceeds the confirmed swing in the same direction as the most recent internal break. |
| external_sweep | ICT | all | One-sided sweep and reclaim of the most recent confirmed eleven-candle swing range. |
| multibar_delayed_sweep | ICT | all | Close back inside the latest five-candle pivot range one to three bars after an excursion closes outside it and extends at least 0.25 median ranges. Active level remains frozen until reclaim. |
| liquidity_pool_formed | ICT | all | Latest two same-kind confirmed pivots are within max(2 ticks, 0.10 prior median range). Direction points toward the proposed pool at confirmation. |
| propulsion_block_proxy | ICT | all | First opposite-colored body wholly inside the active same-direction order-block zone, followed immediately by displacement in the original block direction. |
| reclaimed_block_proxy | ICT | all | Previously closed-through order block which sees an opposite reversal back across its entire zone within six further bars. Original orientation restored. |
| implied_fvg_proxy | ICT | all | Large middle directional body and overlapping first/third candle wick bounds. The interval between those two wick midpoints is the zone when it lies on the corresponding side of the third close. |
| consequent_encroachment_reject | ICT | all | First touch of a standard FVG midpoint and close back beyond that midpoint in the gap direction, using the same formation clock. |
| fvg_stacked_same_side | ICT | all | A same-side FVG within three complete bars of an earlier FVG; zones use the new gap bounds. |
| short_term_high_low_raid | ICT | all | Wick past the prior one candle and close back through its high or low. Both-sided excursions are excluded. |
| institutional_swing_point_proxy | ICT | all | A sweep of a confirmed local swing one to four completed bars before a displacement breakout in the reversal direction. |
| weekly_discount_reversion | ICT | intraday | A directional move back toward the completed prior week's equilibrium from inside the opposite half. |
| monthly_high_low_break | ICT | intraday | First close through a prior complete same-contract month high or low in the direction of the break. |
| monthly_high_low_sweep | ICT | intraday | Sweep of the prior complete same-contract month extremes, followed by a strict close back inside. |
| ipda_20_session_sweep | ICT | intraday | Sweep and reclaim of 20 completed same-contract sessions. Uses the high/low as an IPDA lookback proxy. |
| ipda_40_session_sweep | ICT | intraday | Identical IPDA proxy using 40 completed sessions. |
| ipda_60_session_sweep | ICT | intraday | Identical IPDA proxy using 60 completed sessions. |
| adr_exhaustion | ICT | intraday | Wick beyond today's Globex open by the average range of 14 completed same-contract sessions, then close back inside the band. |
| mmxm_proxy | ICT | intraday | A local range sweep, then an opposing confirmed pivot break with displacement, then a same-direction gap retest, in causal order within the window. |
| venom_proxy | ICT | intraday | First 08:00–09:30 ET range raid and reclaim after 09:30, followed by matching MSS by 11:00 ET. |
| tgif_proxy | ICT | intraday | Friday close crosses into the 20–30% retracement from the directional extreme of the range formed Monday to Thursday, when those sessions share the contract. |
| london_open_displacement | ICT | intraday | Displacement candle fully inside the 02:00–05:00 ET London window. |
| ny_am_displacement | ICT | intraday | Displacement candle fully inside the 08:30–11:00 ET NY morning window. |
| ny_pm_displacement | ICT | intraday | Displacement candle fully inside the 13:30–15:30 ET NY afternoon window. |
| macro_0950 | ICT | intraday | Displacement inside 09:50–10:10 ET, without a news-release conditioning variable. |
| macro_1050 | ICT | intraday | Displacement inside 10:50–11:10 ET, without a news-release conditioning variable. |
| macro_1515 | ICT | intraday | Displacement inside 15:15–15:45 ET, without a news-release conditioning variable. |
| london_stop_run_then_shift | ICT | intraday | London-session sweep before a same-side confirmed structure shift in the NY morning. |
| ny_open_gap_midpoint_reclaim | ICT | intraday | First close across the midpoint of the same-contract 16:00 prior cash reference to today's 09:30 open gap. |
| opening_drive | price action | intraday | First 15 minutes move at least 70% of their own range, then the signal closes beyond the range in the direction of the drive. |
| initial_balance_break | price action | intraday | Close crosses the first 60-minute high/low after each market's reference open. |
| initial_balance_failure | price action | intraday | Wick through the first 60-minute range followed by a strict close back inside. |
| donchian_20 | price action | all | First closing cross outside the prior 20-bar range. |
| donchian_55 | price action | all | First closing cross outside the prior 55-bar range. |
| false_break_20 | price action | all | Sweep of the prior 20-bar range and close back inside. |
| inside_inside_break | price action | all | Two consecutive contracting inside bars, then a close beyond the outer range. |
| outside_inside_break | price action | all | An outside bar followed by an inside bar, then a close beyond the outside range. |
| outside_outside_break | price action | all | Two successive expanding outside bars followed by a close beyond both ranges. |
| two_legged_pullback | price action | all | Two countertrend bodies separated by one with-trend body in four bars, then a break of the prior bar in the trend direction. |
| three_push_exhaustion | price action | all | Three incrementally higher highs with shrinking range, or three lower lows with shrinking range; final candle reverses direction. |
| failed_auction_proxy | price action | all | Sweep of a prior eight-bar extreme with a final wick ≥ 75% of the candle range. |
| two_bar_reversal | price action | all | Second candle closes beyond the first candle's opposite end, with opposite body direction. |
| three_bar_reversal | price action | all | Middle bar makes a five-bar extreme and the next candle closes through the middle bar in the reversal direction. |
| breakaway_gap | price action | all | Adjacent nonoverlapping candle ranges with close outside the prior eight-bar range. |
| gap_then_go | price action | all | Adjacent nonoverlapping candle ranges with both bodies in the gap direction. |
| measured_move_projection | price action | all | Closing break beyond eight bars. Freeze a projected target one preceding eight-bar range beyond the breakout level. |
| bull_bear_flag | price action | all | Six-bar impulse in the breakout direction, then three smaller bars with a net retracement, then a directional break of the three-bar band. |
| triangle_break | price action | all | Eight-bar range compresses versus preceding eight; first close outside the contracting eight-bar range with sloping upper and lower envelope. |
| ascending_descending_triangle | price action | all | Two confirmed equal highs/lows and a rising/falling opposing pivot, then close through the flat edge. |
| head_shoulders | price action | all | Three alternated confirmed peaks or troughs with a prominent middle and similar shoulders, then a closing break of the latest opposite pivot. |
| triple_top_bottom | price action | all | Three confirmed approximate equal peaks or troughs followed by a break of the latest opposite pivot. |
| swing_trendline_break | price action | all | Close crosses the extrapolated line between the previous two confirmed higher lows or lower highs. |
| wick_extreme_reclaim | price action | all | A wick at least 65% of the full candle overlaps a confirmed swing and closes on the original side. |
| volatility_expansion | price action | all | Directional close in outer quartile of a candle at least twice its prior 14-bar median range. |
| nr4_breakout | price action | all | Break of the prior bar, whose range is the narrowest in four bars. |
| engulfing_after_sweep | price action | all | Body engulfing on the bar of or within two bars of a same-side local sweep. |
| failed_inside_break | price action | all | Close back inside the mother-bar range within three bars of an inside-breakout signal. |
| range_mid_reclaim | price action | all | Wick through and close back across the midpoint of the previous 20-bar range. |
| retest_quasimodo_proxy | price action | all | Opposing structure shift then first closing rejection around the preceding pivot level within six bars. |
| cdl2crows | TA-Lib candles | all | TA-Lib CDL2CROWS at the confirmation close. |
| cdl3blackcrows | TA-Lib candles | all | TA-Lib CDL3BLACKCROWS at the confirmation close. |
| cdl3inside | TA-Lib candles | all | TA-Lib CDL3INSIDE at the confirmation close. |
| cdl3linestrike | TA-Lib candles | all | TA-Lib CDL3LINESTRIKE at the confirmation close. |
| cdl3outside | TA-Lib candles | all | TA-Lib CDL3OUTSIDE at the confirmation close. |
| cdl3starsinsouth | TA-Lib candles | all | TA-Lib CDL3STARSINSOUTH at the confirmation close. |
| cdl3whitesoldiers | TA-Lib candles | all | TA-Lib CDL3WHITESOLDIERS at the confirmation close. |
| cdlabandonedbaby | TA-Lib candles | all | TA-Lib CDLABANDONEDBABY at the confirmation close. |
| cdladvanceblock | TA-Lib candles | all | TA-Lib CDLADVANCEBLOCK at the confirmation close. |
| cdlbelthold | TA-Lib candles | all | TA-Lib CDLBELTHOLD at the confirmation close. |
| cdlbreakaway | TA-Lib candles | all | TA-Lib CDLBREAKAWAY at the confirmation close. |
| cdlclosingmarubozu | TA-Lib candles | all | TA-Lib CDLCLOSINGMARUBOZU at the confirmation close. |
| cdlconcealbabyswall | TA-Lib candles | all | TA-Lib CDLCONCEALBABYSWALL at the confirmation close. |
| cdlcounterattack | TA-Lib candles | all | TA-Lib CDLCOUNTERATTACK at the confirmation close. |
| cdldarkcloudcover | TA-Lib candles | all | TA-Lib CDLDARKCLOUDCOVER at the confirmation close. |
| cdldoji | TA-Lib candles | all | TA-Lib CDLDOJI at the confirmation close. Treat as directionless and measure expansion. |
| cdldojistar | TA-Lib candles | all | TA-Lib CDLDOJISTAR at the confirmation close. |
| cdldragonflydoji | TA-Lib candles | all | TA-Lib CDLDRAGONFLYDOJI at the confirmation close. |
| cdlengulfing | TA-Lib candles | all | TA-Lib CDLENGULFING at the confirmation close. |
| cdleveningdojistar | TA-Lib candles | all | TA-Lib CDLEVENINGDOJISTAR at the confirmation close. |
| cdleveningstar | TA-Lib candles | all | TA-Lib CDLEVENINGSTAR at the confirmation close. |
| cdlgapsidesidewhite | TA-Lib candles | all | TA-Lib CDLGAPSIDESIDEWHITE at the confirmation close. |
| cdlgravestonedoji | TA-Lib candles | all | TA-Lib CDLGRAVESTONEDOJI at the confirmation close. |
| cdlhammer | TA-Lib candles | all | TA-Lib CDLHAMMER at the confirmation close. |
| cdlhangingman | TA-Lib candles | all | TA-Lib CDLHANGINGMAN at the confirmation close. |
| cdlharami | TA-Lib candles | all | TA-Lib CDLHARAMI at the confirmation close. |
| cdlharamicross | TA-Lib candles | all | TA-Lib CDLHARAMICROSS at the confirmation close. |
| cdlhighwave | TA-Lib candles | all | TA-Lib CDLHIGHWAVE at the confirmation close. Treat as directionless and measure expansion. |
| cdlhikkake | TA-Lib candles | all | TA-Lib CDLHIKKAKE at the confirmation close. |
| cdlhikkakemod | TA-Lib candles | all | TA-Lib CDLHIKKAKEMOD at the confirmation close. |
| cdlhomingpigeon | TA-Lib candles | all | TA-Lib CDLHOMINGPIGEON at the confirmation close. |
| cdlidentical3crows | TA-Lib candles | all | TA-Lib CDLIDENTICAL3CROWS at the confirmation close. |
| cdlinneck | TA-Lib candles | all | TA-Lib CDLINNECK at the confirmation close. |
| cdlinvertedhammer | TA-Lib candles | all | TA-Lib CDLINVERTEDHAMMER at the confirmation close. |
| cdlkicking | TA-Lib candles | all | TA-Lib CDLKICKING at the confirmation close. |
| cdlkickingbylength | TA-Lib candles | all | TA-Lib CDLKICKINGBYLENGTH at the confirmation close. |
| cdlladderbottom | TA-Lib candles | all | TA-Lib CDLLADDERBOTTOM at the confirmation close. |
| cdllongleggeddoji | TA-Lib candles | all | TA-Lib CDLLONGLEGGEDDOJI at the confirmation close. Treat as directionless and measure expansion. |
| cdllongline | TA-Lib candles | all | TA-Lib CDLLONGLINE at the confirmation close. |
| cdlmarubozu | TA-Lib candles | all | TA-Lib CDLMARUBOZU at the confirmation close. |
| cdlmatchinglow | TA-Lib candles | all | TA-Lib CDLMATCHINGLOW at the confirmation close. |
| cdlmathold | TA-Lib candles | all | TA-Lib CDLMATHOLD at the confirmation close. |
| cdlmorningdojistar | TA-Lib candles | all | TA-Lib CDLMORNINGDOJISTAR at the confirmation close. |
| cdlmorningstar | TA-Lib candles | all | TA-Lib CDLMORNINGSTAR at the confirmation close. |
| cdlonneck | TA-Lib candles | all | TA-Lib CDLONNECK at the confirmation close. |
| cdlpiercing | TA-Lib candles | all | TA-Lib CDLPIERCING at the confirmation close. |
| cdlrickshawman | TA-Lib candles | all | TA-Lib CDLRICKSHAWMAN at the confirmation close. Treat as directionless and measure expansion. |
| cdlrisefall3methods | TA-Lib candles | all | TA-Lib CDLRISEFALL3METHODS at the confirmation close. |
| cdlseparatinglines | TA-Lib candles | all | TA-Lib CDLSEPARATINGLINES at the confirmation close. |
| cdlshootingstar | TA-Lib candles | all | TA-Lib CDLSHOOTINGSTAR at the confirmation close. |
| cdlshortline | TA-Lib candles | all | TA-Lib CDLSHORTLINE at the confirmation close. |
| cdlspinningtop | TA-Lib candles | all | TA-Lib CDLSPINNINGTOP at the confirmation close. Treat as directionless and measure expansion. |
| cdlstalledpattern | TA-Lib candles | all | TA-Lib CDLSTALLEDPATTERN at the confirmation close. |
| cdlsticksandwich | TA-Lib candles | all | TA-Lib CDLSTICKSANDWICH at the confirmation close. |
| cdltakuri | TA-Lib candles | all | TA-Lib CDLTAKURI at the confirmation close. |
| cdltasukigap | TA-Lib candles | all | TA-Lib CDLTASUKIGAP at the confirmation close. |
| cdlthrusting | TA-Lib candles | all | TA-Lib CDLTHRUSTING at the confirmation close. |
| cdltristar | TA-Lib candles | all | TA-Lib CDLTRISTAR at the confirmation close. |
| cdlunique3river | TA-Lib candles | all | TA-Lib CDLUNIQUE3RIVER at the confirmation close. |
| cdlupsidegap2crows | TA-Lib candles | all | TA-Lib CDLUPSIDEGAP2CROWS at the confirmation close. |
| cdlxsidegap3methods | TA-Lib candles | all | TA-Lib CDLXSIDEGAP3METHODS at the confirmation close. |

## Claims requiring different inputs or more context

- Actual resting liquidity, iceberg orders, absorption, footprint delta, and second and tick bars require trades or order-book data.
- Actual daily volume by price needs execution quantities and prices. The report gives estimates and an identification bound from minute bars.
- Conventional intermarket SMT comparisons require related peers such as ES for NQ or SI for GC. The NQ/GC comparison is exploratory.
- Market maker models, institutional intent, order-flow narratives and discretionary bias can have multiple readings. The tested rules make specific proxies for observable chart sequences.
- Renko, range, volume, tick, and synthetic candles depend on separate construction choices. Minute OHLC omits intrabar order.
- Calendar periods with insufficient bars or fully observable outcomes are marked individually in the coverage tables.

Reference material. [The Inner Circle Trader](https://www.youtube.com/channel/UCtjxa77NqamhVC8atV85Rog), [ICT market-maker buy model example](https://www.youtube.com/watch?v=1vsIPazjfGQ), [ICT order blocks](https://www.youtube.com/watch?v=PIYh0CxoY9c), [ICT FVG and MSS](https://www.youtube.com/watch?v=Bkt8B3kLATQ), [TradingView timeframe ranges](https://tradingview.com/pine-script-docs/concepts/timeframes/), [Databento trades schema](https://databento.com/docs/schemas/trades), [TA-Lib candlestick functions](https://github.com/TA-Lib/ta-lib-python).
