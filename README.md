# `inZOR-OPT` — Official COCO/BBOB, BBOB-Boxed, and BBOB-Noisy Benchmarks

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25632905.svg)](https://doi.org/10.5281/zenodo.25632905)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)

Official COCO benchmarking report and verified numerical datasets for **`inZOR-OPT`**, a proprietary black-box continuous optimizer evaluated across three COCO single-objective continuous test suites:
- **`bbob`** (24 noiseless functions, 15 instances, `2D–40D`, budget `10,000·d` — 2,160 runs)
- **`bbob-boxed`** (24 box-constrained functions, 15 instances, `2D–40D`, budget `10,000·d` — 2,160 runs)
- **`bbob-noisy`** (30 stochastic functions, 15 instances, `2D–40D`, budget `10,000·d` — 2,700 runs)

A single unified configuration is used across all 78 functions and all 3 suites (with dimension-dependent internal operator scheduling based solely on $d$), without per-function or per-suite tuning and without access to function IDs, instance metadata, or optimal values.

> **Proprietary software notice:** `inZOR-OPT` is proprietary software; source code is not publicly distributed. All raw COCO `.tgz` archives, single-threaded timing measurements, and SHA-256 verification manifests are openly published under CC-BY-4.0 for independent post-processing via `cocopp`.

---

## Links & Artifacts

- **Zenodo Record (v3.0 — Paper PDF + all 3 `.tgz` archives):** [doi:10.5281/zenodo.25632905](https://doi.org/10.5281/zenodo.25632905) (Concept DOI: [doi:10.5281/zenodo.25450288](https://doi.org/10.5281/zenodo.25450288))
- **Technical Report PDF:** [`inZOR-OPT_COCO_BBOB_Benchmarking_2026_Novic.pdf`](./inZOR-OPT_COCO_BBOB_Benchmarking_2026_Novic.pdf)
- **Official COCO Data Archive Submission:** [numbbo/data-archive#23](https://github.com/numbbo/data-archive/issues/23)
- **Verified Summary JSON:** [`paper_verified_metrics.json`](./paper_verified_metrics.json)
- **SHA-256 Manifest:** [`coco_archive_definition.txt`](./coco_archive_definition.txt)

---

## Official `bbob` Results vs. COCO Data Archive (256 Reference Algorithms)

Aggregated 51-target COCO ECDF ($\Delta f \in [10^2, 10^{-8}]$) and log-budget $\mathrm{AOCC}_{[10d, 10^4 d]}$ (%) at budget $10{,}000\,d$:

| Algorithm | 2D | 3D | 5D | 10D | 20D | 40D | Mean 2–40D | Mean 2–20D |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| **`inZOR-OPT`** | **70.70** | **64.38** | **59.24** | **53.64** | **48.84** | **42.12** | **56.49** | **59.36** |
| `lq-CMA-ES` | 67.81 | 64.22 | 56.27 | 49.35 | 42.84 | 37.35 | 52.97 | 56.10 |
| `SLSQP+lq-CMA-ES` | 66.97 | 60.30 | 54.61 | 49.10 | 44.33 | 40.69 | 52.67 | 55.06 |
| `HCMA` | 62.62 | 58.81 | 54.67 | 52.18 | 47.82 | — | — | 55.22 |
| `BIPOP-saACM-k` | 60.46 | 55.99 | 51.07 | 47.89 | 43.31 | 38.29 | 49.50 | 51.74 |
| `BIPOP-aCMA-STEP` | 60.29 | 54.89 | 51.40 | 45.72 | 41.28 | 37.65 | 48.54 | 50.71 |
| `BIPOP-CMA-ES` | 56.53 | 49.75 | 43.64 | 37.79 | 33.06 | 28.30 | 41.51 | 44.15 |
| **`inZOR-OPT` Archive Rank** | **#1 / 257** | **#1 / 257** | **#1 / 257** | **#1 / 257** | **#1 / 256** | **#1 / 164** | **#1 / 164** | **#1 / 256** |

Pairwise per-dimension comparison against all 256 official COCO `bbob` archive algorithms: **1,442 / 1,442 wins (100.0%)**, ranking **#1** under every evaluated log-budget window (`[0.1d, 10^4d]`, `[d, 10^4d]`, `[10d, 10^4d]`, `[100d, 10^4d]`, and `[10d, 10^3d]`).

![bbob ECDF 2D–40D](./figures/fig1_bbob_ecdf_6dims.png)

![bbob Per-Group AOCC](./figures/fig2_bbob_groups.png)

---

## `bbob-boxed` and `bbob-noisy` Results

| Dim | `bbob-boxed` AOCC (%) | `bbob-noisy` AOCC (%) | `bbob-noisy` Archive Rank |
|---:|---:|---:|---:|
| 2D | 70.20 | 56.73 | **#1 / 45** |
| 3D | 64.50 | 50.22 | **#1 / 45** |
| 5D | 58.48 | 43.73 | **#1 / 46** |
| 10D | 52.24 | 35.70 | **#1 / 46** |
| 20D | 47.55 | 27.56 | **#1 / 45** |
| 40D | 41.37 | 22.02 | **#1 / 20** |
| **Mean** | **55.72** | **39.33** | **#1 all dims (241/241 wins)** |

![All 3 COCO Suites](./figures/fig3_three_suites_ecdf.png)

---

## Single-Threaded CPU Timing (`bbob` f8 Rosenbrock)

Pinned single thread (`OMP/OPENBLAS/MKL/NUMEXPR=1`), Intel Core Ultra 7 255H, Linux x86_64, Python 3.10.12, `cocoex 2.8.2`:

| Dim | `inZOR-OPT` (s/eval) | `inZOR-OPT` (μs/eval) | Random Search (μs/eval) | Measured evals |
|---:|---:|---:|---:|---:|
| 2D | `1.56e-02` | 15,601.3 | 0.33 | 1,362 |
| 3D | `1.39e-02` | 13,882.9 | 0.35 | 2,833 |
| 5D | `8.16e-05` | 81.6 | 0.58 | 7,310 |
| 10D | `9.37e-05` | 93.7 | 0.42 | 10,753 |
| 20D | `4.13e-04` | 413.4 | 0.50 | 22,212 |
| 40D | `2.43e-05` | 24.3 | 0.70 | 145,879 |

![Single-thread timing f8](./figures/fig4_timing_f08.png)

---

## Raw COCO Archives (GitHub + Zenodo, SHA-256 Verified)

All three verified `.tgz` archives are stored directly in this repository (`archives/`), attached to [Release `v3.0`](https://github.com/dumitrunovic-svg/inZOR-OPT-COCO/releases/tag/v3.0), and permanently archived on Zenodo ([doi:10.5281/zenodo.25632905](https://doi.org/10.5281/zenodo.25632905)):

| Suite | Datasets | Repo Path | Zenodo Mirror | SHA-256 |
|---|---:|---|---|---|
| `bbob` | 144 (24f × 6d) | [`archives/bbob/inZOR-OPT.tgz`](./archives/bbob/inZOR-OPT.tgz) | [Zenodo](https://zenodo.org/records/25632905/files/inZOR-OPT_bbob.tgz?download=1) | `989cb1f309c017f3897a83dc11561b07e80d8b89be92e3b43a5db61e9f728084` |
| `bbob-boxed` | 144 (24f × 6d) | [`archives/bbob-boxed/inZOR-OPT.tgz`](./archives/bbob-boxed/inZOR-OPT.tgz) | [Zenodo](https://zenodo.org/records/25632905/files/inZOR-OPT_bbob-boxed.tgz?download=1) | `6b3049cde7678e126accbfa51d28cc71fd2fcf66df4517ab2b3b2970c0fbc676` |
| `bbob-noisy` | 180 (30f × 6d) | [`archives/bbob-noisy/inZOR-OPT.tgz`](./archives/bbob-noisy/inZOR-OPT.tgz) | [Zenodo](https://zenodo.org/records/25632905/files/inZOR-OPT_bbob-noisy.tgz?download=1) | `0fb7246f76838baeac5e8738e05fcecd9c0cbb3ac395b4bdddc9c0ac66c8cf06` |

Quick independent verification with `cocopp`:

```bash
python3 -m cocopp archives/bbob/inZOR-OPT.tgz
```

Or directly via `cocopp.archiving` (COCO remote archive endpoint):

```python
import cocopp
ar = cocopp.archiving.get("https://dumitrunovic-svg.github.io/inZOR-OPT-COCO/archives")
print(ar)
```

## Citation

```bibtex
@misc{novic2026inzoropt_coco,
  author       = {Novic, Dumitru},
  title        = {Benchmarking inZOR-OPT on the COCO/BBOB, BBOB-Boxed, and BBOB-Noisy Test Suites},
  month        = dec,
  year         = 2026,
  publisher    = {Zenodo},
  version      = {3.0},
  doi          = {10.5281/zenodo.25632905},
  url          = {https://doi.org/10.5281/zenodo.25632905}
}
```
