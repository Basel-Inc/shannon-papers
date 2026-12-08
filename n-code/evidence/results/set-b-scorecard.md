# N-Code v0.2.0-rc1: Set B scorecard (2026-12-06)

Scorecard written after the AWS EC2 run that produced the single-core, warm and eight-core results of BL-SH-002. In this file `nc-` and NeonCode refer to N-Code (NeonCode is its development name).

**Hardware:** `1 × c7i.4xlarge` on-demand (`us-east-1`, Intel Xeon Platinum 8488C Sapphire Rapids, 8 physical cores `0–7` / 16 vCPUs, 32 GiB RAM, Ubuntu 24.04)  
**Corpus:** all 32 frozen Set B Basel Silver tables (`24.70 GB` raw canonical `SCOL v1`, including 137,710-column `B21_BSL_026`)  
**Build:** N-Code v0.2.0-rc1, `-C target-cpu=x86-64-v3`, one Rust harness for every codec (`vortex 0.96.0`, `arrow-rs/parquet 60`, `pco 1`, `OpenZL d456607`)  
**Integrity:** 1,342 / 1,342 cells `ok: true` and byte-for-byte decode verified (0 failures, 0 timeouts, 32/32 exact `1T == 8T` compressed byte match)

---

## 1. Executive Highlights (`1T` Cold, All 32 Set B Tables)

> **`nc-default` wins compression ratio against every tested competitor** — including **Vortex Compact (`1.43×`, 30/32)** and **OpenZL Max L22 (`1.29×`, 27/32)** — while encoding **`4.0×` faster than Vortex Compact**, **`29.6×` faster than OpenZL Max**, and decoding **`1.43×`–`2.60×` faster than Vortex Compact** and **`1.83×`–`3.32×` faster than OpenZL Max**.

| Codec (`1T` cold, core 2) | Geo % raw | Geo Ratio | Total Size (of 24.70 GB) | Geo Encode | Geo Decode |
|---|---:|---:|---:|---:|---:|
| **`nc-default` (Arrow)** | **5.72%** | **17.47×** | **1,476.7 MB** | **554.7 MB/s** | 1,571.6 MB/s |
| **`nc-default-view` (`Utf8View`)** | **5.72%** | **17.47×** | **1,476.7 MB** | **554.7 MB/s** | 1,515.1 MB/s |
| **`nc-default-into` (reused SCOL)** | **5.72%** | **17.47×** | **1,476.7 MB** | **554.7 MB/s** | **2,855.1 MB/s** |
| **`nc-fast` (Arrow)** | 10.12% | 9.88× | 2,594.9 MB | **1,124.9 MB/s** | **2,325.9 MB/s** |
| **`nc-fast-view` (`Utf8View`)** | 10.12% | 9.88× | 2,594.9 MB | **1,124.9 MB/s** | 2,149.6 MB/s |
| **`nc-fast-into` (reused SCOL)** | 10.12% | 9.88× | 2,594.9 MB | **1,124.9 MB/s** | **6,014.3 MB/s** |
| **`nc-deep` (archival, 1 run)** | **5.41%** | **18.50×** | **1,463.1 MB** | 28.8 MB/s | 401.7 MB/s |
| `vx-default` (Vortex Default) | 13.98% | 7.15× | 3,287.3 MB | 198.8 MB/s | 1,797.2 MB/s |
| `vx-compact` (Vortex Compact) | 8.16% | 12.25× | 1,957.1 MB | 137.3 MB/s | 1,097.9 MB/s |
| `pq-tuned-zstd3` (Parquet Zstd-3) | 10.66% | 9.38× | 2,739.2 MB | 474.9 MB/s | 1,197.5 MB/s |
| `pq-tuned-zstd22` (Parquet Zstd-22) | 10.05% | 9.95× | 2,570.1 MB | 40.9 MB/s | 1,164.4 MB/s |
| `pco-zstd` (pcodec + Zstd) | 8.21% | 12.18× | 1,994.9 MB | 217.5 MB/s | 1,506.5 MB/s |
| `openzl-default` (OpenZL L6) | 9.78% | 10.23× | 2,510.8 MB | 170.1 MB/s | 664.2 MB/s |
| `openzl-max` (OpenZL L22, 1 run) | 7.37% | 13.58× | 1,881.2 MB | 18.8 MB/s | 860.5 MB/s |

---

## 2. Pairwise Head-to-Head Ratios (`1T` Cold, All 32 Tables; `>1.00×` favors NeonCode)

