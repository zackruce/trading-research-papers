# Cash-opening gap midpoint crossings

Anchor to the midpoint between the prior completed 15:59 ET cash close and today's 09:30 ET open on the same dated contract. Require at least 40 NQ or 20 GC ticks of gap and complete one-minute observations through 10:40 or 11:10 ET. The first scheduled session in each year is warmup. A missing prior scheduled cash grid is never replaced with an older close.

Start on the opening side. An exact midpoint close leaves the last side unchanged. A final close at the midpoint is excluded. The primary arm has exactly one crossing and no recross through the decision. Its control has at least two crossings. Both follow or fade the final side with one full minute before entry.

Match within market, decision clock, final side, gap sign and separate power-of-two buckets for opening-gap magnitude and final midpoint distance. The account recipes use a 20-minute deadline so positions do not overlap across the two decisions.

0 of 32 primary rules passed development. 0 portfolios were scored and 0 account books were frozen. The checks reconciled 640 development metrics.

0 of 8 control strata met the support and matching rules, with 0 executable observations per arm.

The 2018-19 and 2022-24 journal records 58,880 executable paths, including skipped entries at the same stops, targets and holding periods. The reference rows retain the prior close, cash open, midpoint, side changes, missing grids and rolls. Join the journal by year, day, market, clock and width. Review rows group wins, losses, flats, ambiguity, exit reasons and net after costs. Exit codes 1 through 6 are stop, gap through stop, target, time limit, missing minute and incomplete path or contract change. Trade fills use full-size NQ or GC.

Retrospective fills with journal context 0.

Retrospective milestone none.

The frozen selection was empty. This branch produced no 2025 or 2026 account attempts or trade win rates.
