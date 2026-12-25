# APPENDIX A: Mandatory Project Report Supplement Form

**Project Title: CO₂RE -  Carbon and Price Aware GPU Job Scheduling with Power Capping**

## 1. Basic Science, Mathematics, and Computer Engineering Foundations (PÇ2)

***Explain which topics you learned in your basic science, mathematics, and computer engineering courses you used in carrying out the project, and for what purpose (course, topic, purpose).***

### Physics - PHYS132

**Topics:** Electric power and energy, conservation of energy, heat and temperature, the link between power, voltage and clock frequency in electronic circuits.

**Purpose in the project:** The measurements read the power of the computer and of the GPU and turn these readings into the energy a job uses. Heat and temperature matter in the measurement protocol, because a hot GPU draws more power and runs slower, so each run starts only after the GPU has cooled down. Power capping rests on the link between power and clock frequency: locking the GPU clock limits its power. In the grid data, a job's carbon is its energy multiplied by the carbon intensity of each hour.

### Calculus - MATH-157

**Topics:** Definite integrals and numerical integration, rates of change and slopes.

**Purpose in the project:** Integration turns the power samples of a run into its energy. The simulation also integrates the hourly price and carbon intensity over a job's run to find its cost and carbon at each possible start time. In the job profiler and the job benchmark, the time a job needs per input and output token is a slope. These slopes are used to estimate the job's duration at other GPU settings.

### Linear Algebra - MATH-205

**Topics:** Matrix multiplication, matrix–vector products, weighted sums of vectors, least-squares fitting.

**Purpose in the project:** Large matrix multiplications are the reference job in the measurements and the control run before each sweep. An LLM also works through matrix products: reading the input is limited by compute speed, writing the output by memory speed. The job profiler finds the time per token with least-squares fitting. The carbon intensity of each hour is a weighted sum of the energy sources' emission factors.

### Probability and Statistics - CENG-235

**Topics:** Mean, median, standard deviation, randomisation and random sampling, percentiles, error measures, correlation.

**Purpose in the project:** Each setting is repeated in a shuffled order so that the order of runs does not bias the results, which are reported as mean and standard deviation. The job benchmark estimates a job from a random sample of its requests, and its accuracy and that of the job profiler are reported with error measures. Task length limits come from percentiles of the complaint lengths, and the planned carbon intensity is compared with the actual one by rank correlation.

### Data Structures and Algorithms - CENG - 218/383

**Topics:** Arrays and tables, hash tables, searching, prefix sums, randomised ordering, hashing.

**Purpose in the project:** The simulation searches the possible start times and GPU settings before the deadline and picks the best one. It uses running totals (prefix sums) to find the average price and carbon over any run quickly. A sweep is a shuffled list of runs with a status for each, so an interrupted sweep can continue where it stopped. The data pipeline keeps monthly files with a manifest, so only missing or recent months are downloaded again.

### Computer Organization - CENG-222

**Topics:** Processor clock frequency, compute-bound and memory-bound workloads, memory bandwidth.

**Purpose in the project:** The GPU clock frequency is the setting the scheduler controls. Lowering it slows the compute-bound part of an LLM job (reading the input) more than the memory-bound part (writing the output). The GPU's memory size decided which model each laptop could run, using reduced precision so that the model fits. On the second laptop, the CPU and the GPU share one power budget, so a lower GPU clock did not always lower the computer's total power.

### Operating Systems - CENG-328

**Topics:** Process scheduling, deadlines, processes and exit codes, interrupts.

**Purpose in the project:** The project's main problem is a scheduling problem: each deferrable job gets a start time and a GPU setting so that it meets its deadline. The measurement scripts run the job as a separate process, record power in a background thread, and use exit codes to tell finished runs from failed ones. The computer is kept awake during runs. The data pipeline writes files in a single step, so a crash never leaves a half-written file.

### Computer Networks - CENG-393

**Topics:** Client–server model, HTTP and web APIs, timeouts and retries.

**Purpose in the project:** The smart plug is read over its HTTP API on the local network during every run. The LLM runs as a local server: the task scripts wait until it is ready, send it their requests and retry the ones that fail. The data pipeline downloads price and generation data from the EPİAŞ Transparency Platform API, with retries on errors and timeouts. The dashboard runs in a web browser.

### Software Engineering - CENG - 396

**Topics:** Version control, code review, testing, continuous integration, documentation.

