# RED-TEAM QUARANTINE NOTICE — `v7_seline_reversal`

**Status:** **RAW LONDON FAILURE CONFIRMED / POST-HOC RESCUES REJECTED (DO NOT TRADE)**

## Forensic Review of `test_seline_reversal.py` & `test_seline_strict.py`
1. **Raw London Reversal Failure (`-$45,029` NQ PF `0.84`; `-$52,437` GC PF `0.79`):** Mechanically backtested using strictly causal `last_completed_idx_v2(tf4h, i, md)` and `last_completed_idx_v2(tf15, i, md)` with next-bar execution in `simulate_managed_trade`. Aligns with `v8` Market Physics showing blind counter-trend fading loses across 2018–2026.
2. **Post-Hoc Rescues Quarantined:** The "Inverted London" and "GC NY Open (`PF 1.16`)" variants in `test_seline_strict.py` were discovered after inspecting all 9 years of data (2018–2026) and represent classic post-hoc data snooping on an exhausted dataset. Do not trade them live.
3. **Code Caveat Noted:** `asia_h` / `asia_l` are computed cleanly for `18:00–02:00 ET` and only queried inside `win_start >= 120` (02:00 ET onward), so there is no Asia-range lookahead. However, `NQ.v.0` / `GC.v.0` 2018–2019 roll-day jumps were not filtered, and `50% @ 1R` partials cannot be executed on 1 single mini contract.
