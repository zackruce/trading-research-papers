# AGENTS.md — AI Agent Operating Guide

This file provides structured instructions for AI agents (coding agents, research assistants, RAG pipelines, and autonomous evaluation loops) working with this repository.

---

## 1. Repository Contract & Scope

- **Papers-Only Archive:** This repository contains **116 sanitized Markdown research papers** under `papers/`. It intentionally excludes raw market data (`.parquet`, `.csv`, `.dbn`, `.zip`), API keys, broker configs, and proprietary execution scripts.
- **No Local Data Required:** You can answer research questions, audit claims, compare strategies, extract specifications, and design clean-room implementations directly from the Markdown files without needing Databento access or local backtest artifacts.
- **Do Not Hallucinate Missing Files:** Some papers reference internal artifact paths from the original research workspace (e.g., `runs/strategy_lab/...`, `*.parquet`, `*.py`). Those files are intentionally omitted from this public papers-only repo—do not claim they exist in this checkout.

---

## 2. Canonical Reading Order & Routing Map

Route user queries to the authoritative paper(s) first instead of scanning all 116 files blindly:

| User Question / Topic | Start With These Files |
| :--- | :--- |
| Overall findings, portfolio performance, or best strategies | `README.md`, `papers/04-algovibes-2026-and-cross-market/ALGOVIBES_2026_RESEARCH_REPORT.md`, `papers/04-algovibes-2026-and-cross-market/V11_CROSS_MARKET_DIVERSIFICATION_REPORT.md` |
| True 1-minute volume VWAP vs. TWAP proxy validation (`NQ`, `GC`) | `papers/04-algovibes-2026-and-cross-market/TRUE_1M_VOLUME_VWAP_VALIDATION_REPORT.md`, `papers/04-algovibes-2026-and-cross-market/ALGOVIBES_2026_RESEARCH_REPORT.md` |
| Red-team bugs, invalidated claims, or quarantined strategies | `papers/03-strategy-lab-and-red-team-audits/MASTER_RED_TEAM_AUDIT_AND_FIXES.md`, `v6_kaggle_quant_RED_TEAM_QUARANTINE.md`, `v7_seline_reversal_RED_TEAM_QUARANTINE.md` |
| Does ICT / Smart Money Concepts / price action work mechanically? | `papers/02-ict-and-market-physics-audits/ICT_Terminology_Audit.md`, `papers/02-ict-and-market-physics-audits/Market_Physics_Encyclopedia_Clean_2018_2026.md` |
| Cross-market diversification (`ES`, `YM`, `GC` paired with `NQ`) | `papers/04-algovibes-2026-and-cross-market/V11_CROSS_MARKET_DIVERSIFICATION_REPORT.md`, `papers/03-strategy-lab-and-red-team-audits/V9_UNTOUCHED_ES_YM_REPORT.md` |
| Apex Trader Funding (50K/60K/100K, EOD vs. Intraday, MNQ sizing) | `papers/04-algovibes-2026-and-cross-market/APEX_BRIDGE_AND_RUNNER_REPORT.md`, `papers/05-apex-evaluation-studies/Apex_100K_Verdict.md`, `papers/05-apex-evaluation-studies/Apex_60_Percent_Combined_Results.md` |
| Small-account `$1,000` LucidFlex `$50K` Monte Carlo & zero-payout risk | `papers/03-strategy-lab-and-red-team-audits/START_TODAY_PLAYBOOK.md`, `papers/03-strategy-lab-and-red-team-audits/Research_Paper_Trade_Journal_v3.md` |
| Granular Apex exit/entry/regime ablations | `papers/05-apex-evaluation-studies/continuous-experiments/` (start with `RESEARCH_QUEUE.md`) |

---

## 3. Mandatory Ground-Truth & Red-Team Rules

When synthesizing or quoting results from this repository, enforce these rules strictly:

1. **Quarantined Strategies Must Never Be Recommended:**
   - `K1_GapAlign_15mDisplace` (`v6_kaggle_quant`) is **permanently rejected** due to 345,600-trial winner's curse and 2025 failure.
   - Seline London Reversal and its post-hoc "Inverted London" / "GC NY Open" rescues (`v7_seline_reversal`) are **permanently quarantined** as snooped on burned 9-year data.
   - `E6` (50% partial exit at `+1.0R`) is **shelved** because partial exits are physically impossible on 1 single NQ contract and underperformed `E2` even on even integer MNQ lots.

