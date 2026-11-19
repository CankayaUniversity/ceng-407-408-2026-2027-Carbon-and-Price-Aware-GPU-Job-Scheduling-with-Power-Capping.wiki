# CO₂RE – Literature Review and Related Work
 
## Abstract
 
This chapter reviews eleven studies covering the decision chain behind CO₂RE: the electricity signal, its forecast, the scheduling decision, the energy behaviour of GPU and LLM workloads, and the instruments that measure that energy. Three studies derive, decompose and forecast hourly signals from Turkish EPİAŞ data \[1], \[2], \[18]. Three examine how forecasts and temporal flexibility turn into cost or carbon outcomes \[3]–\[5]. Three characterise and control GPU and LLM energy through power capping, token-based energy models and frequency selection \[6]–\[8]. Two assess the accuracy of smart-plug and NVIDIA on-board power measurements \[9], \[10].
 
The evidence shows that Turkish grid carbon intensity varies strongly by hour and season, that a correct hourly indicator must include unlicensed (mostly solar) generation, that forecast accuracy alone does not guarantee good schedules, that shifting savings depend on deadline slack, and that moderate GPU power or frequency reductions can lower GPU energy with limited slowdown. No reviewed study combines start-time selection, GPU power control, electricity price, carbon intensity and wall-level measurement for deadline-bound LLM batch jobs. In CO₂RE, we aim to examine this combination \[11]; whether it is effective is a question we plan to answer experimentally.
 
## 1\. Introduction
 
Many GPU jobs, such as batch LLM inference, rendering and model training, need not start immediately; they only need to finish before a deadline. Electricity is not equally expensive or clean at every hour, so the same job can cost or emit more depending on when it runs. A GPU can also run the same job at a lower power setting, which changes both duration and energy. In CO₂RE, we aim to use both levers for delay-tolerant GPU jobs, using Turkish day-ahead prices and generation data from EPİAŞ, while meeting each job's deadline \[11].
 
Deferrability already has a commercial price. OpenAI's Batch API and Anthropic's Message Batches API process asynchronous requests within at most 24 hours at 50% of standard prices \[12], \[13]. The energy at stake is also growing: the IEA projects global data-centre electricity consumption to rise from about 415 TWh in 2024 to about 945 TWh by 2030, with AI as the main driver \[14]. In Türkiye, the Yapay Zekâ Eylem Planı (2026–2030) targets at least 1 GW of AI and data-centre installed capacity by 2030 and calls for contracts with at least 60% low-carbon electricity \[15].
 
The chapter is organised around three research questions:
 
* **RQ1** – Signals and decisions: How do studies derive, forecast and use price and carbon-intensity signals to decide when deferrable workloads run, and how do deadlines and forecast errors affect the outcome?
* **RQ2** – GPU and LLM energy behaviour: How do power capping, frequency selection and workload characteristics such as input and output length affect energy, runtime and performance?
* **RQ3** – Evidence and measurement: How are reported benefits measured and evaluated, and how reliable are the instruments and baselines behind them?
Sections 3–6 follow the decision chain: Turkish electricity signals, forecasts and scheduling, GPU and LLM energy, and measurement validity. Section 7 compares evaluation practices, Section 8 synthesises the evidence and positions CO₂RE, and Section 9 concludes. Differences from CO₂RE are stated relative to these eleven studies, not to the whole field.
 
## 2\. Reviewed Studies
 
The eleven studies were selected to cover the main parts of the CO₂RE decision chain. This is a focused literature review rather than a systematic database search, so it does not claim exhaustive coverage of the field.
 
|Theme|Study|Venue and evidence type|Version analysed and notes|
|-|-|-|-|
|Turkish electricity signals|Bulanık Durmuş (2026) \[1]|Gazi Univ. J. Sci. Part C; journal|Published article|
|Turkish electricity signals|Karamollaoğlu (2025) \[2]|TEPES; journal|Published article|
|Turkish electricity signals|Ulutaş and Kurt (2026) \[18]|Electricity (MDPI); journal|Published article (full text)|
|Forecasts and scheduling|Grimes et al. (2014) \[3]|Sustainable Computing; journal|Repository manuscript|
|Forecasts and scheduling|Wiesner et al. (2021) \[4]|Middleware '21; conference|arXiv / repository manuscript|
|Forecasts and scheduling|Sukprasert et al. (2024) \[5]|EuroSys '24; conference, trace-driven upper-bound analysis|arXiv v2 (18 pages); EuroSys version cited|
|GPU and LLM energy|Zhao et al. (2023) \[6]|ACM SoCC '23; vision paper, mainly observational|arXiv v1; SoCC version not available|
|GPU and LLM energy|Wilkins et al. (2024) \[7]|HotCarbon '24; workshop|arXiv|
|GPU and LLM energy|Stojkovic et al. (2025) \[8]|IEEE HPCA '25; conference|arXiv v1 checked against HPCA; HPCA values used where they differ|
|Measurement validity|Santos et al. (2023) \[9]|e-Prime; journal|Published article|
|Measurement validity|Yang et al. (2024) \[10]|arXiv; preprint, peer review not established|arXiv v3|
 
The DynamoLLM \[8] values differ between versions, for example 52% instead of 53% energy savings and 57/42/15% instead of 51/40/23.4% at low/medium/high load; this chapter uses the HPCA values. Results from simulations, controlled experiments and retrospective calculations are labelled as such where used.
 
## 3\. Electricity Signals for the Turkish Grid
 
A carbon-aware scheduler needs an hourly carbon signal and, for deadlines beyond published data, a forecast of it. All three Turkish studies use the EPİAŞ Transparency Platform, the data source we plan to use in CO₂RE \[11].
 
