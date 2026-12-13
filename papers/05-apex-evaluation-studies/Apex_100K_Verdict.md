# Apex $100K monthly evaluation verdict

**The replays included passing attempts. No tested selection was consistent enough to qualify.**

The research gate required at least 50% passes at two ticks per market fill, 40% at four ticks, at most 20% drawdown failures and no unresolved windows. It applied separately to 2025 and January?October 2026. For each published branch, only 2022?24 informed candidate and risk selection. The underlying archive had been explored previously.

| Replay | Apex account | 2025 passes and breaches | 2026 passes and breaches |
|---|---|---:|---:|
| Single trade, fixed risk | EOD | 1/12 pass, 7 breach | 0/10 pass, 7 breach |
| Single trade, fixed risk | Intraday | 0/12 pass, 11 breach | 1/10 pass, 8 breach |
| Morning + afternoon | EOD | 0/12 pass, 7 breach | 0/10 pass, 8 breach |
| Morning + afternoon | Intraday | 0/12 pass, 11 breach | 0/10 pass, 9 breach |
| Size reduced as trailing cushion shrank | EOD | 0/12 pass, 0 breach | 0/10 pass, 0 breach |
| Size reduced as trailing cushion shrank | Intraday | 1/12 pass, 0 breach | 0/10 pass, 0 breach |

The table applies at both modeled slippage levels. Expiration accounts for all other attempts. The comparison CSV includes the cost-specific rows. The $100,000 balance is an account label, while the available drawdown starts at $3,000. Dollar size is capped before entering each trade.

## What improved and what failed

- The fixed-risk EOD choice used a 5-minute NQ afternoon breakout aligned with the 1-hour and 4-hour direction and a 90-minute relative-volume breakout filter. It used a 3R target, a 90-minute cutoff, one-minute delay and up to $1,050 of planned risk. Its one pass came with 14 drawdown failures across the 22 first-of-month attempts.
- Separating morning and afternoon trades increased the number of opportunities. The highest-ranked pair from 2022?24 used MNQ proxies for a morning 15-minute market structure shift and an afternoon 5-minute aligned breakout with compression. With $600 maximum planned risk for each leg it passed no first-of-month attempt on either account.
- Reducing size as the trailing cushion shrank prevented breaches for both selected rules at either cost. The EOD model used the NQ relative-volume-filtered breakout with an $800 ceiling. The Intraday model used the MNQ proxy for the afternoon breakout plus compression with a $1,000 ceiling. Both limited planned risk to 30% of current cushion and used four-tick assumptions to size in both fill scenarios. Only one Intraday window hit $6,000. The other windows expired.
- A separate, explicitly hindsight-only inventory checked every available fixed-risk configuration on both years. It can answer whether reselection could have rescued this search. Even allowing that advantage, none of the 543,744 combinations of rules, sizing and account types met the research gate. Among versions with acceptable drawdown and no unresolved windows, the strongest EOD minimum pass rate across the two years was 16.7%, and the strongest Intraday minimum was 8.3%. Those rows are only leads for a genuinely unseen challenge.

## Audit and coverage

The independent reviewer matched the account replay to a separate scalar ledger on 2,000 synthetic paths and independently tallied the selected fixed-risk results. The core project unit tests and Apex fixtures cover a trailing-limit touch, an EOD daily pause, an unresolved quote gap and the difference between the two account modes. The complete first study checked 1,924 outcomes including staggered and nonoverlapping starts. Each follow-up verified 528 more. The first two branches each resampled 72,000 full evaluation paths, for 144,000 in total. These bootstrap results are conditional on archive paths.

The available archive stops on October 30, 2026. Intraday sequencing inside one-minute bars is bounded conservatively. Micros reference full-size prices in these tests. No prop account was bought or traded.

- [Full rules, exact recipes, yearly outcomes and 72,000 first-study resamples](Apex_100K_Monthly_Research.md)
- [Apex three-branch CSV](Apex_Three_Branch_Comparison.csv)
- [Lock for a genuinely unseen challenge](Apex_Next_Challenge_Lock.json)
- [Apex EOD rules](https://apextraderfunding.com/help-center/eod-trailing-drawdown-accounts/eod-evaluations/)
- [Apex Intraday rules](https://apextraderfunding.com/help-center/evaluation-accounts/ea/intraday-trailing-drawdown-evaluations/)
- [Apex Tradovate commissions](https://apextraderfunding.com/help-center/tradovate/tradovate-commission-instruments/)
