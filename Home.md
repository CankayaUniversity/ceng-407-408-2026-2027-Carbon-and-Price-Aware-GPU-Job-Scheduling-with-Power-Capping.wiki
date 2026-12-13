
# CO₂RE

**Carbon and Price-Aware GPU Job Scheduling with Power Capping**

**Çankaya University · Computer Engineering · CENG 407–408 · 2026–2027**

## Project Description

CO₂RE is a capstone project that investigates how delay-tolerant GPU jobs can be scheduled using electricity price and estimated carbon-intensity data from Türkiye's electricity grid. The proposed system aims to select a suitable start time and GPU clock setting for each job while meeting its deadline.

The project uses day-ahead electricity prices and generation-mix data from the EPİAŞ Transparency Platform. Experiments focus on locally executed batch language-model tasks, such as text classification, summarization and synthetic data generation. GPU telemetry and smart-plug measurements are used to evaluate energy consumption and develop job duration and energy estimation models.

## Project Objectives

- Collect electricity price and generation data and estimate hourly average grid carbon intensity.
- Measure GPU workload duration and energy consumption at different GPU clock settings.
- Develop a model to estimate job duration and energy consumption before execution.
- Develop a deadline-aware scheduler that considers both execution time and GPU clock settings.
- Compare the proposed scheduling method with baseline strategies using historical data and physical energy measurements.
- Provide an interactive dashboard for exploring grid data, workload profiles and scheduling results.

The system is under development; cost, energy and carbon-related benefits will be evaluated experimentally.

## Documents

1. [Literature Review and Related Work](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Carbon-and-Price-Aware-GPU-Job-Scheduling-with-Power-Capping/wiki/Literature-Review)
2. [Research Objectives and Hypotheses](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Carbon-and-Price-Aware-GPU-Job-Scheduling-with-Power-Capping/wiki/Research-Objectives-and-Hypotheses)
3. [Dataset Description and Preprocessing](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Carbon-and-Price-Aware-GPU-Job-Scheduling-with-Power-Capping/wiki/Dataset-Description-and-Preprocessing)
   - [Grid Data](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Carbon-and-Price-Aware-GPU-Job-Scheduling-with-Power-Capping/wiki/Grid-Data)
   - [Measurement Data](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Carbon-and-Price-Aware-GPU-Job-Scheduling-with-Power-Capping/wiki/Measurement-Data)
   - [Task Data](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Carbon-and-Price-Aware-GPU-Job-Scheduling-with-Power-Capping/wiki/Task-Data)
4. [Project Plan](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Carbon-and-Price-Aware-GPU-Job-Scheduling-with-Power-Capping/wiki/Project-Plan)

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
