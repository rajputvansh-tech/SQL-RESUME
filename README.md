# HR Analytics Dashboard: Employee Attrition & Retention Insights

An end-to-end HR analytics project: **SQL** for data cleaning and feature engineering, **Power BI** for an interactive dashboard that shows why employees leave and who is at risk of leaving.

---

## Project Objective
Help HR and recruiters answer:
- What is the overall attrition rate, and which departments and roles are most affected?
- Does overtime push employees to leave?
- Which employees are at **high retention risk**?
- How do age, experience, pay and satisfaction relate to attrition?

## Dataset
- **Source:** IBM HR Analytics Employee Attrition dataset (public)
- **Size:** 1,470 employees, 35 columns
- **Key columns:** EmployeeNumber, Attrition, Department, JobRole, Gender, OverTime, age, MonthlyIncome, JobSatisfaction, WorkLifeBalance, YearsAtCompany, YearsSinceLastPromotion and more

## Tools Used
| Tool | Purpose |
|------|---------|
| SQL (table: hr_analytics) | Data cleaning, feature engineering, analysis queries |
| Power BI | Data modelling, DAX measures, interactive dashboard |
| GitHub | Version control and portfolio |

---

## Data Cleaning in SQL

**1. Check row count and duplicates**
```sql
SELECT COUNT(*) AS total_rows,
       COUNT(DISTINCT EmployeeNumber) AS unique_employees
FROM hr_analytics;
```

**2. Check missing values**
```sql
SELECT
  SUM(CASE WHEN Attrition IS NULL THEN 1 ELSE 0 END)     AS null_attrition,
  SUM(CASE WHEN Department IS NULL THEN 1 ELSE 0 END)    AS null_department,
  SUM(CASE WHEN MonthlyIncome IS NULL THEN 1 ELSE 0 END) AS null_income,
  SUM(CASE WHEN OverTime IS NULL THEN 1 ELSE 0 END)      AS null_overtime
FROM hr_analytics;
```

**3. Find constant columns (no analytical value)**
```sql
SELECT COUNT(DISTINCT EmployeeCount) AS employee_count_values,
       COUNT(DISTINCT StandardHours) AS standard_hours_values,
       COUNT(DISTINCT Over18)        AS over18_values
FROM hr_analytics;
```
EmployeeCount, StandardHours and Over18 hold the same value for every row, so they are excluded from the analysis queries.

**4. Check text consistency**
```sql
SELECT DISTINCT Attrition FROM hr_analytics;
SELECT DISTINCT OverTime FROM hr_analytics;
SELECT DISTINCT Department FROM hr_analytics;
SELECT DISTINCT JobRole FROM hr_analytics;
```

**5. Validate numeric ranges**
```sql
SELECT MIN(age) AS min_age, MAX(age) AS max_age,
       MIN(MonthlyIncome) AS min_income, MAX(MonthlyIncome) AS max_income,
       MIN(YearsAtCompany) AS min_tenure, MAX(YearsAtCompany) AS max_tenure
FROM hr_analytics;
```

**6. Logical checks**
```sql
SELECT COUNT(*) AS invalid_rows
FROM hr_analytics
WHERE YearsAtCompany > TotalWorkingYears;
```

**Cleaning summary**
- Verified EmployeeNumber is unique and can be used as the primary key
- Checked nulls, duplicates and inconsistent text values
- Dropped constant columns from analysis
- Validated numeric ranges and logical relationships
- Created derived columns (flags, bands, scores) in the queries below

---

## SQL Queries Behind the Dashboard

Four row-level queries, each with the common key **EmployeeNumber** plus the shared columns Department, JobRole, Gender, OverTime. This lets Power BI link them and keeps every visual interactive.

### Query 1: Attrition and Overtime Impact
```sql
SELECT EmployeeNumber, Department, JobRole, Gender, OverTime,
       Attrition,
       CASE WHEN Attrition = 'Yes' THEN 1 ELSE 0 END AS left_flag,
       CASE WHEN OverTime = 'Yes' AND Attrition = 'Yes' THEN 'Overtime Leaver'
            WHEN OverTime = 'Yes' THEN 'Overtime Stayer'
            WHEN Attrition = 'Yes' THEN 'Regular Leaver'
            ELSE 'Regular Stayer' END AS overtime_segment
FROM hr_analytics;
```

### Query 2: Talent Profile (Age and Experience)
```sql
SELECT EmployeeNumber, Department, JobRole, Gender, OverTime,
  age, TotalWorkingYears,
  CASE WHEN age < 25 THEN '18-24' WHEN age < 35 THEN '25-34'
       WHEN age < 45 THEN '35-44' ELSE '45+' END AS age_band,
  CASE WHEN TotalWorkingYears <= 2 THEN 'Fresher'
       WHEN TotalWorkingYears <= 5 THEN 'Junior'
       WHEN TotalWorkingYears <= 10 THEN 'Mid'
       ELSE 'Senior' END AS experience_band,
  CASE WHEN NumCompaniesWorked >= 5 THEN 'Job Hopper' ELSE 'Stable' END AS hopper_flag
FROM hr_analytics;
```

