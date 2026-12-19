# CO₂RE – Grid Data

## 1\. What Is It?

Grid data is a table with one row per hour for Türkiye, from January 2021 to October 2026 (51,120 hours). The two main quantities for each hour are:

* **Price:** what electricity cost on the wholesale market.
* **Carbon intensity (`ci`):** the estimated average CO₂ emissions per kWh of electricity generated.

The scheduler uses the price and a carbon forecast to compare start times for jobs that can wait. The simulation then scores each schedule using the recorded price and the estimated `ci` for the hours when the job runs.

The table is stored as `data/processed/hourly.parquet` in the code repository. See the [data pipeline README](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Carbon-and-Price-Aware-GPU-Job-Scheduling-with-Power-Capping/blob/main/src/data_pipeline/README.md#output-dataprocessedhourlyparquet) for the full list of columns.

## 2\. Where Does the Data Come From?

All data comes from the **EPİAŞ Transparency Platform**, the public data service of Türkiye's electricity market. Four data sets are downloaded:

|EPİAŞ data|What it contains|Used for|
|-|-|-|
|`ptf`|Day-ahead price: the price of each hour, set on the day before|Price|
|`rt-gen`|Hourly generation of licensed power plants, per source (lignite, natural gas, wind, …)|Carbon intensity|
|`ren-ul-gen`|Hourly generation of unlicensed plants: small plants, mostly solar, that are not in `rt-gen`|Carbon intensity|
|`kgup-v1`|Generation plan for each hour of the next day, published the day before|Planned carbon intensity (Section 4)|

## 3\. How Carbon Intensity Is Calculated

Generation sources have different emission factors. For example, the model assigns a higher factor to lignite than to wind. The carbon intensity of an hour is the average over all plants, weighted by how much each source produced in that hour:

1. Take the generation of each source in that hour.
2. Multiply it by the source's **emission factor** (EF), the CO₂ it emits per unit of electricity (table below). This gives the CO₂ from that source.
3. Add up the CO₂ of all sources.
4. Divide by the total generation of the hour, licensed and unlicensed.

```
ci = Σ (generation\_i × EF\_i) / (licensed generation + unlicensed generation)
```

The method follows Ulutaş and Kurt \[18]. See [Emission Factors](#emission-factors) for the values used and [What Is Included and Left Out](#what-is-included-and-left-out) for the scope.

### Emission Factors

|Source|EF (kg CO₂ per kWh)|Where the value comes from|
|-|-|-|
|Lignite|1.122|T.C. ETKB (2025) \[17]|
|Asphaltite coal|1.078|T.C. ETKB (2025) \[17]|
|Hard coal|1.045|T.C. ETKB (2025) \[17]|
|Imported coal|0.800|T.C. ETKB (2025) \[17]|
|Natural gas|0.400|T.C. ETKB (2025) \[17]|
|LNG|0.400|not in the ETKB list; assumed equal to natural gas|
|Fuel oil|1.240|T.C. ETKB (2025) \[17]|
|Naphtha|1.240|not in the ETKB list; assumed equal to fuel oil|
|Geothermal|0.580|Akın, Orucu and Fridriksson (2020): measured at Turkish plants. Ulutaş and Kurt \[18] use 0.|
|Hydro, wind, solar, biomass, waste heat|0.0|assigned zero in the model for operational CO₂|
|All unlicensed generation|0.0|assumed zero because most reported unlicensed generation is solar|

### What Is Included and Left Out

* **Direct CO₂ only:** only the CO₂ emitted while generating (operational emissions) is counted. Life-cycle emissions are not included.
* **Average, not marginal:** `ci` is the average intensity of all generation in the hour, not a marginal intensity (the intensity of the plant that would cover extra demand).
* **Unlicensed generation is a lower bound:** see [Limitations](#5-limitations).

## 4\. Planned Carbon Intensity (`ci\_planned`)

**The problem:** unlicensed generation is published 1–2 months late. When the scheduler decides in the evening which hour to use tomorrow, the actual `ci` of tomorrow's hours is not known.

**The solution:** EPİAŞ publishes a generation plan (KGÜP) for the next day, on the day before. The same formula applied to this plan gives `ci\_planned`.

* The default forecast (`naive`) repeats the value of `ci\_licensed\_only` for the same hour of the latest observed day. This series uses licensed generation only.
* The `planned` forecast uses `ci\_planned` for hours covered by plans published by the time the job arrives. For later hours, it repeats the same hour of the latest published plan.
* By default, the simulation assumes the next day's plan is available at 23:00 Istanbul time. For a job arriving at 18:00, the `planned` forecast therefore uses today's 02:00 plan value for 02:00 tomorrow.
* Both forecasts use the published day-ahead price for the standard overnight window. The simulation scores both against the recorded price and `ci`. The `actual` mode uses hindsight for comparison.
* `ci\_planned` is available from 2023-01-01.
* `ci\_planned` uses only the sources that appear in both `kgup-v1` and `rt-gen`. The plan's `diger` ("other") source and the sources that appear only in `rt-gen` (about 0.5% of generation) are left out.

See [`notebooks/planned\_ci\_eda.ipynb`](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Carbon-and-Price-Aware-GPU-Job-Scheduling-with-Power-Capping/blob/main/notebooks/planned_ci_eda.ipynb) for how close the plan is to the actual values.

## 5\. Limitations

* **Late unlicensed data:** the table ends at the latest complete month across the required datasets. Unlicensed generation usually limits coverage because it arrives 1–2 months late.
* **Unlicensed generation may be too low:** only the electricity fed into the grid is reported, so `ci` may be slightly too high.
* **EPİAŞ can revise values:** published values may change later. Each update downloads the last three months again to catch this.
* **Geothermal factor:** we use 0.58, a value measured at Turkish plants. Ulutaş and Kurt \[18] use 0, so our `ci` is slightly higher than theirs.
* **Same emission factors for every year:** the model applies the factors in Section 3 throughout the study period. Changing a source's factor could change the ranking of hours because the generation mix varies by hour.
* **Price is the wholesale energy price only.** What a company actually pays depends on its contract:

  * With a flat price per kWh over the month, shifting a job within that month leaves its energy charge unchanged if it uses the same amount of electricity.
  * With hourly pricing, the timing of a job can affect the energy charge. On-site generation and the applicable settlement rules can also affect the bill.
  * The simulation uses hourly wholesale prices. Its carbon calculation depends on the job's energy use and the grid mix in each hour.

  See [Research Objectives and Hypotheses](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Carbon-and-Price-Aware-GPU-Job-Scheduling-with-Power-Capping/wiki/Research-Objectives-and-Hypotheses).

## 6\. Data Quality

Results for the release `data-2026-10` (51,120 hours). The tag and revision `a28c3c5` contain the same `hourly.parquet` file.

|Check|Result|
|-|-|
|Hours with `ci`|100% (target > 95%)|
|Hours with `ci\_planned`|65.7% (only from 2023-01-01)|
|Duplicate hours|none|
|Time zone|Europe/Istanbul|
|Largest absolute difference between EPİAŞ's `total` and the sum of licensed sources plus `importExport`|23.17 MWh (reported for this release)|

The pipeline sums domestic sources to calculate licensed generation. It includes `importExport` only in the balance check in the last row.

## 7\. Updating and Versions

The data is downloaded and the table rebuilt with `update.py`. Each release gets a git tag `data-YYYY-MM`, where `YYYY-MM` is the last month of data (current: `data-2026-10`). Experiments fix their own date range and record the tag their results come from.

See the [data pipeline README](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Carbon-and-Price-Aware-GPU-Job-Scheduling-with-Power-Capping/blob/main/src/data_pipeline/README.md#run) for how to run it, and [Updating the data](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Carbon-and-Price-Aware-GPU-Job-Scheduling-with-Power-Capping/blob/main/src/data_pipeline/README.md#updating-the-data) for the release steps.

### Raw Data and the Manifest

The downloaded files are stored as `data/raw/<call>/YYYY-MM.parquet`, one file per EPİAŞ data set and month. They are not in git; they stay only on the computer of the person who downloaded them.

[`data/raw/MANIFEST.csv`](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Carbon-and-Price-Aware-GPU-Job-Scheduling-with-Power-Capping/blob/a28c3c5c1938b50ff065a112806fe220dda01314/data/raw/MANIFEST.csv) **is** in git. For the October 2026 release, the `data-2026-10` tag contains the processed table only. Revision `a28c3c5` includes the same table and the manifest, with one row per raw file:

|Column|Meaning|
|-|-|
|`call`, `month`|Which data set and month the file holds|
|`fetched\_at`|When these values were first downloaded|
|`rows`, `expected\_rows`|Hours in the file and hours in that month; fewer rows means missing hours|
|`sha256`|A fingerprint of the values; it changes only when the data changes|

**Why it is kept:** EPİAŞ sometimes changes values it has already published. Since the raw files are not in git, the manifest is the record of the data behind each release: a changed `sha256` for an old month shows exactly which month was revised. `update.py` rewrites the manifest from the files on disk at the end of every run; it is never edited by hand. Before building, `checks.py` verifies that the manifest matches the files on disk and that every month up to the end of the table is complete.

## References

Citation numbers follow the [Literature Review](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Carbon-and-Price-Aware-GPU-Job-Scheduling-with-Power-Capping/wiki/Literature-Review) page:

* \[17] T.C. Enerji ve Tabii Kaynaklar Bakanlığı, "Türkiye Elektrik Üretimi ve Elektrik Tüketim Noktası Emisyon Faktörleri (2023)," 2025.
* \[18] T. Ulutaş and Ü. Kurt, "Decomposing Türkiye's official grid emission factor: Hourly resolution, publication lag, and limits of reconstruction," Electricity, vol. 7, no. 4, Art. no. 123, 2026. https://doi.org/10.3390/electricity7040123

Not in the Literature Review:

* M. Akın, T. Orucu, and T. Fridriksson, "Characterizing the Declining CO2 Emissions from Turkish Geothermal Power Plants," Stanford Geothermal Workshop, 2020.
* EPDK, "Board Decision No. 13908 of 30 October 2025 on the last-resort supply tariff (consumption limits and KBK for 2026)," Resmî Gazete, 31 October 2025. https://www.epdk.gov.tr/Detay/Icerik/3-15589/son-kaynak-tedarik-tarifesi
* EPDK, "Son Kaynak Tedarik Tarifesinin Düzenlenmesi Hakkında Tebliğ (Communiqué on the last-resort supply tariff)," Resmî Gazete No. 30307, 20 January 2018, Art. 6 (amended Resmî Gazete No. 32724, 16 November 2024).
* EPDK, "Board Decision No. 14531 of 30 April 2026 on the procedures and principles for netting of unlicensed generation plants and associated consumption facilities," together with the amendment to the Unlicensed Electricity Generation Regulation, Resmî Gazete, 2 April 2026 (hourly netting, effective 1 May 2026).

