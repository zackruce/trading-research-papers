# ICT futures research results

**November 19, 2026. None of the three tested setups passed the development screen on Nasdaq-100 or gold futures.** Each lost money after modeled costs in both development years on both instruments. No candidate advanced to the 2024 holdout or paper alerts. Use GPT-6.2 Astra in Codex for research design and audit, and the checkpointed runner for repeatable tests.

## Development results

The fixed study used CME Databento minute bars with one outright futures contract per simulated trade. NQ used 09:30–12:00 New York time with a 40-tick stop and 80-tick target. GC used 08:20–11:00 with a 25-tick stop and 50-tick target. The simulator charged $5 per round trip, one adverse tick per market fill, and required one tick of penetration on limit targets. Contract selection used prior-session volume and a rule to avoid rolling backward. GC also applied a pre-delivery buffer. The ranges used the previous complete, adjacent morning window on the same contract.

MSS means market structure shift, confirmed when price closes through an already confirmed swing. FVG means fair value gap, a three-bar price imbalance. The final variant required a subsequent retrace into that gap. Random entries matched setup session and side across five fixed seeds. The other comparison was a range breakout.

| Futures | Setup | 2022 trades | 2022 net | 2022 95% range per session | 2023 trades | 2023 net | 2023 95% range per session | Two-year net |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| NQ | Sweep and reclaim | 635 | −$22,315 | −$137.72 to −$43.57 | 575 | −$2,480 | −$67.12 to $54.02 | −$24,795 |
| NQ | Sweep + MSS | 91 | −$1,300 | −$24.31 to $15.91 | 111 | −$520 | −$20.35 to $17.67 | −$1,820 |
| NQ | Sweep + MSS + FVG retrace | 50 | −$4,450 | −$32.04 to −$3.95 | 70 | −$5,390 | −$40.73 to −$3.35 | −$9,840 |
| GC | Sweep and reclaim | 308 | −$13,380 | −$109.96 to −$4.92 | 283 | −$3,855 | −$63.98 to $27.89 | −$17,235 |
| GC | Sweep + MSS | 91 | −$4,085 | −$41.94 to $6.60 | 97 | −$3,965 | −$39.13 to $6.93 | −$8,050 |
| GC | Sweep + MSS + FVG retrace | 54 | −$1,870 | −$23.48 to $8.99 | 54 | −$3,640 | −$30.24 to $2.34 | −$5,510 |

Intervals are descriptive estimates from 1,000 resamples of five-session blocks. They cover session-average P&L over complete development sessions, including zero-trade days. The [interval file](development-intervals.json) also covers differences against both controls. The [NQ](nq-2020-2024-study/results/report.json) and [GC](gc-2020-2024-study/results/report.json) reports record the exact control results, drawdowns, session coverage, and normalized-file hashes. The largest closed-trade drawdowns across a single year were $23,475 for NQ and $14,875 for GC, both on sweep and reclaim. Minute bars give provisional fills. Intraminute order, spreads, and queue position remain unverified.

## Repository queue

All 23 public source checkouts resolved to pinned commits. The [checkout log](repository-audit-local.json) records commands, full commit IDs, tracked license files and available top-level manifests. In the following table, **source only** means the checkout and metadata were checked. The browser fixture runner used generated prices and ran sequentially without mounting the project data directory.