**Purpose in the project:** The team works in branches on GitHub and merges changes through pull requests that other members review. Each component has automated tests that run in GitHub Actions with coverage limits. The code is modular, so a new scheduling strategy can be added as a single function. Raw data, fixed seeds and input checksums keep the results reproducible, and the work is documented in the wiki and README files.

## 2. Independent & Lifelong Learning — Newly Learned Tools and Techniques (PÇ4, PÇ11)

The following were not covered in our courses. We learned them mainly from official documentation, related papers and our own trial measurements.

| **Tool/technique**                                          |**What we used it for**                                                            |
| ----------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| Smart plug measurement (Shelly Plug M Gen3, local HTTP API) | Reading the wall power of the whole computer once per second                       |
| NVIDIA NVML and nvidia-smi                                  | Reading GPU power, clock and temperature; locking the GPU clock                    |
| Local LLM inference (llama.cpp, quantized GGUF models)      | Running classification, summarization and text generation on our own laptops       |
| Prefill/decode analysis                                     | Separating the time spent reading the input from the time spent writing the answer |
| Energy measurement method                                   | Control runs, warm-up, cooling, idle correction, repeated runs in shuffled order   |
| EPİAŞ Transparency Platform and eptr2                       | Collecting hourly electricity price and generation data                            |
| Carbon intensity calculation                                | Estimating kg CO₂ per kWh from the hourly generation mix                           |
| Parquet                                                     | Storing the hourly dataset                                                         |
| Streamlit                                                   | Building the dashboard                                                             |
| GitHub Actions                                              | Running the tests automatically on pull requests                                   |

Some lessons came only from experiments. For example, reading the GPU sensors every second kept an idle GPU awake and raised idle power from 27.9 W to 59.6 W. We therefore added idle measurements without GPU polling. We also learned that a charging laptop battery adds about 40 W to the wall reading. Our measurement protocol therefore requires both laptops to be plugged in with the battery not charging, and our scripts log the battery state.

## 3. Changes to Proposed Techniques, Resources, and Tools (PÇ4)

The first proposal specified a desktop computer and a GPU power limit in watts. We used two laptops we already owned. Neither setup allowed us to change the power limit directly, so we varied the GPU clock. We used a Shelly Plug M Gen3 in place of the proposed Plug S Gen3. Its local HTTP interface let us record the whole laptop’s power once per second.

We initially planned to use a model with 1–3 billion parameters. With Q4_K_M quantization, Qwen3.5-9B fit on PC-1 (RTX 4060 Laptop GPU, 8 GB). PC-2 (RTX 3060 Laptop GPU, 6 GB) had less GPU memory, so we used Qwen3.5-4B from the same family with the same quantization.

We could not find a suitable labeled Turkish complaint dataset with clear licensing terms. We therefore replaced the planned Turkish documents with English narratives from the U.S. Consumer Financial Protection Bureau (CFPB). We classified and summarized these complaints. We used product and issue categories to generate synthetic complaints.

For the initial tests, we replaced Blender rendering and model training with matrix multiplication and a fixed-token language model benchmark. These tests let us repeat the same amount of work at each clock setting. A fixed matrix job also helped us check the setup before each task sweep.

We collected hourly EPİAŞ data from January 2021 through October 2026 to compare different years. We kept the planned one-year window for the scheduling example in Section 6.a.

We used published day-ahead prices and two carbon estimates, one based on recent licensed generation and one on generation plans (KGÜP). These give us a baseline for further forecasting work. We have not yet implemented the proposed LightGBM and LSTM/TCN models.

We compared strategies on the same historical days and added a clock-only strategy to separate the effect of changing the clock from the effect of waiting. The CENG 408 plan includes scheduling competing jobs and testing selected schedules on real hardware.

## 4. Limitations of Techniques, Resources, and Tools (PÇ4)

Work completed in CENG 407. The laptop GPUs used in the project did not support direct watt-based power capping, so we used GPU clock locking to vary power consumption indirectly. The two laptops ran different language models because of their GPU memory capacities. We compared each configuration against its own unlocked reference. To account for measurement variability, we repeated runs, controlled GPU temperature, checked idle power, and used whole-computer energy measured at the wall for cost and carbon calculations.

The token-based profiler was calibrated for PC-1 and its tested language model. Its accuracy depends on the measured input ranges, the estimate of output length, and the assumption that average power remains comparable at other batch sizes. We evaluated duration on held-out documents, reported errors separately for known and estimated output lengths, and compared predicted energy with measured energy at the run level. The dashboard distinguishes measured profiles from estimated jobs and flags estimates outside the measured input range or at a different batch size.

