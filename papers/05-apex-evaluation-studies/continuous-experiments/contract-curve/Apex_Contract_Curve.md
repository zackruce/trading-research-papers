# Dated-contract spread change before frozen NQ and GC entries

The spread is front close minus the nearest eligible deferred outright close. For each 15- or 30-minute change, both contracts had to print at both exact completed endpoints. The pair uses the preceding completed exchange session. The matched control uses front-only change on the same eligible dates. The original book supplies the unfiltered benchmark. Micro fills use full-size price proxies.

Through-2024 selections were {'EOD': None, 'Intraday': None}. Qualifiers were [].

The development screen selected neither account, so it ran no 2025 or 2026 performance replay. Before the branch lock, a January 2025 mapped member was sampled for CSV fields, timestamp conversion and market labels. That compatibility check did not feed fitting, feature coverage estimates or policy selection.

| Account | Leg | Year | Horizon | Exact / funded dates | Coverage gate |
|---|---|---:|---:|---:|---|
| EOD | GC 1 | 2022 | 15 min | 0/6 | False |
| EOD | GC 1 | 2023 | 15 min | 0/6 | False |
| EOD | GC 1 | 2024 | 15 min | 0/2 | False |
| EOD | NQ 2 | 2022 | 15 min | 17/125 | False |
| EOD | NQ 2 | 2023 | 15 min | 25/126 | False |
| EOD | NQ 2 | 2024 | 15 min | 24/136 | False |
| EOD | GC 1 | 2022 | 30 min | 0/6 | False |
| EOD | GC 1 | 2023 | 30 min | 0/6 | False |
| EOD | GC 1 | 2024 | 30 min | 0/2 | False |
| EOD | NQ 2 | 2022 | 30 min | 22/125 | False |
| EOD | NQ 2 | 2023 | 30 min | 24/126 | False |
| EOD | NQ 2 | 2024 | 30 min | 26/136 | False |
| Intraday | GC 1 | 2022 | 15 min | 0/6 | False |
| Intraday | GC 1 | 2023 | 15 min | 0/6 | False |
| Intraday | GC 1 | 2024 | 15 min | 0/2 | False |
| Intraday | NQ 2 | 2022 | 15 min | 60/124 | False |
| Intraday | NQ 2 | 2023 | 15 min | 77/120 | True |
| Intraday | NQ 2 | 2024 | 15 min | 77/118 | True |
| Intraday | NQ 3 | 2022 | 15 min | 3/18 | False |
| Intraday | NQ 3 | 2023 | 15 min | 5/14 | False |
| Intraday | NQ 3 | 2024 | 15 min | 5/14 | False |
| Intraday | GC 1 | 2022 | 30 min | 0/6 | False |
| Intraday | GC 1 | 2023 | 30 min | 0/6 | False |
| Intraday | GC 1 | 2024 | 30 min | 0/2 | False |
| Intraday | NQ 2 | 2022 | 30 min | 30/124 | False |
| Intraday | NQ 2 | 2023 | 30 min | 28/120 | False |
| Intraday | NQ 2 | 2024 | 30 min | 26/118 | False |
| Intraday | NQ 3 | 2022 | 30 min | 4/18 | False |
| Intraday | NQ 3 | 2023 | 30 min | 5/14 | False |
| Intraday | NQ 3 | 2024 | 30 min | 1/14 | False |

