# CM2604 Machine Learning Coursework – Telco Customer Churn

Binary classification to predict whether a telecom customer will churn, using the
[Telco Customer Churn dataset](https://www.kaggle.com/datasets/blastchar/telco-customer-churn).

## Files

| File | What it does |
|---|---|
| `Task1_EDA.ipynb` | Exploratory data analysis and visualisations |
| `Task2_Model_Training.ipynb` | Preprocessing, KNN / Logistic Regression / Random Forest, baseline vs tuned, evaluation, saves the final model |
| `Task3_Ethics_and_Deployment.ipynb` | Fairness checks, sensitive feature test, threshold choice, new-customer prediction, data drift check |
| `figures/` | All saved plots |
| `models/churn_model.pkl` | Final tuned Random Forest, scaler and data split |

## How to run

    pip install -r requirements.txt

Run the notebooks in order: Task 1 → Task 2 → Task 3 (Task 3 loads the model saved by Task 2).