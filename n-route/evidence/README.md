# Benchmark evidence for N-ROUTE (BL-SH-001)

The five studies in Sections IV and V of the [preprint](../BL-SH-001-preprint.pdf) contain 20,284 fixed-budget solver evaluations. Each link below opens the independent verification report. The corresponding study directory contains the underlying JSONL records, an extract of the experiment manifest and, where produced, CSV summaries.

| Study | Result in the paper | Evaluations |
| --- | --- | ---: |
| [1](studies/paper_study1_xeon/analysis/summary_report.md) | Component ablations and physical-core scaling | 5,736 |
| [2](studies/paper_study2_xeon/analysis/summary_report.md) | Short-budget comparisons across 356 instances, including the GH holdout | 7,832 |
| [3a](studies/paper_study3a_xeon/analysis/summary_report.md) | Fixed budgets through 10 seconds on the 116 canonical instances | 2,204 |
| [3b](studies/paper_study3b_xeon/analysis/summary_report.md) | Extended 30- and 60-second comparisons | 512 |
| [4](studies/paper_study4_xeon/analysis/summary_report.md) | Five-seed robustness | 4,000 |

## Checking a measurement

Each JSONL row identifies the solver, instance, seed and requested budget. It records the measured wall time, feasibility verdict, exported routes, and reference distance and fleet size. Match the row's `name` to a text file in the [benchmark inputs](instances.zip). The archive contains each of the 56 Solomon and 300 Gehring–Homberger instances once. Canonical GH runs use the same coordinates as the corresponding instances in the full suite.

The coordinates came from the NeonRoute benchmark cache and the official SINTEF Gehring–Homberger archives. All 60 GH instances present in both sources matched byte for byte. The independent verifier replayed all 20,284 records at zero tolerance and agreed with the recorded feasibility verdicts. The manifests preserve the timestamps, toolchain, affinity settings and binary identifiers from each cloud run. [SINTEF benchmark catalog](https://www.sintef.no/projectweb/top/vrptw/)

## Supporting checks

Section V also cites earlier cloud comparisons with [OR-Tools and PyVRP](pre-study/ortools-and-pyvrp-ceil.txt), [HGS, PyVRP and VROOM](pre-study/hgs-pyvrp-and-vroom.txt), and a [rounding sensitivity check](pre-study/rounding-comparison.txt). The [host determinism check](pre-study/host-determinism.txt) records the 30 repeated solves described in Section IV. The [Shannon run summary](development-run.json) gives the original development run identifier, verified candidate count and final journal hash for Section VI.

From this directory, run `sha256sum -c SHA256SUMS.txt` to check the PDF and evidence files.
