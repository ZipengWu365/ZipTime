# ZipTime (`Zip-5M-v0.1`)

**Zip-5M-v0.1** is a compact **5.2M-parameter** zero-shot probabilistic time series foundation model trained with **100% pure-synthetic pretraining (0 real-world time series, zero data leakage by construction)** at the **University of Birmingham**.

> **Release Status**: Preview evaluation results (`v0.1`). Technical report and open-weights release coming soon.

## Multi-Benchmark Summary (`Zip-5M-v0.1`, 5.2M Parameters, 0 Real Training Data)

| Benchmark | Coverage | Metric | Result |
| :--- | :---: | :--- | :--- |
| **Chronos Benchmark II** | 27 / 27 zero-shot datasets | MASE / WQL (norm vs SN) | **0.7650 (#1)** / **0.5996 (#2, #1 pure-synthetic)** |
| **CREF (NeurIPS 2026)** | 45 / 45 tasks (3,953 items) | SQL Skill / MASE Skill | **+46.03%** / **+24.80%** (`#12 / 27`, beats all LLM/agentic baselines) |
| **TS-Arena (2026-03 Archive)** | 28 rounds (372 series) | SQL Win Rate | **64.26%** (`#13 / 33`, `#1` pure-synthetic) |
| **fev-bench** | 100 / 100 tasks | SQL Skill / MASE Skill | **+42.72%** / **+31.06%** (outperforms 35M TiRex) |
| **GIFT-Eval (Zero-Shot, No-Leakage)** | 97 / 97 configs | CRPS / MASE (norm vs SN) | **0.5199** / **0.7482** (outperforms TempoPFN, TabPFN-TS, Sundial-128M, YingLong-300M, TimesFM-2.0-500M) |
| **EPF (5 European Day-Ahead Markets)** | 5 markets × 728 days | rMAE / rCRPS vs SN(168) | **0.480** / **0.389** (zero-shot known-future covariates) |

## Chronos Benchmark II Head-to-Head (27 / 27 Zero-Shot Datasets)

Normalized geometric mean against `SeasonalNaive` (lower is better; baseline figures from official Amazon Chronos CSVs and *TiRex* `arXiv:2505.23719` Tables 26–27 on the exact same 27 datasets):

| Model | Params / Training | `MASE` ↓ | `WQL (CRPS)` ↓ |
| :--- | :--- | :---: | :---: |
| **`Zip-5M-v0.1` (Ours)** | **5.2M (100% pure-synthetic)** | **0.7650** | **0.5996** |
| `TabPFN-TS` (Prior Labs) | pure-synthetic | 0.7667 | 0.6234 |
| `TiRex` (NXAI) | 35M (real + synthetic) | 0.7766 | **0.5916** |
| `Moirai-1.1-Large` (Salesforce) | 311M (real) | 0.7825 | 0.6193 |
| `TimesFM-2.0` (Google) | 500M (real) | 0.7890 | 0.7010 |
| `Chronos-Bolt-Base` (Amazon) | 205M (real) | 0.7915 | 0.6241 |
| `Chronos-T5-Large` (Amazon) | 710M (real) | 0.8214 | 0.6505 |

## Live Prospective Benchmarks
- **TS-Arena Open Track**: `Zip-5M-v0.1` & `Zip-5M-v0.1-Online` (live prospective grid forecasting)
- **Energy-Arena**: 27 European day-ahead price, solar, and load tracks (live prospective forecasting)

## Affiliation & License
- **Affiliation**: Zipeng Wu, University of Birmingham, UK
- **License**: Non-commercial research preview (`CC-BY-NC-4.0` planned for upcoming open-weights release).
