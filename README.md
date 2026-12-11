# Sales Transactions Data Cleaning with Python

A practical data preparation project that cleans a sales transactions dataset with Pandas and validates the result before further analysis.

## Project Overview

The notebook inspects the source data, applies common data quality fixes, and exports a cleaned CSV file. The workflow is designed to make the records more consistent and ready for analysis in Python or Power BI.

## Cleaning Workflow

- Inspect columns, data types, and sample records
- Identify missing values and duplicate rows
- Convert the transaction date to datetime
- Trim extra spaces from text fields
- Check values in age, quantity, rating, and discount fields
- Verify transaction ID uniqueness
- Export the cleaned dataset

## Tools

Python, Pandas, NumPy, Jupyter Notebook

## Project Files

- [Cleaning notebook](data_cleaning.ipynb)
- [Example dataset](demo_data.csv)

## Getting Started

Open the notebook in Jupyter Notebook or Google Colab and run the cells in order. The notebook reads the included CSV file.

## Skills Demonstrated

Data cleaning, missing-value handling, duplicate removal, type conversion, and data quality validation.