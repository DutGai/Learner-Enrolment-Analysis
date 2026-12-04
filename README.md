# Learner Enrolment Analysis: Retention, Performance and Access

An end-to-end analysis of 640 learner enrolment records from a data-skills training programme, taking raw, inconsistent records through cleaning to findings on completion, attendance, performance and digital access.

**Tools:** Python · Pandas · Jupyter Notebook
**Data:** 652 raw enrolment records, 26 March 2025 to 30 March 2026, six courses, six cohorts

---

## Table of Contents

1. [Executive Summary](#executive-summary)
2. [Business Problem](#business-problem)
3. [Dataset](#dataset)
4. [Methodology](#methodology)
5. [Key Findings](#key-findings)
6. [Recommendations](#recommendations)
7. [Limitations and Assumptions](#limitations-and-assumptions)
8. [Skills Demonstrated](#skills-demonstrated)
9. [Repository Structure](#repository-structure)

---

## Executive Summary

The programme's 640 clean enrolment records show an average attendance of **72.1%** and an average assessment score of **63.8 out of 100**. The main gap is retention: **fewer than half of records (46.7%) are completed, and 16.6% have dropped out**. Digital access is a second concern, since only **35.2%** of records have their own laptop.

| # | Finding |
|---|---------|
| 1 | **46.7% completed, 36.7% still active, 16.6% dropped out** (299, 235 and 106 records). |
| 2 | **Statistics is the largest course (135 records) and has the most dropouts (30, about 22%).** Excel has the best completion (about 59%). |
| 3 | **Excel leads on attendance (75.5%) and score (66.9). Power BI is lowest on both** (69.6% and 61.6) among named courses. |
| 4 | **Only 35.9% of scored records reach 70 or above**, 117 score below 50, and 58 records have attendance below 50%. |
| 5 | **Only 225 of 640 records (35.2%) have their own laptop.** 222 share a laptop and 149 use a phone only. |
| 6 | **Registrations arrive in waves**, peaking at 113 in March 2026, with three months showing no records. |

---

## Business Problem

The programme needs to understand how learners enrol, attend, perform and stay, so that it can improve **retention, attendance, academic performance and access to digital learning resources**. The analysis answers these questions:

1. How many unique learners and records are there, and how reliable is the data?
2. Which courses have the most learners, the best attendance and the highest scores?
3. How many records are completed, active or dropped, and how does this differ by course?
4. Which learners show low attendance or low scores and may need support?
5. Who are the learners (age) and what devices do they use?
6. How do cohorts and registration timing compare?

---

## Dataset

| Item | Detail |
|------|--------|
| Source file | `enrolment_records.csv` |
| Raw size | 652 rows × 9 columns |
| Columns | learner_id, registration_date, cohort, course, age, attendance_percent, assessment_score, status, device_access |
| Period | 26 March 2025 to 30 March 2026 |
| Clean size | 640 rows × 9 columns |
| Unique learner IDs | 319 (one learner can appear in several records) |

### Data quality issues found

| Issue | Scale |
|-------|-------|
| Exact duplicate rows | 12 |
| Cohort labels in mixed formats (`Cohort 1`, `cohort 1`, `C1`) | 18 spellings for 6 cohorts |
| Status labels in mixed formats (`Complete`, `Drop out`, `ACTIVE`, `Ongoing`) | 12 spellings for 4 statuses |
| Missing course | 5 |
| Missing device access | 44 |
| Impossible ages (0, -1, 150) and missing ages | 5 after dedup |
| Impossible attendance (-5, 105, 120) and missing attendance | 2 missing, plus 3 invalid |
| Impossible assessment scores (999) and missing scores | 10 missing, plus invalid values |

Impossible values distorted the raw statistics. Before cleaning, the average assessment score looked like **85.6** (maximum 999). After cleaning it is **63.8**.

---

## Methodology

The work is split into three notebooks that follow the standard analysis workflow.

### 1. Explore (`Exploring__Data__with__enrolments_records.ipynb`)
- Inspected shape, columns, data types and sample rows.
- Profiled missing values (9.2% of rows had at least one), duplicates and summary statistics.
- Checked categorical columns for inconsistent labels and numeric columns for impossible values.
- Wrote a reusable `quick_profile` summary of type, missing percentage and unique values per column.

### 2. Clean (`cleaning_enrolments_records_with__pandas.ipynb`)
- **Duplicates:** removed 12 exact duplicates (652 → 640).
- **Labels:** standardised cohort (`Cohort 1` to `Cohort 6`) and status (`Completed`, `Active`, `Ongoing`, `Dropped`).
- **Missing categories:** set missing course to `Unknown` and missing device access to `Unknown`.
- **Impossible values:** set ages of 0, -1 and 150, attendance below 0 or above 100, and scores outside 0 to 100 to missing.
- **Imputation:** filled missing age and attendance with the column median. Missing assessment scores were left as missing (25 records) instead of being guessed.
- **Types:** converted age to integer and registration date to datetime.
- Saved `enrolment_records_clean.csv`.

### 3. Analyse (`Analysing_Data_with_Enrolment.ipynb`)
- Counted records and unique IDs, and checked missing data by column.
- Used `groupby`, `value_counts`, `crosstab` and `pd.cut` to compare courses, cohorts, age groups, devices and statuses.
- Merged `Ongoing` into `Active` and standardised status labels before calculating completion and dropout rates.
- Analysed registrations by year and by month.

---

## Key Findings

### 1. Enrolment status
| Status | Records | Share of 640 |
|--------|--------:|-------------:|
| Completed | 299 | 46.7% |
| Active (includes Ongoing) | 235 | 36.7% |
| Dropped | 106 | 16.6% |

### 2. Courses
| Course | Records | Completed | Dropped | Avg attendance | Avg score |
|--------|--------:|----------:|--------:|---------------:|----------:|
| Statistics | 135 | 63 | 30 | 70.9% | 63.3 |
| Data Storytelling | 107 | 55 | 14 | 75.0% | 61.8 |
| SQL | 101 | 37 | 15 | 71.8% | 63.6 |
| Python | 101 | 46 | 16 | 70.5% | 66.4 |
| Excel | 96 | 57 | 11 | 75.5% | 66.9 |
| Power BI | 95 | 39 | 18 | 69.6% | 61.6 |

- Statistics has the most completions (63) and the most dropouts (30, about 22% of its records).
- SQL has the most active learners (49), so its low completion (about 37%) reflects many learners still in progress.
- Five records have an unknown course and are excluded from the table.

### 3. Attendance and performance
- Average attendance is **72.1%**, with 217 records (33.9%) at 80% or above and 58 records below 50%.
- Average score is **63.8**, ranging from 15 to 98. 221 of 615 scored records (35.9%) reach 70 or above, and 117 score below 50.

### 4. Learners and devices
- Average age is 31 (range 12 to 45). The largest groups are ages 21 to 30 (238 records) and 31 to 40 (237 records).
- Device access: own laptop 225, shared laptop 222, phone only 149, unknown 44.

### 5. Cohorts and timing
- Cohort 5 is the largest (117 records) and Cohort 3 the smallest (97).
- Average scores are similar across cohorts, from 61.3 (Cohort 1) to 65.5 (Cohort 3).
- 418 records registered in 2025 and 222 in 2026 (to March). March 2026 is the busiest month (113), followed by January 2026 (109).

---

## Recommendations

1. **Follow up with the 58 records below 50% attendance** through counselling or additional learning support.
2. **Give extra academic support to the 117 learners who scored below 50.**
3. **Widen access to computers and learning facilities** for learners without their own laptop.
4. **Focus retention efforts on the courses with the most dropouts**, starting with Statistics.

---

## Limitations and Assumptions

- **Records, not learners:** the 640 records cover 319 unique learner IDs, so rates describe enrolment records.
- **`Ongoing` treated as `Active`:** the cleaning notebook keeps 222 Active and 13 Ongoing separate. The analysis combines them into 235.
- **Median imputation:** missing or invalid ages and attendance values were replaced with the median, which pulls those records toward the middle.
- **Missing scores:** 25 records (3.9%) have no valid score, so score statistics cover 615 records.
- **Unknown values:** 44 records have unknown device access and 5 have an unknown course.
- **Attendance:** read as the share of expected sessions attended. The definition should be confirmed.
- **Age group bins:** the bins are right-inclusive, so the group labelled "20-30" holds ages 21 to 30, and "Below 20" holds ages 20 and under.
- **Registration gaps:** May 2025, July 2025 and February 2026 have no records. Confirm whether this is real or missing data.
- **Youngest learner is 12:** this value was kept as plausible, but should be verified.

---

## Skills Demonstrated

| Area | Detail |
|------|--------|
| **Data exploration** | `shape`, `info`, `describe`, `nunique`, `value_counts`, missing-value and duplicate profiling, reusable profile function |
| **Data cleaning** | Deduplication, label standardisation, handling impossible values, median imputation, type conversion |
| **Data analysis** | `groupby`, `crosstab`, `pd.cut` binning, rate calculations, monthly and yearly trends |
| **Analytical thinking** | Spotting records vs unique learners, and showing how bad values distorted the raw average score |
| **Data integrity** | Documenting assumptions, leaving unreliable scores missing, keeping an `Unknown` category |
| **Business communication** | Turning results into insights and recommendations, with clear caveats |
| **Tools** | Python, Pandas, Jupyter Notebook |




