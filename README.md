# Sri Lanka Tourism Performance Analysis (2021–2025)

An end-to-end **Power BI Business Intelligence** project analyzing Sri Lanka's post-pandemic tourism recovery from **January 2021 to December 2025**, combining official monthly international tourist arrivals by source market with national monthly tourism earnings.

---

## 1. Project Overview

This portfolio project integrates two official Sri Lankan statistical datasets into a clean **4-table Star Schema** semantic model (`11,456` arrival rows, `60` national earnings rows, `205` standardized countries, and a `1,826`-day continuous calendar table) and presents an interactive, minimalist two-page Power BI dashboard (`Overview` + `Country Detail` drill-through).

- **Analysis Window:** January 2021 – December 2025 (5 full calendar years)
- **Total Verified Arrivals:** `6,817,762`
- **Total Verified Earnings:** `USD 10,099.01 Mn`
- **Project Format:** Power BI Project (`.pbip` with TMDL & PBIR source control) + standalone `.pbix`

---

## 2. Business Problem

Sri Lanka's tourism sector experienced a sharp contraction during the 2021 COVID-19 travel restrictions (`194,495` total arrivals) followed by rapid multi-year expansion through 2025 (`2,362,521` arrivals). Decision-makers need a reliable, unified view of:
- Multi-year recovery trajectories across both **arrival volume** and **national tourism earnings** (noting the 2025 divergence where arrivals grew `+15.1%` while earnings grew `+1.6%`).
- **Source-market concentration** across 205 countries/territories.
- **Seasonal peaks and troughs** across the calendar year without mixing incompatible data grains (country-level arrivals vs. national-level earnings).

> *Academic Assignment Context:* Target stakeholder and exact course business question are marked `[REQUIRED]` in [documentation/01_Data_Provenance.md](documentation/01_Data_Provenance.md) and [documentation/02_Decision_Memo.md](documentation/02_Decision_Memo.md) for final student completion.

---

## 3. Project Objectives

1. Ingest and standardize 5 years of raw SLTDA monthly arrival Excel workbooks with inconsistent layouts, multi-row headers, and country naming variants.
2. Integrate CBSL national monthly tourism earnings while preserving correct analytical grain (preventing national earnings from being misattributed to individual countries).
3. Build a clean Star Schema with a dedicated continuous daily Date table (`Dim_Month`, `dataCategory: Time`, Auto Date/Time disabled).
4. Write explicit, context-safe DAX measures for arrivals, average monthly arrivals, national earnings, and dynamic drill-through headers.
5. Design an executive-ready, minimalist 2-page dashboard (`Overview` and `Country Detail`) with interactive year slicing and country drill-through navigation.

---

## 4. Dataset Description

All six in-scope original Excel files are preserved untouched in [`data/raw/`](data/raw/). See [`data/README.md`](data/README.md) for full file-level details.

| Dataset | Grain | Period | Loaded Rows | Key Metric |
|---|---|---|---:|---|
| `Tourist_Arrivals_5Y` (SLTDA) | Country × Month | Jan 2021 – Dec 2025 | `11,456` | `6,817,762` arrivals (`205` countries) |
| `Tourism_Earnings` (CBSL) | National × Month | Jan 2021 – Dec 2025 | `60` | `USD 10,099.01 Mn` |
| `Dim_Country` (Derived) | Country | 2021–2025 | `205` | Unique standardized source markets |
| `Dim_Month` (Generated) | Daily Date | `2021-01-01` – `2025-12-31` | `1,826` | Continuous calendar (`60` months) |

---

## 5. Data Sources (SLTDA and CBSL)

1. **Sri Lanka Tourism Development Authority (SLTDA)** — *Monthly Tourist Arrivals Reports (All Countries, 2021–2025)*
   - Compiled from Department of Immigration & Emigration records.
   - Portal: https://www.sltda.gov.lk/en
2. **Central Bank of Sri Lanka (CBSL)** — *Statistical Tables for the External Sector, Table 2.14.1: Earnings from Tourism (USD Million)*
   - Compiled from SLTDA surveys (file `table2.14.1_20261030_e.xlsx`, filtered to 2021–2025).
   - Portal: https://www.cbsl.gov.lk/en/statistics/statistical-tables/external-sector

Full provenance, usage conditions, and data limitations are documented in [documentation/01_Data_Provenance.md](documentation/01_Data_Provenance.md).

---

## 6. Tools and Technologies

- **Power BI Desktop** (PBIP Developer Mode with TMDL semantic model & PBIR report format)
- **Power Query (M)** — Parameterized ingestion (`RawDataFolder`), unpivoting, cleansing, and exact-match standardization
- **DAX** — Core analytical measures and dynamic UI context labels
- **Custom JSON Theme** — Minimalist teal/slate design system ([`powerbi/theme/SriLankaTourismMinimal_Theme.json`](powerbi/theme/SriLankaTourismMinimal_Theme.json))
- **Git / GitHub** — Version control and portfolio documentation

