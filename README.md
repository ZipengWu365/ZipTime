# ZipTime (`Zip-5M-v0.1`)

**Zip-5M-v0.1** is a compact **5.2M-parameter** zero-shot probabilistic time series foundation model trained with **100% pure-synthetic pretraining (0 real-world time series, zero data leakage by construction)** at the **University of Birmingham**.

> **Release Status (`v0.1`)**: Currently served via a hosted preview inference API for zero-leakage benchmark verification (`closed-api` during preview; free academic/benchmark evaluation API keys available on request at `zxw365@student.bham.ac.uk`). **Open weights (`CC-BY-NC-4.0`) will be released once the preprint is online.**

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
- **Energy-Arena**: Live prospective zero-shot forecasting across **183 European power tracks** (day-ahead prices, solar, wind onshore/offshore, and total load across 17 bidding zones, using public exogenous weather & TSO forecasts with zero real-data training).

### Live Energy-Arena Rank #1 Captures (`Last day`, `Missing periods imputed with NaiveBenchmark` unchecked)

Across the first two settled covariate-enabled daily evaluation windows on live Energy-Arena (`D-1 18:00` physical load/solar and `D-1 12:00` day-ahead electricity prices), **`Zip-5M-v0.1`** (`ZipengWu`) achieved **6 live `#1` first-place finishes**, sweeping all three **Austria Total Load** formats (`Point`, `Quantile`, `Ensemble`), both probabilistic **Austria Solar Generation** formats (`Quantile`, `Ensemble`), and **France Day-Ahead Prices** (`Ensemble`):

| Challenge | Cut-off / Date | Format | Live Rank | `Zip-5M-v0.1` (`ZipengWu`) | Runner-up (`#2`) | `NaiveBenchmark` |
| :--- | :---: | :--- | :---: | :--- | :--- | :--- |
| **Day-Ahead Prices \| France** | `D-1 12:00` (`4.12.2026`) | Ensemble Forecast (100) | **`#1 / 6`** | **CRPS `11.71`** / **WIS `10.88`** (`RMSE_mean 16.09`) | `20.27` / `18.18` (`Bolgac_Gulen_DK`, `-42.2%`) | `22.39` / `23.91` |
| **Total Load \| Austria** | `D-1 18:00` (`2.12.2026`) | Point Forecast | **`#1 / 9`** | **RMSE `205.07`** (`R² 0.97`) | `208.09` (`Zeno30`) | `302.38` |
| **Total Load \| Austria** | `D-1 18:00` (`2.12.2026`) | Quantile Forecast (5q) | **`#1 / 7`** | **WIS `98.15`** (`Cov95 100%`) | `117.23` (`Zeno30`, `-16.3%`) | `1015.95` |
| **Total Load \| Austria** | `D-1 18:00` (`2.12.2026`) | Ensemble Forecast (100) | **`#1 / 7`** | **CRPS `118.77`** / **WIS `104.03`** | `141.18` / `125.05` (`Zeno30`) | `1841.27` / `1823.99` |
| **Solar Generation \| Austria** | `D-1 18:00` (`2.12.2026`) | Quantile Forecast (5q) | **`#1 / 6`** | **WIS `21.12`** (`Cov95 100%`) | `35.46` (`Bolgac_Gulen_DK`, `-40.4%`) | `75.36` |
| **Solar Generation \| Austria** | `D-1 18:00` (`2.12.2026`) | Ensemble Forecast (100) | **`#1 / 6`** | **CRPS `24.67`** / **WIS `21.51`** | `48.46` / `43.35` (`Bolgac_Gulen_DK`, `-49.1%`) | `116.32` / `119.24` |

> *Note*: These screenshots capture unimputed single-day (`Last day`) live leaderboard snapshots immediately after exogenous-covariate deployment; multi-day (`7d`/`30d`) prospective rankings across all 183 European Energy-Arena tracks are actively accumulating.

#### France Day-Ahead Prices — `#1 / 6` Ensemble Forecast (`CRPS 11.71`, `-42.2%` vs `#2`)

![Energy-Arena France Day-Ahead Prices Ensemble Forecast Rank 1](assets/energy_arena/fr_price_ensemble_rank1.png)

#### Austria Total Load — Triple `#1` Sweep (Point, Quantile, Ensemble)

![Energy-Arena Austria Total Load Point Forecast Rank 1](assets/energy_arena/at_load_point_rank1.png)

| Quantile Forecast (`#1 / 7`, WIS `98.15`) | Ensemble Forecast (`#1 / 7`, CRPS `118.77`) |
| :---: | :---: |
| ![Energy-Arena Austria Total Load Quantile Forecast Rank 1](assets/energy_arena/at_load_quantile_rank1.png) | ![Energy-Arena Austria Total Load Ensemble Forecast Rank 1](assets/energy_arena/at_load_ensemble_rank1.png) |

#### Austria Solar Generation — Probabilistic `#1` Sweep (Quantile, Ensemble)

| Quantile Forecast (`#1 / 6`, WIS `21.12`) | Ensemble Forecast (`#1 / 6`, CRPS `24.67`) |
| :---: | :---: |
| ![Energy-Arena Austria Solar Generation Quantile Forecast Rank 1](assets/energy_arena/at_solar_quantile_rank1.png) | ![Energy-Arena Austria Solar Generation Ensemble Forecast Rank 1](assets/energy_arena/at_solar_ensemble_rank1.png) |

## Affiliation & License
- **Affiliation**: Zipeng Wu, University of Birmingham, UK (`zxw365@student.bham.ac.uk`)
- **Access & License**: Hosted non-commercial research preview API during benchmark verification; open-weights release (`CC-BY-NC-4.0`) planned upon preprint publication.
