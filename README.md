# Netflix Data Analysis Internship - Week 1

## Project Overview

This project documents Week 1 of a four-week data analysis internship using the Netflix Movies and TV Shows dataset.

The main objective was to inspect the dataset, identify data-quality issues, clean the data, validate corrections, and prepare it for further analysis.

## Dataset Source

- **Dataset:** Netflix Movies and TV Shows
- **Dataset creator:** Shivam Bansal
- **Source:** [Kaggle - Netflix Movies and TV Shows](https://www.kaggle.com/datasets/shivamb/netflix-shows)
- **Records:** 7,998
- **Columns:** 12
- **Show ID range:** s810 to s8807

The supplied file represents a subset of the dataset and should not be treated as the complete or current Netflix catalogue.

## Dataset Fields

1. `show_id`
2. `type`
3. `title`
4. `director`
5. `cast`
6. `country`
7. `date_added`
8. `release_year`
9. `rating`
10. `duration`
11. `listed_in`
12. `description`

## Tools Used

- Microsoft Excel - initial dataset examination and cleaning.
- Windows PowerShell - additional validation, correction documentation, and evidence generation.
- Git and GitHub - project version control.

## Data Cleaning

The following operations were documented during the cleaning process:

| Data-quality issue | Cleaning action |
|---|---|
| Text whitespace | Inspected and trimmed leading/trailing whitespace |
| Duplicate IDs | Checked `show_id`; no duplicate IDs found |
| Missing directors | Replaced with `Unknown` |
| Missing cast | Replaced with `Not Available` |
| Missing countries | Replaced with `Unknown` |
| Missing ratings | Replaced with `Not Rated` |
| Missing dates | Replaced with `Unknown` |
| Missing duration | Replaced with `Unknown` |
| Date formatting | Standardized to `YYYY-MM-DD` where applicable |
| Release year | Checked numeric values; observed range 1925-2021 |
| Content type | Standardized capitalization |
| Duration | Reviewed duration formatting |
| Text encoding | Repaired common encoding issues where possible |

The dataset retained 7,998 records and 12 columns.

## Additional Validation and Corrections

During additional validation, three movie records were found to have duration values incorrectly stored in the `rating` column.

| Show ID | Title | Original rating | Corrected rating | Corrected duration |
|---|---|---|---|---|
| s5542 | Louis C.K. 2017 | 74 MIN | Not Rated | 74 min |
| s5795 | Louis C.K.: Hilarious | 84 MIN | Not Rated | 84 min |
| s5814 | Louis C.K.: Live at the Comedy Store | 66 MIN | Not Rated | 66 min |

The three duration values were moved into the correct column, and their ratings were marked as `Not Rated`.

Content type capitalization was also standardized from `Tv Show` to `TV Show`.

### Correction Documentation

A total of 2,384 correction records were documented:

- 2,381 content-type capitalization standardizations.
- 3 rating and duration corrections.

These represent documented correction operations, not missing-value counts.

The detailed correction log is available in:

`analysis/cleaning_corrections.csv`

## Dataset Summary

| Content type | Number of titles |
|---|---:|
| Movies | 5,617 |
| TV Shows | 2,381 |
| **Total** | **7,998** |

## Validation Results

The additional validation process reported:

| Validation check | Result |
|---|---:|
| Total records | 7,998 |
| Total columns | 12 |
| Duplicate show IDs | 0 |
| Remaining rating anomalies | 0 |
| Blank cells after cleaning | 0 |

Missing values were represented using labels such as `Unknown`, `Not Available`, and `Not Rated`. Therefore, zero blank cells does not mean that the original dataset contained no missing information.

## Questions Prepared for Analysis

1. How many movies and TV shows are present?
2. Which release year has the highest number of titles?
3. Which countries contribute the largest number of Netflix titles?
4. What are the most common genres and categories?
5. How are titles distributed across content ratings?

These questions will guide the upcoming analysis activities.

## Project Structure

```text
Netflix-Data-Analysis-Internship/
|
|-- README.md
|-- README_backup_before_update.md
|
|-- data/
|   |-- Netflix_Cleaned.csv
|   |-- Netflix_Cleaned.xlsx
|   |-- Netflix_Validated.csv
|
|-- analysis/
|   |-- before_after_comparison.csv
|   |-- cleaning_corrections.csv
|   |-- data_quality_summary.csv
|   |-- missing_value_audit.csv
|   |-- validation_report.txt
|
|-- reports/
|   |-- Week1_Netflix_Data_Cleaning_Report.docx
|
|-- screenshots/
    |-- before_cleaning.png
    |-- after_cleaning.png
    |
    |-- Phase6_Evidence/
        |-- 00_Evidence_Index.txt
        |-- 01_Before_After_Corrections.txt
        |-- 02_Data_Quality_Summary.txt
        |-- 03_Missing_Value_Audit.txt
        |-- 04_Cleaning_Correction_Summary.txt
        |-- 05_Full_Correction_Log.csv
```

## Important Project Files

| File | Purpose |
|---|---|
| `Netflix_Cleaned.csv` | Original cleaned dataset |
| `Netflix_Cleaned.xlsx` | Excel version of the cleaned dataset |
| `Netflix_Validated.csv` | Dataset after additional validation corrections |
| `before_after_comparison.csv` | Before-and-after correction comparison |
| `cleaning_corrections.csv` | Detailed correction log |
| `data_quality_summary.csv` | Overall data-quality summary |
| `missing_value_audit.csv` | Missing-value audit |
| `validation_report.txt` | Validation results |
| `Week1_Netflix_Data_Cleaning_Report.docx` | Week 1 report |

## Evidence

The `screenshots` folder contains the existing before-cleaning and after-cleaning PNG files.

The `Phase6_Evidence` folder contains additional supporting evidence in TXT and CSV formats, including:

- Before-and-after correction details.
- Data-quality summary.
- Missing-value audit.
- Cleaning correction summary.
- Full correction log.

The TXT and CSV files are supporting evidence, not screenshots.

## Planned Work for Weeks 2-4

| Week | Planned activities |
|---|---|
| Week 2 | Excel formulas and two pivot tables |
| Week 3 | Five charts and a dashboard |
| Week 4 | Final report, six evidence-based findings, and three recommendations |

These activities are planned and should not be considered completed until the corresponding work has been performed and verified.

## Dataset Limitations

- The supplied dataset contains 7,998 records.
- It represents a subset identified by show IDs s810 through s8807.
- It does not represent a live Netflix catalogue.
- Missing source values were replaced with descriptive labels.
- Future findings should be interpreted within the scope of this dataset.

## Project Links

- **GitHub Repository:** https://github.com/vikrantdhami/Netflix-Data-Analysis-Internship
- **Kaggle Dataset:** https://www.kaggle.com/datasets/shivamb/netflix-shows
- **Google Drive Report:** https://drive.google.com/file/d/1QxQPj1BsFUdz-AiRz7WupqPmWeslfzlL/view?usp=sharing

**Google Drive access has not yet been independently verified.** Test the link in a private browser window before sharing it with the evaluator.
