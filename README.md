# Mortgage Default Modeling & Competing Risk Analysis

## Project Overview

Analyzed Fannie Mae mortgage loan performance across the 2006 and 2007 acquisition cohorts to quantify default risk, prepayment behavior, and borrower credit characteristics.

## Methodology

- Processed large-scale mortgage datasets using DuckDB and Parquet.
- Constructed loan-month panels and reconciled default and prepayment events.
- Applied Kaplan–Meier and competing-risk survival analysis.
- Segmented mortgage default risk by FICO and LTV.
- Developed logistic regression models for monthly default probabilities.
- Validated model calibration across mortgage vintages.
- Conducted prepayment sensitivity and scenario analysis.

## Key Results

| Metric | Result |
|---|---:|
| 2006 Eligible Loan-Months | 7,756,206 |
| 2007 Eligible Loan-Months | 7,591,825 |
| Kaplan–Meier Default Estimate | 3.18% |
| Competing-Risk Default Estimate | 2.61% |
| Observed-to-Expected Default Ratio | 2.54x |

## Technologies

Python | pandas | NumPy | DuckDB | statsmodels | Matplotlib | Parquet

## Skills Demonstrated

RMBS Analytics | Credit Risk Modeling | Survival Analysis | Competing Risks | Logistic Regression | Vintage Analysis | Model Calibration | Scenario Analysis

## Usage

Run the notebook in Google Colab with the Fannie Mae 2006 Q1 and 2007 Q1 loan-performance datasets and matching glossary.
