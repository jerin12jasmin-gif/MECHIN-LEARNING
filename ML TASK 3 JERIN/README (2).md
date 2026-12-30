# Electric Vehicle Price Prediction Using Ridge Regression

## Project Overview

This project uses **Ridge Regression**, a machine learning algorithm, to
predict the price of electric vehicles (EVs) in India based on selected
vehicle specifications.

The model uses the following input features:

-   **Range** -- Driving range of the electric vehicle
-   **Power** -- Power specification of the vehicle
-   **Battery** -- Battery capacity

The target column is **Price**.

## Dataset

**File:** `ev_car_India_dataset (1).csv`

The dataset contains 26 records and 6 columns:

  Column    Description
  --------- ---------------------------------
  Brand     Electric vehicle brand
  Model     Electric vehicle model
  Price     Vehicle price (target variable)
  Range     Vehicle driving range
  Power     Vehicle power
  Battery   Battery capacity

## Technologies and Libraries

-   Python
-   Jupyter Notebook / Google Colab
-   Pandas
-   NumPy
-   Scikit-learn

## Machine Learning Workflow

1.  Import the required Python libraries.
2.  Load the electric vehicle dataset.
3.  Select `Range`, `Power`, and `Battery` as input features (`X`).
4.  Select `Price` as the target (`y`).
5.  Handle missing values using the median.
6.  Split the data into training and testing sets (80% training and 20%
    testing).
7.  Standardize the input features using `StandardScaler`.
8.  Create and train a Ridge Regression model.
9.  Predict EV prices for the training and testing data.
10. Evaluate the model using MAE, RMSE, and R² score.
11. Compare actual and predicted prices.
12. Test different alpha values to observe their effect on MAE.

## Model Evaluation

The notebook evaluates the model using these metrics:

-   **MAE (Mean Absolute Error):** Measures the average absolute
    difference between actual and predicted prices.
-   **RMSE (Root Mean Squared Error):** Measures prediction error while
    giving more weight to larger errors.
-   **R² Score:** Indicates how well the model explains the variation in
    the target values.

The notebook calculates these metrics for both the training and testing
data.

## How to Run

### Using Google Colab

1.  Open `ML_TASK_3.ipynb` in Google Colab.
2.  Upload `ev_car_India_dataset (1).csv` to the Colab session.
3.  Make sure the CSV file name matches the name used in the notebook.
4.  Run the notebook cells from top to bottom.

### Using Jupyter Notebook

1.  Keep the notebook and CSV dataset in the same folder.

2.  Open the notebook in Jupyter Notebook.

3.  If needed, change the dataset path in the notebook to:

    ``` python
    df = pd.read_csv("ev_car_India_dataset (1).csv")
    ```

4.  Run all cells.

## Project Files

``` text
project-folder/
│
├── ML_TASK_3.ipynb
├── ev_car_India_dataset (1).csv
└── README.md
```

## Conclusion

This project demonstrates how Ridge Regression can be applied to
estimate electric vehicle prices using vehicle specifications such as
range, power, and battery capacity. It also demonstrates data
preprocessing, feature scaling, model training, prediction, and
evaluation.

**Note:** The model is trained on the dataset provided with this
project. Its predictions should not be treated as verified market
prices.
