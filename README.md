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

1. Download [the notebook](data_cleaning.ipynb) and [the sample CSV](demo_data.csv) into the same folder.
2. For a local run, install the dependencies with `python -m pip install jupyter pandas numpy`, then run `jupyter notebook` from that folder. If you use Google Colab, open the notebook and upload `demo_data.csv` to the session's working directory before running it.
3. Run all the cells in order. The last cell writes `cleaned_data.csv` to the working directory. In Colab, download it from the Files panel.

## Cleaning Results

The saved notebook run on `demo_data.csv` shows:

| Check | Before | After |
| --- | ---: | ---: |
| Rows | 133 | 130 |
| Missing ages | 11 | 0 |
| Missing payment methods | 5 | 0 |
| Missing ratings | 11 | 0 |

The notebook removed three duplicate rows and verified that the 130 remaining rows have unique transaction IDs.

## Skills Demonstrated

Data cleaning, missing-value handling, duplicate removal, type conversion, and data quality validation.