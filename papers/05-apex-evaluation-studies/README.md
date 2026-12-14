# 05. Apex Evaluation Studies & Continuous Experiments

Empirical evaluation of prop-firm trailing-drawdown mechanics across Apex Trader Funding account tiers (50K, 60K, 100K; EOD & Intraday), comprising **7 core summary papers** and **82 granular ablation reports** under `continuous-experiments/`.

> **Navigation:** [Repository Home](../../README.md) · [← 04. Flagship v10/v11](../04-algovibes-2026-and-cross-market/README.md) · [Apex Bridge & Runner Report](../04-algovibes-2026-and-cross-market/APEX_BRIDGE_AND_RUNNER_REPORT.md) · [LucidFlex 50K Monte Carlo](../03-strategy-lab-and-red-team-audits/START_TODAY_PLAYBOOK.md)

## Headline Verdict

- **0 honest strategies** hit a 60% single-month pass rate on a 100K Apex evaluation without blowing out trailing drawdown.
- **Full-size `NQ` is unviable** under Apex trailing drawdown (`58%–100%` breach rate). **`MNQ` + causal ATR14 volatility targeting** is mandatory (see [APEX_BRIDGE_AND_RUNNER_REPORT.md](../04-algovibes-2026-and-cross-market/APEX_BRIDGE_AND_RUNNER_REPORT.md)).

## Core Apex Summaries (7 Papers)

| Paper | Focus |
| :--- | :--- |
| [Apex_100K_Verdict.md](Apex_100K_Verdict.md) | Executive verdict on 100K Apex evaluation pass feasibility and risk limits. |
| [Apex_100K_Monthly_Research.md](Apex_100K_Monthly_Research.md) | Monthly rolling-window analysis for 100K evaluations. |
| [Apex_60_Percent_Combined_Results.md](Apex_60_Percent_Combined_Results.md) | Combined results testing whether any session system sustains a 60% pass rate. |
| [Apex_60_Percent_Session_Research_v1.md](Apex_60_Percent_Session_Research_v1.md) | Session-based evaluation screen (version 1). |
| [Apex_60_Percent_Session_Research_v2.md](Apex_60_Percent_Session_Research_v2.md) | Session-based evaluation screen (version 2). |
| [Apex_3_to_15_Minute_Scalp.md](Apex_3_to_15_Minute_Scalp.md) | 3-to-15-minute intraday scalping feasibility under Apex trailing drawdown. |
| [Apex_Rolling_Research.md](Apex_Rolling_Research.md) | Rolling evaluation window stability and regime analysis. |

## Continuous Experiment Archive (82 Papers)

Explore [`continuous-experiments/`](continuous-experiments/) for 82 granular ablation studies covering cushion sizing, passive entries, progress exits, overnight inventory, loss clustering, volatility regimes, and trade reviews.

- **Start Here:** [`continuous-experiments/RESEARCH_QUEUE.md`](continuous-experiments/RESEARCH_QUEUE.md) · [`continuous-experiments/Apex_Watcher_First_Cycle.md`](continuous-experiments/Apex_Watcher_First_Cycle.md)