| Phase | Account | Year | Policy | Ticks | Passed | Drawdown | Unresolved | Net USD | Daily PF | Fees USD | Slippage USD |
|---|---|---:|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Development | EOD | 2022 | market | 2 | 0/12 | 0 | 0 | 13,028.86 | 1.802 | 915.64 | 1,877.00 |
| Development | EOD | 2022 | market | 4 | 0/12 | 0 | 0 | 10,618.86 | 1.616 | 915.64 | 3,754.00 |
| Development | EOD | 2022 | curve-15m-align | 2 | 0/12 | 0 | 0 | 564.54 | 1.367 | 50.96 | 92.00 |
| Development | EOD | 2022 | curve-15m-align | 4 | 0/12 | 0 | 0 | 488.54 | 1.308 | 50.96 | 184.00 |
| Development | EOD | 2022 | front-15m-align | 2 | 0/12 | 0 | 0 | -192.08 | 0.896 | 54.08 | 98.00 |
| Development | EOD | 2022 | front-15m-align | 4 | 0/12 | 0 | 0 | -267.08 | 0.860 | 54.08 | 196.00 |
| Development | EOD | 2022 | curve-15m-oppose | 2 | 0/12 | 0 | 0 | -1,636.24 | 0.134 | 58.24 | 112.00 |
| Development | EOD | 2022 | curve-15m-oppose | 4 | 0/12 | 0 | 0 | -1,731.24 | 0.121 | 58.24 | 224.00 |
| Development | EOD | 2022 | front-15m-oppose | 2 | 0/12 | 0 | 0 | -879.62 | 0.445 | 55.12 | 106.00 |
| Development | EOD | 2022 | front-15m-oppose | 4 | 0/12 | 0 | 0 | -975.62 | 0.409 | 55.12 | 212.00 |
| Development | EOD | 2022 | curve-30m-align | 2 | 0/12 | 0 | 0 | 738.50 | 1.449 | 78.00 | 144.00 |
| Development | EOD | 2022 | curve-30m-align | 4 | 0/12 | 0 | 0 | 607.50 | 1.352 | 78.00 | 288.00 |
| Development | EOD | 2022 | front-30m-align | 2 | 0/12 | 0 | 0 | 1,164.54 | 1.639 | 50.96 | 86.00 |
| Development | EOD | 2022 | front-30m-align | 4 | 0/12 | 0 | 0 | 1,110.54 | 1.597 | 50.96 | 172.00 |
| Development | EOD | 2022 | curve-30m-oppose | 2 | 0/12 | 0 | 0 | -288.18 | 0.867 | 69.68 | 128.00 |
| Development | EOD | 2022 | curve-30m-oppose | 4 | 0/12 | 0 | 0 | -390.18 | 0.825 | 69.68 | 256.00 |
| Development | EOD | 2022 | front-30m-oppose | 2 | 0/12 | 0 | 0 | -714.22 | 0.639 | 96.72 | 186.00 |
| Development | EOD | 2022 | front-30m-oppose | 4 | 0/12 | 0 | 0 | -893.22 | 0.574 | 96.72 | 372.00 |
| Development | Intraday | 2022 | market | 2 | 0/12 | 0 | 0 | 11,193.36 | 1.532 | 499.64 | 1,091.00 |
| Development | Intraday | 2022 | market | 4 | 0/12 | 0 | 0 | 9,103.36 | 1.409 | 499.64 | 2,190.00 |
| Development | Intraday | 2022 | curve-15m-align | 2 | 0/12 | 0 | 0 | -1,501.78 | 0.740 | 85.28 | 161.00 |
| Development | Intraday | 2022 | curve-15m-align | 4 | 0/12 | 0 | 0 | -1,611.78 | 0.723 | 85.28 | 322.00 |
| Development | Intraday | 2022 | front-15m-align | 2 | 0/12 | 0 | 0 | 1,404.42 | 1.256 | 106.08 | 191.00 |
| Development | Intraday | 2022 | front-15m-align | 4 | 0/12 | 0 | 0 | 1,272.42 | 1.230 | 106.08 | 382.00 |
| Development | Intraday | 2022 | curve-15m-oppose | 2 | 0/12 | 0 | 0 | 4,980.96 | 2.133 | 105.04 | 187.00 |
| Development | Intraday | 2022 | curve-15m-oppose | 4 | 0/12 | 0 | 0 | 4,839.96 | 2.088 | 105.04 | 374.00 |
| Development | Intraday | 2022 | front-15m-oppose | 2 | 0/12 | 0 | 0 | 2,074.76 | 1.444 | 84.24 | 157.00 |
| Development | Intraday | 2022 | front-15m-oppose | 4 | 0/12 | 0 | 0 | 1,955.76 | 1.414 | 84.24 | 314.00 |
| Development | Intraday | 2022 | curve-30m-align | 2 | 0/12 | 0 | 0 | 1,593.54 | 1.448 | 50.96 | 92.00 |
| Development | Intraday | 2022 | curve-30m-align | 4 | 0/12 | 0 | 0 | 1,531.54 | 1.428 | 50.96 | 184.00 |
| Development | Intraday | 2022 | front-30m-align | 2 | 0/12 | 0 | 0 | 2,136.82 | 1.881 | 43.68 | 77.00 |
| Development | Intraday | 2022 | front-30m-align | 4 | 0/12 | 0 | 0 | 2,082.82 | 1.853 | 43.68 | 154.00 |
| Development | Intraday | 2022 | curve-30m-oppose | 2 | 0/12 | 0 | 0 | 1,693.60 | 2.067 | 36.40 | 66.00 |
| Development | Intraday | 2022 | curve-30m-oppose | 4 | 0/12 | 0 | 0 | 1,639.60 | 2.025 | 36.40 | 132.00 |
| Development | Intraday | 2022 | front-30m-oppose | 2 | 0/12 | 0 | 0 | 2,078.28 | 1.764 | 44.72 | 80.00 |
| Development | Intraday | 2022 | front-30m-oppose | 4 | 0/12 | 0 | 0 | 2,020.28 | 1.738 | 44.72 | 160.00 |
| Development | EOD | 2023 | market | 2 | 0/12 | 1 | 0 | 9,302.26 | 1.383 | 1,347.24 | 2,698.00 |
| Development | EOD | 2023 | market | 4 | 0/12 | 1 | 0 | 7,104.26 | 1.281 | 1,347.24 | 5,396.00 |
| Development | EOD | 2023 | curve-15m-align | 2 | 0/12 | 0 | 0 | 1,600.82 | 2.307 | 95.68 | 174.00 |
| Development | EOD | 2023 | curve-15m-align | 4 | 0/12 | 0 | 0 | 1,461.82 | 2.141 | 95.68 | 348.00 |
| Development | EOD | 2023 | front-15m-align | 2 | 0/12 | 0 | 0 | 992.82 | 1.351 | 121.68 | 224.00 |
| Development | EOD | 2023 | front-15m-align | 4 | 0/12 | 0 | 0 | 832.82 | 1.287 | 121.68 | 448.00 |
| Development | EOD | 2023 | curve-15m-oppose | 2 | 0/12 | 0 | 0 | 1,510.00 | 1.492 | 156.00 | 290.00 |
| Development | EOD | 2023 | curve-15m-oppose | 4 | 0/12 | 0 | 0 | 1,281.00 | 1.406 | 156.00 | 580.00 |
| Development | EOD | 2023 | front-15m-oppose | 2 | 0/12 | 0 | 0 | 2,923.14 | 3.002 | 139.36 | 258.00 |
| Development | EOD | 2023 | front-15m-oppose | 4 | 0/12 | 0 | 0 | 2,697.14 | 2.758 | 139.36 | 516.00 |
| Development | EOD | 2023 | curve-30m-align | 2 | 0/12 | 0 | 0 | 1,951.58 | 4.094 | 75.92 | 146.00 |
| Development | EOD | 2023 | curve-30m-align | 4 | 0/12 | 0 | 0 | 1,805.58 | 3.715 | 75.92 | 292.00 |
| Development | EOD | 2023 | front-30m-align | 2 | 0/12 | 0 | 0 | -372.38 | 0.831 | 74.88 | 144.00 |
| Development | EOD | 2023 | front-30m-align | 4 | 0/12 | 0 | 0 | -493.38 | 0.780 | 74.88 | 288.00 |
| Development | EOD | 2023 | curve-30m-oppose | 2 | 0/12 | 0 | 0 | -158.80 | 0.962 | 176.80 | 340.00 |
| Development | EOD | 2023 | curve-30m-oppose | 4 | 0/12 | 0 | 0 | -424.80 | 0.900 | 176.80 | 680.00 |
| Development | EOD | 2023 | front-30m-oppose | 2 | 0/12 | 0 | 0 | 2,732.72 | 2.352 | 163.28 | 314.00 |
| Development | EOD | 2023 | front-30m-oppose | 4 | 0/12 | 0 | 0 | 2,455.72 | 2.167 | 163.28 | 628.00 |
| Development | Intraday | 2023 | market | 2 | 0/12 | 0 | 0 | 6,188.30 | 1.265 | 696.20 | 1,443.00 |
| Development | Intraday | 2023 | market | 4 | 0/12 | 1 | 0 | 5,160.30 | 1.217 | 696.20 | 2,886.00 |
| Development | Intraday | 2023 | curve-15m-align | 2 | 0/12 | 0 | 0 | 4,541.28 | 1.909 | 174.72 | 326.00 |
| Development | Intraday | 2023 | curve-15m-align | 4 | 0/12 | 0 | 0 | 4,284.28 | 1.844 | 174.72 | 652.00 |
| Development | Intraday | 2023 | front-15m-align | 2 | 0/12 | 0 | 0 | 2,747.34 | 1.374 | 186.16 | 335.00 |
| Development | Intraday | 2023 | front-15m-align | 4 | 0/12 | 0 | 0 | 2,516.34 | 1.337 | 186.16 | 670.00 |
| Development | Intraday | 2023 | curve-15m-oppose | 2 | 0/12 | 0 | 0 | 5,390.18 | 1.717 | 216.32 | 368.00 |
| Development | Intraday | 2023 | curve-15m-oppose | 4 | 0/12 | 0 | 0 | 5,149.18 | 1.675 | 216.32 | 736.00 |
| Development | Intraday | 2023 | front-15m-oppose | 2 | 0/12 | 0 | 0 | 6,919.60 | 2.237 | 218.40 | 385.00 |
| Development | Intraday | 2023 | front-15m-oppose | 4 | 0/12 | 0 | 0 | 6,632.60 | 2.168 | 218.40 | 770.00 |
| Development | Intraday | 2023 | curve-30m-align | 2 | 0/12 | 0 | 0 | 4,404.82 | 3.671 | 69.68 | 113.00 |
| Development | Intraday | 2023 | curve-30m-align | 4 | 0/12 | 0 | 0 | 4,330.82 | 3.586 | 69.68 | 226.00 |
| Development | Intraday | 2023 | front-30m-align | 2 | 0/12 | 0 | 0 | 2,886.28 | 2.445 | 70.72 | 120.00 |
| Development | Intraday | 2023 | front-30m-align | 4 | 0/12 | 0 | 0 | 2,804.28 | 2.383 | 70.72 | 240.00 |
| Development | Intraday | 2023 | curve-30m-oppose | 2 | 0/12 | 0 | 0 | 1,391.26 | 1.500 | 84.24 | 139.00 |
| Development | Intraday | 2023 | curve-30m-oppose | 4 | 0/12 | 0 | 0 | 1,300.26 | 1.459 | 84.24 | 278.00 |
| Development | Intraday | 2023 | front-30m-oppose | 2 | 0/12 | 0 | 0 | 3,115.44 | 2.302 | 92.56 | 150.00 |
| Development | Intraday | 2023 | front-30m-oppose | 4 | 0/12 | 0 | 0 | 3,016.44 | 2.234 | 92.56 | 300.00 |
| Development | EOD | 2024 | market | 2 | 1/12 | 0 | 0 | 10,892.90 | 1.482 | 1,268.60 | 2,426.00 |
| Development | EOD | 2024 | market | 4 | 1/12 | 0 | 0 | 8,541.90 | 1.356 | 1,268.60 | 4,852.00 |
| Development | EOD | 2024 | curve-15m-align | 2 | 0/12 | 0 | 0 | -217.80 | 0.895 | 124.80 | 230.00 |
| Development | EOD | 2024 | curve-15m-align | 4 | 0/12 | 0 | 0 | -405.80 | 0.815 | 124.80 | 460.00 |
| Development | EOD | 2024 | front-15m-align | 2 | 0/12 | 0 | 0 | 27.86 | 1.014 | 94.64 | 172.00 |
| Development | EOD | 2024 | front-15m-align | 4 | 0/12 | 0 | 0 | -98.14 | 0.952 | 94.64 | 344.00 |
| Development | EOD | 2024 | curve-15m-oppose | 2 | 0/12 | 0 | 0 | 518.04 | 1.340 | 76.96 | 148.00 |
| Development | EOD | 2024 | curve-15m-oppose | 4 | 0/12 | 0 | 0 | 392.04 | 1.248 | 76.96 | 296.00 |
| Development | EOD | 2024 | front-15m-oppose | 2 | 0/12 | 0 | 0 | 1,546.66 | 2.275 | 99.84 | 192.00 |
| Development | EOD | 2024 | front-15m-oppose | 4 | 0/12 | 0 | 0 | 1,372.66 | 2.080 | 99.84 | 384.00 |
| Development | EOD | 2024 | curve-30m-align | 2 | 0/12 | 0 | 0 | -1,006.16 | 0.633 | 108.16 | 198.00 |
| Development | EOD | 2024 | curve-30m-align | 4 | 0/12 | 0 | 0 | -1,160.16 | 0.589 | 108.16 | 396.00 |
| Development | EOD | 2024 | front-30m-align | 2 | 0/12 | 0 | 0 | 3,312.82 | 2.409 | 121.68 | 211.00 |
| Development | EOD | 2024 | front-30m-align | 4 | 0/12 | 0 | 0 | 3,154.82 | 2.290 | 121.68 | 422.00 |
| Development | EOD | 2024 | curve-30m-oppose | 2 | 0/12 | 0 | 0 | 4,711.34 | 5.752 | 108.16 | 195.00 |
| Development | EOD | 2024 | curve-30m-oppose | 4 | 0/12 | 0 | 0 | 4,541.34 | 5.319 | 108.16 | 390.00 |
| Development | EOD | 2024 | front-30m-oppose | 2 | 0/12 | 0 | 0 | 160.20 | 1.100 | 98.80 | 190.00 |
| Development | EOD | 2024 | front-30m-oppose | 4 | 0/12 | 0 | 0 | -13.80 | 0.992 | 98.80 | 380.00 |
| Development | Intraday | 2024 | market | 2 | 1/12 | 1 | 0 | 13,924.60 | 1.639 | 561.40 | 1,062.00 |
| Development | Intraday | 2024 | market | 4 | 1/12 | 1 | 0 | 11,711.60 | 1.505 | 561.40 | 2,124.00 |
| Development | Intraday | 2024 | curve-15m-align | 2 | 0/12 | 0 | 0 | 8,440.34 | 2.096 | 212.16 | 371.00 |
| Development | Intraday | 2024 | curve-15m-align | 4 | 0/12 | 0 | 0 | 7,542.34 | 1.889 | 212.16 | 742.00 |
| Development | Intraday | 2024 | front-15m-align | 2 | 0/12 | 0 | 0 | 7,185.30 | 1.995 | 187.20 | 322.00 |
| Development | Intraday | 2024 | front-15m-align | 4 | 0/12 | 0 | 0 | 6,975.30 | 1.953 | 187.20 | 644.00 |
| Development | Intraday | 2024 | curve-15m-oppose | 2 | 0/12 | 0 | 0 | 2,212.62 | 1.396 | 126.88 | 225.00 |
| Development | Intraday | 2024 | curve-15m-oppose | 4 | 0/12 | 0 | 0 | 2,064.62 | 1.365 | 126.88 | 450.00 |
| Development | Intraday | 2024 | front-15m-oppose | 2 | 0/12 | 0 | 0 | 2,959.44 | 1.523 | 144.56 | 263.00 |
| Development | Intraday | 2024 | front-15m-oppose | 4 | 0/12 | 0 | 0 | 2,127.44 | 1.332 | 144.56 | 526.00 |
| Development | Intraday | 2024 | curve-30m-align | 2 | 0/12 | 0 | 0 | 3,840.46 | 3.275 | 53.04 | 94.00 |
| Development | Intraday | 2024 | curve-30m-align | 4 | 0/12 | 0 | 0 | 3,421.46 | 2.654 | 53.04 | 188.00 |
| Development | Intraday | 2024 | front-30m-align | 2 | 0/12 | 0 | 0 | 5,147.98 | 3.888 | 65.52 | 120.00 |
| Development | Intraday | 2024 | front-30m-align | 4 | 0/12 | 0 | 0 | 5,048.98 | 3.809 | 65.52 | 240.00 |
| Development | Intraday | 2024 | curve-30m-oppose | 2 | 0/12 | 0 | 0 | 2,525.00 | 2.437 | 52.00 | 91.00 |
| Development | Intraday | 2024 | curve-30m-oppose | 4 | 0/12 | 0 | 0 | 2,460.00 | 2.386 | 52.00 | 182.00 |
| Development | Intraday | 2024 | front-30m-oppose | 2 | 0/12 | 0 | 0 | 1,628.72 | 2.301 | 33.28 | 53.00 |
| Development | Intraday | 2024 | front-30m-oppose | 4 | 0/12 | 0 | 0 | 1,249.72 | 1.767 | 33.28 | 106.00 |
