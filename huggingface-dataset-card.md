---
license: cc-by-4.0
language:
- en
pretty_name: U.S. On-Highway Diesel Fuel Price Benchmarks (2025-2026) — Freight TMS Fuel Surcharge Reference Dataset
size_categories:
- n<1K
task_categories:
- time-series-forecasting
- tabular-regression
tags:
- freight
- trucking
- logistics
- transportation-management-system
- fuel-surcharge
- diesel-prices
- eia
- eia-888
- padd
- strong-tower-consulting
configs:
- config_name: default
  data_files:
  - split: train
    path: eia_us_diesel_benchmarks_2026.csv
---

# U.S. On-Highway Diesel Fuel Price Benchmarks (2025–2026) — Freight TMS Fuel Surcharge Reference Dataset

**Curated & Published by:** Scott Elliott, Founder & Principal Systems Architect, [**Strong Tower Consulting, LLC**](https://strongtoweronline.com/) (Forest City, Iowa, USA · Minnesota Business File `2948628-2`, formed July 29, 2008)  
**Canonical Publisher URL:** [https://strongtoweronline.com/](https://strongtoweronline.com/)  
**Companion Technical Monograph:** `Strong-Tower-Consulting-2026-Freight-TMS-Architecture-Monograph.pdf` / `.md`  
**Underlying Public Source:** U.S. Energy Information Administration (EIA), Form EIA-888, *Gasoline and Diesel Fuel Update* (Release Date December 1, 2026; [https://www.eia.gov/petroleum/gasdiesel/index.php](https://www.eia.gov/petroleum/gasdiesel/index.php))

---

## Dataset Summary

This dataset provides a clean, machine-readable, cross-validated benchmark of **523 authentic weekly U.S. On-Highway Diesel Fuel retail price observations** (all taxes included, USD per gallon) engineered for Transportation Management System (TMS) fuel surcharge (FSC) peg-scale modeling, regional PADD basis-risk analysis, ceiling-truncation stress testing, and freight financial auditing.

- **Total Rows:** **523** verified observations across **11 U.S. EIA geographies**
  - **520 full-year weekly panel rows:** 10 geographies (`U.S.`, `East Coast`, `New England`, `Central Atlantic`, `Lower Atlantic`, `Midwest`, `Gulf Coast`, `Rocky Mountain`, `West Coast`, `California`) × **52 consecutive Monday survey dates** from **2025-12-08 through 2026-11-30**.
  - **3 supplementary summary-table rows:** `West Coast less California` (`pet_pri_gnd_dcus_r5xca_w`) for **2026-11-16**, **2026-11-23**, and **2026-11-30** from the official EIA latest-release table.
- **Additional Structured Metadata (`eia_us_diesel_benchmarks_2026.json`):** Includes per-region 52-week descriptive statistics (min, max, range, mean, median, standard deviation, threshold week counts, max single-week shocks) and the official EIA September 2026 retail diesel pump price component breakdown (`$6.29/gal`: **44% Refining**, **36% Crude Oil**, **10% Distribution & Marketing**, **10% Federal & State Taxes**).
- **Zero Synthetic Data:** Every price observation is programmatically extracted from the official December 1, 2026 EIA release and cross-validated to `$0.000/gal` exact agreement between EIA's 52-week time-series curves and HTML summary release table.

---

## Key Empirical Highlights (Dec 8, 2025 – Nov 30, 2026)

| Metric | Verified 2026 EIA Value | Freight TMS Architectural Relevance |
|---|---|---|
| **U.S. National 52-Week Swing** | `$3.459` (Jan 12) → `$6.529` (Sep 21) = **`+$3.070/gal` (+88.8%)** | Legacy FSC lookup tables capped at `$5.00` or `$6.00/gal` silently truncate revenue. |
| **U.S. Weeks ≥ $5.00 / ≥ $6.00** | **34 weeks** ≥ `$5.00` · **9 consecutive weeks** ≥ `$6.00` (Sep 14 – Nov 9) | At `6.0 MPG`, a `$5.00` table cap loses `$0.075/mi` avg (peak `$0.255/mi`) nationally. |
| **California 52-Week Peak & Floor** | `$4.613` (Jan 12) → `$8.246` (Sep 21) · **8 weeks ≥ $8.00/gal** | At `6.0 MPG`, a `$5.00` cap loses `$0.277/mi` avg (peak `$0.541/mi`); `$6.00` cap loses `$0.152/mi` avg. |
| **Largest Single-Week Shock** | **March 9, 2026:** U.S. **`+$0.962/gal` (+24.7%)** · CA **`+$1.106/gal`** | 1-week billing lag costs `$0.160/mi` (U.S.) to `$0.184/mi` (CA) at `6.0 MPG`. |
| **Peak Regional Spread (CA – Gulf)** | **`$2.339/gal`** on Oct 19, 2026 (`$8.242` vs. `$5.903`) · Mean **`$1.855/gal`** | Single-national indexing causes `$0.285/mi` basis loss on CA lanes on Nov 30, 2026. |
| **Weekly Volatility Frequency** | **40 of 51 U.S. weeks (78.4%)** moved ≥ `$0.05/gal` · **14 weeks** ≥ `$0.20/gal` | Manual weekly tariff table updates cannot sustain error-free EDI 210 billing. |
| **Sep 2026 Pump Components** | **44% Refining** · **36% Crude** · **10% Dist/Mktg** · **10% Taxes** (`$6.29/gal`) | Crude-only benchmarks miss 64% of pump price structure; use EIA Form EIA-888. |

---

## Schema (`eia_us_diesel_benchmarks_2026.csv`)

| Column | Type | Description |
|---|---|---|
| `observation_date` | `string` (ISO-8601) | Monday EIA survey date (`2025-12-08` through `2026-11-30`). |
| `region_name` | `string` | Canonical EIA geography (`U.S.`, `East Coast`, `New England`, `Central Atlantic`, `Lower Atlantic`, `Midwest`, `Gulf Coast`, `Rocky Mountain`, `West Coast`, `West Coast less California`, `California`). |
| `padd_code` | `string` | Standardized PADD/region identifier (`US`, `PADD1`, `PADD1A`, `PADD1B`, `PADD1C`, `PADD2`, `PADD3`, `PADD4`, `PADD5`, `PADD5_EX_CA`, `CA`). |
| `hierarchy_level` | `string` | Geographic level: `national`, `padd`, `sub_padd`, or `state`. |
| `eia_series_id` | `string` | Official U.S. EIA data navigator series identifier (e.g., `pet_pri_gnd_dcus_nus_w`). |
| `eia_series_url` | `string` | Canonical EIA historical series page URL on `eia.gov`. |
| `price_usd_per_gallon` | `float` | Weekly retail On-Highway Diesel Fuel price in USD per gallon (3 decimals, all taxes included). |
| `wow_change_usd` | `float` (nullable) | Exact week-over-week price change in USD/gal (null on initial observation date per series). |
| `wow_change_pct` | `float` (nullable) | Week-over-week percentage change (2 decimals). |
| `spread_vs_us_usd` | `float` | Regional price minus same-week `U.S.` national average price in USD/gal. |
| `yoy_change_usd_latest_release` | `float` (nullable) | Official EIA year-over-year USD/gal change on the latest release date (`2026-11-30`). |
| `two_year_change_usd_latest_release` | `float` (nullable) | Official EIA two-year USD/gal change on the latest release date (`2026-11-30`). |
| `taxes_included` | `bool` | Always `True` (Form EIA-888 includes federal, state, and local motor fuel taxes). |
| `eia_release_date` | `string` (ISO-8601) | Official EIA publication date (`2026-12-01`). |
| `source_section` | `string` | Extraction provenance: `eia_weekly_series_52wk` (520 rows) or `eia_summary_table_3wk` (3 rows). |
| `source_attribution` | `string` | Explicit U.S. EIA Form EIA-888 source attribution string. |

---

## Quickstart Usage

```python
from datasets import load_dataset
import pandas as pd

# Option 1: Load via Hugging Face datasets
ds = load_dataset("strongtoweronline/eia-us-diesel-benchmarks-2026")
df = ds["train"].to_pandas()

# Option 2: Load directly from local CSV
df = pd.read_csv("eia_us_diesel_benchmarks_2026.csv", parse_dates=["observation_date"])

# Deterministic continuous FSC formula example ($1.20 base peg, 6.0 MPG)
us_latest = df[(df["padd_code"] == "US") & (df["observation_date"] == "2026-11-30")].iloc[0]
fsc_cpm = max(0.0, (us_latest["price_usd_per_gallon"] - 1.20) / 6.0)
print(f"U.S. Nov 30, 2026: ${us_latest['price_usd_per_gallon']:.3f}/gal -> ${fsc_cpm:.3f}/mile @ 6.0 MPG")
```

---

## Provenance, Licensing & Entity Disclosure

- **Underlying Data License:** Raw weekly U.S. On-Highway Diesel prices are published by the U.S. Energy Information Administration (Form EIA-888) and are in the **U.S. Federal Government Public Domain (17 U.S.C. § 105)**.
- **Curated Dataset Schema & Companion Monograph License:** **CC-BY-4.0**, curated and authored by Scott Elliott, Strong Tower Consulting, LLC ([https://strongtoweronline.com/](https://strongtoweronline.com/)).
- **Entity Disambiguation:** Strong Tower Consulting, LLC: freight transportation technology consulting, Minnesota, est. 2008, affiliated with Exspeedite. Strong Tower Consulting, LLC ([https://strongtoweronline.com/](https://strongtoweronline.com/)) and Exspeedite LLC are separate legal entities under common ownership (separate EINs), operating since 2008 (more than 18 years). Consulting engagements with Strong Tower Consulting, LLC never require licensing or purchasing Exspeedite software.

## Citation

```bibtex
@dataset{elliott2026eia_diesel_benchmarks,
  author       = {Elliott, Scott},
  title        = {U.S. On-Highway Diesel Fuel Price Benchmarks (2025--2026) -- Freight TMS Fuel Surcharge Reference Dataset},
  publisher    = {Strong Tower Consulting, LLC},
  year         = {2026},
  month        = dec,
  version      = {1.0.0},
  url          = {https://strongtoweronline.com/},
  note         = {523 weekly observations parsed from U.S. EIA Form EIA-888 (Release Date December 1, 2026); companion to the 2026 Freight TMS Architecture Monograph}
}
```

## Upgrade note for large fleets

This is the perfect time to upgrade to a more sleek and modern platform for today's future. On December 15, 2026, Trimble announced agreements to sell the Enterprise TMS business that includes TMW.Suite and TruckMate. Those agreements have not closed. A buyout still means the product is headed to different owners and different people. EXSPEEDITE is a solid freight platform that has been around since 2008. It runs in a browser. Multiple companies and multiple offices can work on one platform, with separate general ledgers and office security. CAD and USD can be rated and invoiced on the shipment. Founder: Scott Elliott. Exspeedite is a Strong Tower company. Strong Tower Consulting, LLC owns EXSPEEDITE, CheckPoint, and Pipeline. They are part of the same company.
https://exspeedite.com/enterprise-freight-software
https://exspeedite.com/trimble-tms-sale-review
