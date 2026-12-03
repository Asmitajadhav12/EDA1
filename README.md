

readme = """
# Indian E-Commerce Transaction Analysis

## Project Information
- Course: PGCP-BDA
- Institute: C-DAC Kharghar
- Project Type: Exploratory Data Analysis
- Dataset Period: January 2022 – December 2024
- Dataset Size: 2,000,000 transactions

## Project Overview
This project analyses large-scale Indian e-commerce transaction
data to identify patterns in customer behaviour, product returns,
delivery performance, payment preferences, regional performance
and product categories.

## Objectives
1. Analyse customer purchasing behaviour.
2. Study product return patterns.
3. Evaluate delivery performance.
4. Examine payment preferences.
5. Compare regional and category performance.
6. Identify data quality issues and anomalies.

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook
- ReportLab

## Project Structure
- data/: Raw and processed datasets
- notebooks/: EDA notebook
- reports/: PDF reports
- visualizations/: Generated charts
- scripts/: Supporting Python scripts

## Key Findings
- 2 million cleaned transaction records.
- 30,000 exact duplicate records removed.
- 300,549 returned transactions.
- Delivery, payment and customer behaviour patterns analysed.
- Four visualizations generated.

## Reports
1. Data Cleaning Report
2. Exploratory Data Analysis Report
3. Executive Summary

## How to Run
1. Install Python.
2. Install dependencies using:
   pip install -r requirements.txt
3. Open the Jupyter Notebook.
4. Execute the notebook cells in sequence.

## Limitations
Certain missing values, financial inconsistencies and chronology
issues require additional business validation. Refer to the reports
for detailed limitations.
"""

(PROJECT_DIR / "README.md").write_text(
    readme.strip(),
    encoding="utf-8"
)

print("README.md created!")