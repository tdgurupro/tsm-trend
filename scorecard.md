# TSM 5-day call: live scorecard

**Latest call** (close of 2026-12-29, TSM $342.59, result due about 2027-01-05):

- Logistic regression: **UP** (50% chance of UP)
- Gradient boosting: **DOWN** (42% chance of UP)

## Accuracy so far

| Strategy | Hits / scored | Accuracy | 95% range |
|---|---|---|---|
| Always up | 19 / 51 | 37% | 15% to 66% |
| Logistic regression | 21 / 51 | 41% | 18% to 69% |
| Gradient boosting | 23 / 51 | 45% | 20% to 73% |

The 95% range shows how much of the accuracy could be luck. Daily calls overlap (each covers 5 trading days), so the range treats N calls as about N/5 separate weeks.

## Last 10 calls

| Close of | Logistic | Boosting | Actual 5-day move |
|---|---|---|---|
| 2026-12-29 | UP (50%) | DOWN (42%) | pending |
| 2026-12-28 | DOWN (49%) | DOWN (46%) | pending |
| 2026-12-24 | DOWN (48%) | DOWN (48%) | pending |
| 2026-12-23 | DOWN (46%) | UP (61%) | pending |
| 2026-12-21 | DOWN (45%) | UP (51%) | DOWN (-4.3%) |
| 2026-12-17 | DOWN (38%) | DOWN (46%) | DOWN (-2.5%) |
| 2026-12-16 | DOWN (44%) | DOWN (48%) | UP (+4.9%) |
| 2026-12-14 | DOWN (49%) | UP (66%) | UP (+10.8%) |
| 2026-12-11 | DOWN (45%) | UP (65%) | UP (+7.3%) |
| 2026-12-10 | UP (54%) | UP (80%) | UP (+10.1%) |

![Running accuracy](scorecard.png)
