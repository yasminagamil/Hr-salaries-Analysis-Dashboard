# HR Salary Analysis & Compensation Equity Dashboard

An end-to-end HR salary analysis project built in **Microsoft Excel** using **Power Query**, **Power Pivot**, and **DAX** across **500 employee records** to evaluate pay fairness and identify compensation gaps across branches, departments, job levels, and education levels.

---

## Project Overview

The goal of this project is to audit compensation equity rather than just look at raw payroll totals. By cleaning inconsistent fields, flagging salary outliers, and adjusting for years of experience, the dashboard helps pinpoint pay disparities and guide practical salary restructuring decisions.

---

## Data Cleaning & Preparation (Power Query)

* Standardized text inconsistencies across departments, locations, genders, job titles, and education levels (including case normalization, trimming/cleaning text, and unifying labels such as `Bachelor` and `BSc`).
* Checked uniqueness and records across **500 employees** and mapped job titles into structured career levels (`Entry Level`, `Mid Level`, `Manager`).
* Identified salary outliers using **Z-scores** (`|Z| > 3`) to inspect extreme pay values before building reports.
* Created a **Modified Salary** metric (`Salary / (Experience + 1)`) to neutralize the strong impact of years of experience and enable fair, apples-to-apples comparisons.

---

## Data Modeling & DAX Measures (Power Pivot)

* Linked the main HR salary table with the job classification table and hid unused raw/helper columns from client views.
* Built core DAX measures for total headcount, distinct departments, distinct locations, total salaries, and average modified salary, paired with custom number scaling and interactive slicers/navigation.

---

## Key Findings & Recommendations

* **Education Alignment:** Salary distribution by education level shows misalignment across job levels and departments except **R&D** and **Sales** — **Recommendation:** Restructure pay scales to properly reflect higher education degrees.
* **Branch Consistency:** Pay distribution across company locations lacks a consistent approach across departments, job titles, and job levels — **Recommendation:** Standardize compensation structure more uniformly across branches.
* **Experience & Holistic Factors:** Years of experience strongly influence average salary as expected management-wise — **Recommendation:** Factor in additional compensation drivers alongside tenure when reviewing pay.
