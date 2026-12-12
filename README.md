# Fraud Detection in Financial Transactions

A set of notebooks and supporting artifacts exploring financial transaction classification, preprocessing, model experiments, and deployment-related workflows.

## Objective and Dataset

The main fraud-detection notebook uses the synthetic financial transaction data from Kaggle's [Financial Fraud Detection dataset](https://www.kaggle.com/datasets/sriharshaeedala/financial-fraud-detection-dataset). Its saved notebook output shows 6,362,620 rows and 11 columns. The CSV is downloaded in the notebook and is not included at the repository root.

## Technologies

The primary fraud notebook uses Python, Pandas, NumPy, scikit-learn, and imbalanced-learn. Other notebooks in the repository explore additional machine-learning, NLP, and MLflow workflows.

## Method and Workflow

The fraud notebook prepares transaction features and the `isFraud` target, trains classification models, and generates accuracy and classification-report output. The repository also contains preprocessing and separate advanced-model/deployment notebooks.

## Results and Evaluation

Evaluation outputs are present in the notebooks, but no single headline score is reported here: results should be interpreted alongside the notebook's class balancing and data-splitting steps. Accuracy alone is not sufficient for an imbalanced fraud-detection task; inspect precision, recall, and F1 for the fraud class.

## Run

The main analysis is `Week 1&2 - Data & ML/Models notebook/Fraud_Detection.ipynb`. Open it in Google Colab or Jupyter, provide Kaggle API credentials as needed, and run its cells in order. It downloads the dataset from Kaggle. Install the libraries imported by the notebook, including Pandas, NumPy, scikit-learn, and imbalanced-learn.

The repository also contains a separate deployment app and tracked experiment artifacts; these are not a packaged, one-command deployment.