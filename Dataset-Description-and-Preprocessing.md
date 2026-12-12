# CO₂RE – Dataset Description and Preprocessing

## 1\. Overview

CO₂RE uses three datasets. Together they answer the two questions the scheduler needs: *when* is electricity cheap and clean, and *how much* energy and time does a job need at each GPU setting.

|Dataset|Source|Size|Used for|Details|
|-|-|-|-|-|
|Grid data|EPİAŞ Transparency Platform (day-ahead price, real-time and unlicensed generation)|hourly, 2021-01 to 2026-10 (51,120 hours)|price and carbon intensity of every hour|[Grid Data](Grid-Data)|
|Task data|CFPB Consumer Complaint Database, narratives archive (U.S.)|21,640 narratives → 772 rows in 6 task files|the LLM jobs that are scheduled|[Task Data](Task-Data)|
|Measurement data|own measurements: smart plug at the wall and NVML on the GPU, once per second|5 jobs × 5–6 GPU settings × 3 runs|duration and energy of a job at each GPU setting (`job_profile.csv`)|[Measurement Data](Measurement-Data)|

**Task data is provisional:** the choice of tasks is under review. The files described here are the ones used in the measurements so far; this page will be updated when the choice is final.

## 2\. Augmentation

No data augmentation is used, on purpose:

* **Grid data** is the real signal the scheduler is evaluated on. Synthetic hours would change exactly what is being measured. Robustness is tested instead with a held-out period, several deadline slacks and forecast errors.
* **Task data** is not used to train a model. The LLM runs as it is; the texts only define a realistic workload. The synthetic-data task generates new complaints, but these are the *output* of a job, not training data.
* **Measurement data** is repeated (three runs per setting, shuffled order) instead of augmented. No measurement is simulated.

## 3\. Ethics and Privacy

|Dataset|Personal data|Measures|
|-|-|-|
|Grid data|none: aggregated, public market and generation data|EPİAŞ credentials are kept in a local `.env` file and never committed|
|Task data|complaints written by consumers; CFPB publishes a narrative only with the consumer's consent and after removing personal information (shown as `XXXX`)|no attempt to re-identify anyone or to link complaints with other data; the archive ZIP is not stored in the repository; the LLM runs locally, so complaint texts are not sent to any external service; generated texts are not committed (`outputs/` is ignored)|
|Measurement data|none: power, temperature and clock readings of one computer|neutral device id (`pc-1`); no computer model names, IP addresses or user names in the repository; the plug address is a command-line argument|

The only cloud LLM call in the project (the duration-estimation test on the second laptop) sent job descriptions, not complaint texts.

The complaints are about U.S. financial products. They are used as a realistic stand-in for a bank's complaint workload, not as Turkish banking data.

## 4\. Versions

|Dataset|Version identifier|
|-|-|
|Grid data|git tag `data-2026-10`|
|Task data|`data/tasks/manifest.json` (SHA-256 of every file)|
|Measurement data|plan files in `data/raw/sweeps/` (`<task>_plan.csv`) and `results/job_profile.csv`|
