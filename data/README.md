# Source Datasets (`data/raw/`)

This folder contains the **6 original, unmodified Excel workbooks** used by the **Sri Lanka Tourism Performance Analysis (2021–2025)** Power BI semantic model.

## File Inventory

| File Name | Source | Sheet Loaded | Scope | Verified Metric |
|---|---|---|---|---|
| `Tourist Arrival - January to December 2021549178717.xlsx` | SLTDA | `Sheet1` | Jan–Dec 2021 | `194,495` arrivals |
| `Tourist Arrivals All Countries - 2022(Jan - Dec)862066154.xlsx` | SLTDA | `Jan ~ Dec` | Jan–Dec 2022 | `719,978` arrivals |
| `All Countries 2023 ( Jan _ Dec).xlsx` | SLTDA | `Sheet1` | Jan–Dec 2023 | `1,487,303` arrivals |
| `All-Countries-2024-Jan-Dec.xlsx` | SLTDA | `Sheet1` | Jan–Dec 2024 | `2,053,465` arrivals |
| `All_Countries_Jan_ Dec_ 2025 Final.xlsx` | SLTDA | `All Country` | Jan–Dec 2025 | `2,362,521` arrivals |
| `table2.14.1_20261030_e.xlsx` | CBSL (Table 2.14.1) | `Sheet1` | Filtered to 2021–2025 | `USD 10,099.01 Mn` |

## Refreshing in Power BI Desktop

All Power Query M scripts reference the `RawDataFolder` parameter in `powerbi/Sri_Lanka_Tourism_Analysis.SemanticModel/definition/expressions.tmdl`.

1. Open `powerbi/Sri_Lanka_Tourism_Analysis.pbip` in Power BI Desktop.
2. Go to **Home → Transform data → Edit parameters**.
3. Set **`RawDataFolder`** to your local absolute path to this `data\raw` directory.
4. Click **OK** and **Refresh**.

> **Note:** Do not rename the Excel files or alter their internal sheet names; the M queries reference these exact official filenames.
