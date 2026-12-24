# TSM 5-day call: live scorecard

**Latest call** (close of 2026-12-23, TSM $349.85, result due about 2026-12-30):

- Logistic regression: **DOWN** (46% chance of UP)
- Gradient boosting: **UP** (61% chance of UP)

## Accuracy so far

| Strategy | Hits / scored | Accuracy | 95% range |
|---|---|---|---|
| Always up | 19 / 49 | 39% | 16% to 68% |
| Logistic regression | 19 / 49 | 39% | 16% to 68% |
| Gradient boosting | 22 / 49 | 45% | 20% to 73% |

The 95% range shows how much of the accuracy could be luck. Daily calls overlap (each covers 5 trading days), so the range treats N calls as about N/5 separate weeks.

## Last 10 calls

| Close of | Logistic | Boosting | Actual 5-day move |
|---|---|---|---|
| 2026-12-23 | DOWN (46%) | UP (61%) | pending |
| 2026-12-21 | DOWN (45%) | UP (51%) | pending |
| 2026-12-17 | DOWN (38%) | DOWN (46%) | pending |
| 2026-12-16 | DOWN (44%) | DOWN (48%) | UP (+4.9%) |
| 2026-12-14 | DOWN (49%) | UP (66%) | UP (+10.8%) |
| 2026-12-11 | DOWN (45%) | UP (65%) | UP (+7.3%) |
| 2026-12-10 | UP (54%) | UP (80%) | UP (+10.1%) |
| 2026-12-09 | DOWN (45%) | UP (53%) | DOWN (-2.0%) |
| 2026-12-08 | DOWN (49%) | UP (66%) | DOWN (-5.7%) |
| 2026-12-07 | UP (54%) | UP (58%) | DOWN (-4.9%) |

![Running accuracy](scorecard.png)
