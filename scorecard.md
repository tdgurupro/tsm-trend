# TSM 5-day call: live scorecard

**Latest call** (close of 2026-12-11, TSM $330.97, result due about 2026-12-18):

- Logistic regression: **DOWN** (45% chance of UP)
- Gradient boosting: **UP** (65% chance of UP)

## Accuracy so far

| Strategy | Hits / scored | Accuracy | 95% range |
|---|---|---|---|
| Always up | 15 / 42 | 36% | 13% to 67% |
| Logistic regression | 16 / 42 | 38% | 14% to 69% |
| Gradient boosting | 19 / 42 | 45% | 19% to 75% |

The 95% range shows how much of the accuracy could be luck. Daily calls overlap (each covers 5 trading days), so the range treats N calls as about N/5 separate weeks.

## Last 10 calls

| Close of | Logistic | Boosting | Actual 5-day move |
|---|---|---|---|
| 2026-12-11 | DOWN (45%) | UP (65%) | pending |
| 2026-12-10 | UP (54%) | UP (80%) | pending |
| 2026-12-09 | DOWN (45%) | UP (53%) | pending |
| 2026-12-08 | DOWN (49%) | UP (66%) | pending |
| 2026-12-07 | UP (54%) | UP (58%) | pending |
| 2026-12-04 | UP (54%) | UP (64%) | DOWN (-7.4%) |
| 2026-12-03 | DOWN (39%) | UP (61%) | DOWN (-13.5%) |
| 2026-12-01 | DOWN (36%) | UP (62%) | DOWN (-10.8%) |
| 2026-11-30 | DOWN (29%) | UP (57%) | DOWN (-6.7%) |
| 2026-11-27 | DOWN (31%) | UP (67%) | UP (+1.4%) |

![Running accuracy](scorecard.png)
