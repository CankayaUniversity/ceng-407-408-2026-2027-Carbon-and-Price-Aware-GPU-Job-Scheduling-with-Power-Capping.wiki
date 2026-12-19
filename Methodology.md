# CO₂RE – Methodology
 
This page describes how the project's data are produced and how its experiments are run, so that every result on this wiki can be traced back to a procedure. Each dataset has its own page with the details; this page summarizes them and links to them instead of repeating them.
 
## 1\. Overview
 
The project asks whether moving a deferrable GPU job in time and running it at a different GPU setting can lower its electricity cost and carbon emissions without missing its deadline (see [Research Objectives and Hypotheses](Research-Objectives-and-Hypotheses)). The method has four steps:
 
|Step|What is done|Result|
|-|-|-|
|1. Grid data|Hourly price and carbon intensity of Türkiye are built from EPİAŞ data|`data/processed/hourly.parquet`|
|2. GPU measurements|Real LLM jobs are run at several GPU settings while the wall power is measured|duration and energy per job and setting (`job_profile.csv`)|
|3. Estimation|Duration and energy are predicted from a job's token counts, or from a short benchmark of the job|job profiler, quick benchmark|
|4. Scheduling experiment|Strategies choose a start time and a GPU setting on every day of a past year and are scored with the actual hourly values|cost, carbon and deadline results per strategy|
 
## 2\. Datasets
 
|Dataset|Source|What it gives the method|Details|
|-|-|-|-|
|Grid data|EPİAŞ Transparency Platform, hourly, 2021-01 to 2026-10|the price and carbon intensity of every hour|[Grid Data](Grid-Data)|
|Task data|CFPB Consumer Complaint Database (U.S.), narratives archive|the LLM jobs: what is computed|[Task Data](Task-Data)|
|Measurement data|own measurements: smart plug at the wall, NVML on the GPU, once per second|how long a job takes and how much energy it uses at each GPU setting|[Measurement Data](Measurement-Data)|
 
Three choices of the method follow from these data:
 
