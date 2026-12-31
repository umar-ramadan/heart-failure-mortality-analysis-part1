# 🏥 Factors Associated with Mortality Among Patients with Heart Failure During Follow-Up (Part 1)

## Hypothesis Testing and Effect Sizes in Python

- **Patients:** `299`
- **Overall Mortality During Follow-Up:** `32.1%` (`96` deaths)
- **Grouped Factors Significantly Associated with Death:** `4 of 6`
- **Strongest Association:** `Serum Creatinine` (`Cramér's V = 0.35`)
- **Tools:** Python (`pandas`, `NumPy`, `SciPy`, `Matplotlib`) in Jupyter Notebook
- **Data Source:** [UCI Machine Learning Repository — Heart Failure Clinical Records](https://archive.ics.uci.edu/dataset/519/heart+failure+clinical+records)

<img width="610" height="334" alt="mortality_by_serum_creatinine" src="https://github.com/user-attachments/assets/9b4bbfba-ebeb-423c-a81c-89633ace5694" />

## Business Problem
Some patients with heart failure die during follow-up while others survive. Healthcare teams need to know which clinical and demographic characteristics are linked to death, so that higher-risk patients can be monitored more closely.

## Project Objective
To identify the clinical and demographic factors associated with death during follow-up, using hypothesis tests and effect sizes.

### Key Findings
The **Chi-square test** on grouped values is the main test. A **t-test** on the actual values supports it.

1. **Serum Creatinine:** Mortality rose from **19.0%** (below 1.2 mg/dL) to **45.6%** (1.2–1.9) and **62.9%** (2.0 or more).
2. **Age:** Mortality rose from **23.2%** (40–54 years) to **71.4%** (84–95 years, only `14` patients).
3. **Serum Sodium:** **50.6%** of patients with low sodium died, compared with **25.0%** at 135 or above.
4. **Ejection Fraction:** The average was lower in patients who died (**33.5%** vs **40.3%**, `p < 0.001`), but the three guideline categories did not differ significantly (`p = 0.172`).

- **Not significant:** `platelets`, `creatinine phosphokinase`, `anaemia`, `diabetes`, `high blood pressure`, `sex` and `smoking`.

<img width="610" height="334" alt="mortality_by_age" src="https://github.com/user-attachments/assets/c30f8d37-0207-42c3-9992-30247eb2b740" />

## Project Files
1. **Full Project Report (PDF):** 24-page report with tables and charts — [View File](Heart_Failure_Mortality_Analysis_Report_Part1.pdf)
2. **Jupyter Notebook (`.ipynb`):** Cleaning, transformation and hypothesis tests — [View File](Heart_Failure_Mortality_Part1.ipynb)
3. **Raw Data (`.csv`):** Dataset used as input — [View File](Dirty_Heart_Failure_Mortality_Analysis_Dataset.csv)
4. **Cleaned Data (`.csv`):** Data with the final categories — [View File](cleaned_heart_failure_data.csv)

<details>
<summary>Methodology</summary>

- **Data Cleaning:** Checked duplicates, missing values, data quality and outliers. No patient was removed. Follow-up time was excluded.
- **Data Transformation:** Grouped six numerical variables using published sources (age groups are my own), then combined very small groups.
- **Assumption Checks:** Shapiro-Wilk, Levene and Chi-square expected counts.
- **Testing:** Chi-square with Cramér's V, supported by Student's or Welch's t-test with Cohen's d.

</details>

<details>
<summary>Recommendations</summary>

1. Review kidney function early, especially when serum creatinine is 2.0 mg/dL or more.
2. Monitor older patients closely, especially from age 70.
3. Check serum sodium regularly and follow up low results.
4. Look at the actual ejection fraction value, not only the broad category.

These are suggestions to test locally, not clinical guidance.

</details>

<details>
<summary>Limitations</summary>

- **Association only:** The results do not prove cause.
- **One variable at a time:** Factors may overlap.
- **Small sample:** 299 patients from two hospitals in one city.
- **Cut-offs:** Some were not designed for heart failure, and the CPK limit is an assumption.
- **t-test:** The data are not normally distributed, so it is supporting evidence only.

</details>

<details>
<summary>Next Steps</summary>

- **Pairwise comparisons** to see which categories differ.
- **Prediction** with a model such as logistic regression.
- **Power BI dashboard** to present the findings.

</details>

## Contact
**Nrs Umar Ramadan** — Healthcare Data Analyst | Registered Nurse
- **Email:** [umarramadan206@gmail.com](mailto:umarramadan206@gmail.com)
- **LinkedIn:** [Umar Ramadan](https://www.linkedin.com/in/umar-ramadan-b11a1a445)
