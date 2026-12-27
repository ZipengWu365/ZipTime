# ⚡ ZipTime (`Zip-5M-v0.1`)

[![Project Page](https://img.shields.io/badge/Project-zipengwu.me%2Fziptime-0f172a?style=flat-square&logo=googlechrome&logoColor=white)](https://zipengwu.me/ziptime/)
[![Parameters](https://img.shields.io/badge/Parameters-5.2M-2563eb?style=flat-square)](https://github.com/ZipengWu365/ZipTime)
[![Training Data](https://img.shields.io/badge/Pretraining-100%25%20Pure--Synthetic%20%280%20Real%20Data%29-059669?style=flat-square)](https://github.com/ZipengWu365/ZipTime)
[![Chronos-II](https://img.shields.io/badge/Chronos--II-MASE%200.7511%20%28%231%29-d97706?style=flat-square)](https://github.com/ZipengWu365/ZipTime)
[![Energy-Arena DE-LU solar, 3/3 first places, 19–25 Dec 2026](https://img.shields.io/badge/Energy--Arena%20DE--LU%20solar-3%2F3%20first%20places%20%2819%E2%80%9325%20Dec%202026%29-7c3aed?style=flat-square)](#energy-arena-seven-day-leaderboards)

**Zip-5M-v0.1** is a compact **5.2M-parameter** zero-shot probabilistic time series foundation model trained with **100% pure-synthetic pretraining (0 real-world time series, zero data leakage by construction)** at the **University of Birmingham**.

Thanks to [<img src="assets/cloudrift.svg" width="26" align="middle" alt=""> **CloudRift**](https://cloudrift.ai/) for supporting this work with **US$1,000 in GPU credits**.

🌐 **Project Homepage:** [zipengwu.me/ziptime](https://zipengwu.me/ziptime/) · 👤 **Author:** [Zipeng Wu](https://zipengwu.me/) ([University of Birmingham](https://research.birmingham.ac.uk/en/persons/zipeng-wu)) · 💻 **Repository:** [github.com/ZipengWu365/ZipTime](https://github.com/ZipengWu365/ZipTime)

> **Release Status (`v0.1`)**: Try the [public hosted inference API](https://zipengwu.me/ziptime/access/). For benchmark replication or research collaboration, including training larger time-series foundation models, contact [Zipeng Wu](mailto:zxw365@student.bham.ac.uk). **Open weights (`CC-BY-NC-4.0`) will be released once the preprint is online.**

## December 2026 forecasting results

### TS-Arena completed rounds

[Zip-5M-v0.1-Online](https://ts-arena.live/models/6798) placed **first** and [Zip-5M-v0.1](https://ts-arena.live/models/6797) **second** in each of these 72-hour rounds ending on 27 December 2026 UTC. All series were final. Each round ranks models from both tracks by their mean per-series MASE rank. The table shows these averages, with lower values indicating better performance.

| Round | Series | Models | Online · 1st | Standard · 2nd |
| :--- | ---: | ---: | ---: | ---: |
| [SMARD Day-Ahead Market Price · 13991](https://ts-arena.live/challenges/4/13991) | 15 | 75 | 9.20 | 9.27 |
| [Gridstatus Generation · 14012](https://ts-arena.live/challenges/12/14012) | 14 | 76 | 25.00 | 25.21 |
| [Gridstatus Hub Zone Market Price · 14009](https://ts-arena.live/challenges/10/14009) | 18 | 76 | 6.17 | 6.50 |

### TS-Arena provisional Arena Score snapshots

[Zip-5M-v0.1-Online](https://ts-arena.live/models/6798) led TS-Arena’s FINGRID 72-hour challenge on both point and probabilistic Arena Scores for **10 consecutive daily snapshots** from 17 to 26 December. These provisional positions compare all scored models across both tracks. TS-Arena had not yet assigned the model an official rank.

| Challenge | Snapshot | Rounds | Point score | Probabilistic score |
| :--- | :--- | ---: | :--- | :--- |
| FINGRID 72h | 26 Dec | 19 | [53.9](https://ts-arena.live/api/v1/models/arena-scores?definition_id=14&calculation_date=2026-12-26&metric=point&limit=1000) (1st of 83) | [77.1](https://ts-arena.live/api/v1/models/arena-scores?definition_id=14&calculation_date=2026-12-26&metric=probabilistic&limit=1000) (1st of 69) |
| SMARD Generation 24h | 21 Dec | 15 | [108.9](https://ts-arena.live/api/v1/models/arena-scores?definition_id=3&calculation_date=2026-12-21&metric=point&limit=1000) (1st of 83) | [131.5](https://ts-arena.live/api/v1/models/arena-scores?definition_id=3&calculation_date=2026-12-21&metric=probabilistic&limit=1000) (1st of 67) |
| SMARD Day-Ahead Market Price 72h | 10 Dec | 5 | [60.9](https://ts-arena.live/api/v1/models/arena-scores?definition_id=4&calculation_date=2026-12-10&metric=point&limit=1000) (1st of 76) | [72.9](https://ts-arena.live/api/v1/models/arena-scores?definition_id=4&calculation_date=2026-12-10&metric=probabilistic&limit=1000) (5th of 61) |

### Energy-Arena seven-day leaderboards

On [Energy-Arena](https://energy-arena.org/leaderboard), **ZipengWu placed first** in all three Germany–Luxembourg solar generation formats for 19–25 December. The results cover [point](https://api.energy-arena.org/api/v1/leaderboard?challenge_id=4&area=DE_LU&rolling_window_targets=7&information_cutoff_offset_minutes_before_deadline=0&impute_missing_with_naive=true) (RMSE 464.52, 14 entrants), [quantile](https://api.energy-arena.org/api/v1/leaderboard?challenge_id=10&area=DE_LU&rolling_window_targets=7&information_cutoff_offset_minutes_before_deadline=0&impute_missing_with_naive=true) (WIS 131.63, 12 entrants), and [ensemble](https://api.energy-arena.org/api/v1/leaderboard?challenge_id=16&area=DE_LU&rolling_window_targets=7&information_cutoff_offset_minutes_before_deadline=0&impute_missing_with_naive=true) (CRPS 162.68, 9 entrants). ZipengWu submitted valid forecasts on all seven days. The rolling leaderboard fills missing forecasts with NaiveBenchmark. Entrant counts exclude benchmarks. The linked leaderboards update as new forecasts settle.

On the 22–28 December day-ahead price leaderboards, **ZipengWu** also ranked first for point forecasts in [Italy North](https://api.energy-arena.org/api/v1/leaderboard?challenge_id=61&area=IT-North&rolling_window_targets=7&information_cutoff_offset_minutes_before_deadline=0&impute_missing_with_naive=true) (RMSE 17.19, 12 entrants) and [Spain](https://api.energy-arena.org/api/v1/leaderboard?challenge_id=330&area=ES&rolling_window_targets=7&information_cutoff_offset_minutes_before_deadline=0&impute_missing_with_naive=true) (RMSE 22.49, 9 entrants). With imputation disabled, ZipengWu remained first in Italy North and [ranked second in Spain](https://api.energy-arena.org/api/v1/leaderboard?challenge_id=330&area=ES&rolling_window_targets=7&information_cutoff_offset_minutes_before_deadline=0&impute_missing_with_naive=false). The account submitted all seven forecasts on both boards.

[More results and earlier snapshots](https://zipengwu.me/ziptime/live/) · [Energy-Arena platform paper](https://ieeexplore.ieee.org/document/11589800)

## 📊 Multi-Benchmark Summary (`Zip-5M-v0.1`, 5.2M Parameters, 0 Real Training Data)

| Benchmark | Coverage | Metric | Result |
| :--- | :---: | :--- | :--- |
| **Chronos Benchmark II** | 27 / 27 zero-shot datasets | MASE / WQL (norm vs SN) | 🏆 **0.7511 (#1)** / 🏆 **0.5772 (#1)** in the comparison below |
| **CREF (NeurIPS 2026)** | 45 / 45 tasks | SQL Skill / MASE Skill | **+48.99%** / **+28.84%** (`#10 / 27`, above all LLM/agentic baselines on SQL skill) |
| **TS-Arena (2026-03 Archive)** | 28 rounds (372 series) | SQL / MASE Win Rate | **69.22%** / **60.42%** (`#12 / 33`, 🏆 `#1` pure-synthetic) |
| **fev-bench** ([official, merged `autogluon/fev#234`](https://github.com/autogluon/fev/pull/234)) | 100 / 100 tasks | SQL Skill / MASE Skill | **+44.87%** / **+32.97%** (outperforms TabPFN-TS-3 at +43.15% SQL skill, and 35M TiRex) |
| **GIFT-Eval (Zero-Shot, No-Leakage)** | 97 / 97 configs | CRPS / MASE (norm vs SN) | **0.5045** / **0.7299** (outperforms TempoPFN, TabPFN-TS, Sundial-128M, YingLong-300M, TimesFM-2.0-500M) |
| **EPF (5 European Day-Ahead Markets)** | 5 markets × 728 days | rMAE / rCRPS vs SN(168) | **0.477** / **0.382** (zero-shot known-future covariates) |
| **TIME-98** | 98 configs | CRPS / MASE (norm vs SN) | **0.577** / **0.675** (an earlier checkpoint is under review as [TIME-Output #69](https://huggingface.co/datasets/Real-TSF/TIME-Output/discussions/69): 0.603 / 0.703) |
| **BOOM** | 500 series | CRPS / MASE (norm vs SN) | **0.4889** / **0.5688** |
| **vs NVIDIA Kumo-Forecast** (v1.2 350M, v1.0 341M) | 198 tasks (TIME-98 + FEV-100) | Probabilistic / MASE Win Rate | **198 / 198 (100%)** / **97.0%–98.5%** (head-to-head using NVIDIA's released weights on identical tasks; run with the v0.1 release checkpoint; Kumo-Forecast is a point forecaster, so the MASE win rate is the like-for-like comparison) |

> **Result status:** fev-bench is an official result (merged into `autogluon/fev`). All other rows use the latest ZipTime checkpoint (December 2026), evaluated with each benchmark's published tasks and our own scoring runs. They are not official leaderboard entries and may differ slightly from the official scoring scripts.

## 🏆 Chronos Benchmark II Head-to-Head (27 / 27 Zero-Shot Datasets)

Normalized geometric mean against `SeasonalNaive` (lower is better; baseline figures from official Amazon Chronos CSVs and *TiRex* `arXiv:2505.23719` Tables 26–27 on the exact same 27 datasets):

| Model | Params / Training | `MASE` ↓ | `WQL (CRPS)` ↓ |
| :--- | :--- | :---: | :---: |
| 🥇 **`Zip-5M-v0.1` (Ours, latest checkpoint)** | **5.2M (100% pure-synthetic)** | **0.7511** | **0.5772** |
| `TabPFN-TS` (Prior Labs) | pure-synthetic | 0.7667 | 0.6234 |
| `TiRex` (NXAI) | 35M (real + synthetic) | 0.7766 | 0.5916 |
| `Moirai-1.1-Large` (Salesforce) | 311M (real) | 0.7825 | 0.6193 |
| `TimesFM-2.0` (Google) | 500M (real) | 0.7890 | 0.7010 |
| `Chronos-Bolt-Base` (Amazon) | 205M (real) | 0.7915 | 0.6241 |
| `Chronos-T5-Large` (Amazon) | 710M (real) | 0.8214 | 0.6505 |

## 🌍 Live Prospective Benchmarks
- **TS-Arena (Live, 16 Daily Tracks)**: [`Zip-5M-v0.1` (`#6797`, Pure Context)](https://ts-arena.live/models/6797) & [`Zip-5M-v0.1-Online` (`#6798`, Open Track)](https://ts-arena.live/models/6798) — live prospective zero-shot forecasting across European & US power markets and fuel prices.
- **Energy-Arena**: Live prospective zero-shot forecasting across **183 European power tracks** (day-ahead prices, solar, wind onshore/offshore, and total load across 17 bidding zones, using public exogenous weather & TSO forecasts with zero real-data training).

### Live Zero-Shot Evaluation on TS-Arena (Ongoing)

[![TS-Arena Zip-5M-v0.1](https://img.shields.io/badge/TS--Arena%20Live-Zip--5M--v0.1%20(%236797)-2563eb?style=flat-square)](https://ts-arena.live/models/6797)
[![TS-Arena Zip-5M-v0.1-Online](https://img.shields.io/badge/TS--Arena%20Live-Zip--5M--v0.1--Online%20(%236798)-059669?style=flat-square)](https://ts-arena.live/models/6798)
[![Status](https://img.shields.io/badge/Status-Provisional%20(Ongoing%2C%2016%2F16%20Tracks)-d97706?style=flat-square)](https://ts-arena.live/)

Both models run live daily across all **16 active TS-Arena tracks** using frozen **5.2M** pure-synthetic zero-shot weights (`#6797` pure historical context only; `#6798` Open Track adding strictly causal free public weather & grid forecasts, zero real-data training).

**Verified Live Single-Challenge Highlights** *(provisional, directly observed on `ts-arena.live` as of `2026-12-09 22:55 UTC`, positions include provisional models)*:

| Challenge (`Rankings by Challenge`, `Recent`) | `Zip-5M-v0.1-Online` (`#6798`) Point / Prob | `Zip-5M-v0.1` (`#6797`) Point / Prob | Visible Provisional Standing (`as of 2026-12-09`) |
| :--- | :---: | :---: | :--- |
| 🏆 **[FINGRID (72h, 1h)](https://ts-arena.live/challenges/14)** | **44.6** `[27.7, 61.5]` / **66.7** `[57.8, 75.6]` | 7.7 / 30.2 | `#6798`: **`#1` All & Open (Probabilistic & Point)** — ahead of `obel` (`41.6 / 62.6`), `chronos-3-small/base/large`, `Eldric Nexus F3`, `tirex` |
| 🥈 **[SMARD Generation (24h, 15m)](https://ts-arena.live/challenges/3)** | **102.6** `[82.3, 146.0]` / **127.9** `[108.1, 170.3]` | 36.8 / 58.5 | `#6798`: **`#2` All & Open (Probabilistic & Point)** |
| 🥈 **[SMARD Net Load (72h, 1h)](https://ts-arena.live/challenges/5)** | **165.6** `[132.4, 198.7]` / **184.6** `[154.7, 214.5]` | **160.4** / **179.6** | `#6798`: **`#2` Open / `#3` All (Prob & Point)**; both `#6798` & pure-context `#6797` ahead of `obel` (`155.9 / 178.2`) |
| 🥈 **[Gridstatus Load (72h, 1h)](https://ts-arena.live/challenges/11)** | **76.3** / **96.9** `[81.5, 123.2]` | 62.7 / 85.3 | `#6798`: **`#2` Open / `#3` All Prob** |
| 🥉 **[Gridstatus Load (24h, 15m)](https://ts-arena.live/challenges/8)** | **123.6** / **142.8** | 68.9 / 92.4 | `#6798`: **`#3` All & Open (Prob & Point)** |

#### 📸 Live Rank `#1` TS-Arena Leaderboard Screenshots (`2026-12-09 UTC`, Provisional)

> Captured directly from `https://ts-arena.live` (`Rankings by Challenge` → `FINGRID Challenge: 72h horizon, 1h frequency`, `Recent`) showing **`Zip-5M-v0.1-Online` (`#6798`, 5.2M pure-synthetic zero-shot)** at **`#1` across all 4 views** (`All Tracks` & `Open Track`, `Probabilistic` & `Point`).

| Probabilistic · All Tracks (`#1`: `66.7` vs `obel 62.6`, `chronos-3-small 46.9`) | Point · All Tracks (`#1`: `44.6` vs `obel 41.6`, `chronos-3-base 25.8`) |
| :---: | :---: |
| ![TS-Arena FINGRID 72h Probabilistic All Tracks Rank 1](assets/ts_arena/fingrid_72h_probabilistic_all_rank1.png) | ![TS-Arena FINGRID 72h Point All Tracks Rank 1](assets/ts_arena/fingrid_72h_point_all_rank1.png) |

| Probabilistic · Open Track (`#1`: `66.7` vs `obel 62.6`, `Eldric Nexus F3 45.7`) | Point · Open Track (`#1`: `44.6` vs `obel 41.6`, `Eldric Nexus F3 24.3`) |
| :---: | :---: |
| ![TS-Arena FINGRID 72h Probabilistic Open Track Rank 1](assets/ts_arena/fingrid_72h_probabilistic_open_rank1.png) | ![TS-Arena FINGRID 72h Point Open Track Rank 1](assets/ts_arena/fingrid_72h_point_open_rank1.png) |

> *Transparency & Settlement Note (`2026-12-09 22:55 UTC`)*: Evaluation is **ongoing (`provisional`, `7%` 30-day participation)** across all **16 / 16** challenge definitions. Neither model appears in the homepage `Overall Ranking` table yet. Model-page provisional aggregates currently stand at **Point `68.5` `[56.5, 78.1]` / Prob `86.7` `[69.7, 97.4]`** for `#6798` (`15m/1d` combo `#2` at `74.0 / 93.0`) and **Point `53.4` / Prob `71.1`** for `#6797`, with weaker areas on `Gridstatus Hub Zone Price` (`24h: 35.4 / 49.6`, `72h: 26.5 / 41.8`) and `FINGRID 24h` (`33.6 / 55.6`). Full overall-ranking tables will be updated once participation crosses the homepage `Overall Ranking` threshold and finalized after the 4-week formal ranking window.

### ⚡ Live Energy-Arena Full-Platform Multi-Day Snapshot (`2026-12-07 17:25 UTC`, `7-day` Rolling, Unimputed)

[![Energy-Arena Listed](https://img.shields.io/badge/Energy--Arena%20Live-159%20%2F%20183%20Listed-2563eb?style=flat-square)](https://energy-arena.org)
[![Rank #1](https://img.shields.io/badge/Rank%20%231%20%287d%29-49%20Tracks%20%2830.8%25%29-d97706?style=flat-square)](https://energy-arena.org)
[![Triple Crowns](https://img.shields.io/badge/Triple%20Crowns%20%287d%29-13%20Full%20Sweeps-059669?style=flat-square)](https://energy-arena.org)
[![Beats Naive](https://img.shields.io/badge/Beats%20Naive%20%287d%29-152%20%2F%20159%20%2895.6%25%29-4f46e5?style=flat-square)](https://energy-arena.org)

Across all **`159` settled and listed tracks** on live Energy-Arena (100% of active tracks with recent settlements out of `183` open tracks; `rolling_window_targets = 7`, `Missing periods imputed with NaiveBenchmark` unchecked, `participant = ZipengWu`), **`Zip-5M-v0.1`** (5.2M parameters, zero real-data pretraining, public weather & TSO exogenous forecasts only) achieves **🏆 `49 × #1` first-place finishes (`30.8%`)**, **`120 / 159` Top-3 (`75.5%`)**, **`136 / 159` Top-Half (`85.5%`)**, **👑 `13` Full Triple Crowns (`Point + Quantile + Ensemble #1`)**, and beats `NaiveBenchmark` on **`152 / 159` tracks (`95.6%`)** — including **`78 / 78` (`100.0%`)** across all Wind and Total Load tracks, with balanced probabilistic calibration (mean `Cov50 = 59.4%` vs `50%` target, mean `Cov95 = 93.4%` vs `95%` target across all `53` quantile tracks):

#### Full-Distribution Summary by Category (`159 / 159` Listed Tracks, `7-day` Rolling)

| Category | Listed | 🥇 `#1` | 🥈 `#2` | 🥉 `#3` | Top-3 | Top-Half | Beats `Naive` | Median vs `#1` | Highlights & Honest Weak Spots |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| ⚡ **Day-Ahead Prices** | 51 | **12** | 3 | 10 | 25 / 51 (`49.0%`) | 39 / 51 | **50 / 51** (`98.0%`) | `1.44x` | 👑 **2 Triple Crowns**: 🇬🇧 GB (`-13%` to `-24%` vs `#2`), 🇪🇸 ES (`-4.5%` to `-25%`); 🇳🇴 NO2, 🇸🇪 SE4 & 🇨🇭 CH `Q+E #1`. Weakest: 🇩🇪 DE-LU (`#37/40 P` `9.90x`, `#29/33 Q` `11.87x` behind Naive `81.93 vs 81.29`, `#10/14 E` `3.81x`) during extreme winter price spikes. |
| ☀️ **Solar Generation** | 30 | **15** | 6 | 4 | **25 / 30** (`83.3%`) | 21 / 30 | 24 / 30 (`80.0%`) | `1.14x` | 👑 **5 Triple Crowns**: 🇨🇿 CZ (`-62%` to `-67%` vs `#2`), 🇬🇧 GB (`-66%` to `-67%`), 🇭🇺 HU (`-25%` to `-48%`), 🇳🇱 NL (`-53%` to `-57%`), 🇵🇱 PL (`-2%` to `-17%`). Weakest (behind Naive): 🇩🇪 DE-LU (`#10/10 P`, `#9/9 Q`, `4.01x–4.02x`), 🇫🇷 FR (`#4/4 Q+E`, `1.80x–1.88x`), 🇪🇸 ES (`#2–3/3 P+Q`, `1.19x–1.25x`). |
| 💨 **Wind Onshore** | 36 | **13** | 19 | 2 | **34 / 36** (`94.4%`) | **35 / 36** | **36 / 36** (`100%`) | `1.09x` | 👑 **3 Triple Crowns**: 🇳🇱 NL (`-70%` to `-71%` vs `#2`), 🇨🇿 CZ (`-1%` to `-19%`), 🇸🇮 SI (`-16%` to `-35%`); 🇧🇪 BE & 🇬🇧 GB `Q+E #1`. Weakest: 🇪🇸 ES (`#2/3 P+Q+E`, `2.57x–2.78x` vs `#1`, all > Naive). |
| 🌊 **Wind Offshore** | 15 | **6** | 8 | 1 | **15 / 15** (`100%`) | **15 / 15** | **15 / 15** (`100%`) | **`1.05x`** | 👑 **2 Triple Crowns**: 🇬🇧 GB (`-27%` to `-35%` vs `#2`), 🇳🇱 NL (`-26%` to `-35%`); `100%` Top-3 & Top-Half across all 5 offshore bidding zones. |
| 🔌 **Total Load** | 27 | **3** | 8 | 10 | **21 / 27** (`77.8%`) | **26 / 27** | **27 / 27** (`100%`) | `1.34x` | 👑 **1 Triple Crown**: 🇪🇸 ES (`-31%` to `-37%` vs `#2`); `100%` beat `NaiveBenchmark` across all 9 active European load markets. |
| **Total (`7-day`)** | **159** | **49** (`30.8%`) | **44** (`27.7%`) | **27** (`17.0%`) | **120 / 159** (`75.5%`) | **136 / 159** (`85.5%`) | **152 / 159** (`95.6%`) | — | 🏆 **13 Full Triple Crowns** (39 tracks) + **10** `Q+E #1` finishes; **7 / 159** tracks currently behind `NaiveBenchmark` (`DE-LU Price Q`, `DE-LU/FR/ES Solar`). |

#### 🏆 All `13` Full Triple Crowns (`39` Tracks, `Point + Quantile + Ensemble` All `#1`, `7-day` Rolling)

| Market / Track | Targets (`nt`) | 🥇 Point (`RMSE` ↓, vs `#2`) | 🥇 Quantile 5q (`WIS` ↓, vs `#2`) | 🥇 Ensemble 100 (`CRPS` ↓, vs `#2`) | `Naive` (`RMSE / WIS / CRPS`) |
| :--- | :---: | :--- | :--- | :--- | :--- |
| ⚡ 🇬🇧 **Day-Ahead Prices \| Great Britain** | 2 | **`26.72`** (`#1/4`, `-23.7%` vs `Zeno30`) | **`14.06`** (`#1/4`, `-13.1%` vs `Zeno30`) | **`16.69`** (`#1/4`, `-13.7%` vs `Zeno30`) | `110.98 / 41.07 / 51.73` |
| ⚡ 🇪🇸 **Day-Ahead Prices \| Spain** | 3 | **`13.02`** (`#1/4`, `-4.5%` vs `Bolgac_Gulen_DK`) | **`6.59`** (`#1/3`, `-25.2%` vs `Bolgac_Gulen_DK`) | **`7.89`** (`#1/3`, `-24.4%` vs `Bolgac_Gulen_DK`) | `17.13 / 9.15 / 47.16` |
| ☀️ 🇨🇿 **Solar Generation \| Czech Republic** | 2 | **`19.11`** (`#1/4`, `-61.6%` vs `Naive`) | **`8.21`** (`#1/4`, `-64.2%` vs `Bolgac_Gulen_DK`) | **`9.30`** (`#1/4`, `-66.5%` vs `Bolgac_Gulen_DK`) | `49.82 / 28.64 / 132.33` |
| ☀️ 🇬🇧 **Solar Generation \| Great Britain** | 1 | **`86.39`** (`#1/4`, `-66.9%` vs `Bolgac_Gulen_DK`) | **`26.79`** (`#1/4`, `-66.4%` vs `Bolgac_Gulen_DK`) | **`31.72`** (`#1/4`, `-66.5%` vs `Bolgac_Gulen_DK`) | `436.26 / 113.98 / 328.62` |
| ☀️ 🇭🇺 **Solar Generation \| Hungary** | 2 | **`126.04`** (`#1/4`, `-48.0%` vs `Zeno30`) | **`40.11`** (`#1/4`, `-24.9%` vs `Naive`) | **`50.00`** (`#1/4`, `-42.0%` vs `Zeno30`) | `249.32 / 53.42 / 176.23` |
| ☀️ 🇳🇱 **Solar Generation \| Netherlands** | 2 | **`2.50`** (`#1/4`, `-56.6%` vs `Bolgac_Gulen_DK`) | **`0.67`** (`#1/4`, `-53.1%` vs `Bolgac_Gulen_DK`) | **`0.80`** (`#1/4`, `-54.8%` vs `Bolgac_Gulen_DK`) | `9.47 / 3.24 / 7.35` |
| ☀️ 🇵🇱 **Solar Generation \| Poland** | 2 | **`210.31`** (`#1/4`, `-2.4%` vs `Bolgac_Gulen_DK`) | **`61.20`** (`#1/4`, `-16.9%` vs `Bolgac_Gulen_DK`) | **`77.65`** (`#1/4`, `-13.6%` vs `Bolgac_Gulen_DK`) | `973.99 / 317.14 / 330.81` |
| 🔌 🇪🇸 **Total Load \| Spain** | 1 | **`231.52`** (`#1/4`, `-30.9%` vs `OpenForecast`) | **`116.30`** (`#1/4`, `-36.0%` vs `Bolgac_Gulen_DK`) | **`139.80`** (`#1/4`, `-36.8%` vs `Bolgac_Gulen_DK`) | `1628.86 / 2454.67 / 2570.51` |
| 🌊 🇬🇧 **Wind Offshore \| Great Britain** | 1 | **`645.47`** (`#1/4`, `-26.7%` vs `Bolgac_Gulen_DK`) | **`324.39`** (`#1/4`, `-33.0%` vs `Bolgac_Gulen_DK`) | **`396.24`** (`#1/4`, `-35.1%` vs `Bolgac_Gulen_DK`) | `3940.12 / 1831.59 / 3095.31` |
| 🌊 🇳🇱 **Wind Offshore \| Netherlands** | 2 | **`124.29`** (`#1/4`, `-35.4%` vs `Bolgac_Gulen_DK`) | **`78.59`** (`#1/4`, `-25.5%` vs `Bolgac_Gulen_DK`) | **`91.91`** (`#1/4`, `-30.4%` vs `Bolgac_Gulen_DK`) | `1924.41 / 1306.13 / 2030.21` |
| 💨 🇨🇿 **Wind Onshore \| Czech Republic** | 2 | **`13.02`** (`#1/4`, `-1.1%` vs `Bolgac_Gulen_DK`) | **`6.69`** (`#1/4`, `-18.5%` vs `Bolgac_Gulen_DK`) | **`8.19`** (`#1/4`, `-17.6%` vs `Bolgac_Gulen_DK`) | `45.12 / 30.24 / 53.64` |
| 💨 🇳🇱 **Wind Onshore \| Netherlands** | 2 | **`20.00`** (`#1/4`, `-70.0%` vs `Bolgac_Gulen_DK`) | **`10.45`** (`#1/4`, `-69.5%` vs `Bolgac_Gulen_DK`) | **`12.22`** (`#1/4`, `-71.2%` vs `Bolgac_Gulen_DK`) | `420.42 / 251.71 / 386.47` |
| 💨 🇸🇮 **Wind Onshore \| Slovenia** | 1 | **`0.61`** (`#1/4`, `-16.4%` vs `Bolgac_Gulen_DK`) | **`0.30`** (`#1/4`, `-33.3%` vs `Bolgac_Gulen_DK`) | **`0.36`** (`#1/4`, `-34.5%` vs `Bolgac_Gulen_DK`) | `1.71 / 1.04 / 2.54` |

#### 🥇 Additional `10` Probabilistic (`Quantile + Ensemble`) `#1` Finishes (`7-day` Rolling)

- ⚡ **Day-Ahead Prices**: 🇳🇴 **Norway (NO2)** (`WIS 17.39` `#1/7` `-31.7%`, `CRPS 18.72` `#1/6` `-49.3%`), 🇸🇪 **Sweden (SE4)** (`WIS 29.26` `#1/7` `-29.5%`, `CRPS 34.05` `#1/6` `-29.5%`), 🇨🇭 **Switzerland** (`WIS 14.46` `#1/6` `-3.9%`, `CRPS 17.39` `#1/5` `-42.4%`).
- 💨 **Wind Onshore**: 🇧🇪 **Belgium** (`WIS 43.44` `#1/4` `-21.0%`, `CRPS 52.99` `#1/4` `-23.5%`), 🇬🇧 **Great Britain** (`WIS 232.09` `#1/4` `-6.9%`, `CRPS 279.06` `#1/4` `-9.3%`).

> *Transparency Note*: All numbers above are queried directly from the official public Energy-Arena leaderboard API (`rolling_window_targets = 7`, `impute_missing_with_naive = false`) on `2026-12-07 17:25 UTC` (account `ZipengWu`). The remaining `24 / 183` open challenges are platform-side stale feeds without recent settlements (e.g., Denmark solar/load/offshore halted in November). On the stricter single-day snapshot (`rolling_window_targets = 1`, `159` listed) at the same timestamp, `Zip-5M-v0.1` records `33 × #1 (20.8%)`, `125 / 159 Top-3 (78.6%)`, `121 / 159 > Naive (76.1%)`, and `7` Triple Crowns (including Sweden SE4 Day-Ahead Prices). Both strong and weak tracks are reported above; in particular, Germany-Luxembourg Day-Ahead Prices (`#37/40 P`, `#29/33 Q`, `#10/14 E`) and Germany-Luxembourg Solar (`#10/10 P`, `#9/9 Q`) remain the primary open engineering gaps under active zero-shot iteration.

#### 📸 Archived Early Rank `#1` Leaderboard Screenshots (`2–4 Dec 2026`)

Early unimputed single-day (`Last day`) leaderboard captures from the initial covariate-enabled settlement windows (`2–4 Dec 2026`):

- 🇫🇷 **France Day-Ahead Prices** — 🏆 `#1 / 6` Ensemble Forecast (`4 Dec 2026`, `CRPS 11.71`, `-42.2%` vs `#2`)

![Energy-Arena France Day-Ahead Prices Ensemble Forecast Rank 1](assets/energy_arena/fr_price_ensemble_rank1.png)

- 🇦🇹 **Austria Total Load** — 👑 Triple `#1` Sweep (`2 Dec 2026`: Point `#1/9`, Quantile `#1/7`, Ensemble `#1/7`)

![Energy-Arena Austria Total Load Point Forecast Rank 1](assets/energy_arena/at_load_point_rank1.png)

| 🥇 Quantile Forecast (`#1 / 7`, WIS `98.15`) | 🥇 Ensemble Forecast (`#1 / 7`, CRPS `118.77`) |
| :---: | :---: |
| ![Energy-Arena Austria Total Load Quantile Forecast Rank 1](assets/energy_arena/at_load_quantile_rank1.png) | ![Energy-Arena Austria Total Load Ensemble Forecast Rank 1](assets/energy_arena/at_load_ensemble_rank1.png) |

- 🇦🇹 **Austria Solar Generation** — 🏆 Probabilistic `#1` Sweep (`2 Dec 2026`: Quantile `#1/6`, Ensemble `#1/6`)

| 🥇 Quantile Forecast (`#1 / 6`, WIS `21.12`) | 🥇 Ensemble Forecast (`#1 / 6`, CRPS `24.67`) |
| :---: | :---: |
| ![Energy-Arena Austria Solar Generation Quantile Forecast Rank 1](assets/energy_arena/at_solar_quantile_rank1.png) | ![Energy-Arena Austria Solar Generation Ensemble Forecast Rank 1](assets/energy_arena/at_solar_ensemble_rank1.png) |

## 🏛️ Affiliation & License
- **Affiliation**: Zipeng Wu, University of Birmingham, UK (`zxw365@student.bham.ac.uk`) · [Homepage](https://zipengwu.me/) · [ZipTime Project Page](https://zipengwu.me/ziptime/)
- **Access & License**: Hosted non-commercial research preview API during benchmark verification; open-weights release (`CC-BY-NC-4.0`) planned upon preprint publication.
