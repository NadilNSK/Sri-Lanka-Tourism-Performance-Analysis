# One-Page Data Provenance Sheet

**Student Index:** `22CIS0260` | **Scenario:** Sri Lanka Tourism (2021–2025) | **Stakeholder / Question:** `[REQUIRED: Fill from brief]`

---

## 1. Verified Data Sources & File Inventory

### Source 1 — Monthly International Tourist Arrivals by Country
- **Official Publisher:** Sri Lanka Tourism Development Authority (SLTDA), Research & International Relations Division (compiled from Department of Immigration & Emigration records).
- **Official Portal URL:** `https://www.sltda.gov.lk/en` (Monthly Tourist Arrivals Reports)
- **Access / Download Dates:** Local file creation timestamps: `2026-11-03 14:55–14:56` (`[REQUIRED: Confirm historical web download date(s) if earlier]`).
- **Usage Conditions:** Public statistical release; per `https://www.sltda.gov.lk` Terms of Use, content is SLTDA copyright, provided "as-is" for informational/academic use without commercial redistribution.
- **Loaded Raw Files in `data/raw/` (`Tourist_Arrivals_5Y`, `11,456` rows, Jan 2021 – Dec 2025, `205` countries):**
  1. `Tourist Arrival - January to December 2021549178717.xlsx` (`Sheet1`, `194,495` arrivals)
  2. `Tourist Arrivals All Countries - 2022(Jan - Dec)862066154.xlsx` (`Jan ~ Dec`, `719,978` arrivals)
  3. `All Countries 2023 ( Jan _ Dec).xlsx` (`Sheet1`, `1,487,303` arrivals)
  4. `All-Countries-2024-Jan-Dec.xlsx` (`Sheet1`, `2,053,465` arrivals)
  5. `All_Countries_Jan_ Dec_ 2025 Final.xlsx` (`All Country`, `2,362,521` arrivals)
- **Out-of-Scope Historical Files (Excluded from Repository):** 2018, 2019, 2020, and partial Jan–Sep 2026 files are archived outside this portfolio repository. **Scope Rationale:** `[REQUIRED: Confirm 5 complete post-pandemic recovery years 2021–2025]`.

### Source 2 — Monthly Earnings from Tourism (USD Million)
- **Official Publisher:** Central Bank of Sri Lanka (CBSL) — Statistical Tables for the External Sector (**Table 2.14.1: Earnings from Tourism**), compiled from SLTDA surveys (footnote `(a)`).
- **Official Portal URL:** `https://www.cbsl.gov.lk/en/statistics/statistical-tables/external-sector`
- **Access / Download Date:** Release stamp in filename `20261030`; local timestamp `2026-11-03 18:11:50` (`[REQUIRED: Confirm historical web download date if earlier]`).
- **Usage Conditions:** Official CBSL public statistical release (`https://www.cbsl.gov.lk`), used with attribution for academic analysis.
- **Loaded Raw File in `data/raw/` (`Tourism_Earnings`, `60` rows, Jan 2021 – Dec 2025):** `table2.14.1_20261030_e.xlsx` (`Sheet1`, raw 2009–Sep 2026; filtered to 2021–2025 = `USD 10,099.01 Mn`). Footnotes note `(b)` 2026 provisional and `(c)` May 2026 retrospective revision from Jan 2026 onwards (2021–2025 unaffected).

---

## 2. Transformations, Semantic Model Structure & Limitations
- **Power Query Cleaning:** Parameterized `RawDataFolder`; promoted multi-row headers; removed blank/header/`Total` rows; unpivoted 12 monthly columns to `(Country, Month, Arrivals, Year, MonthStart, MonthNumber)`; trimmed/cleaned text; collapsed double spaces; standardized confirmed country variants using exact whole-cell `Replacer.ReplaceValue` (including `Cote d'lvoire` → `Cote d'Ivoire`).
- **Star Schema (4 Tables, 3 Active `1:*` Relationships):** Facts `Tourist_Arrivals_5Y` (`11,456` rows, Country × Month) and `Tourism_Earnings` (`60` rows, National × Month); Dimensions `Dim_Country` (`205` unique countries) and `Dim_Month` (`1,826` daily dates `2021-01-01`–`2025-12-31`, `dataCategory: Time`, `Date` `isKey`).
- **Key Limitations:** (1) `Tourism_Earnings` is national-level only and **never** attributed to individual countries; (2) 2021 reflects COVID-19 travel restrictions (`2,777` zero-arrival country-month rows across 2021–2025); (3) 2024 raw file lists ambiguous `Congo` (`33` arrivals) without distinguishing Republic of Congo vs. DRC, preserved separately; (4) some small territories appear in fewer than 5 years.