### 3.1 Hourly Carbon Intensity from the Generation Mix
 
Bulanık Durmuş \[1] asks how far the national static emission factor of 0.442 tCO₂/MWh (equivalently 0.442 kgCO₂/kWh) deviates from an hourly dynamic factor, and how much CO₂ carbon-aware load shifting could avoid. The study uses hourly "Actual Production" data for January, May, August and October 2025 (2,976 hours; 13 sources). Each hour’s factor is the generation-weighted average of source coefficients taken from 2018–2022 literature values, which exclude life-cycle emissions \[1, §2]:
 
`EF_t = Σ_i (G_i,t × C_i) / Σ_i G_i,t`
 
Here, `G_i,t` is the generation of source `i` in hour `t`, and `C_i` is its emission coefficient.
 
|Month (2025)|Min EF (kgCO₂/kWh)|Mean EF (kgCO₂/kWh)|Max EF (kgCO₂/kWh)|
|-|-:|-:|-:|
|January|0.4147|0.5139|0.6273|
|May|0.2495|0.3947|0.5285|
|August|0.3875|0.4943|0.6355|
|October|0.4195|0.5505|0.6452|
 
Source: \[1], Table 2.
 
The dirtiest hours cluster around 02:00–09:00, when lignite and imported coal cover base load; the cleanest May hours fall between 09:00 and 16:00 because of solar and snow-melt hydropower \[1, §3]. A paired t-test over all hours gives a mean static–dynamic difference of 0.0471 kgCO₂/kWh (Cohen’s d = 0.63). Shifting 25% of a hypothetical 1 MWh load to the month's cleanest hour saves 48.13 kg in May, more than a 75% shift in January (20.48 kg) or October (16.88 kg), so grid conditions matter more than the flexible share \[1, Table 3].
 
These gains are an ex-post upper bound, not achievable savings. As the author notes, four months are not a full year, and average factors miss the marginal grid response. In addition, the shifts are unconstrained: the cleanest hour may be weeks away, and no deadlines, capacity limits or forecasts are modelled. The gains are also measured against the static factor rather than against a real alternative hour, and some coefficients differ from the Ministry of Energy’s official 2023 factors \[17]. Finally, the study does not state whether unlicensed generation is included \[18, §4.2]. EPİAŞ real-time generation data do not contain it \[18, §2.5]; if it is missing from \[1], the daytime factors there are likely overstated (Section 3.2).
 
### 3.2 Unlicensed Generation and the Official Emission Factor
 
Ulutaş and Kurt \[18] ask how far the official static grid factor used in Scope 2 reporting (0.442 kgCO₂e/kWh at the generation point, 2022 inventory year) deviates from an hourly dynamic factor, and whether the official value can be reconstructed from public data. They combine EPİAŞ real-time generation with the separately published unlicensed generation series for 2022–2024 (26,304 hours) and reconcile annual totals with TEİAŞ statistics \[18, §§2.1–2.2]. Each hourly factor is total emissions divided by licensed plus unlicensed generation, using the Ministry's source-based factors; the denominator is built from the source columns rather than the platform's total field, which differs by up to 23 MWh per hour, and net international exchange is excluded \[18, §2.1.4, Eq. 2].
 
Unlicensed generation, about 97% solar, is absent from the real-time series. The series used consists of settlement-basis grid injections, so it excludes self-consumption and is a conservative lower bound \[18, §2.5]. The authors argue that including it is necessary rather than optional, because the official factor's denominator (TEİAŞ statistics) already contains it: in 2022, licensed solar in EPİAŞ was 2,774 GWh against 16,888 GWh in TEİAŞ \[18, §2.5].
 
|2024 working hours (weekdays 08:00–18:00)|Unlicensed included|Unlicensed excluded|
|-|-:|-:|
|Deviation from the 2022 static factor|−13.73%|−1.76%|
|Method and scope component (R1)|−2.21%|+1.83%|
 
Source: \[18], Sections 3.2–3.3, Tables 6–7.
 
The 2024 working-hour factor (0.3813 kgCO₂e/kWh) lies 13.7% below the static factor. A Shapley decomposition attributes about −6.9% to temporal resolution, −5.3% to grid change during the two-year publication lag of the official factor, and −2.2% to method and scope; about 80% of the grid-change component stems from the growth of unlicensed solar \[18, §§3.3, 4.1]. With unlicensed generation excluded, midday hours rise above the static factor; with it included, the profile shows a midday trough and no working hour exceeds it \[18, §3.7]. A backtest shows that the official factor cannot be reproduced reliably, because source coefficients are revised with each new vintage \[18, §3.8].
 
The study answers an accounting question, not a scheduling one: it uses one illustrative facility with a flat load, evaluates no forecast or decision, and uses average rather than marginal factors. Geothermal is set to zero for consistency with the Ministry, which lowers absolute levels. For CO₂RE, it gives a validated recipe for the carbon indicator and shows that leaving out unlicensed generation would mislabel the cleanest daytime hours as dirty.
 
### 3.3 Forecastability of Turkish Generation Series
 
Karamollaoğlu \[2] forecasts Turkey's hourly total generation from 17 EPİAŞ source series (December 2019 to March 2025; 46,032 records). Inputs are cleaned, Min–Max scaled and compressed with PCA; a three-layer LSTM with multi-head self-attention is tuned with Optuna and validated with five-fold expanding-window cross-validation, and the 24-hour forecast is produced recursively \[2, §3]. The 1-hour forecast reaches an MAE of 589.50 MWh (1.67% of mean generation, R² = 0.980), while the 1-day forecast degrades to 1,328.24 MWh (3.75%, R² = 0.878) \[2, Tables III–IV]. The hybrid improves MAE by only about 2% over LSTM alone, and hydropower is the hardest source to forecast because reservoir releases follow operational decisions \[2, Tables V–VI]. No weather, price or demand inputs are used, no naive baseline is reported, and the forecast is not compared with EPİAŞ's published day-ahead generation plans.
 
