# TSM 5-day call: live scorecard

**Latest call** (close of 2026-12-16, TSM $333.40, result due about 2026-12-23):

- Logistic regression: **DOWN** (44% chance of UP)
- Gradient boosting: **DOWN** (48% chance of UP)

## Accuracy so far

| Strategy | Hits / scored | Accuracy | 95% range |
|---|---|---|---|
| Always up | 15 / 45 | 33% | 12% to 65% |
| Logistic regression | 18 / 45 | 40% | 16% to 70% |
| Gradient boosting | 19 / 45 | 42% | 17% to 72% |

The 95% range shows how much of the accuracy could be luck. Daily calls overlap (each covers 5 trading days), so the range treats N calls as about N/5 separate weeks.

## Last 10 calls

| Close of | Logistic | Boosting | Actual 5-day move |
|---|---|---|---|
| 2026-12-16 | DOWN (44%) | DOWN (48%) | pending |
| 2026-12-14 | DOWN (49%) | UP (66%) | pending |
| 2026-12-11 | DOWN (45%) | UP (65%) | pending |
| 2026-12-10 | UP (54%) | UP (80%) | pending |
| 2026-12-09 | DOWN (45%) | UP (53%) | DOWN (-2.0%) |
| 2026-12-08 | DOWN (49%) | UP (66%) | DOWN (-5.7%) |
| 2026-12-07 | UP (54%) | UP (58%) | DOWN (-4.9%) |
| 2026-12-04 | UP (54%) | UP (64%) | DOWN (-7.4%) |
| 2026-12-03 | DOWN (39%) | UP (61%) | DOWN (-13.5%) |
| 2026-12-01 | DOWN (36%) | UP (62%) | DOWN (-10.8%) |

![Running accuracy](scorecard.png)
