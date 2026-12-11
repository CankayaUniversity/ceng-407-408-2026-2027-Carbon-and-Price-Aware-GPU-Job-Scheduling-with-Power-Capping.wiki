# CO₂RE – Dataset

## 1\. Overview

The CO₂RE dataset is an hourly table of electricity price and estimated average grid carbon intensity for Türkiye. The scheduler uses it to decide when a delay-tolerant GPU job should run: each hour has a day-ahead price and a carbon-intensity value, so candidate start times can be compared by cost and by emissions.

The table is produced by the pipeline in `src/data_pipeline/` and stored as `data/processed/hourly.parquet`.

## 2\. Source

All data comes from the **EPİAŞ Transparency Platform**, downloaded with the `eptr2` Python client. Four calls are used:

|Call|Content|Used for|
|-|-|-|
|`ptf`|Day-ahead market clearing price (PTF), in TL/MWh and EUR/MWh|`ptf_try`, `ptf_eur`|
|`rt-gen`|Real-time licensed generation per source (lignite, natural gas, wind, …), plus `total` and `importExport`|Licensed generation and emissions|
|`ren-ul-gen`|Unlicensed renewable generation (mostly solar); the pipeline uses its total column (`toplam`)|Unlicensed generation|
|`kgup-v1`|Day-ahead generation plan (KGÜP), first version, published the day before; per source, includes unlicensed solar|`ci_planned`|

**Period:** 2021-01 to 2026-10 (`START` and `END` in `config.py`). Data is requested one month at a time, with a 1 s delay between requests and a 60 s wait when the API rate limit (HTTP 429) is reached. Each raw file is stamped with its fetch time (`fetched_at`).

## 3\. Output File

`data/processed/hourly.parquet` has one row per hour over the `rt-gen` period. Hours missing from a source are kept as empty (NaN) values.

|Column|Unit|Meaning|
|-|-|-|
|`timestamp` (index)|Europe/Istanbul|Start of the hour; `08:00` covers 08:00–09:00|
|`ptf_try`|TL/MWh|Day-ahead market clearing price (PTF)|
|`ptf_eur`|EUR/MWh|Day-ahead market clearing price (PTF)|
|`gen_licensed_mwh`|MWh|Sum of `rt-gen` source columns (imports/exports excluded)|
|`gen_unlicensed_mwh`|MWh|Unlicensed generation from `ren-ul-gen`|
|`ci`|kgCO₂/kWh|Carbon intensity including unlicensed generation. **Primary signal.**|
|`ci_licensed_only`|kgCO₂/kWh|Same without unlicensed generation (comparison only)|
|`ci_planned`|kgCO₂/kWh|Planned carbon intensity from KGÜP (`kgup-v1`); NaN before 2023-01-01|
|`unlicensed_available`|bool|Whether unlicensed data exists for that hour|

## 4\. Carbon Intensity Method

Carbon intensity is computed per hour following Ulutaş and Kurt \[18]:

```
ci = Σ (generation_i × EF_i) / (gen_licensed_mwh + gen_unlicensed_mwh)
```

* **Production-based:** only domestic generation is counted; imports and exports are excluded. The carbon intensity of imported electricity is not available in EPİAŞ data, net cross-border flows are small relative to generation, and this matches the ETKB generation factor \[17] and Ulutaş and Kurt \[18]. `ren-ul-gen` has no import/export component, so it is entirely domestic.
* **Denominator:** licensed generation is built by summing the `rt-gen` source columns, not taken from the `total` column; unlicensed generation from `ren-ul-gen` is added to it.
* **Numerator:** licensed sources weighted by their emission factor. Unlicensed generation is counted as zero-emission.
* Direct (operational) CO₂ only; no life-cycle emissions. `ci` is an average, not a marginal, intensity. Shifting a job to an hour with low average `ci` lowers the emissions attributed to the job; the change in total grid emissions can differ.
* `ci_licensed_only` uses the same numerator with licensed generation alone in the denominator.

