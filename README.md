
---

### 🟦 Project 2 – HR Attrition Analytics

**Repo:** `hr-attrition-analytics-pbi`

```markdown
# HR Attrition Analytics – Power BI

## 📌 Overview
This dashboard analyzes employee attrition to help HR understand where and why employees are leaving.

## 🎯 Objectives
- Track overall attrition rate
- Identify high-risk departments and job roles
- Analyze impact of age, salary, and tenure on attrition

## 🧰 Tech Stack
- Power BI
- Power Query
- DAX

## 🧮 Key DAX

```DAX
Total Employees = COUNT(Employee[EmployeeID])

Attrition Count =
CALCULATE(
    COUNT(Employee[EmployeeID]),
    Employee[Attrition] = "Yes"
)

Attrition Rate =
DIVIDE([Attrition Count], [Total Employees])
