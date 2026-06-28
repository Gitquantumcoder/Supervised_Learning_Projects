# House Price Predictor

Predicting house sale prices using a linear regression pipeline built in a Jupyter notebook.

## Project Overview

This project uses house sales data to train a regression model that predicts `SalePrice` based on property features. The workflow includes data cleaning, feature encoding, train/test splitting, model training, and evaluation.

## Files

- `house_price_predictor.ipynb` — the notebook containing the full workflow
- `HousePricePrediction.csv` — dataset used for training and testing
- `Supervised_ML_Assignment1.pdf` — assignment brief / project documentation

## Dataset

The dataset contains residential property features along with the target variable `SalePrice`.

## Key Steps

1. Load and inspect the data with `pandas`
2. Drop the `Id` column
3. Fill missing `SalePrice` values with the mean
4. Drop rows with remaining null values
5. Encode categorical columns using one-hot encoding
6. Split the data into training and test sets
7. Train a `LinearRegression` model
8. Evaluate using R2, MAE, RMSE, and MAPE
9. Optionally scale features and retrain the model

## Dependencies

Install dependencies with:

```bash
pip install -r requirements.txt
```

## Requirements

- `pandas`
- `numpy`
- `scikit-learn`

## Run

Open the notebook and run the cells in order:

```bash
jupyter notebook house_price_predictor.ipynb
```

Make sure `HousePricePrediction.csv` is present in the same folder.
