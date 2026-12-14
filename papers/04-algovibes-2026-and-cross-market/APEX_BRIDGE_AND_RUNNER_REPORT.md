# Apex Trader Funding Bridge & Causal Live/Paper Runner Report

**Portfolio:** 2026 `@Algovibes` 5-Engine NQ/MNQ Portfolio (`UPG_5Eng_InvVol_DEV` & `UPG_5Eng_EW`)  
**Engine Roster:**  
- **E1:** `S01_StGallen_NoiseBand` + `AlignOvernightBias` (weight `1.213`)  
- **E2:** `S02a_Joop_5m_Trail` + `NotAgainstOvernightBias` (weight `0.925`)  
- **E3:** `S05_Overnight_RedDayLong` (18:00–04:00 ET, weight `1.269`)  
- **E4:** `S11_Daily_ZScore5_MR` (adapted to exit 15:55 ET same-day for Apex 16:59 ET compliance; weight `0.577`)  
- **E5:** `S10a_WideYest_1001_1200` (10:01–12:00 ET, weight `1.016`)

**Execution & Data Integrity:**  
- Strictly causal next-bar-open fills, stop-first intrabar ordering, contract-roll isolation, real 1m Databento volume VWAP (`nq_2020_2026_1m.parquet` backfilled), 1-tick/side (`2t` RT) base and 2-tick/side (`4t` RT) stress slippage + Tradovate commissions (`$3.10` NQ / `$1.04` MNQ).
- Exact minute-by-minute open-equity envelope across concurrent engines (worst-case intrabar adverse-after-favorable ordering for Intraday trailing DD).

---

## 1. Apex Challenge Tier Rules Modeled

| Tier | Account Size | Profit Target | Trailing DD | EOD Daily Loss Limit (DLL) | Max Contracts (NQ / MNQ) | Source / Notes |
| --- | ---: | ---: | ---: | ---: | :---: | --- |
| **50K** | $50,000 | $3,000 | $2,500 | $1,000 | 10 / 100 | Standard Apex 50K Tradovate rules |
| **60K** | $60,000 | $3,600 | $2,500 | $1,200 | 6 / 60 | Parameterized $60K tier (`ict_research/runs/apex-60-*` refers to 60%-pass-rate studies on 100K) |
| **100K** | $100,000 | $6,000 | $3,000 | $1,500 | 8 / 80 | Matches `ict_research/apex_evaluation.py` verbatim |

> **Apex Overnight Compliance Note:** Unmodified E4 holds 09:30 ET to next-day 09:30 ET across Apex's 16:59 ET auto-liquidation cutoff. Adapting E4 to flatten at 15:55 ET same-day keeps full Apex compliance with minimal performance impact (`ContNet $220.1k / Sh 1.71` vs raw `$228.8k / Sh 1.73` at MNQ x3 on 100K EOD).

---

## 2. Fixed-Contract Sizing Results (2018–2026, 105 Monthly 30-Day Windows, 34 OOS 2024–2026 Windows)

### 2A. Best Low-Breach (<=20% Breach) Fixed MNQ Sizing (`1t/side = 2t RT`)

