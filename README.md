# 1. Employee Performance & Productivity Analysis

An end-to-end Python data analytics project evaluating workforce productivity, employee satisfaction, work modes, and performance drivers to optimize operational efficiency.

---

# 2. Project Overview

This project analyzes workforce performance data across 120 unique employees to identify key drivers of performance scores and workplace satisfaction. Using Python (Pandas, NumPy, Matplotlib, Seaborn) in Jupyter Notebook, raw employee data was cleaned, transformed, and analyzed to evaluate departmental productivity, team dynamics, and work arrangement models (On-site, Hybrid, Remote, Flexible). The objective was to provide actionable, data-backed recommendations for HR and business leaders to boost productivity, balance project workloads, and improve employee satisfaction.

---

# 3. Business Problem

Organization leadership wanted to understand workforce productivity dynamics and identify factors influencing employee performance ratings and satisfaction.

Key business questions addressed:
- What primary factors drive higher employee performance scores?
- How does project workload (number of active projects) impact performance and satisfaction?
- Do work arrangement models (On-site, Hybrid, Remote, Flexible) affect performance or satisfaction differently?
- Which departments demonstrate the highest productivity and satisfaction levels?
- Does team size, tenure, or age significantly correlate with individual performance outputs?

---

# 4. Dataset

The dataset (`employee_perf.csv`) contains operational and demographic records of company employees across 2023 and 2024.

- **Dataset Source:** Internal Employee Performance Dataset (`employee_perf.csv`)
- **Raw Record Count:** 125 records, 15 columns
- **Clean Record Count:** 120 unique records (after deduplication)
- **Time Period:** 2023 – 2024

| Column Name | Data Type | Description |
|---|---|---|
| `emp_id` | Integer | Unique Employee Identification Number |
| `joindate` | String / Date | Employee Join Date (DD-MM-YYYY) |
| `dept` | Categorical (String) | Department (HR, Sales, Tech, Ops) |
| `yr` | Categorical (String) | Evaluation Year (2023, 2024) |
| `mnth` | Integer | Evaluation Month (1 to 12) |
| `workmode` | Categorical (String) | Work Model (On-site, Hybrid, Remote, Flexible) |
| `age` | Integer | Employee Age in Years |
| `experience` | Integer | Years of Professional Work Experience |
| `satisfaction` | Float | Employee Job Satisfaction Score (1.0 - 5.0) |
| `projects` | Integer | Total Active Projects Handled (0 - 10) |
| `teamsize` | Integer | Team Size (1 - 15 members) |
| `perf_score` | Float | Overall Performance Score Metric (6.0 - 40.2) |

---

# 5. Tools & Technologies

| Category | Tools |
|---|---|
| Programming | Python 3.13 |
| Data Analysis | Pandas, NumPy |
| Data Visualization | Matplotlib, Seaborn |
| Environment | Jupyter Notebook, VS Code |
| Version Control | Git / GitHub |

---

# 6. Project Workflow

```text
Raw Data (employee_perf.csv)
       │
       ▼
Data Cleaning & Formatting (Regex string parsing, Data type casting)
       │
       ▼
Missing Value Imputation & Deduplication (5 duplicates dropped, NaNs imputed)
       │
       ▼
Categorical Mapping & Feature Transformation (Dept names, Year labels)
       │
       ▼
Exploratory Data Analysis (EDA) & Correlation Matrix Analysis
       │
       ▼
Departmental & Workmode Benchmarking
       │
       ▼
Business Insights & Strategic Recommendations
```

---

# 7. Data Cleaning & Preparation

The raw dataset contained formatting inconsistencies, string anomalies, missing values, and duplicate entries. The following preprocessing steps were performed in Python:

1. **Regex String Parsing & Standardization:** Cleaned text anomalies in the `age` column (e.g., `'45yrs'`) and `experience` column (e.g., `'14 yrs exp'`, `'0 yrs exp'`) using regex patterns (`str.extract(r'(\d+)')`) to isolate pure numerical values.
2. **Missing Value Imputation:** Identified 4 missing values in the `satisfaction` column and imputed them with the column median (**3.0**) to maintain distribution integrity.
3. **Deduplication:** Identified and removed **5 duplicate rows**, reducing the dataset from 125 raw records to **120 unique employee records**.
4. **Data Type Casting:** Converted cleaned string values into proper numeric data types (`int` for age and experience, `float` for satisfaction and performance score).
5. **Categorical Feature Mapping:** Converted encoded numerical categories into descriptive text labels for meaningful reporting:
   - `dept`: `1` → `'HR'`, `2` → `'Sales'`, `3` → `'Tech'`, `4` → `'Ops'`
   - `yr`: `0` → `'2023'`, `1` → `'2024'`
   - `workmode`: `1` → `'On-site'`, `2` → `'Hybrid'`, `3` → `'Remote'`, `4` → `'Flexible'`

