# NeonCode audit report: set B (v010-no21)

Instances: c7i-a, c7i-b. Bootstrap: 10000 resamples, seed 1. Ratios > 1 favour NeonCode. Aggregate verdict must hold on every instance.

## Claims

- **C1: PASS** — ["WIN", "WIN", "WIN"]
- **C2: FAIL** — ["WIN", "WIN", "LOSS"]
- **C2-api-reuse: FAIL** — ["WIN", "WIN", "LOSS"]
- **C3: FAIL** — ["WIN", "WIN", "INCONSISTENT"]
- **C4: PASS** — ["30/31 tables", "WIN"]
- **C8: INCOMPLETE** — {"vx-default": "nc-fast", "vx-compact": "nc-default", "pq-tuned-zstd3": "none", "pq-tuned-zstd22": "nc-default", "pco-zstd": "none", "_notRun": ["openzl-default", "openzl-max"]}
- **C5: FAIL** — {"fast": {"R_A": 1.1809982656820914, "R_B": 1.2946260941801593, "pass": true}, "default": {"R_A": 0.6822148969398427, "R_B": 0.8274039680649615, "pass": false}, "deep": {"R_A": 0.5345721480466586, "R_B": 0.6776901935078762, "pass": false}}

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
| nc-default | vx-default | 2.063 [1.838, 2.314] | WIN | 31/0/0 (0) |
| nc-deep | pco-zstd | 1.533 [1.370, 1.717] | WIN | 30/1/0 (0) |
| nc-deep | pq-tuned-zstd22 | 1.817 [1.643, 1.988] | WIN | 30/1/0 (0) |
| nc-deep | pq-tuned-zstd3 | 1.930 [1.742, 2.113] | WIN | 30/1/0 (0) |
| nc-deep | vx-compact | 1.476 [1.300, 1.671] | WIN | 30/1/0 (0) |
| nc-deep | vx-default | 2.518 [2.205, 2.878] | WIN | 31/0/0 (0) |

## encode (cold)

| NeonCode line | competitor | geomean [95% CI] (c7i-a) | aggregate | W/L/T (incons.) |
|---|---|---|---|---|
| nc-deep | pco-zstd | 0.128 [0.096, 0.164] | LOSS | 0/31/0 (0) |
| nc-deep | pq-tuned-zstd22 | 0.711 [0.480, 1.054] | TIE | 13/18/0 (0) |
| nc-deep | pq-tuned-zstd3 | 0.059 [0.044, 0.078] | LOSS | 0/31/0 (0) |
| nc-deep | vx-compact | 0.189 [0.162, 0.222] | LOSS | 0/31/0 (0) |
| nc-deep | vx-default | 0.130 [0.110, 0.155] | LOSS | 0/31/0 (0) |
| nc-default | pco-zstd | 2.569 [1.771, 3.372] | WIN | 29/2/0 (0) |
| nc-default | pq-tuned-zstd22 | 14.236 [9.148, 21.038] | WIN | 29/2/0 (0) |
| nc-default | pq-tuned-zstd3 | 1.175 [0.840, 1.562] | TIE | 22/6/3 (3) |
| nc-default | vx-compact | 3.790 [3.146, 4.494] | WIN | 30/1/0 (0) |
| nc-default | vx-default | 2.598 [2.101, 3.165] | WIN | 29/2/0 (0) |
| nc-fast | pco-zstd | 5.258 [4.576, 5.945] | WIN | 31/0/0 (0) |
| nc-fast | pq-tuned-zstd22 | 29.133 [22.301, 38.113] | WIN | 31/0/0 (0) |
| nc-fast | pq-tuned-zstd3 | 2.405 [2.043, 2.883] | WIN | 31/0/0 (0) |
| nc-fast | vx-compact | 7.756 [6.431, 9.489] | WIN | 31/0/0 (0) |
| nc-fast | vx-default | 5.317 [4.646, 6.132] | WIN | 31/0/0 (0) |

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
| nc-default | vx-default | 2.353 [1.917, 2.831] | WIN | 29/2/0 (0) |
| nc-fast | pco-zstd | — | FAIL (62 failed) | 0/0/0 (0) |
| nc-fast | pq-tuned-zstd22 | — | FAIL (62 failed) | 0/0/0 (0) |
| nc-fast | pq-tuned-zstd3 | — | FAIL (62 failed) | 0/0/0 (0) |
| nc-fast | vx-compact | — | FAIL (62 failed) | 0/0/0 (0) |
| nc-fast | vx-default | — | FAIL (62 failed) | 0/0/0 (0) |

## decode (cold)

