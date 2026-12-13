# Independent verification of timing and results

Two read-only subagent reviews covered the code and the finished results. The finished-results review independently reconstructed checks from the saved artifacts without importing the study. The main run also replayed the recorded fills with a separate scalar implementation.

## Timing and execution

- An opening print already through a resting stop or target is processed before the minute's later range. If both levels are reached inside the minute and the order is unknown, the replay applies the adverse stop-first rule. A target needs an additional tick of penetration. The opening priority correction was made before the final screen and selection.
- Higher-timeframe context becomes eligible only when known by the opening of the lower-timeframe signal candle. Calendar bars become eligible at the first observed open of the next period. The audit reproduced the weekly case where the last observed daily bar was Thursday. All 858 actual calendar-frame and market availability sequences were sorted. A future archive with an entirely missing intervening calendar period would need to pass this check again before relying on the joins.
- The main study compared 154,778,568 signal decisions against data truncated at their decision times, checked 1,025,942 as-of join rows and checked 208,465 entry quotes. Tests covered FVG retests, confirmed pivot timing, recent and older contract identifiers, same-timeframe bars, weekend reopenings and missing quotes.
- As a witness from the actual NQ ledger, the January 31, 2024 short used 1-hour context available at 00:00 UTC and 2-hour context available at 21:00 UTC the previous day. The trigger opened at 00:05 and completed at 00:10. The modeled entry was at 00:11 and the target exit at 01:28, with $350 net after fees.

## Selection, controls and Monte Carlo

- All 10 evaluation-year locks and 36 selected recipes used years strictly earlier than their evaluation year. The code hash recorded in all locks matches the validation source. The price and volume archive was used in prior exploratory work, so these are retrospective out-of-year results.
- The finished-results reviewer checked arithmetic, fees, context availability, confirmation-to-entry order and the reconciliation of 7,323 ledger scenario rows to 28,668 daily return rows. The main report reproduced the same 7,323 rows against the minute bars using a separate fill implementation. These scenario rows include the three slippage settings.
- The reviewer independently regenerated all 72 published bootstrap totals, intervals, simulated loss frequencies and adjusted p-values using the locked seed, 3,000 resamples for each block size and separate circular blocks within each historical year. The correction covers the 24 locked evaluation comparisons. The four-tick cost scenario is reported separately from the two-tick bootstrap.
- The 2024 NQ three-concept recipe produced 26 trades and $3,815 at two ticks. The same trigger alone lost $3,765. The one-hour context alone made $4,735 and the two-hour context alone made $1,565. The second filter therefore reduced net by $920 relative to the one-hour context alone in that year.

Minute bars reveal price ranges and total volume. True volume at price, queue priority, market impact and the order of prints within a minute are beyond the observed data. The audit verifies the stated simulation and fill conventions.
