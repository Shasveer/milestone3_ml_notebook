# milestone3_ml_notebook

This repository contains Milestone 3 for a machine learning notebook implementation.

## Included files

- `milestone3_ml_notebook.ipynb`: Jupyter notebook implementing a basic machine learning workflow using `LogisticRegression`.
- `customer_churn.csv`: Customer churn dataset used for training and evaluating the model.

## Notebook contents

The notebook demonstrates:

- Loading the dataset with `pd.read_csv("customer_churn.csv")`
- Inspecting the data with `.head()`, `.info()`, and `.describe()`
- Defining feature variables `X` and target `y`
- Splitting the dataset into `X_train`, `X_test`, `y_train`, and `y_test`
- Training a `LogisticRegression` model stored as `model`
- Generating predictions stored as `y_pred`
- Evaluating performance with `accuracy_score` stored as `accuracy`

## How to run

1. Open `milestone3_ml_notebook.ipynb` in a Jupyter environment.
2. Run all cells from top to bottom.

The notebook is designed to run without manual input and uses the dataset file located in the repository root.