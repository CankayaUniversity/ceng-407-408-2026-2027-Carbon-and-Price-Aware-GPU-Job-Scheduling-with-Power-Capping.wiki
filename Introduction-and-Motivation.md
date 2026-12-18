# Introduction & Motivation

Some GPU workloads can wait as long as they finish before a deadline. For
example, a batch of customer complaints can be classified or summarized
overnight. In Türkiye, electricity prices and the estimated carbon intensity
of grid electricity vary by hour. This gives us an opportunity to schedule
flexible jobs at times when they are expected to cost less or produce lower
estimated emissions.

The GPU clock setting also affects the result. A lower clock can reduce
power draw, but it can also make the job run longer. Since the rest of the
computer continues to consume power during execution, the setting that draws
the least power may use more total energy. A suitable setting therefore
depends on the workload and the time available before its deadline.

CO₂RE investigates what can be gained by choosing the start time and the GPU
clock setting together. We measure the runtime and whole-computer energy use
of classification, summarization, and synthetic text generation workloads.
We use these measurements to estimate the duration and energy of new jobs
from their token counts.

We replay historical electricity data from Türkiye to compare joint
scheduling with simpler strategies, including running immediately, choosing
only the start time, and choosing only the GPU clock. We evaluate the
strategies by electricity cost, estimated carbon emissions, energy use, and
deadline compliance. The dashboard lets users explore the measurements and
compare the results under different scheduling settings.

CENG 407 focuses on measurement, job profiling, historical simulation, and
the dashboard. The CENG 408 plan extends the prototype through integration,
mixed-workload scheduling, and validation on real hardware.

[Research Objectives & Hypotheses](Research-Objectives-and-Hypotheses) · [Project Plan](Project-Plan)
