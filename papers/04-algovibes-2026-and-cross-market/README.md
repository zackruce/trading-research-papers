# 04. Flagship 2026 `@Algovibes` & Cross-Market Studies (`v10`–`v11`)

The four flagship empirical papers covering the verified 5-engine `NQ`/`MNQ` portfolio, exact 1-minute volume VWAP validation, prop-firm Apex trailing-drawdown bridge, and 4-market `NQ + ES + YM + GC` diversification.

> **Navigation:** [Repository Home](../../README.md) · [← 03. Strategy Lab & Red-Team](../03-strategy-lab-and-red-team-audits/README.md) · [05. Apex Studies →](../05-apex-evaluation-studies/README.md)

## Headline Verified Results

- **NQ 5-Engine Portfolio (`UPG_5Eng_InvVol_DEV`):** Verified `+$1,007,460` (`1t` Sh `2.17`), `+$965,872` (`2t` Sh `2.09`, OOS Sh `2.31`), and `+$882,696` (`4t` Sh `1.91`, OOS Sh `2.19`) on exact 1-minute trade volume VWAP across **9/9 positive years**.
- **4-Market Diversification (`P4_4Mkt_Risk50_15_15_20_DEV`):** Adding low-correlation (`+0.003` to `+0.056`) daily mean-reversion sleeves on `ES`, `YM`, and `GC` (`36/36` parameter plateau) lifts `2t` ALL Sharpe from **`2.06 → 2.45`**, OOS (`2024–2026`) Sharpe from **`2.28 → 2.80`**, Calmar from **`2.69 → 3.80`**, and cuts MaxDD **`-20.7%`**.
- **Apex Prop-Firm Survival:** Full-size `NQ` breaches **58%–100%** of Apex windows; **`MNQ` + causal ATR14 sizing** (`$500/engine` on 50K EOD) reaches **62.0%** eventual pass rate (median 36 trading days).

## Papers in This Section (4)

| Paper | Focus & Key Outcome |
| :--- | :--- |
| [ALGOVIBES_2026_RESEARCH_REPORT.md](ALGOVIBES_2026_RESEARCH_REPORT.md) | **Flagship (`v10`):** 4-iteration empirical audit of 108/108 verified 2026 `@Algovibes` videos (20 strategies × 4 markets, 115,761 trades), stress tests, overnight-bias upgrades, and 5-engine `NQ`/`MNQ` portfolio. |
| [TRUE_1M_VOLUME_VWAP_VALIDATION_REPORT.md](TRUE_1M_VOLUME_VWAP_VALIDATION_REPORT.md) | **Flagship (`v10` Volume Audit):** Atomic 1m Databento volume backfill (`NQ` 2.31M rows, `GC` 2.32M rows, 0 nulls) and side-by-side true VWAP vs. TWAP validation confirming `S01`/`E1` lift and `A6_VWAP_Flip_1m` cost collapse. |
| [APEX_BRIDGE_AND_RUNNER_REPORT.md](APEX_BRIDGE_AND_RUNNER_REPORT.md) | **Flagship (`v10` Bridge):** Exact minute-by-minute Apex 50K/60K/100K (EOD & Intraday) bridge, `NQ` vs. `MNQ` breach analysis, causal ATR14 sizing, and causal live/paper runner verification. |
| [V11_CROSS_MARKET_DIVERSIFICATION_REPORT.md](V11_CROSS_MARKET_DIVERSIFICATION_REPORT.md) | **Flagship (`v11`):** 117 non-breakout runs across `ES`, `YM`, and `GC` (116,394 trades), 0/51 intraday ICT/VWAP failure proof, daily IBS/RSI2/2-Down survivors, and 4-market portfolio lifting OOS Sharpe to `2.80`. |
