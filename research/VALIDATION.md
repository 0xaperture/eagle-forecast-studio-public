# Archived validation results

**Scope.** This earlier study covered 12 winters between 2012/13 and 2025/26, excluding 2018/19 and 2020/21. These figures predate the v2.0.2 showcase update.

This is an earlier research snapshot retained for historical context, not a rerun against the current installation or recovered dataset.
Evaluation snapshot: December 14, 2026. Figures are from the expanded historical ensemble and confidence evaluation exports. Each forecast horizon includes 1,437 observations across 138 eligible survey dates for hotspot evaluation.

## Top-three hotspot hit rate

| Horizon | Seasonal | Persistence | Momentum | Adaptive ensemble |
|---|---:|---:|---:|---:|
| 1 week | 48.07% | 59.18% | 57.73% | 59.18% |
| 2 weeks | 48.07% | 53.38% | 54.11% | 54.35% |
| 3 weeks | 48.07% | 50.72% | 52.17% | 50.24% |
| 4 weeks | 48.07% | 48.07% | 48.07% | 48.07% |

## Mean absolute error (eagles)

| Horizon | Seasonal | Persistence | Momentum | Adaptive ensemble |
|---|---:|---:|---:|---:|
| 1 week | 56.04 | 40.54 | 41.84 | 40.54 |
| 2 weeks | 56.04 | 50.22 | 49.21 | 50.74 |
| 3 weeks | 56.04 | 57.95 | 53.37 | 57.29 |
| 4 weeks | 56.04 | 56.04 | 56.04 | 56.04 |

One-week persistence improves hotspot overlap by 11.11 percentage points versus the seasonal baseline, equivalent to approximately 1.78 of the observed top three destinations on average. Four-week results converge because recent-activity information expires under the evaluated configuration.

## Empirical 90% prediction intervals

| Horizon | Calibrated observations | Observed coverage | Mean width (eagles) |
|---|---:|---:|---:|
| 1 week | 1,281 | 90.79% | 174.84 |
| 2 weeks | 1,269 | 91.96% | 227.50 |
| 3 weeks | 1,261 | 93.58% | 260.86 |
| 4 weeks | 1,251 | 93.29% | 300.53 |

Coverage describes historical inclusion in an interval, not exact prediction accuracy. Wide intervals reflect substantial uncertainty. Not all observations had enough earlier evidence for calibration.

## Interpretation

Persistence is a strong short-horizon benchmark. More complex models do not consistently outperform it. The two-week ensemble and three-week momentum results warrant further prospective testing, not claims of universal superiority. These results are retrospective and have not been independently replicated.
