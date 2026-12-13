# Early versus late overnight realized variance

Compare 01:00-03:00 and 04:00-06:00 ET using squared simple returns between completed minute closes inside each window. Require consecutive minutes on one dated contract from 01:00 through the signal and entry. The primary arm requires late variance of at least 1.5 times early variance. The comparison requires late variance of at most two-thirds early variance. Exclude zero variance in either window.

Follow or fade the completed 20- or 40-minute own-market open-to-close move at 10:00 or 11:30 ET. The 40-minute window ending at 10:00 starts at 09:20. Use a full minute before entry. Match by market, clock, width, cash move direction and magnitude bucket, total overnight variance bucket and the overnight move sign from the 01:00 open to the 05:59 close.

0 of 128 primary rules passed development. 0 portfolios were scored and 0 account books were frozen. The checks reconciled 2,560 development metrics.

0 of 16 control strata met the support and matching rules, with 0 executable observations per arm.

The 2018-19 and 2022-24 journal records 139,664 executable paths, including skipped entries at the same stops, targets and holding periods. The reference rows retain each window variance, their sum, overnight net ticks, missing grids and rolls. Join the journal by year, day, market, clock and width. Review rows group wins, losses, flats, ambiguity, exit reasons and net after costs. Exit codes 1 through 6 are stop, gap through stop, target, time limit, missing minute and incomplete path or contract change. Trade fills use full-size NQ or GC.

Retrospective fills with journal context 0.

Retrospective milestone none.

The frozen selection was empty. This branch produced no 2025 or 2026 account attempts or trade win rates.
