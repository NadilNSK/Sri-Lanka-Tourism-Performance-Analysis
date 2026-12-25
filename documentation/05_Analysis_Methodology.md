# Analysis Methodology, Semantic Model & Validation Record

**Project:** Sri Lanka Tourism Performance Analysis (2021–2025)  
**Student Index:** `22CIS0260`

---

## 1. ETL & Power Query Pipeline (`M`)

- **Source Portability:** All 6 Excel ingestion queries (`Arrivals_2021` through `Arrivals_2025`, plus `Tourism_Earnings`) read from a single Power Query text parameter, `RawDataFolder`, eliminating hardcoded file paths inside individual queries.
- **Arrivals Standardization (`Tourist_Arrivals_5Y`):**
  - Handles annual sheet-name and header-row variations (`Sheet1`, `Jan ~ Dec`, `All Country`).
  - Filters out blank rows, repeated header rows, and summary `Total` rows.
  - Unpivots monthly columns into normalized `(Country, Month, Arrivals, Year, MonthStart, MonthNumber)` rows.
  - Cleans text (`Text.Trim`, `Text.Clean`), collapses double spaces (`"  "` → `" "`), and applies 34 exact whole-cell `Replacer.ReplaceValue` mappings to prevent substring corruption (yielding `205` distinct countries with `0` corrupted names).
  - Preserves ambiguous 2024 `Congo` (`33` arrivals) separately rather than guessing between Republic of Congo and DRC.
- **Earnings Standardization (`Tourism_Earnings`):**
  - Extracts the 12 monthly rows from CBSL Table 2.14.1 (`Sheet1`), selects `2021–2025`, unpivots to `(Month, Year, Earnings_USD_Mn)`, and constructs `MonthStart` (`01 MMM YYYY`).

---

## 2. Star Schema & Date Table Design

- **Fact Tables:**
  - `Tourist_Arrivals_5Y` (`11,456` rows, Country × Month grain)
  - `Tourism_Earnings` (`60` rows, National × Month grain)
- **Dimension Tables:**
  - `Dim_Country` (`205` distinct standardized countries)
  - `Dim_Month` (`1,826` contiguous daily dates from `2021-01-01` to `2025-12-31`, `dataCategory: Time`, `Date` marked `isKey`, `Month` sorted by `MonthNumber`, `Quarter` sorted by `QuarterNumber`, `SummarizeBy = None` on `Year`/`MonthNumber`/`QuarterNumber`, Auto Date/Time disabled).
- **Relationships (3 active, `Many-to-One`, single-direction):**
  - `Tourist_Arrivals_5Y[Country]` → `Dim_Country[Country]`
  - `Tourist_Arrivals_5Y[MonthStart]` → `Dim_Month[Date]`
  - `Tourism_Earnings[MonthStart]` → `Dim_Month[Date]`
- **Grain Isolation:** `Dim_Country` has no relationship path to `Tourism_Earnings`, ensuring national earnings remain unaffected by country-level selections or drill-through filters.

---

## 3. DAX Measures

- **Core Analytical Measures:**
  - `Total Arrivals = SUM(Tourist_Arrivals_5Y[Arrivals])`
  - `Average Monthly Arrivals = DIVIDE([Total Arrivals], DISTINCTCOUNT(Dim_Month[MonthStart]))`
  - `Total Earnings USD Mn = SUM(Tourism_Earnings[Earnings_USD_Mn])`
- **Dynamic UI Header Measures:**
  - `Selected Country Label` — Displays the single active drill-through country or `"All Source Markets"`.
  - `Selected Period Label` — Displays the active year (`"2025"`) or year span (`"2021 - 2025"`).

---

## 4. Dashboard Design System (`SriLankaTourismMinimal_Theme.json`)

- **Grid & Canvas:** `1920 × 1080`, `48px` outer margins, `24px` gutters, flat `#FFFFFF` cards with `1px` `#E2E8F0` borders, `10px` radius, zero drop shadows on a `#F8FAFC` canvas.
- **Color Hierarchy:** Primary text `#101828`, secondary `#64748B`, muted footer `#94A3B8`, primary teal accent `#0F766E` (Arrivals), secondary teal accent `#14B8A6` (National Earnings).
- **Pages:** `Overview` (`9` visuals, active landing page) and `Country Detail` (`9` visuals, drill-through on `Dim_Country[Country]` with native `Back` button, `0` overlapping or out-of-bounds visuals).

---

## 5. Live Runtime Validation Summary (15/15 Passed)

Executed against the live Power BI Analysis Services engine via TOM & ADOMD:
- All 4 tables `PartitionState = Ready` with `0` errors (`11,456` arrivals, `60` earnings, `1,826` dates, `205` countries, `0` corrupted country names).
- `0` unmatched relationship keys across all 3 relationships.
- Exact reconciliation against raw Excel totals: `6,817,762` arrivals (`2021: 194,495`, `2022: 719,978`, `2023: 1,487,303`, `2024: 2,053,465`, `2025: 2,362,521`) and `USD 10,099.01 Mn` earnings (`2021: 506.90`, `2022: 1,136.31`, `2023: 2,067.96`, `2024: 3,168.60`, `2025: 3,219.24`).
- Verified `Average Monthly Arrivals` across full period (`113,629.37`), 2025 (`196,876.75`), India (`23,843.35`), and UK 2024 (`14,861.58`).
- Verified national earnings country isolation (`India` context = `10,099.01`; `UK & 2024` context = `3,168.60`).
