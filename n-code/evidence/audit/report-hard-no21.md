# NeonCode audit report: set B (hard-no21)

Instances: c7i-a, c7i-b. Bootstrap: 10000 resamples, seed 1. Ratios > 1 favour NeonCode. Aggregate verdict must hold on every instance.

## Claims

- **C1: PASS** — ["WIN", "WIN", "WIN"]
- **C2: FAIL** — ["WIN", "WIN", "LOSS"]
- **C2-api-reuse: FAIL** — ["WIN", "WIN", "LOSS"]
- **C3: FAIL** — ["WIN", "WIN", "TIE"]
- **C4: PASS** — ["30/31 tables", "WIN"]
- **C8: INCOMPLETE** — {"vx-default": "nc-fast", "vx-compact": "nc-default", "pq-tuned-zstd3": "none", "pq-tuned-zstd22": "nc-default", "pco-zstd": "none", "_notRun": ["openzl-default", "openzl-max"]}
- **C5: FAIL** — {"fast": {"R_A": 1.1810006215659081, "R_B": 1.2946264258877025, "pass": true}, "default": {"R_A": 0.6822184035337948, "R_B": 0.8274043159345057, "pass": false}, "deep": {"R_A": 0.53457543570494, "R_B": 0.6776905376083113, "pass": false}}

## size

| NeonCode line | competitor | geomean [95% CI] (c7i-a) | aggregate | W/L/T (incons.) |
|---|---|---|---|---|
| nc-fast | pco-zstd | 0.803 [0.704, 0.909] | LOSS | 10/20/1 (0) |
| nc-fast | pq-tuned-zstd22 | 0.951 [0.829, 1.092] | TIE | 14/16/1 (0) |
| nc-fast | pq-tuned-zstd3 | 1.010 [0.879, 1.155] | TIE | 16/14/1 (0) |
| nc-fast | vx-compact | 0.772 [0.674, 0.878] | LOSS | 8/22/1 (0) |
| nc-fast | vx-default | 1.318 [1.170, 1.481] | WIN | 23/8/0 (0) |
| nc-default | pco-zstd | 1.256 [1.130, 1.399] | WIN | 24/7/0 (0) |
| nc-default | pq-tuned-zstd22 | 1.489 [1.350, 1.632] | WIN | 28/3/0 (0) |
| nc-default | pq-tuned-zstd3 | 1.581 [1.437, 1.733] | WIN | 30/1/0 (0) |
| nc-default | vx-compact | 1.209 [1.077, 1.355] | WIN | 23/8/0 (0) |
| nc-default | vx-default | 2.062 [1.838, 2.314] | WIN | 31/0/0 (0) |
| nc-deep | pco-zstd | 1.533 [1.370, 1.717] | WIN | 30/1/0 (0) |
| nc-deep | pq-tuned-zstd22 | 1.817 [1.643, 1.988] | WIN | 30/1/0 (0) |
| nc-deep | pq-tuned-zstd3 | 1.930 [1.742, 2.113] | WIN | 30/1/0 (0) |
| nc-deep | vx-compact | 1.476 [1.300, 1.671] | WIN | 30/1/0 (0) |
| nc-deep | vx-default | 2.518 [2.205, 2.878] | WIN | 31/0/0 (0) |

## encode (cold)

| NeonCode line | competitor | geomean [95% CI] (c7i-a) | aggregate | W/L/T (incons.) |
|---|---|---|---|---|
| nc-deep | pco-zstd | 0.129 [0.097, 0.165] | LOSS | 0/31/0 (0) |
| nc-deep | pq-tuned-zstd22 | 0.716 [0.484, 1.062] | TIE | 13/18/0 (0) |
| nc-deep | pq-tuned-zstd3 | 0.059 [0.044, 0.078] | LOSS | 0/31/0 (0) |
| nc-deep | vx-compact | 0.191 [0.163, 0.224] | LOSS | 0/31/0 (0) |
| nc-deep | vx-default | 0.131 [0.111, 0.156] | LOSS | 0/31/0 (0) |
| nc-default | pco-zstd | 2.463 [1.712, 3.216] | WIN | 29/2/0 (0) |
| nc-default | pq-tuned-zstd22 | 13.646 [8.837, 20.083] | WIN | 29/2/0 (0) |
| nc-default | pq-tuned-zstd3 | 1.127 [0.811, 1.495] | TIE | 22/7/2 (1) |
| nc-default | vx-compact | 3.633 [3.041, 4.284] | WIN | 30/1/0 (0) |
| nc-default | vx-default | 2.490 [2.033, 3.010] | WIN | 29/2/0 (0) |
| nc-fast | pco-zstd | 4.940 [4.306, 5.603] | WIN | 31/0/0 (0) |
| nc-fast | pq-tuned-zstd22 | 27.373 [20.958, 35.812] | WIN | 31/0/0 (0) |
| nc-fast | pq-tuned-zstd3 | 2.260 [1.912, 2.723] | WIN | 31/0/0 (0) |
| nc-fast | vx-compact | 7.287 [6.029, 8.946] | WIN | 31/0/0 (0) |
| nc-fast | vx-default | 4.995 [4.367, 5.772] | WIN | 31/0/0 (0) |

