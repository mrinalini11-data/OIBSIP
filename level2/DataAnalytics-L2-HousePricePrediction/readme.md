# House Price Prediction with Linear Regression

## Problem Statement
Build and evaluate a linear regression model that predicts house prices from features such as area, location, number of rooms and age. The work covers data cleaning through to model interpretation.

## Dataset
A house price file with 9 columns. The target is `SalePrice`.

| Column | Meaning |
|---|---|
| `OverallQual` | Overall quality rating |
| `GrLivArea` | Living area above ground (sq ft) |
| `TotalBsmtSF` | Basement area (sq ft) |
| `LotArea` | Plot size (sq ft) |
| `BedroomAbvGr` | Bedrooms above ground |
| `FullBath` | Full bathrooms |
| `GarageCars` | Garage capacity in cars |
| `YearBuilt` | Year of construction, used to calculate `Age` |

## Tech Stack
Python, pandas, NumPy, scikit-learn, matplotlib, seaborn, Jupyter Notebook

## What I Did
1. Loaded the data and explored it (info, descriptive statistics, price distribution).
2. Checked for and removed duplicate rows.
3. Checked for null values and filled missing feature values with the training median.
4. Created the `Age` feature as 2026 minus `YearBuilt`.
5. Drew a correlation heatmap.
6. Split the data 80/20 and scaled the features.
7. Trained Linear Regression and Ridge models.
8. Evaluated them with MSE, RMSE and R².
9. Plotted actual vs. predicted prices, residuals and coefficients.

## Results

| Model | MSE | RMSE | R² |
|---|---|---|---|
| Linear Regression | add from notebook | add from notebook | add from notebook |
| Ridge (alpha=10) | add from notebook | add from notebook | add from notebook |

## Limitations
This file has no location column or other text column, so location was not studied and One-Hot Encoding was not applied.

## How to Run
1. Install the libraries: `pip install pandas numpy scikit-learn matplotlib seaborn notebook`
2. Keep the data file in the notebook's folder.
3. Open the notebook and run all cells in order.

## What Should Be Done Next
- Use a dataset with location, such as the full Kaggle House Prices `train.csv`, and apply One-Hot Encoding.
- Check the residual plot for a curve or funnel shape.
- Try different `alpha` values for Ridge, and compare with Lasso.
- Use cross-validation for a more reliable score.