| Portfolio | Tier & Mode | Optimal Sizing (Lots E1–E5, Max Concurrent) | 30d Pass / Breach (All) | 30d Pass / Breach (OOS 24–26) | 3,000× 5d MC Pass / Breach | Continuous Max Trailing DD | 2t/side Stress Pass |
| --- | --- | --- | :---: | :---: | :---: | ---: | :---: |
| `UPG_5Eng_InvVol_DEV` | 50K EOD | MNQ x1 (`[1,1,1,1,1]`, maxC=4) | 8.6% / 7.6% | 14.7% / 17.6% | 6.8% / 5.9% | -$6,030 | 8.6% |
| `UPG_5Eng_InvVol_DEV` | 50K Intraday | MNQ x1 (`[1,1,1,1,1]`, maxC=4) | 8.6% / 8.6% | 17.6% / 17.6% | 6.8% / 9.0% | -$5,525 | 8.6% |
| `UPG_5Eng_InvVol_DEV` | 60K EOD | MNQ x2 (`[2,2,3,1,2]`, maxC=7) | 17.1% / 20.0% | 29.4% / 23.5% | 21.4% / 23.1% | -$10,823 | 17.1% |
| `UPG_5Eng_InvVol_DEV` | 100K EOD | MNQ x2 (`[2,2,3,1,2]`, maxC=7) | 6.7% / 14.3% | 11.8% / 26.5% | 6.0% / 17.5% | -$11,562 | 5.7% |
| `UPG_5Eng_EW` | 50K EOD | MNQ x1 (`[1,1,1,1,1]`, maxC=4) | 8.6% / 7.6% | 14.7% / 17.6% | 6.8% / 5.9% | -$6,030 | 8.6% |
| `UPG_5Eng_EW` | 100K EOD | MNQ x1 (`[1,1,1,1,1]`, maxC=4) | 1.0% / 4.8% | 2.9% / 11.8% | 0.8% / 2.8% | -$4,731 | 1.0% |

### 2B. Full-Size NQ (1× per engine) — Why NQ Fails Apex Challenges

| Portfolio | Tier & Mode | 30d Pass / Breach (All) | 30d Pass / Breach (OOS) | Continuous Max Trailing DD | EOD DLL Lockouts (9 yrs) |
| --- | --- | :---: | :---: | ---: | ---: |
| `UPG_5Eng_InvVol_DEV` / `EW` | 50K EOD | 39.0% / 58.1% | 44.1% / 55.9% | -$44,688 | 925 |
| `UPG_5Eng_InvVol_DEV` / `EW` | 50K Intraday | 10.5% / 88.6% | 11.8% / 88.2% | -$55,184 | 0 |
| `UPG_5Eng_InvVol_DEV` / `EW` | 100K EOD | 28.6% / 66.7% | 29.4% / 70.6% | -$34,378 | 693 |
| `UPG_5Eng_InvVol_DEV` / `EW` | 100K Intraday | 3.8% / 93.3% | 0.0% / 100.0% | -$55,184 | 0 |

**Takeaway:** Full-size NQ (1 contract per engine, up to 4 concurrent = $80/pt) is far too large for a $2.5k–$3.0k trailing drawdown, breaching 58%–100% of windows. **MNQ is mandatory** for Apex evaluations.

---

## 3. Causal ATR14-Targeted MNQ Sizing (Recommended) & Eventual Pass-Before-Breach

Because NQ rose ~3× from 2018 (~7,000) to 2026 (~21,000+), fixed MNQ lot counts under-size 2018–2021 and over-size 2024–2026. Using strictly causal prior-14-day RTH ATR sizing (`lots = max(1, round(weight * ATR_Budget / (ATR14 * $2)))`) stabilizes risk across regimes. Evaluating both single-month 30d windows and multi-month **eventual pass-before-breach** (up to 6 months):

| Portfolio | Tier & Mode | Optimal ATR Budget | Median Lots / Max Conc | 30d Pass / Breach | 6m Eventual Pass / Breach | Median Days to Pass | OOS 6m Pass | Continuous Sharpe |
| --- | --- | ---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `UPG_5Eng_InvVol_DEV` | **50K EOD** | **$500** | 1 / 15 | 10.5% / 10.5% | **62.0% / 38.0%** | 36d | 48.4% | 1.68 |
| `UPG_5Eng_InvVol_DEV` | **50K Intraday** | **$500** | 1 / 15 | 10.5% / 13.3% | **61.0% / 39.0%** | 35d | 48.4% | 1.92 |
| `UPG_5Eng_InvVol_DEV` | **60K EOD** | **$500** | 1 / 15 | 6.7% / 8.6% | **59.0% / 41.0%** | 39d | 54.8% | 1.82 |
| `UPG_5Eng_InvVol_DEV` | **100K EOD** | **$500** | 1 / 15 | 1.0% / 5.7% | **50.0% / 34.0%** | 64d | 54.8% | 1.89 |
| `UPG_5Eng_EW` | **50K EOD** | **$500** | 1 / 16 | 11.4% / 11.4% | **62.0% / 38.0%** | 36d | 48.4% | 1.59 |
| `UPG_5Eng_EW` | **60K EOD** | **$750** | 2 / 24 | 16.2% / 17.1% | **59.0% / 41.0%** | 26d | 61.3% | 1.86 |
| `UPG_5Eng_EW` | **100K EOD** | **$750** | 2 / 24 | 1.9% / 16.2% | **56.0% / 44.0%** | 44d | 61.3% | 1.78 |