## encode (warm)

| NeonCode line | competitor | geomean [95% CI] (c7i-a) | aggregate | W/L/T (incons.) |
|---|---|---|---|---|
| nc-deep | pco-zstd | — | FAIL (62 failed) | 0/0/0 (0) |
| nc-deep | pq-tuned-zstd22 | — | FAIL (62 failed) | 0/0/0 (0) |
| nc-deep | pq-tuned-zstd3 | — | FAIL (62 failed) | 0/0/0 (0) |
| nc-deep | vx-compact | — | FAIL (62 failed) | 0/0/0 (0) |
| nc-deep | vx-default | — | FAIL (62 failed) | 0/0/0 (0) |
| nc-default | pco-zstd | — | FAIL (62 failed) | 0/0/0 (0) |
| nc-default | pq-tuned-zstd22 | — | FAIL (62 failed) | 0/0/0 (0) |
| nc-default | pq-tuned-zstd3 | — | FAIL (62 failed) | 0/0/0 (0) |
| nc-default | vx-compact | — | FAIL (62 failed) | 0/0/0 (0) |
| nc-default | vx-default | 2.249 [1.848, 2.683] | WIN | 29/2/0 (0) |
| nc-fast | pco-zstd | — | FAIL (62 failed) | 0/0/0 (0) |
| nc-fast | pq-tuned-zstd22 | — | FAIL (62 failed) | 0/0/0 (0) |
| nc-fast | pq-tuned-zstd3 | — | FAIL (62 failed) | 0/0/0 (0) |
| nc-fast | vx-compact | — | FAIL (62 failed) | 0/0/0 (0) |
| nc-fast | vx-default | — | FAIL (62 failed) | 0/0/0 (0) |

## decode (cold)

