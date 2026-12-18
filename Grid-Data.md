# CO₂RE – Grid Data

## 1\. What Is It?

Grid data is a table with one row per hour for Türkiye, from January 2021 to October 2026 (51,120 hours). Each row gives two values for that hour:

* **Price:** what electricity cost on the wholesale market.
* **Carbon intensity (`ci`):** how much CO₂ was emitted, on average, for each kWh of electricity produced.

The scheduler uses this table to choose when a GPU job should run. A job that can wait is moved to an hour that is cheaper, cleaner, or both.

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

Power plants emit different amounts of CO₂: a lignite plant emits a lot, a wind farm emits nothing. The carbon intensity of an hour is the average over all plants, weighted by how much each source produced in that hour:

1. Take the generation of each source in that hour.
2. Multiply it by the source's **emission factor** (EF), the CO₂ it emits per unit of electricity (table below). This gives the CO₂ from that source.
3. Add up the CO₂ of all sources.
4. Divide by the total generation of the hour, licensed and unlicensed.

```
ci = Σ (generation_i × EF_i) / (licensed generation + unlicensed generation)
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
|Hydro, wind, solar, biomass, waste heat|0.0|no CO₂ while generating|
|All unlicensed generation|0.0|mostly solar|

### What Is Included and Left Out

* **Direct CO₂ only:** only the CO₂ emitted while generating (operational emissions) is counted. Life-cycle emissions are not included.
* **Average, not marginal:** `ci` is the average intensity of all generation in the hour, not a marginal intensity (the intensity of the plant that would cover extra demand).
* **Unlicensed generation is a lower bound:** see [Limitations](#5-limitations).

## 4\. Planned Carbon Intensity (`ci_planned`)

**The problem:** unlicensed generation is published 1–2 months late. When the scheduler decides in the evening which hour to use tomorrow, the actual `ci` of tomorrow's hours is not known.

**The solution:** EPİAŞ publishes a generation plan (KGÜP) for the next day, on the day before. The same formula applied to this plan gives `ci_planned`.

* The scheduler decides with `ci_planned` and the day-ahead price. The results are scored with the actual `ci` and price.
* The simulation assumes the plan is available from 23:00 on the day before.
* `ci_planned` is available from 2023-01-01.
* `ci_planned` uses only the sources that appear in both `kgup-v1` and `rt-gen`. The plan's `diger` ("other") source and the sources that appear only in `rt-gen` (about 0.5% of generation) are left out.

See [`notebooks/planned_ci_eda.ipynb`](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Carbon-and-Price-Aware-GPU-Job-Scheduling-with-Power-Capping/blob/main/notebooks/planned_ci_eda.ipynb) for how close the plan is to the actual values.

## 5\. Limitations

* **Late unlicensed data:** because of the 1–2 month delay, the table always ends about two months in the past.
* **Unlicensed generation may be too low:** only the electricity fed into the grid is reported, so `ci` may be slightly too high.
* **EPİAŞ can revise values:** published values may change later. Each update downloads the last three months again to catch this.
* **Geothermal factor:** we use 0.58, a value measured at Turkish plants. Ulutaş and Kurt \[18] use 0, so our `ci` is slightly higher than theirs.
* **Same emission factors for every year:** the 2023 factors \[17], the latest published, are used for all years. They change only a few percent from year to year, and the same factor applies to every hour, so which hours are cleanest does not change.
* **Price is the wholesale energy price only.** What a company actually pays depends on its contract:
  * Most large consumers (non-residential, above 15,000 kWh per year) pay one price for the whole month, based on the monthly average price (EPDK, 2025; EPDK, 2018, Art. 6). For them, moving a job to another hour does not lower the bill; using less energy (a lower GPU power limit) does.
  * Moving a job lowers the bill only with a contract priced hour by hour, or with the company's own solar plant: since 1 May 2026, own generation is offset against consumption hour by hour (EPDK, 2026).
  * Carbon savings do not depend on the contract.

  See [Research Objectives and Hypotheses](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Carbon-and-Price-Aware-GPU-Job-Scheduling-with-Power-Capping/wiki/Research-Objectives-and-Hypotheses).

## 6\. Data Quality

Results for the release `data-2026-10` (51,120 hours). Rebuilding the table did not change any values in the previously covered range.

|Check|Result|
|-|-|
|Hours with `ci`|100% (target > 95%)|
|Hours with `ci_planned`|65.7% (only from 2023-01-01)|
|Duplicate hours|none|
|Time zone|Europe/Istanbul|
|Largest difference between EPİAŞ's `total` and the sum of the sources|23.17 MWh, consistent with Ulutaş and Kurt \[18]|

Licensed generation is computed by adding up the sources, not taken from EPİAŞ's `total` column; the last row shows how far the two differ.

## 7\. Updating and Versions

The data is downloaded and the table rebuilt with `update.py`. Each release gets a git tag `data-YYYY-MM`, where `YYYY-MM` is the last month of data (current: `data-2026-10`). Experiments fix their own date range and record the tag their results come from.

See the [data pipeline README](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Carbon-and-Price-Aware-GPU-Job-Scheduling-with-Power-Capping/blob/main/src/data_pipeline/README.md#run) for how to run it, and [Updating the data](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Carbon-and-Price-Aware-GPU-Job-Scheduling-with-Power-Capping/blob/main/src/data_pipeline/README.md#updating-the-data) for the release steps.

### Raw Data and the Manifest

The downloaded files are stored as `data/raw/<call>/YYYY-MM.parquet`, one file per EPİAŞ data set and month. They are not in git; they stay only on the computer of the person who downloaded them.

`data/raw/MANIFEST.csv` **is** in git. It records which raw data the committed `hourly.parquet` was built from, with one row per raw file:

|Column|Meaning|
|-|-|
|`call`, `month`|Which data set and month the file holds|
|`fetched_at`|When these values were first downloaded|
|`rows`, `expected_rows`|Hours in the file and hours in that month; fewer rows means missing hours|
|`sha256`|A fingerprint of the values; it changes only when the data changes|

**Why it is kept:** EPİAŞ sometimes changes values it has already published. Since the raw files are not in git, the manifest is the record of the data behind each release: a changed `sha256` for an old month shows exactly which month was revised. `update.py` rewrites the manifest from the files on disk at the end of every run; it is never edited by hand. Before building, `checks.py` verifies that the manifest matches the files on disk and that every month up to the end of the table is complete.

## References

Citation numbers follow the [Literature Review and Related Work](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Carbon-and-Price-Aware-GPU-Job-Scheduling-with-Power-Capping/wiki/Literature-Review) page:

* \[17] T.C. Enerji ve Tabii Kaynaklar Bakanlığı, "Türkiye Elektrik Üretimi ve Elektrik Tüketim Noktası Emisyon Faktörleri (2023)," 2025.
* \[18] T. Ulutaş and Ü. Kurt, "Decomposing Türkiye's official grid emission factor: Hourly resolution, publication lag, and limits of reconstruction," Electricity, vol. 7, no. 4, Art. no. 123, 2026. https://doi.org/10.3390/electricity7040123

Not in the Literature Review:

* M. Akın, T. Orucu, and T. Fridriksson, "Characterizing the Declining CO2 Emissions from Turkish Geothermal Power Plants," Stanford Geothermal Workshop, 2020.
* EPDK, "Board Decision No. 13908 of 30 October 2025 on the last-resort supply tariff (consumption limits and KBK for 2026)," Resmî Gazete, 31 October 2025. https://www.epdk.gov.tr/Detay/Icerik/3-15589/son-kaynak-tedarik-tarifesi
* EPDK, "Son Kaynak Tedarik Tarifesinin Düzenlenmesi Hakkında Tebliğ (Communiqué on the last-resort supply tariff)," Resmî Gazete No. 30307, 20 January 2018, Art. 6 (amended Resmî Gazete No. 32724, 16 November 2024).
* EPDK, "Board Decision No. 14531 of 30 April 2026 on the procedures and principles for netting of unlicensed generation plants and associated consumption facilities," together with the amendment to the Unlicensed Electricity Generation Regulation, Resmî Gazete, 2 April 2026 (hourly netting, effective 1 May 2026).
