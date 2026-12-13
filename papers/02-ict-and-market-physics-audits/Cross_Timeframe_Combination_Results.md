# Cross-timeframe trading combinations and Monte Carlo

**The retrospective screen advanced no family.**

The historical event audit previously reported data through October 30, 2026. These results are retrospective walk-forward. Within each fold, the recipe and exit policy were fitted using the preceding two or three years only. A truly unseen retest would use new data.

## Search extent

**209 concepts**, **232 trigger versions**, and **1,809 interval labels** were registered. For every market and year, all usable labels got standalone evaluation. The 27-frame pair panel tested matching and opposing context for every ordered concept pair allowed by the frame hierarchy. A three-concept study used 14 predefined concepts and strictly increasing chart sizes. The first eligible standalone signal was fixed before applying any filter each day. This is a defined finite search with known coverage.

| Lane | Listed market-year slots | With required price bars | Annual rows with at least one trade |
| --- | ---: | ---: | ---: |
| panels | 560,630,784 | 554,817,792 | 135,289,144 |
| standalone_custom | 5,787,936 | 4,953,432 | 2,007,861 |
| standalone_panel | 87,696 | 87,232 | 50,858 |
| three_concepts | 2,343,376 | 2,343,376 | 923,866 |

Zero-trade designs and thin data are counted in the coverage files. Slot counts sum across years and markets. Pair slots on the frozen design count before data availability. Custom-frame combinations beyond the 27-frame panel were measured as standalone rules. Other side conventions and thresholds are additional possible searches.

## What the individual concepts did

The counts below show in how many of the five evaluation years the median traded timeframe was profitable after two ticks of slippage per market fill under the fixed screening policy. They describe all applicable timeframes in each year. Nearby chart sizes often trade the same events, so these counts are descriptive. The requested per-definition annual results and definitions appear in the evidence bundle.

| Standalone event | NQ positive years | Gold positive years |
| --- | ---: | ---: |
| Displacement, a large directional candle | 4/5 | 2/5 |
| Range breakout | 1/5 | 2/5 |
| Local sweep, a breach and close back inside | 0/5 | 0/5 |
| Fair value gap retest | 1/5 | 0/5 |
| Inverted fair value gap retest | 2/5 | 1/5 |
| Market structure shift | 1/5 | 0/5 |
| Order block retest | 1/5 | 0/5 |
| Relative-volume breakout | 0/5 | 1/5 |
| Reclaim of estimated VWAP | 1/5 | 0/5 |
| Acceptance inside estimated value area | 0/5 | 0/5 |
| 5m afternoon breakout with 1h and 4h alignment | 4/5 | 0/5 |

A context can improve total P&L by dropping trades from a weak trigger. The paired-context table shows that change alongside absolute profit. Its counts include correlated alternatives and measure the sample under the fixed screening policy.

The daily profile uses an estimate of how minute volume was distributed across prices. The earlier daily profile audit found that the apparent raw touch-rate advantage of the estimated point of control over the prior midpoint largely disappeared when both levels started at a similar distance from the open. See the prior profile results and identification bounds in the bundle.

## Results each year

Simulated one full-size contract. Costs include $5 round-trip fees and 1, 2 or 4 ticks of adverse slippage per market fill. All drawdowns are cumulative closed-trade peak-to-trough. Contact with a resting target requires one additional tick. The known opening print is handled before other touches in its minute. Unobserved exits use the predeclared adverse accounting convention. The equivalent baseline trades the same daily candidate at the same settings with the context disabled, or uses a flipped side at exactly the same entries for standalone.

