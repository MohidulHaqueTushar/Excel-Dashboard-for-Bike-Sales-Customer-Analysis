# Excel Dashboard for Bike Sales Customer Analysis

Interactive dashboard analyzing customer demographics, income, and commute patterns to identify bike purchase drivers.

---

## Overview

This project explores a dataset of 1,000 customers to understand the factors that influence bike purchasing decisions. The analysis covers demographic attributes such as gender, age, marital status, and education level, as well as financial and behavioral factors including income, occupation, car ownership, and commute distance.

The final output is an interactive Excel dashboard built with pivot tables, pivot charts, and slicers, designed to allow dynamic filtering and exploration of the data.

---

![Dashboard Preview](Images/dashboard_preview.PNG)

## Dataset

The dataset contains one record per customer with the following fields:

| Field | Description |
|---|---|
| ID | Unique customer identifier |
| Marital Status | Married or Single |
| Gender | Male or Female |
| Income | Annual income in USD |
| Children | Number of children |
| Education | Highest level of education attained |
| Occupation | Employment category |
| Home Owner | Whether the customer owns a home |
| Cars | Number of cars owned |
| Commute Distance | Daily commute distance range |
| Region | Geographic region (Europe, North America, Pacific) |
| Age | Customer age |
| Purchased Bike | Target variable — Yes or No |

---

## Dashboard Features

The dashboard consists of three visualizations and an interactive filter panel.

**Average Income per Purchase**
A clustered bar chart comparing the average income of customers who did and did not purchase a bike, segmented by gender. Customers who purchased a bike consistently show higher average incomes across both genders.

**Customer Age Bracket**
A line chart displaying bike purchase counts across three age groups: Adolescent, Middle Age, and Old. Middle-aged customers represent the highest purchase volume.

**Commute Distance vs. Bike Purchase**
A line chart showing how purchase behavior varies across commute distance ranges (0-1 Miles through 10+ Miles). Customers with shorter commutes are more likely to purchase a bike.

**Interactive Slicers**
The dashboard includes slicers for Marital Status, Region, and Education, allowing all three charts to be filtered simultaneously for segmented analysis.

---

## Tools Used

- Microsoft Excel
- Pivot Tables
- Pivot Charts
- Slicers

---

## Key Findings

- Higher-income customers are more likely to purchase a bike, regardless of gender.
- Middle-aged customers are the most active buyers; purchase rates decline significantly among older customers.
- Customers with shorter commutes (0-1 miles) show the strongest purchase intent, suggesting bikes are used for short-distance travel.
- Regional and educational filters reveal further variation in purchasing behavior when applied through the dashboard slicers.

---

## Project Structure

```
Images/
├──dashboard_preview.png
├──pivot_table_01.png
├──pivot_table_02.png
├──pivot_table_03.png
Raw Data and Completed Dashboard/
└──Excel_Project_Dataset.xlsx

README.md
```

---

## How to Use

1. Open `Excel_Project_Dataset.xlsx` in Microsoft Excel.
2. Navigate to the dashboard sheet.
3. Use the slicers on the right panel to filter by Marital Status, Region, or Education.
4. All three charts update dynamically based on the selected filters.