* **Carbon intensity is computed, not downloaded.** EPİAŞ publishes generation per source, not emissions. Each hour's intensity is the emissions of all sources (generation × emission factor) divided by the generation. Three versions are kept: `ci` from all plants, `ci_licensed_only` from licensed plants and `ci_planned` from the next-day plan (KGÜP) ([Grid Data](Grid-Data#3-how-carbon-intensity-is-calculated)). Only `ci` scores results. Strategies cannot use it, because unlicensed generation is published one to two months late ([section 6](#6-scheduling-experiment)).
* **The workload is a fixed set of real complaints.** Three tasks cover the two phases of LLM inference: classification (480 complaints; long input, very short output), summarization (120 complaints; long input, medium output) and synthetic complaint generation (32 specifications; very short input, long output). One task file is one job. Prompts, output limits, temperature and seed are fixed, so the outputs do not change between runs ([Task Data](Task-Data#6-how-the-tasks-are-run)).
* **Energy is measured at the wall.** The plug measures the whole computer, which is what the electricity bill and the grid see. GPU power from NVML is logged as well, but only as a secondary value ([Measurement Data](Measurement-Data)).
 
No dataset is augmented ([Dataset Description and Preprocessing](Dataset-Description-and-Preprocessing#2-augmentation)).
 
## 3\. GPU Measurements
 
### Setup
 
|Item|pc-1|pc-2|
|-|-|-|
|GPU|NVIDIA GeForce RTX 4060 Laptop GPU, 8 GB|NVIDIA GeForce RTX 3060 Laptop GPU, 6 GB|
|Language model|Qwen3.5-9B Q4_K_M (llama.cpp, all layers on the GPU)|Qwen3.5-4B Q4_K_M (llama.cpp, all layers on the GPU)|
|GPU settings|900, 1200, 1500, 1800, 2100 MHz and full speed|900, 1200, 1500 MHz and full speed|
|Wall meter|Shelly Plug M Gen3, once per second|same|
|GPU telemetry|NVML, once per second|same|
 
The GPU setting is a **clock lock** (`nvidia-smi -lgc`). A power limit in watts (`nvidia-smi -pl`) is not supported by these laptop GPUs, so the "power capping" of the project title is done with the clock. "Full speed" is the unlocked GPU, which manages its own clock: under load about 2200–2400 MHz on pc-1, but only about 1300–1500 MHz on pc-2, whose GPU is power-limited. pc-2 was therefore measured only up to 1500 MHz. The two laptops run different models, so they are not a GPU-only comparison. pc-1 is the main dataset; pc-2 repeats the method independently on a second computer (`test/llm-estimation-test/`).
 
### What is measured
 
Every run logs the wall power, the GPU's power, clock, temperature and utilization, and a phase label once per second. LLM jobs also log the token counts and server timings of every request (numbers only). The GPU energy counter and the battery state are logged since December 2026, so pc-1's sweeps do not have them ([Measurement Data](Measurement-Data#3-files)).
 
### How energy is computed
 
|Value|Use|
|-|-|
|Wall energy|main result|
|Above idle|the energy the job adds to a computer that is on anyway|
|GPU energy|secondary; used for H7|
 
Above idle uses one idle power per sweep: that of the computer with the GPU clock unlocked, from the idle phases (`idle1`) of its runs. Idle power changes between days and even within one sweep (19–28 W on pc-1). Definitions: [Measurement Data](Measurement-Data#4-how-energy-is-computed).
 
## 4\. Experiment Protocol
 
The full protocol, with the reasons for each rule and a checklist for use during a sweep, is `test/shelly-plug-test/MEASUREMENT_PROTOCOL.md`. The task sweeps of both laptops follow it.
 
### One run
 
Cool down until the GPU is below 50 °C → 30 s idle → the job → 30 s idle. The phases are logged as `cool`, `idle1`, `load` and `idle2`. Every run does the same work: one complete task file, or a fixed number of matrix multiplications.
 
### One sweep
 
1. **Control run:** a fixed matrix job (1,990 multiplications at full speed) is compared with the computer's reference energy (4.74 Wh on pc-1), with a limit of ±5%. The sweep starts only if it passes, so that sweeps from different days are comparable.
2. **Warm-up run** (LLM jobs only): one run that is not used, so the GPU and the server are in a steady state.
3. **Measured runs:** every GPU setting 3 times, in a shuffled order (seed 42), so that warm-up and room temperature do not pile up on one setting. The order is saved in a plan file; an interrupted sweep resumes from it.
 
### Conditions
 
On mains power with the battery not charging. Since December 2026 the battery state is logged every second, and a run during which it charged or discharged is repeated; pc-1's sweeps are older ([Measurement Data](Measurement-Data#8-assumptions-and-limitations)). Screen brightness fixed, screen-off and sleep disabled, browser and other programs closed, Windows updates and cloud sync paused. Nobody touches the computer during a sweep, and every disturbance is written into a notes file.
 
### When data are not used
 
|Case|Rule|
|-|-|
|Log gap longer than 5 s|the run is dropped and repeated|
|Plug missed readings for more than 5 s in a row|the last value is held; the run is kept if its energy is within the spread of the other repeats, and reported|
|Control run fails|no sweep until the cause is found|
|Output differs from the full-speed reference|the run is not comparable and is investigated|
|Known disturbance during a sweep (screen, program, power plan)|the whole sweep is repeated in one session; the old files are kept and the reason is written down|
 
### Output check
 
For LLM jobs, the outputs of every run are compared with the full-speed reference (SHA-256 of all outputs). On both laptops they were identical at every GPU setting, so a lower clock changes only the time and the energy of a job, not its result.
 
## 5\. Estimation
 
The scheduler needs a job's duration and energy at every GPU setting before the job runs.
 
* **Job profile** (`test/shelly-plug-test/results/job_profile.csv`): the mean measured duration and energy of each measured job at each setting. The scheduling experiment uses it directly.
* **Job profiler** (`src/job_profiler`): predicts duration from token counts. For each setting, reading the input (prefill) and writing the output (decode) of a request take a time that is linear in their tokens (slopes shared by all tasks, an intercept per task). Each request adds the task's mean measured overhead outside the server's own timings. The output length, which is not known before a job runs, is estimated from the task. Energy is the mean measured power × the predicted time. It is validated on documents it was not trained on, and the errors are reported separately for known and estimated output lengths.
* **Quick benchmark** (`src/job_benchmark`): for a task that has not been measured, 20 random requests of the job are run before it. The job's own level (answer length, time per request) comes from this sample; how much slower each other GPU setting is comes from the profiler. It is validated by treating each measured task in turn as new.
 
## 6\. Scheduling Experiment
 
The strategies are compared on historical data in a simulation (`src/simulation`):
 
|Item|Value|
|-|-|
|Period|1 Oct 2025 – 30 Sep 2026, one job per day|
|Job|a measured job from `job_profile.csv`, optionally repeated (`--size`)|
|Arrival and deadline|arrives at 18:00, must finish by 08:00 the next morning|
|Decision|a start time (every 15 minutes) and a GPU setting|
|Objective|cost (TL), carbon (kg CO₂) or cost + carbon price × carbon|
|Energy counted|above idle (default: the computer is on anyway) or all wall energy|
 
**What a strategy knows when the job arrives:** the day-ahead price is published at 14:00 for the next day, so the price is known up to the deadline. The actual carbon intensity is not known. A strategy uses either the latest observed day of `ci_licensed_only` (`naive`) or the latest published KGÜP plan (`planned`). The next day's plan is assumed published by 23:00, so the night hours use today's plan ([Grid Data](Grid-Data#4-planned-carbon-intensity-ci_planned)). Every decision is scored afterwards with the actual price and the actual `ci`, and the deadline is checked with the measured duration.
 
|Strategy|Start time|GPU setting|
|-|-|-|
|`immediate`|at arrival|full speed|
|`night_rule`|02:00 (at arrival if that would miss the deadline)|full speed|
|`time_only`|best start in the window|full speed|
|`clock_only`|at arrival|best setting|
|`joint`|best start and best setting together||
|`oracle`|as `joint`, but knowing the actual values (an upper bound, not a usable method)||
 
All strategies see the same days, jobs and deadlines. Savings are reported against `immediate`.
 
## 7\. How the Hypotheses Are Tested
 
|Hypothesis|Data|Supported if|
|-|-|-|
|H1: a lower clock can save energy with only a small slowdown, for every task|Measurement data: wall energy and duration of each task at each clock, against full speed|for every task, at least one locked clock uses less wall energy than full speed with a slowdown of at most **[to be agreed]**|
|H2: tasks that mostly write slow down less than tasks that mostly read|Measurement data: slowdown of each task at each locked clock; output share of each task's tokens|at every locked clock, the slowdown is smaller for a larger output share, beyond the run-to-run spread|
|H3: duration can be predicted before the job runs|Job profiler on held-out documents; quick benchmark with each task treated as new|the prediction error with estimated output lengths is lower than that of a constant-duration estimate; errors are reported separately for known and estimated output lengths|
|H4: choosing the start time and the GPU setting together saves more than choosing one|Scheduling experiment: `joint` against `time_only` and `clock_only`, with the same information|`joint` has a lower total objective than both, for every task and objective|
|H5: information available in advance keeps most of the saving of perfect knowledge|Scheduling experiment: (`immediate` − strategy) ÷ (`immediate` − `oracle`) for `joint` with `naive` and with `planned` carbon information|the strategy keeps more than half of the oracle's saving|
|H6: the lowest clock does not use the least energy|Measurement data: wall energy at each clock|for every task, the lowest clock (900 MHz) is not the one with the least wall energy|
|H7: measuring only the GPU overstates the saving|Measurement data: saving against full speed in GPU energy and in wall energy|the GPU-side saving is larger than the wall saving at the clocks that save energy|
 
O6 (real hardware) is tested in the spring semester: selected schedules are run on pc-1, and the predicted wall energy is compared with the measured wall energy run by run.
 
## 8\. Limits of the Method
 
* Mostly one computer and one model; the second laptop runs a smaller model, so the two are not directly compared.
* Three runs per setting; differences smaller than the run-to-run spread are not interpreted.
* One job per day in the scheduling experiment; several jobs competing for the GPU are planned for the spring semester.
* The price is the wholesale day-ahead price, and the carbon intensity is the average of generation in Türkiye, not the marginal emissions of an extra kWh.
* The complaints are English texts about U.S. financial products, used as a stand-in for a bank's complaint workload.
 
## Related
 
* [Research Objectives and Hypotheses](Research-Objectives-and-Hypotheses)
* [Dataset Description and Preprocessing](Dataset-Description-and-Preprocessing): [Grid Data](Grid-Data), [Task Data](Task-Data), [Measurement Data](Measurement-Data)
* [Project Plan](Project-Plan)
 