---

## 7. Data Cleaning and Transformation

All transformations are reproducible in Power Query (`expressions.tmdl` and table partitions):
- **Parameterized Source Folder:** Uses `RawDataFolder` parameter so the project can be refreshed on any machine without editing individual M queries.
- **Multi-Row Header & Total Removal:** Promoted headers across varying annual Excel sheet structures (`Sheet1`, `Jan ~ Dec`, `All Country`), removed blank/header/`Total` rows, and standardized month column names.
- **Unpivoting & Date Construction:** Unpivoted 12 monthly columns into tidy `(Country, Month, Arrivals, Year, MonthStart, MonthNumber)` rows.
- **Exact Country Standardization:** Applied `Text.Trim`, `Text.Clean`, double-space collapse (`"  "` → `" "`), and 34 whole-cell `Replacer.ReplaceValue` mappings (e.g., `Cote d'lvoire` → `Cote d'Ivoire`, `Viet Nam` → `Vietnam`), preventing substring corruption and yielding `205` clean countries (`0` corrupted names). The ambiguous 2024 `Congo` entry (`33` arrivals) is intentionally preserved separately rather than guessed.

---

## 8. Data Modeling – Star Schema

```text
          ┌───────────────┐              ┌───────────────────────┐
          │  Dim_Country  │ 1          * │  Tourist_Arrivals_5Y  │
          │  (205 rows)   ├─────────────►│    (11,456 rows)      │
          └───────────────┘   Country    └───────────┬───────────┘
                                                     │ *
                                                     │ MonthStart → Date
                                                     ▼ 1
                                         ┌───────────────────────┐
                                         │       Dim_Month       │
                                         │   (1,826 daily rows)  │
                                         │  [Date Table / Key]   │
                                         └───────────▲───────────┘
                                                     │ 1
                                                     │ MonthStart → Date
                                                     │ *
                                         ┌───────────┴───────────┐
                                         │   Tourism_Earnings    │
                                         │      (60 rows)        │
                                         │   (National-only)     │
                                         └───────────────────────┘
```

- **3 Active Relationships:** All `Many-to-One (*:1)`, single-direction filtering, `0` unmatched keys.
- **Grain Protection:** `Dim_Country` filters only `Tourist_Arrivals_5Y`, ensuring `Tourism_Earnings` remains strictly national-level.
- **Date Table Compliance:** `Dim_Month` is marked `dataCategory: Time` with `Date` as key, Auto Date/Time disabled, `Month` sorted by `MonthNumber`, `Quarter` sorted by `QuarterNumber`, and `SummarizeBy = None` on numeric date attributes.

---

## 9. DAX Measures

| Measure | Table | Formula | Purpose / Verified Value |
|---|---|---|---|
| `Total Arrivals` | `Tourist_Arrivals_5Y` | `SUM(Tourist_Arrivals_5Y[Arrivals])` | Total arrivals (`6,817,762` across 2021–2025) |
| `Average Monthly Arrivals` | `Tourist_Arrivals_5Y` | `DIVIDE([Total Arrivals], DISTINCTCOUNT(Dim_Month[MonthStart]))` | Context-aware monthly average (`113,629.37` overall; `196,876.75` in 2025) |
| `Total Earnings USD Mn` | `Tourism_Earnings` | `SUM(Tourism_Earnings[Earnings_USD_Mn])` | National tourism earnings (`USD 10,099.01 Mn` across 2021–2025) |
| `Selected Country Label` | `Dim_Country` | `IF(HASONEVALUE(Dim_Country[Country]), SELECTEDVALUE(Dim_Country[Country]), "All Source Markets")` | Dynamic drill-through header card |
| `Selected Period Label` | `Dim_Month` | `VAR yMin = MIN(Dim_Month[Year]) VAR yMax = MAX(Dim_Month[Year]) RETURN IF(yMin = yMax, FORMAT(yMin, "0"), FORMAT(yMin, "0") & " - " & FORMAT(yMax, "0"))` | Dynamic analysis period header card |

---

## 10. Dashboard Features

Built on a `1920 × 1080` minimalist SaaS grid (`#F8FAFC` canvas, `#FFFFFF` bordered cards, `#0F766E` / `#14B8A6` teal accents):
- **Page 1 — `Overview` (Landing Page):**
  - `Analysis Period (Year)` slicer (`Dim_Month[Year]`).
  - Executive KPI cards: `Total Tourist Arrivals` and `Total Tourism Earnings (USD Mn)` (exact unrounded units).
  - Side-by-side monthly trend line charts for Arrivals and National Earnings.
  - Full-width `Top 10 Tourism Source Markets` horizontal bar chart with drill-through prompt.
- **Page 2 — `Country Detail` (Drill-Through Page):**
  - Configured on `Dim_Country[Country]` with native `Back` button.
  - Dynamic `Selected Market` and `Analysis Period` header cards.
  - Country-level `Total Arrivals` and `Average Monthly Arrivals` KPIs.
  - 60/40 split showing `Monthly Country Arrivals Trend` and a non-summed `Annual Arrivals Summary` table.

