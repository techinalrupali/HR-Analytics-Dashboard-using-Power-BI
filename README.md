# HR-Analytics-Dashboard-using-Power-BI

This project is an interactive HR Analytics Dashboard created using Microsoft Power BI to analyze workforce demographics, employee attrition, salary slabs, job satisfaction, experience trends, and department-wise employee distribution.

## 👥 HR Analytics Dashboard – Power BI Project

### 📌 Project Overview

The **HR Analytics Dashboard** is a Power BI data analytics project designed to analyze employee records and uncover actionable insights around workforce retention and attrition.

This dashboard provides an overview of total employees, active employees, attrition count, attrition rate percentage, average age, average experience, department-wise attrition, salary slab breakdown, job role satisfaction levels, age group distribution, gender split, and experience-based attrition trends using KPI cards, interactive slicers, and charts.

The main objective of this project is to transform raw HR data into meaningful visual insights that help HR teams understand turnover drivers, identify high-risk employee segments, and improve workforce retention strategies.

### 🎯 Project Objectives

* Track key workforce metrics through KPI cards (`Total Employees`, `Active Employees`, `Attrition Count`, `Attrition Rate %`, `Average Age`, and `Avg Experience`).
* Enable dynamic filtering across `Department` and `AgeGroup` (`18-25`, `26-35`, `36-45`, `46-55`, `55+`).
* Analyze employee attrition across departments (`Administration`, `Sales`, `Operations`, `IT`, `Marketing`, `Human Resources`, and `Finance`).
* Compare attrition vs. retention across salary slabs (`0-3 LPA`, `3-6 LPA`, `6-10 LPA`, and `10+ LPA`).
* Examine attrition across job roles and job satisfaction ratings (`1` to `4`).
* Explore workforce demographics by age group, gender, total years of experience, and department headcount.

### 🛠️ Tools & Technologies Used

* Microsoft Power BI
* Power Query (Data Cleaning & Transformation)
* DAX (Measures & KPI Calculations)
* Interactive Slicers & Filters
* Data Modeling
* Data Visualization

### 📊 Dashboard KPIs

The dashboard includes the following key performance indicators:

| KPI | Value |
| :--- | :--- |
| Total Employees | 1.417K |
| Active Employees | 1.186K |
| Attrition Count | 231 |
| Attrition Rate % | 16.3% |
| Average Age | 36.94 |
| Avg Experience | 7.04 |

### 📈 Dashboard Visualizations

The dashboard contains seven major visualizations along with interactive slicers (`Department` and `AgeGroup`):

1. **Attrition By Department**: A donut chart displaying the breakdown of the `231` attrition cases across departments, led by `Administration` (`84` / `36%`), `Sales` (`52` / `23%`), `Operations` (`43` / `19%`), and `IT` (`30` / `13%`).
2. **Attrition By Salary Slab**: A clustered bar chart comparing `Attrition = No` vs. `Attrition = Yes` across `6-10 LPA` (`399` retained / `73` left), `0-3 LPA` (`299` / `61`), `3-6 LPA` (`293` / `49`), and `10+ LPA` (`195` / `48`).
3. **Attrition By Job Role & Job Satisfaction**: A heat-mapped matrix showing attrition counts across job roles (`Laboratory Technician`: `59`, `Sales Executive`: `56`, `Research Scientist`: `45`, `Sales Representative`: `34`, `Human Resources`: `12`, `Manufacturing Director`: `9`, `Manager`: `5`, `Research Director`: `2`) broken down by job satisfaction ratings `1` through `4`.
4. **Age Group Distribution**: A column chart showing employee distribution across age brackets (`26-35`, `36-45`, `46-55`, `18-25`, and `55+`), with the `26-35` group forming the largest workforce segment.
5. **Attrition By Gender**: A pie chart showing gender distribution among employees who left (`Male`: `146` / `63%`, `Female`: `85` / `37%`).
6. **Attrition Trend By Experience**: An area chart tracking attrition across `TotalExperience(Years)` from `0` to `40` years, showing higher turnover in early-to-mid career years.
7. **Department-Wise Employee Count**: A funnel chart showing total headcount across departments: `Operations` (`512`), `Administration` (`406`), `Sales` (`207`), `IT` (`166`), `Marketing` (`64`), `Human Resources` (`39`), and `Finance` (`23`).

### 🔍 Key Insights

* Out of **1.417K** total employees, **1.186K** are active and **231** have left the organization, resulting in an overall **16.3%** attrition rate.
* The workforce has an average age of **36.94 years** and an average tenure/experience of **7.04 years**, with the **26–35** age group representing the largest employee segment.
* **Administration** (`84` employees / `36%`), **Sales** (`52` / `23%`), and **Operations** (`43` / `19%`) account for the majority of total attrition.
* By job role, **Laboratory Technician** (`59`), **Sales Executive** (`56`), and **Research Scientist** (`45`) record the highest attrition counts.
* Employees in the **6–10 LPA** (`73`) and **0–3 LPA** (`61`) salary slabs account for the highest volume of departures.
* Male employees represent **63%** (`146`) of total attrition compared to **37%** (`85`) for female employees.

### 📁 Project Files

* `HR Analytics Dashboard.pbix` – Power BI Desktop file containing the data model, DAX measures, and interactive dashboard.
* `HR Analytics Dashboard.png` – Screenshot of the completed Power BI dashboard.
* `HR Analytics Dataset.xlsx` *(or `.csv`)* – Raw HR dataset used for analysis.

### 📂 Dataset Columns

Update or confirm the exact column headers from your dataset file:

| Column Name | Description |
| :--- | :--- |
| Employee ID | Unique identifier for each employee |
| Age | Age of the employee |
| AgeGroup | Categorized age bracket (`18-25`, `26-35`, `36-45`, `46-55`, `55+`) |
| Gender | Gender of the employee (`Male` / `Female`) |
| Department | Department where the employee works |
| JobRole | Specific job title/role of the employee |
| JobSatisfaction | Job satisfaction rating (`1` to `4`) |
| SalarySlab | Compensation bracket (`0-3 LPA`, `3-6 LPA`, `6-10 LPA`, `10+ LPA`) |
| TotalExperience(Years) | Total years of work experience |
| Attrition | Whether the employee left the company (`Yes` / `No`) |

### 💡 Skills Demonstrated

* Data Cleaning and Transformation (Power Query)
* Data Modeling
* DAX Calculations & KPI Development
* Exploratory Data Analysis (EDA)
* Interactive Dashboard Design
* Data Visualization
* HR Workforce & Attrition Analysis

### 🚀 How to Use This Project

1. Download the `.pbix` file from this repository.
2. Open the file using **Microsoft Power BI Desktop**.
3. Use the `Department` slicer on the left and the `AgeGroup` slicer at the top right to filter visuals dynamically.
4. Hover over charts and matrix cells to explore detailed tooltips and workforce insights.

### 👩‍💻 Author

Rupali Birajdar  
Aspiring Data Analyst | Excel | SQL | Power BI | Tableau | Python
