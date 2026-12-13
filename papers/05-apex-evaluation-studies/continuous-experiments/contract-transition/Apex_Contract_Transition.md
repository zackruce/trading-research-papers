# Dated contract transition exposure

Replay excludes only the targeted NQ or GC orders in candidate slots after an observed dated contract change. An order uses the last completed minute and preceding full sessions. The transition session and incomplete intervening sessions add no time. Orders before the first observed switch in a normalized file remain in the book with unknown age. Micro fills use full-size price proxies. The report uses daily profit factor, net winning days divided by the absolute sum of net losing days.

Through-2024 selections were {'EOD': 'nq-5', 'Intraday': None}.
Retrospective qualifiers were [].

| Account | Policy | Leg | Funded | Unknown | Transition day | Removed | Control removed |
|---|---|---|---:|---:|---:|---:|---:|
| EOD | nq-2 | GC 1 | 14 | 0 | 0 | 0 | 0 |
| EOD | nq-2 | NQ 2 | 387 | 0 | 8 | 15 | 14 |
| EOD | nq-5 | GC 1 | 14 | 0 | 0 | 0 | 0 |
| EOD | nq-5 | NQ 2 | 387 | 0 | 8 | 33 | 32 |
| EOD | gc-2 | GC 1 | 14 | 0 | 0 | 2 | 2 |
| EOD | gc-2 | NQ 2 | 387 | 0 | 8 | 0 | 0 |
| EOD | gc-5 | GC 1 | 14 | 0 | 0 | 3 | 2 |
| EOD | gc-5 | NQ 2 | 387 | 0 | 8 | 0 | 0 |
| Intraday | nq-2 | GC 1 | 14 | 0 | 0 | 0 | 0 |
| Intraday | nq-2 | NQ 2 | 362 | 0 | 5 | 8 | 8 |
| Intraday | nq-2 | NQ 3 | 46 | 0 | 2 | 3 | 3 |
| Intraday | nq-5 | GC 1 | 14 | 0 | 0 | 0 | 0 |
| Intraday | nq-5 | NQ 2 | 362 | 0 | 5 | 31 | 32 |
| Intraday | nq-5 | NQ 3 | 46 | 0 | 2 | 6 | 6 |
| Intraday | gc-2 | GC 1 | 14 | 0 | 0 | 2 | 2 |
| Intraday | gc-2 | NQ 2 | 362 | 0 | 5 | 0 | 0 |
| Intraday | gc-2 | NQ 3 | 46 | 0 | 2 | 0 | 0 |
| Intraday | gc-5 | GC 1 | 14 | 0 | 0 | 3 | 2 |
| Intraday | gc-5 | NQ 2 | 362 | 0 | 5 | 0 | 0 |
| Intraday | gc-5 | NQ 3 | 46 | 0 | 2 | 0 | 0 |

