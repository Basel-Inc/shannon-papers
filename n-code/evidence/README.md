# Benchmark evidence for N-CODE (BL-SH-002)

The [preprint](../BL-SH-002-preprint.pdf) reports two rounds of measurement on AWS EC2 `c7i.4xlarge` over the same 32 frozen tables (Set B, 24.70 GB raw). The first round is the independent audit of v0.1.0 and of the hardened build that followed it. The second is the v0.2.0-rc1 run that produced the results in Section V. This directory holds the measurements from both rounds. It does not contain N-Code.

| Result in the paper | Evidence |
| --- | --- |
| Table II, the Set B corpus | [Corpus manifest](corpus/set-b-manifest.json) |
| Tables III, VII and VIII; Figures 2, 4 and 5 | [Set B summary](results/set-b-summary.json) |
| Table IV, pairwise ratios | [Scorecard](results/set-b-scorecard.md), section 2 |
| Table V and Figure 3; the FastLanes and C3 columns of Table VIII | [Cross-column summary](results/cross-column-summary.json) |
| Table VI, audit verdicts before and after | [Audit reports](audit/) and [scorecard](results/set-b-scorecard.md), section 5 |
| Section VI-B, hostile inputs | [Replay outcomes](audit/hostile-input-replay.json) |
| Section VI-B, determinism across CPU architectures | [Digests](audit/determinism/) |

## Names used in the records

NeonCode is the development name of N-Code, and the audit reports keep it. Codec lines that start with `nc-` are N-Code profiles. A suffix names the decode target: none for a newly allocated Arrow table, `-view` for Arrow `Utf8View` strings, `-scol` for a newly allocated SCOL v1 buffer, and `-into` for a buffer reused across calls. The baselines are `vx-` (Vortex 0.96.0), `pq-tuned-zstd3` and `pq-tuned-zstd22` (Apache Parquet), `pco-zstd` (Pcodec with Zstandard) and `openzl-` (OpenZL).

## Checking a result

**Corpus.** Set B is drawn from Basel Silver, the Silver layer of Basel Lake, a public repository of vetted tabular datasets curated by Basel Labs at `s3://basel-lake/basel-Public/`. The manifest lists each table's identifier, domain, row and column counts, and the size and SHA-256 digest of the canonical SCOL v1 buffer that every codec was given.

**Section V results.** The summary holds the single-core, warm and eight-core aggregates and one row per table. The aggregate size, and the size ratios and win counts against Vortex and OpenZL Max, can be recomputed from those rows. The cross-column summary holds one row per table for N-Code, FastLanes 2025 and C3, the pinned upstream revisions, and the diagnosis of each cell that the two formats did not complete. Per-table results for Parquet, `pco-zstd` and OpenZL Default are not in this archive. For those baselines it holds the aggregates in the summary and the pairwise ratios in the scorecard.

**Audit.** The three reports give the pre-registered claim verdicts with bootstrap confidence intervals, for v0.1.0 on all 32 tables and for v0.1.0 and the hardened build on the 31 tables without `B21_BSL_026`. The [cell records](audit/cells/) contain the 2,658 measurements behind them, one JSONL file per instance and pass. Each row identifies the instance, build, table, codec and phase. It records the raw and compressed sizes, every timing sample, the page-fault counts, and whether the decoded output matched the input. Fourteen rows record cells that did not complete; all concern `B21_BSL_026`, which v0.1.0 did not encode within the time limit and which was left out of the hardened-build passes.

The replay file counts the outcome of each of the 1,659 saved hostile streams for v0.1.0, v0.1.0 under AddressSanitizer, and the hardened build. The determinism files hold per-case digests of the compressed output of all three profiles on Intel Sapphire Rapids, AMD Zen 4 and AWS Graviton4. The combined digests are identical across the three.

## What is not here

The N-Code implementation, the benchmark harness and competitor drivers, and the per-cell outputs of the v0.2.0-rc1 run are held by Basel Labs pending a release decision (Section VI-C of the preprint). The saved hostile streams, and the object keys and column names of the corpus tables, are also not in this archive.

From this directory, run `sha256sum -c SHA256SUMS.txt` to check the PDF and evidence files.
