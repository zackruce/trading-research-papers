# Expanded NQ and gold market-behavior audit

**209 pattern definitions** were in the registered audit. Coverage accounted for each minute interval from 1 to 1,440 and all **429** day, week and month multipliers in the selected chart convention. **1,380** intraday widths generated at least one usable yearly candle series under the minimum of 49 candles. The 60 minute widths above 1,380 cannot fit the selected contiguous 23-hour Globex session. The calendar pass had usable follow-up in **89** sizes and marked smaller samples explicitly.

The verified output has **6,847,042 annual event or stage rows** and **443,626 annual zone lifecycle rows**. NQ and gold are evaluated separately in every year. 2026 runs through October 30. A calendar bar can use preceding-year history as warmup, and its measured follow-up must stay within the reported year.

## Direction and zone behavior

The minute path measures which side hit one median range first from the next one-minute open. The scale uses 14 prior high-low ranges and the path is capped at four hours. Same-minute touches are ties. Matched comparisons use the same market, year, New York clock time, volatility group and completed higher-timeframe orientation. More than one pattern or stage can describe the same candle. Every eligible pattern was measured with the same definitions in each year. Long calendar outcomes use the next three completed bars, with within-bar order treated as unknown.

For the detailed set, 163,158 annual comparisons had enough observations for an interval and a nominal p-value. After a 5% Benjamini–Yekutieli adjustment for many dependent tests, **11,505** cells remained below the threshold, **6,880** of them positive. These are year, market, interval and stage cells. Adjacent intervals and similar rules can measure much of the same behavior. Large calendar bars with few observations remain descriptive.

| Five-minute pattern | Market | 2020 | 2021 | 2022 | 2023 | 2024 | 2025 | Jan–Oct 2026 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| fvg · valid tap | NQ | +1.54 | +0.55 | +0.41 | +0.32 | +0.93 | -0.05 | +0.50 |
| fvg · valid tap | GC | +1.41 | +1.05 | -0.00 | +0.68 | +0.50 | -0.07 | +1.36 |
| ifvg · valid tap | NQ | +0.21 | -1.77 | +0.14 | -0.05 | +1.02 | -1.22 | +0.89 |
| ifvg · valid tap | GC | -0.19 | +0.37 | -0.85 | -0.09 | -1.28 | -0.86 | +0.17 |
| mss · confirmation | NQ | +4.03 | +0.66 | +1.19 | +1.48 | +3.00 | +1.00 | +0.58 |
| mss · confirmation | GC | +0.88 | -0.09 | +3.03 | +1.61 | +3.07 | +4.82 | +1.43 |
| displacement · confirmation | NQ | +2.08 | +2.04 | +1.81 | +1.41 | +2.07 | +3.98 | +2.10 |
| displacement · confirmation | GC | +2.54 | +0.96 | -0.23 | -1.43 | +2.35 | +3.97 | +3.43 |
| relative volume breakout · confirmation | NQ | +0.72 | +2.73 | +1.47 | +0.38 | +1.64 | +2.49 | +0.61 |
| relative volume breakout · confirmation | GC | +1.15 | +1.04 | -0.15 | +0.75 | +4.13 | +3.41 | +2.06 |
| range breakout · confirmation | NQ | -0.84 | +0.57 | -0.81 | -1.23 | +0.58 | +0.80 | -0.28 |
| range breakout · confirmation | GC | +0.37 | +0.29 | +0.05 | +0.94 | +2.68 | +1.84 | +1.07 |
| engulfing · confirmation | NQ | -0.40 | +1.19 | +0.46 | -0.84 | -0.03 | +1.05 | -0.04 |
| engulfing · confirmation | GC | +0.67 | +0.78 | -0.23 | -0.70 | -0.18 | +1.50 | +1.52 |
| head shoulders · confirmation | NQ | +2.18 | +1.32 | +1.40 | +1.88 | +1.55 | +0.81 | +3.01 |
| head shoulders · confirmation | GC | -0.64 | +3.57 | -1.40 | +1.51 | +6.36 | +7.11 | +4.51 |

Values are favorable-first differences from matched bars, in percentage points.

**Cross-market repeatability:** 0 term/stage/interval combinations in the detailed minute study had an adjusted positive difference of at least two percentage points in five of six 2020–25 years in both markets. This is a descriptive check on already observed years.

