# Cash-opening gap retracement and extension

The study compares the first 5- or 15-minute cash-session close to retrace at least half the opening gap with the first close to extend the gap equally far from the open. The prior complete cash close and today's open use the same dated contract. Trades enter one full minute after the decision and trade with or against the original gap sign. The minimum opening gap is 40 NQ ticks or 20 GC ticks. Development matches each arm by gap direction, magnitude and signal time. The ledgers label retracement as peer and extension as own.

1 of 192 rules passed development. 3 portfolios were scored and 2 account books were frozen. The checks reconciled 3,840 development metrics.

8 of 24 control strata met the support and matching rules, with 802 executable observations per arm.

Retrospective milestone none.

Report fees and modeled slippage in USD. Trade fills are modeled at full NQ and GC size. Trade win rate uses all simulated fills in each annual group.

| Account | Arm | Year | Ticks | Passes | Profitable attempts | Drawdown | Unresolved | Net USD | Daily PF | Trade PF | Winning trades | Fees USD | Slippage USD |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| EOD | peer | 2025 | 2 | 0/12 | 9/12 | 0 | 0 | 6,616.50 | 1.942 | 1.942 | 18/35 (51.4%) | 108.50 | 550.00 |
| EOD | peer | 2025 | 4 | 0/12 | 9/12 | 0 | 0 | 5,166.50 | 1.678 | 1.678 | 17/35 (48.6%) | 108.50 | 1,120.00 |
| EOD | own | 2025 | 2 | 0/12 | 6/12 | 0 | 0 | 4,517.70 | 1.608 | 1.608 | 15/33 (45.5%) | 102.30 | 510.00 |
| EOD | own | 2025 | 4 | 0/12 | 6/12 | 0 | 0 | 3,117.70 | 1.388 | 1.388 | 14/33 (42.4%) | 102.30 | 1,040.00 |
| Intraday | peer | 2025 | 2 | 0/12 | 9/12 | 0 | 0 | 6,616.50 | 1.942 | 1.942 | 18/35 (51.4%) | 108.50 | 550.00 |
| Intraday | peer | 2025 | 4 | 0/12 | 9/12 | 0 | 0 | 5,166.50 | 1.678 | 1.678 | 17/35 (48.6%) | 108.50 | 1,120.00 |
| Intraday | own | 2025 | 2 | 0/12 | 6/12 | 0 | 0 | 4,517.70 | 1.608 | 1.608 | 15/33 (45.5%) | 102.30 | 510.00 |
| Intraday | own | 2025 | 4 | 0/12 | 6/12 | 0 | 0 | 3,117.70 | 1.388 | 1.388 | 14/33 (42.4%) | 102.30 | 1,040.00 |
| EOD | peer | 2026 | 2 | 0/10 | 3/10 | 0 | 0 | -1,916.10 | 0.789 | 0.789 | 9/31 (29.0%) | 96.10 | 530.00 |
| EOD | peer | 2026 | 4 | 0/10 | 3/10 | 0 | 0 | -2,136.10 | 0.771 | 0.771 | 9/31 (29.0%) | 96.10 | 1,060.00 |
| EOD | own | 2026 | 2 | 0/10 | 1/10 | 0 | 0 | -1,473.70 | 0.812 | 0.812 | 8/27 (29.6%) | 83.70 | 460.00 |
| EOD | own | 2026 | 4 | 0/10 | 1/10 | 0 | 0 | -2,883.70 | 0.659 | 0.659 | 7/27 (25.9%) | 83.70 | 940.00 |
| Intraday | peer | 2026 | 2 | 0/10 | 3/10 | 0 | 0 | -1,916.10 | 0.789 | 0.789 | 9/31 (29.0%) | 96.10 | 530.00 |
| Intraday | peer | 2026 | 4 | 0/10 | 3/10 | 0 | 0 | -2,136.10 | 0.771 | 0.771 | 9/31 (29.0%) | 96.10 | 1,060.00 |
| Intraday | own | 2026 | 2 | 0/10 | 1/10 | 0 | 0 | -1,473.70 | 0.812 | 0.812 | 8/27 (29.6%) | 83.70 | 460.00 |
| Intraday | own | 2026 | 4 | 0/10 | 1/10 | 0 | 0 | -2,883.70 | 0.659 | 0.659 | 7/27 (25.9%) | 83.70 | 940.00 |
