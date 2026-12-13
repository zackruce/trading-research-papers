<div align="center">

# Quantitative Futures Trading Research Papers (2018–2026)

**A red-team-audited archive of 115 empirical studies across CME Equity Index (`NQ`/`MNQ`, `ES`/`MES`, `YM`/`MYM`) and COMEX Gold (`GC`/`MGC`) futures.**

[![Papers](https://img.shields.io/badge/Research_Papers-115-1f6feb?style=flat-square)](#repository-structure--paper-index)
[![Dataset](https://img.shields.io/badge/Dataset-12.2M_1m_Bars_(2018--2026)-0e8a16?style=flat-square)](#methodology--audit-standards)
[![Markets](https://img.shields.io/badge/Markets-NQ_%C2%B7_ES_%C2%B7_YM_%C2%B7_GC-5319e7?style=flat-square)](#headline-scorecard)
[![Audit](https://img.shields.io/badge/Audit-Red--Team_Verified-d93f0b?style=flat-square)](papers/03-strategy-lab-and-red-team-audits/MASTER_RED_TEAM_AUDIT_AND_FIXES.md)
[![Scope](https://img.shields.io/badge/Scope-Papers_Only_(No_Raw_Data)-57606a?style=flat-square)](#scope-notice)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](LICENSE)

[Headline Scorecard](#headline-scorecard) •
[Research Pipeline](#causal-research--red-team-pipeline) •
[Portfolio Architecture](#verified-4-market-portfolio-architecture) •
[Paper Index](#repository-structure--paper-index) •
[Methodology](#methodology--audit-standards) •
[Human Guide](#setup--usage-instructions-humans) •
[AI Agent Guide](#setup--usage-instructions-ai-agents)

</div>

---

## Scope Notice

> **Research Papers Only:** This repository intentionally contains **only sanitized Markdown research papers and documentation**. Raw Databento market data (`.parquet`, `.csv`, `.dbn`, `.zip`), API keys, broker credentials, and proprietary live/backtest execution scripts are excluded. All results are self-contained and reproducible from clean-room CME/COMEX 1-minute OHLCV data using the methodology documented below.

---

## Headline Scorecard

Across **9 years** of 1-minute futures data (**~12.2 million bars**: `NQ` 3.01M, `ES` 3.11M, `YM` 3.09M, `GC` 3.01M; `2018-01-01` to `2026-10-30`) tested under strictly causal next-bar-open execution, stop-first intrabar resolution, exact contract-roll protection, realistic CME/Tradovate fees, and 1-tick to 4-tick slippage stress:

| Campaign / Study | Scope Tested | Verdict | Key Verified Metrics | Flagship Paper |
| :--- | :--- | :---: | :--- | :--- |
| **ICT & PA Terminology Audit** | 83 mechanical definitions (`NQ` & `GC`, 4.6M 1m bars, 73.5M event rows) | ❌ No Edge | **0 / 83** passed cross-market 5m repeatability screen | [ICT_Terminology_Audit.md](papers/02-ict-and-market-physics-audits/ICT_Terminology_Audit.md) |
| **Market Physics Encyclopedia (`v8` Clean)** | 2,499 non-overlapping year × concept × TF cells (`NQ` & `GC`) | ⚠️ 94.8% Noise | **94.76%** coin flips; **12 / 2,499** BH-FDR (`q <= 0.05`); `PA_SessionMom_Cont` (NQ 1H) only non-1m pooled survivor | [Market_Physics_Encyclopedia_Clean_2018_2026.md](papers/02-ict-and-market-physics-audits/Market_Physics_Encyclopedia_Clean_2018_2026.md) |
| **Algovibes 2026 Audit (`v10`)** | 108/108 verified 2026 videos → 20 strategies × 4 markets (115,761 trades) | ✅ NQ Portfolio | `UPG_5Eng_InvVol_DEV`: **+$1,001,919** (1t Sh **2.17**), 4t Sh **1.90**, +1m delay Sh **2.06**, **9/9** positive yrs; MNQ 1t **+$97,121** (Sh **2.10**, DD `-$4,129`) | [ALGOVIBES_2026_RESEARCH_REPORT.md](papers/04-algovibes-2026-and-cross-market/ALGOVIBES_2026_RESEARCH_REPORT.md) |
| **Cross-Market Diversification (`v11`)** | 117 non-breakout runs (39 designs × `ES`, `YM`, `GC`; 116,394 trades) | ✅ 4-Market Lift | **0 / 51** intraday ICT/VWAP survived; daily IBS/RSI2/2-Down survivors (**36/36** plateau) lift 2t ALL Sh **2.06 → 2.45**, OOS Sh **2.28 → 2.80**, MaxDD **-20.7%** | [V11_CROSS_MARKET_DIVERSIFICATION_REPORT.md](papers/04-algovibes-2026-and-cross-market/V11_CROSS_MARKET_DIVERSIFICATION_REPORT.md) |
| **Apex & Prop-Firm Evaluations** | Apex 50K/60K/100K (EOD & Intraday) + LucidFlex 50K 24m Monte Carlo | ⚠️ Strict Sizing | **0** honest strategies hit 60%/mo single-month pass; full-size `NQ` breaches **58%–100%**; **`MNQ` + causal ATR14 sizing** required; `$1k` start carries **19.5%–23.9%** 24m zero-payout risk | [APEX_BRIDGE_AND_RUNNER_REPORT.md](papers/04-algovibes-2026-and-cross-market/APEX_BRIDGE_AND_RUNNER_REPORT.md) |

---

## Causal Research & Red-Team Pipeline

Every strategy family in `v2`–`v11` is pushed through a strict falsification funnel designed to eliminate lookahead bias, roll-gap artifacts, and multiple-testing winner's curse:

```mermaid
flowchart LR
    A["Raw CME / COMEX 1m OHLCV<br/>NQ · ES · YM · GC (2018–2026)<br/>12.2M Bars + Real Volume"] --> B["Data Integrity Layer<br/>18:00 ET Session Anchor<br/>Exact symbol_id Roll Guard<br/>NYSE Holiday / Half-Day Filter"]
    B --> C["Causal Execution Engine<br/>Closed-Bar Signal -> t+1 Open Fill<br/>Stop-First Intrabar Resolution<br/>1t / 2t / 4t Slippage + 1m Delay"]
    C --> D["Chronological Splits<br/>PRE (2018–19) · DEV (2020–23)<br/>VAL (2024) · HOLD (2025–26)"]
    D --> E{"Red-Team & Statistical Gates<br/>BH-FDR q <= 0.05<br/>5,000x 20d Block Bootstrap<br/>500x Drift Null · 36-pt Plateau"}
    E -->|Fail / Overfit| F["Quarantined / Rejected<br/>e.g., K1 (v6), Seline (v7),<br/>E6 Partials, 0/51 Intraday v11"]
    E -->|Pass All Gates| G["Verified Portfolio Sleeves<br/>v10 NQ 5-Engine Portfolio<br/>+ v11 ES / YM / GC Daily MR"]
```

---

## Verified 4-Market Portfolio Architecture

Pairing the `v10` 5-engine NQ portfolio (`UPG_5Eng_InvVol_DEV`) with uncorrelated `v11` daily mean-reversion sleeves on ES, YM, and GC (`+0.003` to `+0.056` daily PnL correlation to NQ) using strictly DEV-fitted inverse-volatility weights (`P4_4Mkt_Risk50_15_15_20_DEV`):

```mermaid
flowchart TB
    subgraph NQ["NQ Core: UPG_5Eng_InvVol_DEV (50% Risk Budget)"]
        E1["E1: S01 StGallen NoiseBand<br/>+ AlignOvernightBias (w=1.213)"]
        E2["E2: S02a Joop 5m Trail<br/>+ NotAgainstOvernightBias (w=0.925)"]
        E3["E3: S05 Overnight Red-Day Long<br/>18:00–04:00 ET (w=1.269)"]
        E4["E4: S11 Daily ZScore5 MR<br/>15:55 ET Apex-Safe Exit (w=0.577)"]
        E5["E5: S10a WideYest 10:01–12:00<br/>Intraday Momentum (w=1.016)"]
    end

    subgraph DIV["Cross-Market Daily Mean-Reversion Sleeves (50% Risk Budget)"]
        ES["ES Sleeve (15%)<br/>IBS VolSc SMA100 (Sh2t 1.00)<br/>2-Down RTH Rebound (Sh2t 0.87)<br/>Corr to NQ: +0.003"]
        YM["YM Sleeve (15%)<br/>Daily IBS Long-Only (Sh2t 1.26)<br/>BH-FDR q=0.0116 · 8/9 yrs<br/>Corr to NQ: +0.056"]
        GC["GC Sleeve (20%)<br/>Daily IBS VolSc SMA100 (Sh2t 0.68)<br/>4/4 Splits Positive · OOS PF 2.57<br/>Corr to NQ: +0.041"]
    end

    NQ --> PORT["Combined 4-Market Portfolio (P4_4Mkt_Risk50_15_15_20_DEV)<br/>2t ALL Sharpe: 2.06 -> 2.45 | 4t Sharpe: 2.24<br/>OOS 2024–2026 Sharpe: 2.28 -> 2.80 | Calmar: 2.69 -> 3.80<br/>MaxDD: -20.7% (-$41.5k -> -$32.9k) | NQ PnL Share: 100% -> 70.1%"]
    DIV --> PORT
```

---

## Repository Structure & Paper Index

```text
trading-research-papers/
├── README.md                                          # Main index, diagrams, human & AI usage guide
├── AGENTS.md                                          # Dedicated operating & verification guide for AI agents
├── LICENSE                                            # MIT License
├── .gitignore                                         # Blocks raw market data, secrets, and local artifacts
└── papers/
    ├── 01-foundations-and-methodology/                # 8 papers: runbooks, initial ICT/SMC & ORB baselines
    ├── 02-ict-and-market-physics-audits/              # 7 papers: 83-pattern audit, cross-TF combos, clean encyclopedia
    ├── 03-strategy-lab-and-red-team-audits/           # 8 papers: v2–v9 studies, forensic remediation & quarantines
    ├── 04-algovibes-2026-and-cross-market/            # 3 flagship papers: v10 Algovibes, Apex bridge, v11 diversification
    └── 05-apex-evaluation-studies/                    # 7 core Apex studies + 82 continuous experiment reports
```

### 04. Flagship 2026 `@Algovibes` & Cross-Market Studies (`papers/04-algovibes-2026-and-cross-market/`)
| Paper | Summary |
| :--- | :--- |
| [ALGOVIBES_2026_RESEARCH_REPORT.md](papers/04-algovibes-2026-and-cross-market/ALGOVIBES_2026_RESEARCH_REPORT.md) | **Flagship (`v10`):** 4-iteration empirical audit of 108/108 verified 2026 `@Algovibes` videos, stress tests, overnight-bias upgrades, and 5-engine NQ/MNQ portfolio. |
| [APEX_BRIDGE_AND_RUNNER_REPORT.md](papers/04-algovibes-2026-and-cross-market/APEX_BRIDGE_AND_RUNNER_REPORT.md) | **Flagship (`v10` Bridge):** Exact minute-by-minute Apex 50K/60K/100K (EOD & Intraday) bridge, NQ vs. MNQ breach analysis, and causal ATR14-targeted sizing. |
| [V11_CROSS_MARKET_DIVERSIFICATION_REPORT.md](papers/04-algovibes-2026-and-cross-market/V11_CROSS_MARKET_DIVERSIFICATION_REPORT.md) | **Flagship (`v11`):** 117 non-breakout runs across ES, YM, and GC; daily IBS/RSI2/2-Down survivors; 4-market portfolio lifting OOS Sharpe to `2.80`. |

### 03. Strategy Lab & Red-Team Audits (`papers/03-strategy-lab-and-red-team-audits/`)
| Paper | Summary |
| :--- | :--- |
| [MASTER_RED_TEAM_AUDIT_AND_FIXES.md](papers/03-strategy-lab-and-red-team-audits/MASTER_RED_TEAM_AUDIT_AND_FIXES.md) | **Must-Read:** Forensic audit log documenting every bug found and fixed across campaigns `v2`–`v8`. |
| [Final_Audited_Report_v2.md](papers/03-strategy-lab-and-red-team-audits/Final_Audited_Report_v2.md) | `NoFight4H_5m_v2` strictly causal 5-timeframe NQ momentum study (2020–2026). |
| [Research_Paper_Trade_Journal_v3.md](papers/03-strategy-lab-and-red-team-audits/Research_Paper_Trade_Journal_v3.md) | Red-team-remediated 9-year NQ/MNQ research paper & exit science (`N = 942` roll-cleaned trades). |
| [START_TODAY_PLAYBOOK.md](papers/03-strategy-lab-and-red-team-audits/START_TODAY_PLAYBOOK.md) | Red-team-remediated `$1,000` LucidFlex `$50K` 24-month Monte Carlo playbook (5d/20d/60d blocks). |
| [V9_UNTOUCHED_ES_YM_REPORT.md](papers/03-strategy-lab-and-red-team-audits/V9_UNTOUCHED_ES_YM_REPORT.md) | Zero-snooping out-of-market validation on untouched ES & YM with exact Databento `instrument_id` rolls. |
| [Strategy_Research_and_Trade_Journal.md](papers/03-strategy-lab-and-red-team-audits/Strategy_Research_and_Trade_Journal.md) | Strategy lab trade journal and iteration notes. |
| [v6_kaggle_quant_RED_TEAM_QUARANTINE.md](papers/03-strategy-lab-and-red-team-audits/v6_kaggle_quant_RED_TEAM_QUARANTINE.md) | Permanent quarantine notice for `K1_GapAlign_15mDisplace` (345,600-trial winner's curse). |
| [v7_seline_reversal_RED_TEAM_QUARANTINE.md](papers/03-strategy-lab-and-red-team-audits/v7_seline_reversal_RED_TEAM_QUARANTINE.md) | Permanent quarantine notice for London reversal & post-hoc snooped rescues. |

### 02. ICT & Market Physics Audits (`papers/02-ict-and-market-physics-audits/`)
| Paper | Summary |
| :--- | :--- |
| [Market_Physics_Encyclopedia_Clean_2018_2026.md](papers/02-ict-and-market-physics-audits/Market_Physics_Encyclopedia_Clean_2018_2026.md) | **Canonical (Red-Team Clean):** 2,499 non-overlapping year × concept × TF cells across NQ & GC with direction-matched nulls and BH-FDR. |
| [ICT_Terminology_Audit.md](papers/02-ict-and-market-physics-audits/ICT_Terminology_Audit.md) | Audit of 83 mechanical ICT/PA definitions across 4.6M 1m bars and 73.5M event-stage rows (2020–2026). |
| [Definitions_and_Coverage.md](papers/02-ict-and-market-physics-audits/Definitions_and_Coverage.md) | Formal mechanical definitions and coverage rules for the 83 baseline patterns. |
| [Expanded_ICT_Price_Action_and_Profile_Audit.md](papers/02-ict-and-market-physics-audits/Expanded_ICT_Price_Action_and_Profile_Audit.md) | Expanded audit adding price-action and profile-based concepts. |
| [Expanded_Definitions.md](papers/02-ict-and-market-physics-audits/Expanded_Definitions.md) | Formal mechanical definitions for the expanded concept universe. |
| [Cross_Timeframe_Combination_Results.md](papers/02-ict-and-market-physics-audits/Cross_Timeframe_Combination_Results.md) | Retrospective walk-forward audit of 209 concepts, 232 trigger versions, and cross-timeframe pairs/triples. |
| [Independent_Audit.md](papers/02-ict-and-market-physics-audits/Independent_Audit.md) | Independent verification notes for the combination audit. |

<details>
<summary><strong>01. Foundations &amp; Methodology (8 papers) — Click to expand</strong></summary>

| Paper | Summary |
| :--- | :--- |
| [ICT_Edge_Research.md](papers/01-foundations-and-methodology/ICT_Edge_Research.md) | Four-timeframe breakout and sweep-and-reclaim screen on NQ & GC (2020–2024); 0 strategies passed holdout. |
| [ICT_Campaign_Results.md](papers/01-foundations-and-methodology/ICT_Campaign_Results.md) | Development screen of MSS, FVG, and retrace setups vs. random and range-breakout baselines on NQ & GC. |
| [ICT_Trading_Research_Runbook.md](papers/01-foundations-and-methodology/ICT_Trading_Research_Runbook.md) | Research harness design, validation protocol, and open-source backtesting tooling shortlist. |
| [START_HERE.md](papers/01-foundations-and-methodology/START_HERE.md) | Original campaign framing and Databento CME OHLCV-1m data conventions. |
| [funded-trader-reversal-strategy-checklist.md](papers/01-foundations-and-methodology/funded-trader-reversal-strategy-checklist.md) | Multi-timeframe liquidity-sweep reversal checklist (later red-team audited in `v7`). |
| [ICT_Price_Action_Year_by_Year.md](papers/01-foundations-and-methodology/ICT_Price_Action_Year_by_Year.md) | Higher-timeframe year-by-year breakdown of ICT price action setups. |
| [Opening_Range_Failure_Results.md](papers/01-foundations-and-methodology/Opening_Range_Failure_Results.md) | Empirical test of opening range failure setups. |
| [Two_to_One_Research_Results.md](papers/01-foundations-and-methodology/Two_to_One_Research_Results.md) | Fixed 2:1 reward-to-risk screening results. |

</details>

<details>
<summary><strong>05. Apex Evaluation Studies (7 core summaries + 82 continuous experiment reports) — Click to expand</strong></summary>

- **Core Summaries (7 papers):**
  - [Apex_100K_Monthly_Research.md](papers/05-apex-evaluation-studies/Apex_100K_Monthly_Research.md)
  - [Apex_100K_Verdict.md](papers/05-apex-evaluation-studies/Apex_100K_Verdict.md)
  - [Apex_60_Percent_Session_Research_v1.md](papers/05-apex-evaluation-studies/Apex_60_Percent_Session_Research_v1.md)
  - [Apex_60_Percent_Session_Research_v2.md](papers/05-apex-evaluation-studies/Apex_60_Percent_Session_Research_v2.md)
  - [Apex_60_Percent_Combined_Results.md](papers/05-apex-evaluation-studies/Apex_60_Percent_Combined_Results.md)
  - [Apex_3_to_15_Minute_Scalp.md](papers/05-apex-evaluation-studies/Apex_3_to_15_Minute_Scalp.md)
  - [Apex_Rolling_Research.md](papers/05-apex-evaluation-studies/Apex_Rolling_Research.md)
- **Continuous Experiment Archive (82 papers):** [`papers/05-apex-evaluation-studies/continuous-experiments/`](papers/05-apex-evaluation-studies/continuous-experiments/) — granular ablation studies covering cushion sizing, passive entries, progress exits, overnight inventory, loss clustering, volatility regimes, and trade reviews (start with [`RESEARCH_QUEUE.md`](papers/05-apex-evaluation-studies/continuous-experiments/RESEARCH_QUEUE.md)).

</details>

---

## Methodology & Audit Standards

Every flagship and remediated study (`v2`–`v11`) enforces these non-negotiable standards:

- **Causal Execution:** Signals evaluate strictly on closed bars (`t`); market entries fill at next-bar open (`t+1`). Limit targets require 1-tick penetration. Intrabar stop-vs-target collisions resolve **stop-first** (conservative).
- **Contract-Roll Protection:** Continuous futures series isolate quarterly roll boundaries (exact Databento `instrument_id`/`symbol_id` tracking in `v9`–`v11`) so roll price gaps never trigger phantom signals or PnL.
- **Session Anchoring:** CME Globex sessions anchor to `18:00 ET` with DST-aware `America/New_York` timestamps and NYSE holiday/half-day exclusions.
- **Friction & Slippage Stress:** Base testing applies realistic CME/Tradovate round-trip fees (`$3.10` NQ / `$1.04` MNQ) + 1-tick/side (`2t` RT) slippage, with mandatory stress tests at **2-tick/side (`4t` RT)** and **+1-minute entry delay**.
- **Multiple-Testing & Null Controls:** Benjamini-Hochberg FDR (`q <= 0.05`), 5,000× 5-day / 20-day / 60-day block bootstraps, direction-matched random-day drift null controls, ex-top-10-day concentration checks, and 36-point parameter plateau audits.
- **Chronological Splits (`v10`–`v11`):** `PRE` (`2018–2019`), `DEV` (`2020–2023`, parameter & weight fitting only), `VAL` (`2024`), and `HOLD` (`2025–2026`; combined OOS `2024–2026`).

---

## Setup & Usage Instructions (Humans)

### 1. Clone and Browse Locally
No Python runtime, API keys, or paid data subscriptions are required to read, search, or audit these papers.

```bash
git clone https://github.com/zackruce/trading-research-papers.git
cd trading-research-papers
```

**Recommended Reading Tracks:**
- **Executive Track (15 min):** `README.md` → [`MASTER_RED_TEAM_AUDIT_AND_FIXES.md`](papers/03-strategy-lab-and-red-team-audits/MASTER_RED_TEAM_AUDIT_AND_FIXES.md) → [`ALGOVIBES_2026_RESEARCH_REPORT.md`](papers/04-algovibes-2026-and-cross-market/ALGOVIBES_2026_RESEARCH_REPORT.md) → [`V11_CROSS_MARKET_DIVERSIFICATION_REPORT.md`](papers/04-algovibes-2026-and-cross-market/V11_CROSS_MARKET_DIVERSIFICATION_REPORT.md).
- **ICT / Price-Action Audit Track:** [`ICT_Terminology_Audit.md`](papers/02-ict-and-market-physics-audits/ICT_Terminology_Audit.md) → [`Market_Physics_Encyclopedia_Clean_2018_2026.md`](papers/02-ict-and-market-physics-audits/Market_Physics_Encyclopedia_Clean_2018_2026.md).
- **Prop-Firm Risk Track:** [`APEX_BRIDGE_AND_RUNNER_REPORT.md`](papers/04-algovibes-2026-and-cross-market/APEX_BRIDGE_AND_RUNNER_REPORT.md) → [`Apex_100K_Verdict.md`](papers/05-apex-evaluation-studies/Apex_100K_Verdict.md) → [`START_TODAY_PLAYBOOK.md`](papers/03-strategy-lab-and-red-team-audits/START_TODAY_PLAYBOOK.md).

### 2. Search Across All 115 Papers
Use `git grep` or `ripgrep` (`rg`) to query any metric, strategy ID, or audit finding:

```bash
# Find all Benjamini-Hochberg FDR results
git grep -n "BH-FDR" papers/

# Inspect specific strategies (e.g., S01_StGallen_NoiseBand or Daily_IBS)
git grep -n "S01_StGallen_NoiseBand" papers/
git grep -n "Daily_IBS" papers/

# Review all red-team quarantines
git grep -n "QUARANTINE" papers/
```

### 3. Clean-Room Reproduction Protocol
To independently reproduce any study in this archive:
1. Acquire CME Globex 1-minute OHLCV (`ohlcv-1m`) data (e.g., Databento `GLBX.MDP3`) for `NQ.FUT`, `ES.FUT`, `YM.FUT`, and `GC.FUT` (`2018-01-01` to `2026-10-30`), preserving `instrument_id`/`symbol_id` and real trade volume.
2. Implement `18:00 ET` session anchoring, flat-across-roll isolation, `t+1` open fills, stop-first intrabar resolution, 1-tick limit penetration, and the fee/slippage schedule specified in each report.
3. Freeze parameter and weight fitting strictly inside `DEV` (`2020–2023`); evaluate untouched on `VAL` (`2024`) and `HOLD` (`2025–2026`).
4. Verify trade counts, profit factor, 2-tick/4-tick Sharpe, MaxDD, and 20-day block bootstrap CIs against the published tables.

### 4. How to Cite
```bibtex
@misc{trading_research_papers_2026,
  author = {zackruce},
  title  = {Quantitative Futures Trading Research Papers (2018--2026): Empirical Audits of ICT, Market Physics, Algovibes 2026, Cross-Market Diversification, and Prop-Firm Evaluations},
  year   = {2026},
  url    = {https://github.com/zackruce/trading-research-papers},
  note   = {Sanitized research-papers-only archive covering CME NQ, ES, YM, and COMEX GC futures}
}
```

---

## Setup & Usage Instructions (AI Agents)

AI coding and research agents (Claude Code, Codex, Gemini, Cursor, or custom agent loops) should read **[`AGENTS.md`](AGENTS.md)** before answering questions, summarizing findings, or writing clean-room reproduction code.

| Agent Rule | Requirement |
| :--- | :--- |
| **Papers-Only Contract** | Do not search for local `.parquet` data or execution scripts—this repo is intentionally Markdown-only. |
| **Red-Team Compliance** | Never recommend quarantined strategies (`K1_GapAlign_15mDisplace`, Seline London Reversal, `E6` partials). |
| **Metric Qualification** | Always state instrument (`NQ` vs `MNQ`), slippage (`1t` vs `2t`/`4t`), split (`ALL` vs `OOS 2024–2026`), and Apex mode (`EOD` vs `Intraday`). |
| **Exact Citations** | Cite the exact `papers/...` file path for every quantitative claim; never blend incompatible runs. |

---

## Disclaimer & License

- **Educational & Research Purposes Only:** Nothing in this repository constitutes financial, investment, or trading advice. Historical and simulated performance does not guarantee future results. Futures trading involves substantial risk of loss.
- **License:** Released under the [MIT License](LICENSE).