| NeonCode line | competitor | geomean [95% CI] (c7i-a) | aggregate | W/L/T (incons.) |
|---|---|---|---|---|
| nc-deep | pco-zstd | 0.261 [0.237, 0.289] | LOSS | 0/31/0 (0) |
| nc-deep | pq-tuned-zstd22 | 0.323 [0.280, 0.389] | LOSS | 1/30/0 (0) |
| nc-deep | pq-tuned-zstd3 | 0.315 [0.272, 0.379] | LOSS | 1/30/0 (0) |
| nc-deep | vx-compact | 0.339 [0.290, 0.408] | LOSS | 1/30/0 (0) |
| nc-deep | vx-default | 0.207 [0.174, 0.257] | LOSS | 1/30/0 (0) |
| nc-default | pco-zstd | 0.954 [0.892, 1.031] | TIE | 7/20/4 (4) |
| nc-default | pq-tuned-zstd22 | 1.181 [1.036, 1.403] | WIN | 17/11/3 (3) |
| nc-default | pq-tuned-zstd3 | 1.152 [1.015, 1.356] | WIN | 14/13/4 (4) |
| nc-default | vx-compact | 1.239 [1.071, 1.476] | WIN | 19/10/2 (1) |
| nc-default | vx-default | 0.755 [0.648, 0.920] | LOSS | 3/27/1 (1) |
| nc-default-into | pco-zstd | 1.624 [1.457, 1.823] | WIN | 29/2/0 (0) |
| nc-default-into | pq-tuned-zstd22 | 2.009 [1.731, 2.407] | WIN | 31/0/0 (0) |
| nc-default-into | pq-tuned-zstd3 | 1.961 [1.696, 2.363] | WIN | 31/0/0 (0) |
| nc-default-into | vx-compact | 2.108 [1.787, 2.538] | WIN | 30/1/0 (0) |
| nc-default-into | vx-default | 1.285 [1.070, 1.610] | WIN | 22/8/1 (1) |
| nc-default-scol | pco-zstd | 0.956 [0.890, 1.035] | TIE | 7/19/5 (5) |
| nc-default-scol | pq-tuned-zstd22 | 1.183 [1.039, 1.401] | WIN | 18/11/2 (2) |
| nc-default-scol | pq-tuned-zstd3 | 1.155 [1.013, 1.372] | WIN | 14/13/4 (4) |
| nc-default-scol | vx-compact | 1.241 [1.073, 1.467] | WIN | 19/9/3 (3) |
| nc-default-scol | vx-default | 0.757 [0.648, 0.924] | LOSS | 3/27/1 (1) |
| nc-default-view | pco-zstd | 0.518 [0.481, 0.565] | LOSS | 1/29/1 (1) |
| nc-default-view | pq-tuned-zstd22 | 0.641 [0.552, 0.768] | LOSS | 4/26/1 (1) |
| nc-default-view | pq-tuned-zstd3 | 0.625 [0.538, 0.749] | LOSS | 3/26/2 (1) |
| nc-default-view | vx-compact | 0.672 [0.581, 0.804] | LOSS | 3/28/0 (0) |
| nc-default-view | vx-default | 0.410 [0.352, 0.503] | LOSS | 2/29/0 (0) |
| nc-fast | pco-zstd | 1.486 [1.399, 1.589] | WIN | 31/0/0 (0) |
| nc-fast | pq-tuned-zstd22 | 1.838 [1.619, 2.159] | WIN | 31/0/0 (0) |
| nc-fast | pq-tuned-zstd3 | 1.794 [1.580, 2.100] | WIN | 31/0/0 (0) |
| nc-fast | vx-compact | 1.928 [1.678, 2.268] | WIN | 31/0/0 (0) |
| nc-fast | vx-default | 1.176 [1.029, 1.401] | WIN | 22/5/4 (4) |
| nc-fast-into | pco-zstd | 3.788 [3.371, 4.234] | WIN | 31/0/0 (0) |
| nc-fast-into | pq-tuned-zstd22 | 4.686 [4.042, 5.558] | WIN | 31/0/0 (0) |
| nc-fast-into | pq-tuned-zstd3 | 4.573 [3.945, 5.414] | WIN | 31/0/0 (0) |
| nc-fast-into | vx-compact | 4.916 [4.167, 5.860] | WIN | 31/0/0 (0) |
| nc-fast-into | vx-default | 2.997 [2.521, 3.642] | WIN | 31/0/0 (0) |
| nc-fast-scol | pco-zstd | 1.499 [1.405, 1.609] | WIN | 31/0/0 (0) |
| nc-fast-scol | pq-tuned-zstd22 | 1.854 [1.621, 2.179] | WIN | 31/0/0 (0) |
| nc-fast-scol | pq-tuned-zstd3 | 1.809 [1.589, 2.128] | WIN | 31/0/0 (0) |
| nc-fast-scol | vx-compact | 1.945 [1.689, 2.308] | WIN | 31/0/0 (0) |
| nc-fast-scol | vx-default | 1.185 [1.034, 1.421] | WIN | 23/4/4 (4) |
| nc-fast-view | pco-zstd | 1.372 [1.276, 1.486] | WIN | 30/1/0 (0) |
| nc-fast-view | pq-tuned-zstd22 | 1.697 [1.477, 2.010] | WIN | 31/0/0 (0) |
| nc-fast-view | pq-tuned-zstd3 | 1.656 [1.445, 1.955] | WIN | 31/0/0 (0) |
| nc-fast-view | vx-compact | 1.780 [1.557, 2.094] | WIN | 30/1/0 (0) |
| nc-fast-view | vx-default | 1.085 [0.945, 1.309] | TIE | 13/11/7 (7) |

## decode (warm)

