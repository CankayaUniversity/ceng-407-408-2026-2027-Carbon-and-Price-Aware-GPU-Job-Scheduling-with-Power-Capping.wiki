# CO₂RE – Measurement Data
 
## 1\. Overview
 
The measurement data records how much time and energy a GPU job needs at different GPU clock settings. Every run logs the wall power of the whole computer (smart plug) and the GPU's own power (NVML) once per second, so each result can be recomputed from the raw logs. How runs and sweeps are carried out is described in [Methodology](Methodology#4-experiment-protocol); the full protocol, with a checklist for use during a sweep, is in `test/shelly-plug-test/MEASUREMENT_PROTOCOL.md`.
 
The main measurements were made on `pc-1`. Its data and scripts are in `test/shelly-plug-test/`, and `results/job_profile.csv` is the input of the scheduler. A second laptop, `pc-2`, repeated the task measurements with a smaller model ([section 7](#7-second-laptop-pc-2)).
 
## 2\. Setup
 
|Item|Value|
|-|-|
|Computer|one laptop, Windows; device id `pc-1` in all files|
|GPU|NVIDIA GeForce RTX 4060 Laptop GPU, 8 GB|
|Wall meter|Shelly Plug M Gen3, read once per second over its local HTTP API|
|GPU telemetry|NVML (`nvidia-ml-py`), once per second|
|GPU setting|clock lock with `nvidia-smi -lgc`; a power limit in watts (`-pl`) is not supported on this laptop GPU|
|Language model|Qwen3.5-9B Q4_K_M (GGUF) on llama.cpp, all layers on the GPU|
 
## 3\. Files
 
All paths are relative to `test/shelly-plug-test/`.
 
|File|Content|
|-|-|
|`data/raw/sweeps/run_<run_id>.csv`|one row per second: phase, wall power, GPU power, utilization, temperature and clock|
|`data/raw/sweeps/<task>_plan.csv`|the shuffled order of a sweep and the run ID of each run|
|`results/<task>_summary.csv`|mean and standard deviation per clock, and the difference to full speed|
|`results/job_profile.csv`|duration and energy per job and clock (scheduler input)|
 
The other files (list of all runs, control runs, command logs, token counts per request, idle and plug tests) are described in `test/shelly-plug-test/README.md`.
 
## 4\. How Energy Is Computed
 
`scripts/analyze_sweep.py` recomputes every value from the per-second logs. Only runs marked as done in a plan file are used.
 
|Value|Meaning|
|-|-|
|Wall energy (Wh)|plug power × time over the job; the main result|
|GPU energy (Wh)|NVML GPU power × time over the job|
|Above idle (Wh)|wall energy − idle power × duration|
 
Idle power is estimated separately for each sweep from the idle phase before the runs, because it changes from day to day. It is stored as `idle_w` in the summary files and in `job_profile.csv`.
 
## 5\. Sweeps
 
|Sweep|Plan file|Job|Clocks (MHz)|Date|
|-|-|-|-|-|
|Matrix (synthetic, compute-bound)|`matmul_plan.csv`|1,990 × 6144×6144 fp32 multiplications|900, 1200, 1500, 1800, full|28 Oct 2026|
|LLM benchmark|`llm_plan.csv`|`llama-bench`, 27 × (1024 read + 256 written tokens)|900–2100, full|28 Oct 2026|
|Classification|`classify_plan.csv`|480 complaints|900–2100, full|28 Nov 2026|
|Summarization|`summarize_v2_plan.csv`|120 complaints|900–2100, full|2 Dec 2026|
|Synthetic data|`synth_plan.csv`|32 complaints|900–2100, full|29 Nov 2026|
 
The first summarization sweep (`summarize_plan.csv`, 28 Nov 2026) is not used, because the screen was dimmed during it. Its raw files stay in `data/raw/sweeps/`.
 
## 6\. Results
 
Wall energy / duration relative to full speed, means of three runs:
 
|GPU clock|Classification (480)|Summarization (120)|Synthetic data (32)|
|-|-|-|-|
|900 MHz|+5% / +68%|−9% / +44%|−6% / +37%|
|1200 MHz|−10% / +37%|−23% / +16%|−20% / +11%|
|1500 MHz|−15% / +20%|−23% / +7%|−19% / +5%|
|1800 MHz|−13% / +11%|−17% / +3%|−14% / +1%|
|2100 MHz|−10% / +5%|−11% / +1%|−8% / +1%|
|full speed (duration)|184 s|391 s|203 s|
 
* Every task uses the least wall energy at 1200–1500 MHz; 900 MHz uses more than 1200 MHz.
* Tasks with a larger share of input tokens slow down more when the clock is lowered: classification the most, synthetic data the least.
* At every clock the outputs were identical to the full-speed reference.
 
## 7\. Second Laptop (pc-2)
 
The three task sweeps were repeated on a second laptop, `pc-2` (RTX 3060 Laptop GPU, 6 GB, Qwen3.5-4B Q4_K_M), on 7–8 Dec 2026. The task files, model settings and protocol were the same; the clocks were 900, 1200 and 1500 MHz and full speed.
 
* Lowering the clock saves almost no wall energy on `pc-2`. Its GPU is power-limited and runs at only about 1300–1500 MHz at full speed (`pc-1`: 2200–2400 MHz), so a lower clock mostly makes the job longer.
* GPU energy alone still falls, so a GPU-only meter would show savings that the wall meter does not.
* As on `pc-1`, input-heavy tasks slow down more, and the outputs were identical at every clock.
 
Data: `test/llm-estimation-test/results/task_sweeps/` (including `job_profile_pc-2.csv` and `compare_pc1_pc2.csv`). Details: `test/llm-estimation-test/README.md`.
 
## 8\. Assumptions and Limitations
 
* Each laptop was measured with one model, on Windows, with three runs per setting. `pc-1` sweeps before December 2026 did not log the battery state; in the plug validation tests it stayed idle.
* **Clock lock raises idle power:** a locked GPU draws a few watts more at idle than an unlocked one. A scheduler should apply the lock only while a job runs.
* **Idle power changes** from day to day and even between runs of one sweep (room temperature, fans, screen brightness). Wall energy of a job does not depend on it; above-idle values do, which is why each sweep uses its own idle power.
* **Plug readings:** the plug occasionally misses readings over Wi-Fi, and the last value is held. In 4 of the 54 LLM task runs it missed more than 5 s in a row during the job. These runs are kept: GPU power stayed steady during the gaps.
* **GPU energy is power × time:** a first check against NVML's energy counter suggests that this overstates the GPU-side savings. GPU-side savings are also larger than wall savings, because the rest of the computer keeps drawing power while the job runs longer. Wall energy, the main result, does not use NVML. The counter is logged in every run since December 2026, and the check will be repeated with LLM runs.
 
## 9\. How to Reproduce
 
From `test/shelly-plug-test/`, recompute a sweep from the raw logs:
 
```bash
python scripts/analyze_sweep.py --folder data/raw/sweeps --plan classify_plan.csv --prefix classify --out-dir results
```
 
To run a new sweep, see `test/shelly-plug-test/README.md` (requires the plug, an administrator shell for the clock lock and a running llama-server).
 
## Related
 
* [Dataset Description and Preprocessing](Dataset-Description-and-Preprocessing): overview of all three datasets.
* [Methodology](Methodology): how the data are produced and how the experiments are run.
* [Task Data](Task-Data): the complaint files used as LLM jobs.
* [Grid Data](Grid-Data): hourly price and carbon intensity used by the scheduler.
 