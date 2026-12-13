# Apex $100K 60% pass-rate research

**None of the latest models earned a 60% pass rate or demonstrated repeatable net profitability.**

Model fitting used 2020?21 and recipe selection used 2022?24. The monthly-update model could refresh coefficients from completed observations before each month, while its recipe, risk, threshold and lookback stayed fixed. The archival 2025 and 2026 prices appeared in prior research. These are earlier-only retrospective comparisons.

The research gate required at least 60% passes, no more than 20% drawdown failures, zero unresolved windows and a daily profit factor of at least 1.10 in each recent year at both two and four ticks of slippage. Each simulated Tradovate evaluation had 30 calendar days to net $6,000 and preserve its $3,000 trailing drawdown.

| Strategy | Account | Year | Passes, 2 and 4 ticks | Drawdown fails at 2 / 4 ticks | Net at 2 ticks | Net at 4 ticks | Max closed drawdown at 4 ticks |
|---|---|---:|---:|---:|---:|---:|---:|
| Fixed session model | EOD | 2025 | 0/12 | 2 / 2 | $-7,361 | $-8,688 | $13,319 |
| Fixed session model | EOD | 2026 | 0/10 | 2 / 2 | $-1,666 | $-2,454 | $6,837 |
| Fixed session model | Intraday | 2025 | 0/12 | 2 / 3 | $-7,361 | $-8,688 | $13,319 |
| Fixed session model | Intraday | 2026 | 0/10 | 3 / 3 | $-1,666 | $-2,454 | $6,837 |
| Monthly retraining | EOD | 2025 | 0/12 | 2 / 2 | $-5,753 | $-7,193 | $14,587 |
| Monthly retraining | EOD | 2026 | 0/10 | 1 / 1 | $467 | $-136 | $3,924 |
| Monthly retraining | Intraday | 2025 | 0/12 | 2 / 2 | $-5,118 | $-6,228 | $12,350 |
| Monthly retraining | Intraday | 2026 | 0/10 | 1 / 1 | $-1,063 | $-1,440 | $4,184 |

Trading net and closed drawdown are calculated on the continuous strategy. Monthly pass and breach counts reset from a fresh balance each time. A first-of-month 30-day attempt can overlap the next start near February, so the evidence also includes nonoverlapping and weekly starts.

## Independent verification

- Removing all peer-market quotes at or after the decision left the corrected inputs identical. Changing own OHLC and volume after the decision also left the inputs identical. Entries were one full minute later.
- Changing all realized returns from the start of a month onward left that month?s forecast unchanged. All 66 saved training witnesses ended before their respective prediction month.
- All 24 fixed-model and 8 monthly-update summary groups reconciled with the individual evaluation rows. The fixed-vs-control audit reconciled 1,820 daily returns. Its adjusted lower bounds were negative for both the fixed strategy and its improvement over the control. The monthly model?s net at four ticks was negative in both years.

## Coverage and known limitations

The fixed books tested 7,392 variants and 1,672 early-selection combinations. The rolling model evaluated 147 early-selection books. The locked finalists covered disjoint overnight, morning and afternoon windows with at most one position at a time. Historical trade paths use NQ and GC minute price data, with full-size bars standing in for the matching micros where applicable. The simulations assumed a conservative maximum adverse ordering within each minute and tested two fill-cost levels.

The corrected fixed run used 72,000 block-resampled evaluation paths. The paired-profit audit also resampled daily returns. These draws change the order of existing history. A 60% observed rate in the current archive would still need independent nonoverlapping evidence after the recipe lock. Neither candidate got that far.

The individual reports and monthly attempt ledgers are included in the evidence bundle.

- [Apex EOD rules](https://apextraderfunding.com/help-center/eod-trailing-drawdown-accounts/eod-evaluations/)
- [Apex Intraday rules](https://apextraderfunding.com/help-center/evaluation-accounts/ea/intraday-trailing-drawdown-evaluations/)

## Short-horizon scalp

A separate replay tested 2,304 3-, 8- and 15-minute variants of high-volume impulse continuation and reversal. Training produced 17 eligible legs. The 45 portfolios were tested for selection in 2022?24. The frozen selection passed zero of 12 2025 attempts and zero of 10 2026 attempts on either Apex model at either cost. Every window expired below target.

| Year | Net at two ticks | Net at four ticks |
| --- | ---: | ---: |
| 2025 | $-3,077 | $-5,919 |
| 2026 | $-4,808 | $-6,206 |

## Independent 2018?19 archive

The locked strategies failed all 31 dated windows at both costs. Actual MNQ EOD went 0/7, with two drawdown breaches and five expirations at each cost. Full-size GC Intraday went 0/24, with six drawdown breaches and 18 expirations at each cost. Neither used micro price proxies in this challenge. The year-by-year split is in the archive report. The old dates are an independent historical challenge and do not establish current-market performance.

The latest local research tape ends October 30, 2026. The next checkpoint is December 2 at 10:00 a.m. IST to verify availability and obtain any required quote for the first complete unused November window. More than one new month is needed for evidence about a repeatable 60% pass rate.
