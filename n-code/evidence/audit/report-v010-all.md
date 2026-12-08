# NeonCode audit report: set B (v010-all)

Instances: c7i-a, c7i-b. Bootstrap: 10000 resamples, seed 1. Ratios > 1 favour NeonCode. Aggregate verdict must hold on every instance.

## Claims

- **C1: FAIL** — ["WIN", "FAIL", "WIN"]
- **C2: FAIL** — ["WIN", "FAIL", "FAIL"]
- **C2-api-reuse: FAIL** — ["WIN", "FAIL", "FAIL"]
- **C3: PASS** — ["WIN", "WIN", "WIN"]
- **C4: FAIL** — ["30/31 tables", "FAIL"]
- **C8: INCOMPLETE** — {"vx-default": "nc-fast-view", "vx-compact": "none", "pq-tuned-zstd3": "none", "pq-tuned-zstd22": "none", "pco-zstd": "none", "_notRun": ["openzl-default", "openzl-max"]}
- **C5: FAIL** — {"fast": {"R_A": 1.1809982656820914, "R_B": 1.2399679002888764, "pass": true}, "default": {"R_A": 0.6822148969398427, "R_B": 0.8049413911431045, "pass": false}, "deep": {"R_A": 0.5345721480466586, "R_B": 0.6776901935078762, "pass": false}}

## size

| NeonCode line | competitor | geomean [95% CI] (c7i-a) | aggregate | W/L/T (incons.) |
|---|---|---|---|---|
| nc-fast | pco-zstd | 0.811 [0.711, 0.916] | LOSS | 11/20/1 (0) |
| nc-fast | pq-tuned-zstd22 | 0.993 [0.850, 1.172] | TIE | 15/16/1 (0) |
| nc-fast | pq-tuned-zstd3 | 1.053 [0.906, 1.228] | TIE | 17/14/1 (0) |
| nc-fast | vx-compact | 0.806 [0.689, 0.943] | LOSS | 9/22/1 (0) |
| nc-fast | vx-default | 1.382 [1.203, 1.605] | WIN | 24/8/0 (0) |
| nc-default | pco-zstd | 1.249 [1.124, 1.393] | WIN | 25/7/0 (0) |
| nc-default | pq-tuned-zstd22 | 1.530 [1.374, 1.696] | WIN | 29/3/0 (0) |
| nc-default | pq-tuned-zstd3 | 1.622 [1.463, 1.801] | WIN | 31/1/0 (0) |
| nc-default | vx-compact | 1.242 [1.102, 1.408] | WIN | 24/8/0 (0) |
| nc-default | vx-default | 2.128 [1.874, 2.426] | WIN | 32/0/0 (0) |
| nc-deep | pco-zstd | 1.533 [1.369, 1.721] | FAIL (2 failed) | 30/1/0 (0) |
| nc-deep | pq-tuned-zstd22 | 1.817 [1.643, 1.986] | FAIL (2 failed) | 30/1/0 (0) |
| nc-deep | pq-tuned-zstd3 | 1.930 [1.745, 2.113] | FAIL (2 failed) | 30/1/0 (0) |
| nc-deep | vx-compact | 1.476 [1.298, 1.664] | FAIL (2 failed) | 30/1/0 (0) |
| nc-deep | vx-default | 2.518 [2.202, 2.879] | FAIL (2 failed) | 31/0/0 (0) |

## encode (cold)

| NeonCode line | competitor | geomean [95% CI] (c7i-a) | aggregate | W/L/T (incons.) |
|---|---|---|---|---|
| nc-deep | pco-zstd | 0.128 [0.096, 0.164] | FAIL (2 failed) | 0/31/0 (0) |
| nc-deep | pq-tuned-zstd22 | 0.711 [0.471, 1.050] | FAIL (2 failed) | 13/18/0 (0) |
| nc-deep | pq-tuned-zstd3 | 0.059 [0.044, 0.078] | FAIL (2 failed) | 0/31/0 (0) |
| nc-deep | vx-compact | 0.189 [0.161, 0.222] | FAIL (2 failed) | 0/31/0 (0) |
| nc-deep | vx-default | 0.130 [0.110, 0.155] | FAIL (2 failed) | 0/31/0 (0) |
| nc-default | pco-zstd | 2.569 [1.769, 3.388] | FAIL (2 failed) | 29/2/0 (0) |
| nc-default | pq-tuned-zstd22 | 14.236 [9.088, 20.859] | FAIL (2 failed) | 29/2/0 (0) |
| nc-default | pq-tuned-zstd3 | 1.175 [0.838, 1.571] | FAIL (2 failed) | 22/6/3 (3) |
| nc-default | vx-compact | 3.790 [3.148, 4.491] | FAIL (2 failed) | 30/1/0 (0) |
| nc-default | vx-default | 2.598 [2.094, 3.144] | FAIL (2 failed) | 29/2/0 (0) |
| nc-fast | pco-zstd | 5.393 [4.687, 6.129] | WIN | 32/0/0 (0) |
| nc-fast | pq-tuned-zstd22 | 28.929 [22.398, 37.762] | WIN | 32/0/0 (0) |
| nc-fast | pq-tuned-zstd3 | 2.515 [2.108, 3.053] | WIN | 32/0/0 (0) |
| nc-fast | vx-compact | 8.735 [6.724, 12.229] | WIN | 32/0/0 (0) |
| nc-fast | vx-default | 6.031 [4.800, 8.289] | WIN | 32/0/0 (0) |

