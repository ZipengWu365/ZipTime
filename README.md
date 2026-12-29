# ⚡ ZipTime (`Zip-5M-v0.1`)

[![Project Page](https://img.shields.io/badge/Project-zipengwu.me%2Fziptime-0f172a?style=flat-square&logo=googlechrome&logoColor=white)](https://zipengwu.me/ziptime/)
[![Parameters](https://img.shields.io/badge/Parameters-5.2M-2563eb?style=flat-square)](https://github.com/ZipengWu365/ZipTime)
[![Training Data](https://img.shields.io/badge/Pretraining-100%25%20Pure--Synthetic%20%280%20Real%20Data%29-059669?style=flat-square)](https://github.com/ZipengWu365/ZipTime)
[![Chronos-II](https://img.shields.io/badge/Chronos--II-MASE%200.7511%20%28%231%29-d97706?style=flat-square)](https://github.com/ZipengWu365/ZipTime)
[![TS-Arena Global 28 Dec 2026](https://img.shields.io/badge/TS--Arena%20%2828%20Dec%29-Global%20%234%2F69%20%7C%2072h%20%232%2F69-0f766e?style=flat-square)](#ts-arena-overall-and-72-hour-standings)
[![Energy-Arena 29 Dec 2026](https://img.shields.io/badge/Energy--Arena%20%2829%20Dec%2C%207d%29-26x%20%231%20%7C%205%20Triple%20Crowns-7c3aed?style=flat-square)](#energy-arena-seven-day-and-30-day-leaderboards)

**Zip-5M-v0.1** is a compact **5.2M-parameter** zero-shot probabilistic time series foundation model trained with **100% pure-synthetic pretraining (0 real-world time series, zero data leakage by construction)** at the **University of Birmingham**.

Thanks to [<img src="assets/cloudrift.svg" width="26" align="middle" alt=""> **CloudRift**](https://cloudrift.ai/) for supporting this work with **US$1,000 in GPU credits**.

🌐 **Project Homepage:** [zipengwu.me/ziptime](https://zipengwu.me/ziptime/) · 👤 **Author:** [Zipeng Wu](https://zipengwu.me/) ([University of Birmingham](https://research.birmingham.ac.uk/en/persons/zipeng-wu)) · 💻 **Repository:** [github.com/ZipengWu365/ZipTime](https://github.com/ZipengWu365/ZipTime)

> **Release Status (`v0.1`)**: Try the [public hosted inference API](https://zipengwu.me/ziptime/access/). For benchmark replication or research collaboration, including training larger time-series foundation models, contact [Zipeng Wu](mailto:zxw365@student.bham.ac.uk). **Open weights (`CC-BY-NC-4.0`) will be released once the preprint is online.**

## December 2026 live forecasting results

*Last verified directly from the public TS-Arena and Energy-Arena APIs on **29 December 2026 (00:43 UTC)**.*

### TS-Arena overall and 72-hour standings

As of **28 December 2026**, both 5.2M models rank inside the **Global Top 10** across all 16 active TS-Arena challenges (`350–354` completed rounds, `4,338–4,378` scored tasks). Positions compare all eligible scored models across both tracks; TS-Arena still labels both entries **provisional** while the 4-week formal ranking window completes.

- **[Zip-5M-v0.1-Online](https://ts-arena.live/models/6798) (`#6798`)** stands **4th of 69** on Global Probabilistic (**97.4**) and **4th of 83** on Global Point (**78.4**) — above every officially ranked model except `#1 obel` (`102.0` / `81.9`). Across **all 72-hour challenges combined (`1h / 3 days`, 153 rounds)**, it places **2nd of 69** Probabilistic (**95.6**) and **2nd of 83** Point (**77.0**), ahead of official `#1 obel` (`94.8` / `74.4`).
- **[Zip-5M-v0.1](https://ts-arena.live/models/6797) (`#6797`, pure historical context, no exogenous covariates)** stands **10th of 69** on Global Probabilistic (**83.9**) and **10th of 83** on Global Point (**65.6**) — outscoring every Reference-track model including `ci-proto` (`83.5` / `63.5`), `TimeH2O-v1`, `Simons-297M`, `Chronos-2`, `Chronos-3 Large (1.5B)`, `Chronos-3 Base`, and `Timestral-209M`.

| Scope (`28 Dec 2026`, provisional) | Rounds (`#6798`) | `Zip-5M-v0.1-Online` (`#6798`) Point / Prob | `Zip-5M-v0.1` (`#6797`) Point / Prob | Position vs officially ranked models |
| :--- | ---: | :--- | :--- | :--- |
| **Global (all 16 challenges)** | 350 | [**78.4**](https://ts-arena.live/api/v1/models/arena-scores?calculation_date=2026-12-28&metric=point&limit=1000) (#4/83) / [**97.4**](https://ts-arena.live/api/v1/models/arena-scores?calculation_date=2026-12-28&metric=probabilistic&limit=1000) (#4/69) | **65.6** (#10/83) / **83.9** (#10/69) | `#6798`: **#2** (behind `#1 obel`); `#6797`: **#2** |
| **All 72-hour tracks (`1h / 3d`)** | 153 | [**77.0**](https://ts-arena.live/api/v1/models/arena-scores?frequency_horizon=01%3A00%3A00%3A%3A3%20days&calculation_date=2026-12-28&metric=point&limit=1000) (**#2/83**) / [**95.6**](https://ts-arena.live/api/v1/models/arena-scores?frequency_horizon=01%3A00%3A00%3A%3A3%20days&calculation_date=2026-12-28&metric=probabilistic&limit=1000) (**#2/69**) | **61.8** (#10/83) / **80.2** (#10/69) | `#6798`: **#1** (ahead of `obel 74.4 / 94.8`) |
| **SMARD Generation 24h (`15m`)** | 22 | [**108.7**](https://ts-arena.live/api/v1/models/arena-scores?definition_id=3&calculation_date=2026-12-28&metric=point&limit=1000) (**#2/83**) / [**131.5**](https://ts-arena.live/api/v1/models/arena-scores?definition_id=3&calculation_date=2026-12-28&metric=probabilistic&limit=1000) (**#2/69**) | 69.6 (#11/83) / 90.8 (#11/69) | `#6798`: **#1** (ahead of `obel 103.4 / 126.1`) |
| **SMARD Generation 72h (`1h`)** | 22 | [**102.6**](https://ts-arena.live/api/v1/models/arena-scores?definition_id=6&calculation_date=2026-12-28&metric=point&limit=1000) (**#3/86**) / [**123.0**](https://ts-arena.live/api/v1/models/arena-scores?definition_id=6&calculation_date=2026-12-28&metric=probabilistic&limit=1000) (**#3/70**) | 63.5 (#10/86) / 85.3 (#10/70) | `#6798`: **#1** (ahead of `obel 89.8 / 113.6`) |
| **Gridstatus Hub Zone Price 24h (`15m`)** | 24 | 33.0 (#7/84) / 51.5 (#4/70) | [**35.3**](https://ts-arena.live/api/v1/models/arena-scores?definition_id=7&calculation_date=2026-12-28&metric=point&limit=1000) (**#2/84**) / [**51.9**](https://ts-arena.live/api/v1/models/arena-scores?definition_id=7&calculation_date=2026-12-28&metric=probabilistic&limit=1000) (**#2/70**) | `#6797`: **#2** (behind `#1 obel`) |
| **FINGRID 72h (`1h`)** | 21 | [**55.8**](https://ts-arena.live/api/v1/models/arena-scores?definition_id=14&calculation_date=2026-12-28&metric=point&limit=1000) (#4/84) / [**78.9**](https://ts-arena.live/api/v1/models/arena-scores?definition_id=14&calculation_date=2026-12-28&metric=probabilistic&limit=1000) (#4/70) | 28.2 (#10/84) / 50.8 (#10/70) | `#6798`: **#1** (ahead of `obel 39.6 / 60.9`); **#1 overall for 10 consecutive days (17–26 Dec)** |

### TS-Arena completed rounds (27–28 Dec 2026)

Across **27–28 December 2026 UTC**, ZipTime recorded **7 all-final first-place round finishes** (among 75–76 models across both tracks), including **5 rounds where both ZipTime models finished 1st and 2nd** on mean per-series MASE rank (lower is better; SQL probabilistic mean rank shown alongside).

| Round (all series final) | Ended (UTC) | Series / Models | Online (`#6798`) MASE (SQL) | Base (`#6797`) MASE (SQL) |
| :--- | :--- | :---: | :--- | :--- |
| [Gridstatus Generation 24h · 14059](https://ts-arena.live/challenges/9/14059) | 28 Dec 20:30 | 14 / 76 | 23.57 #3 (**19.21 #2**) | **19.93 #1** (**17.29 #1**) |
| [Gridstatus Load 72h · 14019](https://ts-arena.live/challenges/11/14019) | 28 Dec 10:00 | 11 / 76 | **6.27 #1 tie** (4.64 #2 tie) | **6.27 #1 tie** (4.64 #2 tie) |
| [Gridstatus Load 24h · 14049](https://ts-arena.live/challenges/8/14049) | 28 Dec 08:30 | 11 / 76 | **11.64 #2** (9.55 #3) | **11.27 #1** (9.45 #2) |
| [SMARD Day-Ahead Market Price 72h · 13991](https://ts-arena.live/challenges/4/13991) | 27 Dec 22:00 | 15 / 75 | **9.20 #1** (**5.00 #1**) | **9.27 #2** (**5.20 #2**) |
| [Gridstatus Generation 72h · 14012](https://ts-arena.live/challenges/12/14012) | 27 Dec 21:00 | 14 / 76 | **25.00 #1** (**23.57 #1**) | **25.21 #2** (**24.00 #2**) |
| [SMARD Generation 72h · 14013](https://ts-arena.live/challenges/6/14013) | 27 Dec 21:00 | 12 / 76 | **11.50 #1 tie** (12.58 #2 tie) | **11.50 #1 tie** (12.58 #2 tie) |
| [Gridstatus Hub Zone Market Price 72h · 14009](https://ts-arena.live/challenges/10/14009) | 27 Dec 18:00 | 18 / 76 | **6.17 #1** (**4.11 #1**) | **6.50 #2** (**4.33 #2**) |

### Energy-Arena seven-day and 30-day leaderboards

On [Energy-Arena](https://energy-arena.org/leaderboard) as of **29 December 2026 (00:43 UTC)** (`ZipengWu`, `7/7` valid submissions across all 165 active settled tracks, default 7-day rolling window with `NaiveBenchmark` imputation for missing entrants; entrant counts exclude benchmarks):

- **26 first-place finishes (`15.8%`)**, **106 / 165 Top-3 (`64.2%`)**, **126 / 165 Top-Half (`76.4%`)**, **153 / 165 beating `NaiveBenchmark` (`92.7%`)**, and **5 Full Triple Crowns** (Point + Quantile + Ensemble all `#1`): **Austria Solar** (`22–28 Dec`, 8 entrants), **Czech Republic Solar** (`22–28 Dec`, 5 entrants), **Belgium Wind Onshore** (`21–27 Dec`, 4 entrants, also unimputed Triple Crown), **Great Britain Wind Onshore** (`21–27 Dec`, 3–4 entrants, also unimputed Triple Crown), and **Poland Wind Offshore** (`21–27 Dec`, 4 entrants).
- **Crowded-board probabilistic sweeps**:
  - **Germany–Luxembourg Solar (`20–26 Dec`)**: **1st of 12** [quantile](https://api.energy-arena.org/api/v1/leaderboard?challenge_id=10&area=DE_LU&rolling_window_targets=7&information_cutoff_offset_minutes_before_deadline=0&impute_missing_with_naive=true) (WIS `157.35`, `-14.7%` vs `#2`), **1st of 9** [ensemble](https://api.energy-arena.org/api/v1/leaderboard?challenge_id=16&area=DE_LU&rolling_window_targets=7&information_cutoff_offset_minutes_before_deadline=0&impute_missing_with_naive=true) (CRPS `194.32`, `-9.4%` vs `#2`), and **1st of 14** [point without imputation](https://api.energy-arena.org/api/v1/leaderboard?challenge_id=4&area=DE_LU&rolling_window_targets=7&information_cutoff_offset_minutes_before_deadline=0&impute_missing_with_naive=false) (RMSE `549.98`; `#2/14` with imputation behind a `3/7` entrant). *(In the preceding `19–25 Dec` window, ZipengWu swept all three DE–LU solar formats `#1`.)*
  - **Italy North Day-Ahead Prices (`23–29 Dec`)**: **1st of 11** [quantile](https://api.energy-arena.org/api/v1/leaderboard?challenge_id=62&area=IT-North&rolling_window_targets=7&information_cutoff_offset_minutes_before_deadline=0&impute_missing_with_naive=true) (WIS `8.37`), **1st of 9** [ensemble](https://api.energy-arena.org/api/v1/leaderboard?challenge_id=63&area=IT-North&rolling_window_targets=7&information_cutoff_offset_minutes_before_deadline=0&impute_missing_with_naive=true) (CRPS `10.15`), and **2nd of 12** [point](https://api.energy-arena.org/api/v1/leaderboard?challenge_id=61&area=IT-North&rolling_window_targets=7&information_cutoff_offset_minutes_before_deadline=0&impute_missing_with_naive=true) (RMSE `17.27`, behind a `6/7` entrant; `#3` on all three without imputation).
- **30-day rolling stability (`29 Dec 2026`, `165` settled tracks, `23/30` participation since launch)**: beats `NaiveBenchmark` on **155 / 165 tracks (`93.9%`)** with imputation (`101 / 165` Top-3, `133 / 165` Top-Half, `7 × #1`, Hungary Solar Triple Crown) and **156 / 165 tracks (`94.5%`)** without imputation — including **51 / 51 (`100%`) of Day-Ahead Price tracks** and **15 / 15 (`100%`) of Offshore Wind tracks** (`12 × #1`, Great Britain & Hungary Solar Triple Crowns).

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

### Live Zero-Shot Evaluation on TS-Arena (`2026-12-28`, Provisional)

[![TS-Arena Zip-5M-v0.1](https://img.shields.io/badge/TS--Arena%20Live-Zip--5M--v0.1%20(%236797)-2563eb?style=flat-square)](https://ts-arena.live/models/6797)
[![TS-Arena Zip-5M-v0.1-Online](https://img.shields.io/badge/TS--Arena%20Live-Zip--5M--v0.1--Online%20(%236798)-059669?style=flat-square)](https://ts-arena.live/models/6798)
[![Status](https://img.shields.io/badge/Status-Provisional%20(350%2B%20Rounds%2C%2016%2F16%20Tracks)-d97706?style=flat-square)](https://ts-arena.live/)

Both models run live daily across all **16 active TS-Arena tracks** using frozen **5.2M** pure-synthetic zero-shot weights (`#6797` pure historical context only; `#6798` adding strictly causal free public weather & grid forecasts, zero real-data training; both registered under Open Track).

**Full Per-Challenge Breakdown** *(directly queried from `ts-arena.live/api/v1/models/arena-scores` for `calculation_date=2026-12-28`, positions among all eligible scored models across both tracks)*:

| Challenge | Rounds (`#6798`) | `Zip-5M-v0.1-Online` (`#6798`) Point / Prob | `Zip-5M-v0.1` (`#6797`) Point / Prob | Standing Highlights (`28 Dec 2026`) |
| :--- | :---: | :---: | :---: | :--- |
| 🏆 **[Global (All 16 Challenges)](https://ts-arena.live/)** | 350 | **78.4** (`#4/83`) / **97.4** (`#4/69`) | **65.6** (`#10/83`) / **83.9** (`#10/69`) | Both models Top 10 globally; both ahead of official `#2` |
| 🥈 **All 72h Challenges (`1h / 3d`)** | 153 | **77.0** (`#2/83`) / **95.6** (`#2/69`) | 61.8 (`#10/83`) / 80.2 (`#10/69`) | `#6798` **`#2` overall**, **`#1` vs official** (`obel 74.4 / 94.8`) |
| 🥈 **[SMARD Generation (24h, 15m)](https://ts-arena.live/challenges/3)** | 22 | **108.7** (`#2/83`) / **131.5** (`#2/69`) | 69.6 (`#11`) / 90.8 (`#11`) | `#6798` **`#2` overall**, **`#1` vs official** (`obel 103.4 / 126.1`) |
| 🥉 **[SMARD Generation (72h, 1h)](https://ts-arena.live/challenges/6)** | 22 | **102.6** (`#3/86`) / **123.0** (`#3/70`) | 63.5 (`#10`) / 85.3 (`#10`) | `#6798` **`#3` overall**, **`#1` vs official** (`obel 89.8 / 113.6`) |
| 🥉 **[Gridstatus Load (24h, 15m)](https://ts-arena.live/challenges/8)** | 22 | **137.9** (`#3/83`) / **158.4** (`#3/69`) | 104.6 (`#10`) / 124.8 (`#10`) | `#6798` **`#3` overall** (`#2` vs official) |
| 🥉 **[Gridstatus Generation (24h, 15m)](https://ts-arena.live/challenges/9)** | 21 | **89.7** (`#3/83`) / **107.7** (`#3/70`) | 80.4 (`#7`) / 97.7 (`#7`) | `#6798` **`#3` overall** (`#2` vs official) |
| 🥉 **[Gridstatus Generation (72h, 1h)](https://ts-arena.live/challenges/12)** | 22 | **79.6** (`#3/83`) / **96.8** (`#4/70`) | 71.6 (`#20`) / 89.4 (`#15`) | `#6798` **`#3` Point / `#4` Prob** |
| 🥈 **[Gridstatus Hub Zone Price (24h, 15m)](https://ts-arena.live/challenges/7)** | 24 | 33.0 (`#7/84`) / 51.5 (`#4/70`) | **35.3** (`#2/84`) / **51.9** (`#2/70`) | Base `#6797` **`#2` overall** (behind `#1 obel`) |
| 🥉 **[Gridstatus Hub Zone Price (72h, 1h)](https://ts-arena.live/challenges/10)** | 22 | 33.9 (`#7/85`) / **51.0** (`#4/70`) | **34.8** (`#3/85`) / 50.8 (`#7/70`) | Base `#6797` **`#3` Point**; `#6798` **`#1` Prob vs official** |
| **[Gridstatus Load (72h, 1h)](https://ts-arena.live/challenges/11)** | 23 | **116.4** (`#4/85`) / **135.7** (`#4/70`) | 81.0 (`#11`) / 102.1 (`#9`) | `#6798` `#4` overall (`#2` vs official) |
| **[FINGRID (72h, 1h)](https://ts-arena.live/challenges/14)** | 21 | **55.8** (`#4/84`) / **78.9** (`#4/70`) | 28.2 (`#10`) / 50.8 (`#10`) | `#6798` **`#1` vs official** (`obel 39.6 / 60.9`); `#1` overall 17–26 Dec |
| **[FINGRID (24h, 15m)](https://ts-arena.live/challenges/13)** | 23 | 39.1 (`#5/84`) / 61.5 (`#5/70`) | 24.7 (`#10`) / 44.1 (`#10`) | `#6798` Top 5 overall (`#2` vs official) |
| **[SMARD Net Load (72h, 1h)](https://ts-arena.live/challenges/5)** | 20 | 149.2 (`#6/83`) / 170.3 (`#5/70`) | 141.7 (`#21`) / 163.2 (`#17`) | `#6798` Top 5 Prob |

> *Transparency & Weak-Spot Note (`2026-12-28`)*: Participation currently stands at **79.0%** (`#6798`, 350 rounds / 4,338 tasks) and **82.3%** (`#6797`, 354 rounds / 4,378 tasks) across all **16 / 16** challenges; both remain **provisional** pending TS-Arena's 4-week formal ranking window (early January 2027). Weaker challenges are reported honestly: `SMARD Day-Ahead Market Price 24h` (`#53/83` P, `#46/69` Pr for `#6798`), `SMARD Net Load 24h` (`#39/84` P, `#33/69` Pr), `SMARD Day-Ahead Market Price 72h` (`#27/84` P, `#25/70` Pr), `Tankerkoenig Fuel Price 15m` (`#18/84` P, `#14/69` Pr), and `Tankerkoenig Fuel Price 1h` (`#51/84` P, `#52/69` Pr).

#### 📸 Archived Early Rank `#1` TS-Arena Screenshots (`2026-12-09 UTC`, Provisional)

> Early captures from `https://ts-arena.live` (`Rankings by Challenge` → `FINGRID Challenge: 72h horizon, 1h frequency`, `Recent`) when **`Zip-5M-v0.1-Online` (`#6798`)** led across all 4 views (`All Tracks` & `Open Track`, `Probabilistic` & `Point`). The model later held **`#1` on FINGRID 72h for 10 consecutive daily snapshots (17–26 Dec 2026)**.

| Probabilistic · All Tracks (`#1`: `66.7` vs `obel 62.6`, `chronos-3-small 46.9`) | Point · All Tracks (`#1`: `44.6` vs `obel 41.6`, `chronos-3-base 25.8`) |
| :---: | :---: |
| ![TS-Arena FINGRID 72h Probabilistic All Tracks Rank 1](assets/ts_arena/fingrid_72h_probabilistic_all_rank1.png) | ![TS-Arena FINGRID 72h Point All Tracks Rank 1](assets/ts_arena/fingrid_72h_point_all_rank1.png) |

| Probabilistic · Open Track (`#1`: `66.7` vs `obel 62.6`, `Eldric Nexus F3 45.7`) | Point · Open Track (`#1`: `44.6` vs `obel 41.6`, `Eldric Nexus F3 24.3`) |
| :---: | :---: |
| ![TS-Arena FINGRID 72h Probabilistic Open Track Rank 1](assets/ts_arena/fingrid_72h_probabilistic_open_rank1.png) | ![TS-Arena FINGRID 72h Point Open Track Rank 1](assets/ts_arena/fingrid_72h_point_open_rank1.png) |

### ⚡ Live Energy-Arena Full-Platform Multi-Day Snapshot (`2026-12-29 00:43 UTC`, `7-day` & `30-day` Rolling)

[![Energy-Arena Listed](https://img.shields.io/badge/Energy--Arena%20Live-165%20%2F%20183%20Listed-2563eb?style=flat-square)](https://energy-arena.org)
[![Rank #1](https://img.shields.io/badge/Rank%20%231%20%287d%29-26%20Tracks%20%2815.8%25%29-d97706?style=flat-square)](https://energy-arena.org)
[![Triple Crowns](https://img.shields.io/badge/Triple%20Crowns%20%287d%29-5%20Full%20Sweeps-059669?style=flat-square)](https://energy-arena.org)
[![Beats Naive](https://img.shields.io/badge/Beats%20Naive%20%287d%20%2F%2030d%29-92.7%25%20%2F%2094.5%25-4f46e5?style=flat-square)](https://energy-arena.org)

Across all **`165` active settled tracks** on live Energy-Arena (`18` remaining open tracks have stale/inactive platform feeds; `participant = ZipengWu`, `7/7` valid submissions on every active board, default platform setting `rolling_window_targets = 7` with `impute_missing_with_naive = true`), **`Zip-5M-v0.1`** achieves **`26 × #1` (`15.8%`)**, **`106 / 165` Top-3 (`64.2%`)**, **`126 / 165` Top-Half (`76.4%`)**, **👑 `5` Full Triple Crowns (`Point + Quantile + Ensemble #1`)**, **`3` Probabilistic (`Quantile + Ensemble #1`) Sweeps**, and beats `NaiveBenchmark` on **`153 / 165` tracks (`92.7%`)** (mean quantile `Cov50 = 44.2%`, `Cov95 = 88.0%` across 55 quantile boards; on 30-day unimputed rolling, mean `Cov50 = 50.4%`, `Cov95 = 90.5%`).

#### Full-Distribution Summary by Category (`165 / 165` Listed Tracks, `7-day` Rolling, `29 Dec 2026`)

| Category | Listed | 🥇 `#1` | 🥈 `#2` | 🥉 `#3` | Top-3 | Top-Half | Beats `Naive` | Median vs `#1` | Highlights & Honest Weak Spots (`29 Dec 2026`) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| ⚡ **Day-Ahead Prices** | 51 | **2** | 6 | 15 | 23 / 51 (`45.1%`) | **45 / 51** | **49 / 51** (`96.1%`) | `1.59x` | 🇮🇹 **IT-North `Q+E #1`** (`#1/11` Q, `#1/9` E, `#2/12` P); 🇩🇪 DE-LU improved to `#5/14` E & `#11/38` Q (`30d` unimputed: **`51/51` = 100% > Naive**). Behind Naive (7d): `CH` & `HU` Point. |
| ☀️ **Solar Generation** | 30 | **12** | 7 | 5 | **24 / 30** (`80.0%`) | 21 / 30 | 26 / 30 (`86.7%`) | **`1.06x`** | 👑 **2 Triple Crowns**: 🇦🇹 **AT** (`#1/8` across all 3, `-31%` to `-33%` vs `#2`), 🇨🇿 **CZ** (`#1/5`, `-26%` to `-42%`); 🇩🇪 **DE-LU `Q+E #1`** (`#1/12` Q, `#1/9` E; `#1/14` P unimputed); 🇬🇧 **GB `Q+E #1`**. Behind Naive: `NL` (3 tracks), `FR` Q. |
| 💨 **Wind Onshore** | 36 | **8** | 13 | 9 | **30 / 36** (`83.3%`) | 28 / 36 | 33 / 36 (`91.7%`) | `1.31x` | 👑 **2 Triple Crowns** (imputed & unimputed): 🇧🇪 **BE** (`#1/4`), 🇬🇧 **GB** (`#1/3–4`, `-28%` to `-43%` vs `#2`); 🇭🇺 **HU** `P+E #1`. Behind Naive: `NL` (3 tracks). |
| 🌊 **Wind Offshore** | 15 | **3** | 4 | 4 | **11 / 15** (`73.3%`) | **13 / 15** | **15 / 15** (`100%`) | `1.35x` | 👑 **1 Triple Crown**: 🇵🇱 **PL** (`#1/4`, `-0.6%` to `-16.1%` vs `#2`); `100%` beat `NaiveBenchmark` across all 5 offshore bidding zones (`7d` & `30d`). |
| 🔌 **Total Load** | 33 | **1** | 5 | 12 | 18 / 33 (`54.5%`) | 19 / 33 | 30 / 33 (`90.9%`) | `1.67x` | 🇨🇿 **CZ Quantile `#1 / 6`** (`WIS 149.98`). Behind Naive: `NL` (3 tracks). |
| **Total (`7-day`, imputed)** | **165** | **26** (`15.8%`) | **35** (`21.2%`) | **45** (`27.3%`) | **106 / 165** (`64.2%`) | **126 / 165** (`76.4%`) | **153 / 165** (`92.7%`) | — | 🏆 **5 Full Triple Crowns** + **3** `Q+E #1` sweeps; **12 / 165** behind `NaiveBenchmark` (9 in `NL`, plus `CH`/`HU` Price P, `FR` Solar Q). |

#### 🏆 All `5` Full Triple Crowns (`Point + Quantile + Ensemble` All `#1`, `7-day` Rolling, `29 Dec 2026`)

| Market / Track | Window (Local) | 🥇 Point (`RMSE` ↓, vs `#2`) | 🥇 Quantile 5q (`WIS` ↓, vs `#2`) | 🥇 Ensemble 100 (`CRPS` ↓, vs `#2`) | `Naive` (`RMSE / WIS / CRPS`) |
| :--- | :---: | :--- | :--- | :--- | :--- |
| ☀️ 🇦🇹 **Solar Generation \| Austria** | 22–28 Dec | **`42.79`** (`#1/8`, `-32.6%` vs `Bolgac_Gulen_DK`) | **`13.00`** (`#1/8`, `-30.9%` vs `Bolgac_Gulen_DK`) | **`15.70`** (`#1/8`, `-32.4%` vs `Bolgac_Gulen_DK`) | `191.78 / 28.48 / 49.31` |
| ☀️ 🇨🇿 **Solar Generation \| Czech Republic** | 22–28 Dec | **`39.55`** (`#1/5`, `-35.1%` vs `Bolgac_Gulen_DK`) | **`11.88`** (`#1/5`, `-25.9%` vs `rafalwiktorowicz`) | **`14.00`** (`#1/5`, `-41.6%` vs `Bolgac_Gulen_DK`) | `79.77 / 16.92 / 53.22` |
| 💨 🇧🇪 **Wind Onshore \| Belgium** | 21–27 Dec | **`190.44`** (`#1/4`, `-1.2%` vs `Bolgac_Gulen_DK`) | **`88.91`** (`#1/4`, `-7.0%` vs `Bolgac_Gulen_DK`) | **`108.60`** (`#1/4`, `-7.3%` vs `Bolgac_Gulen_DK`) | `1065.54 / 368.98 / 680.39` |
| 💨 🇬🇧 **Wind Onshore \| Great Britain** | 21–27 Dec | **`852.06`** (`#1/4`, `-28.2%` vs `Bolgac_Gulen_DK`) | **`411.28`** (`#1/3`, `-43.1%` vs `Bolgac_Gulen_DK`) | **`502.83`** (`#1/3`, `-41.9%` vs `Bolgac_Gulen_DK`) | `3450.72 / 1042.27 / 2504.17` |
| 🌊 🇵🇱 **Wind Offshore \| Poland** | 21–27 Dec | **`85.43`** (`#1/4`, `-0.6%` vs `Bolgac_Gulen_DK`) | **`44.08`** (`#1/4`, `-10.4%` vs `Bolgac_Gulen_DK`) | **`50.24`** (`#1/4`, `-16.1%` vs `Bolgac_Gulen_DK`) | `315.01 / 126.80 / 236.15` |

#### 🥇 Additional Probabilistic (`Quantile + Ensemble`) `#1` Sweeps (`7-day` Rolling, `29 Dec 2026`)

- ☀️ 🇩🇪 **Germany–Luxembourg Solar** (`20–26 Dec`): Quantile **`157.35`** (`#1/12`, `-14.7%` vs `Bolgac_Gulen_DK`), Ensemble **`194.32`** (`#1/9`, `-9.4%`), Point `549.98` (`#2/14` imputed; **`#1/14`** unimputed).
- ⚡ 🇮🇹 **Italy North Day-Ahead Prices** (`23–29 Dec`): Quantile **`8.37`** (`#1/11`, `-1.1%` vs `yhatlabs`), Ensemble **`10.15`** (`#1/9`, `-1.7%`), Point `17.27` (`#2/12` imputed).
- ☀️ 🇬🇧 **Great Britain Solar** (`21–27 Dec`): Quantile **`31.77`** (`#1/3`, `-13.0%`), Ensemble **`38.50`** (`#1/3`, `-14.7%`), Point `114.69` (`#2/4`).

> *Transparency & Archive Note (`2026-12-29 00:43 UTC`)*: Entrant counts above exclude platform benchmarks (`NaiveBenchmark`). Without missing-period imputation (`impute_missing_with_naive = false`), partial-participation entrants (`1/7–6/7` days) rank alongside full-week submissions, placing ZipengWu at `12 × #1`, `76 / 165` Top-3, `100 / 165` Top-Half, `153 / 165` > Naive, and `2` Triple Crowns (`BE` & `GB` Wind Onshore) on 7-day rolling, and `12 × #1`, `83 / 165` Top-3, **`156 / 165` (`94.5%`) > Naive** (`51/51` Day-Ahead Prices, `15/15` Offshore Wind), and `2` Triple Crowns (`GB` & `HU` Solar) on 30-day rolling (`23/30` participation). Nine of the 12 tracks currently behind `NaiveBenchmark` on 7-day rolling are concentrated in the Netherlands (`NL` load/solar/wind), which is under investigation. Earlier archived snapshot (`7 Dec 2026`, unimputed 7-day, 159 listed tracks): `49 × #1 (30.8%)`, `120 / 159` Top-3, `152 / 159` > Naive, and `13` Triple Crowns.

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