| Market | Year | Family | Trades | Net at 1 tick | 2 ticks | 4 ticks | Drawdown at 2 ticks | Paired difference at 2 ticks |
| --- | ---: | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| NQ | 2022 | One concept | 86 | $4,085 | $3,565 | $1,035 | $17,470 | $4,050 |
| NQ | 2022 | Two concepts, same timeframe | 26 | $870 | $740 | $480 | $4,935 | −$16,550 |
| NQ | 2022 | Two concepts, higher timeframe context | 58 | −$1,400 | −$3,525 | −$4,065 | $7,210 | $7,365 |
| NQ | 2022 | Three concepts, two higher frames | 40 | −$2,425 | −$3,160 | −$3,580 | $6,510 | $11,585 |
| NQ | 2023 | One concept | 91 | $7,650 | $7,190 | $5,445 | $9,105 | −$1,530 |
| NQ | 2023 | Two concepts, same timeframe | 160 | −$5,305 | −$8,505 | −$9,865 | $11,590 | $2,675 |
| NQ | 2023 | Two concepts, higher timeframe context | 97 | −$3,470 | −$4,060 | −$5,860 | $5,075 | $5,525 |
| NQ | 2023 | Three concepts, two higher frames | 20 | $660 | $605 | $225 | $525 | $4,825 |
| NQ | 2024 | One concept | 218 | −$6,145 | −$7,565 | −$10,405 | $23,305 | −$22,150 |
| NQ | 2024 | Two concepts, same timeframe | 135 | $4,485 | $2,535 | −$155 | $8,880 | $2,910 |
| NQ | 2024 | Two concepts, higher timeframe context | 100 | −$1,160 | −$1,545 | −$3,995 | $8,375 | −$1,170 |
| NQ | 2024 | Three concepts, two higher frames | 26 | $3,870 | $3,815 | $3,685 | $840 | $7,580 |
| NQ | 2025 | One concept | 153 | $5,250 | $4,250 | $2,250 | $24,225 | −$4,035 |
| NQ | 2025 | Two concepts, same timeframe | 119 | $6,880 | $2,890 | −$2,190 | $6,010 | −$7,690 |
| NQ | 2025 | Two concepts, higher timeframe context | 100 | $3,750 | $3,380 | $1,240 | $6,330 | −$2,825 |
| NQ | 2025 | Three concepts, two higher frames | 18 | $1,240 | $1,185 | $1,075 | $1,195 | $3,730 |
| NQ | 2026 | One concept | 179 | $4,435 | $2,375 | −$935 | $13,995 | $10,990 |
| NQ | 2026 | Two concepts, same timeframe | 26 | −$10,520 | −$10,795 | −$11,085 | $11,050 | −$16,775 |
| NQ | 2026 | Two concepts, higher timeframe context | 27 | −$1,825 | −$1,930 | −$2,140 | $5,865 | $7,370 |
| NQ | 2026 | Three concepts, two higher frames | 42 | $2,595 | $2,310 | −$885 | $9,080 | $6,995 |
| GC | 2022 | One concept | 82 | −$1,080 | −$2,440 | −$5,570 | $4,835 | $730 |
| GC | 2022 | Two concepts, same timeframe | 35 | −$325 | −$1,015 | −$2,065 | $1,720 | $9,200 |
| GC | 2022 | Two concepts, higher timeframe context | 49 | −$4,775 | −$5,425 | −$8,735 | $5,810 | $4,595 |
| GC | 2022 | Three concepts, two higher frames | — | — | — | — | — | — |
| GC | 2023 | One concept | 83 | $5,855 | $3,905 | $755 | $3,640 | $11,530 |
| GC | 2023 | Two concepts, same timeframe | 45 | −$665 | −$1,705 | −$3,195 | $2,930 | $10,980 |
| GC | 2023 | Two concepts, higher timeframe context | 20 | −$1,090 | −$1,410 | −$2,380 | $1,795 | $6,145 |
| GC | 2023 | Three concepts, two higher frames | — | — | — | — | — | — |
| GC | 2024 | One concept | 100 | −$12,110 | −$13,950 | −$16,650 | $18,130 | −$15,030 |
| GC | 2024 | Two concepts, same timeframe | 25 | $965 | $615 | −$85 | $1,640 | $17,220 |
| GC | 2024 | Two concepts, higher timeframe context | 21 | −$3,165 | −$3,555 | −$4,185 | $5,435 | $740 |
| GC | 2024 | Three concepts, two higher frames | — | — | — | — | — | — |
| GC | 2025 | One concept | 47 | −$185 | −$635 | −$1,595 | $4,025 | $820 |
| GC | 2025 | Two concepts, same timeframe | 24 | −$1,090 | −$1,440 | −$2,140 | $8,680 | $7,585 |
| GC | 2025 | Two concepts, higher timeframe context | 37 | $5,895 | $5,265 | $4,005 | $5,065 | $10,070 |
| GC | 2025 | Three concepts, two higher frames | — | — | — | — | — | — |
| GC | 2026 | One concept | 62 | −$41,050 | −$42,090 | −$44,170 | $43,110 | −$56,860 |
| GC | 2026 | Two concepts, same timeframe | 29 | $10,065 | $9,555 | $8,535 | $7,040 | $32,940 |
| GC | 2026 | Two concepts, higher timeframe context | 30 | $12,060 | $11,650 | $10,670 | $11,820 | $595 |
| GC | 2026 | Three concepts, two higher frames | 31 | $175 | −$425 | −$985 | $3,360 | −$980 |

