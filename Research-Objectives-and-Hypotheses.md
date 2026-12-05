# CO₂RE – Research Objectives & Hypotheses

## 1\. Aim

To find out whether choosing **when** a deadline-bound LLM batch job runs and **at which GPU setting** reduces its electricity cost and carbon emissions in Türkiye, measured at the wall, without missing deadlines.

## 2\. Research Questions

|ID|Question|
|-|-|
|RQ1|How do wall energy and duration of LLM batch jobs change with the GPU setting, and how does this depend on the job's input and output length?|
|RQ2|How accurately can a job's duration and energy be predicted before it runs?|
|RQ3|How much cost and carbon does a scheduler save by choosing start time and GPU setting together, compared with simpler strategies, and how does this depend on deadline slack and forecast quality?|

## 3\. Objectives

|ID|Objective|Success criterion|Term|
|-|-|-|-|
|O1|Build an hourly table of day-ahead price, actual grid carbon intensity and planned carbon intensity (from KGÜP, `ci_planned`) for Türkiye|2021-01 to 2026-10, carbon intensity for > 95% of hours|407|
|O2|Measure duration and wall energy of three LLM tasks at six GPU settings|3 repeats per setting, control run within ±5%, identical outputs at every setting|407|
|O3|Build a model that predicts a job's duration and energy from its token counts and GPU setting|error ≤ 5% with true token counts, ≤ 15% with output tokens estimated before the run (held-out jobs)|407–408|
|O4|Develop a scheduler that chooses start time and GPU setting for each job under hard deadlines|no missed deadline in any evaluated scenario|408|
|O5|Compare the scheduler with baseline strategies on historical data|results on a held-out period, at several deadline slacks|408|
|O6|Run selected schedules on real hardware and check them at the wall|measured energy within ±5% of the prediction|408|

## 4\. Hypotheses

The GPU setting is a locked GPU clock (`nvidia-smi -lgc`), because the laptop GPU does not support a power limit (see [Measurement Data](Measurement-Data)). "Full speed" means the unlocked default.

### A. Energy behaviour (RQ1)

|ID|Hypothesis|How it is tested|
|-|-|-|
|H1|For every task there is a locked clock that saves **at least 10% wall energy** with **less than 10% slowdown** compared with full speed.|Clock sweep per task; criterion from Zhao et al. [\[6\]](Literature-Review), applied to wall energy instead of GPU energy|
|H2|The lowest clock is **not** the lowest-energy setting: wall energy is U-shaped over the clock, because the rest of the computer keeps drawing power while the job runs longer.|Wall energy at every clock: the minimum is at an intermediate clock and energy rises towards both ends|
|H3|Output-heavy (decode-heavy) tasks slow down less at lower clocks than input-heavy (prefill-heavy) tasks.|Slowdown at the same clock: synthetic data vs classification and summarization|
|H4|The saving measured on the GPU alone (NVML) is larger than the saving at the wall, so GPU-side measurement alone overstates the benefit for the whole computer.|GPU-side vs wall-side saving for every run|

### B. Prediction (RQ2)

|ID|Hypothesis|How it is tested|
|-|-|-|
|H5a|Given the true token counts, duration per GPU setting follows `t = a·N_in + b·N_out + c·N_req` with a mean absolute percentage error ≤ 5% on held-out jobs; energy is predicted as duration × the mean power of that setting in the profile.|Fit on per-request logs of the sweeps, test on held-out requests and jobs|
|H5b|With `N_out` estimated before the run (from the measured output length per task type), the mean absolute percentage error of the duration stays ≤ 15%.|Same test, using estimated instead of true output tokens|

The number of output tokens is not known before a job runs, and it is the most expensive part of the job, so H5b is the realistic case. `max_tokens` caps the number of output tokens, which gives a conservative duration estimate for deadline planning, but it overestimates the typical duration.

### C. Scheduling (RQ3)

