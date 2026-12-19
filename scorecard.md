# TSM 5-day call: live scorecard

**Latest call** (close of 2026-12-17, TSM $357.07, result due about 2026-12-24):

- Logistic regression: **DOWN** (38% chance of UP)
- Gradient boosting: **DOWN** (46% chance of UP)

## Accuracy so far

| Strategy | Hits / scored | Accuracy | 95% range |
|---|---|---|---|
| Always up | 16 / 46 | 35% | 13% to 66% |
| Logistic regression | 19 / 46 | 41% | 17% to 71% |
| Gradient boosting | 20 / 46 | 43% | 18% to 72% |

The 95% range shows how much of the accuracy could be luck. Daily calls overlap (each covers 5 trading days), so the range treats N calls as about N/5 separate weeks.

## Last 10 calls

| Close of | Logistic | Boosting | Actual 5-day move |
|---|---|---|---|
| 2026-12-17 | DOWN (38%) | DOWN (46%) | pending |
| 2026-12-16 | DOWN (44%) | DOWN (48%) | pending |
| 2026-12-14 | DOWN (49%) | UP (66%) | pending |
| 2026-12-11 | DOWN (45%) | UP (65%) | pending |
| 2026-12-10 | UP (54%) | UP (80%) | UP (+10.1%) |
| 2026-12-09 | DOWN (45%) | UP (53%) | DOWN (-2.0%) |
| 2026-12-08 | DOWN (49%) | UP (66%) | DOWN (-5.7%) |
| 2026-12-07 | UP (54%) | UP (58%) | DOWN (-4.9%) |
| 2026-12-04 | UP (54%) | UP (64%) | DOWN (-7.4%) |
| 2026-12-03 | DOWN (39%) | UP (61%) | DOWN (-13.5%) |

![Running accuracy](scorecard.png)