| # | Repository | Commit | Runtime outcome or remaining work |
| ---: | --- | --- | --- |
| 1 | Khaymat/pyvsmc | `55008a6dce` | 116 upstream tests passed. The extra timing fixture confirmed the third-bar gap and the two-right-bar swing delay. Use as an indicator reference. |
| 2 | smtlab/smartmoneyconcepts | `d57d66a73d` | Extracted FVG function passed the timing fixture. Its middle-bar label becomes known on the next bar and the later mitigation is an outcome. Package entry point and ZigZag-dependent functions remain unchecked. |
| 3 | harshatangirala/smc-ict-research | `69f210cd35` | 14 upstream look-ahead tests passed. Its published daily-equity study was outside this fixture. |
| 4 | frankabingale1111/smc-backtest | `2349907aad` | Extracted FVG detector marked a bullish gap even where the first and third bars overlapped. The rule differs from the common gap definition. The vectorbt application remains unchecked. |
| 5 | tuomaslaukala/ICT-Strategy-Backtest | `c8fe90a6fb` | Source only. Read the reported XAUUSD experiment and rules. Reproduction requires MetaTrader 5 and matching tick data. |
| 6 | polakowo/vectorbt | `9ac1b69716` | Source only. Independent grid and replay require a compatible native Numba environment. |
| 7 | kernc/backtesting.py | `ca2e261162` | Attempted next-open and commission fixture. The package import needs `_multiprocessing`, which the browser Python runtime omits. The fill check remains open. |
| 8 | databento/databento-python | `f6529f1062` | Source only for the SDK. Local archives were processed with the campaign importer. Native SDK import and DBN decode remain open. |
| 9 | nautechsystems/nautilus_trader | `5cf809b986` | Source only. Event-driven replay is queued for a qualifying candidate and native runtime. |
| 10 | QuantConnect/Lean | `53236fa4a2` | Source only. Separate .NET backtest and data adapter remain open. |
| 11 | nkaz001/hftbacktest | `5f3ec40b2a` | Source only. Queue and latency replay require appropriate order-book data and a compatible runtime. |
| 12 | PyneSys/pynecore | `055f804434` | Source only. Compare a pinned Pine rule on the common fixtures. |
| 13 | theonetrade/pynecore-strategies | `13f6388d7d` | Source only. Strategy example awaits compatible PyneCore runtime. |
| 14 | freqtrade/freqtrade | `1903a866db` | Source only. Its crypto workflow is a separate market branch from these CME tests. |
| 15 | jesse-ai/jesse | `ddb5a66183` | Source only. Crypto smoke and comparison remain open. |
| 16 | Superalgos/Superalgos | `9f0fb59edd` | Source only. Completed checkout after enabling Git long paths for the queue's commands. |
| 17 | Superalgos/superalgos-v2 | `c77e26061d` | Source only. Platform example execution remains open. |
| 18 | microsoft/RD-Agent | `484776c211` | Source only. Small research loop awaits a compatible runtime and authorized model budget. |
| 19 | microsoft/qlib | `5435523246` | Source only. Point-in-time feature and model workflow remains open. |
| 20 | AI4Finance-Foundation/FinRL | `5df023ed3f` | Source only. Offline training and comparison require a compatible ML environment and a declared experiment. |
| 21 | TauricResearch/TradingAgents | `9fa1196fff` | Source only. A timed analyst test would need suitable inputs and model access. |
| 22 | virattt/ai-hedge-fund | `5c553b5222` | Source only. Model-driven workflow and its fit for minute futures remain untested. |
| 23 | SolomonBell/strategy-foundry | `969861fe7c` | Source only. Daily equity campaign format may be useful for tracking experiments. Intraday CME validation remains open. |

## Reproduction and checkpoint

From the project root, run:

```powershell
python -B -m unittest discover -s tests -v
python -B -m ict_research
python -B -m ict_research.repositories --checkpoint runs/repository-audit-local.json
```

The market command reuses completed reports. Use an empty `--runs` directory for a new campaign. For the repository fixtures, use Pyodide `314.0.8` with local NumPy, pandas, pytest, Polars, and Bokeh wheels and their locked dependencies. Start the loopback server and open the printed address in a browser. The server runs for seven minutes and presents one job at a time. The Node permission failure and the browser backtesting.py import failure were separate runtime limitations.

```powershell
python -B -m ict_research.smoke_server --runtime '/path/to/pyodide'
```

The tested source archives were `GLBX-20261117-FWFWL4J359.zip` for NQ and `GLBX-20261117-DFEYUGA67T.zip` for GC. The selected-contract streams contain 1,691,583 NQ bars and 1,692,864 GC bars. January 2025 GC is still reserved for follow-up. The next unfinished common-engine check is the same next-open and commission fixture in a native isolated Python environment. A future candidate would also need trade-level replay agreement and out-of-sample evidence before enabling paper alerts.
