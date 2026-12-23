# Sales Prediction using Linear Regression

A simple machine learning project that predicts `Sales` in the Sample Superstore dataset from the quantity ordered and the discount given.

## Dataset

`Sample - Superstore.csv` contains 9,994 rows and 21 columns of retail order data (orders, customers, products, sales, discounts and profit).

| Role | Column | Description |
|---|---|---|
| Input | `Quantity` | Number of units ordered |
| Input | `Discount` | Discount applied, as a fraction (0.20 = 20%) |
| Target | `Sales` | Sales value of the order line |

## Requirements

- Python 3
- pandas
- scikit-learn

```bash
pip install pandas scikit-learn notebook
```

## How to Run

**Google Colab**

1. Upload `ML_TASK_1_.ipynb` to Colab.
2. Upload the dataset to `/content/` and make sure it is named `Sample - Superstore.csv`.
3. Select **Runtime > Run all**.

**Locally**

1. Keep the notebook and the dataset in the same folder.
2. In the notebook, change the file path to `"Sample - Superstore.csv"`.
3. Run `jupyter notebook`, open the notebook and run all cells.

The file is read with `encoding="latin1"`.

## Workflow

1. Import the libraries.
2. Load the dataset.
3. Select `Quantity` and `Discount` as features and `Sales` as the target.
4. Split the data: 75% training (7,495 rows) and 25% testing (2,499 rows), with `random_state=42`.
5. Train a `LinearRegression` model.
6. Predict on the test set, evaluate, and compare actual with predicted sales.

## Results

| Metric | Value |
|---|---|
| Mean Absolute Error (MAE) | 274.01 |
| R² Score | 0.035 |

Fitted equation (coefficients rounded):

```
Sales = 41.20 + 53.02 × Quantity − 118.07 × Discount
```

## Conclusion

The model explains only about 3.5% of the variation in sales on the test data, so it is not suitable for accurate prediction. `Quantity` and `Discount` alone do not carry enough information, since sales also depend on the price of each product.

## Possible Improvements

- Add categorical features such as `Category`, `Sub-Category`, `Segment` and `Region` using one-hot encoding.
- Handle the skew and outliers in `Sales`, for example with a log transform.
- Try other models such as Random Forest or Gradient Boosting.

## Author

Jerin
