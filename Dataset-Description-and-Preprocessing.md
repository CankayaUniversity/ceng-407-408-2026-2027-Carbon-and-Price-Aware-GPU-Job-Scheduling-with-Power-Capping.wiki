# CO₂RE – Dataset Description and Preprocessing

## 1\. Overview

CO₂RE uses three datasets. Together they answer two questions for the scheduler: *when* is electricity cheap and clean, and *how much* energy and time does a job need at each GPU setting?

|Dataset|Source|Size|Used for|Details|
|-|-|-|-|-|
|Grid data|EPİAŞ Transparency Platform (day-ahead prices, licensed and unlicensed generation, and next-day generation plans)|hourly, 2021-01 to 2026-10 (51,120 hours)|hourly prices, estimated carbon intensity and forecasts|[Grid Data](Grid-Data)|
|Task data|CFPB Consumer Complaint Database, narratives archive (U.S.)|21,640 narratives → 772 rows in 6 task files|inputs for the three measured LLM jobs|[Task Data](Task-Data)|
|Measurement data|smart plug at the wall and NVML on the GPU, once per second on `pc-1`|5 jobs, 5–6 GPU settings per job, 3 runs per setting (87 runs)|duration and energy of each job at each GPU setting (`job\_profile.csv`)|[Measurement Data](Measurement-Data)|

The grid pipeline checks the monthly files against the manifest and aligns the data by hour in Istanbul time. It computes carbon intensity from generation by source and the corresponding emission factors. Next-day generation plans cover 33,600 hours from January 2023 onwards.

Of the 772 prepared rows, 632 form the three measured batches: 480 complaints for classification, 120 for summarization and 32 specifications for synthetic complaint generation. The other 140 rows comprise 90 development examples and 50 entries reserved for a possible Turkish-language experiment.

The primary job profile summarizes three runs for each of 29 job–setting combinations. It covers the three complaint tasks, a language-model benchmark and a matrix multiplication job. The [second laptop experiments](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Carbon-and-Price-Aware-GPU-Job-Scheduling-with-Power-Capping/blob/main/test/llm-estimation-test/README.md) are reported separately.

**Task data is provisional:** the choice of tasks is under review. The files described here are the ones used in the measurements so far. This page will be updated when the choice is final.

## 2\. Augmentation

No data augmentation is used, on purpose:

* **Grid data** provides the historical signal used to evaluate the scheduler. Adding synthetic hours would change the price and generation patterns being studied.
* **Task data** defines the inference workload. The language model runs without retraining. The synthetic-data task generates new complaints as the *output* of a job.
* **Measurement data** comes from three physical runs per setting in shuffled order. The simulation uses the resulting profiles.

## 3\. Ethics and Privacy

|Dataset|Personal data|Measures|
|-|-|-|
|Grid data|none: aggregated, public market and generation data|EPİAŞ credentials are kept in a local `.env` file and never committed|
|Task data|complaints written by consumers. CFPB publishes a narrative only with the consumer's consent and after removing personal information (shown as `XXXX`)|no attempt to re-identify anyone or to link complaints with other data. The archive ZIP is excluded from the repository. The LLM processes complaints locally and generated texts are excluded from version control (`outputs/` is ignored)|
|Measurement data|power, temperature and clock readings from the test computer|the primary logs use a neutral device ID (`pc-1`). The plug address is a command-line argument. Request logs contain token counts and timings without prompts or responses|

The cloud-based duration-estimation test on the second laptop used job descriptions without complaint texts.

The complaints are about U.S. financial products. They are used as a realistic stand-in for a bank's complaint workload, not as Turkish banking data.

## 4\. Versions

|Dataset|Version identifier|
|-|-|
|Grid data|git tag `data-2026-10` for `data/processed/hourly.parquet`. The corresponding [manifest](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Carbon-and-Price-Aware-GPU-Job-Scheduling-with-Power-Capping/blob/a28c3c5c1938b50ff065a112806fe220dda01314/data/raw/MANIFEST.csv) is available at revision `a28c3c5`.|
|Task data|`test/shelly-plug-test/data/tasks/manifest.json` (SHA-256 and row count of each task file)|
|Measurement data|plan files in `test/shelly-plug-test/data/raw/sweeps/` (`<task>\_plan.csv`) and `test/shelly-plug-test/results/job\_profile.csv`|