| 15-minute definition | Market | 2020 | 2021 | 2022 | 2023 | 2024 | 2025 | Jan–Oct 2026 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| mss | NQ | +8.25 | +6.44 | +6.17 | -0.77 | +5.46 | +5.36 | +6.04 |
| mss | GC | +4.67 | +1.02 | -1.03 | +1.82 | -1.58 | +1.48 | +5.24 |
| displacement | NQ | +4.13 | +5.47 | +2.84 | +3.16 | +4.37 | +3.54 | +3.97 |
| displacement | GC | +1.71 | +1.69 | +1.27 | +2.10 | +2.83 | +4.13 | +1.71 |
| relative volume breakout | NQ | +1.04 | +4.65 | +1.14 | +2.13 | +3.06 | +2.45 | +0.70 |
| relative volume breakout | GC | +2.87 | +1.35 | -0.02 | +3.09 | +2.59 | +4.90 | +0.27 |

## Prior daily volume profile

Verified **78,756** profile estimates and **74,460** next-session observations. Full Globex and fixed day windows are separate. The study tests three price-bin widths and four allocation methods. Real trades at price were unavailable. Exact bounds allocate the minimum quantity forced by distinct observed OHLC prices and bound the rest by each minute's observed range.

| Year | NQ POC / midpoint touch | Gold POC / midpoint touch | NQ similar-distance POC / midpoint | Gold similar-distance POC / midpoint |
| --- | ---: | ---: | ---: | ---: |
| 2020 | 76.0% / 66.5% (n=221) | 73.0% / 63.1% (n=222) | 43 / 42 (n=63) | 45 / 43 (n=59) |
| 2021 | 75.1% / 66.4% (n=229) | 74.8% / 71.2% (n=226) | 46 / 46 (n=61) | 37 / 37 (n=47) |
| 2022 | 72.7% / 62.6% (n=227) | 70.1% / 64.3% (n=224) | 42 / 41 (n=56) | 37 / 37 (n=54) |
| 2023 | 73.2% / 62.9% (n=224) | 75.3% / 66.8% (n=223) | 45 / 46 (n=64) | 52 / 48 (n=62) |
| 2024 | 75.6% / 67.6% (n=225) | 73.0% / 68.6% (n=226) | 47 / 47 (n=66) | 42 / 40 (n=53) |
| 2025 | 74.3% / 66.5% (n=218) | 70.4% / 64.1% (n=223) | 42 / 43 (n=56) | 33 / 32 (n=50) |
| 2026 | 80.5% / 62.6% (n=190) | 71.5% / 69.9% (n=186) | 32 / 32 (n=43) | 36 / 35 (n=49) |

Similar distance means both reference levels were on the same side of today's open and within one tenth of the prior range of one another in distance from that open. A touch means a minute range contained the level.

| Market | Daily bin-size bounds that uniquely identify POC, all windows | Tests |
| --- | ---: | ---: |
| NQ | 2 | 9,801 |
| GC | 40 | 9,888 |

## Calendar price series

Verified two actually observed same-minute closes before **61 of 61** contract changes. Each roll offset starts at the actual switch and leaves earlier prices unchanged. The unadjusted minute series remains the basis for intraday conditions and profiles. Long-period counts have their own coverage table.

## 25 projects, in execution order

Twenty-three repositories came from the original list. TA-Lib and py-market-profile are the two additions. A component check, source reading and an engine execution have different coverage.

