# NHIS-Immigration-Health-Project
Analysis of the association between years in the United States and diabetes and hypertension among foreign-born adults using 2024 NHIS data

# The Odds of the American Dream: Immigration Duration and the Odds of Diabetes and Hypertension Among Foreign-Born Adults

## Project Overview

This project examines the association between time spent in the United States and the likelihood of being diagnosed with diabetes and hypertension among foreign-born adults.

Using data from the 2024 National Health Interview Survey (NHIS), the analysis explores whether years lived in the United States are associated with these health outcomes while accounting for other demographic, socioeconomic, and behavioral factors.

## Data

The analysis uses the 2024 NHIS Sample Adult public-use dataset.

**Download the dataset:** [2024 NHIS Sample Adult CSV data](https://ftp.cdc.gov/pub/Health_Statistics/NCHS/Datasets/NHIS/2024/adult24csv.zip)

Download and extract the ZIP file. Place the resulting `adult24.csv` file inside a folder named `data` in the project directory.

## Project Files

- `NHIS_Analysis.qmd` – Quarto source file containing the data preparation, analysis, and models.
- `Project_Report.pdf` – Final project report.
- `Graphs.qmd` - Graphs of Distribution of Respondents

## Methods

The analysis includes descriptive statistics, visualizations, logistic regression, model selection using AIC, and penalized logistic regression methods (ridge, lasso, and elastic net).


## Data Source

National Center for Health Statistics (NCHS). 2024 National Health Interview Survey (NHIS). Centers for Disease Control and Prevention.

[2024 NHIS Documentation](https://www.cdc.gov/nchs/nhis/documentation/2024-nhis.html)