| Phase | Account | Year | Policy | Ticks | Passed | Drawdown | Unresolved | Net USD | Daily PF | Fees USD | Slippage USD |
|---|---|---:|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Development | EOD | 2022 | market | 2 | 0/12 | 0 | 0 | 13,028.86 | 1.802 | 915.64 | 1,877.00 |
| Development | EOD | 2022 | market | 4 | 0/12 | 0 | 0 | 10,618.86 | 1.616 | 915.64 | 3,754.00 |
| Development | EOD | 2022 | nq-2 | 2 | 0/12 | 0 | 0 | 12,692.90 | 1.809 | 888.60 | 1,825.00 |
| Development | EOD | 2022 | nq-2 | 4 | 0/12 | 0 | 0 | 10,327.90 | 1.620 | 888.60 | 3,650.00 |
| Development | EOD | 2022 | mature-nq-2 | 2 | 0/12 | 0 | 0 | 11,792.36 | 1.726 | 889.64 | 1,827.00 |
| Development | EOD | 2022 | mature-nq-2 | 4 | 0/12 | 0 | 0 | 9,432.36 | 1.548 | 889.64 | 3,654.00 |
| Development | EOD | 2022 | nq-5 | 2 | 0/12 | 0 | 0 | 14,144.56 | 2.017 | 832.44 | 1,717.00 |
| Development | EOD | 2022 | nq-5 | 4 | 0/12 | 0 | 0 | 11,872.56 | 1.801 | 832.44 | 3,434.00 |
| Development | EOD | 2022 | mature-nq-5 | 2 | 0/12 | 0 | 0 | 10,828.88 | 1.698 | 824.12 | 1,714.00 |
| Development | EOD | 2022 | mature-nq-5 | 4 | 0/12 | 0 | 0 | 8,568.88 | 1.521 | 824.12 | 3,428.00 |
| Development | EOD | 2022 | gc-2 | 2 | 0/12 | 0 | 0 | 13,042.40 | 1.803 | 912.10 | 1,837.00 |
| Development | EOD | 2022 | gc-2 | 4 | 0/12 | 0 | 0 | 10,872.40 | 1.641 | 912.10 | 3,674.00 |
| Development | EOD | 2022 | mature-gc-2 | 2 | 0/12 | 0 | 0 | 12,472.40 | 1.768 | 912.10 | 1,837.00 |
| Development | EOD | 2022 | mature-gc-2 | 4 | 0/12 | 0 | 0 | 10,102.40 | 1.586 | 912.10 | 3,674.00 |
| Development | EOD | 2022 | gc-5 | 2 | 0/12 | 0 | 0 | 13,275.94 | 1.828 | 908.56 | 1,797.00 |
| Development | EOD | 2022 | gc-5 | 4 | 0/12 | 0 | 0 | 11,125.94 | 1.664 | 908.56 | 3,594.00 |
| Development | EOD | 2022 | mature-gc-5 | 2 | 0/12 | 0 | 0 | 12,472.40 | 1.768 | 912.10 | 1,837.00 |
| Development | EOD | 2022 | mature-gc-5 | 4 | 0/12 | 0 | 0 | 10,102.40 | 1.586 | 912.10 | 3,674.00 |
| Development | Intraday | 2022 | market | 2 | 0/12 | 0 | 0 | 11,193.36 | 1.532 | 499.64 | 1,091.00 |
| Development | Intraday | 2022 | market | 4 | 0/12 | 0 | 0 | 9,103.36 | 1.409 | 499.64 | 2,190.00 |
| Development | Intraday | 2022 | nq-2 | 2 | 0/12 | 0 | 0 | 10,800.54 | 1.534 | 481.96 | 1,057.00 |
| Development | Intraday | 2022 | nq-2 | 4 | 0/12 | 0 | 0 | 8,739.54 | 1.408 | 481.96 | 2,122.00 |
| Development | Intraday | 2022 | mature-nq-2 | 2 | 0/12 | 0 | 0 | 9,404.28 | 1.447 | 475.72 | 1,055.00 |
| Development | Intraday | 2022 | mature-nq-2 | 4 | 0/12 | 0 | 0 | 7,333.28 | 1.329 | 475.72 | 2,118.00 |
| Development | Intraday | 2022 | nq-5 | 2 | 0/12 | 0 | 0 | 11,122.58 | 1.595 | 454.92 | 1,010.00 |
| Development | Intraday | 2022 | nq-5 | 4 | 0/12 | 0 | 0 | 9,090.58 | 1.457 | 454.92 | 2,028.00 |
| Development | Intraday | 2022 | mature-nq-5 | 2 | 0/12 | 0 | 0 | 8,854.30 | 1.446 | 436.20 | 985.00 |
| Development | Intraday | 2022 | mature-nq-5 | 4 | 0/12 | 0 | 0 | 6,932.30 | 1.330 | 436.20 | 1,978.00 |
| Development | Intraday | 2022 | gc-2 | 2 | 0/12 | 0 | 0 | 11,206.90 | 1.533 | 496.10 | 1,051.00 |
| Development | Intraday | 2022 | gc-2 | 4 | 0/12 | 0 | 0 | 9,356.90 | 1.425 | 496.10 | 2,110.00 |
| Development | Intraday | 2022 | mature-gc-2 | 2 | 0/12 | 0 | 0 | 10,636.90 | 1.495 | 496.10 | 1,051.00 |
| Development | Intraday | 2022 | mature-gc-2 | 4 | 0/12 | 0 | 0 | 8,586.90 | 1.378 | 496.10 | 2,110.00 |
| Development | Intraday | 2022 | gc-5 | 2 | 0/12 | 0 | 0 | 11,440.44 | 1.550 | 492.56 | 1,011.00 |
| Development | Intraday | 2022 | gc-5 | 4 | 0/12 | 0 | 0 | 9,610.44 | 1.441 | 492.56 | 2,030.00 |
| Development | Intraday | 2022 | mature-gc-5 | 2 | 0/12 | 0 | 0 | 10,636.90 | 1.495 | 496.10 | 1,051.00 |
| Development | Intraday | 2022 | mature-gc-5 | 4 | 0/12 | 0 | 0 | 8,586.90 | 1.378 | 496.10 | 2,110.00 |
| Development | EOD | 2023 | market | 2 | 0/12 | 1 | 0 | 9,302.26 | 1.383 | 1,347.24 | 2,698.00 |
| Development | EOD | 2023 | market | 4 | 0/12 | 1 | 0 | 7,104.26 | 1.281 | 1,347.24 | 5,396.00 |
| Development | EOD | 2023 | nq-2 | 2 | 0/12 | 1 | 0 | 9,109.46 | 1.389 | 1,316.04 | 2,638.00 |
| Development | EOD | 2023 | nq-2 | 4 | 0/12 | 1 | 0 | 6,962.46 | 1.286 | 1,316.04 | 5,276.00 |
| Development | EOD | 2023 | mature-nq-2 | 2 | 0/12 | 1 | 0 | 7,658.12 | 1.327 | 1,259.88 | 2,547.00 |
| Development | EOD | 2023 | mature-nq-2 | 4 | 0/12 | 1 | 0 | 5,594.12 | 1.230 | 1,259.88 | 5,094.00 |
| Development | EOD | 2023 | nq-5 | 2 | 0/12 | 1 | 0 | 9,553.12 | 1.423 | 1,259.88 | 2,530.00 |
| Development | EOD | 2023 | nq-5 | 4 | 0/12 | 1 | 0 | 7,502.12 | 1.320 | 1,259.88 | 5,060.00 |
| Development | EOD | 2023 | mature-nq-5 | 2 | 0/12 | 1 | 0 | 8,446.38 | 1.376 | 1,214.12 | 2,459.00 |
| Development | EOD | 2023 | mature-nq-5 | 4 | 0/12 | 1 | 0 | 6,449.38 | 1.277 | 1,214.12 | 4,918.00 |
| Development | EOD | 2023 | gc-2 | 2 | 0/12 | 1 | 0 | 9,302.26 | 1.383 | 1,347.24 | 2,698.00 |
| Development | EOD | 2023 | gc-2 | 4 | 0/12 | 1 | 0 | 7,104.26 | 1.281 | 1,347.24 | 5,396.00 |
| Development | EOD | 2023 | mature-gc-2 | 2 | 0/12 | 1 | 0 | 9,302.26 | 1.383 | 1,347.24 | 2,698.00 |
| Development | EOD | 2023 | mature-gc-2 | 4 | 0/12 | 1 | 0 | 7,104.26 | 1.281 | 1,347.24 | 5,396.00 |
| Development | EOD | 2023 | gc-5 | 2 | 0/12 | 1 | 0 | 9,302.26 | 1.383 | 1,347.24 | 2,698.00 |
| Development | EOD | 2023 | gc-5 | 4 | 0/12 | 1 | 0 | 7,104.26 | 1.281 | 1,347.24 | 5,396.00 |
| Development | EOD | 2023 | mature-gc-5 | 2 | 0/12 | 1 | 0 | 9,302.26 | 1.383 | 1,347.24 | 2,698.00 |
| Development | EOD | 2023 | mature-gc-5 | 4 | 0/12 | 1 | 0 | 7,104.26 | 1.281 | 1,347.24 | 5,396.00 |
| Development | Intraday | 2023 | market | 2 | 0/12 | 0 | 0 | 6,188.30 | 1.265 | 696.20 | 1,443.00 |
| Development | Intraday | 2023 | market | 4 | 0/12 | 1 | 0 | 5,160.30 | 1.217 | 696.20 | 2,886.00 |
| Development | Intraday | 2023 | nq-2 | 2 | 0/12 | 0 | 0 | 6,962.58 | 1.309 | 688.92 | 1,429.00 |
| Development | Intraday | 2023 | nq-2 | 4 | 0/12 | 1 | 0 | 5,941.58 | 1.258 | 688.92 | 2,858.00 |
| Development | Intraday | 2023 | mature-nq-2 | 2 | 0/12 | 0 | 0 | 5,322.10 | 1.232 | 675.40 | 1,403.00 |
| Development | Intraday | 2023 | mature-nq-2 | 4 | 0/12 | 1 | 0 | 4,329.10 | 1.185 | 675.40 | 2,806.00 |
| Development | Intraday | 2023 | nq-5 | 2 | 0/12 | 0 | 0 | 6,734.70 | 1.327 | 633.80 | 1,328.00 |
| Development | Intraday | 2023 | nq-5 | 4 | 0/12 | 1 | 0 | 5,792.70 | 1.275 | 633.80 | 2,656.00 |
| Development | Intraday | 2023 | mature-nq-5 | 2 | 0/12 | 0 | 0 | 3,084.20 | 1.137 | 633.80 | 1,323.00 |
| Development | Intraday | 2023 | mature-nq-5 | 4 | 0/12 | 1 | 0 | 2,165.20 | 1.094 | 633.80 | 2,646.00 |
| Development | Intraday | 2023 | gc-2 | 2 | 0/12 | 0 | 0 | 6,188.30 | 1.265 | 696.20 | 1,443.00 |
| Development | Intraday | 2023 | gc-2 | 4 | 0/12 | 1 | 0 | 5,160.30 | 1.217 | 696.20 | 2,886.00 |
| Development | Intraday | 2023 | mature-gc-2 | 2 | 0/12 | 0 | 0 | 6,188.30 | 1.265 | 696.20 | 1,443.00 |
| Development | Intraday | 2023 | mature-gc-2 | 4 | 0/12 | 1 | 0 | 5,160.30 | 1.217 | 696.20 | 2,886.00 |
| Development | Intraday | 2023 | gc-5 | 2 | 0/12 | 0 | 0 | 6,188.30 | 1.265 | 696.20 | 1,443.00 |
| Development | Intraday | 2023 | gc-5 | 4 | 0/12 | 1 | 0 | 5,160.30 | 1.217 | 696.20 | 2,886.00 |
| Development | Intraday | 2023 | mature-gc-5 | 2 | 0/12 | 0 | 0 | 6,188.30 | 1.265 | 696.20 | 1,443.00 |
| Development | Intraday | 2023 | mature-gc-5 | 4 | 0/12 | 1 | 0 | 5,160.30 | 1.217 | 696.20 | 2,886.00 |
| Development | EOD | 2024 | market | 2 | 1/12 | 0 | 0 | 10,892.90 | 1.482 | 1,268.60 | 2,426.00 |
| Development | EOD | 2024 | market | 4 | 1/12 | 0 | 0 | 8,541.90 | 1.356 | 1,268.60 | 4,852.00 |
| Development | EOD | 2024 | nq-2 | 2 | 1/12 | 0 | 0 | 10,783.70 | 1.494 | 1,221.80 | 2,336.00 |
| Development | EOD | 2024 | nq-2 | 4 | 1/12 | 0 | 0 | 8,517.70 | 1.368 | 1,221.80 | 4,672.00 |
| Development | EOD | 2024 | mature-nq-2 | 2 | 1/12 | 0 | 0 | 11,195.58 | 1.511 | 1,224.92 | 2,342.00 |
| Development | EOD | 2024 | mature-nq-2 | 4 | 1/12 | 0 | 0 | 8,914.58 | 1.383 | 1,224.92 | 4,684.00 |
| Development | EOD | 2024 | nq-5 | 2 | 1/12 | 0 | 0 | 10,526.34 | 1.505 | 1,179.16 | 2,254.00 |
| Development | EOD | 2024 | nq-5 | 4 | 1/12 | 0 | 0 | 8,336.34 | 1.376 | 1,179.16 | 4,508.00 |
| Development | EOD | 2024 | mature-nq-5 | 2 | 1/12 | 0 | 0 | 12,276.56 | 1.592 | 1,160.44 | 2,218.00 |
| Development | EOD | 2024 | mature-nq-5 | 4 | 1/12 | 0 | 0 | 10,108.56 | 1.460 | 1,160.44 | 4,436.00 |
| Development | EOD | 2024 | gc-2 | 2 | 1/12 | 0 | 0 | 10,936.44 | 1.485 | 1,265.06 | 2,386.00 |
| Development | EOD | 2024 | gc-2 | 4 | 1/12 | 0 | 0 | 8,625.44 | 1.361 | 1,265.06 | 4,772.00 |
| Development | EOD | 2024 | mature-gc-2 | 2 | 1/12 | 0 | 0 | 11,126.44 | 1.497 | 1,265.06 | 2,386.00 |
| Development | EOD | 2024 | mature-gc-2 | 4 | 1/12 | 0 | 0 | 8,795.44 | 1.371 | 1,265.06 | 4,772.00 |
| Development | EOD | 2024 | gc-5 | 2 | 1/12 | 0 | 0 | 10,936.44 | 1.485 | 1,265.06 | 2,386.00 |
| Development | EOD | 2024 | gc-5 | 4 | 1/12 | 0 | 0 | 8,625.44 | 1.361 | 1,265.06 | 4,772.00 |
| Development | EOD | 2024 | mature-gc-5 | 2 | 1/12 | 0 | 0 | 11,126.44 | 1.497 | 1,265.06 | 2,386.00 |
| Development | EOD | 2024 | mature-gc-5 | 4 | 1/12 | 0 | 0 | 8,795.44 | 1.371 | 1,265.06 | 4,772.00 |
| Development | Intraday | 2024 | market | 2 | 1/12 | 1 | 0 | 13,924.60 | 1.639 | 561.40 | 1,062.00 |
| Development | Intraday | 2024 | market | 4 | 1/12 | 1 | 0 | 11,711.60 | 1.505 | 561.40 | 2,124.00 |
| Development | Intraday | 2024 | nq-2 | 2 | 1/12 | 1 | 0 | 13,614.62 | 1.629 | 547.88 | 1,036.00 |
| Development | Intraday | 2024 | nq-2 | 4 | 1/12 | 1 | 0 | 12,258.62 | 1.541 | 547.88 | 2,072.00 |
| Development | Intraday | 2024 | mature-nq-2 | 2 | 1/12 | 1 | 0 | 14,313.46 | 1.670 | 552.04 | 1,044.00 |
| Development | Intraday | 2024 | mature-nq-2 | 4 | 1/12 | 1 | 0 | 12,114.46 | 1.532 | 552.04 | 2,088.00 |
| Development | Intraday | 2024 | nq-5 | 2 | 1/12 | 1 | 0 | 13,717.70 | 1.683 | 519.80 | 985.00 |
| Development | Intraday | 2024 | nq-5 | 4 | 1/12 | 1 | 0 | 12,394.70 | 1.588 | 519.80 | 1,970.00 |
| Development | Intraday | 2024 | mature-nq-5 | 2 | 1/12 | 1 | 0 | 15,104.36 | 1.764 | 515.64 | 979.00 |
| Development | Intraday | 2024 | mature-nq-5 | 4 | 1/12 | 1 | 0 | 12,938.36 | 1.612 | 515.64 | 1,958.00 |
| Development | Intraday | 2024 | gc-2 | 2 | 1/12 | 1 | 0 | 13,968.14 | 1.642 | 557.86 | 1,022.00 |
| Development | Intraday | 2024 | gc-2 | 4 | 1/12 | 1 | 0 | 11,795.14 | 1.510 | 557.86 | 2,044.00 |
| Development | Intraday | 2024 | mature-gc-2 | 2 | 1/12 | 0 | 0 | 14,158.14 | 1.657 | 557.86 | 1,022.00 |
| Development | Intraday | 2024 | mature-gc-2 | 4 | 1/12 | 0 | 0 | 11,965.14 | 1.521 | 557.86 | 2,044.00 |
| Development | Intraday | 2024 | gc-5 | 2 | 1/12 | 1 | 0 | 13,968.14 | 1.642 | 557.86 | 1,022.00 |
| Development | Intraday | 2024 | gc-5 | 4 | 1/12 | 1 | 0 | 11,795.14 | 1.510 | 557.86 | 2,044.00 |
| Development | Intraday | 2024 | mature-gc-5 | 2 | 1/12 | 0 | 0 | 14,158.14 | 1.657 | 557.86 | 1,022.00 |
| Development | Intraday | 2024 | mature-gc-5 | 4 | 1/12 | 0 | 0 | 11,965.14 | 1.521 | 557.86 | 2,044.00 |
| Retrospective | EOD | 2025 | market | 2 | 0/12 | 1 | 0 | 2,067.32 | 1.091 | 953.68 | 1,817.00 |
| Retrospective | EOD | 2025 | market | 4 | 0/12 | 1 | 0 | 538.32 | 1.023 | 953.68 | 3,634.00 |
| Retrospective | EOD | 2025 | nq-5 | 2 | 0/12 | 1 | 0 | 1,607.80 | 1.082 | 811.20 | 1,543.00 |
| Retrospective | EOD | 2025 | nq-5 | 4 | 0/12 | 1 | 0 | 304.80 | 1.015 | 811.20 | 3,086.00 |
| Retrospective | EOD | 2025 | mature-nq-5 | 2 | 0/12 | 1 | 0 | 1,527.24 | 1.072 | 877.76 | 1,671.00 |
| Retrospective | EOD | 2025 | mature-nq-5 | 4 | 0/12 | 1 | 0 | 123.24 | 1.006 | 877.76 | 3,342.00 |
| Retrospective | EOD | 2026 | market | 2 | 0/10 | 0 | 0 | -1,356.06 | 0.925 | 534.56 | 1,018.00 |
| Retrospective | EOD | 2026 | market | 4 | 0/10 | 0 | 0 | -2,276.06 | 0.878 | 534.56 | 2,036.00 |
| Retrospective | EOD | 2026 | nq-5 | 2 | 0/10 | 0 | 0 | -1,038.74 | 0.939 | 500.24 | 952.00 |
| Retrospective | EOD | 2026 | nq-5 | 4 | 0/10 | 0 | 0 | -1,897.74 | 0.891 | 500.24 | 1,904.00 |
| Retrospective | EOD | 2026 | mature-nq-5 | 2 | 0/10 | 0 | 0 | -2,293.30 | 0.865 | 488.80 | 930.00 |
| Retrospective | EOD | 2026 | mature-nq-5 | 4 | 0/10 | 0 | 0 | -3,130.30 | 0.821 | 488.80 | 1,860.00 |

[Apex EOD evaluation rules](https://apextraderfunding.com/help-center/eod-trailing-drawdown-accounts/eod-evaluations/), [Apex Intraday evaluation rules](https://apextraderfunding.com/help-center/evaluation-accounts/ea/intraday-trailing-drawdown-evaluations/), [Apex Tradovate commissions](https://apextraderfunding.com/help-center/tradovate/tradovate-commission-instruments/)
