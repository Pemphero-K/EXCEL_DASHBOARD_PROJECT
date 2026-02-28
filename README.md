# EXCEL_DASHBOARD_PROJECT
# Data Science Salary Dashboard (Excel)

##  Overview

This project is an interactive Excel dashboard built to explore global data science and cloud-related job salaries. Using a dataset of 20,000+ job postings, the dashboard calculates median salaries by country, job title, and employment type (full-time, part-time, contract, temporary), while also highlighting hiring demand and top job platforms.

The goal was to transform a large raw dataset into a clean, interactive tool that makes salary trends easy to explore and understand.

---

## Live Project / Download

You can view or download the full dashboard here:

 **[Open the Excel Dashboard](./PROJECT%20DASHBOARD%202.xlsx)**


---

## What It Does

- Calculates **median salary** based on selected country, role, and employment type  
- Displays total **job count** for the selected filters  
- Dynamically identifies the **top hiring platform**  
- Visualizes global salary distribution  
- Updates all metrics instantly through interactive dropdown filters  

> Median was used instead of average to reduce the impact of extreme salary outliers and better reflect real market conditions.

---

## How It Was Built

The dashboard was built entirely in Excel using:

- **Structured Tables**
- **Dynamic array functions:** `FILTER`, `UNIQUE`
- **Lookup functions:** `XLOOKUP`
- **Statistical functions:** `MEDIAN`
- **Conditional logic:** `SUMPRODUCT`, `SEARCH`, `IFERROR`
- **Data validation** for interactive dropdown filtering
- **Hidden calculation sheets** to separate backend logic from the visual layer
- **Map charts and bar charts** for visualization
  
The frontend dashboard is clean and simple, but the backend handles multi-criteria filtering, dynamic platform ranking, and statistical aggregation across segmented data.

---

## Dashboard Preview

<img width="1827" height="593" alt="image" src="https://github.com/user-attachments/assets/95a512f0-eb98-4bea-bd9d-7877913f4915" />




The interface allows users to:

- Select a country  
- Choose a job role  
- Filter by employment type  
- Instantly view updated salary metrics and job demand  

---

## What I Learned

- Cleaning and structuring large datasets (30K+ rows)  
- Building robust conditional calculations using dynamic arrays  
- Designing dashboards that are simple to use but backed by solid logic  
- Separating calculation layers from presentation layers  
- Why median is often a more reliable salary metric than mean  