## Monte Carlo for the frozen walk-forward selectors

At two ticks of adverse slippage per market fill, 3,000 draws for each block size of 5, 10 and 20 sessions preserve nearby gains, losses and zero-trade days. Each block stays inside its historical year, with draws synchronized across NQ, GC and all model variants. The maximum standardized statistic adjusts for 24 tests of absolute returns and matched controls. The test can still reflect broader choices made after earlier descriptive research. Four-tick net is a separate cost check.

| Market | Family | Trades | Net at 2 ticks | Net at 4 ticks | Positive years at 2 ticks | 95% net, 10-session blocks at 2 ticks | Loss frequency in draws | 95th percentile drawdown | Absolute adjusted p | Paired adjusted p |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| NQ | One concept | 727 | $9,815 | −$2,610 | 4/5 | −$61,633 to $79,378 | 40.9% | $76,009 | 1.0000 | 1.0000 |
| NQ | Two concepts, same timeframe | 466 | −$13,135 | −$22,815 | 3/5 | −$42,818 to $17,596 | 79.1% | $43,450 | 1.0000 | 1.0000 |
| NQ | Two concepts, higher timeframe context | 382 | −$7,680 | −$14,820 | 1/5 | −$30,975 to $17,940 | 73.9% | $30,806 | 1.0000 | 0.9414 |
| NQ | Three concepts, two higher frames | 146 | $4,755 | $520 | 4/5 | −$13,510 to $22,396 | 31.5% | $16,335 | 0.9993 | 0.5921 |
| GC | One concept | 374 | −$55,210 | −$67,230 | 1/5 | −$107,533 to −$12,805 | 99.5% | $103,116 | 1.0000 | 1.0000 |
| GC | Two concepts, same timeframe | 158 | $6,010 | $1,050 | 2/5 | −$16,066 to $28,159 | 29.1% | $19,171 | 0.9993 | 0.1806 |
| GC | Two concepts, higher timeframe context | 157 | $6,525 | −$625 | 2/5 | −$30,402 to $53,093 | 41.4% | $30,825 | 1.0000 | 0.9280 |
| GC | Three concepts, two higher frames | 31 | −$425 | −$985 | 0/5 | −$8,536 to $7,760 | 53.5% | $9,031 | 1.0000 | 1.0000 |

## Exact choices and ablations

A missing row means the lane found no recipe meeting its earlier-year training criteria. Parameter selection considered distinct targets, risk distances, holding periods, latency and session windows. All recipe parameters and exact input dates are in the lock files.

