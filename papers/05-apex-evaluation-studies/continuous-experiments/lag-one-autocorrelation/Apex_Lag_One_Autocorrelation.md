# Lag-one autocorrelation of completed intraday returns

Compare fixed-clock NQ and GC continuation and fade trades after positive or negative Pearson correlation between adjacent log minute returns over 20 or 40 returns. Signal closes end before 09:50, 11:15 and 14:00 ET. Entries allow one full minute after the final close. Both arms use the sign of the window's net return and the same brackets, risk and costs. The control filters on net-return magnitude with matched executable counts using 2022–24. A fixed date hash breaks exact magnitude ties.

0 primary rules passed the development leg gate. 0 portfolios were scored and 0 account books were frozen. The checks reconciled 3,840 development leg and control metrics.

Control strata matched 48 of 48 counts, with 8,284 executable observations per arm. A session can contribute to multiple windows, clocks or control strata.

Retrospective milestone none.

The frozen selection was empty. This branch left both evaluation years unopened.
