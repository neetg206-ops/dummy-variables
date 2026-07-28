# dummy-variables

# Revenue Forecasting with Dummy Variables and Interaction Terms

## Overview

This notebook builds an OLS regression model that forecasts monthly revenue as a function of production, with a seasonal dummy variable for winter months and an interaction term between production and the winter dummy. It comes from AFM 244 coursework and uses a heating and cooling degree day dataset from AICPA.

## Data

The source file is `AICPA_regressionAnalysisData.csv`. Each row is one month and contains

- `type`, a label of `dt4training` or `dt4testing` used to split the data
- `date`, the month end date
- `revenue`, the dependent variable
- `production`, the main independent variable
- `coolDD` and `heatDD`, cooling and heating degree days for that month

## Feature Engineering

Two features are derived from the date column.

- `winter_DV`, a dummy variable equal to 1 when the month is December, January, or February, and 0 otherwise
- `winter_interaction`, calculated as `production * winter_DV`, which lets the slope on production differ between winter and non winter months

## Model

The data is split into training and testing sets using the `type` column, and an OLS model is fit on the training set with `production`, `winter_DV`, and `winter_interaction` as predictors of `revenue`.

The fitted coefficients were

| Term | Coefficient |
|---|---|
| Intercept | 5,629,257.08 |
| production | 13.51 |
| winter_DV | -201,742.73 |
| winter_interaction | 14.16 |

This gives two separate lines depending on season.

Non winter months
`revenue = 5,629,257.08 + 13.51 * production`

Winter months
`revenue = 5,629,257.08 + 13.51 * production + 14.16 * production - 201,742.73`

## Evaluation

The model is applied to the test set, and the absolute percentage error is calculated for each observation. The mean absolute percentage error (MAPE) across the test set was approximately 15.9 percent. I'd recommend re-checking this figure against your own run of the notebook before citing it elsewhere, since it depends on the exact train and test split in the CSV.

## Visualization

A scatter plot of actual production against revenue is shown along with two fitted lines, one for winter months and one for non winter months, so the shift in intercept and slope from the dummy and interaction terms can be seen directly.

## Requirements

- numpy
- pandas
- matplotlib
- statsmodels

## Files

- `AFM_244_Week_10_Lecture_Dummy_Variables.ipynb`, the notebook containing all code above
- `AICPA_regressionAnalysisData.csv`, the input dataset (not included here, add your own copy to run the notebook)

## Notes

This notebook only reports coefficients and MAPE. It does not compute R squared, p values, or confidence intervals, so if your portfolio write up references those, you would need to generate them separately using `model1.summary()` in statsmodels, and I'd suggest verifying the exact syntax against the current statsmodels docs before running it.
