# Diwali Sales Data Analysis

An end-to-end **Data Cleaning** and **Exploratory Data Analysis (EDA)** project examining Diwali retail sales transactions across customer demographics, geography, occupations, and product categories to uncover purchasing patterns and actionable marketing insights.

## Table of Contents

* [Project Overview](#project-overview)

* [Dataset Description](#dataset-description)

* [Tech Stack](#tech-stack)

* [Repository Structure](#repository-structure)

* [Analysis Workflow](#analysis-workflow)

* [Key Findings & Business Insights](#key-findings--business-insights)

* [Getting Started](#getting-started)

* [License](#license)

## Project Overview

This project delivers an end-to-end **Data Cleaning** and **Exploratory Data Analysis (EDA)** workflow on the Diwali retail sales dataset (`11,251` raw records refined to `11,239` complete records across `13` fields). Built with Python (`pandas`, `numpy`, `matplotlib`, and `seaborn`), it removes empty and incomplete entries, formats key variables for clear visual comparisons, and examines order counts (`Orders`) and purchase amounts (`Amount`) across **Gender**, **Age Group**, **State**, **Marital Status**, **Occupation**, and **Product Category**. The analysis surfaces high-value buyer segments—led by female shoppers and the **26–35** age group—alongside right-skewed order spend and top regional and product drivers to inform festive stock allocation and targeted marketing.

## Dataset Description

* **Source File:** `Diwali Sales Data.csv`

* **Raw Dimensions:** `11,251` rows × `15` columns

* **Cleaned Dimensions:** `11,239` rows × `13` columns (plus an optional derived `Marital_Label` column for readable visualizations)

| Metric | Count | Mean | Median | Std Dev | Min | Max | 
| ----- | ----- | ----- | ----- | ----- | ----- | ----- | 
| **Age** | 11,239 | 35.41 | 33.00 | 12.75 | 12 | 92 | 
| **Orders** | 11,239 | 2.49 | 2.00 | — | 1 | 4 | 
| **Amount** | 11,239 | 9,453.61 | 8,109.00 | 5,222.36 | 188 | 23,952 | 

## Tech Stack

* **Language:** Python 3.x

* **Data Manipulation:** `pandas`, `numpy`

* **Data Visualization:** `matplotlib`, `seaborn`

* **Environment:** Jupyter Notebook / JupyterLab

## Repository Structure

```
├── Diwali Sales Data.csv   # Raw input dataset
├── Sales_Analysis.ipynb    # Main data cleaning & EDA notebook
└── README.md               # Project documentation

```

## Analysis Workflow

### 1. Data Cleaning & Preprocessing

* **Loading Data:** Imported `Diwali Sales Data.csv` (`11,251` rows × `15` columns) using `encoding='unicode_escape'` so special characters in text columns load cleanly.

* **Inspecting Structure & Missing Values:** Checked dataset shape, column types (`df.info()`), and null counts (`df.isnull().sum()`), finding `Status` and `unnamed1` completely empty (`11,251` nulls each) and `Amount` missing `12` values.

* **Dropping Empty Columns & Null Rows:** Removed `Status` and `unnamed1` (`axis=1`) and dropped the `12` rows with missing `Amount`, leaving `11,239` complete records across `13` columns.

* **Data Type & Label Formatting:** Converted `Amount` from `float64` to `int` for clean integer/currency aggregation and mapped `Marital_Status` (`0` and `1`) to readable labels (`Unmarried` and `Married`) for clearer charts.

* **Summary Statistics:** Reviewed `.describe()` across `Age` (mean `35.41`, median `33`), `Orders` (mean `2.49`, median `2`), and `Amount` (mean `9,453.61`, median `8,109`) to check spread and right skew.

### 2. Exploratory Data Analysis (EDA)

* **Gender Analysis:** Plotted record counts by `Gender` and aggregated total `Amount` to compare transaction volume and revenue between female (`F`) and male (`M`) buyers.

* **Age Group Analysis:** Compared buyer counts across `Age Group` split by `Gender` (`hue='Gender'`) and ranked total sales `Amount` by age bracket to identify the top-spending age group (`26-35`).

* **Geographic Analysis:** Aggregated `Orders` by `State`, selected the top 10 states, and labeled each bar to highlight key regional markets.

* **Marital Status & Gender Analysis:** Compared record counts and total `Amount` across `Marital_Label` (`Unmarried` vs. `Married`), then grouped by both `Marital_Label` and `Gender` to see how marital status and gender interact.

* **Occupation Analysis:** Sorted occupations by record count, total `Amount`, and total `Orders` with rotated x-axis labels to compare high-frequency buyers against high-revenue professions.

* **Product Category Analysis:** Ranked `Product_Category` by record count, total `Amount`, and total `Orders` to separate high-volume categories from high-ticket revenue drivers.

## Key Findings & Business Insights

* **Primary Buyer Demographic:** Female shoppers (`F`) and customers in the **26–35** age bracket lead both transaction volume and total sales revenue, making them the core target audience for Diwali promotions.

* **Right-Skewed Order Value:** Average spend (`9,453.61`) exceeds median spend (`8,109`), showing that high-value orders substantially lift overall revenue.

* **Geographic & Category Prioritization:** Concentrating warehouse stock, fast-shipping logistics, and promotional ad spend on the top-performing states, high-spending occupations, and top revenue-generating product categories maximizes festive conversion and prevents stockouts.

## Getting Started

### Prerequisites

Install the required Python packages:

```
pip install numpy pandas matplotlib seaborn jupyter

```

### Running the Notebook

1. Clone this repository into a local directory:

   ```
   git clone https://github.com/shajiafatima721/diwali-sales-data-analysis.git
   cd diwali-sales-data-analysis
   
   ```

2. Ensure `Diwali Sales Data.csv` is in the same directory as `Sales_Analysis.ipynb`.

3. Launch Jupyter Notebook and run all cells:

   ```
   jupyter notebook Sales_Analysis.ipynb
   
   ```

## License

This project is open-source and available for educational and analytical use.
