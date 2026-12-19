# CO₂RE – Task Data

## 1\. Overview

The task data is the workload of the CO₂RE experiments: a locally run language model classifies and summarizes real customer complaints and generates new ones. It represents the use case of the project, a bank's complaint team that processes the day's complaints overnight. The results are needed the next morning, not at once, so the job can be moved to cheaper and cleaner hours.

The files are produced by [`prepare_data.py`](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Carbon-and-Price-Aware-GPU-Job-Scheduling-with-Power-Capping/blob/main/test/shelly-plug-test/scripts/prepare_data.py) and stored in [`test/shelly-plug-test/data/tasks/`](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Carbon-and-Price-Aware-GPU-Job-Scheduling-with-Power-Capping/blob/main/test/shelly-plug-test/data/tasks). Every [clock sweep](Methodology#one-sweep) on both laptops ([pc-1 and pc-2](Methodology#setup)) uses the same files, so energy and quality can be compared across GPU settings.

## 2\. Source

All texts come from the **CFPB Consumer Complaint Database**, narratives archive (FOIA Electronic Reading Room).

|Item|Value|
|-|-|
|Publisher|U.S. Consumer Financial Protection Bureau (CFPB)|
|Archive|[CFPB Consumer Complaint Database narratives archive](https://www.consumerfinance.gov/foia-requests/foia-electronic-reading-room/cfpb-consumer-complaint-database-narratives-archive/)|
|Archive file|`CCDB_Export_16_March_2026.zip` (22 MB)|
|SHA-256|`0d337dac973d1fdf874c1d9cd5909502bb29a71334543572f0b1aedcd5a58d24`|
|Rows in the file|614,945 complaints, 21,640 with a narrative|
|Language|English|

Personal information is removed by CFPB and appears as `XXXX` ([Ethics and Privacy](Dataset-Description-and-Preprocessing#3-ethics-and-privacy)). The ZIP is not stored in the repository; the SHA-256 above identifies the exact file.

**Why English and not Turkish:** no labeled Turkish complaint dataset with a clear license was found. The language changes the number of tokens per job, not the scheduling method.

## 3\. Tasks

|Task|Input → output|Workload type|Quality check|
|-|-|-|-|
|Classification (routing)|complaint → one of 8 product labels|long input, very short output|accuracy against the CFPB product label|
|Summarization (case summary)|long complaint → three sentences|long input, medium output|sentence count; optional re-classification of the summary|
|Synthetic data|product + issue → new complaint|very short input, long output|length, duplicates; optional re-classification|

The three tasks cover the two phases of LLM inference: reading the input (prefill) and writing the output (decode). Their share of output tokens differs, so a lower GPU clock slows them down by different amounts.

**Measured token profile** (pc-1, per request, from [`llm_requests.csv`](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Carbon-and-Price-Aware-GPU-Job-Scheduling-with-Power-Capping/blob/main/test/shelly-plug-test/data/raw/requests/llm_requests.csv)). Prompt tokens include the instruction and the model's chat format. The output cap is the most tokens the model may write per request.

|Task|Requests|Prompt tokens, median (range)|Output tokens, mean (range)|Output share of the job's tokens|Output cap|Requests that hit the cap|
|-|-|-|-|-|-|-|
|Classification|480|270 (133–549)|5.5 (3–10)|2%|16|0|
|Summarization|120|513 (354–1,200)|121.0 (89–160)|18%|160|3|
|Synthetic data|32|77 (74–87)|263.0 (235–291)|77%|400|0|

## 4\. Files

|File|Rows|Use|
|-|-|-|
|`classify_test.jsonl`|480|classification job (8 products × 60)|
|`classify_dev.jsonl`|80|prompt development only (8 × 10)|
|`summarize_test.jsonl`|120|summarization job (13–16 per product)|
|`summarize_dev.jsonl`|10|prompt development only|
|`synth_spec.jsonl`|32|synthetic-complaint job (4 most frequent issues per product)|
|`tr_subset.jsonl`|50|50 complaints from `classify_test`, prepared for a possible Turkish side measurement; not translated or measured so far|
|`labels.json`|–|the 8 product labels, issues per product, source counts|
|`manifest.json`|–|parameters, source SHA-256, SHA-256 and row count of every file|

The complaint files have `id`, `date_received`, `product` (the label), `sub_product`, `issue`, `sub_issue`, `company`, `n_words`, `n_chars` and `text` (the complaint). `synth_spec.jsonl` has `id`, `product`, `issue`; `tr_subset.jsonl` has `id`, `product`, `text_en`.

**Products (labels):** among the products with at least 70 complaints of 50–269 words (60 test + 10 dev), the 8 with the most narratives in the archive: Debt collection (8,263), Checking or savings account (3,450), Credit card (3,362), Money transfer, virtual currency, or money service (1,664), Mortgage (1,257), Vehicle loan or lease (1,028), Credit reporting or other personal consumer reports (816), Student loan (704).

**Where the jobs appear:** as `llm_classify_480`, `llm_summarize_120` and `llm_synth_32` in [`job_profile.csv`](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Carbon-and-Price-Aware-GPU-Job-Scheduling-with-Power-Capping/blob/main/test/shelly-plug-test/results/job_profile.csv) (pc-1) and [`job_profile_pc-2.csv`](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Carbon-and-Price-Aware-GPU-Job-Scheduling-with-Power-Capping/blob/main/test/llm-estimation-test/results/task_sweeps/job_profile_pc-2.csv) (pc-2). The token counts and timings of every request are in [`data/raw/requests/`](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Carbon-and-Price-Aware-GPU-Job-Scheduling-with-Power-Capping/blob/main/test/shelly-plug-test/data/raw/requests) (numbers only, no texts).

## 5\. Selection Method

* **Duplicates:** narratives whose first 400 letters and digits (lower case) are identical are dropped; 2,780 duplicates were removed.
* **Length limits** were chosen from the length distribution of all narratives (10th percentile 50 words, median 158, 75th percentile 270, 99th percentile 984); see the table below.
* **Balance:** classification takes the same number of complaints from every product. Summarization draws 130 complaints evenly from the products (16–17 each) and moves 10 of them to the dev file at random, so the test file has 13–16 per product.
* **Randomness:** all sampling uses seed 42. Running the script again on the same ZIP gives byte-identical files (checked).

|Task|Words|Median in the selected files|
|-|-|-|
|Classification|50–269|153|
|Summarization|270–1,000|371 (max 876)|

## 6\. How the Tasks Are Run

[`run_tasks.py`](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Carbon-and-Price-Aware-GPU-Job-Scheduling-with-Power-Capping/blob/main/test/shelly-plug-test/scripts/run_tasks.py) sends the requests one at a time to llama-server, with temperature 0, seed 42 and the output caps from [section 3](#3-tasks). Job timing covers the requests only, not server start or model loading. Server settings and commands are in [*Running the tasks*](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Carbon-and-Price-Aware-GPU-Job-Scheduling-with-Power-Capping/blob/main/test/shelly-plug-test/README.md#running-the-tasks). pc-1 runs Qwen3.5-9B and pc-2 Qwen3.5-4B (both Q4_K_M), so the two laptops are not a GPU-only comparison; their GPU settings are listed in [Methodology](Methodology#setup).

## 7\. Quality Reference

Full-speed run on pc-1 (Qwen3.5-9B Q4_K_M, 25 Nov 2026):

|Task|Result|
|-|-|
|Classification (480)|accuracy 0.777, macro-F1 (mean F1 over the 8 labels) 0.778, 0 unparseable answers; F1 from 0.57 (Debt collection) to 0.95 (Mortgage)|
|Summarization (120)|114 of 120 summaries have exactly three sentences (counted by sentence-ending punctuation); median 96 words; 3 stopped at the 160-token cap|
|Synthetic (32)|208–247 words although the prompt asks for 120–200; no duplicates|

Lowering the GPU clock changes time and energy, not the result. In each pc-1 task sweep, all 19 runs (warm-up included) gave the same outputs as the full-speed run of the same sweep ([output check](Methodology#output-check), [`results/<task>_output_check.csv`](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Carbon-and-Price-Aware-GPU-Job-Scheduling-with-Power-Capping/blob/main/test/shelly-plug-test/results)).

## 8\. Assumptions and Limitations

* **Label noise:** the product label is chosen by the consumer, not by an expert, so some labels are wrong or ambiguous. Even a perfect model cannot reach 100% accuracy. The largest confusion is Debt collection vs Credit reporting: many debt-collection complaints are about the debt showing on a credit report.
* **One source country:** the complaints are about U.S. financial products. The project uses them as a realistic stand-in for a bank's complaint workload, not as Turkish banking data.
* **English tokens:** the same content in Turkish would probably need more tokens, so a Turkish job of the same size would take longer; this has not been measured.
* **Fixed job size:** each file is one job of fixed size. Larger or smaller jobs are estimated from per-token rates (see the job profiler in [Methodology](Methodology#5-estimation)).
* **Output caps:** the caps and prompts are kept as they are so that all sweeps stay comparable, although 3 summaries are cut at 160 tokens and the synthetic complaints are longer than the prompt asks.

## 9\. How to Regenerate

Download the archive ZIP (see [Source](#2-source)), then from `test/shelly-plug-test/`:

```bash
python scripts/prepare_data.py --zip CCDB_Export_16_March_2026.zip --out data/tasks
```

Compare the SHA-256 values in the new `manifest.json` with the committed one; they must match. How to run and evaluate the tasks is described in [*Running the tasks*](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Carbon-and-Price-Aware-GPU-Job-Scheduling-with-Power-Capping/blob/main/test/shelly-plug-test/README.md#running-the-tasks).

## Related

* [Methodology](Methodology): how the tasks are run and measured.
* [Measurement Data](Measurement-Data): duration and energy of these jobs at each GPU setting.
