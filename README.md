# ⚡ ZipTime (`Zip-5M-v0.1`)

[![Project Page](https://img.shields.io/badge/Project-zipengwu.me%2Fziptime-0f172a?style=flat-square&logo=googlechrome&logoColor=white)](https://zipengwu.me/ziptime/)
[![Parameters](https://img.shields.io/badge/Parameters-5M-2563eb?style=flat-square)](https://github.com/ZipengWu365/ZipTime)
[![Inference Speed](https://img.shields.io/badge/GPU%20Inference-1.20ms%20%28PRO%206000%20%7C%20274.6k%20QPS%29-0284c7?style=flat-square)](#inference-latency-and-throughput)
[![Training Data](https://img.shields.io/badge/Pretraining-100%25%20Pure--Synthetic%20%280%20Real%20Data%29-059669?style=flat-square)](https://github.com/ZipengWu365/ZipTime)
[![Chronos-II](https://img.shields.io/badge/Chronos--II-MASE%200.7511%20%28%231%29-d97706?style=flat-square)](https://github.com/ZipengWu365/ZipTime)
[![TS-Arena 1 Jan 2027](https://img.shields.io/badge/TS--Arena%20%281%20Jan%202027%29-%231%2030d%20MASE%2FSQL%20%7C%20Pareto%20%26%20%232%20Overall-0f766e?style=flat-square)](#ts-arena-official-overall-ranking-and-pareto-front)
[![Energy-Arena 29 Dec 2026](https://img.shields.io/badge/Energy--Arena%20%2829%20Dec%2C%207d%29-32x%20%231%20%7C%208%20Triple%20Crowns-7c3aed?style=flat-square)](#energy-arena-seven-day-and-30-day-leaderboards)

**Zip-5M-v0.1** is the **#1 pure-synthetic 5M zero-shot probabilistic time series foundation model** (**0 real-world training series**, zero data leakage by construction), developed at the **University of Birmingham**. On live **TS-Arena (1 Jan 2027)** it holds **#1 & #2 on 30-day MASE (0.543 / 0.616) and SQL (0.439 / 0.500)** across all eligible models, **Official #1 sub-50M**, the official **Model Size vs. Arena Score Pareto front**, and **Official #2 & #3 overall**; on official **fev-bench** (`autogluon/fev#234`) it is the **#1 labeled synthetic-only model** (`48.67%` win rate / `+44.86%` SQL skill).

Thanks to [<img src="assets/cloudrift.svg" width="26" align="middle" alt=""> **CloudRift**](https://cloudrift.ai/) for supporting this work with **US$1,000 in GPU credits**.

🌐 **Project Homepage:** [zipengwu.me/ziptime](https://zipengwu.me/ziptime/) · 👤 **Author:** [Zipeng Wu](https://zipengwu.me/) ([University of Birmingham](https://research.birmingham.ac.uk/en/persons/zipeng-wu)) · 💻 **Repository:** [github.com/ZipengWu365/ZipTime](https://github.com/ZipengWu365/ZipTime)

> **Release Status (`v0.1`)**: Try the [public hosted inference API](https://zipengwu.me/ziptime/access/). For benchmark replication or research collaboration, including training larger time-series foundation models, contact [Zipeng Wu](mailto:zxw365@student.bham.ac.uk). **Open weights (`CC-BY-NC-4.0`) will be released once the preprint is online.**

## December 2026 live prospective forecasting results

*Last verified directly from the public TS-Arena and Energy-Arena APIs and live TS-Arena leaderboard on **29 December 2026 (16:40 UTC)**. Both arenas run live prospective evaluations where forecasts are submitted before future grid and market observations exist, eliminating historical data leakage.*

### TS-Arena 30-day rolling leaderboards (`1 Jan 2027` — **#1 & #2** MASE and SQL)

Across all **65 MASE-eligible** and **56 SQL-eligible** models on live prospective [TS-Arena](https://ts-arena.live/) (`calculation_date=2027-01-01`, including provisional *chronos-3* week 4/4), **Zip-5M-v0.1-Online** and pure-context **Zip-5M-v0.1** hold **#1 & #2 on both 30-day MASE (`0.543 / 0.616`) and 30-day SQL (`0.439 / 0.500`)**:

| # | Model | Params | Track / Status | 30d MASE ↓ | 30d SQL ↓ | Official Overall (Prob / Point) | 30d Part. |
| ---: | :--- | ---: | :--- | ---: | ---: | :--- | ---: |
| 1 | **Zip-5M-v0.1-Online** | 5M | Open · **Official** | **0.543** | 0.439 | #2 (96.5) / #2 (77.3) | 82.7% |
| 2 | **Zip-5M-v0.1** | 5M | Open · **Official** | **0.616** | 0.500 | #3 (84.6) / #3 (66.1) | 83.4% |
| 3 | chronos-3-base | 473M | Ref · *prov wk 4/4* | 0.638 | 0.526 | *prov* (79.6 / 62.4) | 80.7% |
| 4 | chronos-3-large | 1.5B | Ref · *prov wk 4/4* | 0.639 | 0.528 | *prov* (79.6 / 62.5) | 80.2% |
| 5 | YHat Labs/ChakraTS | — | Open · **Official** | 0.640 | 0.517 | #5 (82.4) / #5 (63.2) | 98.2% |
| 6 | simons-297m | 297M | Ref · Official | 0.642 | 0.522 | #8 (79.9) / #8 (61.2) | 91.2% |
| 7 | chronos-3-small | 156M | Ref · *prov wk 4/4* | 0.642 | 0.529 | *prov* (79.1 / 61.7) | 81.0% |
| 8 | ci-proto | 167M | Ref · Official | 0.652 | 0.522 | #4 (82.9) / #6 (62.9) | 99.6% |
| 9 | chronos-3-mini | 46M | Ref · *prov wk 4/4* | 0.656 | 0.543 | *prov* (77.0 / 60.1) | 81.4% |
| 10 | chronos-2 | 120M | Ref · Official | 0.660 | 0.531 | #7 (80.1) / #13 (60.1) | 100.0% |
| 11 | toto-2.0-2.5b | 2.5B | Ref · Official | 0.660 | 0.538 | #12 (79.1) / #11 (60.4) | 99.6% |
| 12 | timestral-209m | 209M | Ref · Official | 0.662 | 0.539 | #9 (79.6) / #9 (61.1) | 99.6% |
| 13 | chronos-3-tiny | 25M | Ref · *prov wk 4/4* | 0.664 | 0.549 | *prov* (76.1 / 59.0) | 81.4% |
| 14 | toto-2.0-313m | 313M | Ref · Official | 0.665 | 0.541 | #16 (78.3) / #15 (59.7) | 99.8% |
| 15 | timestral-123m | 123M | Ref · Official | 0.666 | 0.540 | #10 (79.6) / #10 (60.9) | 99.6% |
| 16 | chakrats-os-10m | 11M | Ref · Official | 0.666 | 0.539 | #13 (78.4) / #18 (59.4) | 97.3% |
| 17 | t0-gamma | 256M | Ref · Official | 0.667 | 0.540 | #11 (79.2) / #12 (60.2) | 99.6% |
| 18 | tirex-2 | 38M | Ref · Official | 0.671 | 0.546 | #22 (76.9) / #22 (58.3) | 100.0% |
| 19 | timestral-28m | 28M | Ref · Official | 0.672 | 0.546 | #15 (78.3) / #16 (59.7) | 99.6% |
| 20 | timesfm-3.0 | 330M | Ref · Official | 0.673 | 0.545 | #17 (78.2) / #19 (59.1) | 100.0% |

*Honesty note: Official `#1` overall `obel` (`53M`) and `SCCH/PCFM-FT` are uncomputed (`—`) in 30-day metrics at `64.4%` participation; Zip-5M runs `82.7%–83.4%` 30-day participation vs `97%–100%` for reference-track models. Official overall standings on `1 Jan 2027` (`provisional=false`, 55 Prob models, 397–399 rounds / 4,906–4,926 tasks): `Zip-5M-v0.1-Online` sits on the **official Size vs. Score Pareto front** at **Official #2** (`96.5` Prob / `77.3` Point); `Zip-5M-v0.1` holds **Official #3** (`84.6` Prob / `66.1` Point) — **Official #1 & #2 sub-50M**. The 29 Dec 2026 baseline table and screenshots are preserved below.*

### TS-Arena official overall ranking and Pareto front

On **29 December 2026**, both 5.2M models graduated out of provisional status into **official TS-Arena Overall Rankings** across all 16 active challenges (`361–365` completed rounds, `4,454–4,494` scored tasks), taking **Official #2 and #3 on both Probabilistic and Point leaderboards**, with **`Zip-5M-v0.1-Online` placed directly on TS-Arena's official `Model Size vs. Arena Score` Pareto front**:

- 🥈 **[Zip-5M-v0.1-Online](https://ts-arena.live/models/6798) (`#6798`, Open Track, 5.2M)** — **Official #2 of 54** on Global Probabilistic (**97.4**, 95% CI `[81.6, 102.2]`, rank range `1–11`) and **Official #2 of 68** on Global Point (**78.3**, 95% CI `[59.4, 83.3]`, rank range `1–28`), behind only official `#1 obel` (`102.0` / `81.9`, 53M) and **directly on the official Pareto front in both Probabilistic and Point `Model Size vs. Arena Score` charts**. *(Including unranked provisional entries: `#4/69` Prob and `#4/83` Point.)* Across **all 72-hour challenges combined (`1h / 3 days`, 157 rounds, provisional per-horizon)**, it scores **95.6** Prob / **76.9** Point (`#3/69` & `#3/83` including provisionals; **`#1` ahead of every officially ranked model**).
- 🥉 **[Zip-5M-v0.1](https://ts-arena.live/models/6797) (`#6797`, pure historical context, no exogenous covariates, 5.2M)** — **Official #3 of 54** on Global Probabilistic (**84.2**, 95% CI `[69.8, 101.9]`, rank range `1–42`) and **Official #3 of 68** on Global Point (**65.8**, 95% CI `[52.4, 81.7]`, rank range `1–45`), outscoring every officially ranked Reference-track and larger foundation model including `#4 ci-proto` (`83.3` / `63.3`, 167M), `#5 YHat Labs/ChakraTS` (`82.8` / `63.6`), `#6 SCCH/PCFM-FT` (`82.3` / `63.4`, 53M), `#7 simons-297m` (`80.3` / `61.7`, 297M), `#8 chronos-2` (`80.1` / `60.2`, 120M), `#9 timestral-209m` (`79.8` / `61.4`, 209M), `#11 t0-gamma` (`79.4` / `60.4`, 256M), `#12 toto-2.0-2.5b` (`79.2` / `60.5`, 2.5B), and `#18 timesfm-3.0` (`78.3` / `59.2`, 330M). *(Including unranked provisional entries: `#10/69` Prob and `#10/83` Point.)*

#### Official `Model Size vs. Arena Score` Pareto Front (`29 Dec 2026`)

| Probabilistic Pareto Front (`Zip-5M-v0.1-Online` at 5M: `97.4`) | Point Pareto Front (`Zip-5M-v0.1-Online` at 5M: `78.3`) |
| :---: | :---: |
| ![TS-Arena Probabilistic Pareto Front 29 Dec 2026](assets/ts_arena/pareto_size_vs_score_probabilistic_2026-12-29.png) | ![TS-Arena Point Pareto Front 29 Dec 2026](assets/ts_arena/pareto_size_vs_score_point_2026-12-29.png) |

#### Official Overall Ranking Leaderboard Captures (`29 Dec 2026`)

| Overall Ranking · Probabilistic (`#2` Online `97.4`, `#3` Base `84.2`) | Overall Ranking · Point (`#2` Online `78.3`, `#3` Base `65.8`) |
| :---: | :---: |
| ![TS-Arena Official Overall Ranking Probabilistic 29 Dec 2026](assets/ts_arena/overall_ranking_probabilistic_2026-12-29.png) | ![TS-Arena Official Overall Ranking Point 29 Dec 2026](assets/ts_arena/overall_ranking_point_2026-12-29.png) |

| Scope (`29 Dec 2026`) | Rounds (`#6798`) | `Zip-5M-v0.1-Online` (`#6798`) Point / Prob | `Zip-5M-v0.1` (`#6797`) Point / Prob | Official / Eligible Standing |
| :--- | ---: | :--- | :--- | :--- |
| **Global Overall (all 16 challenges, Official)** | 361 | [**78.3**](https://ts-arena.live/api/v1/models/arena-scores?calculation_date=2026-12-29&metric=point&limit=1000) (**Official #2/68**) / [**97.4**](https://ts-arena.live/api/v1/models/arena-scores?calculation_date=2026-12-29&metric=probabilistic&limit=1000) (**Official #2/54**) | **65.8** (**Official #3/68**) / **84.2** (**Official #3/54**) | **Official #2 & #3** (`#4` & `#10` incl. provisional); `#6798` on **Pareto front** |
| **All 72-hour tracks (`1h / 3d`, provisional)** | 157 | [**76.9**](https://ts-arena.live/api/v1/models/arena-scores?frequency_horizon=01%3A00%3A00%3A%3A3%20days&calculation_date=2026-12-29&metric=point&limit=1000) (#3/83) / [**95.6**](https://ts-arena.live/api/v1/models/arena-scores?frequency_horizon=01%3A00%3A00%3A%3A3%20days&calculation_date=2026-12-29&metric=probabilistic&limit=1000) (#3/69) | **62.0** (#10/83) / **80.5** (#10/69) | `#6798`: **#1** vs all officially ranked models; `#6797`: **#2** vs official |
| **SMARD Generation 24h (`15m`, provisional)** | 22 | [**108.6**](https://ts-arena.live/api/v1/models/arena-scores?definition_id=3&calculation_date=2026-12-29&metric=point&limit=1000) (**#2/83**) / [**131.3**](https://ts-arena.live/api/v1/models/arena-scores?definition_id=3&calculation_date=2026-12-29&metric=probabilistic&limit=1000) (**#2/69**) | 69.6 (#11/83) / 90.7 (#11/69) | `#6798`: **#1** vs all officially ranked models |
| **SMARD Generation 72h (`1h`, provisional)** | 22 | [**103.2**](https://ts-arena.live/api/v1/models/arena-scores?definition_id=6&calculation_date=2026-12-29&metric=point&limit=1000) (**#3/85**) / [**123.7**](https://ts-arena.live/api/v1/models/arena-scores?definition_id=6&calculation_date=2026-12-29&metric=probabilistic&limit=1000) (**#3/69**) | 65.3 (#10/85) / 87.1 (#10/69) | `#6798`: **#1** vs all officially ranked models |
| **Gridstatus Load 24h (`15m`, provisional)** | 23 | [**139.9**](https://ts-arena.live/api/v1/models/arena-scores?definition_id=8&calculation_date=2026-12-29&metric=point&limit=1000) (**#3/83**) / [**160.6**](https://ts-arena.live/api/v1/models/arena-scores?definition_id=8&calculation_date=2026-12-29&metric=probabilistic&limit=1000) (#4/69) | 107.9 (#10/83) / 128.4 (#9/69) | `#6798`: **#1 Point / #2 Prob** vs officially ranked models |
| **Gridstatus Hub Zone Price 24h (`15m`, prov.)** | 24 | 33.0 (#7/84) / 51.5 (#4/70) | [**35.3**](https://ts-arena.live/api/v1/models/arena-scores?definition_id=7&calculation_date=2026-12-29&metric=point&limit=1000) (**#2/84**) / [**51.9**](https://ts-arena.live/api/v1/models/arena-scores?definition_id=7&calculation_date=2026-12-29&metric=probabilistic&limit=1000) (**#2/70**) | `#6797`: **#2** overall (behind `#1 obel`) |
| **FINGRID 72h (`1h`, provisional)** | 22 | [**54.9**](https://ts-arena.live/api/v1/models/arena-scores?definition_id=14&calculation_date=2026-12-29&metric=point&limit=1000) (#4/84) / [**77.8**](https://ts-arena.live/api/v1/models/arena-scores?definition_id=14&calculation_date=2026-12-29&metric=probabilistic&limit=1000) (#5/70) | 28.6 (#10/84) / 50.9 (#10/70) | `#6798`: **#1** vs all officially ranked models; **#1 overall for 10 consecutive days (17–26 Dec)** |

### TS-Arena completed rounds (27–29 Dec 2026)

Across **27–29 December 2026 UTC**, ZipTime recorded **8 all-final first-place round finishes** (among 75–76 models across both tracks), including **5 rounds where both ZipTime models swept 1st and 2nd** on mean per-series MASE rank (lower is better; SQL probabilistic mean rank shown alongside).

| Round (all series final) | Ended (UTC) | Series / Models | Online (`#6798`) MASE (SQL) | Base (`#6797`) MASE (SQL) |
| :--- | :--- | :---: | :--- | :--- |
| [Gridstatus Load 24h · 14065](https://ts-arena.live/challenges/8/14065) | 29 Dec 08:15 | 11 / 76 | 3.36 #4 (3.27 #4) | **2.64 #1** (**2.64 #1 tie**) |
| [Gridstatus Generation 24h · 14059](https://ts-arena.live/challenges/9/14059) | 28 Dec 20:30 | 14 / 76 | 23.57 #3 (**19.21 #2**) | **19.93 #1** (**17.29 #1**) |
| [Gridstatus Load 72h · 14019](https://ts-arena.live/challenges/11/14019) | 28 Dec 10:00 | 11 / 76 | **6.27 #1 tie** (4.64 #2 tie) | **6.27 #1 tie** (4.64 #2 tie) |
| [Gridstatus Load 24h · 14049](https://ts-arena.live/challenges/8/14049) | 28 Dec 08:30 | 11 / 76 | **11.64 #2** (9.55 #3) | **11.27 #1** (9.45 #2) |
| [SMARD Day-Ahead Market Price 72h · 13991](https://ts-arena.live/challenges/4/13991) | 27 Dec 22:00 | 15 / 75 | **9.20 #1** (**5.00 #1**) | **9.27 #2** (**5.20 #2**) |
| [Gridstatus Generation 72h · 14012](https://ts-arena.live/challenges/12/14012) | 27 Dec 21:00 | 14 / 76 | **25.00 #1** (**23.57 #1**) | **25.21 #2** (**24.00 #2**) |
| [SMARD Generation 72h · 14013](https://ts-arena.live/challenges/6/14013) | 27 Dec 21:00 | 12 / 76 | **11.50 #1 tie** (12.58 #2 tie) | **11.50 #1 tie** (12.58 #2 tie) |
| [Gridstatus Hub Zone Market Price 72h · 14009](https://ts-arena.live/challenges/10/14009) | 27 Dec 18:00 | 18 / 76 | **6.17 #1** (**4.11 #1**) | **6.50 #2** (**4.33 #2**) |

### Energy-Arena seven-day and 30-day leaderboards

On [Energy-Arena](https://energy-arena.org/leaderboard) as of **29 December 2026 (16:40 UTC)** (`ZipengWu`, `7/7` valid submissions across all 165 active settled tracks, default 7-day rolling window with `NaiveBenchmark` imputation for missing entrants; entrant counts exclude benchmarks):

- **32 first-place finishes (`19.4%`)**, **107 / 165 Top-3 (`64.8%`)**, **134 / 165 Top-Half (`81.2%`)**, **152 / 165 beating `NaiveBenchmark` (`92.1%`)**, and **8 Full Triple Crowns** (Point + Quantile + Ensemble all `#1`, all `22–28 Dec`): **Austria Solar** (`#1/8`, `-23.7%` to `-25.7%` vs `#2`), **Belgium Solar** (`#1/5`), **Czech Republic Solar** (`#1/5`, `-25.9%` to `-41.6%`), **Hungary Solar** (`#1/5`), **Great Britain Wind Onshore** (`#1/4–5`, `-34.1%` to `-47.3%`, also unimputed Triple Crown), **Hungary Wind Onshore** (`#1/5`), **Slovenia Wind Onshore** (`#1/4`, `-28.6%` to `-31.0%`), and **Poland Wind Offshore** (`#1/5`, `-19.4%` to `-28.6%`).
- **Crowded-board probabilistic sweeps**:
  - **Germany–Luxembourg Solar (`20–26 Dec`)**: **1st of 12** [quantile](https://api.energy-arena.org/api/v1/leaderboard?challenge_id=10&area=DE_LU&rolling_window_targets=7&information_cutoff_offset_minutes_before_deadline=0&impute_missing_with_naive=true) (WIS `160.47`, `-13.9%` vs `#2`), **1st of 9** [ensemble](https://api.energy-arena.org/api/v1/leaderboard?challenge_id=16&area=DE_LU&rolling_window_targets=7&information_cutoff_offset_minutes_before_deadline=0&impute_missing_with_naive=true) (CRPS `197.85`, `-8.6%` vs `#2`), and **1st of 14** [point without imputation](https://api.energy-arena.org/api/v1/leaderboard?challenge_id=4&area=DE_LU&rolling_window_targets=7&information_cutoff_offset_minutes_before_deadline=0&impute_missing_with_naive=false) (RMSE `555.03`; `#2/14` with imputation; swept all three DE–LU solar formats `#1` in the `19–25 Dec` window).
  - **Belgium Wind Onshore (`22–28 Dec`)**: **1st of 5** [quantile](https://api.energy-arena.org/api/v1/leaderboard?challenge_id=89&area=BE&rolling_window_targets=7&information_cutoff_offset_minutes_before_deadline=0&impute_missing_with_naive=true) (WIS `97.02`), **1st of 5** [ensemble](https://api.energy-arena.org/api/v1/leaderboard?challenge_id=90&area=BE&rolling_window_targets=7&information_cutoff_offset_minutes_before_deadline=0&impute_missing_with_naive=true) (CRPS `118.54`), and `#2/5` point (`206.70`).
- **30-day rolling stability (`29 Dec 2026`, `165` settled tracks, `23/30` participation since launch)**: beats `NaiveBenchmark` on **155 / 165 tracks (`93.9%`)** with imputation (`101 / 165` Top-3, `142 / 165` Top-Half, `8 × #1`, Hungary Solar Triple Crown) and **156 / 165 tracks (`94.5%`)** without imputation — including **51 / 51 (`100%`) of Day-Ahead Price tracks** and **15 / 15 (`100%`) of Offshore Wind tracks** (`7 × #1`, Great Britain & Slovenia Wind Onshore Triple Crowns; mean quantile `Cov50 = 50.3%`, `Cov95 = 90.3%`).

[More results and earlier snapshots](https://zipengwu.me/ziptime/live/) · [Energy-Arena platform paper](https://ieeexplore.ieee.org/document/11589800)

## ⚡ Inference Latency and Throughput

- **Next-generation 5.2M GPU inference engine (25 Dec 2026)**: custom fused CUDA/PTX kernels (10 fused ops) + full CUDA Graph execution (`0` graph evictions, `0` fallbacks) benchmarked on univariate `L = 512, C = 1` series — reaching **1.20 ms** (`B = 1` FP8, `37.3×` vs eager) and up to **100.5k–274.6k QPS** on RTX PRO 6000 Blackwell, or **1.96 ms** (`B = 1` BF16, `42.1×` vs eager) and **62.5k QPS** on A100. Strict FP32 numerical parity passed all 20 verification scenarios (single-pass & prequential, contexts up to `8,192`, ragged batches, missingness, and covariates; `max_abs_diff ≤ 1.53e-5` on standard-scale suites, relative error `≤ 2.35e-7` across all 20 suites including `10⁶` high-offset stress tests, `0` quantile crossings, `0.0` causal leakage).
- **CPU preview (`Zip-5M-v0.1`, 12 Dec 2026)**: 65.98 ms median (67.06 ms p95) on a 2-thread x86-64 CPU (50 consecutive warm runs, `512` hourly inputs → `64` forecast steps, excluding network/HTTP; first call `1.75 s`).

| Hardware & Precision (`L = 512, C = 1`) | `B = 1` | `B = 64` | Peak Batched Throughput | `B = 1` vs Native Eager |
| :--- | :--- | :--- | :--- | :---: |
| **1× RTX PRO 6000 Blackwell · FP8 (hardware TC)** | **1.20 ms** (`831 QPS`) | **1.58 ms** (`40.5k QPS`) | `B = 256`: **2.55 ms** (**100.5k QPS**) | **37.3×** |
| **1× RTX PRO 6000 Blackwell · BF16** | **1.35 ms** (`741 QPS`) | **1.56 ms** (`40.9k QPS`) | `B = 256`: **2.56 ms** (**100.0k QPS**) | 33.3× |
| **1× RTX PRO 6000 Blackwell · FP32 (strict parity)** | **2.14 ms** (`467 QPS`) | **3.96 ms** (`16.2k QPS`) | `B = 256`: **7.98 ms** (`32.1k QPS`) | 21.0× |
| **2× RTX PRO 6000 Blackwell · FP8 (multi-GPU)** | — | `B = 256`: **1.74 ms** (`147.1k QPS`) | `B = 1024`: **3.73 ms** (**274.6k QPS**) | — |
| *1× RTX PRO 6000 Blackwell · Native eager FP32* | *44.90 ms (`22 QPS`)* | *39.62 ms (`1.6k QPS`)* | *`B = 256`: 38.56 ms (`6.6k QPS`)* | *1.0×* |
| **1× NVIDIA A100-SXM4-80GB · BF16** | **1.96 ms** (`509 QPS`) | **2.55 ms** (`25.1k QPS`) | `B = 512`: **8.20 ms** (**62.5k QPS**) | **42.1×** |
| **1× NVIDIA A100-SXM4-80GB · FP32 (strict parity)** | **2.88 ms** (`347 QPS`) | **5.97 ms** (`10.7k QPS`) | `B = 512`: **29.20 ms** (`17.5k QPS`) | 28.7× |
| *1× NVIDIA A100-SXM4-80GB · Native eager FP32* | *82.60 ms (`12 QPS`)* | *84.40 ms (`0.8k QPS`)* | *`B = 512`: 84.49 ms (`6.1k QPS`)* | *1.0×* |

*Note: GPU benchmarks measure device execution (excluding HTTP/network overhead) for the next-generation 5.2M architecture and GPU inference engine, distinct from the earlier hosted `Zip-5M-v0.1` CPU preview weights. Full latency methodology and local HTTP covariate benchmarks are documented at [zipengwu.me/ziptime/report/#latency](https://zipengwu.me/ziptime/report/#latency).*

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

### Live Zero-Shot Evaluation on TS-Arena (`2026-12-29`, Official Overall #2 & #3)

[![TS-Arena Zip-5M-v0.1](https://img.shields.io/badge/TS--Arena%20Official-Zip--5M--v0.1%20%233%20(%236797)-2563eb?style=flat-square)](https://ts-arena.live/models/6797)
[![TS-Arena Zip-5M-v0.1-Online](https://img.shields.io/badge/TS--Arena%20Official-Zip--5M--v0.1--Online%20%232%20(%236798)-059669?style=flat-square)](https://ts-arena.live/models/6798)
[![Pareto Front](https://img.shields.io/badge/Model%20Size%20vs.%20Score-Official%20Pareto%20Front%20(5.2M)-0f766e?style=flat-square)](https://ts-arena.live/)

Both models run live daily across all **16 active TS-Arena tracks** using frozen **5.2M** pure-synthetic zero-shot weights (`#6797` pure historical context only; `#6798` adding strictly causal free public weather & grid forecasts, zero real-data training; both registered under Open Track).

**Full Per-Challenge Breakdown** *(directly queried from `ts-arena.live/api/v1/models/arena-scores` for `calculation_date=2026-12-29`; Global Overall is **officially ranked**, while individual per-challenge and horizon slices remain provisional)*:

| Challenge | Rounds (`#6798`) | `Zip-5M-v0.1-Online` (`#6798`) Point / Prob | `Zip-5M-v0.1` (`#6797`) Point / Prob | Standing Highlights (`29 Dec 2026`) |
| :--- | :---: | :---: | :---: | :--- |
| 🥈🥉 **[Global Overall (All 16 Challenges)](https://ts-arena.live/)** | 361 | **78.3** (**Official `#2/68`**) / **97.4** (**Official `#2/54`**) | **65.8** (**Official `#3/68`**) / **84.2** (**Official `#3/54`**) | **Official `#2` & `#3`** on both leaderboards (`#4` & `#10` incl. prov.); **`#6798` on Pareto front** |
| 🥇 **All 72h Challenges (`1h / 3d`)** | 157 | **76.9** (`#3/83`) / **95.6** (`#3/69`) | 62.0 (`#10/83`) / 80.5 (`#10/69`) | `#6798` **`#1` vs all official**; `#6797` **`#2` vs official** |
| 🥈 **[SMARD Generation (24h, 15m)](https://ts-arena.live/challenges/3)** | 22 | **108.6** (`#2/83`) / **131.3** (`#2/69`) | 69.6 (`#11`) / 90.7 (`#11`) | `#6798` **`#2` overall**, **`#1` vs official** |
| 🥉 **[SMARD Generation (72h, 1h)](https://ts-arena.live/challenges/6)** | 22 | **103.2** (`#3/85`) / **123.7** (`#3/69`) | 65.3 (`#10`) / 87.1 (`#10`) | `#6798` **`#3` overall**, **`#1` vs official** |
| 🥉 **[Gridstatus Load (24h, 15m)](https://ts-arena.live/challenges/8)** | 23 | **139.9** (`#3/83`) / **160.6** (`#4/69`) | 107.9 (`#10`) / 128.4 (`#9`) | `#6798` **`#1` Point / `#2` Prob vs official** |
| 🥉 **[Gridstatus Generation (24h, 15m)](https://ts-arena.live/challenges/9)** | 21 | **89.7** (`#3/83`) / **107.7** (`#3/70`) | 80.4 (`#7`) / 97.7 (`#7`) | `#6798` **`#3` overall** (`#2` vs official) |
| 🥉 **[Gridstatus Generation (72h, 1h)](https://ts-arena.live/challenges/12)** | 22 | **79.7** (`#3/83`) / **96.8** (`#4/70`) | 71.6 (`#20`) / 89.4 (`#15`) | `#6798` **`#3` Point / `#4` Prob** (`#2` vs official) |
| 🥈 **[Gridstatus Hub Zone Price (24h, 15m)](https://ts-arena.live/challenges/7)** | 24 | 33.0 (`#7/84`) / 51.5 (`#4/70`) | **35.3** (`#2/84`) / **51.9** (`#2/70`) | Base `#6797` **`#2` overall** (behind `#1 obel`) |
| 🥉 **[Gridstatus Hub Zone Price (72h, 1h)](https://ts-arena.live/challenges/10)** | 22 | 33.9 (`#7/85`) / **51.0** (`#4/70`) | **34.8** (`#3/85`) / 50.8 (`#7/70`) | Base `#6797` **`#3` Point**; `#6798` **`#1` Prob vs official** |
| **[Gridstatus Load (72h, 1h)](https://ts-arena.live/challenges/11)** | 24 | **116.1** (`#4/85`) / **135.6** (`#4/70`) | 82.2 (`#11`) / 103.5 (`#9`) | `#6798` `#4` overall (`#2` vs official) |
| **[FINGRID (72h, 1h)](https://ts-arena.live/challenges/14)** | 22 | **54.9** (`#4/84`) / **77.8** (`#5/70`) | 28.6 (`#10`) / 50.9 (`#10`) | `#6798` **`#1` vs official**; `#1` overall 17–26 Dec (10-day streak) |
| **[FINGRID (24h, 15m)](https://ts-arena.live/challenges/13)** | 24 | 36.6 (`#5/84`) / 59.2 (`#5/70`) | 22.9 (`#10`) / 42.8 (`#10`) | `#6798` Top 5 overall (`#2` vs official) |
| **[SMARD Net Load (72h, 1h)](https://ts-arena.live/challenges/5)** | 21 | 147.4 (`#6/83`) / 168.6 (`#6/70`) | 140.3 (`#21`) / 161.9 (`#19`) | `#6798` `#3` Prob vs official |

> *Transparency & Weak-Spot Note (`2026-12-29`)*: Global Overall rankings are **official** (`provisional = false`) with **79.7%** coverage (`#6798`, 361 rounds / 4,454 tasks) and **82.8%** coverage (`#6797`, 365 rounds / 4,494 tasks) across all **16 / 16** challenges; individual per-challenge slices remain provisional. Weaker challenges are reported honestly: `SMARD Day-Ahead Market Price 24h` (`#45/83` P, `#43/69` Pr for `#6798`), `SMARD Net Load 24h` (`#40/84` P, `#34/69` Pr), `SMARD Day-Ahead Market Price 72h` (`#32/84` P, `#31/70` Pr), `Tankerkoenig Fuel Price 15m` (`#18/84` P, `#13/69` Pr), and `Tankerkoenig Fuel Price 1h` (`#52/84` P, `#52/69` Pr).

#### 📸 Archived Early Rank `#1` TS-Arena Screenshots (`2026-12-09 UTC`, Provisional)

> Early captures from `https://ts-arena.live` (`Rankings by Challenge` → `FINGRID Challenge: 72h horizon, 1h frequency`, `Recent`) when **`Zip-5M-v0.1-Online` (`#6798`)** led across all 4 views (`All Tracks` & `Open Track`, `Probabilistic` & `Point`). The model later held **`#1` on FINGRID 72h for 10 consecutive daily snapshots (17–26 Dec 2026)**.

| Probabilistic · All Tracks (`#1`: `66.7` vs `obel 62.6`, `chronos-3-small 46.9`) | Point · All Tracks (`#1`: `44.6` vs `obel 41.6`, `chronos-3-base 25.8`) |
| :---: | :---: |
| ![TS-Arena FINGRID 72h Probabilistic All Tracks Rank 1](assets/ts_arena/fingrid_72h_probabilistic_all_rank1.png) | ![TS-Arena FINGRID 72h Point All Tracks Rank 1](assets/ts_arena/fingrid_72h_point_all_rank1.png) |

| Probabilistic · Open Track (`#1`: `66.7` vs `obel 62.6`, `Eldric Nexus F3 45.7`) | Point · Open Track (`#1`: `44.6` vs `obel 41.6`, `Eldric Nexus F3 24.3`) |
| :---: | :---: |
| ![TS-Arena FINGRID 72h Probabilistic Open Track Rank 1](assets/ts_arena/fingrid_72h_probabilistic_open_rank1.png) | ![TS-Arena FINGRID 72h Point Open Track Rank 1](assets/ts_arena/fingrid_72h_point_open_rank1.png) |

### ⚡ Live Energy-Arena Full-Platform Multi-Day Snapshot (`2026-12-29 16:40 UTC`, `7-day` & `30-day` Rolling)

[![Energy-Arena Listed](https://img.shields.io/badge/Energy--Arena%20Live-165%20%2F%20183%20Listed-2563eb?style=flat-square)](https://energy-arena.org)
[![Rank #1](https://img.shields.io/badge/Rank%20%231%20%287d%29-32%20Tracks%20%2819.4%25%29-d97706?style=flat-square)](https://energy-arena.org)
[![Triple Crowns](https://img.shields.io/badge/Triple%20Crowns%20%287d%29-8%20Full%20Sweeps-059669?style=flat-square)](https://energy-arena.org)
[![Beats Naive](https://img.shields.io/badge/Beats%20Naive%20%287d%20%2F%2030d%29-92.1%25%20%2F%2094.5%25-4f46e5?style=flat-square)](https://energy-arena.org)

Across all **`165` active settled tracks** on live Energy-Arena (`18` remaining open tracks have stale/inactive platform feeds; `participant = ZipengWu`, `7/7` valid submissions on every active board, default platform setting `rolling_window_targets = 7` with `impute_missing_with_naive = true`), **`Zip-5M-v0.1`** achieves **`32 × #1` (`19.4%`)**, **`107 / 165` Top-3 (`64.8%`)**, **`134 / 165` Top-Half (`81.2%`)**, **👑 `8` Full Triple Crowns (`Point + Quantile + Ensemble #1`)**, **`2` Probabilistic (`Quantile + Ensemble #1`) Sweeps**, and beats `NaiveBenchmark` on **`152 / 165` tracks (`92.1%`)** (mean quantile `Cov50 = 44.5%`, `Cov95 = 87.6%` across 55 quantile boards; on 30-day unimputed rolling, mean `Cov50 = 50.3%`, `Cov95 = 90.3%`).

#### Full-Distribution Summary by Category (`165 / 165` Listed Tracks, `7-day` Rolling, `29 Dec 2026 16:40 UTC`)

| Category | Listed | 🥇 `#1` | 🥈 `#2` | 🥉 `#3` | Top-3 | Top-Half | Beats `Naive` | Median vs `#1` | Highlights & Honest Weak Spots (`29 Dec 2026`) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| ⚡ **Day-Ahead Prices** | 51 | 0 | **7** | **16** | 23 / 51 (`45.1%`) | **44 / 51** | **47 / 51** (`92.2%`) | `1.51x` | Strong breadth across 17 zones (`30d` unimputed: **`51/51` = 100% > Naive**). Behind Naive (7d): `FR`, `CH`, `SI`, `HU` Point. |
| ☀️ **Solar Generation** | 30 | **15** | 4 | 7 | **26 / 30** (`86.7%`) | **26 / 30** | 26 / 30 (`86.7%`) | **`1.01x`** | 👑 **4 Triple Crowns** (`22–28 Dec`): 🇦🇹 **AT** (`#1/8`, `-24%` to `-26%`), 🇧🇪 **BE** (`#1/5`), 🇨🇿 **CZ** (`#1/5`, `-26%` to `-42%`), 🇭🇺 **HU** (`#1/5`); 🇩🇪 **DE-LU `Q+E #1`** (`#1/12` Q, `#1/9` E; `#1/14` P unimputed). Behind Naive: `NL` (3), `FR` Q. |
| 💨 **Wind Onshore** | 36 | **11** | 10 | 9 | **30 / 36** (`83.3%`) | **31 / 36** | 33 / 36 (`91.7%`) | `1.19x` | 👑 **3 Triple Crowns** (`22–28 Dec`): 🇬🇧 **GB** (`#1/4–5`, `-34%` to `-47%`, also unimputed TC), 🇭🇺 **HU** (`#1/5`), 🇸🇮 **SI** (`#1/4`, `-29%` to `-31%`); 🇧🇪 **BE `Q+E #1`**. Behind Naive: `NL` (3). |
| 🌊 **Wind Offshore** | 15 | **5** | 3 | 3 | **11 / 15** (`73.3%`) | **14 / 15** | **15 / 15** (`100%`) | `1.27x` | 👑 **1 Triple Crown**: 🇵🇱 **PL** (`#1/5`, `-19%` to `-29%`); `100%` beat `NaiveBenchmark` across all 5 offshore bidding zones (`7d` & `30d`). |
| 🔌 **Total Load** | 33 | **1** | 6 | 10 | 17 / 33 (`51.5%`) | 19 / 33 | **31 / 33** (`93.9%`) | `1.63x` | 🇨🇿 **CZ Quantile `#1 / 6`** (`WIS 149.98`). Behind Naive: `NL` Point & Quantile (2). |
| **Total (`7-day`, imputed)** | **165** | **32** (`19.4%`) | **30** (`18.2%`) | **45** (`27.3%`) | **107 / 165** (`64.8%`) | **134 / 165** (`81.2%`) | **152 / 165** (`92.1%`) | — | 🏆 **8 Full Triple Crowns** + **2** `Q+E #1` sweeps; **13 / 165** behind `NaiveBenchmark` (8 in `NL`, plus `FR`/`CH`/`SI`/`HU` Price P, `FR` Solar Q). |

#### 🏆 All `8` Full Triple Crowns (`Point + Quantile + Ensemble` All `#1`, `7-day` Rolling, `22–28 Dec 2026`)

| Market / Track | Window (Local) | 🥇 Point (`RMSE` ↓, vs `#2`) | 🥇 Quantile 5q (`WIS` ↓, vs `#2`) | 🥇 Ensemble 100 (`CRPS` ↓, vs `#2`) | `Naive` (`RMSE / WIS / CRPS`) |
| :--- | :---: | :--- | :--- | :--- | :--- |
| ☀️ 🇦🇹 **Solar Generation \| Austria** | 22–28 Dec | **`45.38`** (`#1/8`, `-24.5%` vs `Bolgac_Gulen_DK`) | **`13.60`** (`#1/8`, `-23.7%` vs `Bolgac_Gulen_DK`) | **`16.41`** (`#1/8`, `-25.7%` vs `Bolgac_Gulen_DK`) | `195.13 / 29.29 / 51.01` |
| ☀️ 🇧🇪 **Solar Generation \| Belgium** | 22–28 Dec | **`186.28`** (`#1/5`, `-2.5%` vs `Bolgac_Gulen_DK`) | **`50.83`** (`#1/5`, `-8.4%` vs `Bolgac_Gulen_DK`) | **`63.38`** (`#1/5`, `-3.9%` vs `Bolgac_Gulen_DK`) | `458.45 / 98.92 / 185.02` |
| ☀️ 🇨🇿 **Solar Generation \| Czech Republic** | 22–28 Dec | **`39.55`** (`#1/5`, `-35.1%` vs `Bolgac_Gulen_DK`) | **`11.88`** (`#1/5`, `-25.9%` vs `rafalwiktorowicz_NovaraX`) | **`14.00`** (`#1/5`, `-41.6%` vs `Bolgac_Gulen_DK`) | `79.77 / 16.92 / 53.22` |
| ☀️ 🇭🇺 **Solar Generation \| Hungary** | 22–28 Dec | **`108.11`** (`#1/5`, `-11.9%` vs `Bolgac_Gulen_DK`) | **`37.99`** (`#1/5`, `-1.3%` vs `Bolgac_Gulen_DK`) | **`46.11`** (`#1/5`, `-2.5%` vs `Bolgac_Gulen_DK`) | `288.48 / 65.28 / 128.73` |
| 💨 🇬🇧 **Wind Onshore \| Great Britain** | 22–28 Dec | **`812.59`** (`#1/5`, `-34.1%` vs `Bolgac_Gulen_DK`) | **`395.58`** (`#1/4`, `-47.3%` vs `Bolgac_Gulen_DK`) | **`482.95`** (`#1/4`, `-46.4%` vs `Bolgac_Gulen_DK`) | `3058.51 / 987.83 / 2306.71` |
| 💨 🇭🇺 **Wind Onshore \| Hungary** | 22–28 Dec | **`23.17`** (`#1/5`, `-10.8%` vs `Bolgac_Gulen_DK`) | **`10.97`** (`#1/5`, `-2.1%` vs `Bolgac_Gulen_DK`) | **`13.32`** (`#1/5`, `-4.3%` vs `Bolgac_Gulen_DK`) | `75.27 / 29.54 / 61.69` |
| 💨 🇸🇮 **Wind Onshore \| Slovenia** | 22–28 Dec | **`0.40`** (`#1/4`, `-28.6%` vs `Bolgac_Gulen_DK`) | **`0.16`** (`#1/4`, `-30.4%` vs `NaiveBenchmark`) | **`0.20`** (`#1/4`, `-31.0%` vs `Bolgac_Gulen_DK`) | `0.81 / 0.23 / 0.50` |
| 🌊 🇵🇱 **Wind Offshore \| Poland** | 22–28 Dec | **`69.22`** (`#1/5`, `-19.4%` vs `Bolgac_Gulen_DK`) | **`36.72`** (`#1/5`, `-21.9%` vs `Bolgac_Gulen_DK`) | **`41.09`** (`#1/5`, `-28.6%` vs `Bolgac_Gulen_DK`) | `285.82 / 154.32 / 233.26` |

#### 🥇 Additional Probabilistic (`Quantile + Ensemble`) `#1` Sweeps (`7-day` Rolling, `29 Dec 2026 16:40 UTC`)

- ☀️ 🇩🇪 **Germany–Luxembourg Solar** (`20–26 Dec`): Quantile **`160.47`** (`#1/12`, `-13.9%` vs `Bolgac_Gulen_DK`), Ensemble **`197.85`** (`#1/9`, `-8.6%`), Point `555.03` (`#2/14` imputed; **`#1/14`** unimputed).
- 💨 🇧🇪 **Belgium Wind Onshore** (`22–28 Dec`): Quantile **`97.02`** (`#1/5`, `-1.3%` vs `Bolgac_Gulen_DK`), Ensemble **`118.54`** (`#1/5`, `-1.6%`), Point `206.70` (`#2/5`).

> *Transparency & Archive Note (`2026-12-29 16:40 UTC`)*: Entrant counts above exclude platform benchmarks (`NaiveBenchmark`). Without missing-period imputation (`impute_missing_with_naive = false`), partial-participation entrants (`1/7–6/7` days) rank alongside full-week submissions, placing ZipengWu at `6 × #1`, `58 / 165` Top-3, `92 / 165` Top-Half, `152 / 165` > Naive, and `1` Triple Crown (`GB` Wind Onshore) on 7-day rolling (including DE–LU Solar Point `#1/14` and Quantile `#1/12`), and `7 × #1`, `55 / 165` Top-3, **`156 / 165` (`94.5%`) > Naive** (`51/51` Day-Ahead Prices, `15/15` Offshore Wind), and `2` Triple Crowns (`GB` & `SI` Wind Onshore) on 30-day rolling (`23/30` participation). Eight of the 13 tracks currently behind `NaiveBenchmark` on 7-day rolling are concentrated in the Netherlands (`NL` load/solar/wind), which is under investigation. Earlier archived snapshot (`7 Dec 2026`, unimputed 7-day, 159 listed tracks): `49 × #1 (30.8%)`, `120 / 159` Top-3, `152 / 159` > Naive, and `13` Triple Crowns.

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
