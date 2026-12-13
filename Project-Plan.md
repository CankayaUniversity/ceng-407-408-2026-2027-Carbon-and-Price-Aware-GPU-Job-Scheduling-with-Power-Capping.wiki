# CO₂RE – Project Plan

The project is carried out over two semesters. The aim is to reduce the electricity cost and estimated carbon emissions of deferrable LLM jobs by choosing their start time and GPU clock setting while meeting their deadlines.

## Work packages

CENG 407 focuses on grid data, GPU measurements, runtime and energy estimation, historical scheduling and the dashboard. CENG 408 focuses on improving these components, integrating them into an application and evaluating the system on historical data and real hardware.

|ID|Work package|Team member(s)|Planned dates|
|-|-|-|-|
|WP01|Scope and proposal|All|28 Sep – 25 Oct 2026|
|WP02|Literature and research questions|All|26 Oct – 13 Dec 2026|
|WP03|Grid data and carbon intensity|Ata|19 Oct – 18 Dec 2026|
|WP04|PC-1 setup and protocol|Efe|19 Oct – 18 Dec 2026|
|WP05|Task data and PC-1 profiles|Efe|2 Nov – 18 Dec 2026|
|WP06|PC-2 profiles and estimation|Erva|2 Nov – 18 Dec 2026|
|WP07|Historical scheduling and forecasts|Efe, Ata|16 Nov – 18 Dec 2026|
|WP08|Dashboard and reproducible results|Doğan|23 Nov – 18 Dec 2026|
|WP09|Duration and energy profiler|Mert|23 Nov – 23 Dec 2026|
|WP10|Shared environment and CI|Ata, Doğan, team|24 Nov – 23 Dec 2026|
|WP11|Updated proposal, plan and review|All|25 Nov – 13 Dec 2026|
|WP12|Term 1 report, Appendix and PoC|All|30 Nov – 31 Dec 2026|
|WP13|Architecture and interfaces|All (Doğan: integration)|15 Feb – 5 Mar 2027|
|WP14|Hybrid estimation and integration|Erva, Mert, Doğan|15 Feb – 19 Mar 2027|
|WP15|Forecasting and test design|Ata, team|15 Feb – 26 Mar 2027|
|WP16|Mixed-job scheduling|Efe, team|1 Mar – 9 Apr 2027|
|WP17|Application and execution prototype|Doğan, team|15 Mar – 30 Apr 2027|
|WP18|Experiments and hardware validation|All (Efe, Erva: hardware)|29 Mar – 14 May 2027|
|WP19|System testing and release|All (Doğan: testing)|12 Apr – 28 May 2027|
|WP20|Final report, poster and demo|All|3 May – 4 Jun 2027|

The spring semester plan may be revised as the project progresses.

## Gantt chart

The charts below show the planned schedule for both semesters. Each bar represents the planned duration of a work package, with vertical grid lines marking the start of each week.

### CENG 407 – Fall 2026

```mermaid
---
config:
  gantt:
    leftPadding: 285
    rightPadding: 25
    topPadding: 48
    barHeight: 18
    barGap: 9
    fontSize: 11
    sectionFontSize: 12
    topAxis: true
---
gantt
    dateFormat YYYY-MM-DD
    axisFormat %d %b
    tickInterval 1week
    weekday monday
    todayMarker off
    section Scope and proposal
    WP01 :wp01, 2026-09-28, 28d
    section Literature and research questions
    WP02 :wp02, 2026-10-26, 49d
    section Grid data and carbon intensity
    WP03 :wp03, 2026-10-19, 61d
    section PC-1 setup and protocol
    WP04 :wp04, 2026-10-19, 61d
    section Task data and PC-1 profiles
    WP05 :wp05, 2026-11-02, 47d
    section PC-2 profiles and estimation
    WP06 :wp06, 2026-11-02, 47d
    section Historical scheduling and forecasts
    WP07 :wp07, 2026-11-16, 33d
    section Dashboard and reproducible results
    WP08 :wp08, 2026-11-23, 26d
    section Duration and energy profiler
    WP09 :wp09, 2026-11-23, 31d
    section Shared environment and CI
    WP10 :wp10, 2026-11-24, 30d
    section Updated proposal, plan and review
    WP11 :wp11, 2026-11-25, 19d
    section Term 1 report, Appendix and PoC
    WP12 :wp12, 2026-11-30, 32d
```

### CENG 408 – Spring 2027 (planned)

```mermaid
---
config:
  gantt:
    leftPadding: 285
    rightPadding: 25
    topPadding: 48
    barHeight: 18
    barGap: 9
    fontSize: 11
    sectionFontSize: 12
    topAxis: true
---
gantt
    dateFormat YYYY-MM-DD
    axisFormat %d %b
    tickInterval 1week
    weekday monday
    todayMarker off
    section Architecture and interfaces
    WP13 :wp13, 2027-02-15, 19d
    section Hybrid estimation and integration
    WP14 :wp14, 2027-02-15, 33d
    section Forecasting and test design
    WP15 :wp15, 2027-02-15, 40d
    section Mixed-job scheduling
    WP16 :wp16, 2027-03-01, 40d
    section Application and execution prototype
    WP17 :wp17, 2027-03-15, 47d
    section Experiments and hardware validation
    WP18 :wp18, 2027-03-29, 47d
    section System testing and release
    WP19 :wp19, 2027-04-12, 47d
    section Final report, poster and demo
    WP20 :wp20, 2027-05-03, 33d
```

