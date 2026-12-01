# ZipTime (`Zip-5M-v0.1`)

**Zip-5M-v0.1** is a compact **5.2M-parameter** zero-shot probabilistic time series foundation model designed for extreme parameter efficiency and fast inference.

> **Release Status**: Preview evaluation results (`v0.1`). Technical report and open-weights release coming soon.

## Highlights (`Zip-5M-v0.1`, 5.2M Parameters)

| Benchmark | Coverage | Metric | Result |
| :--- | :---: | :--- | :--- |
| **fev-bench** | 100 / 100 tasks | SQL Skill / MASE Skill | **+42.72%** / **+31.06%** (outperforms 35M TiRex) |
| **Chronos Benchmark II** | 27 / 27 zero-shot datasets | MASE / WQL (norm vs SN) | **0.7650** / **0.5996** (27/27 beat SeasonalNaive) |
| **CREF (NeurIPS 2026)** | 45 / 45 tasks (3,953 items) | SQL Skill / MASE Skill | **+46.03%** / **+24.80%** |
| **TS-Arena (2026-03 Archive)** | 28 rounds (372 series) | SQL Win Rate | **64.26%** (`#13 / 33`) |
| **GIFT-Eval (Zero-Shot, No-Leakage)** | 97 / 97 configs | CRPS / MASE (norm vs SN) | **0.5199** / **0.7482** |
| **EPF (5 European Day-Ahead Markets)** | 5 markets × 728 days | rMAE / rCRPS vs SN(168) | **0.480** / **0.389** (known-future covariates) |

## Live Benchmarks
- **TS-Arena Open Track**: `Zip-5M-v0.1` & `Zip-5M-v0.1-Online` (live forecasting)
- **Energy-Arena**: 27 European day-ahead price, solar, and load tracks (live forecasting)

## License & Usage
Non-commercial research preview (`CC-BY-NC-4.0` planned for upcoming open-weights release).
