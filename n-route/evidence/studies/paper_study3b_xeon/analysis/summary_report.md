# NeonRoute Paper-Experiments Independent Verification Report

- **Total rows independently verified (strict `EPS = 0.0` `math.hypot`):** `512`
- **Harness feasibility disagreements:** `0`
- **Rows missing persisted routes:** `0`

## Global Verification & Latency Audit (All Solvers)

| Solver | Rows | 0-Tol Feas | Fail | p50 ms | p99 ms | Max ms | Overruns |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| HGS-VRPTW (DIMACS 2021, 1T) | 128 | 127 | 1 | 30006.2 | 60021.7 | 60024.6 | 128 |
| NeonRoute Distance (1T) | 128 | 128 | 0 | 28500.1 | 57000.2 | 57000.5 | 0 |
| NeonRoute Distance (6T) | 128 | 128 | 0 | 28501.1 | 57002.9 | 57011.8 | 0 |
| PyVRP 0.14.1 (1T, Dist, ceil) | 128 | 128 | 0 | 30013.3 | 60160.6 | 60165.4 | 128 |

## Study 3: Anytime Pareto & Crossover Budget Curves (`10 ms -> 60 s`)

### Anytime Crossover Curve: `solomon_100`

| Budget | HGS-VRPTW (DIMACS 2021, 1T) | NeonRoute Distance (1T) | NeonRoute Distance (6T) | PyVRP 0.14.1 (1T, Dist, ceil) |
| ---: | ---: | ---: | ---: | ---: |
| 30000 ms | -3.86% | -3.57% | -3.82% | -3.76% |

### Anytime Crossover Curve: `gh_200`

| Budget | HGS-VRPTW (DIMACS 2021, 1T) | NeonRoute Distance (1T) | NeonRoute Distance (6T) | PyVRP 0.14.1 (1T, Dist, ceil) |
| ---: | ---: | ---: | ---: | ---: |
| 30000 ms | -3.81% | -3.61% | -3.82% | -3.72% |
| 60000 ms | -3.85% | -3.62% | -3.85% | -3.72% |

### Anytime Crossover Curve: `gh_400`

| Budget | HGS-VRPTW (DIMACS 2021, 1T) | NeonRoute Distance (1T) | NeonRoute Distance (6T) | PyVRP 0.14.1 (1T, Dist, ceil) |
| ---: | ---: | ---: | ---: | ---: |
| 30000 ms | -2.04% | -1.70% | -2.09% | -1.55% |
| 60000 ms | -2.08% | -1.74% | -1.99% | -1.67% |

### Anytime Crossover Curve: `gh_1000`

| Budget | HGS-VRPTW (DIMACS 2021, 1T) | NeonRoute Distance (1T) | NeonRoute Distance (6T) | PyVRP 0.14.1 (1T, Dist, ceil) |
| ---: | ---: | ---: | ---: | ---: |
| 30000 ms | +1.25% (11/12) | +0.06% | -0.49% | +0.73% |
| 60000 ms | +0.45% | -0.14% | -0.83% | +0.27% |