### `nc-default` vs Competitors
| vs Competitor | Size (`W/32`) | Encode (`W/32`) | Decode Arrow (`W/32`) | Decode View (`W/32`) | Decode `into` (`W/32`) |
|---|---:|---:|---:|---:|---:|
| **Vortex Default** | **2.44×** (32/32) | **2.79×** (32/32) | 0.87× (4/32) | 0.84× (3/32) | **1.59×** (27/32) |
| **Vortex Compact** | **1.43×** (30/32) | **4.04×** (32/32) | **1.43×** (27/32) | **1.38×** (25/32) | **2.60×** (32/32) |
| **Parquet Zstd-3** | **1.86×** (32/32) | **1.17×** (18/32) | **1.31×** (21/32) | **1.27×** (18/32) | **2.38×** (32/32) |
| **Parquet Zstd-22** | **1.76×** (31/32) | **13.55×** (32/32) | **1.35×** (23/32) | **1.30×** (19/32) | **2.45×** (32/32) |
| **`pco-zstd`** | **1.43×** (30/32) | **2.55×** (30/32) | **1.04×** (15/32) | **1.01×** (9/32) | **1.90×** (32/32) |
| **OpenZL Default (L6)** | **1.71×** (30/32) | **3.26×** (30/32) | **2.37×** (32/32) | **2.28×** (32/32) | **4.30×** (32/32) |
| **OpenZL Max (L22)** | **1.29×** (27/32) | **29.58×** (32/32) | **1.83×** (32/32) | **1.76×** (32/32) | **3.32×** (32/32) |

### `nc-fast` vs Competitors
| vs Competitor | Size (`W/32`) | Encode (`W/32`) | Decode Arrow (`W/32`) | Decode View (`W/32`) | Decode `into` (`W/32`) |
|---|---:|---:|---:|---:|---:|
| **Vortex Default** | **1.38×** (24/32) | **5.66×** (32/32) | **1.29×** (26/32) | **1.20×** (15/32) | **3.35×** (32/32) |
| **Vortex Compact** | 0.81× (10/32) | **8.20×** (32/32) | **2.12×** (32/32) | **1.96×** (31/32) | **5.48×** (32/32) |
| **Parquet Zstd-3** | **1.05×** (17/32) | **2.37×** (32/32) | **1.94×** (32/32) | **1.80×** (32/32) | **5.02×** (32/32) |
| **Parquet Zstd-22** | 0.99× (16/32) | **27.49×** (32/32) | **2.00×** (32/32) | **1.85×** (32/32) | **5.16×** (32/32) |
| **`pco-zstd`** | 0.81× (11/32) | **5.17×** (32/32) | **1.54×** (32/32) | **1.43×** (31/32) | **3.99×** (32/32) |
| **OpenZL Default (L6)** | 0.97× (15/32) | **6.61×** (32/32) | **3.50×** (32/32) | **3.24×** (32/32) | **9.06×** (32/32) |
| **OpenZL Max (L22)** | 0.73× (5/32) | **59.99×** (32/32) | **2.70×** (32/32) | **2.50×** (32/32) | **6.99×** (32/32) |

### `nc-deep` Size vs Competitors (`32/32` tables, 0 lossless errors)
- **2.59×** smaller than Vortex Default (`32/32`) · **1.51×** smaller than Vortex Compact (`31/32`) · **1.97×** smaller than Parquet Zstd-3 (`31/32`) · **1.86×** smaller than Parquet Zstd-22 (`31/32`) · **1.52×** smaller than `pco-zstd` (`31/32`) · **1.81×** smaller than OpenZL Default (`31/32`) · **1.36×** smaller than OpenZL Max (`29/32`).

---

## 3. Warm C2 Pass (`1T`, 31 Non-B21 Tables)

| Codec (warm, core 2) | Geo Encode | Geo Warm Decode | vs `vx-default` Warm Decode |
|---|---:|---:|---:|
| `nc-default` (Arrow) | 705.7 MB/s | 3,069.3 MB/s | 0.67× (up from 0.61×) |
| `nc-default-view` (`Utf8View`) | 705.7 MB/s | 3,092.0 MB/s | 0.67× |
| `nc-default-into` (reused SCOL) | 705.7 MB/s | 3,086.5 MB/s | 0.67× (up from 0.61×) |
| `vx-default` | 293.9 MB/s | 4,597.8 MB/s | 1.00× |

---

## 4. `8T` Multi-Threaded Head-to-Head (8 Physical Cores `0–7`, All 32 Tables)