---

# 8. Data Analysis

### Python Analysis
Exploratory Data Analysis (EDA) was performed in Jupyter Notebook using Python:

- **Data Wrangling:** Utilized `pandas` for filtering, feature mapping, missing value handling, and grouping.
- **Statistical Summaries:** Applied `describe()`, `groupby()`, and `agg()` to compute performance score averages, standard deviations, and ranges across departments and work arrangements.
- **Correlation Analysis:** Computed Pearson correlation coefficients (`df.corr()`) across numeric variables (`perf_score`, `projects`, `satisfaction`, `teamsize`, `experience`, `age`) to isolate key drivers of employee performance.
- **Visual Exploration:** Used `matplotlib` and `seaborn` to chart distributions and evaluate relationships between workloads, work modes, and performance scores.

---

# 9. Key KPIs

| KPI | Result |
|---|---|
| Total Clean Employee Records | 120 |
| Average Performance Score | 23.14 |
| Maximum Performance Score | 40.20 (Sales Department) |
| Minimum Performance Score | 6.00 |
| Average Satisfaction Rating | 2.93 / 5.00 |
| Average Active Projects | 5.22 projects |
| Average Team Size | 8.16 members |
| Top Performing Department | Sales (Avg Score: 24.31) |
| Top Work Mode for Satisfaction | Flexible Work Mode (Avg Sat: 3.25 / 5.0) |

---

# 10. Key Insights

### Insight 1 — Strong Positive Link Between Project Load and Performance Score
- **Finding:** Performance scores scale directly with the number of active projects assigned to an employee.
- **Evidence:** Employees with 0 active projects averaged a performance score of **13.48**, whereas employees handling 9 projects averaged **33.01** (Pearson correlation **r = 0.844**).
- **Business Meaning:** Performance evaluations currently heavily favor output volume. Unassigned or under-allocated employees receive low performance ratings due to lack of project assignments.

### Insight 2 — Employee Satisfaction Directly Boosts Performance Scores
- **Finding:** Higher job satisfaction correlates positively with elevated employee performance.
- **Evidence:** Satisfaction rating exhibits a positive correlation (**r = 0.470**) with performance score. Flexible work mode employees recorded both the highest satisfaction (**3.25 / 5.0**) and highest performance score (**24.23**).
- **Business Meaning:** Employee morale and scheduling autonomy directly support higher productivity and work quality.

### Insight 3 — Sales Leads Departmental Performance; Operations Lags Behind
- **Finding:** Sales achieved the highest average performance score across the organization, while Operations registered the lowest.
- **Evidence:** Sales averaged **24.31** (max score **40.20**), whereas Operations averaged **21.76** (max score **33.50**). Operations staff also handled fewer projects on average (**4.34** vs Sales **5.61**).
- **Business Meaning:** Operations staff may face operational bottlenecks or fewer high-impact project opportunities, dragging down departmental performance metrics.

### Insight 4 — Flexible Work Arrangements Outperform Rigid Models
- **Finding:** Flexible work arrangements deliver better performance and higher satisfaction compared to fixed hybrid or remote structures.
- **Evidence:** Flexible work mode scored highest in performance (**24.23**) and satisfaction (**3.25**), outperforming Hybrid (**22.06** perf, **2.75** sat) and Remote (**22.17** perf, **2.77** sat).
- **Business Meaning:** Strict hybrid or remote rules without schedule flexibility lead to lower job satisfaction and diminished output.

### Insight 5 — Experience and Age Have Zero Direct Impact on Performance Ratings
- **Finding:** Seniority, total work experience, and age show virtually no correlation with performance scores.
- **Evidence:** Pearson correlation between experience and performance score is **r = 0.004**, and age vs performance score is **r = -0.004**. Junior staff (0–3 yrs exp) averaged **23.15** compared to senior staff (16+ yrs exp) at **23.67**.
- **Business Meaning:** The evaluation system measures active output rather than tenure, ensuring equal performance expectations across experience levels.

