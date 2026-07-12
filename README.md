# Bank Customer Data Analysis and Insights
## Systematic Data Cleaning & Exploratory Analysis of a Messy Banking Dataset

## Project Overview
Real-world data is rarely clean. This project demonstrates the full 
data cleaning pipeline — from raw, inconsistent data to a structured, 
analysis-ready dataset. Using a deliberately messy version of a bank 
customer dataset, this project identifies and resolves data quality 
issues before performing exploratory analysis to uncover patterns in 
customer demographics, credit profiles, and tenure behavior.

## Dataset
[Bank Customer Churn - Maven Analytics](https://mavenanalytics.io)
- 10,000 rows × 8 columns (messy version)
- Issues identified: missing values, inconsistent geography labels, 
  Euro symbols in salary column, float Age values, duplicate records

## Data Cleaning Steps
1. **Missing Values** — Surname filled with "Unknown", Age imputed with column mean
2. **Duplicates** — All duplicate records identified and removed
3. **Geography Standardization** — Unified "FRA", "FR", "French" → "France" 
   and equivalent abbreviations for Spain and Germany
4. **Type Conversion** — Age converted from float to integer using astype()
5. **Currency Cleaning** — Euro symbol (€) removed from EstimatedSalary, 
   converted to float
6. **Feature Engineering** — TenureCategory (Long Term / Short Term) and 
   CreditCategory (Poor → Excellent) created using apply() and lambda

## Key Findings
1. **France dominates** the customer base (~50%) but Germany exhibits a 
   disproportionately higher churn risk
2. **Inactive members exit at nearly double the rate** of active members — 
   engagement is the strongest predictor of retention
3. **Age 40-60 is the danger zone** — churn accelerates significantly after 
   40, with the 50-59 bracket showing the highest concentration
4. **Credit scores are relatively consistent** across tenure categories — 
   long-term customers don't necessarily have better credit profiles
5. **Traditional indicators like credit card ownership** show minimal impact 
   on exit decisions

## Tools Used
- Python
- Pandas
- Seaborn
- Matplotlib
- Jupyter Notebook

## Skills Demonstrated
- Real-world messy data cleaning
- String operations (str.replace, str.contains)
- Type conversion (pd.to_numeric, astype)
- Feature engineering with apply() and lambda
- Multi-condition lambda functions
- Exploratory Data Analysis (EDA)
- Data visualization (countplot, boxplot, histplot, line chart)

## How to View
Open `Bank_analysis_2.ipynb` to see the full cleaning pipeline 
and analysis with code, visualizations, and findings.