## encode (warm)

| NeonCode line | competitor | geomean [95% CI] (c7i-a) | aggregate | W/L/T (incons.) |
|---|---|---|---|---|
| nc-deep | pco-zstd | — | FAIL (64 failed) | 0/0/0 (0) |
| nc-deep | pq-tuned-zstd22 | — | FAIL (64 failed) | 0/0/0 (0) |
| nc-deep | pq-tuned-zstd3 | — | FAIL (64 failed) | 0/0/0 (0) |
| nc-deep | vx-compact | — | FAIL (64 failed) | 0/0/0 (0) |
| nc-deep | vx-default | — | FAIL (64 failed) | 0/0/0 (0) |
| nc-default | pco-zstd | — | FAIL (64 failed) | 0/0/0 (0) |
| nc-default | pq-tuned-zstd22 | — | FAIL (64 failed) | 0/0/0 (0) |
| nc-default | pq-tuned-zstd3 | — | FAIL (64 failed) | 0/0/0 (0) |
| nc-default | vx-compact | — | FAIL (64 failed) | 0/0/0 (0) |
| nc-default | vx-default | 2.353 [1.930, 2.840] | FAIL (2 failed) | 29/2/0 (0) |
| nc-fast | pco-zstd | — | FAIL (64 failed) | 0/0/0 (0) |
| nc-fast | pq-tuned-zstd22 | — | FAIL (64 failed) | 0/0/0 (0) |
| nc-fast | pq-tuned-zstd3 | — | FAIL (64 failed) | 0/0/0 (0) |
| nc-fast | vx-compact | — | FAIL (64 failed) | 0/0/0 (0) |
| nc-fast | vx-default | — | FAIL (64 failed) | 0/0/0 (0) |

## decode (cold)

