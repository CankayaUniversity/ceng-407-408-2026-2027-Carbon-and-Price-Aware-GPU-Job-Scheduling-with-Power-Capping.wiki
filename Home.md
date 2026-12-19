# CO₂RE

**Carbon- and Price-Aware GPU Job Scheduling with Power Capping**

**Çankaya University · Computer Engineering · CENG 407–408 · 2026–2027**

## Project Description

CO₂RE is a capstone project that investigates how delay-tolerant GPU jobs can be scheduled using electricity prices and estimated carbon intensity on Türkiye's electricity grid. The proposed system aims to select a suitable start time and GPU clock setting for each job while meeting its deadline.

The project uses day-ahead electricity prices and generation-mix data from the EPİAŞ Transparency Platform. Experiments focus on locally executed batch language-model tasks, such as text classification, summarization and synthetic data generation. GPU telemetry and smart-plug measurements are used to evaluate energy consumption and develop job duration and energy estimation models. The laptop GPUs used in the experiments do not support direct power limits in watts, so the experiments vary the GPU clock setting.

## Project Objectives

- Collect electricity price and generation data and estimate hourly average grid carbon intensity.
- Measure GPU workload duration and energy consumption at different GPU clock settings.
- Estimate job duration and energy consumption before execution using token counts or a short benchmark.
- Develop a deadline-aware scheduler that selects both the start time and the GPU clock setting.
- Compare the proposed scheduling method with baseline strategies using historical data and physical energy measurements.
- Provide an interactive dashboard for exploring grid data, workload profiles and scheduling results.

The system is under development. Historical simulations estimate how scheduling decisions affect electricity cost, energy use and carbon emissions.

## Documents

1. [Introduction and Motivation](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Carbon-and-Price-Aware-GPU-Job-Scheduling-with-Power-Capping/wiki/Introduction-and-Motivation)
2. [Literature Review](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Carbon-and-Price-Aware-GPU-Job-Scheduling-with-Power-Capping/wiki/Literature-Review)
3. [Research Objectives and Hypotheses](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Carbon-and-Price-Aware-GPU-Job-Scheduling-with-Power-Capping/wiki/Research-Objectives-and-Hypotheses)
4. [Methodology](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Carbon-and-Price-Aware-GPU-Job-Scheduling-with-Power-Capping/wiki/Methodology)
5. [Dataset Description and Preprocessing](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Carbon-and-Price-Aware-GPU-Job-Scheduling-with-Power-Capping/wiki/Dataset-Description-and-Preprocessing)
   - [Grid Data](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Carbon-and-Price-Aware-GPU-Job-Scheduling-with-Power-Capping/wiki/Grid-Data)
   - [Measurement Data](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Carbon-and-Price-Aware-GPU-Job-Scheduling-with-Power-Capping/wiki/Measurement-Data)
   - [Task Data](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Carbon-and-Price-Aware-GPU-Job-Scheduling-with-Power-Capping/wiki/Task-Data)
6. [Project Plan](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Carbon-and-Price-Aware-GPU-Job-Scheduling-with-Power-Capping/wiki/Project-Plan)

## Team Members

| Team Member | Student Number |
| --- | --- |
| Doğan Dağıstanlı | 202311031 |
| Zeynep Erva Gedikli | 202211025 |
| Ata Soytürk | 202211063 |
| Mert Korkmaz | 202211045 |
| Efe Nayın | 202211049 |

## Project Advisor

[Faris Serdar Taşel](https://github.com/fstasel)
