# TSM 5-day call: live scorecard

**Latest call** (close of 2026-12-24, TSM $348.11, result due about 2026-12-31):

- Logistic regression: **DOWN** (48% chance of UP)
- Gradient boosting: **DOWN** (48% chance of UP)

## Accuracy so far

| Strategy | Hits / scored | Accuracy | 95% range |
|---|---|---|---|
| Always up | 19 / 50 | 38% | 16% to 67% |
| Logistic regression | 20 / 50 | 40% | 17% to 69% |
| Gradient boosting | 23 / 50 | 46% | 21% to 73% |

The 95% range shows how much of the accuracy could be luck. Daily calls overlap (each covers 5 trading days), so the range treats N calls as about N/5 separate weeks.

## Last 10 calls

| Close of | Logistic | Boosting | Actual 5-day move |
|---|---|---|---|
| 2026-12-24 | DOWN (48%) | DOWN (48%) | pending |
| 2026-12-23 | DOWN (46%) | UP (61%) | pending |
| 2026-12-21 | DOWN (45%) | UP (51%) | pending |
| 2026-12-17 | DOWN (38%) | DOWN (46%) | DOWN (-2.5%) |
| 2026-12-16 | DOWN (44%) | DOWN (48%) | UP (+4.9%) |
| 2026-12-14 | DOWN (49%) | UP (66%) | UP (+10.8%) |
| 2026-12-11 | DOWN (45%) | UP (65%) | UP (+7.3%) |
| 2026-12-10 | UP (54%) | UP (80%) | UP (+10.1%) |
| 2026-12-09 | DOWN (45%) | UP (53%) | DOWN (-2.0%) |
| 2026-12-08 | DOWN (49%) | UP (66%) | DOWN (-5.7%) |

![Running accuracy](scorecard.png)