**Planned carbon intensity (`ci_planned`):** computed with the same formula and emission factors from the first version of the day-ahead generation plan (`kgup-v1`), published the day before. Only sources present in both `kgup-v1` and `rt-gen` are used: `kgup-v1` "diger" and the `rt-gen`-only sources `asphaltiteCoal`, `lng` and `wasteheat` are excluded (~0.5% of generation). KGÜP already includes unlicensed solar, so no separate unlicensed term is added. `kgup-v1` is all zeros before 2023, so `ci_planned` is available from 2023-01-01.

**Availability and use:** in checks in December 2026, the next day's `kgup-v1` was already complete at 20:15 and at 17:58 on the day before. The simulation conservatively assumes it is available from 23:00. Decisions use only information known at decision time (PTF for the next day is final around 14:00, KGÜP the evening before); results are scored with actual `ci` and PTF.

The pipeline checks that every `rt-gen` source column has an emission factor and vice versa.

|Source (`rt-gen` column)|EF (tCO₂/MWh = kgCO₂/kWh)|Source of factor|
|-|-|-|
|Lignite (`lignite`)|1.122|T.C. ETKB (2025) \[17]|
|Asphaltite coal (`asphaltiteCoal`)|1.078|T.C. ETKB (2025) \[17]|
|Hard coal (`blackCoal`)|1.045|T.C. ETKB (2025) \[17]|
|Imported coal (`importCoal`)|0.800|T.C. ETKB (2025) \[17]|
|Natural gas (`naturalGas`)|0.400|T.C. ETKB (2025) \[17]|
|LNG (`lng`)|0.400|not in the ETKB list; assumed equal to natural gas|
|Fuel oil (`fueloil`)|1.240|T.C. ETKB (2025) \[17]|
|Naphtha (`naphta`)|1.240|not in the ETKB list; assumed equal to fuel oil|
|Geothermal (`geothermal`)|0.580|Akın, Orucu and Fridriksson (2020)|
|Dammed hydro, river, wind, solar, biomass, waste heat|0.0|Direct-emissions convention|

## 5\. Assumptions and Limitations

* **Unlicensed generation lag:** `ren-ul-gen` is published about 1.5–2 months late, so `END` must be at least ~2 months in the past. `ci` is NaN for hours where `ren-ul-gen` is not yet published (see `unlicensed_available`). `ci_licensed_only` is provided for comparison only. Because of this lag, the scheduler decides with `ci_planned` and results are scored with the actual `ci`.
* **Unlicensed generation is a lower bound:** it is reported on a YEKDEM settlement basis (grid injection), so the denominator may be underestimated and `ci` slightly overstated.
* **Revisions:** `rt-gen` values may be revised shortly after publication. When the dataset is updated, values in the previously covered range should be checked for changes.
* **Geothermal factor:** we use 0.58 tCO₂/MWh, a measured value for Turkish plants; Ulutaş and Kurt \[18] use 0, so our `ci` is slightly higher than theirs for the same hours.
* **Single-year emission factors:** the 2023 factors \[17] (latest published) are applied to all years; ETKB factors vary by only a few percent between years, and since the same factor applies to every hour of a day, the hourly ranking used by the scheduler is unaffected (only absolute and year-to-year `ci` values shift slightly).
* **Price is the wholesale day-ahead price (PTF), energy component only.** What a consumer actually pays depends on the contract:
  * Most large consumers pay one energy price per month. Non-residential consumers above 15,000 kWh per year buy through bilateral contracts or the last-resort tariff (SKTT) (EPDK, 2025). SKTT and the common "(PTF + YEKDEM) × coefficient" contracts use the monthly average PTF, not the consumer's own hourly use (EPDK, 2018, Art. 6). For them, shifting jobs in time does not lower the bill; using less energy (a lower GPU clock) does. See [Research Objectives and Hypotheses](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Carbon-and-Price-Aware-GPU-Job-Scheduling-with-Power-Capping/wiki/Research-Objectives-and-Hypotheses).
  * Shifting lowers the bill only with an hourly-indexed contract (which needs an hourly meter), or with an own solar plant: since 1 May 2026, own generation of non-residential consumers is netted hour by hour (EPDK, 2026), so running jobs in solar hours replaces grid purchases.
  * Carbon savings do not depend on the contract.
