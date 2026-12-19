# CO₂RE – Dataset Description and Preprocessing

## 1. Overview

CO₂RE uses three datasets to answer two questions. *When* are electricity prices or estimated carbon intensity low? *How much* time and energy does each job need at each GPU setting?

|Dataset|Source|Size|Used for|Details|
|---|---|---|---|---|
|Grid data|EPİAŞ Transparency Platform (day-ahead prices, licensed and unlicensed generation, and next-day generation plans)|hourly, 2021-01 to 2026-10 (51,120 hours)|hourly prices, estimated carbon intensity and forecasts|[Grid Data](Grid-Data)|
|Task data|CFPB [complaint narratives archive](https://www.consumerfinance.gov/foia-requests/foia-electronic-reading-room/cfpb-consumer-complaint-database-narratives-archive/) (U.S., March 2026 export)|21,640 narratives → 772 rows in 6 task files|inputs for three measured complaint tasks, development examples and a reserved subset|[Task Data](Task-Data)|
|Measurement data|smart plug at the wall and NVML on the GPU, once per second on `pc-1`|5 jobs, 5–6 GPU settings per job, 3 runs per setting (87 runs)|duration and energy of each job at each GPU setting (`job_profile.csv`)|[Measurement Data](Measurement-Data)|

The grid pipeline checks the monthly files against the manifest and aligns the data by hour in Istanbul time. It computes carbon intensity from generation by source and the corresponding emission factors. Next-day generation plans cover 33,600 hours from January 2023 onwards.

The March 2026 export contains 21,640 rows with a complaint narrative. The task manifest records 2,780 duplicates removed during preprocessing. Of the 772 prepared rows, 632 form the three measured batches, with 480 complaints for classification, 120 for summarization and 32 specifications for synthetic complaint generation. The other 140 rows comprise 90 development examples and 50 entries reserved for a possible Turkish-language experiment.

The primary job profile summarizes three runs for each of 29 job–setting combinations. It covers the three complaint tasks, a language-model benchmark and a matrix multiplication job. The [second laptop experiments](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Carbon-and-Price-Aware-GPU-Job-Scheduling-with-Power-Capping/blob/main/test/llm-estimation-test/README.md) are reported separately.

**Task data is provisional.** The three measured batches define the current workload. Future experiments may use a different task mix.

## 2. Augmentation

The experiments use the following data without augmentation.

* **Grid data** provides the historical signal used to evaluate the scheduler. Adding synthetic hours would change the price and generation patterns being studied.
* **Task data** defines the inference workload. The language model runs without retraining. The synthetic-data task generates new complaints as the *output* of a job.
* **Measurement data** comes from three physical runs per setting in shuffled order. The simulation uses the resulting profiles.

## 3. Ethics and Privacy

|Dataset|Personal data|Measures|
|---|---|---|
|Grid data|Aggregated public market and generation data contain no personal records.|EPİAŞ credentials are kept in a local `.env` file and never committed|
|Task data|The CFPB published these narratives with consumer consent and redacted personal information (`XXXX`). It [stopped publishing new narratives](https://www.consumerfinance.gov/about-us/newsroom/the-cfpb-to-cease-discretionary-publication-of-complaint-narratives-and-visualizations/) in the database on 14 August 2026.|The project does not attempt to identify consumers or link complaints with other data. The archive ZIP is excluded from the repository. The LLM processes complaints locally and generated texts are excluded from version control (`outputs/` is ignored)|
|Measurement data|power, temperature and clock readings from the test computer|the primary logs use a neutral device ID (`pc-1`). The plug address is a command-line argument. Request logs contain token counts and timings without prompts or responses|

The cloud-based duration-estimation test on the second laptop used job descriptions without complaint texts.

The complaints concern U.S. financial products. They serve as a proxy for a bank’s workload and do not describe the Turkish banking market.

## 4. Versions

|Dataset|Version identifier|
|---|---|
|Grid data|git tag `data-2026-10` for `data/processed/hourly.parquet`. The corresponding [manifest](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Carbon-and-Price-Aware-GPU-Job-Scheduling-with-Power-Capping/blob/a28c3c5c1938b50ff065a112806fe220dda01314/data/raw/MANIFEST.csv) is available at revision `a28c3c5`.|
|Task data|`test/shelly-plug-test/data/tasks/manifest.json` (SHA-256 and row count of each task file)|
|Measurement data|[Sweep plans](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Carbon-and-Price-Aware-GPU-Job-Scheduling-with-Power-Capping/blob/main/test/shelly-plug-test/data/raw/sweeps/) and [`test/shelly-plug-test/results/job_profile.csv`](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Carbon-and-Price-Aware-GPU-Job-Scheduling-with-Power-Capping/blob/main/test/shelly-plug-test/results/job_profile.csv)|

The primary profile includes only runs marked `done` in `classify_plan.csv`, `summarize_v2_plan.csv`, `synth_plan.csv`, `llm_plan.csv` and `matmul_plan.csv`. The [measurement notes](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Carbon-and-Price-Aware-GPU-Job-Scheduling-with-Power-Capping/blob/main/test/shelly-plug-test/README.md) explain why the team repeated the first summarization sweep (`summarize_plan.csv`) after the screen dimmed and affected wall power.