| NeonCode line | competitor | geomean [95% CI] (c7i-a) | aggregate | W/L/T (incons.) |
|---|---|---|---|---|
| nc-deep | pco-zstd | — | FAIL (62 failed) | 0/0/0 (0) |
| nc-deep | pq-tuned-zstd22 | — | FAIL (62 failed) | 0/0/0 (0) |
| nc-deep | pq-tuned-zstd3 | — | FAIL (62 failed) | 0/0/0 (0) |
| nc-deep | vx-compact | — | FAIL (62 failed) | 0/0/0 (0) |
| nc-deep | vx-default | — | FAIL (62 failed) | 0/0/0 (0) |
| nc-default | pco-zstd | — | FAIL (62 failed) | 0/0/0 (0) |
| nc-default | pq-tuned-zstd22 | — | FAIL (62 failed) | 0/0/0 (0) |
| nc-default | pq-tuned-zstd3 | — | FAIL (62 failed) | 0/0/0 (0) |
| nc-default | vx-compact | — | FAIL (62 failed) | 0/0/0 (0) |
| nc-default | vx-default | 0.607 [0.485, 0.800] | LOSS | 2/28/1 (1) |
| nc-default-into | pco-zstd | — | FAIL (62 failed) | 0/0/0 (0) |
| nc-default-into | pq-tuned-zstd22 | — | FAIL (62 failed) | 0/0/0 (0) |
| nc-default-into | pq-tuned-zstd3 | — | FAIL (62 failed) | 0/0/0 (0) |
| nc-default-into | vx-compact | — | FAIL (62 failed) | 0/0/0 (0) |
| nc-default-into | vx-default | 0.610 [0.487, 0.807] | LOSS | 2/27/2 (2) |
| nc-default-scol | pco-zstd | — | FAIL (62 failed) | 0/0/0 (0) |
| nc-default-scol | pq-tuned-zstd22 | — | FAIL (62 failed) | 0/0/0 (0) |
| nc-default-scol | pq-tuned-zstd3 | — | FAIL (62 failed) | 0/0/0 (0) |
| nc-default-scol | vx-compact | — | FAIL (62 failed) | 0/0/0 (0) |
| nc-default-scol | vx-default | — | FAIL (62 failed) | 0/0/0 (0) |
| nc-default-view | pco-zstd | — | FAIL (62 failed) | 0/0/0 (0) |
| nc-default-view | pq-tuned-zstd22 | — | FAIL (62 failed) | 0/0/0 (0) |
| nc-default-view | pq-tuned-zstd3 | — | FAIL (62 failed) | 0/0/0 (0) |
| nc-default-view | vx-compact | — | FAIL (62 failed) | 0/0/0 (0) |
| nc-default-view | vx-default | — | FAIL (62 failed) | 0/0/0 (0) |
| nc-fast | pco-zstd | — | FAIL (62 failed) | 0/0/0 (0) |
| nc-fast | pq-tuned-zstd22 | — | FAIL (62 failed) | 0/0/0 (0) |
| nc-fast | pq-tuned-zstd3 | — | FAIL (62 failed) | 0/0/0 (0) |
| nc-fast | vx-compact | — | FAIL (62 failed) | 0/0/0 (0) |
| nc-fast | vx-default | — | FAIL (62 failed) | 0/0/0 (0) |
| nc-fast-into | pco-zstd | — | FAIL (62 failed) | 0/0/0 (0) |
| nc-fast-into | pq-tuned-zstd22 | — | FAIL (62 failed) | 0/0/0 (0) |
| nc-fast-into | pq-tuned-zstd3 | — | FAIL (62 failed) | 0/0/0 (0) |
| nc-fast-into | vx-compact | — | FAIL (62 failed) | 0/0/0 (0) |
| nc-fast-into | vx-default | — | FAIL (62 failed) | 0/0/0 (0) |
| nc-fast-scol | pco-zstd | — | FAIL (62 failed) | 0/0/0 (0) |
| nc-fast-scol | pq-tuned-zstd22 | — | FAIL (62 failed) | 0/0/0 (0) |
| nc-fast-scol | pq-tuned-zstd3 | — | FAIL (62 failed) | 0/0/0 (0) |
| nc-fast-scol | vx-compact | — | FAIL (62 failed) | 0/0/0 (0) |
| nc-fast-scol | vx-default | — | FAIL (62 failed) | 0/0/0 (0) |
| nc-fast-view | pco-zstd | — | FAIL (62 failed) | 0/0/0 (0) |
| nc-fast-view | pq-tuned-zstd22 | — | FAIL (62 failed) | 0/0/0 (0) |
| nc-fast-view | pq-tuned-zstd3 | — | FAIL (62 failed) | 0/0/0 (0) |
| nc-fast-view | vx-compact | — | FAIL (62 failed) | 0/0/0 (0) |
| nc-fast-view | vx-default | — | FAIL (62 failed) | 0/0/0 (0) |

## Decode output not fully materialized

None.

## Failed cells

