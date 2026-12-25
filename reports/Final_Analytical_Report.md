# Final Analytical Report — Sri Lanka Tourism Performance (2021–2025)

**Student Index:** `22CIS0260`  
**Data Sources:** SLTDA Monthly Tourist Arrivals (`2021–2025`) & CBSL External Sector Table 2.14.1 (`USD Million`)  
**Verification Basis:** Live Power BI Semantic Model (`11,456` arrival rows, `60` earnings rows, `205` countries, `1,826` daily dates; 15/15 live validation checks passed).

---

## 1. Annual Performance Summary (2021–2025)

| Year | Total Arrivals | YoY Arrivals Change | Avg. Monthly Arrivals | Total Earnings (USD Mn) | YoY Earnings Change |
|---|---:|---:|---:|---:|---:|
| 2021 | 194,495 | — (base) | 16,207.92 | 506.90 | — (base) |
| 2022 | 719,978 | +270.2% | 59,998.17 | 1,136.31 | +124.2% |
| 2023 | 1,487,303 | +106.6% | 123,941.92 | 2,067.96 | +82.0% |
| 2024 | 2,053,465 | +38.1% | 171,122.08 | 3,168.60 | +53.2% |
| 2025 | 2,362,521 | +15.1% | 196,876.75 | 3,219.24 | +1.6% |
| **Total (2021–2025)** | **6,817,762** | **12.15× 2021** | **113,629.37** | **10,099.01** | **6.35× 2021** |

### Notable Trend
- Tourist arrivals grew every consecutive year from 2021 through 2025, crossing 2.0 million in 2024 and reaching `2,362,521` in 2025.
- In 2025, arrival volume increased `+15.1%` YoY while national tourism earnings increased `+1.6%` YoY (`USD 3,168.60 Mn` → `USD 3,219.24 Mn`). Because the dataset does not include length-of-stay or per-tourist expenditure breakdowns, the underlying spend-per-visitor driver is flagged as an analytical observation rather than speculated upon.

---

## 2. Top 10 Source Markets (2021–2025 Combined)

The Top 10 source markets represent **68.37%** (`4,661,612` arrivals) of Sri Lanka's total 5-year international arrivals:

| Rank | Source Market | Total Arrivals | Share of Total | Avg. Monthly Arrivals |
|---:|---|---:|---:|---:|
| 1 | India | 1,430,601 | 20.98% | 23,843.35 |
| 2 | Russian Federation | 694,164 | 10.18% | 11,569.40 |
| 3 | United Kingdom | 622,537 | 9.13% | 10,375.62 |
| 4 | Germany | 454,573 | 6.67% | 7,576.22 |
| 5 | China | 339,637 | 4.98% | 5,660.62 |
| 6 | Australia | 301,841 | 4.43% | 5,030.68 |
| 7 | France | 296,098 | 4.34% | 4,934.97 |
| 8 | United States | 200,203 | 2.94% | 3,336.72 |
| 9 | Canada | 164,213 | 2.41% | 2,736.88 |
| 10 | Netherlands | 157,745 | 2.31% | 2,629.08 |

---

## 3. Seasonality & Monthly Peaks (2021–2025)

- **Peak Seasonal Months (5-Year Totals):**
  - **December:** `899,339` arrivals | `USD 1,300.61 Mn`
  - **March:** `675,055` arrivals | `USD 1,054.42 Mn`
  - **February:** `666,079` arrivals | `USD 1,053.07 Mn`
  - **November:** `652,613` arrivals | `USD 926.20 Mn`
  - **January:** `647,568` arrivals | `USD 1,052.08 Mn`
- **Trough Seasonal Months (5-Year Totals):**
  - **May:** `360,060` arrivals | `USD 465.52 Mn`
  - **June:** `386,569` arrivals | `USD 492.67 Mn`
  - **September:** `436,398` arrivals | `USD 591.89 Mn`
- **Highest Individual Months:**
  - **Dec 2025:** `258,928` arrivals (`USD 308.64 Mn`)
  - **Jan 2025:** `252,761` arrivals (`USD 400.67 Mn`)
  - **Dec 2024:** `248,592` arrivals (`USD 362.06 Mn`)

---

## 4. Data Limitations & Methodological Safeguards

1. **National-Only Earnings Grain:** CBSL Table 2.14.1 reports national monthly earnings only. The Power BI Star Schema enforces grain isolation so country selections never distort or split national earnings.
2. **2021 Pandemic Baseline:** 2021 reflects severe COVID-19 border restrictions (`2,777` zero-arrival country-month rows across the 5-year table).
3. **Ambiguous Source Label:** The 2024 SLTDA raw file contains an ambiguous `Congo` entry (`33` arrivals) without distinguishing Republic of Congo vs. Democratic Republic of Congo; it is preserved separately rather than reassigned.
4. **Partial-Period Territories:** Some small territories appear in fewer than all five calendar years in raw SLTDA releases.