| NeonCode line | competitor | geomean [95% CI] (c7i-a) | aggregate | W/L/T (incons.) |
|---|---|---|---|---|
| nc-deep | pco-zstd | 0.266 [0.241, 0.294] | LOSS | 0/31/0 (0) |
| nc-deep | pq-tuned-zstd22 | 0.329 [0.284, 0.396] | LOSS | 1/30/0 (0) |
| nc-deep | pq-tuned-zstd3 | 0.321 [0.277, 0.386] | LOSS | 1/30/0 (0) |
| nc-deep | vx-compact | 0.345 [0.295, 0.415] | LOSS | 1/30/0 (0) |
| nc-deep | vx-default | 0.210 [0.177, 0.262] | LOSS | 1/30/0 (0) |
| nc-default | pco-zstd | 0.980 [0.916, 1.059] | TIE | 10/17/4 (4) |
| nc-default | pq-tuned-zstd22 | 1.212 [1.062, 1.442] | WIN | 18/9/4 (4) |
| nc-default | pq-tuned-zstd3 | 1.183 [1.041, 1.392] | WIN | 18/11/2 (1) |
| nc-default | vx-compact | 1.272 [1.100, 1.514] | WIN | 22/8/1 (1) |
| nc-default | vx-default | 0.775 [0.666, 0.944] | LOSS | 3/27/1 (1) |
| nc-default-into | pco-zstd | 1.691 [1.517, 1.895] | WIN | 29/1/1 (1) |
| nc-default-into | pq-tuned-zstd22 | 2.091 [1.800, 2.509] | WIN | 31/0/0 (0) |
| nc-default-into | pq-tuned-zstd3 | 2.041 [1.762, 2.456] | WIN | 31/0/0 (0) |
| nc-default-into | vx-compact | 2.194 [1.863, 2.638] | WIN | 30/1/0 (0) |
| nc-default-into | vx-default | 1.337 [1.113, 1.670] | WIN | 23/7/1 (1) |
| nc-default-scol | pco-zstd | 0.984 [0.915, 1.067] | TIE | 9/17/5 (4) |
| nc-default-scol | pq-tuned-zstd22 | 1.218 [1.067, 1.445] | WIN | 18/12/1 (1) |
| nc-default-scol | pq-tuned-zstd3 | 1.188 [1.039, 1.415] | WIN | 18/12/1 (1) |
| nc-default-scol | vx-compact | 1.277 [1.103, 1.513] | WIN | 21/8/2 (2) |
| nc-default-scol | vx-default | 0.779 [0.667, 0.952] | LOSS | 3/27/1 (1) |
| nc-default-view | pco-zstd | 0.514 [0.479, 0.558] | LOSS | 0/31/0 (0) |
| nc-default-view | pq-tuned-zstd22 | 0.636 [0.549, 0.759] | LOSS | 5/26/0 (0) |
| nc-default-view | pq-tuned-zstd3 | 0.621 [0.535, 0.740] | LOSS | 3/26/2 (1) |
| nc-default-view | vx-compact | 0.667 [0.579, 0.794] | LOSS | 3/28/0 (0) |
| nc-default-view | vx-default | 0.407 [0.351, 0.496] | LOSS | 2/29/0 (0) |
| nc-fast | pco-zstd | 1.539 [1.444, 1.650] | WIN | 31/0/0 (0) |
| nc-fast | pq-tuned-zstd22 | 1.903 [1.667, 2.243] | WIN | 31/0/0 (0) |
| nc-fast | pq-tuned-zstd3 | 1.857 [1.632, 2.179] | WIN | 31/0/0 (0) |
| nc-fast | vx-compact | 1.997 [1.739, 2.343] | WIN | 31/0/0 (0) |
| nc-fast | vx-default | 1.217 [1.064, 1.450] | WIN | 25/4/2 (2) |
| nc-fast-into | pco-zstd | 4.091 [3.622, 4.597] | WIN | 31/0/0 (0) |
| nc-fast-into | pq-tuned-zstd22 | 5.060 [4.293, 6.048] | WIN | 31/0/0 (0) |
| nc-fast-into | pq-tuned-zstd3 | 4.939 [4.224, 5.869] | WIN | 31/0/0 (0) |
| nc-fast-into | vx-compact | 5.309 [4.496, 6.332] | WIN | 31/0/0 (0) |
| nc-fast-into | vx-default | 3.236 [2.723, 3.950] | WIN | 31/0/0 (0) |
| nc-fast-scol | pco-zstd | 1.546 [1.447, 1.664] | WIN | 31/0/0 (0) |
| nc-fast-scol | pq-tuned-zstd22 | 1.913 [1.671, 2.256] | WIN | 31/0/0 (0) |
| nc-fast-scol | pq-tuned-zstd3 | 1.867 [1.637, 2.199] | WIN | 31/0/0 (0) |
| nc-fast-scol | vx-compact | 2.007 [1.742, 2.373] | WIN | 31/0/0 (0) |
| nc-fast-scol | vx-default | 1.223 [1.067, 1.465] | WIN | 26/4/1 (1) |
| nc-fast-view | pco-zstd | 1.428 [1.329, 1.542] | WIN | 31/0/0 (0) |
| nc-fast-view | pq-tuned-zstd22 | 1.766 [1.533, 2.086] | WIN | 31/0/0 (0) |
| nc-fast-view | pq-tuned-zstd3 | 1.723 [1.500, 2.029] | WIN | 31/0/0 (0) |
| nc-fast-view | vx-compact | 1.852 [1.617, 2.181] | WIN | 30/0/1 (1) |
| nc-fast-view | vx-default | 1.129 [0.987, 1.356] | INCONSISTENT | 17/9/5 (5) |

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
| nc-default | vx-default | 0.633 [0.507, 0.834] | LOSS | 2/26/3 (2) |
| nc-default-into | pco-zstd | — | FAIL (62 failed) | 0/0/0 (0) |
| nc-default-into | pq-tuned-zstd22 | — | FAIL (62 failed) | 0/0/0 (0) |
| nc-default-into | pq-tuned-zstd3 | — | FAIL (62 failed) | 0/0/0 (0) |
| nc-default-into | vx-compact | — | FAIL (62 failed) | 0/0/0 (0) |
| nc-default-into | vx-default | 0.637 [0.508, 0.840] | LOSS | 2/26/3 (3) |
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

