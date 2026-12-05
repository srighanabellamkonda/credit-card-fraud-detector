# Credit-Card-Fraud-Detection

## Overview

This project detects whether a credit card transaction is potentially fraudulent using machine learning techniques. The workflow includes data preprocessing, handling severe class imbalance, model training, evaluation, hyperparameter tuning, and model persistence for deployment.

## Features

* Data cleaning and preprocessing
* Handling numerical and categorical transaction features
* Feature scaling and transformation
* Handling class imbalance using SMOTE
* Training and evaluation of multiple machine learning models
* Hyperparameter tuning for improved performance
* Fraud transaction prediction on new data
* Model serialization using Joblib

## Technologies Used

* Python
* Pandas
* NumPy
* Scikit-learn
* Imbalanced-learn (SMOTE)
* XGBoost
* Joblib
* Matplotlib
* Seaborn

## Dataset

The dataset contains credit card transaction information such as:

* Transaction Amount
* Transaction Time
* Transaction Features
* Transaction Frequency
* Encoded transaction attributes
* Principal Component Analysis (PCA) features

Target Variable:

* **Class**

  * `0 = Legitimate Transaction`
  * `1 = Fraudulent Transaction`

The dataset typically contains a highly imbalanced target variable, with fraudulent transactions representing only a small percentage of all transactions.

## Project Workflow

### 1. Data Preprocessing

* Loaded and explored the transaction dataset
* Checked for missing values and duplicate records
* Removed unnecessary or duplicate data where required
* Separated input features and target variable
* Scaled numerical features using StandardScaler
* Prepared the data for machine learning models

### 2. Class Imbalance Handling

Credit card fraud datasets are highly imbalanced because legitimate transactions greatly outnumber fraudulent transactions.

SMOTE (Synthetic Minority Over-sampling Technique) was applied to generate synthetic samples of fraudulent transactions and improve the model's ability to identify the minority class.

SMOTE was applied only to the training data to prevent data leakage.

### 3. Model Training

The following machine learning models were trained and evaluated:

* Logistic Regression
* Random Forest Classifier
* Gradient Boosting Classifier
* XGBoost Classifier

The models were compared using fraud-focused evaluation metrics rather than relying only on accuracy.

### 4. Hyperparameter Tuning

Hyperparameter tuning was performed to improve model performance.

Parameters such as:

* Number of estimators
* Maximum tree depth
* Learning rate
* Minimum samples split
* Minimum samples leaf

were tuned using techniques such as GridSearchCV or RandomizedSearchCV.

### 5. Best Model

The best-performing model was selected based on metrics such as:

* Precision
* Recall
* F1 Score
* ROC-AUC
* Confusion Matrix

For fraud detection, **Recall is particularly important** because failing to identify a fraudulent transaction can result in financial loss.

### 6. Model Persistence

The trained model was serialized using Joblib for later use in deployment and inference.

```python
from joblib import dump

dump(best_model, "credit_card_fraud_detection.pkl")
```

## Prediction Pipeline

The saved model can be loaded and used to predict whether a new transaction is fraudulent.

The prediction workflow automatically:

1. Loads the trained model
2. Applies the required preprocessing
3. Processes the transaction features
4. Predicts the transaction class
5. Returns the fraud prediction

Example:

```python
from joblib import load

model = load("credit_card_fraud_detection.pkl")

prediction = model.predict(new_transaction)

if prediction[0] == 1:
    print("Fraudulent Transaction")
else:
    print("Legitimate Transaction")
```

## Results

The models were evaluated using:

* Accuracy
* Precision
* Recall
* F1 Score
* ROC-AUC Score
* Confusion Matrix

Special attention was given to **Precision, Recall, and F1 Score** because the dataset contains a significant class imbalance.

A confusion matrix was also used to analyze:

* True Positives — Fraud correctly detected
* True Negatives — Legitimate transactions correctly identified
* False Positives — Legitimate transactions incorrectly flagged as fraud
* False Negatives — Fraudulent transactions incorrectly classified as legitimate

## How to Run

### 1. Clone the Repository

```bash
git clone https://github.com/srighanabellamkonda/credit-card-fraud-detection.git
cd credit-card-fraud-detection
```

### 2. Open the Notebook in Google Colab

Upload or open:

```text
Credit_Card_Fraud_Detection.ipynb
```

### 3. Install Required Libraries

```python
!pip install pandas numpy scikit-learn imbalanced-learn xgboost joblib matplotlib seaborn
```

### 4. Upload the Dataset

Upload the credit card transaction dataset to Google Colab and update the dataset path if necessary.

### 5. Run All Cells

Execute all notebook cells sequentially to:

* Load and explore the dataset
* Perform data preprocessing
* Scale the features
* Handle class imbalance using SMOTE
* Train multiple machine learning models
* Tune model hyperparameters
* Evaluate model performance
* Select the best-performing model
* Generate fraud predictions

### 6. Save the Trained Model

```python
from joblib import dump

dump(best_model, "credit_card_fraud_detection.pkl")
```

### 7. Load the Model for Inference

```python
from joblib import load

model = load("credit_card_fraud_detection.pkl")
```

## Output

The trained model predicts whether a credit card transaction is fraudulent:

* **0 → Legitimate Transaction**
* **1 → Fraudulent Transaction**

The model can be used to assist financial institutions and payment systems in identifying suspicious transactions and reducing potential financial losses.

### THE END
