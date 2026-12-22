# HarbourFresh Food Waste Analysis

## Project Overview

HarbourFresh is a fictional grocery retail chain operating five stores. 
This project focuses on analysing food waste across its stores and departments using Python and descriptive data analysis techniques.

The purpose of the project is to identify food-waste patterns, 
investigate data-quality issues and provide actionable recommendations to help management improve inventory planning,
 reduce unnecessary waste and make better ordering decisions.

## Business Problem

Food waste can result in financial losses, inefficient inventory management and unnecessary stock disposal.

HarbourFresh wants to understand:
- Which departments generate the most food waste?
- Which stores experience the highest levels of waste?
- How does food waste change over time?
- Are there relationships between promotions, temperature, sales volumes and food waste?
- How can historical waste patterns support better ordering decisions?

## Project Objectives

1. Inspect and understand the raw dataset.
2. Identify missing values, duplicate records and invalid data.
3. Clean and validate the dataset using Python.
4. Perform Exploratory Data Analysis (EDA).
5. Analyse food waste by store, department and week.
6. Create visualisations to communicate findings.
7. Develop data-driven recommendations for management.

## Dataset Description

The project uses two CSV files:

| Dataset | Description |
|---|---|
| `harbourfresh_waste_raw.csv` | Raw food-waste and sales dataset |
| `weekly_waste_wide.csv` | Weekly food-waste data in wide format |

The raw dataset contains 360 records and 8 columns.

### Data Dictionary

| Column | Description |
|---|---|
| `record_id` | Unique identifier for each record |
| `sale_date` | Date of the sales and waste record |
| `store` | Store where the transaction was recorded |
| `department` | Grocery department |
| `promo` | Indicates whether a promotion was active |
| `avg_temp_c` | Average temperature in Celsius |
| `units_sold` | Number of units sold |
| `waste_units` | Number of units wasted |

## Tools and Technologies

- **Python** – Data analysis and programming.
- **Pandas** – Data manipulation and cleaning.
- **NumPy** – Numerical operations.
- **Matplotlib** – Data visualisation.
- **Jupyter Notebook** – Interactive analysis and documentation.
- **GitHub** – Project version control and portfolio presentation.

## Project Workflow

### 1. Data Loading and Inspection
- Import datasets using Pandas.
- Examine dataset dimensions and data types.
- Inspect missing values and descriptive statistics.

### 2. Data Quality Assessment
The initial inspection identified the following issues:

| Integrity Check | Issue | Rows Affected |
|---|---|---:|
| Uniqueness | Duplicate record IDs | 2 |
| Completeness | Missing store values | 2 |
| Validity | Negative waste values | 1 |
| Consistency | Waste values above 100 | 1 |

### 3. Data Cleaning
Cleaning was performed programmatically using Python.

The cleaning process included:
- Investigating duplicate records.
- Handling missing store values.
- Investigating negative waste values.
- Reviewing unusually high waste values.
- Converting date columns into appropriate formats.
- Preserving the original raw dataset.

The cleaning summary reported:
- Original records: 360
- Records retained: 354
- Records removed: 6

### 4. Exploratory Data Analysis

Descriptive statistics were calculated to understand the distribution of food waste.

The analysis included:
- Mean and median.
- Standard deviation.
- Interquartile range (IQR).
- Skewness.
- Department-level comparisons.
- Store-level comparisons.
- Weekly waste trends.

### 5. Data Visualisation

Matplotlib was used to create:
- Boxplots showing waste distribution by department.
- Boxplots showing waste distribution by store.
- Line charts showing weekly waste trends.

## Key Findings

Based on the descriptive analysis:

1. **Produce** recorded the highest average waste at 22.79 units.
2. **Frozen** recorded the lowest average waste at 6.96 units.
3. **Cedar Ridge** recorded the highest average waste among the five stores at 16.14 units.
4. **Mill Street** recorded the largest store-level IQR at 11.75, indicating greater variability in its waste levels.
5. The overall mean waste was 13.99 units, compared with a median of 12.7 units, suggesting a slight positive skew.

## Business Recommendations

Based on the findings, the following actions are recommended:

- Review ordering quantities in the Produce department.
- Investigate stock rotation and shelf-life management.
- Review ordering and inventory practices at Cedar Ridge.
- Investigate fluctuations in waste levels at Mill Street.
- Use weekly sales and waste trends to improve demand forecasting.
- Monitor waste as a percentage of units sold to enable fair comparisons between stores.

## Project Structure

```text
HarbourFresh-Food-Waste-Analysis/
│
├── data/
│   ├── harbourfresh_waste_raw.csv
│   └── weekly_waste_wide.csv
│
├── outputs/
│   ├── cleaned_data.csv
│   └── visualisations/
│
├── notebooks/
│   └── harbourfresh_analysis.ipynb
│
└── README.md
```

*Note: Adjust the folder structure to match your actual GitHub repository.*

## How to Run the Project

### Step 1: Clone the repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### Step 2: Install dependencies

```bash
pip install pandas numpy matplotlib jupyter
```

### Step 3: Open Jupyter Notebook

```bash
jupyter notebook
```

### Step 4: Run the analysis

Open the HarbourFresh notebook and execute the cells sequentially.

## Conclusion

This project demonstrates how descriptive data analysis can transform raw operational data into meaningful business insights.

By identifying food-waste patterns across stores and departments, HarbourFresh can make more informed inventory decisions, improve ordering accuracy and reduce avoidable food waste.

## Skills Demonstrated

- Data loading and inspection
- Data cleaning and validation
- Exploratory Data Analysis (EDA)
- Descriptive statistics
- Data aggregation and grouping
- Data visualisation
- Business intelligence
- Data-driven decision-making

---

**Project:** HarbourFresh Food Waste Analysis  
**Category:** Data Science / Exploratory Data Analysis  
**Tools:** Python, Pandas, NumPy, Matplotlib and Jupyter Notebook  
**Author:** Peter Mavazhe