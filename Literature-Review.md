# Literature Review and Related Work

## Abstract

This chapter reviews thirteen studies on electricity signals in Türkiye, scheduling with price and carbon data, the energy use of GPUs and large language models (LLMs), and the accuracy of power measurement. The studies show that carbon intensity changes strongly by hour, that the benefit of shifting jobs depends on the deadline, and that moderate GPU limits can save energy with a small slowdown. None of them chooses the start time and the GPU setting together using both price and carbon. CO₂RE studies this combination [11].

## 1. Introduction

Many GPU jobs, such as processing a batch of documents with an LLM, can wait as long as they finish before a deadline. Electricity price and carbon intensity change every hour, so the start time affects cost and emissions. The GPU setting also matters, because it changes both duration and energy.

This flexibility already has a commercial value: OpenAI and Anthropic process batch requests within 24 hours at half the standard price [12], [13]. Energy demand is also growing. The IEA expects data-centre electricity use to rise from about 415 TWh in 2024 to about 945 TWh in 2030 [14], and Türkiye aims for at least 1 GW of AI and data-centre capacity by 2030 [15].

This is a focused review, not a systematic search of the whole field.

## 2. Electricity Signals in Türkiye

All three studies in this section use data from the EPİAŞ Transparency Platform, as CO₂RE does.

**Hourly carbon intensity.** Bulanık Durmuş [1] compares Türkiye's fixed emission factor (0.442 kgCO₂/kWh) with hourly factors for four months of 2025. The hourly values range from 0.2495 to 0.6452. They are lowest around midday in May, because of solar and hydropower, and usually highest between 02:00 and 09:00. The savings in the study are upper limits, because they are calculated afterwards with known data and without deadlines. Some of its emission factors also differ from the official 2023 values [17].

**Unlicensed generation.** Ulutaş and Kurt [18] show that unlicensed generation, about 97% of which is solar, is missing from the EPİAŞ real-time data. Without it, midday hours look dirtier than they are. CO₂RE adapts their method for its carbon indicator.

**Forecasting.** Karamollaoğlu [2] forecasts hourly electricity generation with a deep learning model. The average error is 1.67% for one hour ahead and 3.75% for one day ahead. The study does not compare the model with a simple baseline and does not forecast price or carbon intensity.

## 3. Scheduling with Price and Carbon Signals

**Forecast quality.** Grimes et al. [3] plan schedules with different price forecasts and calculate their cost with actual prices. In one test, the forecast with the lowest squared error gave the most expensive schedule of the three forecasts. A forecast should therefore be judged by the schedule it produces, not only by its error.

**Shifting jobs in time.** Wiesner et al. [4] simulate moving jobs to cleaner hours in four regions. When short nightly jobs can move up to eight hours in either direction, emissions fall by 4.1% in France and 33.7% in California. Longer deadlines and the ability to pause a job increase the saving.

**Limits of shifting.** Sukprasert et al. [5] calculate upper limits for 123 regions. Extending the waiting time from 24 hours to one year raises the reduction only from 8.4% to 34%. Long jobs benefit less than short jobs, and forecast errors reduce the benefit.

**Use in practice.** Google delays flexible jobs in its data centres by limiting the computing capacity available in each hour, using day-ahead carbon and demand forecasts [20]. Cluster power fell by 1–2% on average in the hours with the highest carbon intensity. The system does not choose a GPU setting for each job.

These studies use either price or carbon as the main signal for shifting jobs, and none of them chooses a GPU setting.

## 4. Energy Use of GPUs and LLMs

**Power limits.** Zhao et al. [6] test GPU power limits on a supercomputer. For an LLM, a 175 W limit saved 22–24% of the GPU energy with a 5–7% slowdown. A 150 W limit saved 33–35%, but the slowdown grew to 15–22%. The authors call a limit good if it saves at least 10% energy and reduces performance by no more than 10%.

**Training jobs.** Zeus [19] automatically chooses the batch size and GPU power limit for repeated model training jobs. It improved energy efficiency by 15.3–75.8%. It does not consider when the job should run.

**Input and output length.** Wilkins et al. [7] measure seven open LLMs. Input and output lengths both affect energy and runtime, and output length has the larger effect. A simple regression on the two token counts explains more than 96% of the variation. The study assumes that the output length is known in advance, which is usually not true in practice.

**GPU frequency.** DynamoLLM [8] saves energy in an LLM cluster while keeping response times within limits. Reading the input (prefill) is sensitive to GPU frequency, while writing the output (decode) is much less sensitive. Changing only the frequency saved 19%, and changing all three settings of the system saved 35%. The study also shows that the setting with the lowest power does not always use the least energy, because the job takes longer.

## 5. Reliability of Energy Measurements

