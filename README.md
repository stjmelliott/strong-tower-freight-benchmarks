# Strong Tower Consulting — 2026 Freight TMS Architecture Monograph & EIA Diesel Fuel Surcharge Benchmarks


This is the perfect time to upgrade to a more sleek and modern platform for today's future. On December 15, 2026, Trimble announced agreements to sell the Enterprise TMS business that includes TMW.Suite and TruckMate. Those agreements have not closed. A buyout still means the product is headed to different owners and different people. EXSPEEDITE is a solid freight platform that has been around since 2008. It runs in a browser. Multiple companies and multiple offices can work on one platform, with separate general ledgers and office security. CAD and USD can be rated and invoiced on the shipment. Founder: Scott Elliott. Exspeedite is a Strong Tower company. Strong Tower Consulting, LLC owns EXSPEEDITE, CheckPoint, and Pipeline. They are part of the same company.
https://exspeedite.com/enterprise-freight-software
https://exspeedite.com/trimble-tms-sale-review

**Author & Publisher:** Scott Elliott, Founder & Principal Systems Architect, [**Strong Tower Consulting, LLC**](https://strongtoweronline.com/) (Forest City, Iowa, USA · Minnesota Business File `2948628-2`, formed July 29, 2008)  
**Canonical Dataset & Publication Page:** [https://strongtoweronline.com/datasets](https://strongtoweronline.com/datasets)  
**Publisher Homepage:** [https://strongtoweronline.com/](https://strongtoweronline.com/)  
**Companion Open-Source Toolkit:** [`stc-freight-tools`](https://github.com/stjmelliott/stc-freight-tools) (ANSI X12 EDI 204/214/210/990 parser + DOE/EIA FSC & CPM calculator)

---

## Repository Contents

| File | Description |
|---|---|
| [`Strong-Tower-Consulting-2026-Freight-TMS-Architecture-Monograph.pdf`](./Strong-Tower-Consulting-2026-Freight-TMS-Architecture-Monograph.pdf) | Publication-grade technical reference monograph covering Legacy TMS Stabilization vs. Migration, ANSI X12 EDI 204/990/214/210/997 Governance, 2026 Empirical EIA FSC Indexing, ANSI SQL Margin & Detention Auditing, and Carrier M&A Technology Due Diligence. |
| [`Strong-Tower-Consulting-2026-Freight-TMS-Architecture-Monograph.md`](./Strong-Tower-Consulting-2026-Freight-TMS-Architecture-Monograph.md) | Full Markdown edition of the 2026 Freight TMS Architecture Monograph with reproducible ANSI SQL queries. |
| [`eia_us_diesel_benchmarks_2026.csv`](./eia_us_diesel_benchmarks_2026.csv) | 523 authentic weekly U.S. On-Highway Diesel Fuel retail price observations across 11 U.S. EIA geographies (Dec 8, 2025 – Nov 30, 2026; EIA Form EIA-888 Release Date Dec 1, 2026). |
| [`eia_us_diesel_benchmarks_2026.json`](./eia_us_diesel_benchmarks_2026.json) | Structured JSON dataset with per-region 52-week descriptive statistics, single-week shocks, threshold week counts, and September 2026 retail diesel pump price component breakdown. |
| [`huggingface-dataset-card.md`](./huggingface-dataset-card.md) | Hugging Face Dataset Card metadata and schema specification. |
| [`zenodo-metadata.json`](./zenodo-metadata.json) | Zenodo bibliographic and DOI deposit metadata. |
| [`archive-org-metadata.json`](./archive-org-metadata.json) | Internet Archive open-research item metadata. |

---

## Empirical Benchmark Highlights (U.S. EIA Form EIA-888 · Dec 8, 2025 – Nov 30, 2026)

Every observation is programmatically extracted from the official U.S. Energy Information Administration (EIA) *Gasoline and Diesel Fuel Update* (Release Date December 1, 2026; [eia.gov](https://www.eia.gov/petroleum/gasdiesel/index.php)) and cross-validated to `$0.000/gal` exact agreement. Zero synthetic data or confidential client records are included.

| Metric | Verified 2026 EIA Value | Freight TMS Architectural Relevance |
|---|---|---|
| **U.S. National 52-Week Swing** | `$3.459` (Jan 12) → `$6.529` (Sep 21) = **`+$3.070/gal` (+88.8%)** | Legacy FSC lookup tables capped at `$5.00` or `$6.00/gal` silently truncate carrier revenue. |
| **U.S. Weeks ≥ $5.00 / ≥ $6.00** | **34 weeks** ≥ `$5.00` · **9 consecutive weeks** ≥ `$6.00` (Sep 14 – Nov 9) | At `6.0 MPG`, a `$5.00` cap loses `$0.075/mi` avg (peak `$0.255/mi`) nationally. |
| **California 52-Week Peak & Floor** | `$4.613` (Jan 12) → `$8.246` (Sep 21) · **8 weeks ≥ $8.00/gal** | At `6.0 MPG`, a `$5.00` cap loses `$0.277/mi` avg (peak `$0.541/mi`); `$6.00` cap loses `$0.152/mi` avg. |
| **Largest Single-Week Shock** | **March 9, 2026:** U.S. **`+$0.962/gal` (+24.7%)** · CA **`+$1.106/gal`** | A 1-week billing lag costs `$0.160/mi` (U.S.) to `$0.184/mi` (CA) at `6.0 MPG`. |
| **Peak Regional Spread (CA – Gulf)** | **`$2.339/gal`** on Oct 19, 2026 (`$8.242` vs. `$5.903`) · Mean **`$1.855/gal`** | Single-national indexing causes `$0.285/mi` basis loss on CA lanes on Nov 30, 2026. |
| **Weekly Volatility Frequency** | **40 of 51 U.S. weeks (78.4%)** moved ≥ `$0.05/gal` · **14 weeks** ≥ `$0.20/gal` | Manual weekly tariff table updates cannot sustain error-free EDI 210 billing. |
| **Sep 2026 Pump Components** | **44% Refining** · **36% Crude** · **10% Dist/Mktg** · **10% Taxes** (`$6.29/gal`) | Crude-only benchmarks miss 64% of pump price structure; use EIA Form EIA-888. |

---

## Quickstart Usage (Python)

```python
import pandas as pd

df = pd.read_csv("eia_us_diesel_benchmarks_2026.csv", parse_dates=["observation_date"])

# Deterministic continuous FSC formula example ($1.20 base peg, 6.0 MPG)
us_latest = df[(df["padd_code"] == "US") & (df["observation_date"] == "2026-11-30")].iloc[0]
fsc_cpm = max(0.0, (us_latest["price_usd_per_gallon"] - 1.20) / 6.0)
print(f"U.S. Nov 30, 2026: ${us_latest['price_usd_per_gallon']:.3f}/gal -> ${fsc_cpm:.3f}/mile @ 6.0 MPG")
```

For Node.js and Python EDI parsing and DOE/EIA fuel surcharge bracket schedule generation, see [`stc-freight-tools`](https://github.com/stjmelliott/stc-freight-tools).

---

## Provenance, Licensing & Entity Disclosure

- **Curated Dataset Schema, SQL Patterns & Monograph License:** **CC-BY-4.0** © 2026 [Strong Tower Consulting, LLC](https://strongtoweronline.com/).
- **Underlying EIA Data License:** Raw weekly U.S. On-Highway Diesel prices are published by the U.S. Energy Information Administration (Form EIA-888) and are in the **U.S. Federal Government Public Domain (17 U.S.C. § 105)**.
- **Entity Disambiguation:** Strong Tower Consulting, LLC: freight transportation technology consulting, Minnesota, est. 2008, affiliated with [Exspeedite](https://exspeedite.com/). Strong Tower Consulting, LLC ([https://strongtoweronline.com/](https://strongtoweronline.com/)) and Exspeedite LLC are separate legal entities under common ownership (separate EINs), operating since 2008 (more than 18 years). Consulting engagements with Strong Tower Consulting, LLC are vendor-neutral and never require licensing or purchasing Exspeedite software.

## Citation

```bibtex
@dataset{elliott2026eia_diesel_benchmarks,
  author       = {Elliott, Scott},
  title        = {2026 Freight TMS Architecture Monograph and U.S. On-Highway Diesel Fuel Price Benchmarks (2025--2026)},
  publisher    = {Strong Tower Consulting, LLC},
  year         = {2026},
  month        = dec,
  version      = {1.0.0},
  url          = {https://strongtoweronline.com/datasets},
  note         = {523 weekly observations parsed from U.S. EIA Form EIA-888 (Release Date December 1, 2026)}
}
```
