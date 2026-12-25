# AI Usage Log and Academic Integrity Declaration

**Student Index:** `22CIS0260`  
**Course / Assignment:** Business Intelligence — Power BI Assignment

---

## 1. Record of AI Assistance

| Date | Tool / Model | Phase / Task | Purpose & Scope of Assistance | Verification & Student Action |
|---|---|---|---|---|
| 2026-11-25 | Antigravity AI Assistant | Phase 01: Progress Inspection | Read-only inspection of project folders, Excel headers/footers, evidence screenshots, and PBIR JSON metadata; gap analysis against assignment checklist. | Verified file list and gaps; no files modified; no DAX/M/visuals/memo generated. |
| 2026-11-25 | Antigravity AI Assistant | Phase 02: Semantic Model Diagnostics & Backup | Created backup copies and ran read-only TOM/ADOMD diagnostics on the local Power BI AS instance to inspect tables, relationships, M queries, DAX measures, and annual totals. | Cross-checked model totals against raw Excel totals (`2021–2025`); logged technical defects for correction. |
| 2026-11-25 | Antigravity AI Assistant | Phase 03: Regression Verification & Submission Organization | Evaluated editing interfaces (TOM, TMDL, PBIP, PBIR); ran DAX regression & filter-context checks; organized checklists, provenance draft, and validation screenshots. | Student to review findings and supply missing metadata/URLs, memo, twist, and video. |
| 2026-11-25 | Antigravity AI Assistant | Phase 04: PBIP (TMDL + PBIR) Technical Fixes & Validation | Updated TMDL and PBIR visual JSONs for summarization, `Cote d'Ivoire`, unused columns/queries, `RawDataFolder`, Date table compliance, card units, and visual titles. | Verified by `TmdlSerializer` and PBIR JSON checks. |
| 2026-11-25 | Antigravity AI Assistant | Phase 05 & 05B: Live Validation, Provenance & Country Fix | Ran live TOM/ADOMD validation (confirming totals/calendar/measures and detecting 6 substring-replacement country corruptions); researched official SLTDA/CBSL provenance; converted 34 country mappings in `Tourist_Arrivals_5Y.tmdl` to exact-match `Replacer.ReplaceValue`. | Verified via `TmdlSerializer` and PBIR JSON checks. |
| 2026-11-25 | Antigravity AI Assistant | Phase 06A: Minimalist SaaS Dashboard Redesign & Theme | Created pre-redesign backup; authored `SriLankaTourismMinimal_Theme.json`; redesigned `Overview` and `Country Detail` PBIR layouts on a 1920×1080 grid; cleared hardcoded `'India'` filter; added 2 UI-only display measures (`Selected Country Label`, `Selected Period Label`). | Verified Power BI Desktop saved PBIP cleanly; static QA passed. |
| 2026-11-25 | Antigravity AI Assistant | Phase 06B & 06C: Post-Save QA & Live Technical Sign-Off | Verified Power BI Desktop save, static PBIR/TMDL QA, and live AS engine refresh (`11,456` arrivals, `60` earnings, `1,826` dates, `205` countries, `0` corrupted names, 15/15 live TOM/ADOMD checks passed). | Technical development complete; final `.pbix` exported by student. |
| 2026-11-25 | Antigravity AI Assistant | Phase 08: Final Documentation & Provenance Packaging | Audited requirements; finalized factual provenance, verified decision memo numerical evidence, Personal Twist / Week 3 audit, and walkthrough checklist. | Student to complete memo prose, personal twist, Week 3 challenge, YouTube video, missing provenance fields, and sign declaration. |
| 2026-12-25 | Antigravity AI Assistant | Portfolio Reorganization & GitHub Packaging | Reorganized verified files into `Sri-Lanka-Tourism-Performance-Analysis/`, updated PBIP references and portable `RawDataFolder` parameter, authored portfolio `README.md`, `.gitignore`, and cleaned documentation without altering datasets, DAX, or visuals. | Student to review repository structure, add dashboard screenshots, and push to GitHub. |
| `[Add row if needed]` | `[Other AI tool, if any]` | `[Task]` | `[Describe any other AI assistance used earlier or later]` | `[How verified/edited]` |

---

## 2. Review & Disclosure of AI-Implemented Technical Corrections
1. **Power Query (`expressions.tmdl`, `Tourism_Earnings.tmdl`, `Tourist_Arrivals_5Y.tmdl`):** Added `RawDataFolder` parameter for source portability; removed unused queries/columns; standardized `Cote d'lvoire` → `Cote d'Ivoire`; converted 34 country mappings to exact whole-cell `Replacer.ReplaceValue` (keeping `Replacer.ReplaceText` only for `"  "` → `" "`); kept 2024 `Congo` separate.
2. **Semantic Model & Date Table (`Dim_Month.tmdl`, `Dim_Country.tmdl`, `relationships.tmdl`, `model.tmdl`):** Upgraded `Dim_Month` to a continuous daily calendar (`2021-01-01` to `2025-12-31`, `1,826` rows, `dataCategory: Time`, `Date` marked `isKey`), disabled Auto Date/Time, set `SummarizeBy = None` on numeric date columns, formatted measures (`#,0` / `#,0.00`), and added 2 UI-only header label measures (`Selected Country Label`, `Selected Period Label`).
3. **Report PBIR & Theme (`Sri_Lanka_Tourism_Analysis.Report`, `SriLankaTourismMinimal_Theme.json`):** Created custom minimalist teal/slate theme; redesigned `Overview` and `Country Detail` on a `1920×1080` grid with header/footer/navigation, exact display units, fixed `Dim_Month.Year` aggregation, and cleared hardcoded `'India'` filter.

*(Note: No AI-generated decision memo prose, recommendations, or fabricated data/evidence were inserted into the project.)*

---

## 3. Student Declaration (Unsigned — Student Must Complete)
I declare that the work submitted in this assignment is my own, that all AI assistance used has been truthfully documented above, and that I understand and can explain every dataset, transformation, relationship, DAX calculation, and visual in my Power BI file.

- **Student Name:** `[REQUIRED: Full Name]`
- **Index Number:** `22CIS0260`
- **Signature:** `[REQUIRED: Student Signature]`
- **Date:** `[REQUIRED: Date]`
