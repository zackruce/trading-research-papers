# Risk pacing by Apex attempt age

The development lock selected {'EOD': 'front', 'Intraday': 'back'}. Retrospective qualifiers: none.

Attempt age is measured in calendar days from each first-of-month opening. The fixed, front, back and middle schedules each have the same 30-day average nominal risk. Trades keep the original entries, brackets, deadlines, quantity caps and four-tick quantity planning. The frozen book's conservative daily stop also suppresses subsequent legs in Intraday. Micro legs use full-size minute prices as proxies.

Fees and modeled slippage sum modeled fills through the terminal session. Net and profit factor use whole-session net marks, including on a drawdown day. Intraday termination may precede some fills on that session. A date can count twice when windows overlap. Planned dollars sum initial stop risk, fees and four-tick planning slippage for funded lots. Removing the tape gaps, weekends or integer contract constraints would change the comparison.

| Period | Account | Year | Policy | Ticks | Passes | DD | Unresolved | Funded legs | Contracts | Planned USD | Net USD | PF | Fees USD | Slippage USD | Repeated funded dates |
|---|---|---:|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Development | EOD | 2022 | fixed | 2 | 0/12 | 0 | 0 | 129 | 854 | 69,986.16 | 12,772.84 | 1.786 | 903.16 | 1,853.00 | 0 |
| Development | EOD | 2022 | fixed | 4 | 0/12 | 0 | 0 | 129 | 854 | 69,986.16 | 10,386.84 | 1.603 | 903.16 | 3,706.00 | 0 |
| Development | EOD | 2022 | front | 2 | 0/12 | 0 | 0 | 131 | 867 | 71,110.18 | 13,294.32 | 1.786 | 921.68 | 1,951.00 | 0 |
| Development | EOD | 2022 | front | 4 | 0/12 | 0 | 0 | 131 | 867 | 71,110.18 | 11,024.32 | 1.621 | 921.68 | 3,902.00 | 0 |
| Development | EOD | 2022 | back | 2 | 0/12 | 0 | 0 | 129 | 836 | 69,151.44 | 10,352.56 | 1.626 | 884.44 | 1,823.00 | 0 |
| Development | EOD | 2022 | back | 4 | 0/12 | 0 | 0 | 129 | 836 | 69,151.44 | 8,583.56 | 1.490 | 884.44 | 3,646.00 | 0 |
| Development | EOD | 2022 | middle | 2 | 0/12 | 0 | 0 | 133 | 855 | 71,248.70 | 14,056.30 | 1.884 | 914.20 | 1,990.00 | 0 |
| Development | EOD | 2022 | middle | 4 | 0/12 | 0 | 0 | 133 | 855 | 71,248.70 | 11,529.30 | 1.681 | 914.20 | 3,980.00 | 0 |
| Development | Intraday | 2022 | fixed | 2 | 0/12 | 0 | 0 | 146 | 458 | 57,192.32 | 9,455.18 | 1.447 | 491.32 | 1,078.00 | 1 |
| Development | Intraday | 2022 | fixed | 4 | 0/12 | 0 | 0 | 146 | 458 | 57,192.32 | 7,375.18 | 1.329 | 491.32 | 2,164.00 | 1 |
| Development | Intraday | 2022 | front | 2 | 0/12 | 0 | 0 | 148 | 455 | 57,404.20 | 10,675.30 | 1.519 | 493.20 | 1,148.00 | 1 |
| Development | Intraday | 2022 | front | 4 | 0/12 | 0 | 0 | 148 | 455 | 57,404.20 | 8,742.80 | 1.404 | 493.20 | 2,304.00 | 1 |
| Development | Intraday | 2022 | back | 2 | 0/12 | 0 | 0 | 146 | 457 | 57,325.28 | 7,664.22 | 1.342 | 490.28 | 1,077.00 | 1 |
| Development | Intraday | 2022 | back | 4 | 0/12 | 0 | 0 | 146 | 457 | 57,325.28 | 6,163.72 | 1.267 | 490.28 | 2,162.00 | 1 |
| Development | Intraday | 2022 | middle | 2 | 0/12 | 0 | 0 | 150 | 468 | 59,720.22 | 9,531.28 | 1.437 | 511.72 | 1,239.00 | 1 |
| Development | Intraday | 2022 | middle | 4 | 0/12 | 0 | 0 | 150 | 468 | 59,720.22 | 7,210.78 | 1.313 | 511.72 | 2,488.00 | 1 |
| Development | EOD | 2023 | fixed | 2 | 0/12 | 1 | 0 | 128 | 1,241 | 70,918.64 | 7,554.86 | 1.313 | 1,305.64 | 2,618.00 | 1 |
| Development | EOD | 2023 | fixed | 4 | 0/12 | 1 | 0 | 128 | 1,241 | 70,918.64 | 5,436.86 | 1.216 | 1,305.64 | 5,236.00 | 1 |
| Development | EOD | 2023 | front | 2 | 0/12 | 1 | 0 | 132 | 1,217 | 71,482.68 | 7,843.32 | 1.320 | 1,290.68 | 2,703.00 | 1 |
| Development | EOD | 2023 | front | 4 | 0/12 | 1 | 0 | 132 | 1,217 | 71,482.68 | 5,705.32 | 1.224 | 1,290.68 | 5,406.00 | 1 |
| Development | EOD | 2023 | back | 2 | 0/12 | 0 | 0 | 133 | 1,309 | 74,800.86 | 11,027.64 | 1.464 | 1,378.86 | 2,750.00 | 1 |
| Development | EOD | 2023 | back | 4 | 0/12 | 0 | 0 | 133 | 1,309 | 74,800.86 | 8,631.64 | 1.349 | 1,378.86 | 5,540.00 | 1 |
| Development | EOD | 2023 | middle | 2 | 0/12 | 2 | 0 | 128 | 1,226 | 70,779.04 | 4,874.46 | 1.194 | 1,300.04 | 2,750.00 | 0 |
| Development | EOD | 2023 | middle | 4 | 0/12 | 2 | 0 | 128 | 1,226 | 70,779.04 | 2,651.46 | 1.102 | 1,300.04 | 5,500.00 | 0 |
| Development | Intraday | 2023 | fixed | 2 | 0/12 | 0 | 0 | 137 | 638 | 55,796.02 | 6,160.48 | 1.276 | 678.52 | 1,415.00 | 0 |
| Development | Intraday | 2023 | fixed | 4 | 0/12 | 1 | 0 | 133 | 620 | 54,134.30 | 4,815.20 | 1.219 | 659.80 | 2,768.00 | 0 |
| Development | Intraday | 2023 | front | 2 | 0/12 | 1 | 0 | 136 | 618 | 54,967.72 | 3,861.78 | 1.172 | 667.72 | 1,512.00 | 0 |
| Development | Intraday | 2023 | front | 4 | 0/12 | 1 | 0 | 136 | 618 | 54,967.72 | 2,796.78 | 1.121 | 667.72 | 3,024.00 | 0 |
| Development | Intraday | 2023 | back | 2 | 0/12 | 0 | 0 | 138 | 650 | 57,283.50 | 8,397.00 | 1.381 | 693.50 | 1,441.00 | 0 |
| Development | Intraday | 2023 | back | 4 | 0/12 | 0 | 0 | 138 | 650 | 57,283.50 | 7,211.00 | 1.320 | 693.50 | 2,922.00 | 0 |
| Development | Intraday | 2023 | middle | 2 | 0/12 | 1 | 0 | 137 | 632 | 56,244.78 | 3,294.22 | 1.150 | 684.78 | 1,610.00 | 0 |
| Development | Intraday | 2023 | middle | 4 | 0/12 | 1 | 0 | 137 | 632 | 56,244.78 | 2,078.22 | 1.092 | 684.78 | 3,220.00 | 0 |
| Development | EOD | 2024 | fixed | 2 | 1/12 | 0 | 0 | 135 | 1,194 | 75,628.76 | 9,346.74 | 1.413 | 1,246.76 | 2,384.00 | 0 |
| Development | EOD | 2024 | fixed | 4 | 1/12 | 0 | 0 | 136 | 1,201 | 76,227.54 | 7,663.96 | 1.320 | 1,254.04 | 4,796.00 | 0 |
| Development | EOD | 2024 | front | 2 | 1/12 | 0 | 0 | 129 | 1,145 | 72,497.30 | 10,820.70 | 1.509 | 1,193.30 | 2,237.00 | 0 |
| Development | EOD | 2024 | front | 4 | 1/12 | 0 | 0 | 130 | 1,155 | 73,052.70 | 8,709.30 | 1.386 | 1,203.70 | 4,514.00 | 0 |
| Development | EOD | 2024 | back | 2 | 1/12 | 0 | 0 | 136 | 1,202 | 76,199.58 | 8,162.92 | 1.351 | 1,255.08 | 2,410.00 | 0 |
| Development | EOD | 2024 | back | 4 | 0/12 | 0 | 0 | 136 | 1,202 | 76,199.58 | 5,830.92 | 1.237 | 1,255.08 | 4,820.00 | 0 |
| Development | EOD | 2024 | middle | 2 | 1/12 | 0 | 0 | 137 | 1,198 | 76,157.92 | 10,651.58 | 1.469 | 1,253.42 | 2,413.00 | 0 |
| Development | EOD | 2024 | middle | 4 | 1/12 | 0 | 0 | 137 | 1,198 | 76,157.92 | 8,269.58 | 1.343 | 1,253.42 | 4,826.00 | 0 |
| Development | Intraday | 2024 | fixed | 2 | 1/12 | 1 | 0 | 130 | 523 | 52,950.42 | 10,732.58 | 1.492 | 548.92 | 1,048.00 | 1 |
| Development | Intraday | 2024 | fixed | 4 | 1/12 | 1 | 0 | 130 | 523 | 52,950.42 | 8,523.58 | 1.367 | 548.92 | 2,096.00 | 1 |
| Development | Intraday | 2024 | front | 2 | 0/12 | 0 | 0 | 129 | 524 | 52,558.96 | 10,338.04 | 1.479 | 547.46 | 1,015.00 | 1 |
| Development | Intraday | 2024 | front | 4 | 0/12 | 0 | 0 | 129 | 524 | 52,558.96 | 8,107.04 | 1.353 | 547.46 | 2,030.00 | 1 |
| Development | Intraday | 2024 | back | 2 | 1/12 | 1 | 0 | 128 | 513 | 51,577.52 | 9,982.98 | 1.454 | 538.52 | 1,026.00 | 0 |
| Development | Intraday | 2024 | back | 4 | 1/12 | 1 | 0 | 128 | 513 | 51,577.52 | 7,902.98 | 1.339 | 538.52 | 2,052.00 | 0 |
| Development | Intraday | 2024 | middle | 2 | 0/12 | 1 | 0 | 131 | 522 | 53,220.88 | 11,546.12 | 1.540 | 550.38 | 1,068.00 | 1 |
| Development | Intraday | 2024 | middle | 4 | 0/12 | 1 | 0 | 131 | 522 | 53,220.88 | 9,002.12 | 1.392 | 550.38 | 2,136.00 | 1 |
| Retrospective | EOD | 2025 | fixed | 2 | 0/12 | 1 | 0 | 121 | 871 | 67,242.84 | 3,493.66 | 1.165 | 905.84 | 1,725.00 | 0 |
| Retrospective | EOD | 2025 | fixed | 4 | 0/12 | 1 | 0 | 120 | 865 | 66,708.60 | 2,574.90 | 1.122 | 899.60 | 3,426.00 | 0 |
| Retrospective | EOD | 2025 | front | 2 | 0/12 | 1 | 0 | 120 | 844 | 66,221.26 | 3,897.24 | 1.194 | 877.76 | 1,671.00 | 0 |
| Retrospective | EOD | 2025 | front | 4 | 0/12 | 1 | 0 | 120 | 844 | 66,221.26 | 2,474.24 | 1.120 | 877.76 | 3,342.00 | 0 |
| Retrospective | Intraday | 2025 | fixed | 2 | 0/12 | 1 | 0 | 129 | 455 | 50,537.20 | 5,452.30 | 1.234 | 473.20 | 847.00 | 0 |
| Retrospective | Intraday | 2025 | fixed | 4 | 0/12 | 1 | 0 | 129 | 455 | 50,537.20 | 4,875.30 | 1.207 | 473.20 | 1,694.00 | 0 |
| Retrospective | Intraday | 2025 | back | 2 | 0/12 | 0 | 0 | 136 | 506 | 54,648.74 | 7,975.76 | 1.326 | 526.24 | 943.00 | 0 |
| Retrospective | Intraday | 2025 | back | 4 | 0/12 | 0 | 0 | 136 | 506 | 54,648.74 | 7,328.76 | 1.295 | 526.24 | 1,886.00 | 0 |
| Retrospective | EOD | 2026 | fixed | 2 | 0/10 | 0 | 0 | 121 | 505 | 63,097.20 | -1,340.20 | 0.925 | 525.20 | 1,000.00 | 0 |
| Retrospective | EOD | 2026 | fixed | 4 | 0/10 | 0 | 0 | 121 | 505 | 63,097.20 | -2,242.20 | 0.878 | 525.20 | 2,000.00 | 0 |
| Retrospective | EOD | 2026 | front | 2 | 0/10 | 0 | 0 | 120 | 498 | 62,923.92 | -242.92 | 0.986 | 517.92 | 985.00 | 0 |
| Retrospective | EOD | 2026 | front | 4 | 0/10 | 0 | 0 | 120 | 498 | 62,923.92 | -1,132.92 | 0.937 | 517.92 | 1,970.00 | 0 |
| Retrospective | Intraday | 2026 | fixed | 2 | 0/10 | 1 | 0 | 155 | 373 | 60,407.92 | 2,389.08 | 1.094 | 387.92 | 709.00 | 1 |
| Retrospective | Intraday | 2026 | fixed | 4 | 0/10 | 2 | 0 | 153 | 369 | 59,561.76 | 1,859.24 | 1.074 | 383.76 | 1,402.00 | 1 |
| Retrospective | Intraday | 2026 | back | 2 | 0/10 | 2 | 0 | 154 | 375 | 60,570.00 | 5,080.50 | 1.207 | 390.00 | 708.00 | 1 |
| Retrospective | Intraday | 2026 | back | 4 | 0/10 | 2 | 0 | 154 | 375 | 60,570.00 | 4,570.50 | 1.184 | 390.00 | 1,416.00 | 1 |

Both recent years have been examined in prior studies. A historical pass requires separate price-level replay and a new forward sample.