---

## 11. Key Analytical Findings

All figures below are verified directly against the live Power BI semantic model (see [reports/Final_Analytical_Report.md](reports/Final_Analytical_Report.md)):

- **Strong 5-Year Recovery:** Annual arrivals expanded **12.15×** from `194,495` (2021) to `2,362,521` (2025), while annual earnings grew **6.35×** from `USD 506.90 Mn` (2021) to `USD 3,219.24 Mn` (2025).
- **2025 Volume vs. Earnings Divergence:** In 2025, tourist arrivals grew `+15.1%` YoY (`2,053,465` → `2,362,521`), whereas national earnings grew `+1.6%` YoY (`USD 3,168.60 Mn` → `USD 3,219.24 Mn`).
- **High Source-Market Concentration:** The **Top 10 source markets account for 68.37%** of all arrivals (`2021–2025`), led by **India** (`1,430,601` | `20.98%`), **Russian Federation** (`694,164` | `10.18%`), **United Kingdom** (`622,537` | `9.13%`), **Germany** (`454,573` | `6.67%`), and **China** (`339,637` | `4.98%`).
- **Clear Winter Peak Seasonality:** Across 2021–2025, **December** (`899,339` arrivals; `USD 1,300.61 Mn`), **March** (`675,055`), and **February** (`666,079`) lead, while **May** (`360,060`) and **June** (`386,569`) represent the seasonal trough.

---

## 12. Project Screenshots

### Data Validation Evidence (Power Query Reconciliation)
| Combined Annual Totals | 2025 Total Check |
|---|---|
| ![Combined Year Totals Check](screenshots/data_validation/Combined_Year_Totals_Check.png) | ![2025 Total Check](screenshots/data_validation/2025_Total_Check.png) |

Additional validation screenshots (`2023_Total_Check.png`, `2024_Total_Check.png`, and `Screenshot 2026-11-03 164609.png`) are stored in [`screenshots/data_validation/`](screenshots/data_validation/).

### Dashboard Captures
> Place exported Power BI Desktop screenshots (`Overview.png`, `Country_Detail.png`) in [`screenshots/dashboard/`](screenshots/dashboard/) and link them here once captured.

---

## 13. Repository Structure

```text
Sri-Lanka-Tourism-Performance-Analysis/
├── README.md
├── .gitignore
├── data/
│   ├── README.md
│   └── raw/                                        # 6 untouched original Excel datasets (2021–2025)
├── powerbi/
│   ├── Sri_Lanka_Tourism_Analysis.pbip             # Power BI Project entry point
│   ├── Sri_Lanka_Tourism_Analysis.pbix             # Standalone interactive Power BI report
│   ├── Sri_Lanka_Tourism_Analysis.Report/          # PBIR report definition & visuals
│   ├── Sri_Lanka_Tourism_Analysis.SemanticModel/   # TMDL tables, M queries, relationships, DAX
│   └── theme/
│       └── SriLankaTourismMinimal_Theme.json       # Reusable custom Power BI theme
├── documentation/
│   ├── 01_Data_Provenance.md
│   ├── 02_Decision_Memo.md
│   ├── 03_Personal_Twist_and_Week3_Record.md
│   ├── 04_AI_Usage_Declaration.md
│   └── 05_Analysis_Methodology.md
├── reports/
│   └── Final_Analytical_Report.md
├── screenshots/
│   ├── dashboard/
│   └── data_validation/
└── submission/
    └── README.md
```

---

## 14. How to Open the Project

### Option A — Quick Exploration (No Refresh Needed)
1. Download or clone this repository.
2. Open [`powerbi/Sri_Lanka_Tourism_Analysis.pbix`](powerbi/Sri_Lanka_Tourism_Analysis.pbix) in **Power BI Desktop**.
3. Explore the `Overview` page and right-click any country bar on **Top 10 Tourism Source Markets** → **Drill through** → **Country Detail**.

### Option B — Open & Refresh the PBIP Developer Project
1. Open [`powerbi/Sri_Lanka_Tourism_Analysis.pbip`](powerbi/Sri_Lanka_Tourism_Analysis.pbip) in **Power BI Desktop** (ensure *Power BI Project (.pbip) save option* is enabled in Preview features if using an older release).
2. To refresh directly from the included Excel files:
   - Go to **Home → Transform data → Edit parameters**.
   - Set **`RawDataFolder`** to the full local path of this repository's `data\raw` folder (for example, `C:\Projects\Sri-Lanka-Tourism-Performance-Analysis\data\raw`).
   - Click **OK**, then click **Refresh**.

---

## 15. Author Information

- **Author:** `[REQUIRED: Full Name]`
- **Student Index:** `22CIS0260`
- **GitHub / Portfolio:** `[REQUIRED: GitHub Profile / LinkedIn URL]`