### 3.4 Implications
 
Studies \[1] and \[18] support an hourly, mix-based average carbon indicator for Türkiye and document the variation that time shifting needs. Study \[18] adds that the indicator must include unlicensed generation; otherwise the midday hours that solar makes cleanest appear among the dirtiest. Because this series is settlement-based and published separately, it may not be available at decision time and may itself need to be estimated. Study \[2] shows that EPİAŞ series are forecastable in the short term but lose accuracy as the horizon grows. None of the three studies forecasts carbon intensity or prices, and none evaluates a scheduling decision based on its outputs. For CO₂RE, this leads us to include unlicensed generation and build the denominator from source columns as in \[18], to plan forecasting only where published data do not cover a deadline or are not yet available, to keep per-source shares rather than PCA components so that emission factors can be applied, and to benchmark learned models against naive baselines \[11].
 
## 4\. From Forecasts to Scheduling Decisions
 
Forecast accuracy and scheduling quality are different things, and the benefit of shifting work in time depends on deadlines, interruptibility and grid conditions.
 
### 4.1 Decision-Focused Evaluation of Price Forecasts
 
Grimes et al. \[3] studied whether a more accurate electricity price forecast always leads to a cheaper schedule. They used half-hourly electricity prices from the Irish Single Electricity Market and tested the forecasts in two cases: feedmill production and home energy management. First, they prepared schedules using different price forecasts. Then, they calculated the cost of each schedule using the actual electricity prices. This allowed them to examine not only prediction accuracy, but also the effect of those predictions on the final scheduling decision.
 
The forecasts were evaluated using MSE, MAE, over- and under-estimation errors, and Spearman correlation to compare the ranking of electricity prices \[3, §§4–6]. The following table presents the feedmill-single results for 88 test days.
 
|Forecast (feedmill-single, 88 test days)|Average realised cost|Excess over actual-price schedule|
|-|-:|-:|
|FM1|€520.99|2.97%|
|SEMO market forecast|€521.95|3.10%|
|FM2 (lowest MSE of the three)|€522.66|3.28%|
|Actual-price schedule (oracle)|€505.90|Reference|
 
Source: \[3], Section 6.1, Table 5.
 
One important result is that FM2 had the lowest MSE among these forecasts, but it produced the highest scheduling cost. This means that a forecast may be close to the real prices while still selecting the wrong hours for a job. For CO₂RE, this is an important point. We should not evaluate our forecasts only with error metrics; we should also check the cost of the schedules produced from them. However, the study was based on the Irish electricity market and did not include GPU workloads, carbon intensity or power limits \[3].
 
### 4.2 Carbon-Aware Temporal Workload Shifting
 
Wiesner et al. \[4] examined how moving workloads to hours with lower carbon intensity can reduce their calculated emissions. The authors used electricity data from 2020 for Germany, Great Britain, France and California. They carried out their experiments using the LEAF simulator. To study the effect of inaccurate forecasts, they also added synthetic Gaussian noise corresponding to 5% of the annual mean carbon intensity \[4, §§2–5].
 
The first experiment considered 366 daily jobs, each lasting 30 minutes. The jobs could not be interrupted, and the original schedule started them at 01:00. When the start time could move by up to eight hours in either direction, the reported savings were 4.1% for France, 7.4% for Great Britain, 11.2% for Germany and 33.7% for California \[4, §5.1.2, Fig. 8]. The second experiment represented an ML campaign with 3,387 jobs lasting between four hours and four days \[4, §5.2].
 
|Deadline policy|Non-interrupting|Interrupting|
|-|-:|-:|
|Next Workday|2.5–6.3%|5.7–8.5%|
|Semi-Weekly|6.1–14.4%|13.3–18.9%|
 
Carbon savings compared with immediate execution. Ranges cover the four regions under the 5% synthetic forecast-error setting. Source: \[4], Section 5.2.2, Fig. 10.
 
The results show that jobs with more flexible deadlines generally provide more opportunities for carbon reduction. Interruptible jobs can also benefit from pausing and resuming, but this depends on the accuracy of the carbon forecast. For example, prediction errors may cause a scheduler to select hours that only appear to have low carbon intensity \[4, Fig. 13]. The study uses simulated workloads and synthetic prediction errors rather than measurements from our hardware. It also does not model a complete system-capacity constraint. For CO₂RE, the main lesson is to test different deadlines and forecast errors instead of assuming that time shifting will always save the same amount of carbon \[4, §5.3].
 
### 4.3 Practical Limits of Temporal and Spatial Shifting
 
Sukprasert et al. \[5] ask how much carbon reduction shifting cloud work in time and space could achieve in theory, and how much remains under realistic constraints. Using hourly average carbon intensity from the Electricity Maps API for 123 regions over 2020–2022, they compute the cleanest feasible schedule for every hourly arrival in a year: the minimum-sum contiguous window of k hours within the slack for non-interruptible jobs, or the k cleanest hours for interruptible ones. The baseline runs each job at arrival in its own region, and reductions are normalised to a global mean of 368.39 gCO₂eq/kWh \[5, §§3.1–3.2]. Much of the analysis assumes perfect knowledge of future intensity and job length and zero migration or pause overhead, so the results are deliberate upper bounds.
 
