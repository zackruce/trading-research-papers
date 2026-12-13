# Minute volume and absolute price movement

Compare reported volume with the absolute open-to-close body in ticks across completed 20- or 40-minute windows ending at 10:15, 11:45 or 14:15 ET. The primary arm requires Pearson correlation of at least 0.30. The comparison requires absolute correlation of at most 0.10.

Follow or fade the nonzero window open-to-close move one full minute after the reference. Match market, clock, width, direction, power-of-two endpoint-move bucket and relative volume. Relative volume compares the current total with the median of the latest 20 valid windows in the prior 30 scheduled sessions. Its three buckets are below 0.80, from 0.80 to 1.25 inclusive, and above 1.25.

0 of 192 primary rules passed development. 0 portfolios were scored and 0 account books were frozen. The checks reconciled 3,840 development metrics.

8 of 24 control strata met the support and matching rules, with 340 executable observations per arm.

The 2018-19 and 2022-24 journal records 218,864 executable paths, including skips at the same full-size brackets and costs. It retains the correlation, absolute body sum, current volume, prior median and relative volume. Exit codes 1 through 6 are stop, gap through stop, target, time limit, missing minute and incomplete path or contract change.

Retrospective fills with journal context 0.

Retrospective milestone none.

The frozen selection was empty. This branch produced no 2025 or 2026 account attempts or trade win rates.
