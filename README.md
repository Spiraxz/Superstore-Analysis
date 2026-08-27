# Superstore Sales Analysis

This project explores the Sample Superstore dataset using Python and Power BI. It includes a Jupyter notebook for exploratory data analysis and a Power BI report for dashboard-style business insights.

## Project Files

- `superstore-sales-analysis.ipynb` - Python notebook for cleaning, exploring, and visualizing the data.
- `Sample - Superstore.csv` - Source dataset used for the analysis.
- `sales.pbix` - Power BI report built from the Superstore data.

## Analysis Overview

The notebook analyzes sales, profit, discount, and quantity patterns across the Superstore dataset. It includes:

- Data loading and inspection
- Missing value and duplicate checks
- Summary statistics
- Distribution plots for sales, profit, and discount
- Relationship analysis between sales, profit, discount, and quantity
- Category and sub-category level performance analysis
- Correlation heatmap for numeric fields

## Requirements

To run the notebook locally, install:

```bash
pip install pandas seaborn matplotlib
```

You will also need Jupyter Notebook or JupyterLab.

## How to Run

1. Open `superstore-sales-analysis.ipynb` in Jupyter Notebook, JupyterLab, VS Code, or Kaggle.
2. Make sure `Sample - Superstore.csv` is available in the same project folder, or update `DATASET_PATH` in the notebook if using a different location.
3. Run the notebook cells from top to bottom.

## Power BI Report

Open `sales.pbix` in Microsoft Power BI Desktop to view or edit the dashboard report.

## Dataset

The project uses the Sample Superstore dataset, a common retail dataset containing order details such as sales, profit, discount, category, sub-category, region, and shipping information.