| Order | Repository and pinned commit | Evidence | Finding |
| ---: | --- | --- | --- |
| 1 | [Khaymat/pyvsmc](https://github.com/Khaymat/pyvsmc/tree/55008a6dce09e0e36691d2e34150f0f499ac4f4b) | behavior pass | Third-candle FVG, later tap, and two-candle confirmation delay. |
| 2 | [smtlab/smartmoneyconcepts](https://github.com/smtlab/smartmoneyconcepts/tree/d57d66a73d7b62ca0f1acc214b7b8d291a7e55e6) | behavior pass | Backplotted middle-candle FVG is only available after the third candle. |
| 3 | [harshatangirala/smc-ict-research](https://github.com/harshatangirala/smc-ict-research/tree/69f210cd35605840c811aa865007dde4f3e85970) | behavior pass | Ran published no-lookahead tests; market results use our distinct data. |
| 4 | [frankabingale1111/smc-backtest](https://github.com/frankabingale1111/smc-backtest/tree/2349907aad553200bac822aac7f91add67a281f7) | behavior mismatch | The bullish detector fires where the outer candle ranges overlap. |
| 5 | [tuomaslaukala/ICT-Strategy-Backtest](https://github.com/tuomaslaukala/ICT-Strategy-Backtest/tree/c8fe90a6fb8c176d64d989fc7c312d869b20b608) | source mismatch | In MetaTrader series convention shift 0 is current, and polarity is reversed versus the canonical three-bar gap. No MT5 execution. |
| 6 | [polakowo/vectorbt](https://github.com/polakowo/vectorbt/tree/9ac1b697166b00911def494cf95937274218aa54) | behavior pass | Vectorized replay matches $104/$110 opens and $2 net. Explicit order shift is still required. |
| 7 | [kernc/backtesting.py](https://github.com/kernc/backtesting.py/tree/ca2e2611621e472542ba90f7243a1fa06a7d7108) | behavior pass | One next-open $104 entry and $110 exit, $2 net after $4 aggregate fees. |
| 8 | [databento/databento-python](https://github.com/databento/databento-python/tree/f6529f1062e0642fe52334d767a72f2a75244398) | behavior pass | Native SDK imports. Distinguishes minute bars and trades. No requests or credential use. |
| 9 | [nautechsystems/nautilus_trader](https://github.com/nautechsystems/nautilus_trader/tree/5cf809b98676ff30ce86810165fd299720b4f7e9) | behavior pass (follow-up) | Pinned examples use native Rust extension. No compatible installed Nautilus package. Reviewed the pinned fill-model fixture. Installed wheel 1.231.0 ran NQ-style bar-timing fixture on synthetic ES. It filled on signal closes 101/107 with $2 per order. This configuration differs from next-open execution. |
| 10 | [QuantConnect/Lean](https://github.com/QuantConnect/Lean/tree/53236fa4a23433a96c7f57cbe7850dba9be840ac) | behavior pass (follow-up) | Reviewed pinned ImmediateFillModel and its upstream test file. No compatible .NET SDK installed. The broad NUnit host aborted during its Python lifecycle. A direct native .NET runner passed six cases from the pinned ImmediateFillModelTests. It checked open versus current-price fills and both market order directions. |
| 11 | [nkaz001/hftbacktest](https://github.com/nkaz001/hftbacktest/tree/5f3ec40b2afb764e0fea112f941ed85523ef4e88) | behavior pass (follow-up) | Reviewed pinned queue models. Existing minute OHLCV cannot populate order-book queue, trade sequence or latency inputs. Native release 2.4.4 replayed a generated L2 book and verified two timed changes of quote. Actual futures queue positions and latencies are still unobserved. |
| 12 | [PyneSys/pynecore](https://github.com/PyneSys/pynecore/tree/055f8044341752814c4e8217c0de5fe26514e8a8) | behavior pass (follow-up) | Pinned series/math source inspected. Pine compiler/runtime comparison requires a confirmed compatible PyneCore package. Installed release 6.14.1 exercised the native math path. The pinned source declares 6.14.2, which lacked the Windows wheel. Pine compilation requires the optional compiler service. |
| 13 | [theonetrade/pynecore-strategies](https://github.com/theonetrade/pynecore-strategies/tree/13f6388d7d95144bb828f8881bede77cf2008ea7) | behavior pass (follow-up) | Reviewed a pinned Pine strategy specimen. Standalone compile awaits the compatible PyneCore runtime and symbol mapping. Ran the pinned precompiled Liquidity Sweep Breakout script on 1,240 generated one-minute bars in a local PyneCore workspace. This was a compatibility check. |
| 14 | [freqtrade/freqtrade](https://github.com/freqtrade/freqtrade/tree/1903a866db6a4d0dd15eead0de3c3d3637050e47) | behavior pass | An hourly close is attached to the 15-minute bar that closes at the hourly boundary. No crypto or CME strategy executed. |
| 15 | [jesse-ai/jesse](https://github.com/jesse-ai/jesse/tree/ddb5a66183bea4da824492dc4ebaae1125856fde) | behavior pass | No signal until a strict close beyond the threshold. Crypto platform kept outside CME results. |
| 16 | [Superalgos/Superalgos](https://github.com/Superalgos/Superalgos/tree/9f0fb59edd4bae7afa08d06c366e0bcb48103aec) | behavior pass | Verified timeframe units. Full crypto trading platform replay remains outside this fixture. |
| 17 | [Superalgos/superalgos-v2](https://github.com/Superalgos/superalgos-v2/tree/c77e26061d629e730dc2ae6b10d24a4bc558b360) | behavior pass | Verified 4h aggregation over 1m external bars for a finer execution feed. |
| 18 | [microsoft/RD-Agent](https://github.com/microsoft/RD-Agent/tree/484776c211e4fbbeef03e0ec00d6bbee7362a4f4) | behavior pass (follow-up) | Inspected architecture, offline parser test and model API wiring. An end-to-end agent loop requires model and execution-environment configuration. Pinned embedding-similarity calculation matched a deterministic stub. No embeddings, model calls or autonomous research run used external services. |
| 19 | [microsoft/qlib](https://github.com/microsoft/qlib/tree/54355232463878d2eebb91fe0ee5fa7fa1f5976c) | behavior pass (follow-up) | Reviewed the pinned time-indexing operators. Full Qlib backtest requires its compiled extensions and a separately prepared Qlib futures dataset. Ran the pinned Ref method with a local series. A positive offset reads history; a negative offset reads future bars. No market model or Qlib data adapter ran. |
| 20 | [AI4Finance-Foundation/FinRL](https://github.com/AI4Finance-Foundation/FinRL/tree/5df023ed3faab4cb529bc7e2837a7fb331067cf2) | behavior pass (follow-up) | The documented stock environment uses cash/stock inventory, equity data and action scaling. A futures margin/roll environment and a frozen RL experiment are absent. Pinned stock environment ran a tiny buy and sell, charging both costs and advancing the day. Its equity portfolio mechanics do not establish a futures result. |
| 21 | [TauricResearch/TradingAgents](https://github.com/TauricResearch/TradingAgents/tree/9fa1196fffbcfd9de5146d2dd2869df84ab99838) | behavior pass | Verified explicit benchmark override. Full LLM analyst loop and historical news not supplied. |
| 22 | [virattt/ai-hedge-fund](https://github.com/virattt/ai-hedge-fund/tree/5c553b5222044f6a5527bd377b4104c50ee0ad28) | behavior pass (follow-up) | Reviewed pinned portfolio-risk and signal modules. Historical model inputs and an authorized provider-backed research run are absent. Pinned pure risk-clamping function limited a 60% target to 25%. The LLM portfolio pipeline was outside the offline component check. |
| 23 | [SolomonBell/strategy-foundry](https://github.com/SolomonBell/strategy-foundry/tree/969861fe7c797ebed0a51410280e462eab260670) | behavior pass | Upstream window-order tests exercised. Its equity strategy runner was excluded from CME comparisons. |
| 24 | [TA-Lib/ta-lib-python](https://github.com/TA-Lib/ta-lib-python/tree/cbd8921c340c8ad330257ad807c2809cb557f6c5) | behavior pass | All 61 named candlestick detectors tested for prefix invariance on generated candles. |
| 25 | [bfolkens/py-market-profile](https://github.com/bfolkens/py-market-profile/tree/013ff8ca18a35c3fa12e7c4936c8d6205fe4abce) | behavior pass | Volume conservation and close-bin POC verified. This is a minute-bar estimator. |

## Independent verification

Recomputed **1,920** minute paths with a scalar implementation and checked **68,418,240** classifications against truncated input. Confirmed every supplied annual event row reconciles its favorable, adverse, tied and neither counts and each zone fill has a recorded tap. The daily profile fixture proves two trade histories can share minute OHLCV while yielding different exact points of control.

- [Exact expanded definitions](Expanded_Definitions.md)
- [Original definitions](Original_Definitions.md)
- [Detailed annual event outcomes](Detailed_Annual_Results.csv)
- [Detailed zone lifecycle](Detailed_Zone_Lifecycle.csv)
- [Every minute interval annual table](All_Interval_Annual.parquet)
- [Every calendar interval annual table](Calendar_Ladder_Annual.parquet)
- [Minute and same-contract calendar coverage](Interval_Coverage.csv)
- [Roll-adjusted calendar coverage](Calendar_Ladder_Coverage.csv)
- [Daily profile results](Daily_Profile_Annual.csv)
- [Daily profile identification](Daily_Profile_Identification.csv)
- [Full project evidence](Repository_Evidence.json)