| Codec (`8T`, cores 0–7) | Geo % raw | Total Size | Geo Encode | Geo Decode | Enc `8T/1T` | Dec `8T/1T` |
|---|---:|---:|---:|---:|---:|---:|
| **`nc-default` (Arrow)** | **5.72%** | **1,476.7 MB** | **1,374.5 MB/s** | 4,051.8 MB/s | 2.48× | 2.58× |
| **`nc-default-view`** | **5.72%** | **1,476.7 MB** | **1,374.5 MB/s** | 3,784.2 MB/s | 2.48× | 2.50× |
| **`nc-default-into`** | **5.72%** | **1,476.7 MB** | **1,374.5 MB/s** | **7,400.6 MB/s** | 2.48× | 2.59× |
| `pco-zstd` (`8T` col-parallel) | 8.21% | 1,994.9 MB | 1,010.3 MB/s | 8,322.8 MB/s | 4.65× | 5.52× |
| `pq-tuned-zstd3-mt` (PyArrow C++) | 10.49% | 2,637.0 MB | 408.9 MB/s | 6,482.2 MB/s | 0.86× | 5.41× |
| `vx-default-mt` (Vortex Python) | 13.98% | 3,287.3 MB | 226.6 MB/s | 9,940.0 MB/s | 1.14× | 5.53× |
| `vx-compact-mt` (Vortex Compact) | 8.16% | 1,957.1 MB | 141.3 MB/s | 5,543.6 MB/s | 1.03× | 5.05× |

- **Encode at `8T`**: `nc-default` is **`6.07×` faster than `vx-default-mt`**, **`9.73×` faster than `vx-compact-mt`**, **`3.36×` faster than `pq-tuned-zstd3-mt`**, and **`1.36×` faster than `pco-zstd 8T`** — while producing the exact same `32/32` byte-identical output as `1T`.
- **Decode at `8T`**: `nc-default-into` (`7,401 MB/s`) beats **`vx-compact-mt` (`1.33×`)** and **`pq-tuned-zstd3-mt` (`1.14×`)** across all 32 tables. On the **25 multi-row-group tables**, `nc-default-into` scales **`3.38×`** to **`9,608 MB/s` geomean** (peaking at **`25.4 GB/s`** on `B25`, **`24.7 GB/s`** on `B22`, **`22.5 GB/s`** on `B13`), beating `vx-compact-mt` (`8,809 MB/s`).

---

## 5. Before vs. After Audit Scorecard (v0.2.0-rc1 vs. Audited Build)

Across the 31 non-B21 Set B tables (plus `B21_BSL_026` fixed from `>3,600s` timeout to `51.3s` cell / `~8.3s` per encode):
- **Size**: **1.152× smaller geomean** (**-13.2%** across the whole corpus; **-56%** on `B13`, **-46%** on `B22–B25`, **-41%** on `B04`)
- **Encode speed**: **1.06×** faster geomean (`1T`), plus **`B21`** `>110×` faster (`>900s` → `~8.3s`)
- **Cold Arrow decode**: **1.09×** faster · **Cold `decode_into`**: **1.14×** faster · **Warm decode**: **1.13×** faster

### Updated Audit Claim Status (Set B, All 32 Tables)
| Claim | Audit Verdict | **Now (All 32 Tables)** | Notes |
|---|---|---|---|
| **C1** (`default` beats Vortex Compact on size, enc, dec cold) | FAIL on 32 (B21 T/O) | **PASS (all 32)** | **1.43×** size (30/32), **4.04×** enc (32/32), **1.43×** dec Arrow (27/32) / **2.60×** `into` (32/32) |
| **C2** (`default` warm beats Vortex Default on all 3) | FAIL (0.61× dec) | Improved (**0.67×** dec) | Size **2.44× W**, encode **2.79× W**, warm dec `0.67×` (`3,092` vs `4,598 MB/s`) |
| **C3** (`fast` view cold beats Vortex Default on all 3) | FAIL (borderline) | **PASS (all 32)** | Size **1.38× W**, encode **5.66× W**, cold `Utf8View` dec **1.20× W** (Arrow **1.29× W**) |
| **C4** (`deep` smaller than Vortex Compact on ≥90% tables) | PASS (30/31) | **PASS (31/32)** | **1.51×** smaller than Vortex Compact, **1.36×** smaller than OpenZL Max, 0 errors |
| **C5** (generalization `R(B) ≤ 1.10 × R(A)`) | FAIL (`0.83` vs `0.68`) | **PASS (`default`)** | `nc-default / vx-compact` dropped from `0.83` to **`0.701`** on all 32 (`0.718` on 31) — **≤ 1.10 × 0.68 (`0.748`)** |
| **C6** (lossless & safe) | FAIL (`deep` bug) | **PASS** | `deep` bug fixed + verified (reproducer + 32/32 Set B + 40K+ torture cases + 63/63 tests) |
| **C7** (deterministic) | PASS | **PASS** | `32/32` `1T == 8T` identical compressed sizes + 7/7 local `1T == 8T` exact SHA-256 |
| **C8** (some profile wins all 3 axes vs every competitor) | INCOMPLETE | **PASS on all 7** | `fast` sweeps `vx-default` & `pq-zstd3`; **`default` sweeps `vx-compact`, `pq-zstd3`, `pq-zstd22`, `pco-zstd`, `openzl-default`, and `openzl-max` simultaneously on all 3 axes** |

