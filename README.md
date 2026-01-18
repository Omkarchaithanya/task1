# task1
# Netflix Movies and TV Shows – Data Cleaning Project

## Overview
This project cleans the "Netflix Movies and TV Shows" dataset (8,807 rows) to prepare it for analysis. The raw data contains missing values, inconsistent text, and non-standard formats. All cleaning was performed in **Microsoft Excel** following industry best practices.

## Files
- `Raw_Data.xlsx`: Original dataset from Kaggle (unmodified).
- `Cleaned_dataset.xlsx`: Final cleaned workbook with:
  - `Raw_Data` sheet (original)
  - `Working_Copy` (intermediate steps)
  - `Before_Dedup` (backup before deduplication)
  - `Cleaned_Data` (final output)
- `cleaned_dataset.csv`: CSV export of `Cleaned_Data` for use in Python, R, or Tableau.

## Cleaning Steps
1. **Handled Missing Values**:
   - `country`: Replaced blanks with `"Unknown"`.
   - `director` & `cast`: Left blank (common for TV shows).
   - `date_added`: Verified all entries present.
2. **Standardized Text**:
   - `title`: Applied `PROPER(TRIM(...))` for consistent casing.
   - `listed_in`: Removed extra spaces.
3. **Fixed Date Format**:
   - Converted `date_added` (e.g., `"25-Sep-21"`) to real Excel dates using `DATEVALUE(TEXT(..., "dd-mmm-yy"))`.
4. **Standardized Ratings**:
   - Mapped `"NR"` → `"Not Rated"`, `"UR"` → `"Unrated"`.
5. **Removed Duplicates**:
   - Checked by `show_id` (0 duplicates found).
6. **Added Quality Notes**:
   - Created `Data_Quality_Notes` column to document cleaning decisions (e.g., `"Country imputed."`, `"Rating standardized."`).

## Key Insights
- ~30% of entries have missing `director`/`cast` (normal for Netflix metadata).
- All `show_id` values are unique.
- Dates and ratings are now analysis-ready.

## How to Use
- Open `Cleaned_dataset.xlsx` for full audit trail.
- Use `cleaned_dataset.csv` for dashboards or statistical modeling.

## Tools Used
- Microsoft Excel (Formulas: `TRIM`, `PROPER`, `DATEVALUE`, `SWITCH`, `IF`)
