<html><head></head><body><h1>CO₂RE – Measurement Data</h1>
<h2>1. Overview</h2>
<p>The measurement data records how much energy a GPU job uses at different GPU clock settings. Every run logs the wall power of the whole computer (smart plug) and the GPU's own power (NVML) once per second, so each result can be recomputed from the raw logs.</p>
<p>All data and scripts are in <code>test/shelly-plug-test/</code>: raw logs in <code>data/raw/</code>, derived tables and plots in <code>results/</code>. <code>results/job_profile.csv</code> is the input of the scheduler.</p>
<h2>2. Setup</h2>

Item | Value
-- | --
Computer | one laptop, Windows; device id pc-1 in all files
GPU | NVIDIA GeForce RTX 4060 Laptop GPU, 8 GB
Wall meter | Shelly Plug M Gen3, read once per second over its local HTTP API (Switch.GetStatus)
GPU telemetry | NVML (nvidia-ml-py), once per second
GPU setting | clock lock with nvidia-smi -lgc <MHz>,<MHz>; -pl (power limit) is not supported on this laptop GPU
Language model | Qwen3.5-9B Q4_K_M (GGUF), llama.cpp b11960, all layers on the GPU


<ul>
<li>Every task uses the least wall energy at 1200–1500 MHz; 900 MHz uses more than 1200 MHz.</li>
<li>From 900 to 1800 MHz, tasks with a larger share of input tokens slow down more. Output tokens are 2% of all tokens in classification, 18% in summarization and 77% in synthetic data. At 2100 MHz summarization and synthetic data are both within about 1% of full speed, so their order is not resolved.</li>
<li>At every clock the outputs were identical to the full-speed reference.</li>
</ul>
<p>Per-clock values with standard deviations are in <code>results/&lt;task&gt;_summary.csv</code>; GPU-side values are in the same files.</p>
<h2>8. Assumptions and Limitations</h2>
<ul>
<li>One computer, one model, Windows; three runs per setting.</li>
<li><strong>Clock lock raises idle power:</strong> in the idle phase before each LLM task run, the locked GPU drew 3.7–7.1 W (median 4.7 W), the unlocked GPU 1.5–2.3 W. A scheduler should apply the lock only while a job runs.</li>
<li><strong>Room and screen:</strong> idle power changes with room temperature (fans) and screen brightness. In the first summarization sweep the screen was dimmed during the sweep, which lowered the rest of the system by about 5 W; the whole sweep was repeated in one session.</li>
<li><strong>Cool-down:</strong> in a warm room the wait until 50 °C can take hours; sweeps are best run in the morning or at night.</li>
<li><strong>Idle power varies between runs:</strong> within the summarization sweep the wall idle power before a run ranged from 19 to 28 W. Wall energy of the load phase does not depend on it; above-idle values do, which is why each sweep uses its own idle power.</li>
<li><strong>Plug readings:</strong> the plug occasionally misses readings over Wi-Fi and the last value is held. In 5 of the 54 LLM task runs it missed more than 5 s in a row (longest 33 s). These runs are kept: GPU power stayed steady during the gaps and their energy is within the spread of the other repeats.</li>
<li>GPU-side (NVML) savings are always larger than wall savings, because the rest of the computer keeps drawing power while the job runs longer.</li>
<li><strong>GPU energy is power × time:</strong> a first comparison with NVML's energy counter (<code>pc-1</code>, matrix job, one run per setting) showed power × time 4% below the counter at full speed and 16% below at 900 MHz, so the GPU-side savings in the results are too large. Wall energy, the main result, does not use NVML. The counter is logged in every run since December 2026; the check will be repeated with LLM runs.</li>
</ul>
<h2>9. How to Reproduce</h2>
<p>From <code>test/shelly-plug-test/</code>, recompute a sweep from the raw logs:</p>
<pre><code class="language-bash">python scripts/analyze_sweep.py --folder data/raw/sweeps --plan classify_plan.csv --prefix classify --out-dir results
</code></pre>
<p>To run a new sweep, see <code>test/shelly-plug-test/README.md</code> (requires the plug, an administrator shell for the clock lock and a running llama-server).</p>
<h2>Related</h2>
<ul>
<li><a href="https://claude.ai/chat/Task-Data">Task Data</a>: the complaint files used as LLM jobs.</li>
<li><a href="https://claude.ai/chat/Grid-Data">Grid Data</a>: hourly price and carbon intensity used by the scheduler.</li>
<li><code>test/llm-estimation-test/</code>: an independent repeat of the method on a second laptop (RTX 3060).</li>
</ul></body></html># CO₂RE – Measurement Data