|Temporal scenario (non-interruptible jobs)|Reduction relative to global mean|Source|
|-|-|-|
|1-hour jobs, one-year slack|≈154 gCO₂eq per unit job length (41.8%)|§5.2.1, Fig. 7|
|168-hour jobs, one-year slack|≈70 gCO₂eq (19%)|§5.2.1, Fig. 7|
|1-hour to 168-hour jobs, 24-hour slack|≈57 down to ≈3 gCO₂eq|§5.2.1, Fig. 7|
|Azure / Google job-length mix, one-year slack|27% / 30%|§5.2.5, Fig. 10|
|Slack from 24 hours to one year|8.4–34%|§5.2.6, Fig. 10(d)|
 
Over 70% of regions show low daily variability, which limits within-day shifting, although 35 of 40 hyperscale regions show a clear 24-hour period \[5, §§4.1–4.3]. Slack benefits are sublinear: a 365-times longer window raises the reduction only about 3.1-fold. Long jobs dominate energy use (in the Google trace, about 1% of jobs running over a week account for 90% of resource use), so short jobs' high flexibility yields modest fleet-wide gains \[5, §§5.2.5–5.2.6]. A synthetic 50% forecast error adds about 10–12% emissions relative to perfect foresight, and a cleaner grid narrows the advantage of carbon-aware scheduling \[5, §§6.2–6.3]. Spatial shifting falls from an ideal ≈96% reduction to about 52% with 50% spare capacity and 31% with a 50 ms latency limit, and one migration captures nearly all the benefit of unlimited region-hopping \[5, §5.1].
 
The study uses average rather than marginal intensity and optimises carbon only; it does not model electricity price, per-job energy or GPU hardware. Its spatial results do not transfer to a single local machine, but its temporal analysis is the closest conceptual match to CO₂RE.
 
### 4.4 Synthesis
 
These three studies show why scheduling decisions need to be evaluated separately from forecast accuracy. Grimes et al. \[3] show that a forecast with a lower error can still produce a more expensive schedule. Wiesner et al. \[4] and Sukprasert et al. \[5] show that the possible carbon savings depend on how long a job can wait, whether it can be interrupted, and the conditions of the electricity grid. More flexible deadlines generally help, but the benefits do not increase at the same rate as the available waiting time \[5].
 
Another important issue is that the results may change when the forecasts are inaccurate or when practical constraints are included \[4], \[5]. All three studies consider either electricity price or carbon intensity, not both together. They also do not choose the GPU power limit as part of the scheduling decision. CO₂RE plans to examine these factors together while respecting job deadlines.
 
## 5\. Energy Behaviour of GPU and LLM Workloads
 
Moderate GPU power or frequency limits can lower GPU energy with modest slowdown, LLM energy depends strongly on input and output length, and the best setting depends on the workload and its performance slack.
 
### 5.1 GPU Power Capping and the Energy–Performance Trade-off
 
Zhao et al. \[6] studied the benefits of limiting GPU power on a large supercomputer. What makes this study valuable is its scale. Rather than relying on a handful of laboratory runs, the researchers logged 123,204 GPU jobs submitted by users. A portion of these jobs ran with the card’s power limited to 60 percent, while the rest ran without any restrictions.
 
However, it is not possible to draw direct conclusions from this data, because which jobs would be subject to the limit was not determined randomly. In such a situation, comparing the two groups would be misleading; it is impossible to know how much of the difference stems from the power limit and how much from the differences in the jobs themselves. To address this issue, the authors of the article used a method that pairs and compares similar jobs. The result is that the effect calculated without adjustment is reduced by approximately half after matching (−10.10 W to −4.6 W) \[6, Tables III–VI]. In contrast, the effect was found to remain large in jobs that make heavy use of the card.
 
This finding tells us two things. First, uncontrolled comparisons can overstate the effect of power limiting. Second, the jobs that benefit most from power limiting are those that are already using the GPU at full capacity.
 
In the second part of the article, the authors conducted their own controlled experiments. Here, they also defined what a “good power limit” means: a limit that reduces energy by at least 10 percent without reducing performance by more than 10 percent \[6]. Although this rule is simple, it is useful because it emphasizes that it is not enough to simply say “energy has been reduced”; the cost of that reduction must also be taken into account.
 
|Cap (LLaMA 65B, 4×A100)|Speed vs uncapped|GPU energy vs uncapped|
|-|-:|-:|
|175 W|0.926–0.948|0.761–0.782|
|150 W|0.782–0.847|0.653–0.672|
 
The section of the experiments related to language model inference is the one most relevant to our project. At a moderate power limit, the model’s speed decreased by only a few points (5–8%), while energy consumption fell by approximately one-fourth (22–24%) \[6, Table VII]. When the limit is lowered further, energy consumption decreases somewhat more, but this time the loss in speed increases largely. The same trend was observed in model training experiments; a 200 W cap reduced energy by at least 10% with under 5% slowdown, while a 100 W cap saved 40–60% of the energy but slowed training by 30–40% \[6]. Therefore, it is not possible to say that the more we reduce the power limit, the better the results will be; beyond a certain point, the trade-off between energy and performance breaks down.
 
From our perspective, this study has three limitations. The measurements in the production data are based solely on the card’s own counter, and the article does not specify which device was used to measure energy in the controlled experiments. In the language model experiment, details that could affect the results—such as input length and batch size—were not disclosed. Finally, the authors’ own warning matters: if users submit more jobs to compensate for the slowdown, the expected system-wide savings may disappear.
 
### 5.2 Workload-Dependent Energy Models for LLM Inference
 
Wilkins et al. \[7] ask whether input and output token counts can explain and predict LLM inference energy and runtime. Seven open models (Falcon, Llama-2, Mistral and Mixtral variants) are profiled on a computing node equipped with eight A100 40 GB GPUs, using 1–4 GPUs per model depending on memory requirements, with inputs of 8–2,048 tokens, outputs of 8–4,096 tokens and batch size 32. GPU energy is read through NVML (PyJoules) and CPU energy from per-core power (AMD μProf); runs are randomised and repeated up to 25 times \[7, §§3, 5].
 
