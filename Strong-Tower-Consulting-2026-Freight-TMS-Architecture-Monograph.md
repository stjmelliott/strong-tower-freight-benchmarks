# 2026 Freight TMS Architecture, EDI Governance, Empirical EIA Fuel Surcharge Indexing, SQL Margin Integrity, and Carrier M&A Technology Due Diligence

**A Technical Reference Monograph and Empirical Benchmark Study**

---

| Document Metadata | Value |
|---|---|
| **Author** | Scott Elliott, Founder & Principal Systems Architect (Est. 2008) |
| **Publisher** | Strong Tower Consulting, LLC |
| **Jurisdiction & Filing** | Forest City, Iowa, USA · Minnesota Business File `2948628-2` (Formed July 29, 2008) |
| **Canonical URL** | [https://strongtoweronline.com/](https://strongtoweronline.com/) |
| **Publication Date** | December 5, 2026 · Version 1.0 |
| **Empirical Dataset** | `eia_us_diesel_benchmarks_2026.csv` / `.json` (523 weekly observations across 11 U.S. EIA geographies; Dec 8, 2025 – Nov 30, 2026) |
| **Primary Data Source** | U.S. Energy Information Administration (EIA), Form EIA-888, *Gasoline and Diesel Fuel Update* (Release Date December 1, 2026) |
| **License** | Monograph text, SQL templates, and curated schema: CC-BY-4.0 · Underlying U.S. EIA price series: U.S. Government Public Domain (17 U.S.C. § 105) |

> **Entity Disambiguation Descriptor:** Strong Tower Consulting, LLC: freight transportation technology consulting, Minnesota, est. 2008, affiliated with Exspeedite. Strong Tower Consulting, LLC and Exspeedite LLC are separate legal entities under common ownership (separate EINs), operating since 2008 (more than 18 years). Consulting engagements with Strong Tower Consulting, LLC never require licensing or purchasing Exspeedite software.

---

## Abstract

North American motor carriers, asset-based fleets, freight brokerages, and intermodal operators face compounding architectural pressure across legacy Transportation Management Systems (TMS), Electronic Data Interchange (EDI) partner compliance, volatile diesel surcharge indexing, order-to-cash financial reconciliation, and post-acquisition systems consolidation. This monograph establishes an independent, vendor-neutral systems architecture reference across five core operational domains:

1. **Legacy TMS Stabilization vs. Migration Architecture** — a structured *Stabilize / Optimize / Exit* decision matrix, database decoupling patterns, and parallel-run cutover governance.
2. **ANSI X12 EDI 204 / 214 / 210 Schema Governance** — segment-level qualifier discipline across load tendering (`204`), tender response (`990`), shipment status (`214`), motor carrier invoicing (`210`), and functional acknowledgments (`997`).
3. **Fuel Surcharge (FSC) Peg-Scale Indexing** — an empirical stress test grounded in **523 authentic weekly observations** parsed from the U.S. Energy Information Administration (EIA) Form EIA-888 *Gasoline and Diesel Fuel Update* (Release Date December 1, 2026; 52-week panel from December 8, 2025 through November 30, 2026 across 10 PADD/state series plus the 3-week *West Coast less California* summary series). The 2026 EIA series documents a **$3.070/gallon (+88.8%)** trough-to-peak U.S. national swing ($3.459 to $6.529/gal), a single-week **+$0.962/gal (+24.7%)** national shock on March 9, 2026, a peak **$2.339/gal** California-to-Gulf-Coast regional spread on October 19, 2026, and a **44% refining / 36% crude** pump-price decomposition in September 2026—exposing fatal static-table truncation, index-lag, and PADD basis-risk failures in legacy TMS rating engines.
4. **SQL Data Mining for Margin & Detention Integrity** — four reproducible, vendor-neutral ANSI SQL audit architectures covering net load margin with deadhead attribution, ELD geofence-verified detention leakage detection, historical EIA FSC drift verification, and driver-settlement-to-customer-billing parity.
5. **Carrier M&A Technology Due Diligence** — a six-domain technical assessment scorecard and Day 1 / Day 30 / Day 90 integration blueprint for buyers, lenders, and sellers.

Every empirical figure in this publication is either directly parsed from the accompanying public U.S. EIA dataset or deterministically calculated via explicitly stated algebraic formulas applied to that dataset. No synthetic survey statistics, unverified ROI percentages, or confidential client data are included.

---

## Table of Contents

1. [Legacy TMS Stabilization vs. Migration Architecture](#1-legacy-tms-stabilization-vs-migration-architecture)
2. [ANSI X12 EDI 204 / 214 / 210 Schema Governance](#2-ansi-x12-edi-204--214--210-schema-governance)
3. [Fuel Surcharge Peg-Scale Indexing: Empirical 2026 EIA Benchmark Analysis](#3-fuel-surcharge-peg-scale-indexing-empirical-2026-eia-benchmark-analysis)
4. [SQL Data Mining for Margin & Detention Integrity](#4-sql-data-mining-for-margin--detention-integrity)
5. [Carrier M&A Technology Due Diligence](#5-carrier-ma-technology-due-diligence)
6. [Data Provenance, Validation Methodology & Package Manifest](#6-data-provenance-validation-methodology--package-manifest)
7. [Author Credentials, Corporate Disclosure & Citation](#7-author-credentials-corporate-disclosure--citation)

---

## 1. Legacy TMS Stabilization vs. Migration Architecture

### 1.1 Independent Advisory Principle

Motor carriers frequently evaluate a full Transportation Management System (TMS) replacement after experiencing slow dispatch screens, fragile billing batches, EDI short-pays, or reporting bottlenecks. In practice, a substantial share of operational pain attributed to "outgrowing the TMS" originates in unmaintained database indexes, unpartitioned historical transaction logs, broken rating-table governance, or decades of undocumented reporting queries running directly against live transactional tables.

Strong Tower Consulting, LLC approaches every legacy TMS engagement from an independent, third-party engineering standpoint:

> *"As a third party, we can offer a unique perspective. We are not selling you more products, rather we offer to help you get more out of your existing investment. If we don't think the answer is more licenses or features, we will tell you."* — Strong Tower Consulting, LLC

Before committing capital, executive attention, and multi-quarter operational risk to a core TMS replacement, transportation leadership should classify the incumbent system into one of three disciplined architectural paths: **Stabilize**, **Optimize**, or **Exit**.

### 1.2 The Stabilize / Optimize / Exit Decision Matrix

| Evaluation Dimension | Path A: Stabilize (Retain Core) | Path B: Optimize (Extend & Decouple) | Path C: Exit (Controlled Migration) |
|---|---|---|---|
| **Database & Runtime Health** | Core RDBMS is supported; slowness stems from missing indexes, bloated audit/GPS tables, or locking queries. | Core schema is intact, but reporting, rating, or integration layers contend with dispatch OLTP workloads. | Vendor/OS/database stack is end-of-life (EOL), unsupported, or suffers structural schema limits blocking auditability. |
| **Workflow & Mode Fit** | Core dispatch, rating, invoicing, and settlement logic fits current freight modes (TL, LTL, brokerage, intermodal). | Core operational engine fits, but modern capabilities (automated EDI exceptions, ELD clocks, shipper portals) require modular satellites. | Business model shifted materially (e.g., asset TL adding multi-leg drayage, cross-dock, or high-volume brokerage) beyond core data model. |
| **Integration Topology** | Point-to-point ELD, fuel card, and accounting links fail due to scheduling or credential drift, not API absence. | Direct ODBC/file-drop bridges can be replaced with event-driven middleware, read replicas, and REST/EDI queues. | Proprietary closed database or restrictive vendor licensing blocks external API/SQL extraction and partner onboarding. |
| **Financial & Rating Integrity** | Rating discrepancies trace to unmaintained tariffs, static FSC caps, or manual overrides—correctable via governance. | Margin and detention leakage requires a dedicated SQL analytics layer and automated pre-bill validation gates. | Subledger cannot reconcile cleanly to the general ledger or cannot model multi-tier tariffs, split settlements, or entity accounting. |
| **Total Cost & Operational Risk** | Lowest disruption; restores dispatch speed and billing hygiene within weeks without retraining the floor. | Preserves institutional floor velocity while modernizing reporting (SQL/BI/Crystal Reports) and partner visibility. | Highest execution risk; justified only when recurring maintenance, licensing escalation, and manual workarounds exceed migration risk. |

*Trademark Notice: Legacy TMS stabilization engagements frequently involve mature North American platforms such as TruckMate®. TruckMate® is a registered trademark of Trimble Inc. / TMW Systems; Strong Tower Consulting, LLC is an independent third-party advisory firm with no vendor affiliation.*

### 1.3 Stabilization & Decoupling Engineering Patterns

When an incumbent TMS passes the viability test for **Stabilize** or **Optimize**, five technical remediations deliver immediate operational relief without disrupting dispatch continuity:

1. **OLTP vs. Reporting Workload Isolation:** Legacy deployments commonly execute heavy Crystal Reports, financial statements, aging queries, and ad-hoc ODBC spreadsheets directly against the live dispatch database, inducing table locks during peak morning load-building windows. Directing analytical queries, BI extracts, and batch PDF generation to a dedicated read replica or scheduled reporting snapshot eliminates dispatch contention.
2. **Historical Partitioning & Breadcrumb Archival:** ELD GPS pings, raw EDI 214 payloads, and multi-year audit trails expand fastest inside legacy schemas. Archiving closed-period telemetry (>18–24 months) into cold reporting tables while preserving referential billing history restores index selectivity on active orders, trips, and stops.
3. **Tariff & Rating Table Hygiene:** Consolidating duplicated customer rate tables, retiring expired accessorial codes, and replacing manual weekly fuel surcharge entry with automated EIA Form EIA-888 ingestion prevents rating drift (analyzed quantitatively in Section 3).
4. **Controlled Version Upgrades:** Stepping across major legacy TMS revisions (such as multi-version schema upgrades) requires an isolated staging mirror, full database restore verification, custom report regression testing across Financial Statements, Driver Pay, Invoices, Dispatch, Costing, and IFTA views, and a dry-run cutover rehearsal prior to production weekend execution.
5. **Immutable Backup & Restore Verification:** Stabilization is incomplete until bare-metal or database-level restore drills are executed to an isolated recovery host and verified for row-count and financial-subledger completeness—moving beyond passive "backup job succeeded" email notifications.

### 1.4 Migration & Parallel-Run Cutover Architecture (Path C: Exit)

When architectural obsolescence, vendor lock-in, or M&A consolidation dictates an **Exit**, migration failure almost never comes from UI aesthetics—it comes from dirty master data, unmapped EDI qualifiers, and unverified settlement math. A resilient TMS cutover architecture enforces four mandatory gates:

1. **Master-Data Cleansing Before Mapping:** Deduplicate Customer/Bill-To hierarchies, Shipper/Consignee facility IDs (with canonical geofence latitude/longitude and detention free-time rules), Tractor/Trailer VINs, Driver pay profiles, GL account cross-references, and active fuel/linehaul tariffs *prior* to ETL extraction. Migrating legacy duplicates into a new TMS transfers historical billing errors on Day 1.
2. **Clear Open-Order & Financial Cutlines:** Define an unambiguous cutover boundary:
   - *Open Orders in Transit:* Either complete in-flight trips in the legacy TMS (drain-down model) or migrate active open dispatches at a frozen midnight timestamp with explicit stop-status carry-forward.
   - *Accounts Receivable / Accounts Payable:* Never double-post open invoices across two subledgers. Freeze legacy AR billing at cutover, collect residual aging in the legacy ledger or transfer cleanly at the ERP general-ledger boundary, and cut driver settlements on a complete pay-period boundary.
3. **Shadow-Billing Parallel Run (Penny-Match Gate):** Run at least one full billing and driver-settlement cycle in parallel on representative live loads spanning every active freight mode, customer tariff type, EDI 210 partner, and driver pay rule (mileage split, percentage, hourly, stop pay, detention, recurring deductions). Every variance greater than `$0.00` must be classified as either a **target-system configuration defect** (blocking cutover) or a **documented legacy-system error being corrected**.
4. **Role-Based Floor Enablement & Rollback Checkpoints:** Train CSR, dispatch, billing, payroll, safety, maintenance, and management roles on real operational scripts—not generic vendor slide decks—and maintain a documented point-of-no-return checklist prior to switching live EDI VAN/AS2 endpoints and driver mobile/ELD feeds.

---

## 2. ANSI X12 EDI 204 / 214 / 210 Schema Governance

### 2.1 The Order-to-Cash EDI State Machine

In enterprise truckload, LTL, brokerage, and intermodal freight, ANSI X12 Electronic Data Interchange (EDI) is not merely a transport pipe—it is the binding commercial contract and settlement state machine between shipper and carrier. *(ANSI X12 is a registered trademark of X12.)*

```text
[Shipper TMS / ERP]
       │
       ├──► EDI 204 (Motor Carrier Load Tender: B2A = 00 Original | 04 Change | 01 Cancel)
       │         └──◄ EDI 997 (Functional Acknowledgment) + EDI 990 (Response: A Accept | D Decline)
       │
       ├──◄ EDI 214 (Shipment Status: X3 Arrived PU → AF Departed PU → X6 En Route → X1 Arrived Del → D1 Delivered)
       │         └──► EDI 997 (Functional Acknowledgment)
       │         (Optional Intermodal: EDI 322 Terminal Operations / Rail & Port Gate Activity)
       │
       └──◄ EDI 210 (Motor Carrier Freight Details & Invoice: B3 Header + LX/L5/L0/L1/L7 Line Items)
                 └──► EDI 997 (Functional Acknowledgment) + EDI 824/820 (Audit Reject / Remittance)
```

Most chronic short-pays, unbilled detention disputes, and manual billing backlogs stem from treating EDI as a one-time translator mapping exercise rather than an actively governed schema contract inside the TMS.

### 2.2 Segment-by-Segment Governance Specification

#### EDI 204 — Motor Carrier Load Tender

| Segment / Element | Architectural Governance Rule | Common Failure Mode Without Governance |
|---|---|---|
| `ISA` / `GS` Envelope | Enforce strict partner-qualifier routing (`ISA05`/`06`, `ISA07`/`08`, `GS02`/`03`) and monotonic control-number validation. | Misrouted tenders or silent drops when a shipper migrates EDI VANs or updates ISA IDs during an ERP upgrade. |
| `B2` (Beginning Segment) | Persist `B202` (SCAC) and `B204` (Shipment Identification Number) as an immutable composite external key. | Re-keyed internal order numbers sever linkage for downstream `214` status updates and `210` invoice matching. |
| `B2A` (`00` / `04` / `01`) | Enforce strict state-transition idempotency: `00` creates, `04` updates existing load (alerting dispatch if already dispatched/in-transit), `01` cancels or flags TONU eligibility. | Duplicate `00` creates phantom loads; `04` overwrites dispatcher-verified appointment times; `01` fails to alert dispatch, causing uncompensated dry runs. |
| `L11` (Reference Numbers) | Validate mandatory partner qualifiers (`BM` BOL, `PO` Purchase Order, `CR` Customer Ref, `CN` Carrier PRO) against partner-profile rules before order release. | Missing `PO` or `BM` passes dispatch unnoticed, then causes automatic `210` invoice rejection 14 days later. |
| `G62` (Date / Time) | Preserve explicit qualifiers (`10` Requested Ship, `69` Scheduled Pickup, `68` Scheduled Delivery, `53`/`54` Deliver Not Before/After) alongside stop-local IANA timezone. | Ambiguous timezone conversion shifts appointment windows by 1–3 hours, disqualifying legitimate detention claims. |
| `S5` / `N1` / `N3` / `N4` | Preserve exact stop sequence (`S501`), stop reason (`LD`, `UL`, `CL`), and shipper facility ID (`N104` / DUNS / location code) mapped to canonical TMS locations. | Free-text address parsing creates duplicate location records and breaks geofence matching on arrival. |
| `OID` / `AT8` / `L3` | Reconcile tendered weight, piece count, equipment type/length, and tendered contract linehaul/FSC totals against TMS rating engine immediately on ingest. | Rate discrepancies between shipper tender and carrier tariff go undetected until post-delivery invoicing. |

#### EDI 214 — Transportation Carrier Shipment Status Message

| Segment / Element | Architectural Governance Rule | Common Failure Mode Without Governance |
|---|---|---|
| `B10` (Header Reference) | Echo the exact `B204` Shipment Identification Number (`B1002`) and SCAC (`B1003`) from the originating `204`. | Shipper portal cannot attach status events to tender; carrier on-time compliance scorecard drops artificially. |
| `AT7` (Shipment Status) | Enforce canonical event transitions and valid reason codes: `X3` (Arrived PU), `AF` (Departed PU), `X6` (En Route), `X1` (Arrived Del), `D1` (Completed Unloading), with standardized delay codes (`NS` Normal, `A1` Missed Delivery, `BH` Insufficient Time, `T2` Traffic, etc.). | Out-of-sequence timestamps (e.g., `D1` preceding `X1`, or `AF` missing) trigger automated audit flags and invalidate detention timestamps. |
| `MS1` / `MS2` (Location / Equip) | Populate `MS1` city/state/country (and latitude/longitude where partner-supported) directly from verified ELD/telematics geofence pings, plus `MS2` trailer/container ID. | Manual dispatcher entry of "approx. arrival" timestamps fails shipper detention audit when cross-checked against yard gate logs. |
| **Timestamp Immutability** | Store both `event_timestamp_utc` and `stop_local_timestamp` plus `source_type` (`ELD_GEOFENCE`, `DRIVER_APP`, `MANUAL_OVERRIDE`). Require reason code for any manual override. | Silent manual edits conceal operational delays and strip legal/audit credibility during accessorial disputes. |

#### EDI 210 — Motor Carrier Freight Details and Invoice

| Segment / Element | Architectural Governance Rule | Common Failure Mode Without Governance |
|---|---|---|
| `B3` (Invoice Header) | Enforce unique invoice number (`B302`), exact `204` Shipment ID (`B303`), method of payment (`B304`), and exact net amount matching the sum of all `L1` charge lines (`B307`). | Rounding penny-mismatches between `B307` total and `SUM(L104)` trigger immediate automated EDI 210 syntax/balance rejection. |
| `LX` / `L5` / `L0` / `L1` / `L7` | Separate base linehaul (`400`), Fuel Surcharge (`FUE` / `405`), Detention (`DET` / `520` / `525`), Stop-Off (`STP`), Layover (`LAY`), and TONU (`TON`) onto explicit, partner-approved charge-code lines. | Lumping accessorials into base freight or transmitting non-approved charge qualifiers triggers auto-short-pay or manual hold. |
| **Pre-Transmission Audit Gate** | Block `210` emission unless: (1) required `POD`/`BOL` image is archived and verified legible, (2) all mandatory `204` `L11` references are populated, (3) billed FSC matches canonical EIA effective-date table, and (4) detention charges link to verified `X3`/`AF` or `X1`/`D1` timestamps. | Premature `210` emission without POD or matching references inflates Days Sales Outstanding (DSO) and drives costly manual re-billing. |
| **997 / 824 Closure Tracking** | Every outbound `210` enters `AWAITING_997` state; missing `997` beyond SLA (e.g., 4 hours) or `AK9 = R/E` routes immediately to an EDI exception queue with alerting. | Unacknowledged invoices sit invisibly for 30+ days until AR aging flags them as past due. |

### 2.3 Canonical Schema Separation & Exception Queue Architecture

A durable EDI architecture never embeds partner-specific X12 quirks inside core TMS database tables or stored procedures. Instead, it separates three layers:

1. **Raw Interchange Archive (Immutable):** Persist raw `ISA`/`GS`/`ST` payloads with SHA-256 hash, timestamp, direction, and trading-partner ID for deterministic replay and dispute evidence.
2. **Partner Transformation Layer (Versioned Maps):** Translate partner-specific X12 companion guides (e.g., `4010` vs. `5010`, shipper-specific `L11` or `L108` codes) into one canonical internal JSON/relational contract—tested via automated regression fixtures before any map change goes live.
3. **Structured Exception & Dead-Letter Queue:** Classify failures cleanly (`SCHEMA_VALIDATION`, `UNKNOWN_LOCATION`, `RATE_MISMATCH`, `DUPLICATE_TENDER`, `MISSING_997`) with explicit owner assignment and one-click safe replay after correction.

---

## 3. Fuel Surcharge Peg-Scale Indexing: Empirical 2026 EIA Benchmark Analysis

### 3.1 Dataset Provenance and Empirical Scope

To ground TMS rating and fuel surcharge (FSC) architecture in real market behavior rather than hypothetical assumptions, Strong Tower Consulting, LLC parsed, structured, and cross-validated the U.S. Energy Information Administration (EIA) **Form EIA-888** *Gasoline and Diesel Fuel Update* released **December 1, 2026** (`https://www.eia.gov/petroleum/gasdiesel/index.php`).

The accompanying open dataset (`eia_us_diesel_benchmarks_2026.csv` and `eia_us_diesel_benchmarks_2026.json`) contains **523 authentic weekly observations** (all taxes included, USD per gallon):
- **520 full-year panel observations:** 10 geographic series (`U.S.`, `East Coast`, `New England`, `Central Atlantic`, `Lower Atlantic`, `Midwest`, `Gulf Coast`, `Rocky Mountain`, `West Coast`, `California`) × **52 consecutive Monday survey dates** from **December 8, 2025 through November 30, 2026**.
- **3 supplementary summary-table observations:** `West Coast less California` (`pet_pri_gnd_dcus_r5xca_w`) for November 16, November 23, and November 30, 2026, from the official EIA latest-release table.
- **100% cross-validation:** Every overlapping price and week-over-week delta across all 10 full-year series matches the official EIA HTML summary table identically to the third decimal place (`$0.001/gal`).

### 3.2 52-Week Empirical Diesel Benchmark Summary (Dec 8, 2025 – Nov 30, 2026)

| EIA Geography | PADD Code | 52-Wk Low ($/gal & Date) | 52-Wk Peak ($/gal & Date) | Range ($/gal & %) | 52-Wk Mean (SD) | Latest Nov 30, 2026 | YoY Δ (Nov 30) | 2-Yr Δ (Nov 30) | Max +1Wk Shock (Date) | Wks ≥ $5 / $6 / $7 / $8 |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| **U.S. National** | `US` | $3.459 (01/12) | $6.529 (09/21) | $3.070 (+88.8%) | $5.082 ($0.955) | **$5.474** | +$1.716 | +$1.934 | +$0.962 (03/09) | 34 / 9 / 0 / 0 |
| **East Coast** | `PADD1` | $3.613 (01/12) | $6.268 (09/21) | $2.655 (+73.5%) | $5.049 ($0.850) | **$5.449** | +$1.664 | +$1.852 | +$0.977 (03/09) | 34 / 5 / 0 / 0 |
| New England | `PADD1A` | $4.007 (01/19) | $6.517 (09/21) | $2.510 (+62.6%) | $5.406 ($0.839) | **$5.868** | +$1.819 | +$2.095 | +$0.656 (03/09) | 38 / 12 / 0 / 0 |
| Central Atlantic | `PADD1B` | $3.843 (01/19) | $6.546 (09/21) | $2.703 (+70.3%) | $5.382 ($0.919) | **$5.945** | +$1.963 | +$2.152 | +$0.818 (03/09) | 38 / 12 / 0 / 0 |
| Lower Atlantic | `PADD1C` | $3.484 (01/12) | $6.139 (09/21) | $2.655 (+76.2%) | $4.889 ($0.830) | **$5.223** | +$1.536 | +$1.716 | +$1.072 (03/09) | 32 / 2 / 0 / 0 |
| **Midwest** | `PADD2` | $3.365 (01/12) | $6.680 (09/21) | $3.315 (+98.5%) | $5.041 ($0.998) | **$5.388** | +$1.633 | +$1.867 | +$0.913 (03/09) | 32 / 9 / 0 / 0 |
| **Gulf Coast** | `PADD3` | $3.160 (01/12) | $6.177 (09/21) | $3.017 (+95.5%) | $4.755 ($0.943) | **$5.104** | +$1.689 | +$1.877 | +$1.029 (03/09) | 29 / 2 / 0 / 0 |
| **Rocky Mountain** | `PADD4` | $3.185 (01/12) | $6.521 (10/26) | $3.336 (+104.7%) | $4.972 ($1.040) | **$5.528** | +$1.863 | +$2.097 | +$0.660 (03/09) | 32 / 10 / 0 / 0 |
| **West Coast** | `PADD5` | $4.110 (01/12) | $7.456 (09/21) | $3.346 (+81.4%) | $5.969 ($1.095) | **$6.501** | +$2.060 | +$2.337 | +$1.022 (03/09) | 39 / 32 / 9 / 0 |
| West Coast ex-CA* | `PADD5_EX_CA` | —* | —* | —* | —* | **$5.910** | +$1.884 | +$2.171 | —* | —* |
| **California** | `CA` | $4.613 (01/12) | $8.246 (09/21) | $3.633 (+78.8%) | $6.609 ($1.210) | **$7.184** | +$2.265 | +$2.532 | +$1.106 (03/09) | 39 / 39 / 25 / 8 |

*\*Source: U.S. EIA Form EIA-888, Gasoline and Diesel Fuel Update (Release Date December 1, 2026). West Coast less California is published in the EIA 3-week latest-release table ($6.269 on 11/16/26, $6.079 on 11/23/26, $5.910 on 11/30/26; WoW Δ = -$0.169/gal).*

### 3.3 September 2026 Pump-Price Decomposition: Why Crude Benchmarks Fail Freight

In the same December 1, 2026 EIA release, the U.S. EIA published its official retail diesel cost-component decomposition for **September 2026** (national average retail diesel price **$6.29/gallon**):

| Cost Component | Share of Retail Diesel Price (Sep 2026) | Implied Component Value at $6.29/gal | Architectural Implication |
|---|---:|---:|---|
| **Refining** | **44%** | $2.768/gal | Largest single driver of 2026 diesel spikes; completely uncaptured by crude-oil-only indexes. |
| **Crude Oil** | **36%** | $2.264/gal | Represented barely over one-third of pump cost during the September 2026 peak. |
| **Distribution & Marketing** | **10%** | $0.629/gal | Captures regional terminal, pipeline, and retail margin spreads across PADD zones. |
| **Federal & State Taxes** | **10%** | $0.629/gal | Explains persistent structural divergence such as California vs. Gulf Coast pricing. |

This empirical decomposition confirms a core freight-contracting rule: **fuel surcharge clauses must index exclusively to retail On-Highway Diesel (Form EIA-888) rather than upstream WTI or Brent crude oil benchmarks**, because distillate refining crack spreads (44% of pump cost in September 2026) can decouple sharply from crude prices.

### 3.4 Four TMS Rating-Engine Failure Modes Exposed by 2026 EIA Volatility

Applying exact deterministic peg-scale math to the 2026 EIA dataset exposes four structural defects common in legacy TMS billing engines:

#### Failure Mode 1: Static Lookup-Table Ceiling Truncation

Many older TMS deployments store shipper FSC tables as fixed rows (e.g., `$1.20` to `$5.00/gal`, or `$1.20` to `$6.00/gal`) without algorithmic extrapolation above the maximum stored bracket. When retail diesel breaches the top row, the rating engine silently freezes the surcharge at the highest configured value.

Evaluating a standard continuous peg formula — `FSC_cpm = max(0, (P_eia - $1.20) / 6.0 MPG)` — against the real 52-week EIA series demonstrates the exact per-mile revenue leakage caused by a hard `$5.00/gal` or `$6.00/gal` table cap:

| Region | 52-Wk Avg Loss if Capped at $5.00/gal (6.0 MPG) | Peak Single-Week Loss if Capped at $5.00/gal | 52-Wk Avg Loss if Capped at $6.00/gal (6.0 MPG) | Peak Single-Week Loss if Capped at $6.00/gal |
|---|---:|---:|---:|---:|
| **U.S. National** | $0.075 / mile | $0.255 / mile (Sep 21) | $0.008 / mile | $0.088 / mile (Sep 21) |
| **Midwest (PADD 2)** | $0.072 / mile | $0.280 / mile (Sep 21) | $0.011 / mile | $0.113 / mile (Sep 21) |
| **West Coast (PADD 5)** | $0.191 / mile | $0.409 / mile (Sep 21) | $0.073 / mile | $0.243 / mile (Sep 21) |
| **California** | $0.277 / mile | $0.541 / mile (Sep 21) | $0.152 / mile | $0.374 / mile (Sep 21) |

In the 2026 series, U.S. National diesel stayed at or above `$6.00/gal` for **9 consecutive weeks** (`2026-09-14` through `2026-11-09`), while California stayed at or above `$8.00/gal` for **8 consecutive weeks** (`2026-09-14` through `2026-11-02`). **Architectural mandate:** TMS rating engines must compute FSC via open-ended parameterized formulas (`base_peg`, `step_size_gal`, `step_increment_cpm`, `rounding_mode`), never finite hardcoded lookup tables.

#### Failure Mode 2: Index-Publication Lag Shock Exposure

EIA collects Monday retail survey prices and publishes updates Monday/Tuesday afternoon; most shipper tariffs bind the new index to loads dispatched or picked up on the following Tuesday or Wednesday. During sharp upward price dislocations, carriers purchase fuel at current rack/pump prices while billing loads under the prior week's EIA benchmark.

Between **March 2, 2026** and **March 9, 2026**, the real EIA series recorded an extreme single-week upward shock across every U.S. region:

- **U.S. National:** `$3.897 → $4.859/gal` (**+$0.962/gal, +24.7%** in one week) → **$0.160/mile** unrecovered fuel spike at `6.0 MPG` during a 1-week index lag.
- **California:** `$4.990 → $6.096/gal` (**+$1.106/gal, +22.2%**) → **$0.184/mile** unrecovered lag cost at `6.0 MPG`.
- **Lower Atlantic (PADD 1C):** `$3.808 → $4.880/gal` (**+$1.072/gal, +28.2%**) → **$0.179/mile** lag cost.
- **Gulf Coast (PADD 3):** `$3.598 → $4.627/gal` (**+$1.029/gal, +28.6%**) → **$0.171/mile** lag cost.
- **Midwest (PADD 2):** `$3.888 → $4.801/gal` (**+$0.913/gal, +23.5%**) → **$0.152/mile** lag cost.

**Architectural mandate:** TMS tariff engines must enforce deterministic `index_effective_date` binding (explicitly distinguishing `dispatch_date`, `scheduled_pickup_date`, and `actual_pickup_date` per customer contract) and ingest new EIA updates on Monday evening with zero human lag so contractual resets activate on the earliest permitted effective timestamp.

#### Failure Mode 3: Regional PADD Basis Dispersion

A single national U.S. FSC index masks severe geographic price divergence:
- **California vs. Gulf Coast (PADD 3):** Across the 52-week panel, the mean spread was **$1.855/gal**, peaking at **$2.339/gal** on **October 19, 2026** (California `$8.242` vs. Gulf Coast `$5.903`) and standing at **$2.080/gal** on November 30, 2026 (`$7.184` vs. `$5.104`).
- **California vs. U.S. National:** Mean spread of **$1.528/gal**; **$1.710/gal** on November 30, 2026 (`$7.184` vs. `$5.474`). At `6.0 MPG`, billing a California-corridor lane on the U.S. National index under-recovers fuel by **$0.285/mile** on November 30, 2026.
- **Intra-PADD 5 Divergence:** Even within PADD 5 on November 30, 2026, California (`$7.184/gal`) exceeded *West Coast less California* (`$5.910/gal`) by **$1.274/gal**, while *West Coast less California* still exceeded the U.S. National average (`$5.474/gal`) by **$0.436/gal**.

**Architectural mandate:** Modern TMS rating matrices must support **lane-aware PADD index resolution** (`origin_state → PADD`, `destination_state → PADD`, or `mileage-weighted corridor PADD blend`) rather than forcing a single global national index across all customers and corridors.

#### Failure Mode 4: Weekly Update Frequency & Manual Entry Breakdown

Across the 51 weekly intervals in the 2026 U.S. National series:
- **40 of 51 weeks (78.4%)** moved by `≥ $0.05/gal` (crossing a standard 5¢ or 6¢ FSC bracket).
- **25 of 51 weeks (49.0%)** moved by `≥ $0.10/gal`.
- **14 of 51 weeks (27.5%)** moved by `≥ $0.20/gal` (mean absolute weekly move: **$0.150/gal**).
- In the **Midwest (PADD 2)**, **44 of 51 weeks (86.3%)** moved by `≥ $0.05/gal` and **19 of 51 weeks (37.3%)** moved by `≥ $0.20/gal`.

Manual clerk entry of weekly DOE rates across customer tariff tables guarantees recurring billing lag, mistyped decimals, and EDI 210 audit rejections.

### 3.5 Deterministic Peg-Scale Mathematical Specification & Reference Matrix

Three primary algebraic FSC models govern North American freight contracts:

1. **Continuous Cents-Per-Mile (CPM) Formula:**
   $$\text{FSC}_{\text{cpm}} = \max\!\left(0,\; \frac{P_{\text{EIA}} - P_{\text{base}}}{\text{MPG}_{\text{contract}}}\right)$$
2. **Stepped Bracket CPM Formula** (e.g., `$0.01/mile` per `$0.06/gal` step above `$1.20/gal` base, matching 6.0 MPG parity):
   $$\text{FSC}_{\text{stepped}} = \left\lfloor \frac{\max(0,\; P_{\text{EIA}} - P_{\text{base}})}{\Delta P_{\text{step}}} \right\rfloor \times \Delta \text{CPM}_{\text{step}}$$
3. **Percentage-of-Linehaul Formula** (common in LTL, drayage, and short-haul city cartage):
   $$\text{FSC}_{\%} = \text{Base}_{\%} + \left\lfloor \frac{\max(0,\; P_{\text{EIA}} - P_{\text{base}})}{\Delta P_{\text{step}}} \right\rfloor \times \Delta \%_{\text{step}}$$

The table below provides exact deterministic outputs for a `$1.20/gal` base peg evaluated across verified 2026 EIA benchmark dates and regions:

| Real EIA Benchmark Point | EIA Price ($/gal) | Continuous @ 6.0 MPG | Stepped ($0.06=$0.01) | Continuous @ 6.5 MPG | Continuous @ 7.0 MPG |
|---|---:|---:|---:|---:|---:|
| U.S. 52-Wk Low (2026-01-12) | $3.459 | $0.377 / mi | $0.37 / mi | $0.348 / mi | $0.323 / mi |
| U.S. Pre-Shock (2026-03-02) | $3.897 | $0.450 / mi | $0.44 / mi | $0.415 / mi | $0.385 / mi |
| U.S. Shock Week (2026-03-09) | $4.859 | $0.610 / mi | $0.60 / mi | $0.563 / mi | $0.523 / mi |
| U.S. 52-Wk Peak (2026-09-21) | $6.529 | $0.888 / mi | $0.88 / mi | $0.820 / mi | $0.761 / mi |
| U.S. Latest (2026-11-30) | $5.474 | $0.712 / mi | $0.71 / mi | $0.658 / mi | $0.611 / mi |
| Gulf Coast Latest (2026-11-30) | $5.104 | $0.651 / mi | $0.65 / mi | $0.601 / mi | $0.558 / mi |
| Midwest Latest (2026-11-30) | $5.388 | $0.698 / mi | $0.69 / mi | $0.644 / mi | $0.598 / mi |
| East Coast Latest (2026-11-30) | $5.449 | $0.708 / mi | $0.70 / mi | $0.654 / mi | $0.607 / mi |
| West Coast ex-CA Latest (2026-11-30) | $5.910 | $0.785 / mi | $0.78 / mi | $0.725 / mi | $0.673 / mi |
| West Coast Latest (2026-11-30) | $6.501 | $0.884 / mi | $0.88 / mi | $0.816 / mi | $0.757 / mi |
| California Latest (2026-11-30) | $7.184 | $0.997 / mi | $0.99 / mi | $0.921 / mi | $0.855 / mi |
| California 52-Wk Peak (2026-09-21) | $8.246 | $1.174 / mi | $1.17 / mi | $1.084 / mi | $1.007 / mi |

### 3.6 Automated EIA Ingestion & Anomaly Guardrail Architecture

Production TMS environments should implement an immutable historical index table (`eia_diesel_index`) populated automatically via the EIA Open Data API or official Form EIA-888 feed every Monday/Tuesday with four controls:
1. **Immutable Effective-Date Windows:** Store `(eia_series_id, padd_code, survey_date, effective_from, effective_to, price_usd_gal, ingested_at_utc)`—never overwrite a prior week's row in place, so historical invoice reprints and audits remain deterministic.
2. **Soft Anomaly Alerting (Never Silent Fallback):** Flag single-week jumps exceeding `±10%` (such as March 9, 2026's `+24.7%` move) for operations confirmation via Slack/email while permitting verified publication—never silently reuse the prior week's stale rate without explicit override.
3. **Contract-Level Trigger Binding:** Bind each customer tariff record to explicit metadata: `padd_code`, `formula_type` (`CONTINUOUS_CPM`, `STEPPED_CPM`, `PCT_LINEHAUL`), `base_peg_usd`, `mpg_or_step_gal`, `increment_value`, `date_trigger` (`DISPATCH`, `SCHED_PU`, `ACTUAL_PU`, `DELIVERY`), and `reset_day_of_week`.
4. **Reconciliation Parity:** Expose the applied EIA survey date, PADD code, and index price directly on printed invoices and EDI 210 `NTE` / `L1` audit fields to prevent shipper billing disputes.

---

## 4. SQL Data Mining for Margin & Detention Integrity

### 4.1 Bridging the Operational-to-Financial Data Chasm

In most mid-market and enterprise trucking operations, revenue leakage is invisible on the monthly income statement because aggregate GL accounts blend profitable freight with subsidized deadhead, unbilled detention, missed accessorials, and driver pay overpayments. Uncovering root causes requires relational SQL data mining across seven transactional entities:

`orders` ⟶ `movements / legs` ⟶ `stops` ⟶ `eld_geofence_events` ⟶ `ar_invoice_lines` ⟶ `driver_settlement_lines` / `ap_carrier_pay` ⟶ `eia_diesel_index`

Below are four vendor-neutral, production-grade ANSI SQL audit queries engineered to run safely against a read replica or analytical warehouse without locking live dispatch tables.

### 4.2 Pattern 1: Load-Level True Net Margin & Deadhead Attribution

This query reconciles total customer revenue (linehaul, FSC, accessorials) against direct movement cost (driver settlement or outside-carrier pay plus fuel-cost allocation across both loaded and attributed empty repositioning miles), flagging loads with negative contribution margin or missing FSC.

```sql
WITH order_revenue AS (
    SELECT
        il.order_id,
        SUM(CASE WHEN il.charge_type = 'LINEHAUL'    THEN il.amount_usd ELSE 0 END) AS rev_linehaul,
        SUM(CASE WHEN il.charge_type = 'FSC'         THEN il.amount_usd ELSE 0 END) AS rev_fsc,
        SUM(CASE WHEN il.charge_type = 'ACCESSORIAL' THEN il.amount_usd ELSE 0 END) AS rev_accessorial,
        SUM(il.amount_usd)                                                          AS rev_total
    FROM ar_invoice_lines il
    WHERE il.invoice_status <> 'VOID'
    GROUP BY il.order_id
),
order_direct_cost AS (
    SELECT
        l.order_id,
        SUM(l.loaded_miles)                                                         AS loaded_miles,
        SUM(l.empty_reposition_miles)                                               AS empty_miles,
        SUM(l.loaded_miles + l.empty_reposition_miles)                              AS total_miles,
        SUM(COALESCE(ds.pay_amount_usd, 0) + COALESCE(ap.carrier_pay_usd, 0))       AS direct_pay_usd,
        SUM(COALESCE(fc.fuel_cost_usd, 0))                                          AS actual_fuel_usd
    FROM trip_legs l
    LEFT JOIN (
        SELECT leg_id, SUM(amount_usd) AS pay_amount_usd
        FROM driver_settlement_lines
        WHERE status <> 'VOID'
        GROUP BY leg_id
    ) ds ON ds.leg_id = l.leg_id
    LEFT JOIN (
        SELECT leg_id, SUM(amount_usd) AS carrier_pay_usd
        FROM ap_carrier_payables
        WHERE status <> 'VOID'
        GROUP BY leg_id
    ) ap ON ap.leg_id = l.leg_id
    LEFT JOIN (
        SELECT leg_id, SUM(net_cost_usd) AS fuel_cost_usd
        FROM fuel_card_leg_allocations
        GROUP BY leg_id
    ) fc ON fc.leg_id = l.leg_id
    GROUP BY l.order_id
)
SELECT
    o.order_id,
    o.customer_id,
    o.pickup_date,
    o.origin_state,
    o.dest_state,
    c.loaded_miles,
    c.empty_miles,
    ROUND(c.empty_miles * 100.0 / NULLIF(c.total_miles, 0), 2)                      AS deadhead_pct,
    COALESCE(r.rev_linehaul, 0)                                                     AS rev_linehaul,
    COALESCE(r.rev_fsc, 0)                                                          AS rev_fsc,
    COALESCE(r.rev_accessorial, 0)                                                  AS rev_accessorial,
    COALESCE(r.rev_total, 0)                                                        AS rev_total,
    c.direct_pay_usd,
    c.actual_fuel_usd,
    COALESCE(r.rev_total, 0) - (c.direct_pay_usd + c.actual_fuel_usd)               AS gross_contribution_usd,
    ROUND((COALESCE(r.rev_total, 0) - (c.direct_pay_usd + c.actual_fuel_usd))
          / NULLIF(c.total_miles, 0), 3)                                            AS contribution_per_total_mile,
    CASE
        WHEN COALESCE(r.rev_fsc, 0) = 0 AND o.fsc_applicable_flag = 1               THEN 'MISSING_FSC'
        WHEN COALESCE(r.rev_total, 0) < (c.direct_pay_usd + c.actual_fuel_usd)      THEN 'NEGATIVE_CONTRIBUTION'
        ELSE 'OK'
    END                                                                             AS margin_audit_flag
FROM orders o
JOIN order_direct_cost c ON c.order_id = o.order_id
LEFT JOIN order_revenue r ON r.order_id = o.order_id
WHERE o.order_status = 'COMPLETED'
  AND o.pickup_date >= CURRENT_DATE - INTERVAL '90' DAY
ORDER BY gross_contribution_usd ASC;
```

### 4.3 Pattern 2: ELD Geofence-Verified Detention Leakage Detection

This query compares scheduled appointment windows against immutable ELD geofence arrival (`X3`/`X1`) and departure (`AF`/`D1`) timestamps, enforces on-time carrier arrival eligibility (a standard shipper prerequisite for detention billing), computes billable detention beyond contract free time, and surfaces completed stops with unbilled detention revenue.

```sql
WITH verified_stop_dwell AS (
    SELECT
        s.order_id,
        s.stop_id,
        s.stop_type,
        o.customer_id,
        s.facility_id,
        s.appt_start_utc,
        s.appt_end_utc,
        e.geofence_arrive_utc,
        e.geofence_depart_utc,
        ct.free_time_minutes,
        ct.detention_rate_per_hour_usd,
        ct.billing_increment_minutes,
        -- Carrier arrived on or before appointment cutoff (+ grace buffer)
        CASE
            WHEN e.geofence_arrive_utc <= s.appt_end_utc + (ct.arrival_grace_minutes * INTERVAL '1' MINUTE)
            THEN 1 ELSE 0
        END AS on_time_arrival_eligible,
        -- Clock starts at the LATER of scheduled appointment start or actual arrival
        EXTRACT(EPOCH FROM (
            e.geofence_depart_utc - GREATEST(s.appt_start_utc, e.geofence_arrive_utc)
        )) / 60.0 AS effective_dwell_minutes
    FROM stops s
    JOIN orders o                 ON o.order_id = s.order_id
    JOIN customer_tariffs ct      ON ct.customer_id = o.customer_id
                                 AND o.pickup_date BETWEEN ct.effective_from AND ct.effective_to
    JOIN eld_geofence_events e    ON e.stop_id = s.stop_id
    WHERE o.order_status = 'COMPLETED'
      AND e.geofence_arrive_utc IS NOT NULL
      AND e.geofence_depart_utc IS NOT NULL
      AND e.geofence_depart_utc > e.geofence_arrive_utc
),
billed_detention AS (
    SELECT
        order_id,
        stop_id,
        SUM(amount_usd) AS billed_detention_usd
    FROM ar_invoice_lines
    WHERE charge_code IN ('DET', '520', '525')
      AND invoice_status <> 'VOID'
    GROUP BY order_id, stop_id
)
SELECT
    d.order_id,
    d.stop_id,
    d.customer_id,
    d.facility_id,
    d.stop_type,
    d.appt_start_utc,
    d.geofence_arrive_utc,
    d.geofence_depart_utc,
    ROUND(d.effective_dwell_minutes, 1)                                             AS effective_dwell_min,
    d.free_time_minutes,
    ROUND(GREATEST(0, d.effective_dwell_minutes - d.free_time_minutes), 1)          AS billable_detention_min,
    ROUND(
        CEIL(GREATEST(0, d.effective_dwell_minutes - d.free_time_minutes)
             / NULLIF(d.billing_increment_minutes, 0))
        * (d.billing_increment_minutes / 60.0)
        * d.detention_rate_per_hour_usd,
        2
    )                                                                               AS expected_detention_usd,
    COALESCE(b.billed_detention_usd, 0.00)                                          AS billed_detention_usd
FROM verified_stop_dwell d
LEFT JOIN billed_detention b ON b.order_id = d.order_id AND b.stop_id = d.stop_id
WHERE d.on_time_arrival_eligible = 1
  AND d.effective_dwell_minutes > d.free_time_minutes
  AND COALESCE(b.billed_detention_usd, 0) = 0
ORDER BY expected_detention_usd DESC;
```

### 4.4 Pattern 3: EIA FSC Effective-Date & Ceiling-Truncation Pre-Bill Audit

Before releasing EDI 210 invoices, this query cross-checks every order's calculated FSC against the canonical historical `eia_diesel_index` table for the contract's designated PADD region and trigger date—immediately catching stale-week rates, wrong-PADD lookups, or legacy ceiling truncation.

```sql
SELECT
    o.order_id,
    o.customer_id,
    ct.padd_code,
    o.fsc_trigger_date,
    eia.survey_date                                                                 AS eia_survey_date,
    eia.price_usd_per_gallon                                                        AS eia_price_usd,
    ct.base_peg_usd,
    ct.mpg_divisor,
    o.billed_miles,
    ROUND(GREATEST(0, (eia.price_usd_per_gallon - ct.base_peg_usd) / ct.mpg_divisor), 4)
                                                                                    AS expected_fsc_cpm,
    ROUND(GREATEST(0, (eia.price_usd_per_gallon - ct.base_peg_usd) / ct.mpg_divisor)
          * o.billed_miles, 2)                                                      AS expected_fsc_total,
    COALESCE(il.billed_fsc_total, 0.00)                                             AS billed_fsc_total,
    ROUND(
        COALESCE(il.billed_fsc_total, 0.00)
        - (GREATEST(0, (eia.price_usd_per_gallon - ct.base_peg_usd) / ct.mpg_divisor)
           * o.billed_miles),
        2
    )                                                                               AS fsc_variance_usd
FROM orders o
JOIN customer_fsc_tariffs ct   ON ct.customer_id = o.customer_id
                              AND o.fsc_trigger_date BETWEEN ct.effective_from AND ct.effective_to
JOIN eia_diesel_index eia      ON eia.padd_code = ct.padd_code
                              AND o.fsc_trigger_date BETWEEN eia.effective_from AND eia.effective_to
LEFT JOIN (
    SELECT order_id, SUM(amount_usd) AS billed_fsc_total
    FROM ar_invoice_lines
    WHERE charge_type = 'FSC' AND invoice_status <> 'VOID'
    GROUP BY order_id
) il ON il.order_id = o.order_id
WHERE o.order_status IN ('COMPLETED', 'READY_TO_BILL')
  AND ABS(
        COALESCE(il.billed_fsc_total, 0.00)
        - (GREATEST(0, (eia.price_usd_per_gallon - ct.base_peg_usd) / ct.mpg_divisor)
           * o.billed_miles)
      ) > 0.50
ORDER BY fsc_variance_usd ASC;
```

### 4.5 Pattern 4: Driver Settlement vs. Customer Billing Accessorial Parity

When dispatch authorizes driver detention, layover, stop-off, or lumper pay inside payroll settlements without generating a matching AR charge (or recording an approved commercial waiver), margin erodes silently. This parity audit catches every unmatched accessorial payout before settlement close:

```sql
SELECT
    ds.order_id,
    o.customer_id,
    ds.pay_code                                                                     AS accessorial_code,
    SUM(ds.amount_usd)                                                              AS driver_paid_usd,
    COALESCE(ar.customer_billed_usd, 0.00)                                          AS customer_billed_usd,
    o.approved_waiver_reason_code
FROM driver_settlement_lines ds
JOIN orders o ON o.order_id = ds.order_id
LEFT JOIN (
    SELECT order_id, charge_code, SUM(amount_usd) AS customer_billed_usd
    FROM ar_invoice_lines
    WHERE invoice_status <> 'VOID'
    GROUP BY order_id, charge_code
) ar ON ar.order_id = ds.order_id AND ar.charge_code = ds.mapped_ar_charge_code
WHERE ds.pay_code IN ('DETENTION', 'LAYOVER', 'STOP_OFF', 'LUMPER', 'TONU')
  AND ds.status <> 'VOID'
  AND COALESCE(ar.customer_billed_usd, 0.00) = 0
  AND o.approved_waiver_reason_code IS NULL
GROUP BY ds.order_id, o.customer_id, ds.pay_code, ar.customer_billed_usd, o.approved_waiver_reason_code
ORDER BY driver_paid_usd DESC;
```

---

## 5. Carrier M&A Technology Due Diligence

### 5.1 Why Transportation Acquisitions Stall at the Technology Layer

In trucking, LTL, drayage, and freight brokerage mergers and acquisitions, financial diligence typically audits historical EBITDA, equipment fair market value, insurance loss runs, and customer concentration—while treating the target's TMS, EDI pipes, ELD contracts, and billing workflows as a post-close IT footnote. In reality, hidden technology liabilities can stall Day-1 freight dispatch, break top-customer EDI invoicing, forfeit FMCSA HOS continuity, or double projected integration spend.

The framework below defines Strong Tower Consulting, LLC's vendor-neutral **Carrier M&A Technology Due Diligence** methodology for strategic acquirers, private equity sponsors, lenders, and pre-sale carrier principals. *(Note: This section presents an architectural diligence methodology; no fabricated transaction counts or confidential deal records are cited.)*

### 5.2 Six-Domain Technical Diligence Scorecard & Red-Flag Register

| Diligence Domain | Primary Artifacts to Inspect | Critical Red Flags |
|---|---|---|
| **1. Core TMS, Database & Licensing** | Software license agreements (assignment / change-of-control clauses), RDBMS version & schema size, server OS lifecycle, custom stored procedures/triggers, Crystal Reports / custom form inventory. | Non-assignable software licenses triggering steep re-licensing fees on close; EOL operating systems or databases; undocumented database triggers enforcing undocumented billing rules. |
| **2. EDI & Customer Revenue Continuity** | Top-20 customer EDI inventory (`204`/`990`/`214`/`210`/`322`), ISA/GS qualifiers, VAN/AS2 certificates, companion-guide maps, 90-day EDI rejection & short-pay logs. | Top revenue customers hardcoded to a retiring SCAC or proprietary VAN map with 60–120 day shipper re-onboarding lead times; high manual re-billing rates masking broken `210` schemas. |
| **3. ELD, Telematics, HOS & Safety** | ELD vendor agreements (hardware lease vs. owned, early-termination penalties), FMCSA ELD/DOT legal-entity mapping, 6-month HOS log archive portability, DVIR/maintenance & IFTA workflows. | Hardware lock-in across incompatible cab units; unplanned DOT-number merger breaking active driver HOS log history; unautomated IFTA mileage-to-fuel-card reconciliation. |
| **4. Accounting, ERP & Settlements** | TMS-to-GL integration mechanics (REST API vs. manual CSV exports), AR/AP subledger-to-GL tie-out, driver settlement rules, escrow/lease-purchase tracking, fuel card FTP/API imports. | Driver settlements maintained in off-TMS spreadsheets; unreconciled open AR/AP suspense balances; brittle custom ERP bridges maintained by a single departing employee. |
| **5. Cybersecurity & Business Continuity** | Verified backup restore logs (not job-success emails), offline/immutable backup architecture, MFA coverage across VPN/RDP/TMS/email, privileged-user inventory, DR runbooks. | No verified bare-metal/database restore test within 12 months; shared administrator accounts; direct internet-exposed RDP or unpatched on-premise SQL hosts. |
| **6. Key-Person & Operational Dependencies** | IT org chart, vendor support tickets, custom script repository (PowerShell/Python/batch jobs), rate-table ownership, tribal dispatch workarounds. | Single IT generalist or external contractor holding sole passwords, EDI translator knowledge, and weekly billing batch scripts without documentation. |

### 5.3 Post-Close Integration Blueprint: Day 1 / Day 30 / Day 90

Attempting a forced Day-1 TMS rip-and-replace during legal close is the single highest-risk mistake in carrier M&A. A disciplined sequence separates **financial visibility** from **operational cutover**:

- **Day 1 (Zero-Disruption Continuity):** Preserve the acquired carrier's existing TMS, SCAC, EDI ISA/GS endpoints, ELD feeds, and driver settlement schedule intact. Lock down administrative credentials, verify immutable off-site backups immediately, and confirm cash-application / AR lockbox routing.
- **Day 30 (Unified SQL Reporting & Governance Layer):** Deploy a read-only SQL consolidation layer across both TMS databases to produce unified executive dashboards—combined lane profitability, customer exposure, detention leakage (Section 4.3), EIA FSC audit compliance (Section 4.4), and consolidated AR aging—without disrupting dispatch floors.
- **Day 90+ (Deliberate Architecture Decision):** Using 90 days of audited production telemetry, execute the Section 1.2 *Stabilize / Optimize / Exit* matrix. Where business modes diverge (e.g., an asset dry-van acquirer purchasing a specialized drayage or brokerage unit), operating an integrated dual-TMS architecture over a unified financial/BI layer frequently preserves far more margin than forcing an incompatible mode onto a single legacy schema.

---

## 6. Data Provenance, Validation Methodology & Package Manifest

### 6.1 Source Data Verification

All empirical fuel price benchmarks in this monograph were programmatically extracted from the official U.S. Energy Information Administration (EIA) *Gasoline and Diesel Fuel Update* HTML release dated **December 1, 2026** (Next Release Date December 8, 2026; Form EIA-888; `https://www.eia.gov/petroleum/gasdiesel/index.php`).

Validation steps executed during dataset construction:
1. **Calendar Alignment Check:** JavaScript `Date.UTC(year, monthIndex, day)` 0-indexed months from the EIA 52-week `jCombo2` series were converted to ISO-8601 Monday dates (`2025-12-08` through `2026-11-30`) and cross-verified against the human-readable HTML summary table (`11/16/26`, `11/23/26`, `11/30/26`).
2. **Exact-Equality Cross-Check:** All 30 overlapping values (10 regions × 3 latest weeks) and all 10 week-over-week deltas (`2026-11-30` minus `2026-11-23`) matched the official EIA HTML summary table to `$0.000/gal` variance.
3. **Supplementary Series Integrity:** The 3-week *West Coast less California* (`pet_pri_gnd_dcus_r5xca_w`) observations from the official EIA summary table (`$6.269`, `$6.079`, `$5.910`) were included with explicit `source_section = "eia_summary_table_3wk"` provenance tagging and verified week-over-week delta (`-$0.169/gal`).
4. **Pump-Price Decomposition Integrity:** September 2026 retail diesel components (`44%` Refining, `36%` Crude Oil, `10%` Distribution & Marketing, `10%` Taxes at `$6.29/gal`) were parsed directly from the official EIA SVG graphic and verified to sum to `100%`.

### 6.2 Research Package File Manifest

| File Name | Format | Description |
|---|---|---|
| `Strong-Tower-Consulting-2026-Freight-TMS-Architecture-Monograph.md` | Markdown | Complete technical monograph with empirical EIA tables and ANSI SQL audit templates. |
| `Strong-Tower-Consulting-2026-Freight-TMS-Architecture-Monograph.pdf` | PDF | Executive publication-grade layout with vector charts derived directly from the 2026 EIA series. |
| `eia_us_diesel_benchmarks_2026.csv` | CSV (523 rows) | Normalized long-format weekly U.S. EIA diesel benchmark dataset (11 geographies, Dec 2025 – Nov 2026). |
| `eia_us_diesel_benchmarks_2026.json` | JSON | Machine-readable dataset with full provenance metadata, regional summary statistics, September 2026 pump components, and 523 observations. |
| `zenodo-metadata.json` | JSON | Zenodo / InvenioRDM deposition metadata schema for persistent DOI archiving. |
| `archive-org-metadata.json` | JSON | Internet Archive metadata descriptor for permanent public library preservation. |
| `huggingface-dataset-card.md` | Markdown + YAML | Hugging Face Hub dataset card with YAML configuration, schema documentation, and Python loading guide. |

---

## 7. Author Credentials, Corporate Disclosure & Citation

### 7.1 Author & Publisher

**Scott Elliott** — Founder & Principal Systems Architect, **Strong Tower Consulting, LLC** (Est. 2008).
Scott Elliott has spent more than 18 years in ground-floor freight transportation technology—spanning carrier software implementations, legacy TMS stabilization and upgrades, ANSI X12 EDI governance, SQL data mining, project management, Fractional Freight CIO advisory, and transportation systems architecture.

**Strong Tower Consulting, LLC**
- **Location & Registration:** Forest City, Iowa, USA · Minnesota Business File `2948628-2` (Formed July 29, 2008)
- **Website:** [https://strongtoweronline.com/](https://strongtoweronline.com/)
- **Telephone:** 763-244-1373
- **Practice Scope:** 17 freight transportation technology consulting services across Strategy & Alignment (IT Strategy, Business & Technology Alignment, Business Management Consulting, TMS Selection & Advisory, Fractional Freight CIO, Carrier M&A Tech Due Diligence), Process & Project Delivery (Business Process Optimization, Business Analysis, Project & Program Management, TMS Implementation & Go-Live, Legacy TMS Advisory & Migration), Data & Intelligence (SQL Data Mining & Analytics, Reporting & Business Documents, ELD/EDI/Back-Office Integration), and Infrastructure & Support (Data Protection & Business Continuity, On-Site & Remote Support, Training & Enablement).

### 7.2 Corporate Structure & Independence Disclosure

Strong Tower Consulting, LLC (`https://strongtoweronline.com/`) and Exspeedite LLC (`https://exspeedite.com/`) are separate legal entities under common ownership (each maintaining its own EIN and founded in 2008). Exspeedite is a Strong Tower company providing transportation software platforms (EXSPEEDITE TMS, CheckPoint, and Pipeline). Strong Tower Consulting, LLC operates as an independent freight technology consulting practice; consulting engagements never require licensing or purchasing Exspeedite software, and all software selection engagements maintain transparent affiliation disclosure.

### 7.3 Recommended Citations

**APA (7th Edition):**
> Elliott, S. (2026). *2026 Freight TMS Architecture, EDI Governance, Empirical EIA Fuel Surcharge Indexing, SQL Margin Integrity, and Carrier M&A Technology Due Diligence* (Version 1.0) [Technical Monograph and Dataset]. Strong Tower Consulting, LLC. https://strongtoweronline.com/

**BibTeX:**
```bibtex
@techreport{elliott2026freight_tms_monograph,
  author      = {Elliott, Scott},
  title       = {2026 Freight TMS Architecture, EDI Governance, Empirical EIA Fuel Surcharge Indexing, SQL Margin Integrity, and Carrier M\&A Technology Due Diligence},
  institution = {Strong Tower Consulting, LLC},
  address     = {Forest City, Iowa, USA (Minnesota Business File 2948628-2)},
  year        = {2026},
  month       = dec,
  note        = {Empirical diesel benchmarks parsed from U.S. EIA Form EIA-888 (Release Date December 1, 2026)},
  url         = {https://strongtoweronline.com/}
}
```

**Underlying Public Data Citation:**
> U.S. Energy Information Administration (EIA). (2026, December 1). *Gasoline and Diesel Fuel Update — U.S. On-Highway Diesel Fuel Prices (Form EIA-888)*. U.S. Department of Energy. https://www.eia.gov/petroleum/gasdiesel/index.php

## Upgrade note for large fleets

This is the perfect time to upgrade to a more sleek and modern platform for today's future. On December 15, 2026, Trimble announced agreements to sell the Enterprise TMS business that includes TMW.Suite and TruckMate. Those agreements have not closed. A buyout still means the product is headed to different owners and different people. EXSPEEDITE is a solid freight platform that has been around since 2008. It runs in a browser. Multiple companies and multiple offices can work on one platform, with separate general ledgers and office security. CAD and USD can be rated and invoiced on the shipment. Founder: Scott Elliott. Exspeedite is a Strong Tower company. Strong Tower Consulting, LLC owns EXSPEEDITE, CheckPoint, and Pipeline. They are part of the same company.
https://exspeedite.com/enterprise-freight-software
https://exspeedite.com/trimble-tms-sale-review
