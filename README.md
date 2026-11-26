# Employee Attrition & Workforce Retention Analysis (Project No. 10)
## HR Workforce Intelligence & Turnover Risk Analytics Capstone

[![Python](https://img.shields.io/badge/Python-3.10%2B-blue.svg)](https://www.python.org/)
[![Oracle SQL](https://img.shields.io/badge/Oracle-SQL%2019c-red.svg)](https://www.oracle.com/database/)
[![Power BI](https://img.shields.io/badge/Power%20BI-Desktop-yellow.svg)](https://powerbi.microsoft.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

---

### Student & Academic Submission Credentials
- **Student Name:** Sanghmitra Shakya
- **Roll Number:** 2500321540160
- **Department / Section:** Computer Science & Engineering (Data Science) - Section C
- **Academic Level:** 2nd-Year B.Tech Student
- **Project Number:** Project No. 10
- **Project Name:** Employee Attrition & Workforce Retention Analysis
- **Domain:** HR & Workforce Intelligence Analytics
- **Evaluation Platform:** HCLTech Career Shaper LMS

---

## 1. Project Introduction & Problem Statement
Employee attrition refers to the departure of workforce talent from an organization through voluntary resignation or turnover. In modern knowledge industries, losing experienced employees triggers severe economic loss: recruitment friction, lost productivity, team burnout, and dilution of institutional memory. Industry research from SHRM shows that replacing a departing knowledge employee costs between **50% to 200% of their annualized compensation**.

### Problem Statement
Organizations routinely track aggregate organizational attrition (e.g. 16.12%), completely obscuring severe localized turnover pockets reaching **30% to 40%** in specific operating departments, tenure brackets, and entry-level salary tiers. Lacking segmented data intelligence, leadership struggles to deploy targeted retention programs.

### Core Technical Objectives
1. **Analyze** 1,470 authentic employee records from the benchmark IBM HR dataset.
2. **Execute Python Exploratory Data Analysis (EDA)** using Pandas, NumPy, Matplotlib, and Seaborn with custom statistical annotations.
3. **Build an Oracle SQL 19c Pipeline** with robust table DDL, analytical queries, and 4 production reporting views.
4. **Design a Power BI Executive Dashboard** with 5 high-contrast KPI cards, 6 analytical visualizations, and interactive drilldown slicers.
5. **Formulate Data-Driven Retention Interventions** backed by a projected financial ROI model ($1.475M annual savings).

---

## 2. Dataset Information & Source
- **Dataset Name:** IBM HR Analytics Employee Attrition & Performance Benchmark Dataset
- **Publisher:** IBM Watson Analytics / Open Data Initiative
- **Primary Source Link:** [Kaggle Dataset Repository](https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset)
- **Data Quality Audit:**
  - **Total Records:** 1,470 authentic records
  - **Features:** 35 raw columns, 37 sanitized analytical attributes
  - **Data Completeness:** 0 missing values (100% complete)
  - **Uniqueness Check:** 0 duplicate rows (100% unique primary keys)
  - **Target Variable:** `Attrition` ('Yes' = 237, 'No' = 1,233)
  - **Salary Outliers:** 114 employees earning above $16,581/month (IQR method) were confirmed as Managers (74) and Research Directors (40) and preserved via `Is_Salary_Outlier` to maintain authentic executive leadership representation.

---

## 3. Project Directory Structure

```text
Employee_Attrition_Analysis/
│
├── dataset/
│   ├── employee_attrition.csv            # Benchmark IBM HR dataset (1,470 rows)
│   └── employee_attrition_cleaned.csv    # Cleaned CSV with engineered cohort bands
│
├── python/
│   ├── employee_attrition_analysis.ipynb # 12-step fully executed Jupyter Notebook with visual outputs
│   └── requirements.txt                  # Python dependencies (pandas, matplotlib, seaborn, etc.)
│
├── sql/
│   ├── employee_attrition_analysis.sql   # Consolidated Oracle SQL script (DDL, queries, 4 views)
│   └── oracle_query_execution_results.txt# Query execution transcript & benchmark outputs
│
├── powerbi/
│   ├── dax_measures.txt                  # Complete DAX formulas for KPI cards & drilldown measures
│   └── powerbi_build_guide.md            # Step-by-step Windows build guide with corporate theme
│
├── dashboard/
│   ├── dashboard_screenshot.png          # High-resolution Power BI dashboard overview & candidate badge
│   ├── analysis_charts.png               # 6-panel Python exploratory analysis diagnostic
│   └── oracle_sql_results.png            # Oracle SQL terminal execution proof
│
├── submission/
│   ├── 2500321540160_SanghmitraShakya_EmployeeAttritionAnalysis.pdf # 7-page academic capstone report
│   ├── Employee_Attrition_Analysis_Report.pdf # Standard portal named report PDF
│   ├── Dataset_Details.pdf               # Teacher-required dataset proof & column dictionary
│   ├── employee_attrition_cleaned.csv    # Cleaned analytical dataset
│   ├── analysis_charts.png               # 6-panel Python EDA graphic
│   ├── dashboard_screenshot.png          # Branded Power BI dashboard visual proof
│   ├── oracle_sql_results.png            # Oracle SQL terminal screenshot
│   ├── oracle_query_execution_results.txt# Oracle execution output log
│   └── submission_checklist.md           # HCLTech portal verification checklist
│
├── README.md                             # Project documentation (this file)
└── .gitignore                            # Clean git exclusion rules
```

---

## 4. How to Run & Verify Each Component

### A. Python Exploratory Data Analysis
1. Navigate to the `python/` folder:
   ```bash
   cd python
   pip install -r requirements.txt
   ```
2. Open and view or re-run the notebook in Jupyter / VS Code:
   ```bash
   jupyter notebook employee_attrition_analysis.ipynb
   ```
   *Note: All 12 analytical steps, summary tables, and Seaborn/Matplotlib charts are pre-executed with cell outputs and plots visible immediately.*

### B. Oracle SQL 19c Queries
1. Open **Oracle SQL Developer** (or SQL*Plus / Oracle Live SQL) and connect to your database.
2. Load and run `sql/employee_attrition_analysis.sql`.
3. Ingest `dataset/employee_attrition_cleaned.csv` into table `EMPLOYEE_ATTRITION`.
4. Execute analytical queries and inspect the 4 reporting views (`VW_ATTRITION_SUMMARY`, `VW_DEPT_ATTRITION_METRICS`, `VW_EARLY_CAREER_RISK`, `VW_OVERTIME_BURNOUT_RISK`).

### C. Power BI Desktop Dashboard
- **Dashboard Title:** `EMPLOYEE ATTRITION ANALYSIS`
- **Subtitle:** `HR Workforce Intelligence Dashboard`
- **Candidate Badge:** `Sanghmitra Shakya | Roll: 2500321540160 | B.Tech CSE (DS) Sec C`
- **Visual Proof:** Review `dashboard/dashboard_screenshot.png`.
- **DAX Formulas:** Open `powerbi/dax_measures.txt` for ready-to-use formulas.
- **Build Guide:** Follow `powerbi/powerbi_build_guide.md` to build or customize the dashboard in Power BI Desktop on Windows.

---

## 5. Verified Key Project Statistics

All statistics are strictly computed from the 1,470 authentic employee profiles:

| Analytical Dimension | High-Flight Risk Cohort | Baseline / Low-Risk Cohort | Impact & Business Diagnostic |
| :--- | :--- | :--- | :--- |
| **1. Mandatory OverTime** | **30.53%** (127 / 416 left) | **10.44%** (110 / 1,054 left) | **Nearly 3x turnover multiplier** triggered by workload burnout. |
| **2. Service Tenure** | **29.82%** in Years 0-2 | **8.13%** in Years 10+ | **43.04% of all resignations** occur during the 2-year flight window. |
| **3. Monthly Remuneration** | **27.12%** (< $3,500/mo) | **5.64%** ($12,000+/mo) | **54.0% of all exits** concentrate in the entry-level wage floor. |
| **4. Operating Department** | **20.63%** in Sales | **13.84%** in R&D | Frontline Sales Reps suffer an extreme **39.76%** exit rate. |
| **5. Age Demographic** | **27.91%** in Age 18-29 | **9.74%** in Age 40-49 | Early-career mobility and job-hopping drive youth attrition. |

---

## 6. Strategic Business Recommendations & ROI Model

1. **OverTime Capping & Workload Balancing:** Cap consecutive overtime shifts to a maximum of 2 weeks per month; cross-train staff to absorb operational spikes. Projected reduction: **~38 retained employees/year**.
2. **180-Day "New Hire Concierge" Mentorship:** Assign dedicated peer mentors outside direct reporting hierarchy with mandatory milestone check-ins at 30, 90, and 180 days. Projected reduction: **~34 retained employees/year**.
3. **Sales Representative Career Ladder:** Establish a clear 12-month milestone ladder from Sales Representative to Junior Account Executive with progressive bonuses.
4. **Financial ROI Estimation:** Reducing turnover by 25% (59 fewer departures at $25,000 conservative replacement cost) generates **$1,475,000 in net annual savings**.

---

## 7. Submission Deliverables Summary (For HCL Portal)

1. **Academic Project Report PDF:** `submission/2500321540160_SanghmitraShakya_EmployeeAttritionAnalysis.pdf` & `submission/Employee_Attrition_Analysis_Report.pdf` (7-page comprehensive capstone report).
2. **Dataset Details Proof PDF:** `submission/Dataset_Details.pdf` (Kaggle source, column dictionary, sample records, and signed audit pass).
3. **Cleaned Analytical Dataset:** `submission/employee_attrition_cleaned.csv` (1,470 rows, fully cleaned and banded).
4. **Dashboard Screenshot:** `submission/dashboard_screenshot.png` (High-resolution visual proof with candidate branding).
5. **Python EDA 6-Panel Visual:** `submission/analysis_charts.png` (Consolidated multi-chart diagnostic).
6. **Oracle Terminal Execution Screenshot:** `submission/oracle_sql_results.png` (Dark macOS terminal window output).
7. **Oracle Query Results Log:** `submission/oracle_query_execution_results.txt` (Complete SQL output transcript).
8. **Portal Checklist:** `submission/submission_checklist.md` (Self-evaluation checklist verifying all portal requirements).
