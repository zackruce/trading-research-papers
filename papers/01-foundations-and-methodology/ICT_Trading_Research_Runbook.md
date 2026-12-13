# ICT and SMC Trading Research

## Model and run setup

Pick **GPT-6.2 Astra** in Codex to design the research harness, check signal timing, reconcile differences between engines, and audit the final results. High reasoning is a practical starting point if the picker offers it. GPT-6.2 Sol at Medium is the fallback for repository setup, repeatable adapter work and routine fixes. If you want a single model throughout, choose Astra. Run the experiments from a resumable program so completed setup and tests survive an agent usage limit or interruption.

OpenAI documents non-interactive Codex runs, workspace permissions and session resumption. GPT-6.2 models require Codex CLI 0.166.0 or later; the desktop model picker already shows the models. Use the desktop Codex workspace or an isolated, network-enabled runner that can access the GitHub and package endpoints required by the chosen repositories. [OpenAI model selection](https://developers.openai.com/api/docs/guides/model-selection) · [ChatGPT Work and Codex](https://help.openai.com/en/articles/20001275-chatgpt-work-and-codex) · [Codex non-interactive mode](https://learn.chatgpt.com/docs/non-interactive-mode)

This audit reviewed public repository descriptions and selected documentation on November 19, 2026. The local workspace had no files or market data, and Git could not resolve GitHub. The projects were not cloned, installed or smoke-tested. The shortlist reflects intended roles and documented capabilities. The target market, session, timeframe and dataset are still open.

## Recommended first comparison

Use **pyvsmc and smartmoneyconcepts** as reference implementations, **vectorbt** for the first sweep, **backtesting.py** for a simple independent bar-based cross-check, and **NautilusTrader or LEAN** for execution replay using the data and asset support that fit the chosen market. Databento is a potential source for the data, depending on the instrument. For supported crypto, add a Freqtrade or Jesse comparison. Use PyneCore when replicating a particular Pine strategy.

Start from a single rule specification and use a shared signal ledger. For the first hypothesis, define the prior session’s completed high and low, what counts as a sweep and reclaim, when a market-structure shift becomes confirmed, and whether a later fair-value-gap retrace triggers the order. Test the sweep alone, sweep plus structure shift, and sweep plus structure shift plus FVG, alongside a session-matched random-entry baseline and a simple range-breakout baseline. Treat order blocks, kill zones, or other ICT concepts as predeclared variants with an explicit trial budget. Rules that use the same underlying data or engine are correlated evidence.

The S&P 500 study in the list reports that its earlier results contained forward-looking FVG-fill signals and that its corrected tests across 44 concepts found no concept beat the matched null. Its daily stock tests leave intraday setups open for separate evaluation. Its README also identifies differently licensed files, so check the specific file before reuse. [Study, methods and licensing](https://github.com/harshatangirala/smc-ict-research)

## Repository queue

Run one repository at a time in the order below. A checkout and smoke test answer whether a tool runs. A common experiment answers whether it contributes to the trading workflow. Record both outcomes for every project. Run the smallest relevant documented example when practical, and record why a repository cannot be used on the common experiment.

| Repository | Where to use it | First check |
| --- | --- | --- |
| [Khaymat/pyvsmc](https://github.com/Khaymat/pyvsmc) | First pass | Compare fair value gaps, swings, structure breaks and liquidity sweeps against known fixtures. Confirm when each output first becomes actionable. |
| [smtlab/smartmoneyconcepts](https://github.com/smtlab/smartmoneyconcepts) | First pass | Compare the exact linked package’s FVG, highs/lows, order-block and liquidity outputs with the same fixtures. |
| [harshatangirala/smc-ict-research](https://github.com/harshatangirala/smc-ict-research) | First pass | Run the documented small reproduction when dependencies allow. Reuse the ideas behind its truncation and matched-baseline tests. Check file-level licensing before copying any code. |
| [frankabingale1111/smc-backtest](https://github.com/frankabingale1111/smc-backtest) | First pass | Reproduce its sweep plus FVG example, then port the rule into the common signal specification for a fair comparison. |
| [tuomaslaukala/ICT-Strategy-Backtest](https://github.com/tuomaslaukala/ICT-Strategy-Backtest) | First pass | Run its published setup and extract the exact rule, market and assumptions for comparison. |
| [polakowo/vectorbt](https://github.com/polakowo/vectorbt) | First pass | Run the common rule grid cheaply. Match the entry, exit and fee settings to the reference simulator. |
| [kernc/backtesting.py](https://github.com/kernc/backtesting.py) | First pass | Run a readable second implementation on simple bar data. Treat differences in intrabar order sequencing explicitly. |
| [databento/databento-python](https://github.com/databento/databento-python) | Data | Test import and a local DBN fixture where available. Check schema and symbology and estimate cost before requesting metered data. |
| [nautechsystems/nautilus_trader](https://github.com/nautechsystems/nautilus_trader) | Execution replay | Re-run shortlisted rules with event-driven orders and the chosen data, cost and fill assumptions. |
| [QuantConnect/Lean](https://github.com/QuantConnect/Lean) | Execution replay | Use a second engine if the asset, data format, setup and brokerage model fit. Compare trade records and explain differences. |
| [nkaz001/hftbacktest](https://github.com/nkaz001/hftbacktest) | Conditional execution replay | Evaluate queue position and latency only when they can affect the strategy and suitable order-book data exists. |
| [PyneSys/pynecore](https://github.com/PyneSys/pynecore) | Pine comparison | Compare Pine-derived rules with the common signal implementation, including timestamps and repainting behavior. |
| [theonetrade/pynecore-strategies](https://github.com/theonetrade/pynecore-strategies) | Pine comparison | Smoke-test compatible samples. Audit attribution and select only strategies related to the stated hypotheses. |
| [freqtrade/freqtrade](https://github.com/freqtrade/freqtrade) | Crypto branch | Run the quickstart and lookahead analysis where appropriate. Use it for common comparisons if the selected market is supported crypto. |
| [jesse-ai/jesse](https://github.com/jesse-ai/jesse) | Crypto branch | Run the documented smoke test and compare it with Freqtrade on equivalent crypto rules and fees when relevant. |
| [Superalgos/Superalgos](https://github.com/Superalgos/Superalgos) | Crypto platform | Check whether its visual strategy, charting and paper-trading workflow add value for the selected market. |
| [Superalgos/superalgos-v2](https://github.com/Superalgos/superalgos-v2) | Platform | Verify the public checkout, current setup and backtest or paper-trading path locally. The public search listing was available even though the direct page did not load in this review. |
| [microsoft/RD-Agent](https://github.com/microsoft/RD-Agent) | Research automation | Try its smallest compatible research loop with the locked evaluator and an explicit model budget. Record provider or runtime blockers. |
| [microsoft/qlib](https://github.com/microsoft/qlib) | ML research | Check whether its data and experiment tooling fits the chosen market. Benchmark any model on the same splits as the fixed rules. |
| [AI4Finance-Foundation/FinRL](https://github.com/AI4Finance-Foundation/FinRL) | RL research | Smoke-test a documented environment or example. Compare any trained policy with fixed rules using the same costs and action constraints. |
| [TauricResearch/TradingAgents](https://github.com/TauricResearch/TradingAgents) | LLM analyst workflow | If suitable point-in-time inputs and provider budget exist, compare its contributions to the same benchmark with timestamps and costs logged. |
| [virattt/ai-hedge-fund](https://github.com/virattt/ai-hedge-fund) | LLM analyst workflow | Evaluate the documented research workflow and its asset and data fit. Record the provider dependency and benchmark any added signal. |
| [SolomonBell/strategy-foundry](https://github.com/SolomonBell/strategy-foundry) | Research automation | Review the campaign workflow. Its README documents a daily, long-only, equity-oriented real backtest and synthetic mode. Treat intraday ICT use as an extension and keep synthetic metrics out of comparisons. |

## Acceptance criteria

1. **Data and timestamps.** Record instrument and venue, contract or symbol, data source and hash, bar timestamp convention, exchange calendar and timezone, session, date range, fee schedule, slippage assumptions, and any futures roll rule. A data fetch starts with a cost estimate and an approved budget. Use completed bars only. A swing needing bars to the right becomes tradable when those bars arrive. An FVG’s future fill or mitigation belongs in the outcome ledger. [Databento cost estimates](https://databento.com/docs/api-historical/metadata/metadata-get-cost?lang=python) · [Databento futures symbology](https://databento.com/docs/conventions/symbology)
2. **Signal integrity.** Log the formation, confirmation, order and fill times separately. Verify known cases, then truncate the input at each decision timestamp and check that the signals available at that time match those from the full run. Use the same trade rules and compare order and fill records across engines before comparing performance. Predefine how gaps and same-bar stop/target ambiguity are handled, and use finer data where bar-level ordering materially changes results.
3. **Out-of-sample evaluation.** Lock a chronological holdout before strategy search. Run walk-forward tests on the earlier history with boundaries that account for overlapping labels or holding periods. Record every variant tried, use predeclared multiple-testing controls where feasible, and run the final holdout on a frozen specification. Report trades, net expectancy, drawdown, results by split, and sensitivity to costs and neighboring parameter values. Add uncertainty intervals suited to clustered trades. A promotion threshold must be specified before the holdout is read. [Probability of Backtest Overfitting](https://scholarworks.wmich.edu/math_pubs/42/) · [Deflated Sharpe Ratio](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=2460551)
4. **Paper-trading companion.** Build a timestamped replay and paper-alert view for any candidate that passes the research gates. Include the setup, trigger, entry assumptions, invalidation, stop and target rules, trade journal, and simulated fills. The user makes the trading decisions. Log an explicit no-candidate or inconclusive result if sample size, costs, cross-engine discrepancies or out-of-sample performance fail the gates.

## Codex launch prompt

Attach this file in Codex or place it at the project root. Use the following prompt to start and use the same file and checkpoint to resume.

```text
Execute the ICT and SMC Trading Research brief in ICT_Trading_Research_Runbook.md.
Run the 23 public repositories in the queue in order. Start with a network and
toolchain preflight, then check out each repository in an isolated directory and
record the resolved commit, license, dependency requirements, exact commands,
run status, logs and reuse decision. Run the smallest relevant documented test
or example. Inspect install and run commands before executing them. Use an
isolated environment with no broker credentials or access to unrelated files.
Keep one repository run active at a time within this campaign. Record blockers
and continue independent work. Never treat a blocked or synthetic run as a real
backtest result.

Implement the smallest common harness that can run jobs sequentially and resume.
Persist the repository queue, simulation inputs, seeds, experiment IDs, status,
errors, and per-trade ledgers so a restart skips identical completed jobs.
Stop the campaign when the queue and defined experiments finish, or persist the
checkpoint if the remaining steps all require missing inputs or access.

Use the selected instrument, session, timeframe and local historical data if
already present. If they are missing, finish repository triage and deterministic
fixture tests first. Then ask in one message for the missing market, session,
timeframe and data parameters needed to start real experiments. Use the runbook's
timing, baseline, execution realism, and holdout criteria. Predeclare the rule
grid and acceptance thresholds before opening the holdout. Start with sweep-only,
then add structure shift and FVG separately. Replay shortlisted configurations
in a second engine and reconcile trade-level differences. Use optional ML or
LLM ideas only as logged experiments under the same evaluation contract.

Return the full 23-repository status table, reproducible commands, the results
table with costs and uncertainty, and a paper-trading companion for any passing
setup. Otherwise report the inconclusive or no-candidate result and why. Keep
this campaign in offline backtest and paper simulation mode. Do not place orders,
publish results, or spend on data or external APIs without explicit approval.
```

Resume prompt: **Continue from the latest campaign checkpoint and run the next unfinished jobs under the same brief.**