| Market | Year | Family | Recipe | Target R | Stop multiplier | Maximum minutes | Delay minutes | Window |
| --- | ---: | --- | --- | ---: | ---: | ---: | ---: | --- |
| NQ | 2022 | One concept | ny_am_displacement 87m | 3.0 | 1.0 | 180 | 1 | all |
| NQ | 2022 | Two concepts, same timeframe | displacement 30m + inside_bar_breakout 30m (same) | 3.0 | 1.0 | 180 | 1 | reference |
| NQ | 2022 | Two concepts, higher timeframe context | cdllongline 10m + volume_imbalance 30m (opposed) | 2.0 | 1.0 | 180 | 1 | all |
| NQ | 2022 | Three concepts, two higher frames | order_block 15m + vwap_reclaim 60m (same) + vwap_reclaim 120m | 3.0 | 1.0 | 180 | 1 | all |
| NQ | 2023 | One concept | ny_am_displacement 87m | 3.0 | 1.0 | 180 | 1 | all |
| NQ | 2023 | Two concepts, same timeframe | ny_am_displacement 30m + local_level_break 30m (same) | 3.0 | 1.0 | 180 | 1 | all |
| NQ | 2023 | Two concepts, higher timeframe context | pin_bar 15m + displacement 1W (opposed) | 2.0 | 0.75 | 180 | 1 | all |
| NQ | 2023 | Three concepts, two higher frames | local_sweep 5m + range_breakout 60m (same) + displacement 120m | 1.5 | 1.0 | 180 | 1 | all |
| NQ | 2024 | One concept | volatility_expansion 76m | 3.0 | 1.0 | 90 | 1 | all |
| NQ | 2024 | Two concepts, same timeframe | ny_am_displacement 30m + local_level_break 30m (same) | 3.0 | 0.75 | 90 | 1 | all |
| NQ | 2024 | Two concepts, higher timeframe context | ny_am_displacement 30m + volume_imbalance:formation 90m (opposed) | 3.0 | 0.75 | 90 | 1 | all |
| NQ | 2024 | Three concepts, two higher frames | local_sweep 5m + range_breakout 60m (same) + displacement 120m | 1.5 | 1.0 | 180 | 1 | all |
| NQ | 2025 | One concept | displacement 94m | 3.0 | 1.0 | 180 | 1 | reference |
| NQ | 2025 | Two concepts, same timeframe | afternoon_5m_aligned_breakout 5m + compression_breakout 5m (same) | 2.0 | 1.0 | 180 | 1 | all |
| NQ | 2025 | Two concepts, higher timeframe context | afternoon_5m_aligned_breakout 5m + relative_volume_breakout 90m (same) | 3.0 | 0.75 | 180 | 1 | all |
| NQ | 2025 | Three concepts, two higher frames | local_sweep 5m + relative_volume_breakout 60m (same) + range_breakout 120m | 2.0 | 1.0 | 180 | 1 | all |
| NQ | 2026 | One concept | breakout_retest 52m | 3.0 | 1.0 | 45 | 3 | all |
| NQ | 2026 | Two concepts, same timeframe | ny_am_displacement 20m + cdlbelthold 20m (same) | 3.0 | 1.0 | 45 | 1 | reference |
| NQ | 2026 | Two concepts, higher timeframe context | ny_am_displacement 5m + failed_breakout 60m (opposed) | 3.0 | 1.0 | 90 | 1 | all |
| NQ | 2026 | Three concepts, two higher frames | fvg 60m + range_breakout 120m (same) + range_breakout 240m | 1.5 | 0.75 | 90 | 1 | all |
| GC | 2022 | One concept | outside_bar_reversal 189m | 3.0 | 0.75 | 180 | 1 | all |
| GC | 2022 | Two concepts, same timeframe | proxy_value_acceptance 45m + volume_imbalance:formation 45m (opposed) | 1.5 | 1.0 | 90 | 1 | all |
| GC | 2022 | Two concepts, higher timeframe context | fvg_stacked_same_side 45m + volume_imbalance:formation 240m (opposed) | 2.0 | 0.75 | 90 | 1 | all |
| GC | 2023 | One concept | outside_bar_reversal 189m | 3.0 | 0.75 | 180 | 1 | all |
| GC | 2023 | Two concepts, same timeframe | proxy_value_acceptance 45m + volume_imbalance:formation 45m (opposed) | 1.5 | 1.0 | 90 | 1 | all |
| GC | 2023 | Two concepts, higher timeframe context | failed_auction_proxy 20m + vwap_reclaim 360m (opposed) | 1.5 | 1.0 | 90 | 1 | all |
| GC | 2024 | One concept | volatility_expansion 147m | 2.0 | 0.75 | 90 | 1 | all |
| GC | 2024 | Two concepts, same timeframe | shallow_retracement 45m + two_bar_reversal 45m (opposed) | 3.0 | 0.75 | 90 | 1 | all |
| GC | 2024 | Two concepts, higher timeframe context | liquidity_void 20m + nr4_breakout 30m (same) | 3.0 | 1.0 | 90 | 1 | all |
| GC | 2025 | One concept | reclaimed_block_proxy:formation 17m | 2.0 | 1.0 | 90 | 1 | all |
| GC | 2025 | Two concepts, same timeframe | volume_climax_reversal 90m + pin_bar 90m (same) | 3.0 | 0.75 | 90 | 1 | all |
| GC | 2025 | Two concepts, higher timeframe context | volatility_expansion 90m + vwap_reclaim 180m (same) | 3.0 | 1.0 | 90 | 1 | all |
| GC | 2026 | One concept | donchian_20 100m | 3.0 | 1.0 | 90 | 1 | all |
| GC | 2026 | Two concepts, same timeframe | breakout_with_4h_1h 90m + volatility_expansion 90m (same) | 3.0 | 1.0 | 90 | 1 | all |
| GC | 2026 | Two concepts, higher timeframe context | shallow_retracement 45m + two_bar_reversal 2D (same) | 3.0 | 1.0 | 180 | 1 | all |
| GC | 2026 | Three concepts, two higher frames | choch 15m + local_sweep 30m (same) + local_sweep 60m | 2.0 | 0.75 | 90 | 1 | all |