|ID|Hypothesis|How it is tested|
|-|-|-|
|H6|Choosing start time and GPU setting together saves at least 5 percentage points more than the better of the two single-lever variants, measured against "run immediately at full speed", for the combined cost (energy cost + carbon price × carbon), at every evaluated slack and carbon price. Slacks, carbon prices and the evaluation period are fixed before the evaluation.|Historical simulation: joint scheduler vs time-only and clock-only variants|
|H7|The median saving does not decrease as the deadline slack increases.|Same simulation at several slacks (e.g. 6, 12, 24 h)|
|H8|Scheduling with information available at decision time (planned carbon intensity, published prices) keeps at least 90% of the saving of a perfect-foresight schedule.|Gap between the forecast-based schedule and the hindsight-optimal schedule|

**Baselines:** run immediately at full speed; fixed night start at full speed; time-only (best start, full speed); clock-only (start immediately, best clock); perfect foresight (upper bound).

**Carbon** of a job is its wall energy × the carbon intensity of the hours it runs in. **Cost** is its wall energy × the day-ahead price (PTF) of those hours. Cost and carbon are combined with a carbon price, and results are reported over a range of carbon prices.

## 5\. Current Status (as of 2026-12-05)

|ID|Status|Evidence so far|
|-|-|-|
|H1|partly supported (2 of 3 tasks)|summarization: −23.0% energy, +7% duration at 1500 MHz; synthetic: −19.4%, +5% at 1500 MHz. Classification just misses: the only clock with < 10% slowdown is 2100 MHz, which saves 9.996%|
|H2|preliminary support|in all three tasks the minimum is at 1200–1500 MHz and energy rises towards 900 MHz and full speed; classification at 900 MHz uses 4.7% *more* than full speed. The U-shape also holds for energy above idle (computer on anyway), where 900 MHz saves less than 1200–1500 MHz in every task|
|H3|preliminary support|slowdown at 1200 MHz: synthetic data (77% of tokens are output) +11%, summarization (18%) +16%, classification (2%) +37%; same order from 900 to 1800 MHz. At 2100 MHz summarization and synthetic data are both within about 1% of full speed, so their order is not resolved|
|H4|preliminary support|GPU-side saving larger than wall saving in every sweep|
|H5a, H5b|open|not yet tested on LLM jobs. On matrix-multiplication jobs of known size (second laptop), a formula fitted to measurements was within 0.2–0.6%, an LLM's own estimate 17–76% off|
|H6|mixed|historical simulation (summarization ×10, one year, energy above idle, KGÜP plan published by 23:00): with the cost objective the joint choice saves 61.9% of the cost vs 45.6% for time only (+16 points); with the carbon objective it saves 30.2% of the carbon vs 30.5% for clock only (−0.3 points). In the 18:00–08:00 window the GPU setting gives almost all of the carbon saving, and shifting the start with imperfect carbon information can slightly hurt|
|H7|open|simulation at several slacks still to be run|
|H8|preliminary support|historical simulation (summarization ×10, carbon objective, one year), with only the information available at decision time: the joint choice saves 30.2% of the carbon with the KGÜP plan (96.8% of the oracle's 31.2%), 30.8% if the plan is online by 17:00 (98.7%), and 29.8% with a persistence forecast of licensed-only intensity (95.5%). Earlier evidence: the hour that KGÜP plans as cleanest emits only 0.5% more carbon than the truly cleanest hour (median over 365 days)|

"Preliminary" means one computer, one model and three repeats per setting.

## 6\. Scope

* Delay-tolerant LLM batch jobs (classification, summarization, synthetic data) on one local GPU; no online serving.
* Türkiye's day-ahead price (PTF) and average, production-based carbon intensity; no marginal emissions. PTF is a wholesale price; retail tariffs are not modelled.
* Energy and carbon at the wall of one computer; no data-centre cooling or embodied emissions.
