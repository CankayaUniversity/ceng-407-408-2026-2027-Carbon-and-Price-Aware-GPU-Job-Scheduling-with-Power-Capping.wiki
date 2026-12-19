# CO₂RE – Grid Data

## 1. What Is It?

Grid data is a table with one row per hour for Türkiye, from January 2021 to October 2026 (51,120 hours). Each row contains two main quantities.

* **Price** is the day-ahead wholesale price in TRY/MWh (`ptf_try`). The simulation divides it by 1,000 to obtain TRY/kWh.
* **Carbon intensity (`ci`)** estimates average CO₂ emissions per kWh of electricity generated.

The scheduler uses the price and a carbon forecast to compare start times for jobs that can wait. The simulation then scores each schedule using the recorded price and the estimated `ci` for the hours when the job runs.

The table is stored as `data/processed/hourly.parquet` in the code repository. See the [data pipeline README](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Carbon-and-Price-Aware-GPU-Job-Scheduling-with-Power-Capping/blob/main/src/data_pipeline/README.md#output-dataprocessedhourlyparquet) for the full list of columns.

## 2. Where Does the Data Come From?

The **EPİAŞ Transparency Platform** supplies four hourly datasets. Section 3 lists the separate sources and assumptions for emission factors.

|EPİAŞ data|What it contains|Used for|
|---|---|---|
|`ptf`|Hourly market clearing price set the day before|Price|
|`rt-gen`|Hourly generation of licensed power plants, per source (lignite, natural gas, wind, …)|Carbon intensity|
|`ren-ul-gen`|Hourly output from unlicensed plants, mostly solar, recorded separately from `rt-gen`|Carbon intensity|
|`kgup-v1`|Generation plan for each hour of the next day, published the day before|Planned carbon intensity (Section 4)|

## 3. How Carbon Intensity Is Calculated

Generation sources have different emission factors. For example, the model assigns a higher factor to lignite than to wind. The carbon intensity of an hour is the average over all plants, weighted by how much each source produced in that hour.

1. Take the generation of each source in that hour.
2. Multiply it by the source's **emission factor** (EF), the CO₂ it emits per unit of electricity (table below). This gives the CO₂ from that source.
3. Add up the CO₂ of all sources.
4. Divide by the total generation of the hour, licensed and unlicensed.

```
ci = Σ (generation_i × EF_i) / (licensed generation + unlicensed generation)
```

The sum covers licensed domestic sources. The model assigns zero emissions to unlicensed generation and includes its output in the denominator. The calculation adapts the approach of Ulutaş and Kurt \[18]. See [Emission Factors](#emission-factors) for the values used and [What Is Included and Left Out](#what-is-included-and-left-out) for the scope.

### Emission Factors

|Source|EF (kg CO₂ per kWh)|Where the value comes from|
|---|---|---|
|Lignite|1.122|T.C. ETKB (2025) \[17]|
|Asphaltite coal|1.078|T.C. ETKB (2025) \[17]|
|Hard coal|1.045|T.C. ETKB (2025) \[17]|
|Imported coal|0.800|T.C. ETKB (2025) \[17]|
|Natural gas|0.400|T.C. ETKB (2025) \[17]|
|LNG|0.400|The model uses the natural gas factor for LNG.|
|Fuel oil|1.240|T.C. ETKB (2025) \[17]|
|Naphtha|1.240|The model uses the fuel oil factor for naphtha.|
|Geothermal|0.580|Consistent with the power-weighted average reported by Akın et al. (2020), 582.16 g CO₂/kWh rounded to 0.58 kg CO₂/kWh.|
|Hydro, wind, solar, biomass, waste heat|0.0|assigned zero in the model for operational CO₂|
|All unlicensed generation|0.0|assumed zero because most reported unlicensed generation is solar|

### What Is Included and Left Out

* The estimate covers **direct CO₂ emissions** during generation. It excludes life-cycle emissions.
* The **hourly average** describes the generation mix. It does not estimate the marginal emissions caused by additional demand.
* Reported **unlicensed generation** may exclude on-site consumption. See [Limitations](#5-limitations).

## 4. Planned Carbon Intensity (`ci_planned`)

The scheduler must choose a start time before it knows the next day’s generation mix. The **unlicensed generation** figures used for historical scoring typically arrive 1–2 months later.

EPİAŞ publishes a **next-day generation plan (KGÜP)**. For `ci_planned`, the pipeline divides estimated emissions from the matched sources by their total planned generation. It does not add the later `ren-ul-gen` observations.

* The default forecast (`naive`) repeats the value of `ci_licensed_only` for the same hour of the latest observed day. This series uses licensed generation only.
* The `planned` forecast uses `ci_planned` for hours covered by plans published by the time the job arrives. For later hours, it repeats the same hour of the latest published plan. A missing required forecast value raises an error.
* By default, the simulation assumes the next day's plan is available at 23:00 Istanbul time. For a job arriving at 18:00, the `planned` forecast therefore uses today's 02:00 plan value for 02:00 tomorrow.
* Both forecasts use the published day-ahead price for the standard overnight window. The simulation scores both against the recorded price and `ci`. The `actual` mode uses hindsight for comparison.
* `ci_planned` is available from 2023-01-01.
* `ci_planned` uses only the sources that appear in both `kgup-v1` and `rt-gen`. The plan's `diger` ("other") source and the sources that appear only in `rt-gen` (about 0.5% of generation) are left out.

See [`notebooks/planned_ci_eda.ipynb`](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Carbon-and-Price-Aware-GPU-Job-Scheduling-with-Power-Capping/blob/main/notebooks/planned_ci_eda.ipynb) for how close the plan is to the actual values.

## 5. Limitations

* **Data availability** limits the table to the latest complete month across the required datasets. Unlicensed generation usually limits coverage because it arrives 1–2 months late.
* If the **unlicensed generation** figures omit on-site consumption, the smaller denominator can overstate `ci`.
* Each update downloads the last three months again to capture **EPİAŞ revisions**. Older revisions may go undetected.
* For **geothermal emissions**, the model uses a fixed factor of 0.58 kg CO₂/kWh based on a sample of Turkish plants. Ulutaş and Kurt \[18] use zero. Holding other inputs constant, this choice raises `ci` in hours with geothermal generation.
* The model applies **the same emission factors** throughout the study period. Changing a source's factor could change the ranking of hours because the generation mix varies by hour.
* **Wholesale prices** may differ from what a company pays under its contract.
  * With a flat price per kWh over the month, shifting a job within that month leaves its energy charge unchanged if it uses the same amount of electricity.
  * With hourly pricing, the timing of a job can affect the energy charge. On-site generation and the applicable settlement rules can also affect the bill.
  * The simulation uses hourly wholesale prices. Its carbon calculation depends on the job's energy use and the grid mix in each hour.

  See [Research Objectives and Hypotheses](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Carbon-and-Price-Aware-GPU-Job-Scheduling-with-Power-Capping/wiki/Research-Objectives-and-Hypotheses).

## 6. Data Quality

Results for the release `data-2026-10` (51,120 hours). The tag and revision `a28c3c5` contain the same `hourly.parquet` file.

|Check|Result|
|---|---|
|Hours with `ci`|100% (target > 95%)|
|Hours with `ci_planned`|65.7% (only from 2023-01-01)|
|Duplicate hours|none|
|Time zone|Europe/Istanbul|
|Largest absolute hourly balance difference|Computed by [`build_dataset.py`](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Carbon-and-Price-Aware-GPU-Job-Scheduling-with-Power-Capping/blob/main/src/data_pipeline/build_dataset.py) from the raw `rt-gen` files. These files are required to reproduce the value.|

The pipeline sums domestic sources to calculate licensed generation. For the balance check, it reports the largest absolute value of `total - gen_licensed_mwh - importExport` across all hours. Imports and exports do not enter the carbon calculation.

## 7. Updating and Versions

The data is downloaded and the table rebuilt with `update.py`. Each release gets a git tag `data-YYYY-MM`, where `YYYY-MM` is the last month of data (`data-2026-10` for this release). To reproduce an experiment, record the release tag and the date range used.

See the [data pipeline README](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Carbon-and-Price-Aware-GPU-Job-Scheduling-with-Power-Capping/blob/main/src/data_pipeline/README.md#run) for how to run it, and [Updating the data](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Carbon-and-Price-Aware-GPU-Job-Scheduling-with-Power-Capping/blob/main/src/data_pipeline/README.md#updating-the-data) for the release steps.

### Raw Data and the Manifest

The downloaded files are stored as `data/raw/<call>/YYYY-MM.parquet`, one file per EPİAŞ data set and month. The raw monthly files remain local.

[`data/raw/MANIFEST.csv`](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Carbon-and-Price-Aware-GPU-Job-Scheduling-with-Power-Capping/blob/a28c3c5c1938b50ff065a112806fe220dda01314/data/raw/MANIFEST.csv) **is** in git. For the October 2026 release, the `data-2026-10` tag contains the processed table only. Revision `a28c3c5` includes the same table and the manifest, with one row per raw file.

|Column|Meaning|
|---|---|
|`call`, `month`|Which data set and month the file holds|
|`fetched_at`|When these values were first downloaded|
|`rows`, `expected_rows`|Recorded and expected hourly row counts for that month|
|`sha256`|A fingerprint used to detect changes in the data|

EPİAŞ can revise previously published data. Comparing `sha256` values between releases identifies the affected months. `update.py` generates the manifest from the local files. Before building the table, `checks.py` checks the files against the manifest and looks for missing or incomplete months within each series’ coverage period.

## References

Citation numbers follow the [Literature Review](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Carbon-and-Price-Aware-GPU-Job-Scheduling-with-Power-Capping/wiki/Literature-Review) page.

* \[17] T.C. Enerji ve Tabii Kaynaklar Bakanlığı, [Türkiye Elektrik Üretimi ve Elektrik Tüketim Noktası Emisyon Faktörleri (2023)](https://enerji.gov.tr/Media/Dizin/EVCED/tr/%C3%87evreVe%C4%B0klim/%C4%B0klimDe%C4%9Fi%C5%9Fikli%C4%9Fi/EmisyonFaktorleri/2023_Turkiye_Elektrik_UretimiveElektrik_Tuketim_Noktasi_Emisyon_Faktorleri.pdf), 2025.
* \[18] T. Ulutaş and Ü. Kurt, "Decomposing Türkiye's official grid emission factor: Hourly resolution, publication lag, and limits of reconstruction," Electricity, vol. 7, no. 4, Art. no. 123, 2026. https://doi.org/10.3390/electricity7040123

Additional sources

* S. Akın, Y. Orucu and T. Fridriksson, [Characterizing the Declining CO₂ Emissions from Turkish Geothermal Power Plants](https://pangea.stanford.edu/ERE/db/GeoConf/papers/SGW/2020/Akin.pdf), 45th Workshop on Geothermal Reservoir Engineering, Stanford University, 2020, p. 4.
* EPDK, [Son Kaynak Tedarik Tarifesi](https://www.epdk.gov.tr/Detay/Icerik/3-15589/son-kaynak-tedarik-tarifesi). Background on electricity tariffs in Türkiye.
