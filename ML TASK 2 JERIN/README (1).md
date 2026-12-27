# Telco Customer Churn Prediction

## Project Overview

This project uses **Machine Learning (Logistic Regression)** to predict
whether a telecommunications customer is likely to leave the service
(churn) based on selected customer and service details.

## Objectives

-   Load and explore the Telco Customer Churn dataset.
-   Prepare numerical and categorical features for machine learning.
-   Train a Logistic Regression classification model.
-   Predict customer churn on unseen test data.
-   Evaluate the model using accuracy and a confusion matrix.

## Dataset

**File:** `WA_Fn-UseC_-Telco-Customer-Churn.csv`

The dataset contains 7,043 customer records and 21 columns. This project
uses the following input features: - `tenure` - `MonthlyCharges` -
`TotalCharges` - `Contract` - `InternetService` - `PaymentMethod`

**Target column:** `Churn` (`Yes` = 1, `No` = 0)

The dataset also contains a customer ID and other customer/service
attributes that are not used as model inputs in this notebook.

## Technologies and Libraries

-   Python
-   Pandas -- loading and handling tabular data
-   Scikit-learn -- splitting data, scaling features, training the
    model, and evaluating predictions
-   Google Colab or Jupyter Notebook

## Project Workflow

1.  **Import libraries** -- import Pandas and the required Scikit-learn
    tools.
2.  **Load the dataset** -- read the CSV file into a Pandas DataFrame.
3.  **Select input features** -- choose the six input columns listed
    above.
4.  **Select the target** -- convert the `Churn` labels into numeric
    values.
5.  **Clean the data** -- convert `TotalCharges` to numeric values and
    handle missing values.
6.  **Encode categorical features** -- use one-hot encoding with
    `pd.get_dummies()`.
7.  **Split the dataset** -- create training and testing sets using an
    80:20 split.
8.  **Standardize features** -- fit `StandardScaler` on the training
    data and apply it to both sets.
9.  **Create and train the model** -- train `LogisticRegression` using
    the training data.
10. **Predict churn** -- generate predictions for the test data.
11. **Evaluate the model** -- calculate accuracy and display the
    confusion matrix.

## Setup and How to Run

### 1. Install the required libraries

``` bash
pip install pandas scikit-learn
```

### 2. Keep the files together

Place these files in the same folder: - `ML_TASK_2.ipynb` -
`WA_Fn-UseC_-Telco-Customer-Churn.csv`

### 3. Load the CSV file

If you are running the notebook from the same folder as the CSV, use:

``` python
df = pd.read_csv("WA_Fn-UseC_-Telco-Customer-Churn.csv")
```

For Google Colab, upload the CSV file first, then use the path shown in
the Colab Files panel, commonly:

``` python
df = pd.read_csv("/content/WA_Fn-UseC_-Telco-Customer-Churn.csv")
```

### 4. Run the notebook

Open `ML_TASK_2.ipynb` in Google Colab or Jupyter Notebook and run the
cells from top to bottom.

## Output

The notebook displays: - The first few rows of the dataset - The first
10 predicted churn labels - Model accuracy on the test set - The
confusion matrix

The accuracy is calculated when the notebook is executed; it may vary if
the data preparation, split, or model settings are changed.

## Important Notes

-   Make sure the CSV filename and file path in the notebook match the
    uploaded file exactly.
-   `TotalCharges` is converted to numeric values because some entries
    may be blank.
-   Missing numeric feature values are filled using the median.
-   Categorical columns are converted into numeric indicator columns
    before model training.
-   The scaler must be fitted on the training data only to avoid data
    leakage.

## Author

**S. Jerin**

## License and Dataset

Use the dataset in accordance with the terms and attribution
requirements of its original source.
