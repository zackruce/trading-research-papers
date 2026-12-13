# Why the mixed-book filter skipped 48 trades

All 48 were modeled entries in the original four-tick Intraday replay and were skipped by the frozen one-stop filter in Jan–Oct 2026. Every original fill, exit, fee and slippage was recomputed against the approved dated one-minute archive for these trades and their comparison groups. The original two-tick execution was also checked. NQ micro legs use the full-size price path. The minute trace includes the full exit bar for audit, but path milestones use only closes before that minute to avoid using prices after exit.

## What actually closed the trades

| Outcome | Modeled exit | Trades | Net |
|---|---|---:|---:|
| win | target | 6 | $5,630.94 |
| win | time exit | 16 | $4,712.18 |
| loss | stop touched | 23 | -$8,206.00 |
| loss | time exit | 3 | -$271.70 |

## What was visible before entry and what happened afterward

R means the original stop distance. Recovery is the share of the largest adverse close-to-close move retraced by the decision. A recovery above 100% means price recovered beyond the earlier close. The retained comparison uses only the same market and strategy leg as the skipped trades. The last two columns count any qualifying completed close before the exit bar, regardless of when it occurred.

| Period | Filter decision | Outcome | Trades | Net | Median adverse move (R) | Median recovery | Median last 5m signed move (R) | Close ≥ +0.5R | Close ≤ −0.5R |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|
| 2026 | skip | win | 22 | $10,343.12 | 1.34 | 10% | -0.08 | 21/22 | 7/22 |
| 2026 | skip | loss | 26 | -$8,477.70 | 1.19 | 19% | -0.07 | 11/26 | 24/26 |
| 2026 | take | win | 38 | $16,096.56 | 0.61 | 102% | 0.26 | 36/38 | 7/38 |
| 2026 | take | loss | 49 | -$16,331.32 | 0.61 | 104% | 0.29 | 14/49 | 47/49 |
| 2025 | skip | win | 18 | $8,411.54 | 1.25 | 20% | -0.10 | 18/18 | 5/18 |
| 2025 | skip | loss | 32 | -$11,235.74 | 1.30 | 17% | -0.13 | 12/32 | 26/32 |
| 2025 | take | win | 40 | $21,517.60 | 0.56 | 115% | 0.27 | 38/40 | 8/40 |
| 2025 | take | loss | 43 | -$14,552.76 | 0.56 | 84% | 0.13 | 12/43 | 40/43 |

## First five minutes after entry

The denominator includes trades that exited before five complete minutes elapsed. Such trades contribute only their actual, completed in-trade closes. These observations concern management of an open trade. They were unavailable for the original entry.

| Outcome | Trades | Closed at +0.5R or better | Closed at −0.5R or worse | Exited before five full closes | Changed win/loss at two ticks |
|---|---:|---:|---:|---:|---:|
| win | 22 | 7 | 3 | 0 | 0 |
| loss | 26 | 6 | 12 | 4 | 0 |

## All 48 trades

