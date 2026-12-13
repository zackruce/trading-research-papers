# Round-price proximity before frozen NQ and GC entries

The last completed one-minute close from the dated outright contract determines proximity. The original risk size, bracket and exit remain in force. The half-grid comparison matches funded counts by leg and side through 2024. Exact grid closes and midpoint ties are counted separately from directional entries. This is a price-level test using minute bars. Micro fills use full-size price proxies. Profit factor is gross positive net days divided by the absolute sum of negative net days.

The through-2024 selections were {'EOD': None, 'Intraday': None}.
Retrospective qualifiers were [].

Neither account advanced past the development screen. This branch left both later years unopened.

The funded counts below pool development years. The coverage file also records every individual year.

| Account | Policy | Leg | Funded | Exact round | Exact shifted | Round midpoint | Shifted midpoint | Primary | Half-grid |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|
| EOD | before-10 | GC 1 | 14 | 0 | 0 | 0 | 0 | 4 | 3 |
| EOD | before-10 | NQ 2 | 387 | 1 | 0 | 0 | 1 | 49 | 49 |
| EOD | before-20 | GC 1 | 14 | 0 | 0 | 0 | 0 | 6 | 3 |
| EOD | before-20 | NQ 2 | 387 | 1 | 0 | 0 | 1 | 87 | 87 |
| EOD | after-10 | GC 1 | 14 | 0 | 0 | 0 | 0 | 0 | 0 |
| EOD | after-10 | NQ 2 | 387 | 1 | 0 | 0 | 1 | 41 | 40 |
| EOD | after-20 | GC 1 | 14 | 0 | 0 | 0 | 0 | 0 | 0 |
| EOD | after-20 | NQ 2 | 387 | 1 | 0 | 0 | 1 | 80 | 80 |
| Intraday | before-10 | GC 1 | 14 | 0 | 0 | 0 | 0 | 4 | 3 |
| Intraday | before-10 | NQ 2 | 362 | 0 | 1 | 1 | 0 | 35 | 35 |
| Intraday | before-10 | NQ 3 | 46 | 0 | 1 | 1 | 0 | 6 | 6 |
| Intraday | before-20 | GC 1 | 14 | 0 | 0 | 0 | 0 | 6 | 3 |
| Intraday | before-20 | NQ 2 | 362 | 0 | 1 | 1 | 0 | 86 | 84 |
| Intraday | before-20 | NQ 3 | 46 | 0 | 1 | 1 | 0 | 12 | 12 |
| Intraday | after-10 | GC 1 | 14 | 0 | 0 | 0 | 0 | 0 | 0 |
| Intraday | after-10 | NQ 2 | 362 | 0 | 1 | 1 | 0 | 33 | 33 |
| Intraday | after-10 | NQ 3 | 46 | 0 | 1 | 1 | 0 | 2 | 2 |
| Intraday | after-20 | GC 1 | 14 | 0 | 0 | 0 | 0 | 0 | 0 |
| Intraday | after-20 | NQ 2 | 362 | 0 | 1 | 1 | 0 | 70 | 70 |
| Intraday | after-20 | NQ 3 | 46 | 0 | 1 | 1 | 0 | 6 | 6 |