## 1\. Overview

The measurement data records how much energy a GPU job uses at different GPU clock settings. Every run logs the wall power of the whole computer (smart plug) and the GPU's own power (NVML) once per second, so each result can be recomputed from the raw logs.

All data and scripts are in `test/shelly-plug-test/`: raw logs in `data/raw/`, derived tables and plots in `results/`. `results/job_profile.csv` is the input of the scheduler.

## 2\. Setup

|Item|Value|
|-|-|
|Computer|one laptop, Windows; device id `pc-1` in all files|
|GPU|NVIDIA GeForce RTX 4060 Laptop GPU, 8 GB|
|Wall meter|Shelly Plug M Gen3, read once per second over its local HTTP API (`Switch.GetStatus`)|
|GPU telemetry|NVML (`nvidia-ml-py`), once per second|
|GPU setting|clock lock with `nvidia-smi -lgc <MHz>,<MHz>`; `-pl` (power limit) is not supported on this laptop GPU|
|Language model|Qwen3.5-9B Q4_K_M (GGUF), llama.cpp b11960, all layers on the GPU|

The experiments therefore vary the **GPU clock**, not a watt limit. "Power capping" in the project title is the goal; on the laptop the clock lock is used instead. A lower clock lowers the GPU's power, but it does not set a limit in watts.

**Battery:** a laptop battery could store or release energy unseen by the plug. During the plug validation tests the battery state was logged every second and stayed `Idle`. Since December 2026 `measure_run.py` logs the battery state every second (Windows) and keeps Windows awake during a run; `sweep.py` repeats a run if the battery was charging or discharging during it. Earlier sweeps did not log the battery.

**NVML at idle:** reading the GPU with NVML once per second does not raise idle power on `pc-1`: three 5-minute idle blocks without, with and again without NVML gave wall medians of 24.1, 24.9 and 25.1 W (9 Dec 2026, `data/raw/idle/`). On the second laptop it did (`test/llm-estimation-test`).

## 3\. Measurement Protocol

The full protocol, with rejection rules and a checklist for use during a sweep, is in `test/shelly-plug-test/MEASUREMENT_PROTOCOL.md`. In short:

* **One run:** cool down until the GPU is below 50 °C → 30 s idle → load (the job) → 30 s idle. The phases are logged as `cool`, `idle1`, `init`, `load`, `idle2`.
* **Same work in every run:** a fixed number of matrix multiplications, or one complete LLM task file.
* **Sweep:** every clock is run 3 times, in a shuffled order (seed 42), so warm-up and room temperature do not pile up on one setting.
* **Control run:** before each sweep a fixed matrix job (1,990 multiplications, full speed) is run and compared with its reference energy (4.74 Wh, limit ±5%). The sweep starts only if it passes.
* **Warm-up run:** with an LLM job, one extra run is done before the sweep and not used. With llama-server the model is already loaded; the warm-up brings the GPU and the server to a steady state.
* **Conditions:** on mains power with the battery not charging, browser closed, screen brightness fixed, screen-off and sleep set to Never, the computer is not touched during a sweep.

## 4\. Files

