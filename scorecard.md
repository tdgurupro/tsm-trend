# TSM 5-day call: live scorecard

**Latest call** (close of 2026-12-01, TSM $378.32, result due about 2026-12-08):

- Logistic regression: **DOWN** (36% chance of UP)
- Gradient boosting: **UP** (62% chance of UP)

## Accuracy so far

| Strategy | Hits / scored | Accuracy | 95% range |
|---|---|---|---|
| Always up | 12 / 35 | 34% | 11% to 69% |
| Logistic regression | 13 / 35 | 37% | 13% to 71% |
| Gradient boosting | 16 / 35 | 46% | 18% to 77% |

The 95% range shows how much of the accuracy could be luck. Daily calls overlap (each covers 5 trading days), so the range treats N calls as about N/5 separate weeks.

## Last 10 calls

| Close of | Logistic | Boosting | Actual 5-day move |
|---|---|---|---|
| 2026-12-01 | DOWN (36%) | UP (62%) | pending |
| 2026-11-30 | DOWN (29%) | UP (57%) | pending |
| 2026-11-27 | DOWN (31%) | UP (67%) | pending |
| 2026-11-25 | DOWN (40%) | UP (68%) | pending |
| 2026-11-24 | DOWN (42%) | UP (73%) | pending |
| 2026-11-23 | DOWN (31%) | UP (51%) | UP (+4.0%) |
| 2026-11-20 | UP (69%) | UP (93%) | UP (+14.6%) |
| 2026-11-19 | UP (61%) | UP (73%) | UP (+0.4%) |
| 2026-11-18 | UP (53%) | UP (71%) | DOWN (-5.6%) |
| 2026-11-17 | UP (59%) | UP (74%) | DOWN (-2.9%) |

![Running accuracy](scorecard.png)