### Insight 6 — Team Size Does Not Guarantee Higher Individual Performance
- **Finding:** Larger team size does not result in higher individual employee performance scores.
- **Evidence:** Correlation between team size and performance score is near zero (**r = 0.052**). Tech department has the smallest average team size (**5.95**) but maintains strong average performance (**22.73**).
- **Business Meaning:** Expanding team sizes without clear task division can lead to coordination friction without boosting individual productivity.

---

# 11. Business Recommendations

### Recommendation 1 — Balance & Optimize Project Workload Distribution
**Action:** Implement a project allocation policy ensuring all employees maintain between 4 and 7 active projects.  
**Reason:** Project count strongly correlates (**r = 0.844**) with performance ratings. Employees with 0–2 projects suffer low scores (13.48–17.16) due to underallocation.  
**Expected Impact:** Could elevate overall baseline employee performance scores and prevent burnout among over-allocated staff.

### Recommendation 2 — Expand Flexible Work Schedules Across Departments
**Action:** Transition rigid Hybrid and Remote attendance rules toward flexible working models.  
**Reason:** Flexible work arrangements yielded the highest employee satisfaction (**3.25 / 5.0**) and highest performance (**24.23**).  
**Expected Impact:** May improve company-wide satisfaction scores by ~17% and drive higher employee engagement.

### Recommendation 3 — Operations Department Task Empowerment & Process Audit
**Action:** Conduct a workload and workflow review in the Operations department to expand project engagement opportunities.  
**Reason:** Operations has the lowest performance score (**21.76**) and lowest project average (**4.34**).  
**Expected Impact:** Could help close the 2.55-point performance gap between Operations and Sales.

### Recommendation 4 — Refine Performance Appraisal Rubric Beyond Project Counts
**Action:** Update the performance evaluation framework to include project complexity, quality, and peer feedback alongside volume metrics.  
**Reason:** Current evaluations heavily favor raw project volume (**r = 0.844**) while experience (**r = 0.004**) shows no weight.  
**Expected Impact:** Supports a fairer evaluation system that rewards technical quality and efficiency alongside task quantity.

---

# 12. Dashboard / Visualization

The analysis evaluated key workforce performance trends across departments, work arrangements, and project allocations.

![Dashboard Preview](images/dashboard.png)

*Note: Visualizations and charts generated during EDA in Jupyter Notebook.*

---

# 13. Project Structure

```text
employee-performance-analysis/
│
├── data/
│   └── employee_perf.csv
│
├── python/
│   └── Employee_perf Jupyter.ipynb
│
├── images/
│   └── dashboard.png
│
├── promptforreadme.txt
└── README.md
```

---

# 14. How to Run / Reproduce the Project

1. **Clone the repository:**
   ```bash
   git clone https://github.com/your-username/employee-performance-analysis.git
   cd employee-performance-analysis
   ```

2. **Install required dependencies:**
   ```bash
   pip install pandas numpy matplotlib seaborn
   ```

3. **Launch Jupyter Notebook:**
   ```bash
   jupyter notebook
   ```

4. **Run Analysis Notebook:**
   Open `Employee_perf Jupyter.ipynb` and execute all cells sequentially.

---

# 15. Skills Demonstrated

### Technical Skills
- Python (Pandas, NumPy)
- Data Cleaning & Preprocessing
- Regex Pattern Parsing
- Missing Value Imputation
- Feature Transformation & Mapping
- Exploratory Data Analysis (EDA)
- Pearson Correlation Analysis
- Data Visualization (Matplotlib, Seaborn)

### Analytical Skills
- KPI Benchmarking
- Workforce Productivity Analysis
- Performance Driver Identification
- Work Model Impact Evaluation
- Business Insight Generation
- Actionable Data-Driven Recommendations

---

# 16. Key Learnings

- **Handling Dirty Real-World Data:** Gained practical experience parsing non-standard string formats (e.g., `'45yrs'`, `'14 yrs exp'`) using regular expressions and safely imputing missing values with medians without skewing data distributions.
- **Isolating Core Performance Drivers:** Applied correlation matrices to separate true productivity drivers (project volume, satisfaction) from non-correlated variables (tenure, age, team size).
- **Connecting Analytics to Business Strategy:** Learned to translate technical data findings into executive-ready business recommendations aimed at improving workforce efficiency and satisfaction.

---

# 17. Conclusion

This project presents a data-driven evaluation of employee performance drivers using Python. By cleaning and analyzing 120 employee records across 4 departments, the analysis revealed that project workload allocation and work mode flexibility are the primary drivers of performance ratings and job satisfaction. Implementing the recommended workload balancing and flexible work policies will empower management to optimize workforce productivity and foster a high-performing workplace environment.