---

## 6. Per-Table Breakdown (All 32 Frozen Set B Tables)

| Table | Raw MB | Old NC | **New NC** | Deep | VxCmp | OZL Max | VxC / NC | Enc 1T | Enc 8T | Dec 1T | Into 1T | Into 8T | Warm NC | Warm Vx |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `B01_BSL_003` | 132.1 | 72.3 | **72.4** | 70.7 | 89.2 | 97.6 | 1.23× | 30 | 43 | 1,356 | 2,400 | 2,417 | 2,436 | 272 |
| `B02_BSL_005` | 324.1 | 100.8 | **99.5** | 93.1 | 97.1 | 92.7 | 0.98× | 452 | 1,229 | 963 | 1,332 | 7,040 | 1,415 | 3,418 |
| `B03_BSL_006` | 375.2 | 146.0 | **145.9** | 144.4 | 149.7 | 218.6 | 1.03× | 686 | 1,038 | 1,465 | 2,578 | 5,437 | 2,598 | 4,890 |
| `B04_BSL_007` | 610.8 | 62.2 | **36.4** | 40.4 | 53.8 | 42.4 | **1.48×** | 619 | 1,418 | 1,395 | 2,359 | 2,367 | 2,558 | 5,416 |
| `B05_BSL_008` | 256.2 | 64.2 | **63.5** | 56.8 | 62.6 | 59.9 | 0.99× | 537 | 762 | 1,401 | 2,287 | 3,899 | 2,578 | 3,128 |
| `B06_BSL_009` | 2,111.7 | 53.1 | **58.8** | 37.4 | 92.5 | 40.4 | **1.57×** | 521 | 2,645 | 1,418 | 2,331 | 15,698 | 2,731 | 1,673 |
| `B07_BSL_010` | 255.6 | 3.4 | **3.4** | 3.1 | 3.8 | 3.8 | 1.12× | 3,222 | 5,642 | 2,606 | 7,058 | 12,982 | 6,959 | 8,758 |
| `B08_BSL_011` | 1,065.5 | 122.9 | **119.1** | 96.7 | 132.6 | 131.9 | 1.11× | 371 | 1,184 | 1,314 | 2,051 | 10,389 | 2,262 | 4,193 |
| `B09_BSL_013` | 174.2 | 9.0 | **9.2** | 8.2 | 12.2 | 13.8 | 1.32× | 780 | 1,223 | 1,802 | 3,353 | 6,270 | 3,685 | 5,573 |
| `B10_BSL_015` | 418.4 | 29.9 | **29.7** | 28.0 | 45.3 | 27.9 | **1.52×** | 359 | 381 | 1,608 | 2,863 | 2,870 | 2,907 | 5,828 |
| `B11_BSL_016` | 106.0 | 12.4 | **12.2** | 9.4 | 15.5 | 12.0 | 1.27× | 68 | 90 | 2,041 | 4,380 | 4,396 | 4,416 | 909 |
| `B12_BSL_017` | 142.6 | 10.8 | **10.8** | 10.3 | 11.8 | 12.3 | 1.09× | 703 | 1,610 | 1,570 | 2,651 | 2,651 | 2,882 | 6,456 |
| `B13_BSL_018` | 1,119.6 | 177.5 | **77.3** | 167.8 | 84.4 | 105.1 | **1.09×** | 744 | 3,306 | 1,701 | 3,228 | **22,467** | 3,354 | 5,910 |
| `B14_BSL_019` | 414.3 | 10.5 | **8.3** | 7.2 | 17.0 | 13.0 | **2.05×** | 1,055 | 1,976 | 1,686 | 3,190 | 6,644 | 3,654 | 6,540 |
| `B15_BSL_020` | 407.7 | 8.4 | **8.1** | 6.8 | 16.5 | 11.6 | **2.05×** | 1,048 | 1,702 | 1,669 | 3,121 | 5,318 | 3,576 | 6,582 |
| `B16_BSL_021` | 427.0 | 9.0 | **8.8** | 7.4 | 18.1 | 13.9 | **2.06×** | 986 | 1,822 | 1,686 | 3,185 | 6,836 | 3,574 | 6,369 |
| `B17_BSL_022` | 428.0 | 9.1 | **8.5** | 7.2 | 18.2 | 13.9 | **2.13×** | 1,009 | 1,938 | 1,666 | 3,089 | 6,672 | 3,527 | 6,417 |
| `B18_BSL_023` | 408.0 | 8.1 | **8.0** | 7.0 | 16.8 | 11.1 | **2.10×** | 1,096 | 1,694 | 1,701 | 3,237 | 5,580 | 3,557 | 6,579 |
| `B19_BSL_024` | 413.6 | 8.8 | **8.5** | 7.2 | 17.4 | 12.1 | **2.05×** | 1,049 | 1,965 | 1,714 | 3,256 | 6,748 | 3,634 | 6,546 |
| `B20_BSL_025` | 195.5 | 49.4 | **49.2** | 44.2 | 53.1 | 58.8 | 1.08× | 378 | 570 | 1,127 | 1,670 | 2,940 | 1,696 | 4,505 |
| `B21_BSL_026` | 299.6 | T/O | **56.8** | 55.1 | 165.5 | 90.4 | **2.92×** | 36 | 47 | 1,559 | 4,712 | 4,753 | 5,067 | — |
| `B22_BSL_027` | 1,644.8 | 60.0 | **32.6** | 42.9 | 51.2 | 50.5 | **1.57×** | 1,141 | **6,595** | 1,990 | 3,947 | **24,737** | 4,530 | 7,275 |
| `B23_BSL_028` | 1,556.1 | 56.3 | **30.8** | 41.3 | 48.1 | 47.5 | **1.56×** | 1,142 | **6,274** | 1,991 | 3,951 | **23,817** | 4,540 | 7,245 |
| `B24_BSL_029` | 1,564.3 | 57.0 | **30.9** | 41.7 | 48.4 | 48.3 | **1.57×** | 1,155 | **6,527** | 1,971 | 3,925 | **24,156** | 4,511 | 7,259 |
| `B25_BSL_030` | 1,672.8 | 60.6 | **33.6** | 43.9 | 51.7 | 51.2 | **1.54×** | 1,149 | **6,531** | 1,999 | 3,978 | **25,369** | 4,552 | 7,253 |
| `B26_BSL_031` | 1,043.3 | 115.1 | **113.6** | 91.6 | 128.2 | 130.7 | 1.13× | 347 | 1,209 | 1,173 | 1,710 | 8,434 | 1,883 | 4,163 |
| `B27_BSL_032` | 1,357.0 | 19.3 | **19.6** | 12.0 | 25.2 | 24.6 | 1.29× | 1,245 | 5,372 | 1,934 | 4,134 | 18,178 | 4,602 | 8,238 |
| `B28_BSL_037` | 1,349.1 | 80.3 | **71.5** | 61.8 | 84.6 | 83.0 | 1.18× | 552 | 2,893 | 1,393 | 2,288 | 14,612 | 2,725 | 5,217 |
| `B29_BSL_044` | 70.9 | 23.7 | **23.7** | 21.6 | 24.4 | 27.4 | 1.03× | 466 | 1,013 | 1,335 | 1,969 | 1,956 | 2,125 | 4,709 |
| `B30_BSL_051` | 2,169.7 | 106.8 | **98.7** | 81.9 | 134.1 | 142.0 | **1.36×** | 490 | 1,791 | 1,421 | 2,347 | 11,303 | 2,620 | 4,594 |
| `B31_BSL_052` | 635.6 | 34.4 | **34.0** | 30.7 | 52.5 | 55.2 | **1.54×** | 883 | 1,317 | 1,722 | 3,219 | 5,267 | 3,630 | 3,787 |
| `B32_BSL_053` | 1,551.2 | 96.0 | **93.6** | 85.2 | 135.7 | 137.5 | **1.45×** | 234 | 1,330 | 1,024 | 1,480 | 9,637 | 1,764 | 4,669 |

*(All speeds in MB/s; Warm NC = `nc-default-into` warm decode; Warm Vx = `vx-default` warm decode.)*
