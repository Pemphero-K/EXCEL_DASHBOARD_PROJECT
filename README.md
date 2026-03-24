# Data Science Salary Dashboard (Excel)

## Overview

An interactive Excel dashboard built to analyse global salary trends across
data science and cloud-related roles. The dashboard processes a dataset of
30,000+ job postings to surface median compensation figures segmented by
country, job title, and employment type, while simultaneously tracking
hiring demand and top job platforms by volume.

The project was designed with a clear separation between backend calculation
logic and the frontend presentation layer, keeping the interface clean and
intuitive while allowing the underlying formulas to handle multi-criteria
filtering, dynamic ranking, and statistical aggregation across large,
segmented datasets.

---

## Live Project / Download

**[Open the Excel Dashboard](./PROJECT%20DASHBOARD%202.xlsx)**

---

## Dashboard Preview

<img width="2284" height="741" alt="image" src="https://github.com/user-attachments/assets/4e9dc2b2-a645-411d-962d-b9cee44d8718" />


---

## Features

- Calculates **median salary** dynamically based on selected country,
  job title, and employment type
- Displays **total job count** for any given filter combination
- Identifies the **top hiring platform** by posting volume for the
  selected segment
- Visualises **global salary distribution** using map and bar charts
- All metrics update instantly through **interactive dropdown filters**
  with no manual refresh required

> Median was used in place of average throughout this project to reduce
> the distorting effect of extreme salary outliers and produce a more
> accurate reflection of real market conditions.

---

## Technical Implementation

The dashboard was built entirely within Excel. No external tools,
scripts, or add-ins were used.

**Data layer**
- Raw data structured into formal Excel Tables to enable dynamic
  referencing and consistent formula behaviour across filter states
- Dedicated hidden calculation sheets separate backend logic from the
  visual layer, keeping the frontend uncluttered and maintainable

**Formula logic**
- `FILTER` and `UNIQUE` — dynamic array functions used to extract and
  deduplicate data subsets based on user selections
- `XLOOKUP` — used for precise value retrieval across segmented tables
- `MEDIAN` — core statistical function applied across filtered data
  ranges to calculate compensation benchmarks
- `SUMPRODUCT` combined with `SEARCH` and `IFERROR` — used for
  multi-criteria conditional aggregation and robust error handling
- `Data Validation` — drives the interactive dropdown menus that control
  all dashboard outputs

**Visualisation**
- Map chart for geographic salary distribution
- Bar charts for role and employment type comparisons
- KPI cards manually built to surface headline metrics at a glance

---

## Dataset

- **Source:** Publicly available data science job postings dataset
- **Size:** 30,000+ records
- **Fields used:** Job title, country, employment type, salary,
  job platform
- **Cleaning performed:** Removal of incomplete records, standardisation
  of country and role naming conventions, outlier assessment prior
  to aggregation

---

## Key Takeaways

**Technical**
- Structuring large datasets correctly at the outset significantly
  reduces formula complexity downstream
- Dynamic array functions such as `FILTER` and `UNIQUE` eliminate the
  need for helper columns and make dashboards far easier to maintain
- Separating calculation logic from presentation is essential for
  scalability, as changes to backend sheets do not disturb the
  frontend layout

**Analytical**
- Median consistently outperforms mean as a salary benchmark in
  datasets with skewed compensation distributions
- Employment type has a measurable effect on reported salaries that
  is often obscured when data is aggregated without segmentation
- Platform-level hiring data provides useful context for job seekers
  beyond salary figures alone

---

## Potential Extensions

- Rebuild the backend aggregation logic in Python (Pandas) to handle
  larger datasets beyond Excel's practical row limits
- Connect to a live job posting API to enable real-time salary
  tracking rather than relying on a static snapshot dataset
- Migrate the visualisation layer to Tableau or Power BI for
  more flexible and shareable reporting
- Add a time dimension to track how median salaries and hiring
  volumes shift quarter over quarter

---

## Related Projects

- [Data Analyst Skills & Salary Analysis (SQL)](link-to-repo)

---

## Author

**Pemphero Kenani**
Finance & Accounting Student | Keele University
[LinkedIn](https://www.linkedin.com/in/pemphero-kenani) |
[GitHub](https://github.com/Pemphero-K)
