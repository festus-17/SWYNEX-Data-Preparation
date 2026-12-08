# Pima Indians Diabetes: Data Preparation

Task 1 – Prepare a dataset for data-science work.

## Dataset
- **Name:** Pima Indians Diabetes Database
- **Source:** UCI Machine Learning Repository / Kaggle (originally NIDDK)
- **Size:** 768 rows, 8 features + binary target `Outcome` (1 = diabetes)
- **Why:** Diabetes is a major risk factor for diabetic retinopathy, so the data is relevant to eye-health analytics. It also contains hidden missing values, which makes it a good cleaning exercise.

## Cleaning steps
1. Loaded and inspected the data (shape, types, summary stats, duplicates).
2. Found **disguised missing values**: zeros in `Glucose`, `BloodPressure`, `SkinThickness`, `Insulin`, `BMI` converted to `NaN`.
3. Imputed missing values with the **median per `Outcome` class** and added `<col>_was_missing` flag columns.
4. Fixed data types (integers for whole-number measures, `Outcome` as a category with a text label).
5. Checked duplicates (none) and outliers (IQR rule, kept).
6. Ran range checks and before/after comparisons, then saved `data/clean.csv`.

## Assumptions
| # | Assumption | Reason |
|---|-----------|--------|
| A1 | Zeros in Glucose, BloodPressure, SkinThickness, Insulin, BMI are missing | Physiologically impossible |
| A2 | Zeros in Pregnancies and Outcome are valid | Real count and class label |
| A3 | No rows dropped | Insulin ~48% missing; dropping loses too much data |
| A4 | Median, not mean | Skewed distributions |
| A5 | Median per Outcome class | The two groups differ clinically |
| A6 | Whole-number measures stored as integers | They are counts or whole-unit values |
| A7 | Outcome stored as a category | It is a label, not a quantity |
| A8 | Outliers kept | Within plausible clinical ranges |

**Limitation:** Group-median imputation reduces variance. For modelling, fit imputers on training data only to avoid leakage.

## Project structure
```
data/raw.csv                      original data (with column headers added)
data/clean.csv                    cleaned output
notebooks/data_preparation.ipynb  full workflow with outputs
requirements.txt
```

## How to run
```bash
pip install -r requirements.txt
jupyter notebook notebooks/data_preparation.ipynb
```
Run all cells from the `notebooks/` folder; the cleaned file is written to `data/clean.csv`.

## Author
Festus Otchere – [github.com/festus-17](https://github.com/festus-17)
