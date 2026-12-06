💳 Credit Card Fraud Detection

A Machine Learning project focused on identifying fraudulent credit card transactions using classification algorithms. The project explores transaction data, performs exploratory data analysis, trains machine learning models, and evaluates their performance on an imbalanced dataset.

📌 Project Overview

Credit card fraud detection is an important challenge in financial systems. Fraudulent transactions represent only a small fraction of all transactions, making accurate detection difficult.

This project aims to distinguish legitimate transactions from fraudulent ones using machine learning techniques.

🚀 Features

- Data loading and preprocessing
- Exploratory Data Analysis (EDA)
- Fraudulent vs. legitimate transaction analysis
- Machine learning model development
- Model training and testing
- Performance evaluation
- Data visualization

🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook

📂 Project Structure

credit-card-fraud-detector/
│
├── README.md
├── requirements.txt
├── .gitignore
├── notebooks/
│   └── credit_card_fraud_detector.ipynb
└── data/
    └── creditcard.csv

Note: The structure above is illustrative. Adjust it to match the actual repository files.

📊 Dataset

The project uses the Credit Card Fraud Detection dataset.

Dataset characteristics:

- 284,807 transactions
- 30 input features
- Target variable: "Class"
- "0" represents legitimate transactions
- "1" represents fraudulent transactions

The dataset contains anonymized transaction features and transaction amounts.

Dataset source: "Kaggle - Credit Card Fraud Detection" (https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud)

⚙️ Installation and Setup

1. Clone the Repository

git clone https://github.com/srighanabellamkonda/credit-card-fraud-detector.git

2. Navigate to the Project Directory

cd credit-card-fraud-detector

3. Create a Virtual Environment

python -m venv venv

Activate it on Windows:

venv\Scripts\activate

4. Install Dependencies

pip install -r requirements.txt

5. Run Jupyter Notebook

jupyter notebook

Open the project's notebook and execute the cells sequentially.

Make sure the dataset is downloaded and placed in the location expected by the notebook.

📈 Model Evaluation

The machine learning models can be evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix
- ROC-AUC Score
- PR-AUC Score
  
For fraud detection, precision and recall are particularly important because accuracy alone can be misleading when the dataset is highly imbalanced.

🔮 Future Improvements

- Experiment with additional machine learning algorithms.
- Improve handling of imbalanced datasets.
- Perform hyperparameter tuning.
- Develop a real-time fraud prediction system.
- Build an interactive web application for predictions.

Disclaimer: This project is intended for educational and research purposes and is not a production-ready financial fraud detection system.



