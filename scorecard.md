# TSM 5-day call: live scorecard

**Latest call** (close of 2026-12-04, TSM $358.41, result due about 2026-12-11):

- Logistic regression: **UP** (54% chance of UP)
- Gradient boosting: **UP** (64% chance of UP)

## Accuracy so far

| Strategy | Hits / scored | Accuracy | 95% range |
|---|---|---|---|
| Always up | 15 / 38 | 39% | 14% to 72% |
| Logistic regression | 13 / 38 | 34% | 12% to 68% |
| Gradient boosting | 19 / 38 | 50% | 21% to 79% |

The 95% range shows how much of the accuracy could be luck. Daily calls overlap (each covers 5 trading days), so the range treats N calls as about N/5 separate weeks.

## Last 10 calls

| Close of | Logistic | Boosting | Actual 5-day move |
|---|---|---|---|
| 2026-12-04 | UP (54%) | UP (64%) | pending |
| 2026-12-03 | DOWN (39%) | UP (61%) | pending |
| 2026-12-01 | DOWN (36%) | UP (62%) | pending |
| 2026-11-30 | DOWN (29%) | UP (57%) | pending |
| 2026-11-27 | DOWN (31%) | UP (67%) | UP (+1.4%) |
| 2026-11-25 | DOWN (40%) | UP (68%) | UP (+9.8%) |
| 2026-11-24 | DOWN (42%) | UP (73%) | UP (+6.1%) |
| 2026-11-23 | DOWN (31%) | UP (51%) | UP (+4.0%) |
| 2026-11-20 | UP (69%) | UP (93%) | UP (+14.6%) |
| 2026-11-19 | UP (61%) | UP (73%) | UP (+0.4%) |

![Running accuracy](scorecard.png)