A two-factor ANOVA finds that input length, output length and their interaction all affect energy and runtime, with output length dominant (F = 126.63 for energy against 15.86 for input) \[7, Table 2]. Per-model OLS models `e(x, y) = a·x + b·y + c·x·y`, with no intercept, fit energy with R² = 0.964–0.980 and runtime with R² = 0.962–0.992 \[7, Table 3]. Sparse Mixtral 8×7B compares favourably with dense large models, so parameter count is not a complete energy proxy. In a case study, an integer program (PuLP) routes 500 Alpaca requests among Llama-2 7B, 13B and 70B; energy and runtime fall as the energy weight rises, at some cost in accuracy \[7, §6.3, Fig. 3]. The study assumes output lengths are known in advance, disables the KV cache, uses model-level leaderboard accuracy and measures components rather than wall power; electricity price, carbon and online scheduling are left as future work \[7, §7].
 
### 5.3 Energy-Aware Configuration of LLM Inference under Latency Targets
 
Stojkovic et al. \[8] designed a system called DynamoLLM aimed at reducing energy consumption in a cloud cluster that performs large language model inference. The constraint here is that the latency guarantees provided to the user must not be violated. The study starts from the fact that inference consists of two stages: the stage where the input is read is computation-intensive and sensitive to GPU frequency, while the stage where the output is generated is memory-intensive and is not significantly affected by a reduction in frequency. Therefore, the setting under which a request will operate efficiently depends on the request’s own structure.
 
The authors validated this through measurements and demonstrated that the setting that consumes the least energy varies depending on the request length, system load, and the model used. From our perspective, the most important finding is this: the setting that draws the least power is not necessarily the one that consumes the least energy. This is because when power is reduced, the processing time increases, and total energy consumption rises again.
 
The system uses three settings simultaneously: the number of servers, how many GPUs the model will be split across, and the GPU frequency. Requests are divided into nine classes based on their length, and each class is processed in its own server pool. The optimal combination of settings is selected using mixed-integer linear programming; however, since the solution takes several hundred milliseconds to compute, decisions are divided into three distinct time scales. The logic here is that settings that are costly to change are updated infrequently, while those that are inexpensive to change are updated frequently; therefore, frequency is the setting that is adjusted most often.
 
|Setting changed|Energy saving|
|-|-:|
|Instance count only|2%|
|Parallelism only|6%|
|GPU frequency only|19%|
|All three together|35%|
 
*Table 5.2. Energy savings of DynamoLLM relative to a single static pool, 1-hour cluster run. Source: \[8].*
 
Three of the results are directly relevant to our project. Frequency is the single setting that yields the largest energy savings; since the number of servers and parallelism are not factors in a single-GPU system, this finding is applicable to our work. As the load increases, the energy savings decrease because the margin for meeting the latency target narrows, and it becomes impossible to operate at a low frequency. Finally, the reduction in carbon emissions stems solely from reduced energy consumption; requests are not shifted to hours when carbon emissions are lower. This is precisely where our project diverges from this study.
 
On the cost side, the study considers GPU rental expenses much larger than electricity costs. In CO₂RE, the test hardware is already available, so our cost evaluation focuses on electricity. This does not mean that electricity is the only possible operating cost. Regarding the study’s limitations, the published version reports only the energy consumed by the GPUs; the number of repetitions and confidence intervals are not provided in the experiments, and the hardware scale remains much larger than ours.
 
### 5.4 Synthesis
 
When we read these three studies together, a common conclusion emerges: reducing the GPU’s power or clock speed to a reasonable level yields significant energy savings without significantly slowing down the processing of large language models. Zhao et al. \[6] show that the slowdown remains minimal at a moderate power limit. DynamoLLM \[8], on the other hand, succeeds in keeping latency within specified targets while lowering the clock frequency.
 
However, the extent of the savings depends on the type of task. Wilkins et al. \[7] find that output length has the greatest impact on energy consumption. DynamoLLM \[8], by separating inference into prefill and decode stages, explains why decode-heavy tasks tolerate lower frequencies better. The optimal setting also varies depending on how much latency the task can tolerate. DynamoLLM defines this with a latency target, while Zhao et al. define it with a performance threshold.
 
These studies also share common shortcomings. All three measure energy consumption at the GPU or component level, rather than at the wall. None of them treat when a task runs as a decision, nor do they incorporate pricing or carbon data. Finally, while Zhao et al. found that energy savings are not strongly dependent on output length, Wilkins et al. found a strong correlation. Since the two studies measure different things, rather than resolving this contradiction through discussion, we need to test it in our own experiments: one measures the ratio relative to the power limit, while the other measures total energy.
 
## 6\. Measuring Energy: Validity of Instruments
 
In CO₂RE, we plan to report wall energy from a smart plug and to compare it with nvidia-smi telemetry \[11]. Neither instrument can be trusted without validation: smart plugs can be badly wrong for variable loads, and nvidia-smi samples only part of the runtime on some GPUs and carries a per-card proportional error.
 
### 6.1 Smart-Plug Wall Measurement Accuracy
 
Santos et al. \[9] note that studies using consumer smart plugs accept their readings without validation. They test five plugs (Belkin WEMO, TP-Link KP115, Etekcity, Emporia, Sonoff; 120 V, 60 Hz) against a Keysight power analyser with 0.1% accuracy. Resistive loads of about 600 W and 60 W are switched by a solid-state relay at 0–2 Hz for 15 minutes per test, and the plugs are polled at 1 Hz \[9, §2].
 