| Phase | Account | Year | Policy | Ticks | Passed | Drawdown | Unresolved | Net USD | Daily PF | Fees USD | Slippage USD |
|---|---|---:|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Development | EOD | 2022 | market | 2 | 0/12 | 0 | 0 | 13,028.86 | 1.802 | 915.64 | 1,877.00 |
| Development | EOD | 2022 | market | 4 | 0/12 | 0 | 0 | 10,618.86 | 1.616 | 915.64 | 3,754.00 |
| Development | EOD | 2022 | before-10 | 2 | 0/12 | 0 | 0 | 2,400.86 | 2.881 | 125.64 | 289.00 |
| Development | EOD | 2022 | before-10 | 4 | 0/12 | 0 | 0 | 1,936.86 | 2.180 | 125.64 | 578.00 |
| Development | EOD | 2022 | half-grid-before-10 | 2 | 0/12 | 0 | 0 | 1,959.52 | 2.029 | 121.48 | 287.00 |
| Development | EOD | 2022 | half-grid-before-10 | 4 | 0/12 | 0 | 0 | 1,133.52 | 1.497 | 121.48 | 574.00 |
| Development | EOD | 2022 | before-20 | 2 | 0/12 | 0 | 0 | 7,967.02 | 3.243 | 251.48 | 507.00 |
| Development | EOD | 2022 | before-20 | 4 | 0/12 | 0 | 0 | 7,331.02 | 2.842 | 251.48 | 1,014.00 |
| Development | EOD | 2022 | half-grid-before-20 | 2 | 0/12 | 0 | 0 | 3,816.52 | 2.119 | 225.48 | 481.00 |
| Development | EOD | 2022 | half-grid-before-20 | 4 | 0/12 | 0 | 0 | 2,823.52 | 1.732 | 225.48 | 962.00 |
| Development | EOD | 2022 | after-10 | 2 | 0/12 | 0 | 0 | -291.04 | 0.845 | 79.04 | 152.00 |
| Development | EOD | 2022 | after-10 | 4 | 0/12 | 0 | 0 | -427.04 | 0.780 | 79.04 | 304.00 |
| Development | EOD | 2022 | half-grid-after-10 | 2 | 0/12 | 0 | 0 | 2,499.26 | 2.872 | 84.24 | 149.00 |
| Development | EOD | 2022 | half-grid-after-10 | 4 | 0/12 | 0 | 0 | 2,368.26 | 2.701 | 84.24 | 298.00 |
| Development | EOD | 2022 | after-20 | 2 | 0/12 | 0 | 0 | -121.26 | 0.958 | 123.76 | 238.00 |
| Development | EOD | 2022 | after-20 | 4 | 0/12 | 0 | 0 | -335.26 | 0.887 | 123.76 | 476.00 |
| Development | EOD | 2022 | half-grid-after-20 | 2 | 0/12 | 0 | 0 | 2,912.18 | 2.020 | 190.32 | 353.00 |
| Development | EOD | 2022 | half-grid-after-20 | 4 | 0/12 | 0 | 0 | 2,590.18 | 1.866 | 190.32 | 706.00 |
| Development | Intraday | 2022 | market | 2 | 0/12 | 0 | 0 | 11,193.36 | 1.532 | 499.64 | 1,091.00 |
| Development | Intraday | 2022 | market | 4 | 0/12 | 0 | 0 | 9,103.36 | 1.409 | 499.64 | 2,190.00 |
| Development | Intraday | 2022 | before-10 | 2 | 0/12 | 0 | 0 | 912.12 | 1.323 | 53.88 | 157.00 |
| Development | Intraday | 2022 | before-10 | 4 | 0/12 | 0 | 0 | 583.12 | 1.186 | 53.88 | 314.00 |
| Development | Intraday | 2022 | half-grid-before-10 | 2 | 0/12 | 0 | 0 | 2,013.10 | 1.690 | 67.40 | 184.00 |
| Development | Intraday | 2022 | half-grid-before-10 | 4 | 0/12 | 0 | 0 | 896.10 | 1.278 | 67.40 | 376.00 |
| Development | Intraday | 2022 | before-20 | 2 | 0/12 | 0 | 0 | 2,622.58 | 1.407 | 132.92 | 303.00 |
| Development | Intraday | 2022 | before-20 | 4 | 0/12 | 0 | 0 | 2,183.58 | 1.321 | 132.92 | 606.00 |
| Development | Intraday | 2022 | half-grid-before-20 | 2 | 0/12 | 0 | 0 | 1,291.96 | 1.171 | 136.04 | 307.00 |
| Development | Intraday | 2022 | half-grid-before-20 | 4 | 0/12 | 0 | 0 | 99.96 | 1.013 | 136.04 | 622.00 |
| Development | Intraday | 2022 | after-10 | 2 | 0/12 | 0 | 0 | 119.92 | 1.078 | 28.08 | 54.00 |
| Development | Intraday | 2022 | after-10 | 4 | 0/12 | 0 | 0 | 78.92 | 1.051 | 28.08 | 108.00 |
| Development | Intraday | 2022 | half-grid-after-10 | 2 | 0/12 | 0 | 0 | 1,363.08 | 2.217 | 23.92 | 43.00 |
| Development | Intraday | 2022 | half-grid-after-10 | 4 | 0/12 | 0 | 0 | 1,328.08 | 2.176 | 23.92 | 86.00 |
| Development | Intraday | 2022 | after-20 | 2 | 0/12 | 0 | 0 | 583.52 | 1.165 | 64.48 | 119.00 |
| Development | Intraday | 2022 | after-20 | 4 | 0/12 | 0 | 0 | 498.52 | 1.139 | 64.48 | 238.00 |
| Development | Intraday | 2022 | half-grid-after-20 | 2 | 0/12 | 0 | 0 | 6,923.30 | 3.979 | 83.20 | 141.00 |
| Development | Intraday | 2022 | half-grid-after-20 | 4 | 0/12 | 0 | 0 | 6,819.30 | 3.906 | 83.20 | 282.00 |
| Development | EOD | 2023 | market | 2 | 0/12 | 1 | 0 | 9,302.26 | 1.383 | 1,347.24 | 2,698.00 |
| Development | EOD | 2023 | market | 4 | 0/12 | 1 | 0 | 7,104.26 | 1.281 | 1,347.24 | 5,396.00 |
| Development | EOD | 2023 | before-10 | 2 | 0/12 | 0 | 0 | 3,254.90 | 4.264 | 148.10 | 318.00 |
| Development | EOD | 2023 | before-10 | 4 | 0/12 | 0 | 0 | 2,943.90 | 3.715 | 148.10 | 636.00 |
| Development | EOD | 2023 | half-grid-before-10 | 2 | 0/12 | 0 | 0 | -3,286.96 | 0.372 | 180.96 | 348.00 |
| Development | EOD | 2023 | half-grid-before-10 | 4 | 0/12 | 0 | 0 | -3,558.96 | 0.338 | 180.96 | 696.00 |
| Development | EOD | 2023 | before-20 | 2 | 0/12 | 0 | 0 | 5,758.68 | 2.951 | 249.82 | 540.00 |
| Development | EOD | 2023 | before-20 | 4 | 0/12 | 0 | 0 | 5,315.68 | 2.708 | 249.82 | 1,080.00 |
| Development | EOD | 2023 | half-grid-before-20 | 2 | 0/12 | 0 | 0 | -1,732.86 | 0.734 | 295.36 | 568.00 |
| Development | EOD | 2023 | half-grid-before-20 | 4 | 0/12 | 0 | 0 | -2,217.86 | 0.671 | 295.36 | 1,136.00 |
| Development | EOD | 2023 | after-10 | 2 | 0/12 | 0 | 0 | 77.44 | 1.039 | 118.56 | 228.00 |
| Development | EOD | 2023 | after-10 | 4 | 0/12 | 0 | 0 | -125.56 | 0.941 | 118.56 | 456.00 |
| Development | EOD | 2023 | half-grid-after-10 | 2 | 0/12 | 0 | 0 | 3,403.54 | 3.618 | 128.96 | 238.00 |
| Development | EOD | 2023 | half-grid-after-10 | 4 | 0/12 | 0 | 0 | 3,196.54 | 3.318 | 128.96 | 476.00 |
| Development | EOD | 2023 | after-20 | 2 | 0/12 | 0 | 0 | -944.82 | 0.854 | 346.32 | 666.00 |
| Development | EOD | 2023 | after-20 | 4 | 0/12 | 0 | 0 | -1,509.82 | 0.777 | 346.32 | 1,332.00 |
| Development | EOD | 2023 | half-grid-after-20 | 2 | 0/12 | 0 | 0 | 4,029.98 | 1.768 | 299.52 | 566.00 |
| Development | EOD | 2023 | half-grid-after-20 | 4 | 0/12 | 0 | 0 | 3,554.98 | 1.648 | 299.52 | 1,132.00 |
| Development | Intraday | 2023 | market | 2 | 0/12 | 0 | 0 | 6,188.30 | 1.265 | 696.20 | 1,443.00 |
| Development | Intraday | 2023 | market | 4 | 0/12 | 1 | 0 | 5,160.30 | 1.217 | 696.20 | 2,886.00 |
| Development | Intraday | 2023 | before-10 | 2 | 0/12 | 0 | 0 | 2,193.14 | 1.733 | 89.86 | 185.00 |
| Development | Intraday | 2023 | before-10 | 4 | 0/12 | 0 | 0 | 2,063.14 | 1.670 | 89.86 | 370.00 |
| Development | Intraday | 2023 | half-grid-before-10 | 2 | 0/12 | 0 | 0 | 167.08 | 1.052 | 75.92 | 135.00 |
| Development | Intraday | 2023 | half-grid-before-10 | 4 | 0/12 | 0 | 0 | 85.08 | 1.026 | 75.92 | 270.00 |
| Development | Intraday | 2023 | before-20 | 2 | 0/12 | 0 | 0 | 3,880.96 | 1.697 | 164.54 | 391.00 |
| Development | Intraday | 2023 | before-20 | 4 | 0/12 | 0 | 0 | 3,592.96 | 1.629 | 164.54 | 782.00 |
| Development | Intraday | 2023 | half-grid-before-20 | 2 | 0/12 | 0 | 0 | 492.24 | 1.094 | 149.76 | 272.00 |
| Development | Intraday | 2023 | half-grid-before-20 | 4 | 0/12 | 0 | 0 | 297.24 | 1.056 | 149.76 | 544.00 |
| Development | Intraday | 2023 | after-10 | 2 | 0/12 | 0 | 0 | -1,528.42 | 0.516 | 75.92 | 140.00 |
| Development | Intraday | 2023 | after-10 | 4 | 0/12 | 0 | 0 | -1,625.42 | 0.496 | 75.92 | 280.00 |
| Development | Intraday | 2023 | half-grid-after-10 | 2 | 0/12 | 0 | 0 | 2,511.62 | 3.071 | 48.88 | 82.00 |
| Development | Intraday | 2023 | half-grid-after-10 | 4 | 0/12 | 0 | 0 | 2,455.62 | 3.002 | 48.88 | 164.00 |
| Development | Intraday | 2023 | after-20 | 2 | 0/12 | 0 | 0 | -4,478.64 | 0.400 | 146.64 | 276.00 |
| Development | Intraday | 2023 | after-20 | 4 | 0/12 | 0 | 0 | -4,671.64 | 0.384 | 146.64 | 552.00 |
| Development | Intraday | 2023 | half-grid-after-20 | 2 | 0/12 | 0 | 0 | 4,604.92 | 2.585 | 106.08 | 182.00 |
| Development | Intraday | 2023 | half-grid-after-20 | 4 | 0/12 | 0 | 0 | 4,473.92 | 2.511 | 106.08 | 364.00 |
| Development | EOD | 2024 | market | 2 | 1/12 | 0 | 0 | 10,892.90 | 1.482 | 1,268.60 | 2,426.00 |
| Development | EOD | 2024 | market | 4 | 1/12 | 0 | 0 | 8,541.90 | 1.356 | 1,268.60 | 4,852.00 |
| Development | EOD | 2024 | before-10 | 2 | 0/12 | 0 | 0 | 3,661.68 | 2.477 | 166.82 | 336.00 |
| Development | EOD | 2024 | before-10 | 4 | 0/12 | 0 | 0 | 3,378.68 | 2.302 | 166.82 | 672.00 |
| Development | EOD | 2024 | half-grid-before-10 | 2 | 0/12 | 0 | 0 | 2,265.42 | 1.813 | 134.58 | 269.00 |
| Development | EOD | 2024 | half-grid-before-10 | 4 | 0/12 | 0 | 0 | 2,067.42 | 1.711 | 134.58 | 538.00 |
| Development | EOD | 2024 | before-20 | 2 | 0/12 | 0 | 0 | 3,975.56 | 1.823 | 273.94 | 542.00 |
| Development | EOD | 2024 | before-20 | 4 | 0/12 | 0 | 0 | 3,512.56 | 1.698 | 273.94 | 1,084.00 |
| Development | EOD | 2024 | half-grid-before-20 | 2 | 0/12 | 0 | 0 | 2,061.58 | 1.399 | 234.42 | 461.00 |
| Development | EOD | 2024 | half-grid-before-20 | 4 | 0/12 | 0 | 0 | 1,696.58 | 1.315 | 234.42 | 922.00 |
| Development | EOD | 2024 | after-10 | 2 | 0/12 | 0 | 0 | 2,237.72 | 1.839 | 189.28 | 352.00 |
| Development | EOD | 2024 | after-10 | 4 | 0/12 | 0 | 0 | 1,906.72 | 1.665 | 189.28 | 704.00 |
| Development | EOD | 2024 | half-grid-after-10 | 2 | 0/12 | 0 | 0 | -1,493.18 | 0.619 | 147.68 | 273.00 |
| Development | EOD | 2024 | half-grid-after-10 | 4 | 0/12 | 0 | 0 | -1,691.18 | 0.584 | 147.68 | 546.00 |
| Development | EOD | 2024 | after-20 | 2 | 0/12 | 0 | 0 | 2,852.90 | 1.726 | 275.60 | 511.00 |
| Development | EOD | 2024 | after-20 | 4 | 0/12 | 0 | 0 | 2,078.90 | 1.458 | 275.60 | 1,022.00 |
| Development | EOD | 2024 | half-grid-after-20 | 2 | 0/12 | 0 | 0 | -1,920.08 | 0.666 | 262.08 | 493.00 |
| Development | EOD | 2024 | half-grid-after-20 | 4 | 0/12 | 0 | 0 | -2,305.08 | 0.614 | 262.08 | 986.00 |
| Development | Intraday | 2024 | market | 2 | 1/12 | 1 | 0 | 13,924.60 | 1.639 | 561.40 | 1,062.00 |
| Development | Intraday | 2024 | market | 4 | 1/12 | 1 | 0 | 11,711.60 | 1.505 | 561.40 | 2,124.00 |
| Development | Intraday | 2024 | before-10 | 2 | 0/12 | 0 | 0 | 3,205.22 | 7.164 | 35.78 | 86.00 |
| Development | Intraday | 2024 | before-10 | 4 | 0/12 | 0 | 0 | 3,141.22 | 6.454 | 35.78 | 172.00 |
| Development | Intraday | 2024 | half-grid-before-10 | 2 | 0/12 | 0 | 0 | -3,285.58 | 0.049 | 56.58 | 142.00 |
| Development | Intraday | 2024 | half-grid-before-10 | 4 | 0/12 | 0 | 0 | -3,368.58 | 0.047 | 56.58 | 284.00 |
| Development | Intraday | 2024 | before-20 | 2 | 0/12 | 0 | 0 | 3,159.84 | 1.923 | 110.66 | 230.00 |
| Development | Intraday | 2024 | before-20 | 4 | 0/12 | 0 | 0 | 2,986.84 | 1.848 | 110.66 | 460.00 |
| Development | Intraday | 2024 | half-grid-before-20 | 2 | 0/12 | 0 | 0 | -2,406.00 | 0.644 | 132.50 | 280.00 |
| Development | Intraday | 2024 | half-grid-before-20 | 4 | 0/12 | 0 | 0 | -2,589.00 | 0.625 | 132.50 | 560.00 |
| Development | Intraday | 2024 | after-10 | 2 | 0/12 | 0 | 0 | 556.66 | 1.244 | 47.84 | 87.00 |
| Development | Intraday | 2024 | after-10 | 4 | 0/12 | 0 | 0 | 197.66 | 1.076 | 47.84 | 174.00 |
| Development | Intraday | 2024 | half-grid-after-10 | 2 | 0/12 | 0 | 0 | 4,404.10 | 2.841 | 62.40 | 106.00 |
| Development | Intraday | 2024 | half-grid-after-10 | 4 | 0/12 | 0 | 0 | 3,500.10 | 2.259 | 62.40 | 212.00 |
| Development | Intraday | 2024 | after-20 | 2 | 0/12 | 0 | 0 | 2,882.22 | 1.665 | 111.28 | 202.00 |
| Development | Intraday | 2024 | after-20 | 4 | 0/12 | 0 | 0 | 2,087.22 | 1.413 | 111.28 | 404.00 |
| Development | Intraday | 2024 | half-grid-after-20 | 2 | 0/12 | 0 | 0 | 7,089.86 | 2.662 | 120.64 | 206.00 |
| Development | Intraday | 2024 | half-grid-after-20 | 4 | 0/12 | 0 | 0 | 6,115.86 | 2.308 | 120.64 | 412.00 |