|File|Content|
|-|-|
|`data/raw/sweeps/run_<run_id>.csv`|one row per second: `ts_utc`, `device`, `label`, `phase`, `wall_w`, `wall_energy_wh`, `gpu_power_w`, `gpu_util_pct`, `gpu_temp_c`, `gpu_clock_mhz`, `work_done`; since December 2026 also `batt_status`, `batt_charge_mw`, `batt_discharge_mw` and `gpu_energy_mj` (NVML energy counter)|
|`data/raw/sweeps/runs.csv`|one row per run, including trials, warm-ups and control runs|
|`data/raw/sweeps/<task>_plan.csv`|the shuffled order of a sweep: `order`, `label`, `clock`, `repeat`, `status`, `run_id`|
|`data/raw/sweeps/control_history.csv`|control run results: energy, reference, deviation, passed|
|`data/raw/sweeps/command_<run_id>.log`|console output of the LLM job of that run|
|`data/raw/idle/`|idle baseline log and summary|
|`data/raw/plug_validation/`|first plug tests, with battery state|
|`data/raw/requests/`|token counts and timings of every request in the LLM task sweeps (`llm_requests.csv`, one row per request; `llm_request_runs.csv`, one row per run); numbers only, no prompts or answers|
|`results/<task>_summary.csv`|mean ± sd per clock and the difference to full speed|
|`results/<task>_runs.csv`|values of every valid run|
|`results/<task>_output_check.csv`|output hash of every LLM run and whether it equals the full-speed reference|
|`results/job_profile.csv`|duration and wall energy per job and clock (scheduler input)|

`wall_w` is empty when the plug missed a reading; the analysis holds the last value for that second. Run IDs keep their original labels (`tam` = full speed, `isinma` = warm-up, `kontrol` = control in the October runs).

## 5\. How Energy Is Computed

`scripts/analyze_sweep.py` recomputes every value from the per-second logs; only runs listed as `done` in a plan file are used.

|Value|Meaning|
|-|-|
|Wall energy (Wh)|plug power × time over the load phase; the main result|
|GPU energy (Wh)|NVML GPU power × time over the load phase|
|Above idle (Wh)|wall energy − idle power × duration|
|Equal window (Wh)|wall energy + idle power × (longest mean duration − duration): compares settings over the same time span|

"Idle power" is the idle power of the computer with the GPU clock unlocked, estimated per sweep from the `idle1` phase: the rest of the system is the median of wall minus GPU power over all runs (the clock lock changes only the GPU), and the GPU part is the median of the unlocked runs. It is stored as `idle_w` in `results/<task>_summary.csv` and `job_profile.csv`. The `idle2` phase is not used: right after a job it is about 4.5 W higher (fans, warm GPU). A single run that is longer than the longest mean duration gets a small negative correction in the equal-window value.

A run is rejected if the log has a gap longer than 5 s. This checks the log rows, not the plug readings: when the plug misses a reading, the last value is held (see Limitations).

## 6\. Sweeps

|Sweep|Plan file|Job|Clocks (MHz)|Date|
|-|-|-|-|-|
|Matrix (synthetic, compute-bound)|`matmul_plan.csv`|1,990 × 6144×6144 fp32 multiplications|900, 1200, 1500, 1800, full|28 Oct 2026|
|LLM benchmark|`llm_plan.csv`|`llama-bench`, 27 × (1024 read + 256 written tokens)|900–2100, full|28 Oct 2026|
|Classification|`classify_plan.csv`|480 complaints|900–2100, full|28 Nov 2026|
|Summarization|`summarize_v2_plan.csv`|120 complaints|900–2100, full|2 Dec 2026|
|Synthetic data|`synth_plan.csv`|32 complaints|900–2100, full|29 Nov 2026|

The first summarization sweep (`summarize_plan.csv`, 28 Nov 2026) is not used: the screen was dimmed during it (see Limitations). Its raw files stay in `data/raw/sweeps/`.

