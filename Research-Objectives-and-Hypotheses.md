# CO₂RE – Research Objectives & Hypotheses

## 1. Aim

Some GPU jobs do not have to run immediately; they only have to finish before a deadline. This project studies whether choosing **when** such a job runs and **at which GPU setting** can reduce its electricity cost and carbon emissions in Türkiye, without missing the deadline.

The jobs are language model (LLM) batch tasks, for example processing a day's customer complaints overnight. Energy is measured at the wall socket.

See [Introduction & Motivation](Introduction-and-Motivation) for the project background.

## 2. Research Questions

| ID | Question |
|-|-|
| RQ1 | How does the GPU setting change the energy use and duration of LLM jobs? |
| RQ2 | Can the duration and energy of a job be predicted before it runs? |
| RQ3 | How much cost and carbon can be saved by choosing the start time and the GPU setting together? |

## 3. Objectives

| ID | Objective |
|-|-|
| O1 | Build an hourly dataset of electricity price, actual carbon intensity and planned carbon intensity for Türkiye. |
| O2 | Measure the duration and wall energy of three LLM tasks at different GPU settings. |
| O3 | Build a model that predicts duration and energy from the size of the job. |
| O4 | Develop a scheduler that chooses a start time and a GPU setting and respects the deadline. |
| O5 | Compare the scheduler with simpler strategies on historical data. |
| O6 | Run selected schedules on real hardware and check the predicted energy. |
| O7 | Show prices, carbon intensity, measurements and scheduling results in a dashboard. |

## 4. Hypotheses

In these experiments, a GPU setting is either a fixed GPU clock or the unlocked setting. In the unlocked setting, labelled "full speed", the device manages its own clock.

| ID | Question | Hypothesis |
|-|-|-|
| H1 | RQ1 | For every task, a lower GPU clock can save energy with only a small slowdown. |
| H2 | RQ1 | Tasks that mostly write text slow down less at lower clocks than tasks that mostly read text. |
| H3 | RQ2 | Job duration can be predicted from input token counts and estimated output lengths before the job runs. |
| H4 | RQ3 | Choosing the start time and the GPU setting together saves more than choosing only one of them. |
| H5 | RQ3 | Information available in advance keeps most of the saving that perfect knowledge of the future would give. |
| H6 | RQ1 | The lowest GPU clock does not use the least energy, because the job takes longer and the rest of the computer keeps using power. |
| H7 | RQ1 | Measuring only the GPU makes the saving look larger than it is for the whole computer. |

For H3, we evaluate duration estimates on held-out documents and report errors separately for known and estimated output lengths. For O6, we compare predicted wall energy with measured wall energy at the run level.

The Methodology page will document the evaluation criteria for the objectives and hypotheses. The evaluation reports which hypotheses the results support.


## 5. Scope

- LLM batch jobs that can wait, run on one local GPU. Live chat services are not included.
- Wholesale day-ahead electricity price, not the price on a household bill.
- Average carbon intensity of electricity generation in Türkiye.
- Energy of one computer. Data-centre cooling and hardware production are not included.