### Query 3: Compensation and Satisfaction
```sql
SELECT EmployeeNumber, Department, JobRole, Gender, OverTime,
  JobLevel, MonthlyIncome, PercentSalaryHike, PerformanceRating,
  ROUND((JobSatisfaction + EnvironmentSatisfaction + WorkLifeBalance + RelationshipSatisfaction) / 4.0, 2) AS engagement_score,
  CASE WHEN PerformanceRating >= 4 AND PercentSalaryHike < 13 THEN 'Underpaid Top Performer'
       ELSE 'Normal' END AS pay_flag,
  ROUND(MonthlyIncome - AVG(MonthlyIncome) OVER (PARTITION BY JobRole), 0) AS income_vs_role_avg
FROM hr_analytics;
```

### Query 4: Retention Risk Score
```sql
SELECT EmployeeNumber, Department, JobRole, Gender, OverTime,
  BusinessTravel, MaritalStatus, DistanceFromHome,
  YearsAtCompany, YearsSinceLastPromotion, YearsWithCurrManager,
  (CASE WHEN OverTime = 'Yes' THEN 1 ELSE 0 END
   + CASE WHEN YearsSinceLastPromotion >= 4 THEN 1 ELSE 0 END
   + CASE WHEN JobSatisfaction <= 2 THEN 1 ELSE 0 END
   + CASE WHEN DistanceFromHome >= 20 THEN 1 ELSE 0 END
   + CASE WHEN WorkLifeBalance <= 2 THEN 1 ELSE 0 END) AS risk_score,
  CASE WHEN (CASE WHEN OverTime = 'Yes' THEN 1 ELSE 0 END
   + CASE WHEN YearsSinceLastPromotion >= 4 THEN 1 ELSE 0 END
   + CASE WHEN JobSatisfaction <= 2 THEN 1 ELSE 0 END
   + CASE WHEN DistanceFromHome >= 20 THEN 1 ELSE 0 END
   + CASE WHEN WorkLifeBalance <= 2 THEN 1 ELSE 0 END) >= 3
       THEN 'High Risk' ELSE 'Low/Medium Risk' END AS risk_level
FROM hr_analytics;
```
**Risk logic:** one point each for overtime, 4+ years since last promotion, low job satisfaction (<= 2), long commute (>= 20 km) and low work-life balance (<= 2). A score of **3 or more = High Risk**. These thresholds are business assumptions and can be tuned.

---

## Data Model
All four query outputs are loaded into Power BI and related on **EmployeeNumber** (One-to-One, cross-filter direction: Both). Because of this, a click on any chart or slicer filters every other visual.

---

## Dashboard Details

**Title:** HR Analytics Dashboard: Employee Attrition & Retention Insights

### KPI Cards
| KPI | Value | Meaning |
|-----|-------|---------|
| Total Employees | 1,470 | Headcount in the dataset |
| Attrition Rate | 16.12% | Share of employees who left |
| Avg Engagement Score | 2.73 (scale 1 to 4) | Average of four satisfaction scores |
| High Risk Employees | 174 | Employees with a risk score of 3 or more |

### Charts
| # | Chart type | What it shows |
|---|-----------|---------------|
| 1 | Donut chart | Attrition split: Stayed vs Left |
| 2 | Clustered column chart | Attrition rate by Department and OverTime |
| 3 | Line chart | Employee count by Years at Company |
| 4 | Matrix (heatmap) | Job Role vs Risk Level |

### Slicers
Department, OverTime. Every KPI and chart reacts to these filters.

### Design
| Element | Colour |
|---------|--------|
| Wallpaper (page background) | #0B1120 |
| Canvas background | #1E293B |
| KPI card background | #0F172A |
| Title bar | #0F766E |
| Primary accent (teal) | #14B8A6 |
| Secondary accent (amber) | #F59E0B |
| Risk / attrition (coral red) | #F43F5E |
| Text | #E2E8F0 |

---

## DAX Measures
```DAX
Total Employees = COUNTROWS(hr_analytics)

Attrition Rate =
DIVIDE(
    CALCULATE(COUNTROWS(hr_analytics), hr_analytics[Attrition] = "Yes"),
    COUNTROWS(hr_analytics)
)

High Risk Employees =
CALCULATE(
    DISTINCTCOUNT(Query4[EmployeeNumber]),
    Query4[risk_level] = "High Risk"
)
```

---

## Key Insights
- (Write your own findings here, for example which department has the highest attrition)
- (How much higher is attrition for employees who work overtime?)
- (Which job roles have the most High Risk employees?)

## Recommendations
- Review overtime policies in departments with high attrition
- Plan promotions or career paths for employees stuck for 4+ years
- Run retention conversations with the High Risk group
- Reward high performers who received a low salary hike

---

## How to Run
1. Load the dataset into a SQL database as `hr_analytics`
2. Run the cleaning checks, then the four queries
3. Load the four queries in Power BI and create relationships on EmployeeNumber
4. Add the DAX measures and build the visuals as described above

## Author
VANSH RAJPUT, Aspiring Data Analyst
LinkedIn |https://www.linkedin.com/in/rajputvansh/
