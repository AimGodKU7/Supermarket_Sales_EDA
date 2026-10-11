# Supermarket Sales Exploratory Data Analysis (EDA)

## Project Overview

This project explores supermarket sales data using Python to identify sales patterns, customer purchasing behavior, product performance, and relationships between business variables.

## Objectives

- Analyze overall sales performance.
- Compare sales across product lines and branches.
- Explore customer demographics and payment preferences.
- Examine sales trends over time.
- Investigate numerical distributions, outliers, ratings, and correlations.
- Present findings through data visualizations.

## Tools & Technologies

- Python
- Pandas
- Matplotlib
- Seaborn
- Jupyter Notebook

## Dataset

The dataset contains **1,000 rows and 17 columns**, covering supermarket transactions from **January 1 to March 30, 2019**. It includes product information, sales, quantity, payment methods, customer details, ratings, and related financial measures.

## Project Structure

```text
Supermarket_Sales_EDA/
├── data/
│   └── SuperMarket Analysis.csv
├── notebooks/
│   └── EDA.ipynb
├── visualizations/
│   └── 19 exported charts
├── README.md
├── .gitignore
└── .gitattributes
```

## Analysis Workflow

1. Load and inspect the dataset.
2. Check data quality, missing values, and duplicate records.
3. Prepare columns for analysis, including date handling.
4. Perform exploratory data analysis using Pandas.
5. Create and customize visualizations with Matplotlib and Seaborn.
6. Analyze sales patterns, numerical distributions, outliers, ratings, and correlations.
7. Summarize findings and conclusions.

## Key Findings

- **Food and beverages** had the highest total sales among product lines.
- **Health and beauty** had the lowest total sales among product lines.
- **Home and lifestyle** had the highest average transaction value.
- **Fashion accessories** had the highest transaction count.
- **January** had the highest sales among the three months analyzed.
- **E-wallet** was the most frequently used payment method, while **cash** generated the highest total sales.
- Quantity and unit price showed positive relationships with sales.
- Customer ratings had almost no linear correlation with sales.

## How to Run

1. Clone or download this repository.
2. Install the required Python libraries.
3. Open `notebooks/EDA.ipynb` in Jupyter Notebook or VS Code.
4. Ensure the dataset path in the notebook points to the CSV file inside the `data/` folder.
5. Run the notebook cells in order.

## Author

**Utkarsh Kushwaha**
