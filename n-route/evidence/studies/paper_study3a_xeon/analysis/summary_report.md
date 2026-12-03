# NeonRoute Paper-Experiments Independent Verification Report

- **Total rows independently verified (strict `EPS = 0.0` `math.hypot`):** `2204`
- **Harness feasibility disagreements:** `0`
- **Rows missing persisted routes:** `0`

## Global Verification & Latency Audit (All Solvers)

| Solver | Rows | 0-Tol Feas | Fail | p50 ms | p99 ms | Max ms | Overruns |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| HGS-VRPTW (DIMACS 2021, 1T) | 464 | 331 | 133 | 214.1 | 10021.2 | 10055.5 | 464 |
| NeonRoute Distance (1T) | 348 | 348 | 0 | 950.0 | 9500.2 | 9500.3 | 0 |
| NeonRoute Distance (6T) | 464 | 464 | 0 | 94.8 | 9503.6 | 9505.1 | 0 |
| NeonRoute Fast-1T (1T) | 464 | 464 | 0 | 92.2 | 9550.2 | 9550.4 | 0 |
| PyVRP 0.14.1 (1T, Dist, ceil) | 464 | 464 | 0 | 265.8 | 10155.3 | 10162.5 | 464 |

## Study 3: Anytime Pareto & Crossover Budget Curves (`10 ms -> 60 s`)

### Anytime Crossover Curve: `solomon_100`

| Budget | HGS-VRPTW (DIMACS 2021, 1T) | NeonRoute Distance (1T) | NeonRoute Distance (6T) | NeonRoute Fast-1T (1T) | PyVRP 0.14.1 (1T, Dist, ceil) |
| ---: | ---: | ---: | ---: | ---: | ---: |
| 10 ms | +1.92% (38/56) | - | +0.74% | -0.29% | +0.47% |
| 100 ms | -0.80% (52/56) | -2.54% | -3.42% | -2.85% | -1.90% |
| 1000 ms | -3.66% | -3.19% | -3.72% | -3.27% | -3.21% |
| 10000 ms | -3.86% | -3.48% | -3.80% | -3.49% | -3.65% |

### Anytime Crossover Curve: `gh_200`

| Budget | HGS-VRPTW (DIMACS 2021, 1T) | NeonRoute Distance (1T) | NeonRoute Distance (6T) | NeonRoute Fast-1T (1T) | PyVRP 0.14.1 (1T, Dist, ceil) |
| ---: | ---: | ---: | ---: | ---: | ---: |
| 10 ms | +3.72% (7/12) | - | +3.78% | +3.59% | +4.84% |
| 100 ms | +1.21% (8/12) | -1.85% | -2.77% | -1.95% | -0.21% |
| 1000 ms | -0.06% (10/12) | -3.28% | -3.69% | -3.41% | -2.50% |
| 10000 ms | -3.76% | -3.59% | -3.81% | -3.70% | -3.60% |

### Anytime Crossover Curve: `gh_400`

| Budget | HGS-VRPTW (DIMACS 2021, 1T) | NeonRoute Distance (1T) | NeonRoute Distance (6T) | NeonRoute Fast-1T (1T) | PyVRP 0.14.1 (1T, Dist, ceil) |
| ---: | ---: | ---: | ---: | ---: | ---: |
| 10 ms | FAIL (0/12) | - | +7.83% | +8.00% | +15.64% |
| 100 ms | +9.04% (7/12) | +1.77% | +0.59% | +1.79% | +4.51% |
| 1000 ms | +4.48% (11/12) | -0.63% | -1.49% | -0.45% | +1.17% |
| 10000 ms | -1.52% | -1.42% | -1.90% | -1.13% | -1.21% |

### Anytime Crossover Curve: `gh_600`

| Budget | HGS-VRPTW (DIMACS 2021, 1T) | NeonRoute Distance (1T) | NeonRoute Distance (6T) | NeonRoute Fast-1T (1T) | PyVRP 0.14.1 (1T, Dist, ceil) |
| ---: | ---: | ---: | ---: | ---: | ---: |
| 10 ms | FAIL (0/12) | - | +17.49% | +16.28% | +20.06% |
| 100 ms | +9.30% (5/12) | +3.37% | +2.03% | +3.42% | +11.61% |
| 1000 ms | +7.67% (10/12) | +0.50% | -0.57% | +0.63% | +3.24% |
| 10000 ms | -0.38% (11/12) | -0.33% | -1.75% | -1.11% | -0.38% |

### Anytime Crossover Curve: `gh_800`

| Budget | HGS-VRPTW (DIMACS 2021, 1T) | NeonRoute Distance (1T) | NeonRoute Distance (6T) | NeonRoute Fast-1T (1T) | PyVRP 0.14.1 (1T, Dist, ceil) |
| ---: | ---: | ---: | ---: | ---: | ---: |
| 10 ms | FAIL (0/12) | - | +23.59% | +22.86% | +22.65% |
| 100 ms | +5.00% (2/12) | +5.04% | +3.67% | +5.50% | +15.42% |
| 1000 ms | +8.93% (7/12) | +1.84% | +0.30% | +2.37% | +5.64% |
| 10000 ms | +2.02% (11/12) | -0.07% | -0.93% | -0.05% | +1.26% |

### Anytime Crossover Curve: `gh_1000`

| Budget | HGS-VRPTW (DIMACS 2021, 1T) | NeonRoute Distance (1T) | NeonRoute Distance (6T) | NeonRoute Fast-1T (1T) | PyVRP 0.14.1 (1T, Dist, ceil) |
| ---: | ---: | ---: | ---: | ---: | ---: |
| 10 ms | FAIL (0/12) | - | +36.38% | +36.44% | +23.01% |
| 100 ms | FAIL (0/12) | +6.95% | +5.18% | +6.91% | +18.39% |
| 1000 ms | +12.76% (7/12) | +2.40% | +1.44% | +2.85% | +7.59% |
| 10000 ms | +4.40% (9/12) | +0.59% | -0.42% | +0.48% | +1.74% |

