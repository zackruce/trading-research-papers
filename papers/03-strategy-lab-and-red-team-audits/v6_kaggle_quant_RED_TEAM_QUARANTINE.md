# RED-TEAM QUARANTINE NOTICE — `v6_kaggle_quant` (`K1_GapAlign_15mDisplace`)

**Status:** **REJECTED / DO NOT TRADE LIVE** (Per Independent Red-Team Forensic Audit #3 & #6)

## Why `K1_GapAlign_15mDisplace` Is Quarantined
1. **Verified Causal Simulator (No Bug to Blame):** Line-by-line algebra and causality audit of `sim_one_outcome` and `last_comp` confirmed zero lookahead and zero sign-flip errors, proving the out-of-sample decay is genuine **345,600-trial winner's curse**.
2. **Severe Out-of-Sample Collapse:**
   - 2020–2024 In-Sample/Val (1t slip): `+$171,943` (PF `1.54`)
   - 2018–2019 Sealed Lockbox (excl. 9 roll Mondays): `+$14,887` (PF `1.23`, `-57%` excess PF decay)
   - 2025–2026 Sealed Lockbox (1t slip): `+$14,200` (PF `1.08`; **2025 lost `-$22,881`, PF `0.76`**)
   - 2025–2026 Sealed Lockbox (**2t slip + 1m human delay**): **`+$4,665` (PF `1.02` — statistically dead noise)**
3. **Destructive Portfolio Risk-Stacking:** Both `E2` (`-$2,570`) and `K1` (`-$22,881`) lost money together in 2025. Stacking `E2 + K1` on a LucidFlex `$50K` account increases the 24-month bust rate **6.7x–8.6x** (survival drops from `97.4%` to `82.6%`, or `77.6%` under 2t+1m delay).
