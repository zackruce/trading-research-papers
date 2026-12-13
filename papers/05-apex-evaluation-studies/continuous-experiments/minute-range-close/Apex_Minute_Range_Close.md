# Close location within completed minute ranges

Compare fixed-clock NQ and GC continuation and fade trades when range-weighted minute close location agrees or disagrees with the sign of the 20- or 40-minute close-to-close net return. The range-location measure sums each close's distances from its minute low and high with opposite signs and divides by total minute range. Entries allow a full minute after the last signal close before the same-contract open. Both arms use the net-return side, the same brackets, risk and costs. The control matches executable counts by net-return magnitude using 2022?24. A fixed date hash breaks exact ties.

0 primary rules passed the development leg gate. 0 portfolios were scored and 0 account books were frozen. The checks reconciled 3,840 development leg and control metrics.

Control strata matched 48 of 48 counts, with 8,199 executable observations per arm. A session can contribute to multiple windows, clocks or control strata.

Retrospective milestone none.

The frozen selection was empty. This branch left both evaluation years unopened.