**Smart plugs.** Santos et al. [9] compare five smart plugs with a laboratory power analyser. All were accurate under a steady load. When the load changed quickly, the largest energy error was below 1.7% for the best plug and 54–101% for the others. The study did not test a computer or a Shelly plug.

**GPU readings.** Yang et al. [10] test more than 70 NVIDIA GPUs. Most cards have a constant error of about ±5%, so their readings are more reliable for comparing settings on one card than for comparing different cards. Measuring a job only once gave an average energy error of 39%. Repeating the job and following the authors' rules reduced it to about 5%.

**Measurement boundary.** The GPU studies [6]–[8], [19] report the energy of the GPU, or of the GPU and CPU, but not of the whole computer. The saving at the wall may therefore be smaller than the reported saving.

## 6. Comparison and Research Gap

|Study|Signal|What is decided|Workload|GPU control|Energy measurement|Evidence|
|-|-|-|-|-|-|-|
|Bulanık Durmuş [1]|Carbon (Türkiye)|Load shift, calculated afterwards|Hypothetical 1 MWh load|No|None|Historical data|
|Karamollaoğlu [2]|Generation (Türkiye)|Nothing, forecast only|None|No|None|Forecast test|
|Ulutaş and Kurt [18]|Carbon (Türkiye)|Nothing, carbon accounting|Example facility|No|None|Historical data|
|Grimes et al. [3]|Price|Start time|Feed mill, household|No|None|Schedules scored with actual prices|
|Wiesner et al. [4]|Carbon|Start time, pausing|Nightly and ML jobs|No|None|Simulation|
|Sukprasert et al. [5]|Carbon|Start time, location|Cloud jobs|No|None|Simulation, upper limits|
|Google [20]|Carbon|Hourly computing capacity|Flexible data-centre jobs|No|Cluster power|Real data centres|
|Zhao et al. [6]|None|Power limits compared|HPC, training, LLM|Power limit|GPU|Production data and experiments|
|Zeus [19]|None|Batch size, power limit|Model training|Power limit|GPU|Experiments|
|Wilkins et al. [7]|None|Which model runs a request|LLM|No|GPU and CPU|Experiments|
|DynamoLLM [8]|None for timing|Servers, GPUs per model, frequency|Interactive LLM|Frequency|GPU|Experiments and simulation|
|Santos et al. [9]|–|–|Test loads|–|Wall|Laboratory test|
|Yang et al. [10]|–|–|GPU benchmarks|–|GPU and external meter|Laboratory test|
|**CO₂RE [11]**|**Price and carbon (Türkiye)**|**Start time and GPU clock**|**Batch LLM jobs**|**Clock**|**Wall and GPU**|**Measurements and historical simulation**|

Compared with these studies, CO₂RE addresses five gaps:

1. **Start time and GPU setting are not chosen together.** The two choices affect each other, because a slower job leaves less time to wait for a better hour.
2. **Price and carbon are not combined for scheduling jobs.** A study of 20 European countries found that shifting load by price increased emissions in eight of them [16].
3. **Turkish data is not used for job scheduling.** Studies [1], [2] and [18] calculate or forecast signals only.
4. **The energy of a computing job is not measured at the wall.** The GPU studies report GPU or CPU energy.
5. **Batch LLM jobs with deadlines are not studied.** The LLM inference studies focus on interactive use or on assigning requests to models.

These gaps apply only to the reviewed studies, not to the whole literature. Most GPU results also come from data-centre GPUs, so savings on our laptops may differ.

## 7. Conclusion

The reviewed studies support four choices in CO₂RE. Carbon intensity is calculated hourly and includes unlicensed generation [1], [18]. Strategies are judged by their actual cost and carbon, not only by forecast error [3]. Each task is measured separately, because the best GPU setting depends on the workload [6]–[8]. Energy is measured at the wall with repeated runs, because a single reading can be wrong [9], [10]. CO₂RE combines these points to schedule LLM jobs with deadlines using Turkish electricity data.

## References

[1] G. N. Bulanık Durmuş, "Carbon-aware load shifting using real electricity consumption data: The impact of static and dynamic emission factors on operational savings," Gazi Univ. J. Sci. Part C: Design and Technology, vol. 14, no. 2, pp. 1156–1169, 2026, doi: 10.29109/gujsc.1920917.

[2] H. Karamollaoğlu, "Hybrid deep learning framework for short-term electricity generation forecasting in Türkiye using multi-source data," Turkish J. Electrical Power and Energy Systems, vol. 5, no. 3, pp. 152–160, 2025, doi: 10.5152/tepes.2025.25029.

