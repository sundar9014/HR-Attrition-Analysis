# HR Attrition Analysis – Power BI Dashboard

## 1. Project Overview

**HR Attrition Analysis** is a Power BI project that analyses employee information and attrition patterns. The dashboard is designed to help HR teams explore employee attrition across departments, age groups, gender, job roles and job-satisfaction levels.

The project uses the supplied `emp_attrition(1).csv` dataset and the Power BI report `HR-Attrition Analysis.pbix`.

## 2. Project Files

| File | Description |
|---|---|
| `emp_attrition(1).csv` | Source employee dataset |
| `HR-Attrition Analysis.pbix` | Power BI report file |
| `README.md` | Project documentation |

## 3. Dataset Overview

The supplied CSV contains **1,470 employee records** and **35 columns**.

### Main fields

| Field | Description |
|---|---|
| `EmployeeNumber` | Employee identifier |
| `Age` | Employee age |
| `Attrition` | Whether the employee left (`Yes` / `No`) |
| `Department` | Employee department |
| `Gender` | Employee gender |
| `JobRole` | Employee job role |
| `JobSatisfaction` | Job-satisfaction rating |
| `MonthlyIncome` | Monthly income value in the source dataset |
| `TotalWorkingYears` | Total years of work experience |
| `YearsAtCompany` | Years spent at the current company |
| `Age` | Employee age |
| `OverTime` | Whether the employee works overtime |
| `WorkLifeBalance` | Work-life-balance rating |

Other fields describe business travel, education, job involvement, performance, training, promotions, manager relationships and other employee characteristics.

### Data quality checks

- Total records: 1,470
- Total columns: 35
- Missing values: 0 across the supplied CSV
- `EmployeeNumber` has 1,470 unique values.
- `Attrition` contains two values: `Yes` and `No`.
- `Department` contains three departments.
- `Gender` contains two categories.

The `EmployeeCount`, `Over18` and `StandardHours` columns have only one distinct value each in this dataset and generally do not add useful variation to the dashboard.

## 4. Key Dataset Findings

| Metric | Result |
|---|---:|
| Total employees | 1,470 |
| Active employees (`Attrition = No`) | 1,233 |
| Employees who left (`Attrition = Yes`) | 237 |
| Overall attrition rate | 16.12% |
| Average age | 36.92 years |
| Average years at company | 7.01 years |
| Average total working experience | 11.28 years |

### Attrition by department

| Department | Employees | Employees left | Attrition rate |
|---|---:|---:|---:|
| Research & Development | 961 | 133 | 13.84% |
| Sales | 446 | 92 | 20.63% |
| Human Resources | 63 | 12 | 19.05% |

### Attrition by gender

| Gender | Employees | Employees left | Attrition rate |
|---|---:|---:|---:|
| Female | 588 | 87 | 14.80% |
| Male | 882 | 150 | 17.01% |

These are descriptive results from the supplied CSV. They do not by themselves establish why employees leave.

## 5. Dashboard Components in the Current PBIX

The supplied Power BI file contains one report page named **Page 1**.

| Component | Visual type | Fields / measure used |
|---|---|---|
| KPI cards | Card | Total Employees, Active Employees, Attrition Count, Attrition Rate, Average Age |
| Department Attrition Rate | Pie chart | Department; Department Attrition Rate |
| Age Group Attrition Rate | Clustered column chart | Age Group; Attrition Rate |
| Gender Attrition Rate | Pie chart | Gender; Attrition Rate |
| Department-wise Employee Count | Clustered bar chart | Department; Total Employees |
| Job Role & Job Satisfaction | Table | JobRole, JobSatisfaction, Attrition Rate |
| Job Role Attrition Rate | Funnel chart | JobRole; Attrition Rate |
| Department filter | Slicer | Department |
| Age Group filter | Slicer | Age Group |

**Note:** The visual configuration in the supplied PBIX was inspected. The DAX definitions of its existing measures were not independently extracted from the model, so the formulas below are recommended definitions based on the supplied CSV and the fields used in the report.

## 6. Recommended DAX Measures

In Power BI Desktop, select **Modeling → New measure** to create these measures. Replace the table name if your model uses a different name.

### Total Employees

```dax
Total Employees =
DISTINCTCOUNT(emp_attrition[EmployeeNumber])
```

### Active Employees

```dax
Active Employees =
CALCULATE(
    [Total Employees],
    emp_attrition[Attrition] = "No"
)
```

### Attrition Count