Energy error is small for every plug under steady load but grows as the load switches between about 0.01 and 1 Hz, because the plugs cannot follow the changes. The maximum energy error over the sweep was below 1.7% for the WEMO, but 54% for TP-Link, 71% for Etekcity, 94% for Sonoff and 101% for Emporia \[9, §3.1]. Reporting delays were 3–6 s, reaching about 20 s for some off-transitions; Emporia showed an off-state offset of about 57 W, and internal consumption at 600 W (6.5–8.7 W) exceeded datasheet claims \[9, Tables 3–5]. Errors are biased and depend on load variability, so they do not average out; the authors recommend validating each plug against a reference before research use \[9, §4]. Only resistive square-wave loads, one unit per model and US 120 V devices were tested; no computer load and no Shelly device were measured.
 
### 6.2 Accuracy of NVIDIA On-Board Power Telemetry
 
Yang et al. \[10] reverse-engineer how NVIDIA GPUs measure power and how nvidia-smi reports it, testing more than 70 GPUs across more than 25 models against an external shunt-based meter sampled at 5 kHz with a calibrated CUDA square-wave load \[10, §§2–3]. Since Kepler, cards measure board power with shunt resistors, but the reported value is a boxcar average over a window that may cover only part of each update period.
 
|GPU generation|Update period|Averaging window|Share of runtime sampled|
|-|-|-|-|
|Volta / Pascal|20 ms|10 ms|≈50%|
|Turing|100 ms|100 ms|100%|
|A100|100 ms|25 ms|25%|
|H100 (`power.draw.instant`)|100 ms|25 ms|25%|
|Other Ampere and Ada, e.g. RTX 30/40 (the class we plan to use)|100 ms|1 s for `power.draw` (default on recent drivers); 100 ms for `power.draw.instant`|100% with instant (RTX 3090)|
 
Source: \[10], Sections 2.4, 4.1–4.4, 5.1, Fig. 14. The Ampere/Ada behaviour changed between driver versions, so the driver and query field must be logged.
 
On a single GPU the reading is almost perfectly linear in true power (R² = 0.9999 on an RTX 3090), but the gradient differs from one, giving a proportional error of about ±5% on most cards rather than the documented ±5 W \[10, §4.2]. Relative comparisons on one card are reliable; absolute comparisons across cards are not. Running a workload once gave an average energy error of 39.27% over nine benchmarks; repetition, randomised delays, discarding the rise time and phase shifting reduced it to 4.89% \[10, §5.3, Fig. 18]. The residual matches the card's steady-state gradient and needs external calibration to remove. The study is a preprint and does not test the mid-range cards named in our proposal, power limits or multi-minute workloads.
 
### 6.3 Measurement Boundaries
 
None of the studies we reviewed measure the energy consumption of computational tasks at the wall outlet. The GPU studies \[6]–\[8] measure the GPU. Wilkins et al. \[7] also include CPU cores in their measurements. However, the consumption of system memory and fans, and power-supply losses, are not accounted for in any of the measurements. Therefore, we do not expect the GPU energy savings reported in the papers to be reflected at the same rate at the wall outlet. For this reason, before interpreting our power-limit and scheduling results, we will compare our two measurement tools—the smart plug and `nvidia-smi`—and document what each one measures.
 
|Study|What is measured|Instrument|
|-|-|-|
|Zhao et al. \[6]|GPU only|`nvidia-smi`, 100 ms (production job data). Not stated for controlled experiments|
|Wilkins et al. \[7]|GPU + CPU cores|NVML (PyJoules), AMD μProf|
|Stojkovic et al. \[8]|GPU only (stated in HPCA version)|Not specified|
|\[1]–\[5], \[18]|No physical measurement|Calculation, forecasting or simulation|
 
*Table 6.1. Energy measurement boundaries of the reviewed studies.*
 
## 7\. Evaluation Practices
 
The most convincing evaluations combine a realistic baseline, a retrospective best-case reference and repeated, randomised measurements; several studies lack one or more of these. Each study's baseline is listed in the Section 8 matrix.
 
### 7.1 Baselines and Decision Outcomes
 
The studies use different methods to determine whether their results are useful. Grimes et al. \[3] calculate the cost of schedules using actual electricity prices, even when the schedules were created from forecasts. They also compare these results with a schedule based on the actual prices from the beginning. This shows how much extra cost can come from prediction errors. Stojkovic et al. \[8] use another useful method: they enable one system setting at a time and compare the result with the same baseline. In contrast, study \[2] does not include a simple naive baseline, while the savings in \[1] are calculated retrospectively and represent an upper bound. Ulutaş and Kurt \[18] run a backtest that uses only inputs knowable before the target value was published, which is the same no-look-ahead rule we plan to apply in our historical simulation.
 
A low forecast error does not necessarily mean a better scheduling decision. MAE and RMSE describe how close predicted values are to actual values. However, the realised cost of a schedule \[3] and its estimated carbon outcome \[4] show the effect of using the forecast. In Grimes et al. \[3], the forecast with the lowest MSE produced the highest cost among the compared forecast-based schedules. Wiesner et al. \[4] and Sukprasert et al. \[5] also show that forecast uncertainty can affect scheduling results, especially when the job can be interrupted or delayed.
 
For CO₂RE, we should evaluate both parts: the prediction error and the result of the scheduling decision. We should also compare our method against a common baseline and report energy together with execution time or other performance measures. The GPU-related studies use speed \[6], runtime and accuracy \[7], or latency \[8] for this purpose.
 
### 7.2 Statistical Treatment and Repeatability
 
