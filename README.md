# ZipTime (`Zip-5M-v0.1`)

**Zip-5M-v0.1** is a compact **5.2M-parameter** zero-shot probabilistic time series foundation model trained with **100% pure-synthetic pretraining (0 real-world time series, zero data leakage by construction)** at the **University of Birmingham**.

**Project Homepage:** [zipengwu.me/ziptime](https://zipengwu.me/ziptime/) · **Author:** [Zipeng Wu](https://zipengwu.me/) ([University of Birmingham](https://research.birmingham.ac.uk/en/persons/zipeng-wu)) · **Repository:** [github.com/ZipengWu365/ZipTime](https://github.com/ZipengWu365/ZipTime)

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
- **TS-Arena (Live, 16 Daily Tracks)**: [`Zip-5M-v0.1` (`#6797`, Pure Context)](https://ts-arena.live/models/6797) & [`Zip-5M-v0.1-Online` (`#6798`, Open Track)](https://ts-arena.live/models/6798) — live prospective zero-shot forecasting across European & US power markets and fuel prices.
- **Energy-Arena**: Live prospective zero-shot forecasting across **183 European power tracks** (day-ahead prices, solar, wind onshore/offshore, and total load across 17 bidding zones, using public exogenous weather & TSO forecasts with zero real-data training).

### Live Zero-Shot Evaluation on TS-Arena (Ongoing)

[![TS-Arena Zip-5M-v0.1](https://img.shields.io/badge/TS--Arena%20Live-Zip--5M--v0.1%20(%236797)-2563eb?style=flat-square)](https://ts-arena.live/models/6797)
[![TS-Arena Zip-5M-v0.1-Online](https://img.shields.io/badge/TS--Arena%20Live-Zip--5M--v0.1--Online%20(%236798)-059669?style=flat-square)](https://ts-arena.live/models/6798)
[![Status](https://img.shields.io/badge/Status-Provisional%20(1%20of%204%20weeks)-d97706?style=flat-square)](https://ts-arena.live/)

Both models run live daily across all **16 active TS-Arena tracks** using the same frozen **5.2M** pure-synthetic zero-shot weights (`#6797` pure historical context only; `#6798` Open Track adding strictly causal free public weather & grid forecasts, zero real-data training).

**Verified Early Single-Challenge Highlights** *(provisional · 1 of 4 weeks, directly observed on `ts-arena.live` as of `2026-12-07 13:15 UTC`, positions include provisional models)*:

| Challenge (`Rankings by Challenge`, `Recent`) | `Zip-5M-v0.1-Online` (`#6798`) Point / Prob | `Zip-5M-v0.1` (`#6797`) Point / Prob | Visible Provisional Standing (`as of 2026-12-07`) |
| :--- | :---: | :---: | :--- |
| **SMARD Day-Ahead Market Price (24h, 15m)** | **66.5** `[41.3, 83.6]` / **88.7** `[64.6, 101.2]` | 29.8 / 49.6 | `#6798`: **Open `#2` Point & Open `#2` Prob** (All `#5`; behind only `obel` `69.4 / 92.1` in Open) |
| **Gridstatus Load (24h, 15m)** | **102.5** `[81.6, 123.4]` / **128.0** `[110.2, 145.7]` | 80.7 / 104.5 | `#6798`: **All & Open Prob `#3`**, **All & Open Point `#4`** |
| **SMARD Net Load (72h, 1h)** | **157.1** `[123.9, 190.2]` / **170.6** `[140.8, 200.5]` | **157.1** / **170.6** | `#6797` & `#6798`: **All Point `#3–4`** (**Open Point `#2–3`**), **All Prob `#4–5`** (**Open Prob `#3–4`**) |
| **SMARD Net Load (24h, 15m)** | **117.9** `[93.0, 142.7]` / **139.1** `[116.5, 161.6]` | 84.6 / 108.3 | `#6798`: **Open Prob `#6`** |

> *Transparency & Settlement Note (`2026-12-07 13:15 UTC`)*: Evaluation is **ongoing (`provisional · 1 of 4 weeks`)**. Neither model appears in the homepage `Overall Ranking` table yet (`9 / 16` challenge definitions have early settled rounds so far; `43` participated challenges / `43,200` forecasts). Model-page provisional aggregates currently stand at Point `61.0` / Prob `76.7` (`#6798`, `15m/1d` combo `65.2 / 81.5`) and Point `51.9` / Prob `66.5` (`#6797`), with early weak spots on `FINGRID 24h` (`14.9 / 35.5`), early pre-update `SMARD DA Price 72h` (`26.1 / 37.3`), and `Gridstatus Price 24h` (`35.0 / 45.2`). Full overall-ranking tables and head-to-head comparisons will be published once all 16 tracks settle and cross the homepage `Overall Ranking` threshold (`~11–12 Dec 2026`), and finalized after the 4-week formal ranking period completes.

### Live Energy-Arena Full-Platform Snapshot (`2026-12-05 23:45 UTC`, `Last day`, Unimputed)

Across all **`96` settled and listed tracks** on live Energy-Arena (`rolling_window_targets = 1`, `Missing periods imputed with NaiveBenchmark` unchecked, `participant = ZipengWu`), **`Zip-5M-v0.1`** (zero real-data pretraining, public weather & TSO exogenous forecasts only) achieves **`27 × #1` first-place finishes (`28.1%`)**, **`75 / 96` Top-3 (`78.1%`)**, **`73 / 96` Top-Half (`76.0%`)**, and beats `NaiveBenchmark` on **`92 / 96` tracks (`95.8%`)**:

#### Full-Distribution Summary by Category (`96 / 96` Listed Tracks)

| Category | Listed Tracks | `#1` | `#2` | `#3` | Top-3 | Top-Half | Beats `Naive` | Highlights & Honest Weak Spots |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **Day-Ahead Prices** | 48 | **18** | 13 | 7 | **38 / 48** (`79.2%`) | 43 / 48 | **47 / 48** (`97.9%`) | **3 Triple Crowns (`P+Q+E #1`)**: HU, SI, ES; CH & NO2 `Q+E #1`; FR/NL/CZ/DK1/DK2 `E #1`. Weakest: DE-LU (`#18/31 P`, `#15/25 Q`, `#6/13 E`, all > Naive); NO2 `P` (`#8/8`, behind Naive). |
| **Solar Generation** | 15 | **6** | 4 | 2 | **12 / 15** (`80.0%`) | 10 / 15 | **14 / 15** (`93.3%`) | AT (`P+Q #1`, `E #2`), CZ (`Q+E #1`, `P #3/4` behind Naive), ES (`Q+E #1`, `P #2/3` within `2.5%` of `#1`). Weakest: DE-LU (`#9/10 P`, `#6/9 Q`, `#5/8 E`, pre-upgrade `4 Dec` window, all > Naive). |
| **Wind Onshore** | 12 | **3** | 6 | 3 | **12 / 12** (`100%`) | 9 / 12 | **12 / 12** (`100%`) | **NL Triple Crown (`#1/4 P+Q+E`, `-47%` to `-54%` vs `#2`)**; ES (`#2/3 P+Q+E`); CZ (`#2/4 P+Q+E`); PL (`#3/4 P+Q+E`). |
| **Wind Offshore** | 9 | 0 | 3 | 3 | **6 / 9** (`66.7%`) | 3 / 9 | **9 / 9** (`100%`) | PL (`#2/4 P+Q+E`, `P` within `3.9%` of `#1`); NL (`#3/4`); DE-LU (`#4–5/6–7`). |
| **Total Load** | 12 | 0 | 5 | 2 | **7 / 12** (`58.3%`) | 8 / 12 | **10 / 12** (`83.3%`) | **DE-LU `#2/21` Point (`+8.2%` vs `#1`), `#2/11` Q, `#2/8` E**; AT (`#2/7 Q+E`, `#4/9 P`). Weakest: CZ & HU `P` (`#5/5`, behind Naive on `5 Dec` pre-TSO window). |
| **Total** | **96** | **27** (`28.1%`) | **31** (`32.3%`) | **17** (`17.7%`) | **75 / 96** (`78.1%`) | **73 / 96** (`76.0%`) | **92 / 96** (`95.8%`) | **4 Full Triple Crowns** (`HU/SI/ES Prices` + `NL Wind Onshore`); **4 / 96** tracks currently behind `NaiveBenchmark`. |

#### All `27` Live Rank `#1` Finishes (`Last day`, Unimputed)

| Challenge | Target Date (CET) | Format | Live Rank | `Zip-5M-v0.1` (`ZipengWu`) | Runner-up (`#2`) | `NaiveBenchmark` |
| :--- | :---: | :--- | :---: | :--- | :--- | :--- |
| **Day-Ahead Prices \| Hungary** *(Triple Crown)* | `2026-12-06` | Point | **`#1 / 8`** | **RMSE `15.15`** (`R² 0.86`) | `16.84` (`tbd`, `-10.0%`) | `37.19` |
| **Day-Ahead Prices \| Hungary** *(Triple Crown)* | `2026-12-06` | Quantile (5q) | **`#1 / 7`** | **WIS `9.10`** (`Cov95 100%`) | `11.41` (`tbd`, `-20.2%`) | `19.24` |
| **Day-Ahead Prices \| Hungary** *(Triple Crown)* | `2026-12-06` | Ensemble (100) | **`#1 / 6`** | **CRPS `10.78`** / WIS `9.79` | `15.34` (`Bolgac_Gulen_DK`, `-29.7%`) | `35.42` |
| **Day-Ahead Prices \| Slovenia** *(Triple Crown)* | `2026-12-06` | Point | **`#1 / 7`** | **RMSE `18.41`** (`R² 0.77`) | `18.84` (`Zeno30`, `-2.3%`) | `32.18` |
| **Day-Ahead Prices \| Slovenia** *(Triple Crown)* | `2026-12-06` | Quantile (5q) | **`#1 / 6`** | **WIS `9.64`** (`Cov95 100%`) | `11.36` (`Bolgac_Gulen_DK`, `-15.1%`) | `17.81` |
| **Day-Ahead Prices \| Slovenia** *(Triple Crown)* | `2026-12-06` | Ensemble (100) | **`#1 / 6`** | **CRPS `11.27`** / WIS `10.35` | `13.46` (`Bolgac_Gulen_DK`, `-16.3%`) | `34.80` |
| **Day-Ahead Prices \| Spain** *(Triple Crown)* | `2026-12-06` | Point | **`#1 / 4`** | **RMSE `12.86`** (`R² 0.73`) | `14.38` (`Bolgac_Gulen_DK`, `-10.6%`) | `16.76` |
| **Day-Ahead Prices \| Spain** *(Triple Crown)* | `2026-12-06` | Quantile (5q) | **`#1 / 3`** | **WIS `6.81`** (`Cov95 93.8%`) | `7.66` (`Bolgac_Gulen_DK`, `-11.1%`) | `9.16` |
| **Day-Ahead Prices \| Spain** *(Triple Crown)* | `2026-12-06` | Ensemble (100) | **`#1 / 3`** | **CRPS `8.04`** / WIS `7.34` | `9.04` (`Bolgac_Gulen_DK`, `-11.1%`) | `23.96` |
| **Wind Onshore \| Netherlands** *(Triple Crown)* | `2026-12-05` | Point | **`#1 / 4`** | **RMSE `23.10`** | `43.58` (`Bolgac_Gulen_DK`, `-47.0%`) | `188.81` |
| **Wind Onshore \| Netherlands** *(Triple Crown)* | `2026-12-05` | Quantile (5q) | **`#1 / 4`** | **WIS `11.02`** (`Cov95 100%`) | `21.17` (`Bolgac_Gulen_DK`, `-47.9%`) | `321.32` |
| **Wind Onshore \| Netherlands** *(Triple Crown)* | `2026-12-05` | Ensemble (100) | **`#1 / 4`** | **CRPS `12.61`** / WIS `11.92` | `27.65` (`Bolgac_Gulen_DK`, `-54.4%`) | `236.85` |
| **Day-Ahead Prices \| Switzerland** | `2026-12-06` | Quantile (5q) | **`#1 / 6`** | **WIS `6.23`** (`Cov95 100%`) | `6.35` (`TelescopeEnergy`, `-1.9%`) | `12.74` |
| **Day-Ahead Prices \| Switzerland** | `2026-12-06` | Ensemble (100) | **`#1 / 5`** | **CRPS `7.44`** / WIS `6.62` | `9.29` (`Bolgac_Gulen_DK`, `-19.9%`) | `27.29` |
| **Day-Ahead Prices \| Norway (NO2)** | `2026-12-06` | Quantile (5q) | **`#1 / 7`** | **WIS `7.51`** (`Cov95 100%`) | `8.50` (`Bolgac_Gulen_DK`, `-11.6%`) | `11.10` |
| **Day-Ahead Prices \| Norway (NO2)** | `2026-12-06` | Ensemble (100) | **`#1 / 6`** | **CRPS `8.49`** / WIS `7.81` | `9.54` (`Bolgac_Gulen_DK`, `-11.0%`) | `58.36` |
| **Day-Ahead Prices \| France** | `2026-12-06` | Ensemble (100) | **`#1 / 6`** | **CRPS `9.98`** / WIS `8.99` | `13.73` (`Bolgac_Gulen_DK`, `-27.3%`) | `47.49` |
| **Day-Ahead Prices \| Netherlands** | `2026-12-06` | Ensemble (100) | **`#1 / 6`** | **CRPS `10.26`** / WIS `9.27` | `11.71` (`Bolgac_Gulen_DK`, `-12.4%`) | `45.47` |
| **Day-Ahead Prices \| Denmark East (DK2)** | `2026-12-06` | Ensemble (100) | **`#1 / 7`** | **CRPS `11.57`** / WIS `10.50` | `13.05` (`Bolgac_Gulen_DK`, `-11.3%`) | `43.35` |
| **Day-Ahead Prices \| Czech Republic** | `2026-12-06` | Ensemble (100) | **`#1 / 7`** | **CRPS `10.97`** / WIS `10.03` | `11.92` (`Bolgac_Gulen_DK`, `-8.0%`) | `37.41` |
| **Day-Ahead Prices \| Denmark West (DK1)** | `2026-12-06` | Ensemble (100) | **`#1 / 7`** | **CRPS `12.12`** / WIS `11.12` | `12.85` (`Bolgac_Gulen_DK`, `-5.7%`) | `41.95` |
| **Solar Generation \| Austria** | `2026-12-04` | Point | **`#1 / 6`** | **RMSE `31.69`** (`R² 0.99`) | `44.28` (`Bolgac_Gulen_DK`, `-28.4%`) | `279.73` |
| **Solar Generation \| Austria** | `2026-12-04` | Quantile (5q) | **`#1 / 6`** | **WIS `11.79`** (`Cov95 92.7%`) | `12.57` (`Bolgac_Gulen_DK`, `-6.2%`) | `18.87` |
| **Solar Generation \| Czech Republic** | `2026-12-05` | Quantile (5q) | **`#1 / 4`** | **WIS `8.92`** (`Cov95 92.7%`) | `9.49` (`NaiveBenchmark`, `-6.0%`) | `9.49` |
| **Solar Generation \| Czech Republic** | `2026-12-05` | Ensemble (100) | **`#1 / 4`** | **CRPS `10.21`** / WIS `9.45` | `17.45` (`Bolgac_Gulen_DK`, `-41.5%`) | `136.65` |
| **Solar Generation \| Spain** | `2026-12-05` | Quantile (5q) | **`#1 / 3`** | **WIS `206.44`** (`Cov95 100%`) | `212.77` (`Bolgac_Gulen_DK`, `-3.0%`) | `241.47` |
| **Solar Generation \| Spain** | `2026-12-05` | Ensemble (100) | **`#1 / 3`** | **CRPS `248.46`** / WIS `221.86` | `262.02` (`Bolgac_Gulen_DK`, `-5.2%`) | `2011.14` |

> *Transparency Note*: All numbers above are queried directly from the official Energy-Arena leaderboard API (`rolling_window_targets = 1`, `impute_missing_with_naive = false`) on `2026-12-05 23:45 UTC`. Because this is an unimputed single-day (`Last day`) rolling snapshot, individual daily rankings naturally carry single-day variance; multi-day (`7d` / `30d`) prospective rankings across all `183` European tracks are actively accumulating and will be updated once multi-day windows stabilize.

#### Archived Early Rank `#1` Leaderboard Screenshots (`2–4 Dec 2026`)

Early unimputed single-day (`Last day`) leaderboard captures from the initial covariate-enabled settlement windows (`2–4 Dec 2026`):

- **France Day-Ahead Prices** — `#1 / 6` Ensemble Forecast (`4 Dec 2026`, `CRPS 11.71`, `-42.2%` vs `#2`)

![Energy-Arena France Day-Ahead Prices Ensemble Forecast Rank 1](assets/energy_arena/fr_price_ensemble_rank1.png)

- **Austria Total Load** — Triple `#1` Sweep (`2 Dec 2026`: Point `#1/9`, Quantile `#1/7`, Ensemble `#1/7`)

![Energy-Arena Austria Total Load Point Forecast Rank 1](assets/energy_arena/at_load_point_rank1.png)

| Quantile Forecast (`#1 / 7`, WIS `98.15`) | Ensemble Forecast (`#1 / 7`, CRPS `118.77`) |
| :---: | :---: |
| ![Energy-Arena Austria Total Load Quantile Forecast Rank 1](assets/energy_arena/at_load_quantile_rank1.png) | ![Energy-Arena Austria Total Load Ensemble Forecast Rank 1](assets/energy_arena/at_load_ensemble_rank1.png) |

- **Austria Solar Generation** — Probabilistic `#1` Sweep (`2 Dec 2026`: Quantile `#1/6`, Ensemble `#1/6`)

| Quantile Forecast (`#1 / 6`, WIS `21.12`) | Ensemble Forecast (`#1 / 6`, CRPS `24.67`) |
| :---: | :---: |
| ![Energy-Arena Austria Solar Generation Quantile Forecast Rank 1](assets/energy_arena/at_solar_quantile_rank1.png) | ![Energy-Arena Austria Solar Generation Ensemble Forecast Rank 1](assets/energy_arena/at_solar_ensemble_rank1.png) |

## Affiliation & License
- **Affiliation**: Zipeng Wu, University of Birmingham, UK (`zxw365@student.bham.ac.uk`) · [Homepage](https://zipengwu.me/) · [ZipTime Project Page](https://zipengwu.me/ziptime/)
- **Access & License**: Hosted non-commercial research preview API during benchmark verification; open-weights release (`CC-BY-NC-4.0`) planned upon preprint publication.