**Recommended Apex Setup:** **50K EOD** (best Target-to-DD ratio: `1.20x` vs `2.00x` on 100K) with **MNQ** and causal **ATR14 budget = $500/engine** (`UPG_5Eng_InvVol_DEV`), achieving **62.0% eventual pass rate** (median 36 trading days) while keeping 30-day breach rate at 10.5%.

---

## 4. Causal Live/Paper Signal & Order-Execution Runner

- **Runner:** `runs/strategy_lab/v10_algovibes_2026/live_paper_runner.py`
- **Tests:** `runs/strategy_lab/v10_algovibes_2026/test_live_paper_runner.py` (8/8 unit & integration tests passing in `1.24s`)
- **Features:**
  - Bar-by-bar strictly causal engine for E1–E5 with real 1m volume VWAP (`used_real_vwap_bars > 0` verified against backfilled `nq_2020_2026_1m.parquet`).
  - Next-bar-open fills, stop-first intrabar checking (including gap-through-stop fills at bar open), causal trailing stop updates after bar close, and automatic contract-roll flattening.
  - `ApexRiskGovernor` enforcing tier-specific trailing DD (EOD & Intraday), EOD DLL flatten + session lockout, max concurrent contract caps, and 15:55 ET RTH flatten.
  - `PaperBrokerAdapter` (JSONL audit log + state checkpoint) and `DryRunWebhookAdapter` (Tradovate/webhook-ready JSON payloads with `"dry_run": true`, zero live transmission).

### Example Dry-Run Replay CLI
```bash
python runs/strategy_lab/v10_algovibes_2026/live_paper_runner.py \
  --mode dry-run --start 2025-05-01 --end 2026-10-30 \
  --portfolio invvol --instrument MNQ --tier 50K --account-mode EOD \
  --atr-budget 500 --slip 1 \
  --audit-log runs/strategy_lab/v10_algovibes_2026/paper_replay.jsonl \
  --state-out runs/strategy_lab/v10_algovibes_2026/paper_replay_state.json
```
- Verified May 2025–Oct 2026 dry-run replay (`553,813` 1m bars, `178,499` real-volume VWAP bars, `270` closed trades across all 5 engines): reached the 50K EOD `$3,000` profit target (`target_reached: true`, realized peak `+$7,876.66`, final `+$5,425.60`) in `2.13s`.

---

## Related Flagship Papers

- [Algovibes 2026 Research Report (v10)](ALGOVIBES_2026_RESEARCH_REPORT.md) — 108-video audit and 5-engine NQ/MNQ portfolio construction.
- [True 1m Volume VWAP vs. TWAP Validation Report](TRUE_1M_VOLUME_VWAP_VALIDATION_REPORT.md) — Exact 1-minute volume backfill audit verifying production VWAP parity.
- [Cross-Market Diversification Report (v11)](V11_CROSS_MARKET_DIVERSIFICATION_REPORT.md) — ES/YM/GC daily mean-reversion sleeves (including Apex-compatible RTH `ES M06_Daily_2Down_Rebound`).
- [Apex 100K Verdict](../05-apex-evaluation-studies/Apex_100K_Verdict.md) · [Start Today Playbook (LucidFlex 50K)](../03-strategy-lab-and-red-team-audits/START_TODAY_PLAYBOOK.md)
- [Repository Home](../../README.md)
