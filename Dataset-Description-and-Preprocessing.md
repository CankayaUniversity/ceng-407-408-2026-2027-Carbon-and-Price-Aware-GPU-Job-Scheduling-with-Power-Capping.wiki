<html>
<body>
<!--StartFragment--><html><head></head><body><h1>CO₂RE – Dataset Description and Preprocessing</h1>
<h2>1. Overview</h2>
<p>CO₂RE uses three datasets. Together they answer the two questions the scheduler needs: <em>when</em> is electricity cheap and clean, and <em>how much</em> energy and time does a job need at each GPU setting.</p>

Dataset | Source | Size | Used for | Details
-- | -- | -- | -- | --
Grid data | EPİAŞ Transparency Platform (day-ahead price, real-time and unlicensed generation) | hourly, 2021-01 to 2026-09 (50,376 hours) | price and carbon intensity of every hour | Dataset
Task data | CFPB Consumer Complaint Database, narratives archive (U.S.) | 21,640 narratives → 772 rows in 6 task files | the LLM jobs that are scheduled | Task Data
Measurement data | own measurements: smart plug at the wall and NVML on the GPU, once per second | 5 jobs × 5–6 GPU settings × 3 runs | duration and energy of a job at each GPU setting (job_profile.csv) | Measurement Data

</body></html><!--EndFragment-->
</body>
</html># CO₂RE – Dataset Description and Preprocessing

## 1\. Overview

CO₂RE uses three datasets. Together they answer the two questions the scheduler needs: *when* is electricity cheap and clean, and *how much* energy and time does a job need at each GPU setting.

|Dataset|Source|Size|Used for|Details|
|-|-|-|-|-|
|Grid data|EPİAŞ Transparency Platform (day-ahead price, real-time and unlicensed generation)|hourly, 2021-01 to 2026-09 (50,376 hours)|price and carbon intensity of every hour|[[Dataset](https://claude.ai/chat/Dataset)](Dataset)|
|Task data|CFPB Consumer Complaint Database, narratives archive (U.S.)|21,640 narratives → 772 rows in 6 task files|the LLM jobs that are scheduled|[[Task Data](https://claude.ai/chat/Task-Data)](Task-Data)|
|Measurement data|own measurements: smart plug at the wall and NVML on the GPU, once per second|5 jobs × 5–6 GPU settings × 3 runs|duration and energy of a job at each GPU setting (`job_profile.csv`)|[[Measurement Data](https://claude.ai/chat/Measurement-Data)](Measurement-Data)|

## 2\. Preprocessing

### Grid data

1. Download month by month with the `eptr2` client (1 s between requests, 60 s wait on rate limit); each raw file stores its fetch time.
2. Merge the three sources on an hourly timestamp in Europe/Istanbul time.
3. Licensed generation = sum of the `rt-gen` source columns (imports and exports excluded); unlicensed generation from `ren-ul-gen` is added.
4. Carbon intensity per hour = Σ (generation × emission factor) / total generation, with official ETKB emission factors.
5. Missing values are kept as empty (NaN), not filled. Hours whose unlicensed generation is not yet published have no `ci`.
6. Checks: no duplicate timestamps, every source has an emission factor, `ci` coverage (100% of hours), mismatch between `total` and the summed sources (max 23.17 MWh).
7. Releases are tagged (`data-2026-09`).

A planned carbon intensity from the day-ahead generation plan (KGÜP, `ci_planned`) has been evaluated and is being added.

### Task data

1. Read all complaints with a narrative from the archive (614,945 rows, 21,640 narratives).
2. Remove duplicates: narratives whose first 400 letters and digits (lower case) are identical (2,780 removed).
3. Keep the 8 products with the most narratives as labels.
4. Length limits from the length distribution: 50–269 words for classification, 270–1,000 words for summarization.
5. Balanced sampling with seed 42: the same number of complaints per product for classification, as even as possible for summarization.
6. Separate development files (prompt design only) from test files (measurement).
7. `manifest.json` records the parameters and the SHA-256 of the source archive and of every output file; running the script again gives byte-identical files.

### Measurement data

1. Every run logs wall power, GPU power, temperature and clock once per second, with phases `cool`, `idle1`, `load`, `idle2`.
2. Energy = power × time over the `load` phase. When the plug misses a reading, the last value is held.
3. A run is rejected if the log has a gap longer than 5 s. Only runs marked `done` in a plan file are used; warm-up and control runs are not.
4. A sweep starts only if its control run is within ±5% of the reference energy.
5. Sweeps disturbed by a known change are excluded and repeated (the first summarization sweep: the screen was dimmed during it).
6. Results are means ± standard deviation of three runs per setting; `job_profile.csv` summarizes them for the scheduler.

## 3\. Augmentation

No data augmentation is used, on purpose:

* **Grid data** is the real signal the scheduler is evaluated on. Synthetic hours would change exactly what is being measured. Robustness is tested instead with a held-out period, several deadline slacks and forecast errors.
* **Task data** is not used to train a model. The LLM runs as it is; the texts only define a realistic workload. The synthetic-data task generates new complaints, but these are the *output* of a job, not training data.
* **Measurement data** is repeated (three runs per setting, shuffled order) instead of augmented. No measurement is simulated.

## 4\. Ethics and Privacy

|Dataset|Personal data|Measures|
|-|-|-|
|Grid data|none: aggregated, public market and generation data|EPİAŞ credentials are kept in a local `.env` file and never committed|
|Task data|complaints written by consumers; CFPB publishes a narrative only with the consumer's consent and after removing personal information (shown as `XXXX`)|no attempt to re-identify anyone or to link complaints with other data; the archive ZIP is not stored in the repository; the LLM runs locally, so complaint texts are not sent to any external service; generated texts are not committed (`outputs/` is ignored)|
|Measurement data|none: power, temperature and clock readings of one computer|neutral device id (`pc-1`); no computer model names, IP addresses or user names in the repository; the plug address is a command-line argument|

The only cloud LLM call in the project (the duration-estimation test on the second laptop) sent job descriptions, not complaint texts.

The complaints are about U.S. financial products. They are used as a realistic stand-in for a bank's complaint workload, not as Turkish banking data.

## 5\. Versions

|Dataset|Version identifier|
|-|-|
|Grid data|git tag `data-2026-09`|
|Task data|`data/tasks/manifest.json` (SHA-256 of every file)|
|Measurement data|plan files in `data/raw/sweeps/` (`<task>_plan.csv`) and `results/job_profile.csv`|