The historical simulation uses hourly electricity data, assumes one job per day on one GPU, and spreads energy uniformly over each job’s runtime. Scheduling decisions use information available at job arrival. Historical observations are then used to score those decisions, with a separate perfect-information strategy as a reference.When multiple jobs share a GPU, queueing delays can affect whether they meet their deadlines. The current simulation does not model this scenario.

Planned for CENG 408. We plan to evaluate mixed workloads, test selected schedules on real hardware, and assess how prediction errors affect deadline compliance. Applying the profiler to another device or language model will require separate calibration and validation.We plan to evaluate CP-SAT as a candidate approach for scheduling multiple jobs on shared GPU resources.

## 5. Addressing Future Requirements (PÇ3)

Each module is independent and documented so one part can be changed without breaking the others. Pinned dependency versions, automated tests on every pull request and written contribution rules keep the code stable.

Grid data is stored month by month so new months can be added with one command without downloading the old data again. Build checks stop the update if data is missing or incomplete.

All strategies share one interface in the simulation. Future methods such as the CP-SAT scheduler and job batching can be added and compared without changing the test bed. Also the scheduler plans jobs in advance and does not run alongside them, so more jobs increase only planning time, not GPU load.

Measurements use standard GPUs and a smart plug, so other GPU models can be added by repeating the same measurement steps. No custom hardware is built.

## 6. Realistic Constraints and Conditions (PÇ3)

### a. Economic Constraints and Cost

**Constraint identified in the proposal.** Most large electricity consumers in Türkiye pay one price per month. Moving a job to a cheaper hour lowers the bill only for consumers with hourly pricing. Using less energy lowers it for everyone. The proposal therefore planned to report cost results by contract type. It also selected two laptops and a smart plug as the hardware, not data-centre equipment.

**Additional constraints during the project**

-  **GPU memory:** The second laptop has only 6 GB of GPU memory, so the 9B model selected in the proposal did not fit.
- **Measurement time:** One task sweep took about 1.5 to 6 hours, mostly because of cooling between runs.
- **Small absolute saving:** The energy cost of a single laptop is low, so the saving in TL is also small.

**Steps taken**

- **Hardware cost:** We used two laptops that team members already owned. The only equipment bought for the project was smart plugs (2 × 630 TL = 1,260 TL).
- **Software cost:** We used free tools and openly available models (llama.cpp, Qwen3.5, Python, Streamlit) and free EPİAŞ data. Running the models locally also avoided cloud GPU and API fees.
- **GPU memory:** We used 4-bit quantized models: the 9B model on laptop 1 (8 GB) and a smaller 4B model on laptop 2 (6 GB).
- **Measurement time:** We developed a short benchmark that estimates the duration and energy of a new job from about 20 of its requests.

**Unit and operating cost by contract type.** We simulated one year (October 2025 – September 2026) with 1,200 summaries per day on laptop 1, using measured wall energy. For hourly pricing we used the day-ahead market price (PTF). The baseline runs every job immediately at full GPU speed.

|                      | **Hourly pricing**       |**One price per month**       |
| ------------------------ | ------------------------ | ----------------------------- |
| What lowers the bill     | Start time and GPU clock | GPU clock only                |
| Cost per 1,000 summaries | 0.35 TL → 0.15 TL        | Depends on the contract price |
| Yearly use or cost       | 153 TL → 64 TL           | 54 kWh → 42 kWh               |
| Saving                   | about 58% lower cost     | about 23% less energy         |

These costs include only the market price of energy, not taxes or distribution fees. With one price for all hours, the energy part of the bill falls by the same share as the energy, but fixed charges do not change.

**Payback period.** One plug costs 630 TL. With hourly pricing and this workload, one laptop saves 89 TL per year, so the plug pays for itself in about 7 years. This time gets shorter with larger workloads or when one plug is used to profile several computers.

### b. Environmental Issues and Sustainability

Work completed in CENG 407. The project addresses operational energy efficiency and estimated carbon emissions from GPU computing. We measured whole-computer electricity use at several GPU clock settings and tested whether flexible workloads could run during hours with lower estimated grid carbon intensity while meeting their deadlines. We report energy use and estimated emissions separately because reducing energy use and shifting it to lower-carbon hours affect emissions in different ways.