The annual file records each context alone, both contexts together, no context, and the flipped-side control. Standalone tables give all concepts by market and year. A profitable frame in that table is exploratory.

All **7,323** evaluation-ledger scenario rows were reconciled to an independent scalar minute replay. Price profiles still use minute volume approximations. The archive lacks trade-level and queue observations for venue-accurate fills.

- [Screen coverage](Grid_Coverage_By_Year.csv)
- [Standalone results by concept](Concept_Standalone_By_Year.csv)
- [Paired context contributions by concept and year](Concept_Context_Contribution_By_Year.csv)
- [Annual selection and ablations](Annual_Walk_Forward.csv)
- [Monte Carlo tails and adjusted p-values](Monte_Carlo_Session_Blocks.csv)
- [Gate decisions](Promotion_Verdict.json)
- [Frozen study](Frozen_Combination_Plan.json)
- [Independent bias audit](Independent_Audit.md)
- [Original concept definitions](definitions/Original_Definitions.md) and [expanded definitions](definitions/Expanded_Definitions.md)
- [Prior daily profile research](definitions/Expanded_ICT_Price_Action_and_Profile_Audit.md) and [identification bounds](definitions/Daily_Profile_Identification.csv)

Method context. [Technical-trading-rule data-snooping and the bootstrap](https://onlinelibrary.wiley.com/doi/10.1111/0022-1082.00163), [CME NQ specifications](https://www.cmegroup.com/markets/equities/nasdaq/e-mini-nasdaq-100.contractSpecs.html), [CME GC specifications](https://www.cmegroup.com/market-regulation/files/gold-futures-and-options-fact-card.pdf).