Idle power per sweep (`idle_w`): matrix 25.8 W, llama-bench 24.6 W, classification 26.3 W, summarization 23.0 W, synthetic data 21.2 W. A first idle baseline of 26.9 W (three 10-minute blocks, 29 Oct 2026) is no longer used, because idle power changes from day to day.

## 7\. Results

Wall energy / duration relative to full speed, means of three runs:

|GPU clock|Classification (480)|Summarization (120)|Synthetic data (32)|
|-|-|-|-|
|900 MHz|+5% / +68%|−9% / +44%|−6% / +37%|
|1200 MHz|−10% / +37%|−23% / +16%|−20% / +11%|
|1500 MHz|−15% / +20%|−23% / +7%|−19% / +5%|
|1800 MHz|−13% / +11%|−17% / +3%|−14% / +1%|
|2100 MHz|−10% / +5%|−11% / +1%|−8% / +1%|
|full speed (duration)|184 s|391 s|203 s|
|tokens per job (input / output)|129,967 / 2,661|67,970 / 14,518|2,506 / 8,416|

* Every task uses the least wall energy at 1200–1500 MHz; 900 MHz uses more than 1200 MHz.
* From 900 to 1800 MHz, tasks with a larger share of input tokens slow down more. Output tokens are 2% of all tokens in classification, 18% in summarization and 77% in synthetic data. At 2100 MHz summarization and synthetic data are both within about 1% of full speed, so their order is not resolved.
* At every clock the outputs were identical to the full-speed reference.

Per-clock values with standard deviations are in `results/<task>_summary.csv`; GPU-side values are in the same files.

## 8\. Assumptions and Limitations

* One computer, one model, Windows; three runs per setting.
* **Clock lock raises idle power:** in the idle phase before each LLM task run, the locked GPU drew 3.7–7.1 W (median 4.7 W), the unlocked GPU 1.5–2.3 W. A scheduler should apply the lock only while a job runs.
* **Room and screen:** idle power changes with room temperature (fans) and screen brightness. In the first summarization sweep the screen was dimmed during the sweep, which lowered the rest of the system by about 5 W; the whole sweep was repeated in one session.
* **Cool-down:** in a warm room the wait until 50 °C can take hours; sweeps are best run in the morning or at night.
* **Idle power varies between runs:** within the summarization sweep the wall idle power before a run ranged from 19 to 28 W. Wall energy of the load phase does not depend on it; above-idle values do, which is why each sweep uses its own idle power.
* **Plug readings:** the plug occasionally misses readings over Wi-Fi and the last value is held. In 5 of the 54 LLM task runs it missed more than 5 s in a row (longest 33 s). These runs are kept: GPU power stayed steady during the gaps and their energy is within the spread of the other repeats.
* GPU-side (NVML) savings are always larger than wall savings, because the rest of the computer keeps drawing power while the job runs longer.
* **GPU energy is power × time:** a first comparison with NVML's energy counter (`pc-1`, matrix job, one run per setting) showed power × time 4% below the counter at full speed and 16% below at 900 MHz, so the GPU-side savings in the results are too large. Wall energy, the main result, does not use NVML. The counter is logged in every run since December 2026; the check will be repeated with LLM runs.

## 9\. How to Reproduce

From `test/shelly-plug-test/`, recompute a sweep from the raw logs:

```bash
python scripts/analyze_sweep.py --folder data/raw/sweeps --plan classify_plan.csv --prefix classify --out-dir results
```

To run a new sweep, see `test/shelly-plug-test/README.md` (requires the plug, an administrator shell for the clock lock and a running llama-server).

## Related

* [[Task Data](https://claude.ai/chat/Task-Data)](Task-Data): the complaint files used as LLM jobs.
* [[Grid Data](https://claude.ai/chat/Grid-Data)](Grid-Data): hourly price and carbon intensity used by the scheduler.
* `test/llm-estimation-test/`: an independent repeat of the method on a second laptop (RTX 3060).