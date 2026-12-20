# `inZOR-OPT` — Official COCO/BBOB, BBOB-Boxed, and BBOB-Noisy Benchmarks

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25450289.svg)](https://doi.org/10.5281/zenodo.25450289)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)

Official COCO benchmarking report and verified numerical datasets for **`inZOR-OPT`**, a proprietary black-box continuous optimizer evaluated across three COCO single-objective continuous test suites:
- **`bbob`** (24 noiseless functions, 15 instances, `2D–40D`, budget `10,000·d` — 2,160 runs)
- **`bbob-boxed`** (24 box-constrained functions, 15 instances, `2D–40D`, budget `10,000·d` — 2,160 runs)
- **`bbob-noisy`** (30 stochastic functions, 15 instances, `2D–40D`, budget `10,000·d` — 2,700 runs)

A single identical configuration is used across all 78 functions, all 6 dimensions, and all 3 suites without per-function, per-dimension, or per-suite tuning and without access to function IDs, instance metadata, or optimal values.

> **Proprietary software notice:** `inZOR-OPT` is proprietary software; source code is not publicly distributed. All raw COCO `.tgz` archives, single-threaded timing measurements, and SHA-256 verification manifests are openly published under CC-BY-4.0 for independent post-processing via `cocopp`.

---

## Links & Artifacts

- **Zenodo Record (Paper PDF + all 3 `.tgz` archives):** [doi:10.5281/zenodo.25450289](https://doi.org/10.5281/zenodo.25450289)
- **Technical Report PDF:** [`inZOR-OPT_COCO_BBOB_Benchmarking_2026_Novic.pdf`](./inZOR-OPT_COCO_BBOB_Benchmarking_2026_Novic.pdf)
- **Official COCO Data Archive Submission:** [numbbo/data-archive#23](https://github.com/numbbo/data-archive/issues/23)
- **Verified Summary JSON:** [`paper_verified_metrics.json`](./paper_verified_metrics.json)
- **SHA-256 Manifest:** [`coco_archive_definition.txt`](./coco_archive_definition.txt)

---

## Official `bbob` Results vs. COCO Data Archive (255 Reference Algorithms)

Aggregated 51-target COCO ECDF ($\Delta f \in [10^2, 10^{-8}]$) and log-budget $\mathrm{AOCC}_{[10d, 10^4 d]}$ (%) at budget $10{,}000\,d$:

| Algorithm | 2D | 3D | 5D | 10D | 20D | 40D | Mean 2–40D | Mean 2–20D | @10k (2–40D) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **`inZOR-OPT`** | 66.52 | 59.73 | **55.98** | 51.01 | 45.23 | **40.96** | **53.24** | **55.70** | 85.83 |
| `lq-CMA-ES` | **67.24** | **63.63** | 55.65 | 48.75 | 42.27 | 36.79 | 52.39 | 55.51 | 80.50 |
| `SLSQP+lq-CMA-ES` | 66.38 | 59.69 | 53.99 | 48.50 | 43.76 | 40.16 | 52.08 | 54.46 | 80.94 |
| `HCMA` | 62.00 | 58.22 | 54.08 | **51.61** | **47.26** | — | — | 54.63 | — |
| `BIPOP-saACM-k` | 59.83 | 55.38 | 50.49 | 47.32 | 42.79 | 37.78 | 48.93 | 51.16 | 82.49 |
| `BIPOP-aCMA-STEP` | 59.66 | 54.31 | 50.83 | 45.16 | 40.73 | 37.13 | 47.97 | 50.14 | **86.00** |
| `BIPOP-CMA-ES` | 55.87 | 49.07 | 42.97 | 37.18 | 32.49 | 27.80 | 42.56 | 43.51 | 79.12 |
| **`inZOR-OPT` Archive Rank** | #3 / 256 | #2 / 256 | **#1 / 256** | #2 / 256 | #2 / 255 | **#1 / 163** | **#1 / 163** | **#1 / 255** | #2 / 163 |

![bbob ECDF 2D–40D](./figures/fig1_bbob_ecdf_6dims.png)

![bbob Per-Group AOCC](./figures/fig2_bbob_groups.png)

---

## `bbob-boxed` and `bbob-noisy` Results

| Dim | `bbob-boxed` AOCC (%) | `bbob-boxed` @10k (%) | `bbob-noisy` AOCC (%) | `bbob-noisy` @10k (%) | `bbob-noisy` Archive Rank |
|---:|---:|---:|---:|---:|---:|
| 2D | 64.83 | 96.27 | 55.74 | 92.04 | **#1 / 28** |
| 3D | 59.21 | 92.88 | 49.09 | 85.09 | **#1 / 28** |
| 5D | 54.89 | 87.75 | 42.82 | 76.27 | **#1 / 29** |
| 10D | 49.21 | 80.34 | 34.89 | 66.61 | **#1 / 29** |
| 20D | 44.47 | 76.92 | 26.62 | 55.25 | **#1 / 29** |
| 40D | 40.33 | 71.30 | 21.69 | 42.53 | **#1 / 13** |
| **Mean** | **52.16** | **84.24** | **38.47** | **69.63** | **#1 all dims** |

![All 3 COCO Suites](./figures/fig3_three_suites_ecdf.png)

---

## Single-Threaded CPU Timing (`bbob` f8 Rosenbrock)

Pinned single thread (`OMP/OPENBLAS/MKL/NUMEXPR=1`), Intel Core Ultra 7 255H, Linux x86_64, Python 3.10.12, `cocoex 2.8.2`:

| Dim | `inZOR-OPT` (s/eval) | `inZOR-OPT` (μs/eval) | Random Search (μs/eval) |
|---:|---:|---:|---:|
| 2D | `8.73e-05` | 87.3 | 1.33 |
| 3D | `5.81e-05` | 58.1 | 1.14 |
| 5D | `4.87e-05` | 48.7 | 1.22 |
| 10D | `3.27e-05` | 32.7 | 1.25 |
| 20D | `9.25e-05` | 92.5 | 1.43 |
| 40D | `1.41e-05` | 14.1 | 1.73 |

![Single-thread timing f8](./figures/fig4_timing_f08.png)

---

## Raw COCO Archives (GitHub + Zenodo, SHA-256 Verified)

All three verified `.tgz` archives are stored directly in this repository (`archives/`), attached to [Release `v1.0`](https://github.com/dumitrunovic-svg/inZOR-OPT-COCO/releases/tag/v1.0), and permanently archived on Zenodo ([doi:10.5281/zenodo.25450289](https://doi.org/10.5281/zenodo.25450289)):

| Suite | Datasets | Repo Path | Zenodo Mirror | SHA-256 |
|---|---:|---|---|---|
| `bbob` | 144 (24f × 6d) | [`archives/bbob/inZOR-OPT.tgz`](./archives/bbob/inZOR-OPT.tgz) | [Zenodo](https://zenodo.org/records/25450289/files/inZOR-OPT_bbob.tgz?download=1) | `a6d5fef9ff72600b47081716331fd58a5d3dd8e1576ed17051c975fc36785caa` |
| `bbob-boxed` | 144 (24f × 6d) | [`archives/bbob-boxed/inZOR-OPT.tgz`](./archives/bbob-boxed/inZOR-OPT.tgz) | [Zenodo](https://zenodo.org/records/25450289/files/inZOR-OPT_bbob-boxed.tgz?download=1) | `1e458fe904c5fd6d1474dc2d6431d2f49e0900b68a5fa81211243857bb7b99d8` |
| `bbob-noisy` | 180 (30f × 6d) | [`archives/bbob-noisy/inZOR-OPT.tgz`](./archives/bbob-noisy/inZOR-OPT.tgz) | [Zenodo](https://zenodo.org/records/25450289/files/inZOR-OPT_bbob-noisy.tgz?download=1) | `de7d6ac5c1318687bf73a8783f01faba147f72a6181a4330295c59d8551eac86` |

Quick independent verification with `cocopp`:

```bash
python3 -m cocopp archives/bbob/inZOR-OPT.tgz
```

## Citation

```bibtex
@misc{novic2026inzoropt_coco,
  author       = {Novic, Dumitru},
  title        = {Benchmarking inZOR-OPT on the COCO/BBOB, BBOB-Boxed, and BBOB-Noisy Test Suites},
  month        = dec,
  year         = 2026,
  publisher    = {Zenodo},
  doi          = {10.5281/zenodo.25450289},
  url          = {https://doi.org/10.5281/zenodo.25450289}
}
```