| NeonCode line | competitor | geomean [95% CI] (c7i-a) | aggregate | W/L/T (incons.) |
|---|---|---|---|---|
| nc-deep | pco-zstd | 0.266 [0.241, 0.294] | FAIL (2 failed) | 0/31/0 (0) |
| nc-deep | pq-tuned-zstd22 | 0.329 [0.284, 0.393] | FAIL (2 failed) | 1/30/0 (0) |
| nc-deep | pq-tuned-zstd3 | 0.321 [0.278, 0.384] | FAIL (2 failed) | 1/30/0 (0) |
| nc-deep | vx-compact | 0.345 [0.296, 0.415] | FAIL (2 failed) | 1/30/0 (0) |
| nc-deep | vx-default | 0.210 [0.177, 0.263] | FAIL (2 failed) | 1/30/0 (0) |
| nc-default | pco-zstd | 1.016 [0.930, 1.131] | TIE | 11/17/4 (4) |
| nc-default | pq-tuned-zstd22 | 1.319 [1.091, 1.680] | WIN | 19/9/4 (4) |
| nc-default | pq-tuned-zstd3 | 1.286 [1.068, 1.637] | WIN | 19/11/2 (1) |
| nc-default | vx-compact | 1.400 [1.137, 1.822] | WIN | 23/8/1 (1) |
| nc-default | vx-default | 0.866 [0.688, 1.193] | TIE | 4/27/1 (1) |
| nc-default-into | pco-zstd | 1.782 [1.550, 2.093] | WIN | 30/1/1 (1) |
| nc-default-into | pq-tuned-zstd22 | 2.312 [1.855, 3.069] | WIN | 32/0/0 (0) |
| nc-default-into | pq-tuned-zstd3 | 2.255 [1.823, 2.979] | WIN | 32/0/0 (0) |
| nc-default-into | vx-compact | 2.454 [1.936, 3.349] | WIN | 31/1/0 (0) |
| nc-default-into | vx-default | 1.519 [1.157, 2.155] | WIN | 24/7/1 (1) |
| nc-default-scol | pco-zstd | 1.028 [0.932, 1.160] | TIE | 10/17/5 (4) |
| nc-default-scol | pq-tuned-zstd22 | 1.334 [1.091, 1.712] | WIN | 19/12/1 (1) |
| nc-default-scol | pq-tuned-zstd3 | 1.301 [1.068, 1.686] | WIN | 19/12/1 (1) |
| nc-default-scol | vx-compact | 1.416 [1.137, 1.889] | WIN | 22/8/2 (2) |
| nc-default-scol | vx-default | 0.876 [0.688, 1.208] | TIE | 4/27/1 (1) |
| nc-default-view | pco-zstd | 0.534 [0.486, 0.596] | LOSS | 1/31/0 (0) |
| nc-default-view | pq-tuned-zstd22 | 0.692 [0.564, 0.887] | LOSS | 6/26/0 (0) |
| nc-default-view | pq-tuned-zstd3 | 0.675 [0.554, 0.866] | LOSS | 4/26/2 (1) |
| nc-default-view | vx-compact | 0.735 [0.597, 0.965] | LOSS | 4/28/0 (0) |
| nc-default-view | vx-default | 0.455 [0.359, 0.620] | LOSS | 3/29/0 (0) |
| nc-fast | pco-zstd | 1.574 [1.462, 1.712] | WIN | 32/0/0 (0) |
| nc-fast | pq-tuned-zstd22 | 2.042 [1.717, 2.531] | WIN | 32/0/0 (0) |
| nc-fast | pq-tuned-zstd3 | 1.992 [1.676, 2.468] | WIN | 32/0/0 (0) |
| nc-fast | vx-compact | 2.168 [1.797, 2.754] | WIN | 32/0/0 (0) |
| nc-fast | vx-default | 1.342 [1.090, 1.761] | WIN | 26/4/2 (2) |
| nc-fast-into | pco-zstd | 4.216 [3.703, 4.804] | WIN | 32/0/0 (0) |
| nc-fast-into | pq-tuned-zstd22 | 5.470 [4.472, 6.970] | WIN | 32/0/0 (0) |
| nc-fast-into | pq-tuned-zstd3 | 5.335 [4.376, 6.772] | WIN | 32/0/0 (0) |
| nc-fast-into | vx-compact | 5.806 [4.695, 7.586] | WIN | 32/0/0 (0) |
| nc-fast-into | vx-default | 3.593 [2.833, 4.849] | WIN | 32/0/0 (0) |
| nc-fast-scol | pco-zstd | 1.593 [1.470, 1.753] | WIN | 32/0/0 (0) |
| nc-fast-scol | pq-tuned-zstd22 | 2.067 [1.723, 2.620] | WIN | 32/0/0 (0) |
| nc-fast-scol | pq-tuned-zstd3 | 2.016 [1.690, 2.536] | WIN | 32/0/0 (0) |
| nc-fast-scol | vx-compact | 2.194 [1.804, 2.817] | WIN | 32/0/0 (0) |
| nc-fast-scol | vx-default | 1.358 [1.092, 1.807] | WIN | 27/4/1 (1) |
| nc-fast-view | pco-zstd | 1.462 [1.346, 1.598] | WIN | 32/0/0 (0) |
| nc-fast-view | pq-tuned-zstd22 | 1.897 [1.582, 2.371] | WIN | 32/0/0 (0) |
| nc-fast-view | pq-tuned-zstd3 | 1.850 [1.546, 2.310] | WIN | 32/0/0 (0) |
| nc-fast-view | vx-compact | 2.013 [1.670, 2.573] | WIN | 31/0/1 (1) |
| nc-fast-view | vx-default | 1.246 [1.010, 1.638] | WIN | 18/9/5 (5) |

## decode (warm)

