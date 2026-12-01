# Netflix Data Analysis Internship --- Week 1

## Project Overview

This repository documents Week 1 of a four-week data analysis internship
project using the **Netflix Movies and TV Shows** dataset. The Week 1
task focused on finding a dataset, understanding its structure,
identifying data-quality issues, cleaning the data, and preparing
questions for further analysis.

The cleaned dataset is intended to be the starting point for the
analysis activities planned for Weeks 2--4.

## Dataset Source

-   **Dataset:** Netflix Movies and TV Shows
-   **Dataset creator listed in the report:** Shivam Bansal
-   **Source:** Kaggle
-   **Dataset page:**
    https://www.kaggle.com/datasets/shivamb/netflix-shows

The file used for this project contains **7,998 records and 12
columns**. The report identifies it as a subset of the full dataset,
with show IDs ranging from **s810 through s8807**. Therefore, the
results in this project describe the supplied subset, not necessarily
the entire Netflix catalogue or every record in the original Kaggle
dataset.

## Dataset Fields

The 12 fields recorded in the report are:

1.  `show_id`
2.  `type`
3.  `title`
4.  `director`
5.  `cast`
6.  `country`
7.  `date_added`
8.  `release_year`
9.  `rating`
10. `duration`
11. `listed_in`
12. `description`

## Tool Used

-   **Microsoft Excel** --- used for examining and cleaning the dataset.

The Week 1 report documents the cleaning work and includes
before-cleaning and after-cleaning sample screenshots.

## Data Cleaning Performed

The following operations are documented in the Week 1 report:

  -----------------------------------------------------------------------
  Data-quality check or change        Action recorded
  ----------------------------------- -----------------------------------
  Dataset structure                   Confirmed 7,998 records and 12
                                      columns

  Text whitespace                     Trimmed leading and trailing
                                      whitespace from text fields

  Duplicate IDs                       Checked `show_id`; no duplicate IDs
                                      were found, so no records were
                                      removed

  Missing directors                   Replaced 2,368 blank values with
                                      `Unknown`

  Missing cast                        Replaced 745 blank values with
                                      `Not Available`

  Missing countries                   Replaced 572 blank values with
                                      `Unknown`

  Missing ratings                     Replaced 4 blank values with
                                      `Not Rated`

  Missing dates                       Converted `date_added` to
                                      `YYYY-MM-DD`; labeled 10 missing
                                      dates `Unknown`

  Release year                        Converted `release_year` to a
                                      numeric/integer field; observed
                                      range was 1925--2021

  Content type                        Standardized capitalization to
                                      `Movie` and `TV Show`

  Duration                            Normalized duration spacing;
                                      labeled 3 blank duration values
                                      `Unknown`

  Text encoding                       Repaired common text-encoding
                                      issues in names and punctuation
                                      where conversion was possible
  -----------------------------------------------------------------------

The report states that the dataset remained at **7,998 records × 12
columns** after cleaning.

## Initial Dataset Overview

The Week 1 report records the following content counts:

  Content type     Number of records
  -------------- -------------------
  Movies                       5,617
  TV Shows                     2,381
  **Total**                **7,998**

These are the initial counts reported for the supplied dataset.

## Questions Prepared for Further Analysis

The following five questions were written in the Week 1 report:

1.  How many movies and TV shows are present in the dataset?
2.  Which release year has the highest number of titles?
3.  Which countries contribute the largest number of Netflix titles?
4.  What are the most common genres/categories?
5.  How are titles distributed across content ratings?

These questions are intended to guide the calculations and visual
analysis in the later internship weeks.

## Evidence and Deliverables

The Week 1 report includes:

-   A before-cleaning sample screenshot.
-   An after-cleaning sample screenshot.
-   A description of the cleaning operations.
-   The five questions prepared for analysis.
-   The initial Movies and TV Shows counts.

Suggested repository locations for the evidence and deliverables:

``` text
Netflix-Data-Analysis-Internship/
├── README.md
├── data/
│   ├── Netflix_Cleaned.csv
│   └── Netflix_Cleaned.xlsx
├── reports/
│   └── Week1_Netflix_Data_Cleaning_Report.docx
└── screenshots/
    ├── before_cleaning.png
    └── after_cleaning.png
```

The filenames above are the recommended repository layout. If your local
files have different names, keep the actual filenames consistent with
the files you upload.

## Dataset File Link

A Google Drive link was supplied in the Week 1 report:

https://drive.google.com/file/d/1QxQPj1BsFUdz-AiRz7WupqPmWeslfzlL/view?usp=sharing

**Access note:** The link has not been independently verified. Before
submitting the project, test it in a private/incognito browser window
and confirm that the instructor can open the file. If access is
restricted, change the file's General access setting to **Anyone with
the link --- Viewer**, if permitted by your institution and applicable
sharing rules.

## Planned Work for Weeks 2--4

The following work is planned, not yet reported as completed:

-   **Week 2 --- Formulas and Pivot Tables:** Use spreadsheet formulas
    and two pivot tables to answer the analysis questions with numerical
    results.
-   **Week 3 --- Charts and Dashboard:** Create five different charts,
    write a short insight for each, and assemble a dashboard with charts
    and three key numbers.
-   **Week 4 --- Findings and Recommendations:** Prepare a final report
    with six numeric or chart-supported findings, three recommendations,
    and a limitations section.

Future results should be added only after the corresponding analysis has
been completed and checked.

## Scope and Limitations

-   This project uses the 7,998-record subset described in the Week 1
    report.
-   The report identifies the subset by the show ID range `s810` through
    `s8807`.
-   The dataset describes Netflix titles represented in the supplied
    file; it should not be treated as a live or complete catalogue.
-   Missing values were replaced with labels such as `Unknown`,
    `Not Available`, and `Not Rated`. These labels indicate unavailable
    source values; they do not establish the missing information.
-   The Google Drive link requires an access test before it can be
    considered accessible to reviewers.

------------------------------------------------------------------------

**Project status:** Week 1 data collection and cleaning documented.
Weeks 2--4 are planned.