[3] D. Grimes, G. Ifrim, B. O'Sullivan, and H. Simonis, "Analyzing the impact of electricity price forecasting on energy cost-aware scheduling," Sustainable Computing: Informatics and Systems, vol. 4, no. 4, pp. 276–291, 2014, doi: 10.1016/j.suscom.2014.08.009.

[4] P. Wiesner, I. Behnke, D. Scheinert, K. Gontarska, and L. Thamsen, "Let's wait awhile: How temporal workload shifting can reduce carbon emissions in the cloud," in Proc. 22nd Int. Middleware Conf. (Middleware '21), 2021, pp. 260–272, doi: 10.1145/3464298.3493399.

[5] T. Sukprasert, A. Souza, N. Bashir, D. Irwin, and P. Shenoy, "On the limitations of carbon-aware temporal and spatial workload shifting in the cloud," in Proc. 19th European Conf. Computer Systems (EuroSys '24), 2024, pp. 924–941, doi: 10.1145/3627703.3650079.

[6] D. Zhao, S. Samsi, J. McDonald, B. Li, D. Bestor, M. Jones, D. Tiwari, and V. Gadepally, "Sustainable supercomputing for AI: GPU power capping at HPC scale," in Proc. ACM Symp. Cloud Computing (SoCC '23), 2023, pp. 588–596, doi: 10.1145/3620678.3624793.

[7] G. Wilkins, S. Keshav, and R. Mortier, "Offline energy-optimal LLM serving: Workload-based energy models for LLM inference on heterogeneous systems," presented at the 3rd ACM Workshop on Sustainable Computer Systems (HotCarbon '24), 2024, arXiv:2407.04014.

[8] J. Stojkovic, C. Zhang, Í. Goiri, J. Torrellas, and E. Choukse, "DynamoLLM: Designing LLM inference clusters for performance and energy efficiency," in Proc. IEEE Int. Symp. High Performance Computer Architecture (HPCA), 2025, pp. 1348–1362, doi: 10.1109/HPCA61900.2025.00102.

[9] A. Santos, G. P. Duggan, J. Davis, and D. Zimmerle, "A cautionary note on using smart plugs for research data acquisition," e-Prime – Advances in Electrical Engineering, Electronics and Energy, vol. 4, Art. no. 100137, 2023, doi: 10.1016/j.prime.2023.100137.

[10] Z. Yang, K. Adámek, and W. Armour, "Part-time power measurements: nvidia-smi's lack of attention," arXiv:2312.02741v3, 2024 (preprint).

[11] Çankaya University CENG 407–408, "CO₂RE – Carbon- and Price-Aware GPU Job Scheduling with Power Capping," Project Proposal Form, 2026 (internal document).

[12] OpenAI, "Batch API," OpenAI API documentation. Available: https://developers.openai.com/api/docs/guides/batch (accessed 14 Nov. 2026).

[13] Anthropic, "Batch processing," Claude Platform documentation. Available: https://platform.claude.com/docs/en/build-with-claude/batch-processing (accessed 14 Nov. 2026).

[14] International Energy Agency, Energy and AI, IEA, Paris, 2025. Available: https://www.iea.org/reports/energy-and-ai.

[15] T.C. Sanayi ve Teknoloji Bakanlığı, Millî Teknoloji ve Yapay Zekâ Genel Müdürlüğü, Türkiye Yapay Zekâ Eylem Planı (2026–2030), 2026.

[16] M. Fleschutz, M. Bohlayer, M. Braun, G. Henze, and M. D. Murphy, "The effect of price-based demand response on carbon emissions in European electricity markets: The importance of adequate carbon prices," Applied Energy, vol. 295, Art. no. 117040, 2021, doi: 10.1016/j.apenergy.2021.117040.

[17] T.C. Enerji ve Tabii Kaynaklar Bakanlığı, “Türkiye Elektrik Üretimi ve Elektrik Tüketim Noktası Emisyon Faktörleri (2023),” 2025.

[18] T. Ulutaş and Ü. Kurt, "Decomposing Türkiye's official grid emission factor: Hourly resolution, publication lag, and limits of reconstruction," Electricity, vol. 7, no. 4, Art. no. 123, 2026, doi: 10.3390/electricity7040123.

[19] J. You, J.-W. Chung, and M. Chowdhury, "Zeus: Understanding and optimizing GPU energy consumption of DNN training," in Proc. 20th USENIX Symp. Networked Systems Design and Implementation (NSDI '23), 2023, pp. 119–139. Available: https://www.usenix.org/conference/nsdi23/presentation/you.

[20] A. Radovanović et al., "Carbon-aware computing for datacenters," IEEE Trans. Power Systems, vol. 38, no. 2, pp. 1270–1280, 2023, doi: 10.1109/TPWRS.2022.3173250.