2. **Always Qualify Metrics With Exact Execution Context:**
   - Specify **instrument & contract size** (`NQ` vs. `MNQ`, `ES` vs. `MES`, `YM` vs. `MYM`, `GC` vs. `MGC`).
   - Specify **slippage & delay tier** (`1t/side = 2t RT` base vs. `2t/side = 4t RT` stress vs. `+1m` human entry delay).
   - Specify **data split** (`PRE 2018–2019`, `DEV 2020–2023`, `VAL 2024`, `HOLD 2025–2026`, combined `OOS 2024–2026`, or `ALL 2018–2026`).
   - Specify **Apex account mode** (`EOD` vs. `Intraday` trailing drawdown) and **evaluation horizon** (30-day single-month vs. 6-month eventual pass-before-breach).

3. **Distinguish Empirical Edge From Execution Fragility:**
   - Example: `S03b_5mORB_10pctADR` passed the initial 2-tick screen on NQ but lost **84.5% of PnL** under a `+1m` entry delay (`15.5%` retained)—never present it as delay-robust.
   - Example: Full-size `NQ` on Apex breaches **58%–100%** of windows—always state that `MNQ` + causal ATR14 sizing is mandatory for Apex accounts.

4. **Cite Exact Files & Sections:**
   - Every quantitative claim in an agent response should cite the exact relative path in `papers/...` where the number was verified. Never blend numbers across incompatible runs (`v2` 7-year vs. `v3` 9-year vs. `v10`/`v11` 9-year).

---

## 4. Fast Agent Verification Commands

Use these read-only commands to ground answers quickly:

```bash
# List all 34 core papers (excluding the 82 continuous experiment reports)
find papers -maxdepth 2 -name "*.md" | sort

# Search for a specific engine, metric, or rule across all 116 papers
git grep -n "UPG_5Eng_InvVol_DEV" papers/
git grep -n "M03a_Daily_IBS_LongOnly" papers/
git grep -n "PA_SessionMom_Cont" papers/

# Verify no secrets or local Windows paths exist in the repo
git grep -nE "([A-Za-z]:\\\\|api[_-]?key|secret[_-]?key|db-[A-Za-z0-9]{10,}|BEGIN PRIVATE KEY)" papers/
```

---

## 5. Clean-Room Reproduction Blueprint (For Coding Agents)

If a user asks you to build a backtester or live/paper runner based on these papers, enforce the following invariants extracted from `v9`–`v11`:

1. **Data Layer:**
   - 1-minute CME/COMEX OHLCV bars (`America/New_York` timezone), anchored to CME `18:00 ET` session boundaries.
   - Track exact `instrument_id`/`symbol_id` per bar; mask/flatten across quarterly contract rolls so roll price jumps never generate signals or PnL.
   - Use real 1-minute trade volume for any VWAP or volume-weighted calculations (do not substitute TWAP/price-histogram proxies without labeling them as `MP`).

2. **Execution Engine:**
   - Strictly causal signals evaluated on bar `t` close; market entries execute at bar `t+1` open.
   - Stop-loss vs. take-profit intrabar ambiguity resolves **stop-first**.
   - Limit targets require at least **1 tick of price penetration** beyond the limit price.
   - Enforce realistic commissions (e.g., Tradovate `$3.10` NQ / `$1.04` MNQ round-trip) and test both `1t/side` and `2t/side` slippage plus `+1m` entry delay.

3. **Statistical Validation Gate (Before Promoting Any New Strategy):**
   - Chronological holdout: fit parameters and inverse-volatility weights **only on `DEV` (`2020–2023`)**; evaluate untouched on `VAL` (`2024`) and `HOLD` (`2025–2026`).
   - Run Benjamini-Hochberg FDR across the full family of tested hypotheses.
   - Run 5,000× 20-day block bootstrap for Sharpe 95% CIs and 500× random-day drift null controls.
   - Run a 36-point parameter plateau neighborhood check and ex-top-10-day PnL concentration check.
   - For prop-firm bridges, simulate minute-by-minute open-equity trailing drawdown envelopes (including intrabar adverse-after-favorable ordering for Intraday trailing DD) and enforce `16:59 ET` flat-by-close compliance (flatten by `15:55 ET`).
