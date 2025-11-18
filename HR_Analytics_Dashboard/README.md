# 📈 HR Analytics Dashboard

This project is a comprehensive Analytics Dashboard developed using Power BI to monitor critical HR metrics such as **Employee Performance, Attrition Rates,** and **Salary Distribution**. The primary goal of the project is to provide HR managers with clear, actionable insights for making data-driven strategic decisions.

## 🌟 Core Focus Areas of the Project

1.  **Attrition Management:** Comparing the overall attrition rate against a target (10%) and identifying departments with the highest turnover.
2.  **Salary-Performance Relationship:** Analyzing the correlation between employee salary brackets and their average performance scores.
3.  **Employee Profile:** Dynamically analyzing employee data using various filters (Department, Job Role, Age Group).

---

## 🛠️ Technologies and Methodologies Used

| Technology | Purpose |
| :--- | :--- |
| **Power BI Desktop** | Data modeling, DAX calculations, and visualization development. |
| **Power Query** | Data cleaning, filling missing values (Nulls), and creating hypothetical date columns like `HireDate`. |
| **DAX** | Calculating complex ratios such as `Attrition Rate` and metrics like `Avg Performance Rating`. |

---

## 📊 Key Metrics and Visual Elements

### 1. KPI Cards and Gauges
* **KPI Cards:** Total Employees, Total Leavers.
* **Attrition Rate:** The rate of employee turnover.
* **KPI Gauge:** Compares the Attrition Rate against the company target of **10%** (`0.10`).

### 2. Critical Visual: Performance Heatmap (Matrix)
* **Purpose:** Visualizing the relationship between performance and salary bracket using conditional formatting.
* **Insight:** Immediately highlights potential problem areas (red tones) where high salary may not correlate with high performance.

### 3. Filters (Slicers)
The following slicers are available for dynamic analysis: **`Department`**, **`JobRole`**, **`MaritalStatus`**, and **`AgeGroup`**.

---

## ⚙️ Data Modeling Steps (Power Query)

The core data preparation steps applied in the report:

1.  **Cleaning:** Redundant columns (EmployeeCount, StandardHours, Over18) were removed, and **Null** values in the `YearsWithCurrManager` column were filled with **0**.
2.  **Date Derivation:** A **`HireDate`** column was derived using the `YearsAtCompany` data, based on a hypothetical reporting date (e.g., December 31, 2024).
3.  **DAX Preparation:** An **`Is_Leaver`** flag column (Yes=1, No=0) was created based on the `Attrition` column.