| Decision (ET) | Market and side | Outcome | Net | What was known before entry | What the price path did |
|---|---|---|---:|---|---|
| 2026-01-05T09:46-05:00 | NQ long | win | $241.38 | Largest adverse move 1.58R. Recovered 69% of that move by decision. | Time exit in minute 61. First completed close at +0.5R or better after 23 min. First completed close at -0.5R or worse after 2 min. |
| 2026-01-09T09:46-05:00 | NQ short | loss | -$339.08 | Largest adverse move 1.16R. Recovered 13% of that move by decision. | Stop touched in minute 40. First completed close at +0.5R or better after 2 min. First completed close at -0.5R or worse after 36 min. |
| 2026-01-12T09:46-05:00 | NQ short | loss | -$355.62 | Largest adverse move 1.56R. Recovered 39% of that move by decision. | Stop touched in minute 5. First completed close at -0.5R or worse after 4 min. |
| 2026-01-13T09:46-05:00 | NQ short | win | $1,046.88 | Largest adverse move 1.31R. Recovered 69% of that move by decision. | Target in minute 41. First completed close at +0.5R or better after 5 min. |
| 2026-01-14T09:46-05:00 | NQ long | loss | -$408.12 | Largest adverse move 2.45R. Recovered 0% of that move by decision. | Stop touched in minute 13. First completed close at -0.5R or worse after 7 min. |
| 2026-01-16T09:46-05:00 | NQ long | loss | -$355.62 | Largest adverse move 1.09R. Recovered 21% of that move by decision. | Stop touched in minute 8. First completed close at -0.5R or worse after 7 min. |
| 2026-01-28T09:46-05:00 | NQ long | loss | -$355.62 | Largest adverse move 1.06R. Recovered 116% of that move by decision. | Stop touched in minute 29. First completed close at -0.5R or worse after 2 min. |
| 2026-02-05T09:46-05:00 | NQ short | win | $623.96 | Largest adverse move 1.56R. Recovered 2% of that move by decision. | Time exit in minute 61. First completed close at +0.5R or better after 9 min. |
| 2026-02-09T09:46-05:00 | NQ short | loss | -$363.08 | Largest adverse move 1.80R. Recovered 9% of that move by decision. | Stop touched in minute 50. First completed close at +0.5R or better after 5 min. First completed close at -0.5R or worse after 29 min. |
| 2026-02-23T09:46-05:00 | NQ long | loss | -$366.12 | Largest adverse move 2.53R. Recovered 0% of that move by decision. | Stop touched in minute 19. First completed close at +0.5R or better after 4 min. First completed close at -0.5R or worse after 18 min. |
| 2026-02-24T09:46-05:00 | NQ short | loss | -$376.62 | Largest adverse move 3.29R. Recovered 0% of that move by decision. | Stop touched in minute 41. First completed close at +0.5R or better after 9 min. First completed close at -0.5R or worse after 38 min. |
| 2026-03-09T09:46-04:00 | NQ long | win | $356.46 | Largest adverse move 1.36R. Recovered 0% of that move by decision. | Time exit in minute 61. First completed close at +0.5R or better after 18 min. First completed close at -0.5R or worse after 7 min. |
| 2026-03-10T09:46-04:00 | NQ long | loss | -$412.08 | Largest adverse move 1.02R. Recovered 47% of that move by decision. | Stop touched in minute 12. First completed close at -0.5R or worse after 1 min. |
| 2026-03-26T09:46-04:00 | NQ short | win | $172.92 | Largest adverse move 1.14R. Recovered 0% of that move by decision. | Time exit in minute 61. First completed close at -0.5R or worse after 5 min. |
| 2026-04-23T09:46-04:00 | NQ short | win | $172.38 | Largest adverse move 1.08R. Recovered 10% of that move by decision. | Time exit in minute 61. First completed close at +0.5R or better after 10 min. |
| 2026-04-28T09:46-04:00 | NQ short | win | $511.92 | Largest adverse move 1.73R. Recovered 12% of that move by decision. | Time exit in minute 61. First completed close at +0.5R or better after 9 min. |
| 2026-05-11T09:46-04:00 | NQ long | loss | -$307.08 | Largest adverse move 1.09R. Recovered 65% of that move by decision. | Stop touched in minute 9. First completed close at -0.5R or worse after 4 min. |
| 2026-05-12T09:46-04:00 | NQ short | win | $855.92 | Largest adverse move 1.54R. Recovered 7% of that move by decision. | Target in minute 45. First completed close at +0.5R or better after 1 min. |
| 2026-05-15T09:46-04:00 | NQ long | win | $1,057.92 | Largest adverse move 1.21R. Recovered 0% of that move by decision. | Target in minute 35. First completed close at +0.5R or better after 2 min. |
| 2026-05-20T09:46-04:00 | NQ long | loss | -$300.08 | Largest adverse move 1.48R. Recovered 85% of that move by decision. | Stop touched in minute 3. |
| 2026-05-28T09:46-04:00 | NQ long | win | $907.92 | Largest adverse move 1.55R. Recovered 0% of that move by decision. | Target in minute 27. First completed close at +0.5R or better after 6 min. |
| 2026-06-03T09:46-04:00 | NQ long | loss | -$408.12 | Largest adverse move 2.90R. Recovered 0% of that move by decision. | Stop touched in minute 3. First completed close at -0.5R or worse after 2 min. |
| 2026-06-04T09:46-04:00 | NQ short | loss | -$419.08 | Largest adverse move 1.04R. Recovered 141% of that move by decision. | Stop touched in minute 39. First completed close at +0.5R or better after 20 min. First completed close at -0.5R or worse after 2 min. |
| 2026-06-10T09:46-04:00 | NQ short | loss | -$388.04 | Largest adverse move 1.55R. Recovered 0% of that move by decision. | Stop touched in minute 48. First completed close at -0.5R or worse after 2 min. |
| 2026-06-12T09:46-04:00 | NQ long | win | $180.46 | Largest adverse move 1.14R. Recovered 0% of that move by decision. | Time exit in minute 61. First completed close at +0.5R or better after 14 min. |
| 2026-06-24T09:46-04:00 | NQ short | loss | -$250.04 | Largest adverse move 1.33R. Recovered 82% of that move by decision. | Stop touched in minute 60. First completed close at +0.5R or better after 2 min. First completed close at -0.5R or worse after 5 min. |
| 2026-06-29T09:46-04:00 | NQ long | loss | -$402.08 | Largest adverse move 1.04R. Recovered 155% of that move by decision. | Stop touched in minute 9. |
| 2026-07-13T09:46-04:00 | NQ long | loss | -$349.08 | Largest adverse move 2.13R. Recovered 0% of that move by decision. | Stop touched in minute 30. First completed close at +0.5R or better after 13 min. First completed close at -0.5R or worse after 5 min. |
| 2026-07-16T09:46-04:00 | NQ long | win | $553.92 | Largest adverse move 2.27R. Recovered 0% of that move by decision. | Time exit in minute 61. First completed close at +0.5R or better after 14 min. |
| 2026-07-23T09:46-04:00 | NQ short | win | $380.46 | Largest adverse move 1.32R. Recovered 10% of that move by decision. | Time exit in minute 61. First completed close at +0.5R or better after 3 min. |
| 2026-07-27T09:46-04:00 | NQ short | win | $830.92 | Largest adverse move 1.16R. Recovered 135% of that move by decision. | Target in minute 32. First completed close at +0.5R or better after 11 min. First completed close at -0.5R or worse after 4 min. |
| 2026-08-03T09:46-04:00 | NQ short | loss | -$440.08 | Largest adverse move 1.41R. Recovered 8% of that move by decision. | Stop touched in minute 9. First completed close at -0.5R or worse after 2 min. |
| 2026-08-05T09:46-04:00 | NQ long | loss | -$332.08 | Largest adverse move 1.03R. Recovered 119% of that move by decision. | Stop touched in minute 16. First completed close at -0.5R or worse after 15 min. |
| 2026-08-06T09:46-04:00 | NQ short | loss | -$412.08 | Largest adverse move 2.00R. Recovered 0% of that move by decision. | Stop touched in minute 24. First completed close at -0.5R or worse after 5 min. |
| 2026-08-10T09:46-04:00 | NQ long | win | $328.92 | Largest adverse move 1.04R. Recovered 38% of that move by decision. | Time exit in minute 61. First completed close at +0.5R or better after 20 min. |
| 2026-08-17T09:46-04:00 | NQ long | win | $158.88 | Largest adverse move 1.07R. Recovered 5% of that move by decision. | Time exit in minute 61. First completed close at +0.5R or better after 3 min. |
| 2026-08-18T09:46-04:00 | NQ short | win | $205.38 | Largest adverse move 1.71R. Recovered 58% of that move by decision. | Time exit in minute 61. First completed close at +0.5R or better after 9 min. |
| 2026-08-19T09:46-04:00 | NQ long | loss | -$278.04 | Largest adverse move 1.19R. Recovered 21% of that move by decision. | Stop touched in minute 3. First completed close at -0.5R or worse after 2 min. |
| 2026-08-24T09:46-04:00 | NQ long | win | $344.92 | Largest adverse move 2.21R. Recovered 0% of that move by decision. | Time exit in minute 61. First completed close at +0.5R or better after 47 min. First completed close at -0.5R or worse after 6 min. |
| 2026-08-28T09:46-04:00 | NQ short | win | $931.38 | Largest adverse move 2.00R. Recovered 14% of that move by decision. | Target in minute 27. First completed close at +0.5R or better after 5 min. |
| 2026-08-31T09:46-04:00 | NQ long | win | $10.38 | Largest adverse move 1.78R. Recovered 23% of that move by decision. | Time exit in minute 61. First completed close at +0.5R or better after 1 min. First completed close at -0.5R or worse after 20 min. |
| 2026-09-23T09:46-04:00 | NQ long | loss | -$345.12 | Largest adverse move 1.13R. Recovered 2% of that move by decision. | Stop touched in minute 17. First completed close at -0.5R or worse after 8 min. |
| 2026-09-24T09:46-04:00 | NQ short | win | $66.92 | Largest adverse move 1.24R. Recovered 12% of that move by decision. | Time exit in minute 61. First completed close at +0.5R or better after 7 min. |
| 2026-09-25T09:46-04:00 | NQ short | win | $402.92 | Largest adverse move 1.21R. Recovered 24% of that move by decision. | Time exit in minute 61. First completed close at +0.5R or better after 18 min. First completed close at -0.5R or worse after 9 min. |
| 2026-10-26T09:46-04:00 | NQ short | loss | -$243.04 | Largest adverse move 1.18R. Recovered 65% of that move by decision. | Stop touched in minute 53. First completed close at +0.5R or better after 12 min. First completed close at -0.5R or worse after 31 min. |
| 2026-10-27T09:46-04:00 | NQ short | loss | -$195.08 | Largest adverse move 1.19R. Recovered 18% of that move by decision. | Time exit in minute 61. First completed close at +0.5R or better after 3 min. First completed close at -0.5R or worse after 47 min. |
| 2026-10-29T09:46-04:00 | NQ short | loss | -$31.54 | Largest adverse move 1.11R. Recovered 0% of that move by decision. | Time exit in minute 61. First completed close at +0.5R or better after 3 min. First completed close at -0.5R or worse after 16 min. |
| 2026-10-30T09:46-04:00 | NQ short | loss | -$45.08 | Largest adverse move 1.18R. Recovered 55% of that move by decision. | Time exit in minute 61. First completed close at +0.5R or better after 25 min. First completed close at -0.5R or worse after 13 min. |

The trade file includes the two-tick comparison, original brackets and the time price reached each completed-close milestone. The market tape establishes modeled exit mechanics and observable price progression. It cannot establish participant intent or tick-by-tick fill order. These trades and the 2025 comparison were already seen. Their patterns are hypotheses only. No threshold was tuned, no strategy was changed, and no untouched period was opened in this review.
