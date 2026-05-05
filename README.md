# Python Data Cleaning Toolkit
This repository contains a comprehensive Python-based toolkit for cleaning and preprocessing employee records. 
It focuses on transforming raw data into a structured, analysis-ready format using the Pandas library.

# Key Features
Missing Value Analysis:  Identifies and counts null values across all columns to assess data integrity.  
Deduplication:           Detects and removes duplicate records to ensure each employee entry is unique. 
Min-Max Normalization:   Scales the AGE column to a range between 0 and 1 for better performance in various algorithms.  
Standardization:         Applies Z-score-like standardization to the SALARY column using the column's standard deviation.  
Categorical Imputation:  Handles missing data in the GENDER column by filling gaps with the statistical mode.

# Prerequisites
Python 3.x
Pandas
Jupyter Notebook or JupyterLab
