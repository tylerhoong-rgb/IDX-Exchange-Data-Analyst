 # IDX Exchange Data Analyst
 
End-to-end real estate analytics built on California Regional MLS (CRMLS) residential data. The repo covers the full workflow: ingesting raw listing and sold records, cleaning and enriching them, flagging data-quality issues, and preparing a trimmed dataset that powers Tableau market and competitive dashboards and a one-page market intelligence report.
 
## Read Me Table of Contents
- [Project Overview](#project-overview)
- [Data](#data)
- [Data Quality Flags](#data-quality-flags)
- [Tableau Dashboards](#tableau-dashboards)
- [Market Intelligence Report](#market-intelligence-report)
- [Repository Structure](#repository-structure)
- [Getting Started](#getting-started)
- [Tech Stack](#tech-stack)
 
## Project Overview
 
The project answers questions such as:
- How are median home prices, days on market, and sold-to-list ratios trending for a given county, city, or ZIP code?
- How do new listings compare with closed sales?
- Which agents and brokerages lead the market by volume and units?
 
## Data
| Dataset | Description |
|---|---|
| CRMLS Sold (Residential) | Closed residential transactions: prices, dates, property attributes, listing agent and office |
| CRMLS Listing (Residential) | Residential listings with contract dates and attributes |
| 30-year fixed mortgage rate | Joined to each record as `rate_30yr_fixed` `[TODO: name the source, e.g. Freddie Mac PMMS via FRED]` |
 
- **Coverage:** California residential records, January 2024 to April 2026 (about 400K-550K rows per file).
- **Raw data is not included in this repo** .
 
| Stage | Script | What it does |
|---|---|---|
| Week 1 | `week1.py` | Concatenates all monthly CRMLS files from January 2024 through the most recently completed month into two combined datasets (listings and sold), filters both to `PropertyType == 'Residential'`, and saves them as CSVs. Row counts are confirmed before and after concatenation and before and after the Residential filter. |
| Weeks 2-3 | `week2.py` | Documents the unique property types found and the filtering logic applied, with a null-count summary table and a missing-value report flagging columns above 90% null. Produces a numeric distribution summary (min, max, mean, median, percentiles) for `ClosePrice`, `LivingArea`, and `DaysOnMarket`, then saves the filtered dataset as a CSV. |
| Weeks 2-3 | `week3.py` | Fetches the 30-year fixed mortgage rate series (`MORTGAGE30US`) directly from FRED, resamples it to monthly averages, and merges it onto both the sold and listing datasets using a `year_month` key. Includes a validation check that no null rate values remain after the merge, and saves both enriched datasets as CSVs. |
| Weeks 4-5 | `week4.py` | Produces the cleaned, analysis-ready dataset and documents every transformation and why. Reports before and after row counts, data type confirmations, date-consistency flag counts, and a geographic data quality summary of invalid coordinate records. |
| Week 6 | `week6.py` | Engineers the core metrics: price ratio, close-to-original-list ratio, price per sq ft (PPSF), days on market, `yr_mo`, listing-to-contract days, and contract-to-close days. Includes a sample output table showing the new columns populated and at least one segmented summary table by property type or county. |
| Week 7 | `week7.py` | Adds data-quality flags (outliers, invalid values, duplicates, coordinates, date consistency) and produces the **Flagged** datasets. |
| Weeks 8-12 prep | `trim_for_tableau.py` | Trims the Flagged datasets to the columns Tableau needs and consolidates flags into clean boolean filters. |
 
Weekly write-ups live in [`WeeklySummary/`](WeeklySummary).
 
### `trim_for_tableau.py`
Creates a Tableau-ready *view* of the data without changing the pipeline:
- Keeps identity, date, geography, property, derived-metric, competitive (agent and office), economic, and quality-flag columns.
- Drops columns that are 100% null, duplicated, constant, or not used by any dashboard (for example `SchoolDistrict`, `price_ratio`, `days_on_market`, and school and amenity fields).
- Consolidates the four coordinate flags into `bad_coordinates_flag` and the three date-consistency flags into `date_issue_flag`.
- Reads and writes CSV. Loading the equivalent `.xlsx` files took roughly 260-290 seconds each, so CSV is recommended throughout.
 
**Outputs:** `CRMLSSold_Residential_Tableau.csv` and `CRMLSListing_Residential_Tableau.csv`.
Weekly write-ups live in [`WeeklySummary/`](WeeklySummary).
 
### `trim_for_tableau.py`
Creates a Tableau-ready *view* of the data without changing the pipeline:
- Keeps identity, date, geography, property, derived-metric, competitive (agent and office), economic, and quality-flag columns.
- Drops columns that are 100% null, duplicated, constant, or not used by any dashboard (for example `SchoolDistrict`, `price_ratio`, `days_on_market`, and school and amenity fields).
- Consolidates the four coordinate flags into `bad_coordinates_flag` and the three date-consistency flags into `date_issue_flag`.
- Reads and writes CSV. Loading the equivalent `.xlsx` files took roughly 260-290 seconds each, so CSV is recommended throughout.
 
**Outputs:** `CRMLSSold_Residential_Tableau.csv` and `CRMLSListing_Residential_Tableau.csv`.
 
## Data Quality Flags
| Flag | Meaning |
|---|---|
| `any_outlier_flag` | Record is an outlier or has an invalid value (union of the individual outlier and invalid-value checks from Week 7) |
| `duplicate_listing_key_flag` | Duplicate `ListingKey` |
| `bad_coordinates_flag` | Missing, zero, positive-longitude, or implausible coordinates (used to exclude bad points from ZIP heat maps) |
| `date_issue_flag` | Listing or purchase date after close, or a negative timeline |
 
The dashboards use a **Data Quality = Clean** filter, which excludes records with any of the outlier, duplicate, or date flags. In Los Angeles County this removes about 25% of sold records.
 
## Tableau Dashboards
Two workbooks are built from the trimmed CSVs:
- **`market_analysis_dashboards.twbx`:** median close price, days on market, price per sq ft, close-to-original-list ratio, new listings vs. closed sales, YoY views, property-type views, and a mortgage-rate overlay.
- **`competitive_analysis.twbx`:** Top 100 listing agents and offices by volume and units, office depth and speed, and ZIP-level heat maps.
 
They can be found on my profile here: https://public.tableau.com/app/profile/tyler.hoong/vizzes
 
## Market Intelligence Report
A 2-page report for any county, city, or ZIP code covering market overview, pricing trends, market activity, competitive landscape, and key takeaways. 
 
## Repository Structure
```
IDX-Exchange-Data-Analyst/
├── WeeklySummary/          # Weekly progress write-ups
├── week1.py ... week7.py   # Pipeline stages (no week5 script)
├── trim_for_tableau.py     # Builds the Tableau-ready CSVs
├── .gitignore
└── README.md
```
 
## Getting Started
1. Clone the repo and install dependencies:
   ```bash
   git clone https://github.com/tylerhoong-rgb/IDX-Exchange-Data-Analyst.git
   cd IDX-Exchange-Data-Analyst
   pip install pandas openpyxl   # [TODO: add any other packages the weekly scripts import, e.g. geopandas]
   ```
2. Place the raw CRMLS files in the input folder
3. Run the pipeline in order:
   ```bash
   python week1.py
   python week2.py
   python week3.py
   python week4.py
   python week6.py
   python week7.py
   python trim_for_tableau.py
   ```
4. Open the generated `*_Tableau.csv` files in Tableau and apply the **Data Quality = Clean** filter.
 
By default, `trim_for_tableau.py` reads from `Week7 Output/` and writes to `Final/`. It has a `USE_EXCEL_INPUT` setting for `.xlsx` input, but CSV is much faster.
 
## Tech Stack
Python (pandas), Tableau, Git/GitHub `[TODO: add anything else, e.g. geopandas, matplotlib]`
 
## Author
Tyler Hoong ([@tylerhoong-rgb](https://github.com/tylerhoong-rgb))
 