* **Planned carbon intensity:** `ci_planned` is only available from 2023-01-01. In the evaluation (`notebooks/planned_ci_eda.ipynb`, 2025-10 to 2026-09) the plan is slightly cleaner than actual on 96% of days, and it is weakest in April–June.

## 6\. Data Quality

Values below are from the build report for the 2021-01 to 2026-10 release (`data-2026-10`, 51,120 hours). The rebuild did not change any values in the previously covered range.

|Check|Result|
|-|-|
|`ci` coverage|100% of hours (target > 95%)|
|`ci_planned` coverage|65.7% of hours (from 2023-01-01)|
|Max \|`total` − Σ sources − `importExport`\||23.17 MWh, consistent with the mismatch reported by Ulutaş and Kurt \[18]|
|Duplicate timestamps|None (asserted for every raw file)|
|Timezone|Europe/Istanbul|

## 7\. How to Regenerate

Requires `pip install -r requirements.txt` and EPİAŞ credentials in `.env`.

```bash
python src/data_pipeline/fetch_data.py      # 1. download raw data      -> data/raw/{ptf,rt-gen,ren-ul-gen}.parquet
python src/data_pipeline/build_dataset.py   # 2. build the table        -> data/processed/hourly.parquet
```

The date range is set by `START` and `END` in `src/data_pipeline/config.py`. `build_dataset.py` prints a report with missing hours per column, `ci` coverage and the `total` mismatch.

## 8\. Versioning

The file name is always `hourly.parquet`; versions are tracked with git tags of the form `data-YYYY-MM`, where `YYYY-MM` is the last month of data (current release: `data-2026-10`). To publish a new release:

1. Move `END` forward in `config.py`, then run `fetch_data.py` and `build_dataset.py`.
2. Check the report and confirm that values in the old range did not change.
3. Commit, then `git tag data-YYYY-MM` and `git push origin data-YYYY-MM`.

Experiments should fix their own date range and state which data tag their results were produced with.

## References

Citation numbers follow the [Literature Review and Related Work](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Carbon-and-Price-Aware-GPU-Job-Scheduling-with-Power-Capping/wiki/Literature-Review) page:

* \[17] T.C. Enerji ve Tabii Kaynaklar Bakanlığı, "Türkiye Elektrik Üretimi ve Elektrik Tüketim Noktası Emisyon Faktörleri (2023)," 2025.
* \[18] T. Ulutaş and Ü. Kurt, "Decomposing Türkiye's official grid emission factor: Hourly resolution, publication lag, and limits of reconstruction," Electricity, vol. 7, no. 4, Art. no. 123, 2026.

Not in the Literature Review:

* M. Akın, T. Orucu, and T. Fridriksson, "Characterizing the Declining CO2 Emissions from Turkish Geothermal Power Plants," Stanford Geothermal Workshop, 2020.
* EPDK, "Board Decision No. 13908 of 30 October 2025 on the last-resort supply tariff (consumption limits and KBK for 2026)," Resmî Gazete, 31 October 2025. https://www.epdk.gov.tr/Detay/Icerik/3-15589/son-kaynak-tedarik-tarifesi
* EPDK, "Son Kaynak Tedarik Tarifesinin Düzenlenmesi Hakkında Tebliğ (Communiqué on the last-resort supply tariff)," Resmî Gazete No. 30307, 20 January 2018, Art. 6 (amended Resmî Gazete No. 32724, 16 November 2024).
* EPDK, "Board Decision No. 14531 of 30 April 2026 on the procedures and principles for netting of unlicensed generation plants and associated consumption facilities," together with the amendment to the Unlicensed Electricity Generation Regulation, Resmî Gazete, 2 April 2026 (hourly netting, effective 1 May 2026).