| NeonCode line | competitor | geomean [95% CI] (c7i-a) | aggregate | W/L/T (incons.) |
|---|---|---|---|---|
| nc-deep | pco-zstd | — | FAIL (64 failed) | 0/0/0 (0) |
| nc-deep | pq-tuned-zstd22 | — | FAIL (64 failed) | 0/0/0 (0) |
| nc-deep | pq-tuned-zstd3 | — | FAIL (64 failed) | 0/0/0 (0) |
| nc-deep | vx-compact | — | FAIL (64 failed) | 0/0/0 (0) |
| nc-deep | vx-default | — | FAIL (64 failed) | 0/0/0 (0) |
| nc-default | pco-zstd | — | FAIL (64 failed) | 0/0/0 (0) |
| nc-default | pq-tuned-zstd22 | — | FAIL (64 failed) | 0/0/0 (0) |
| nc-default | pq-tuned-zstd3 | — | FAIL (64 failed) | 0/0/0 (0) |
| nc-default | vx-compact | — | FAIL (64 failed) | 0/0/0 (0) |
| nc-default | vx-default | 0.633 [0.505, 0.828] | FAIL (2 failed) | 2/26/3 (2) |
| nc-default-into | pco-zstd | — | FAIL (64 failed) | 0/0/0 (0) |
| nc-default-into | pq-tuned-zstd22 | — | FAIL (64 failed) | 0/0/0 (0) |
| nc-default-into | pq-tuned-zstd3 | — | FAIL (64 failed) | 0/0/0 (0) |
| nc-default-into | vx-compact | — | FAIL (64 failed) | 0/0/0 (0) |
| nc-default-into | vx-default | 0.637 [0.506, 0.845] | FAIL (2 failed) | 2/26/3 (3) |
| nc-default-scol | pco-zstd | — | FAIL (64 failed) | 0/0/0 (0) |
| nc-default-scol | pq-tuned-zstd22 | — | FAIL (64 failed) | 0/0/0 (0) |
| nc-default-scol | pq-tuned-zstd3 | — | FAIL (64 failed) | 0/0/0 (0) |
| nc-default-scol | vx-compact | — | FAIL (64 failed) | 0/0/0 (0) |
| nc-default-scol | vx-default | — | FAIL (64 failed) | 0/0/0 (0) |
| nc-default-view | pco-zstd | — | FAIL (64 failed) | 0/0/0 (0) |
| nc-default-view | pq-tuned-zstd22 | — | FAIL (64 failed) | 0/0/0 (0) |
| nc-default-view | pq-tuned-zstd3 | — | FAIL (64 failed) | 0/0/0 (0) |
| nc-default-view | vx-compact | — | FAIL (64 failed) | 0/0/0 (0) |
| nc-default-view | vx-default | — | FAIL (64 failed) | 0/0/0 (0) |
| nc-fast | pco-zstd | — | FAIL (64 failed) | 0/0/0 (0) |
| nc-fast | pq-tuned-zstd22 | — | FAIL (64 failed) | 0/0/0 (0) |
| nc-fast | pq-tuned-zstd3 | — | FAIL (64 failed) | 0/0/0 (0) |
| nc-fast | vx-compact | — | FAIL (64 failed) | 0/0/0 (0) |
| nc-fast | vx-default | — | FAIL (64 failed) | 0/0/0 (0) |
| nc-fast-into | pco-zstd | — | FAIL (64 failed) | 0/0/0 (0) |
| nc-fast-into | pq-tuned-zstd22 | — | FAIL (64 failed) | 0/0/0 (0) |
| nc-fast-into | pq-tuned-zstd3 | — | FAIL (64 failed) | 0/0/0 (0) |
| nc-fast-into | vx-compact | — | FAIL (64 failed) | 0/0/0 (0) |
| nc-fast-into | vx-default | — | FAIL (64 failed) | 0/0/0 (0) |
| nc-fast-scol | pco-zstd | — | FAIL (64 failed) | 0/0/0 (0) |
| nc-fast-scol | pq-tuned-zstd22 | — | FAIL (64 failed) | 0/0/0 (0) |
| nc-fast-scol | pq-tuned-zstd3 | — | FAIL (64 failed) | 0/0/0 (0) |
| nc-fast-scol | vx-compact | — | FAIL (64 failed) | 0/0/0 (0) |
| nc-fast-scol | vx-default | — | FAIL (64 failed) | 0/0/0 (0) |
| nc-fast-view | pco-zstd | — | FAIL (64 failed) | 0/0/0 (0) |
| nc-fast-view | pq-tuned-zstd22 | — | FAIL (64 failed) | 0/0/0 (0) |
| nc-fast-view | pq-tuned-zstd3 | — | FAIL (64 failed) | 0/0/0 (0) |
| nc-fast-view | vx-compact | — | FAIL (64 failed) | 0/0/0 (0) |
| nc-fast-view | vx-default | — | FAIL (64 failed) | 0/0/0 (0) |

## Decode output not fully materialized

None.

## Failed cells

- c7i-a B21_BSL_026/nc-default/encode/cold: harness exit timeout
- c7i-b B21_BSL_026/nc-default/encode/cold: harness exit timeout
