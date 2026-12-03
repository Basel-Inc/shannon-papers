# NeonRoute Paper-Experiments Independent Verification Report

- **Total rows independently verified (strict `EPS = 0.0` `math.hypot`):** `4000`
- **Harness feasibility disagreements:** `0`
- **Rows missing persisted routes:** `0`

## Global Verification & Latency Audit (All Solvers)

| Solver | Rows | 0-Tol Feas | Fail | p50 ms | p99 ms | Max ms | Overruns |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| HGS-VRPTW (DIMACS 2021, 1T) | 800 | 678 | 122 | 344.4 | 1104.5 | 1202.1 | 800 |
| NeonRoute Distance (6T) | 800 | 800 | 0 | 101.1 | 952.7 | 954.6 | 1 |
| NeonRoute Fast-1T (1T) | 800 | 800 | 0 | 92.3 | 955.2 | 955.6 | 0 |
| NeonRoute Min-Fleet (6T) | 800 | 800 | 0 | 97.1 | 946.8 | 974.1 | 0 |
| PyVRP 0.14.1 (1T, Dist, ceil) | 800 | 800 | 0 | 274.3 | 1161.0 | 1174.3 | 800 |

## Study 4: Multi-Seed Robustness Sweep

| Suite | Budget | Solver | Seeds | Mean Gap (%) | Stdev (pp) | Spread max-min (pp) | Best Seed | Worst Seed |
| :--- | ---: | :--- | :---: | ---: | ---: | ---: | ---: | ---: |
| solomon_100 | 100 ms | HGS-VRPTW (DIMACS 2021, 1T) | 5 | -0.96% | 0.107 | 0.29 | -1.10% | -0.81% |
| solomon_100 | 100 ms | NeonRoute Distance (6T) | 5 | -3.46% | 0.062 | 0.15 | -3.52% | -3.38% |
| solomon_100 | 100 ms | NeonRoute Fast-1T (1T) | 5 | -2.60% | 0.155 | 0.41 | -2.82% | -2.41% |
| solomon_100 | 100 ms | NeonRoute Min-Fleet (6T) | 5 | +1.26% | 0.186 | 0.50 | +1.07% | +1.57% |
| solomon_100 | 100 ms | PyVRP 0.14.1 (1T, Dist, ceil) | 5 | -1.89% | 0.125 | 0.34 | -2.07% | -1.72% |
| solomon_100 | 1000 ms | HGS-VRPTW (DIMACS 2021, 1T) | 5 | -3.68% | 0.023 | 0.05 | -3.69% | -3.64% |
| solomon_100 | 1000 ms | NeonRoute Distance (6T) | 5 | -3.70% | 0.019 | 0.05 | -3.73% | -3.68% |
| solomon_100 | 1000 ms | NeonRoute Fast-1T (1T) | 5 | -3.31% | 0.066 | 0.17 | -3.39% | -3.22% |
| solomon_100 | 1000 ms | NeonRoute Min-Fleet (6T) | 5 | +0.30% | 0.143 | 0.39 | +0.07% | +0.45% |
| solomon_100 | 1000 ms | PyVRP 0.14.1 (1T, Dist, ceil) | 5 | -3.23% | 0.063 | 0.17 | -3.31% | -3.14% |
| gh_400 | 100 ms | HGS-VRPTW (DIMACS 2021, 1T) | 5 | +6.78% | 0.490 | 1.25 | +5.95% | +7.21% |
| gh_400 | 100 ms | NeonRoute Distance (6T) | 5 | +0.56% | 0.191 | 0.48 | +0.34% | +0.82% |
| gh_400 | 100 ms | NeonRoute Fast-1T (1T) | 5 | +2.12% | 0.312 | 0.85 | +1.74% | +2.59% |
| gh_400 | 100 ms | NeonRoute Min-Fleet (6T) | 5 | +3.81% | 0.336 | 0.85 | +3.25% | +4.10% |
| gh_400 | 100 ms | PyVRP 0.14.1 (1T, Dist, ceil) | 5 | +4.92% | 0.551 | 1.44 | +4.03% | +5.46% |
| gh_400 | 1000 ms | HGS-VRPTW (DIMACS 2021, 1T) | 5 | +4.66% | 0.753 | 1.88 | +3.68% | +5.56% |
| gh_400 | 1000 ms | NeonRoute Distance (6T) | 5 | -1.57% | 0.072 | 0.16 | -1.65% | -1.49% |
| gh_400 | 1000 ms | NeonRoute Fast-1T (1T) | 5 | -0.54% | 0.173 | 0.43 | -0.77% | -0.34% |
| gh_400 | 1000 ms | NeonRoute Min-Fleet (6T) | 5 | +1.53% | 0.207 | 0.51 | +1.21% | +1.72% |
| gh_400 | 1000 ms | PyVRP 0.14.1 (1T, Dist, ceil) | 5 | +1.16% | 0.062 | 0.16 | +1.08% | +1.24% |
| gh_1000 | 100 ms | HGS-VRPTW (DIMACS 2021, 1T) | 2 | +26.16% | 5.129 | 7.25 | +22.54% | +29.79% |
| gh_1000 | 100 ms | NeonRoute Distance (6T) | 5 | +5.31% | 0.214 | 0.50 | +5.10% | +5.60% |
| gh_1000 | 100 ms | NeonRoute Fast-1T (1T) | 5 | +7.00% | 0.192 | 0.52 | +6.75% | +7.27% |
| gh_1000 | 100 ms | NeonRoute Min-Fleet (6T) | 5 | +6.31% | 0.219 | 0.57 | +6.03% | +6.60% |
| gh_1000 | 100 ms | PyVRP 0.14.1 (1T, Dist, ceil) | 5 | +19.43% | 0.489 | 1.19 | +18.58% | +19.77% |
| gh_1000 | 1000 ms | HGS-VRPTW (DIMACS 2021, 1T) | 5 | +11.38% | 0.724 | 1.75 | +10.10% | +11.86% |
| gh_1000 | 1000 ms | NeonRoute Distance (6T) | 5 | +1.29% | 0.193 | 0.43 | +1.13% | +1.56% |
| gh_1000 | 1000 ms | NeonRoute Fast-1T (1T) | 5 | +2.65% | 0.159 | 0.38 | +2.49% | +2.87% |
| gh_1000 | 1000 ms | NeonRoute Min-Fleet (6T) | 5 | +3.81% | 0.142 | 0.35 | +3.60% | +3.95% |
| gh_1000 | 1000 ms | PyVRP 0.14.1 (1T, Dist, ceil) | 5 | +7.36% | 0.332 | 0.81 | +6.97% | +7.78% |