The evaluation uses the average operational carbon intensity of electricity generation in Türkiye. It covers electricity used by the tested computer during the workload. Zero-emission operation, hardware life-cycle impacts, electronic waste, and recycling are outside the evaluation scope. The experiments used existing laptops and external meters. Energy efficiency supports SDG 7 (Affordable and Clean Energy), and carbon-aware scheduling supports SDG 13 (Climate Action).

Planned for CENG 408. We plan to measure energy use for selected schedules on real hardware and compare it with the predicted values. This will help establish how well the energy and carbon estimates reflect actual runs.

### c. Manufacturability

Work completed in CENG 407. The project does not manufacture any hardware. The result is software that runs on existing computers, so mass production and production time do not apply. The only purchased item is a Shelly Plug M Gen3 smart plug: a low-cost commercial product that is available in Türkiye and needs no modification. The two laptops were already available to the team.

The main constraint is procurement and setup rather than production. The GPU must support clock locking through the NVIDIA driver, which needs administrator rights. Each new computer must be measured before it can be scheduled, and a full measurement sweep takes several hours. All software is open source and installed with standard package tools, and the language models are free to download.

Planned for CENG 408. No hardware production is planned. Adding another computer or GPU will only require repeating the documented measurement steps with the same plug.

### d. Health and Safety

The proposal ruled out building a meter connected directly to mains voltage. We used a commercial smart plug without opening it or changing the wiring.

We monitored GPU temperature through NVML. In the controlled task measurements, we waited for the GPU to cool below 50 °C before the initial idle period of each run. The PC-1 measurement script also stops its built-in matrix workload if it detects a temperature of 92 °C or higher.

The Streamlit dashboard lets users compare schedules without running hardware experiments. It identifies the source of each estimate, warns about inputs outside the measured conditions and shows missed deadlines. The dashboard does not run jobs or change GPU settings.

### e. Ethical and Legal Dimensions

Grid data comes from the public EPİAŞ Transparency Platform through its official API, using our own registered account. Account credentials are kept in a local .env  file and are never committed. Emission factors come from official ETKB publications and peer-reviewed sources and they are cited in the code and wiki. Results are reported with their limits.Strategies use only data available at decision time. Oracle results are shown only as an upper bound.

The project processes no personal data, so KVKK does not apply. CFPB complaints are public and already anonymized. Since the repository is public, committing personal or device data is forbidden. All software is open source with permissive licences and no paid or pirated software is used.

### f. Social and Political Dimensions

The proposal considered organizations in Türkiye that can process documents locally overnight. A team may need its summaries by the next morning, while a live service needs immediate replies. Users can set an arrival time and a deadline window in Türkiye’s local time.

Our simulation uses wholesale electricity prices. At a fixed rate per kWh, changing the start time alone does not lower the energy charge. We show cost and energy separately so users can interpret the results for their own contracts.

Students can explore the dashboard with the supplied data without a dedicated GPU, a smart plug or an EPİAŞ account. New measurements require compatible equipment and permission to change GPU settings.

The U.S. complaints serve as an example of a batch workload. They do not represent Turkish banking customers. Each institution would need to check its data access and processing rules before using customer records.

## 7. Individual Team Member Contributions (PÇ8)

### 7.1. Ata Soytürk

**Role:** Grid Data Engineer

#### Completed Tasks:

- Built the EPİAŞ data pipeline that produces the hourly electricity price and carbon intensity dataset.
- Analyzed price and carbon intensity behaviour in notebooks.
- Analyzed planned carbon intensity and measured its forecast accuracy.
- Helped improve the validation of the job profiler’s duration estimates.
- Helped set up the GitHub Actions test workflow and contribution guidelines.
- Reviewed pull requests and wrote or cleaned up some wiki pages.

#### Deliverables:

(src/data_pipeline) with tests, (hourly.parquet), EPIAS_eda and planned_ci_eda notebooks, Grid Data wiki page.

Contributed: (src/job_profiler), (.github/workflows), CONTRIBUTING.md, Literature Review, Methodology and Task Data wiki pages, pull request reviews.

### 7.2. Doğan Dağıstanlı

**Role:** Dashboard development, system integration and software quality assurance

#### Completed Tasks:

- Developed the Streamlit dashboard and connected it to the shared simulation engine. Users can compare six strategies using the same market data and job profiles as the command-line simulation.
- Added support for measured profiles from both laptops, charts showing variation between runs and comparisons of runtime and energy against each laptop’s unlocked setting.
- Integrated the token-based job profiler and the quick benchmark results for PC-1. Added checks for uploaded files, selection of the latest valid local result and warnings about the limits of each estimate.
- Simplified the input form and added comparisons with the immediate start option. Displayed the price and carbon information available when a job arrived alongside historical values.
- Added daily and summary CSV exports and a JSON record of the inputs and data versions. Linked the exports with a common run ID.
- Wrote unit tests, dashboard tests and tests that pass benchmark output to the panel. Extended GitHub Actions with Windows and Ubuntu testing, a shared test runner, coverage thresholds for each component, line and branch reports and Ruff checks.
- Reproduced a profiler validation error with incomplete runs and checked the fix. Reviewed how the benchmark handles missing data. Updated the README files and contributed to the Project Plan and Wiki.

#### Deliverables:

The Streamlit dashboard and its tests, integration with the simulation, profiler and benchmark, CSV and JSON exports, the shared test runner, CI reports, and documentation for the dashboard and test workflow.

### 7.3. Efe Nayın

**Role:** GPU energy measurement, scheduling simulation and job duration/energy benchmark.

#### Completed Tasks:

- Designed the measurement protocol and built the measurement setup on PC-1 (smart plug, NVML, GPU clock locking), with scripts for single runs, sweeps and their analysis.

- Ran the matrix multiplication, LLM benchmark and three LLM task sweeps on my laptop (PC-1, GIGABYTE AORUS 15 BKF) , and produced the job profile used by the scheduler.
- Prepared the classification, summarization and synthetic data tasks from the CFPB complaint database. Built the LLM task runner, with checks for output quality and for identical outputs across GPU settings.
- Developed the historical scheduling simulation and its six strategies.
- Developed the quick job benchmark. It estimates a new job's duration and energy at every GPU setting from a small sample of requests, and its accuracy is evaluated on measured runs.
- Reviewed pull requests and fixed the issues found in reviews.
- Wrote the Measurement Data, Task Data, Methodology and Dataset Description wiki pages and the first version of Research Objectives & Hypotheses.

#### Deliverables:

Measurement scripts, tests, protocol, raw data and results (test/shelly-plug-test, including job_profile.csv); scheduling simulation (src/simulation); job benchmark (src/job_benchmark); the wiki pages listed above.

### 7.4. Zeynep Erva Gedikli

**Role:** GPU energy measurement and job estimation on the second laptop, and job duration/energy estimation.
#### Completed Tasks:

- Set up the PC-2 measurement system, which records wall power, GPU data and battery state every second.
- Found and corrected three sources of error in idle power: battery charging, GPU sensor polling and system sleep.
- Tested whether an LLM can predict job duration and energy before the job runs. For the two matrix multiplication jobs we tested, a simple formula fitted to our measurements was more accurate.
- Measured prefill and decode separately. At 1200 MHz, prefill slowed by 18.5% and decode by 4.8%.
- Ran the three LLM tasks at four GPU settings with three repeats (36 measured runs) and compared the results with PC-1. Lowering the clock saved much less energy on PC-2.
- Revised the Research Objectives and Hypothesis page
- Simplified the Literature Review section and checked the references and the literature comparison table.

#### Deliverables:

- Measurement, analysis and estimation scripts, raw data and documentation in test/llm-estimation-test (PRs #9, #24, #26, #29)
- PC-2 job profile used by the dashboard
- PC-1 and PC-2 comparison table and plot

### 7.5. Mert Korkmaz

**Role:** Development and validation of the token-based duration and energy profiler, with contributions to technical documentation and integration review.

#### Completed Tasks:

- Developed the PC-1 profiler for classification, summarization, and synthetic text generation. It models input processing and output generation separately and estimates duration and energy at each tested GPU setting.

- Implemented output-length estimation, tested duration predictions on held-out documents, and assessed predicted energy against run-level measurements.

- Exported wall energy and energy above idle in separate columns. Added tests for model reproducibility and simulation compatibility and integrated them into GitHub Actions.

- Reviewed the benchmark’s use of profiler coefficients, identified an issue when prompt token counting fails, and verified the author’s fix with the benchmark and profiler tests.

- Wrote the Introduction & Motivation Wiki page and clarified the duration and energy validation wording in Research Objectives & Hypotheses.

#### Deliverables:

The profiler training and prediction code, trained model, validation report, example prediction CSV, and automated tests delivered in PR #28. I also contributed a review of PR #43 and updates to the Introduction & Motivation and Research Objectives & Hypotheses Wiki pages.

Planned for CENG 408. Contribute to integrating the profiler with the hybrid estimation workflow and validating its use on additional workloads and selected hardware runs.