The studies also differ in terms of statistics and repeatability. Zhao et al. \[6] use statistical tests and matching on production data, but do not provide the number of repetitions or confidence intervals in their controlled experiments. Wilkins et al. \[7] randomly select the order of the experiments, repeat the measurements until the results stabilize, and statistically test the effects. Yang et al. \[10] clearly demonstrate why repetition is important: a single measurement can lead to large errors. To address this, they propose rules such as a minimum load duration, a minimum number of repetitions, and discarding the initial rise time. In other studies, however, repetition is either limited or nonexistent. Therefore, in CO₂RE, we will perform measurements at each power limit in a random order and repeat them multiple times; for GPU-side measurements, we will follow the method described in \[10]; and we will report the results as a distribution rather than a single best value.
 
## 8\. Comparative Synthesis and Research Gap
 
Each study covers one or two links of the CO₂RE decision chain; none covers the whole chain. The last row shows what we aim to cover in CO₂RE, for reference only.
 
|Study|Signal used|Decision variable|Workload|GPU control|Measurement|Evidence and baseline|Turkish data|
|-|-|-|-|-|-|-|-|
|Bulanık Durmuş \[1]|Carbon (hourly, retrospective)|None (formula-based shift)|Hypothetical 1 MWh load|No|None|Historical analysis; static factor vs cleanest hour (ex-post)|Yes|
|Karamollaoğlu \[2]|None (forecast only)|None|None|No|None|Forecasting; own components only, no naive baseline|Yes|
|Ulutaş and Kurt \[18]|Carbon (hourly, retrospective; unlicensed included)|None (Scope 2 accounting)|Illustrative textile facility, flat load|No|None|Historical analysis; static factor, Shapley decomposition, backtest|Yes|
|Grimes et al. \[3]|Price forecast|Task timing|Feedmill, household energy|No|None|Scheduling evaluation; competing forecasts vs actual-price schedule|No|
|Wiesner et al. \[4]|Carbon (noisy forecast)|Timing, interruption|Nightly jobs, ML campaign|No|None|Simulation; fixed start or immediate execution|No|
|Sukprasert et al. \[5]|Carbon|Timing and location|Cloud workloads|No|None|Trace-driven upper bounds; run at arrival in own region|No|
|Zhao et al. \[6]|None|Power cap levels (compared, not optimised)|HPC jobs, training, LLM inference|Power cap|GPU (`nvidia-smi`, production data)|Observational + experiments; uncapped jobs, matched comparison|No|
|Wilkins et al. \[7]|None|Request-to-model assignment|LLM inference|No|GPU + CPU|Experiments; single-model, round-robin, random routing|No|
|Stojkovic et al. \[8]|Load and request-length prediction|Servers, parallelism, frequency|Interactive LLM inference|Frequency|GPU|Cluster runs + simulation; static pool, single-knob variants|No|
|Santos et al. \[9]|–|–|Resistive test loads|–|Wall (plug vs analyser)|Laboratory; reference meter|No|
|Yang et al. \[10]|–|–|GPU benchmarks|–|GPU board vs external meter|Laboratory; reference meter|No|
|**CO₂RE (planned) \[11]**|**Price and carbon, forecast-based**|**Start time and power limit**|**Local LLM batch jobs**|**Power limit**|**Wall + GPU telemetry**|**Physical tests + historical replay**|**Yes**|
 
### 8.1 Gaps Relative to the Reviewed Studies
 
1. Time and hardware setting are never chosen together. Studies \[3]–\[5] decide when a job runs, \[6]–\[8] how it runs. Both draw on the same deadline slack: a lower power setting lengthens a job and leaves less room to wait for cheaper or cleaner hours.
2. Price and carbon are not combined. \[3] optimises price only, \[4] and \[5] carbon only, and \[8] uses both only for accounting. \[1] and \[18] show that Turkish carbon intensity varies strongly by hour, but no study tests whether cheap and clean hours coincide. Bulanık Durmuş \[1] also cites a study of 20 European countries showing that price-based load shifting does not always reduce carbon emissions \[16]. This suggests that price and carbon should be evaluated together rather than assumed to align.
3. Turkish signals are not used for decisions. \[1], \[2] and \[18] derive, decompose and forecast signals but evaluate no forward-looking decision.
4. No wall-level evidence for computing workloads. \[6]–\[8] report GPU or component energy, while \[9] and \[10] show that smart plugs and nvidia-smi both need validation, and \[9] tested no computer load.
5. Deadline-bound LLM batch work is not studied. The LLM studies concern interactive serving with sub-second targets \[8] or offline routing with known output lengths \[7].
### 8.2 Evidence Limitations and Project Positioning
 
The shifting gains in \[1] are retrospective upper bounds, the savings in \[4] come from simulation with synthetic errors, \[6] is mostly observational, \[7] is a workshop paper, \[10] a preprint, and \[5] assumes perfect foresight in much of its analysis. Most results come from V100, A100 and H100 systems, far larger than one desktop GPU, so we do not expect to reproduce their magnitudes in CO₂RE.
 
Against this evidence, in CO₂RE we aim to schedule deadline-bound LLM batch jobs by choosing start time and GPU power limit, using EPİAŞ price and a mix-based carbon indicator, and to verify energy at the wall alongside GPU telemetry \[11]. In our evaluation, we plan to follow the practices identified above: realised outcomes on held-out data \[3], deadline-slack sensitivity \[4], single-lever variants against a common baseline \[8], and validated measurement \[9], \[10]. We see these as distinctions relative to the eleven reviewed studies only; they do not establish novelty against the wider literature.
 
## 9\. Conclusion
 
