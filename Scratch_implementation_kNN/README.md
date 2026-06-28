# KNN Regressor from Scratch

A scratch implementation of the K-Nearest Neighbors regressor using NumPy, demonstrated in a Jupyter notebook.

## Project Overview

This project builds a custom `KNNRegressor` class that predicts continuous values by averaging the target values of the k closest training points. The notebook includes a small example dataset and demonstrates model training and prediction.

## Files

- `knn_regressor_scratch.ipynb` — the notebook with the implementation and example usage
- `Scratch Implementation_Assignment.pdf` — assignment brief / project documentation

## Key Steps

1. Implement the `KNNRegressor` class
2. Compute Euclidean distance between samples
3. Select the `k` nearest neighbors for each prediction
4. Predict the output by averaging neighbor target values
5. Test the regressor on a sample dataset

## Dependencies

Install dependencies with:

```bash
pip install -r requirements.txt
```

## Requirements

- `numpy`
- `jupyter`

## Run

Open the notebook and run the cells in order:

```bash
jupyter notebook knn_regressor_scratch.ipynb
```