```dax
Attrition Count =
CALCULATE(
    [Total Employees],
    emp_attrition[Attrition] = "Yes"
)
```

### Attrition Rate

```dax
Attrition Rate =
DIVIDE(
    [Attrition Count],
    [Total Employees],
    0
)
```

Format this measure as a percentage.

### Average Age

```dax
Average Age =
AVERAGE(emp_attrition[Age])
```

### Average Experience at Company

```dax
Average Experience =
AVERAGE(emp_attrition[YearsAtCompany])
```

### Department Attrition Rate

```dax
Department Attrition Rate =
DIVIDE(
    [Attrition Count],
    [Total Employees],
    0
)
```

When Department is used as the visual category, the visual's filter context calculates the rate separately for each department. Format it as a percentage.

## 7. Recommended Calculated Columns

Create these using **Modeling → New column**, not New measure.

### Age Group

```dax
Age Group =
SWITCH(
    TRUE(),
    emp_attrition[Age] <= 25, "18-25",
    emp_attrition[Age] <= 35, "26-35",
    emp_attrition[Age] <= 45, "36-45",
    emp_attrition[Age] <= 55, "46-55",
    "56+"
)
```

### Salary Slab

The following assumes `MonthlyIncome` is in rupees and converts it to annual income in lakh rupees.

```dax
Salary Slab =
VAR AnnualSalary =
    emp_attrition[MonthlyIncome] * 12
RETURN
SWITCH(
    TRUE(),
    AnnualSalary <= 300000, "0-3 LPA",
    AnnualSalary <= 600000, "3-6 LPA",
    AnnualSalary <= 1000000, "6-10 LPA",
    "10+ LPA"
)
```

### Salary Sort

```dax
Salary Sort =
SWITCH(
    emp_attrition[Salary Slab],
    "0-3 LPA", 1,
    "3-6 LPA", 2,
    "6-10 LPA", 3,
    "10+ LPA", 4
)
```

Set `Salary Slab` to **Sort by column → Salary Sort**.

### Experience Group

```dax
Experience Group =
SWITCH(
    TRUE(),
    emp_attrition[TotalWorkingYears] <= 5, "0-5 Years",
    emp_attrition[TotalWorkingYears] <= 10, "6-10 Years",
    emp_attrition[TotalWorkingYears] <= 20, "11-20 Years",
    "20+ Years"
)
```

## 8. Suggested Additional Visuals

To extend the current PBIX towards the supplied HR dashboard reference, consider adding:

1. **Attrition by Salary Slab** – Bar chart with Salary Slab as axis, employee count as values and Attrition as legend.
2. **Average Experience** – KPI card using the Average Experience measure.
3. **Attrition by Experience** – Column or line chart using TotalWorkingYears or Experience Group and Attrition Count.
4. **Age Group Distribution** – Column chart using Age Group and Total Employees.

For the Job Role and Job Satisfaction analysis, a Matrix can use:
- Rows: `JobRole`
- Columns: `JobSatisfaction`
- Values: `Attrition Count`

This displays the number of employees who left for each job role and satisfaction rating.

## 9. How to Open the Project

1. Open Power BI Desktop.
2. Select **File → Open report**.
3. Open `HR-Attrition Analysis.pbix`.
4. If Power BI requests the source file, browse to `emp_attrition(1).csv`.
5. Select **Transform data** to review the source and data types if required.
6. Select **Close & Apply** after any Power Query changes.
7. Review the report visuals and refresh the dataset when needed.

## 10. Important Notes

- The supplied CSV has 1,470 employees, 1,233 active employees and 237 employees who left. Use these figures rather than values from a different dashboard example.
- The reference screenshot and the supplied PBIX are not identical. The PBIX currently has the visuals listed in Section 5; additional visuals in Section 8 are recommendations, not claims about the current report.
- `YearsAtCompany` measures tenure at the current company. `TotalWorkingYears` measures total work experience. Use the one that matches the meaning of the chart or KPI.
- The salary-slab formula assumes rupee-denominated monthly income. Confirm the source currency before interpreting LPA categories.
- Attrition rate is calculated as employees who left divided by employees in the current filter context.
- Slicers and visual interactions can change displayed values. KPI results shown above are unfiltered whole-dataset figures.

## 11. Tools and Technologies

- Microsoft Power BI Desktop
- Power Query
- DAX (Data Analysis Expressions)
- CSV dataset

## 12. Project Objective

The objective of this project is to transform employee data into an interactive HR analytics report that helps users monitor workforce size, understand attrition patterns and compare employee attrition across demographic and organizational categories.