For RQ1, Turkish carbon intensity varies enough by hour and season to make time shifting meaningful \[1], \[18], a correct hourly indicator must include unlicensed generation \[18], Turkish generation series are forecastable in the short term but degrade with horizon \[2], forecasts must be judged by the schedules they produce \[3], and shifting savings grow with deadline slack and depend on grid and forecast quality \[4], \[5]. For RQ2, moderate GPU power caps and frequency reductions can save a substantial share of GPU energy with modest slowdown \[6], \[8], energy depends strongly on input and output length \[7], and the lowest-power setting is not always the lowest-energy one \[8]. For RQ3, the evidence is weaker than the headline numbers suggest: computing studies report GPU or component energy only, and both smart plugs \[9] and nvidia-smi \[10] need careful validation.
 
Within this set of studies, none jointly chooses start time and GPU power setting for deadline-bound LLM batch jobs using both price and carbon, and none verifies the result at the wall. In CO₂RE, we aim to examine this combination with EPİAŞ data \[11]; whether it delivers savings at the wall is what we plan to test experimentally.
 
## References
 
\[1] G. N. Bulanık Durmuş, "Carbon-aware load shifting using real electricity consumption data: The impact of static and dynamic emission factors on operational savings," Gazi Univ. J. Sci. Part C: Design and Technology, vol. 14, no. 2, pp. 1156–1169, 2026, doi: 10.29109/gujsc.1920917.
 
\[2] H. Karamollaoğlu, "Hybrid deep learning framework for short-term electricity generation forecasting in Türkiye using multi-source data," Turkish J. Electrical Power and Energy Systems, vol. 5, no. 3, pp. 152–160, 2025, doi: 10.5152/tepes.2025.25029.
 
\[3] D. Grimes, G. Ifrim, B. O'Sullivan, and H. Simonis, "Analyzing the impact of electricity price forecasting on energy cost-aware scheduling," Sustainable Computing: Informatics and Systems, vol. 4, no. 4, pp. 276–291, 2014, doi: 10.1016/j.suscom.2014.08.009.
 
\[4] P. Wiesner, I. Behnke, D. Scheinert, K. Gontarska, and L. Thamsen, "Let's wait awhile: How temporal workload shifting can reduce carbon emissions in the cloud," in Proc. 22nd Int. Middleware Conf. (Middleware '21), 2021, pp. 260–272, doi: 10.1145/3464298.3493399.
 
\[5] T. Sukprasert, A. Souza, N. Bashir, D. Irwin, and P. Shenoy, "On the limitations of carbon-aware temporal and spatial workload shifting in the cloud," in Proc. 19th European Conf. Computer Systems (EuroSys '24), 2024, doi: 10.1145/3627703.3650079.
 
\[6] D. Zhao, S. Samsi, J. McDonald, B. Li, D. Bestor, M. Jones, D. Tiwari, and V. Gadepally, "Sustainable supercomputing for AI: GPU power capping at HPC scale," in Proc. ACM Symp. Cloud Computing (SoCC '23), 2023, doi: 10.1145/3620678.3624793.
 
\[7] G. Wilkins, S. Keshav, and R. Mortier, "Offline energy-optimal LLM serving: Workload-based energy models for LLM inference on heterogeneous systems," presented at the 3rd ACM Workshop on Sustainable Computer Systems (HotCarbon '24), 2024, arXiv:2407.04014.
 
\[8] J. Stojkovic, C. Zhang, Í. Goiri, J. Torrellas, and E. Choukse, "DynamoLLM: Designing LLM inference clusters for performance and energy efficiency," in Proc. IEEE Int. Symp. High Performance Computer Architecture (HPCA), 2025, doi: 10.1109/HPCA61900.2025.00102.
 
\[9] A. Santos, G. P. Duggan, J. Davis, and D. Zimmerle, "A cautionary note on using smart plugs for research data acquisition," e-Prime – Advances in Electrical Engineering, Electronics and Energy, vol. 4, Art. no. 100137, 2023, doi: 10.1016/j.prime.2023.100137.
 
\[10] Z. Yang, K. Adámek, and W. Armour, "Part-time power measurements: nvidia-smi's lack of attention," arXiv:2312.02741v3, 2024 (preprint).
 
\[11] Çankaya University CENG 407–408, "CO₂RE – Carbon- and Price-Aware GPU Job Scheduling with Power Capping," Project Proposal Form, 2026 (internal document).
 
\[12] OpenAI, "Batch API," OpenAI API documentation. Available: https://developers.openai.com/api/docs/guides/batch (accessed 14 Nov. 2026).
 
\[13] Anthropic, "Batch processing," Claude Platform documentation. Available: https://platform.claude.com/docs/en/build-with-claude/batch-processing (accessed 14 Nov. 2026).
 
\[14] International Energy Agency, Energy and AI, IEA, Paris, 2025. Available: https://www.iea.org/reports/energy-and-ai.
 
\[15] T.C. Sanayi ve Teknoloji Bakanlığı, Millî Teknoloji ve Yapay Zekâ Genel Müdürlüğü, Türkiye Yapay Zekâ Eylem Planı (2026–2030), 2026.
 
\[16] M. Fleschutz, M. Bohlayer, M. Braun, G. Henze, and M. D. Murphy, "The effect of price-based demand response on carbon emissions in European electricity markets: The importance of adequate carbon prices," Applied Energy, vol. 295, Art. no. 117040, 2021, doi: 10.1016/j.apenergy.2021.117040 (as cited in \[1]).
 
\[17] T.C. Enerji ve Tabii Kaynaklar Bakanlığı, “Türkiye Elektrik Üretimi ve Elektrik Tüketim Noktası Emisyon Faktörleri (2023),” 2025.
 
\[18] T. Ulutaş and Ü. Kurt, "Decomposing Türkiye's official grid emission factor: Hourly resolution, publication lag, and limits of reconstruction," Electricity, vol. 7, no. 4, Art. no. 123, 2026, doi: 10.3390/electricity7040123.
 