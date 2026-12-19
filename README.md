# Customer Churn Prediction Using Machine Learning

## Project Overview
This project analyses customer data to identify patterns associated with customer churn and builds machine learning models to predict whether customers are likely to leave a telecommunications company.

## Objectives
- Analyse customer churn patterns.
- Identify factors associated with customer churn.
- Prepare and clean customer data.
- Build and evaluate machine learning models.
- Compare model performance.

## Tools and Technologies
- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- GitHub

## Dataset
The project uses a telecommunications customer dataset containing 7,043 records and 21 columns.

The target variable is `Churn`, which indicates whether a customer has left the company.

## Data Analysis
The analysis explored:
- Customer churn distribution.
- Churn by contract type.
- Churn by internet service.
- Churn by payment method.
- Customer tenure.
- Monthly charges.
- Relationships between numerical variables.

## Machine Learning Models
Two classification algorithms were developed:

1. Logistic Regression
2. Random Forest Classifier

### Model Performance

| Model | Accuracy |
|---|---:|
| Logistic Regression | 80.70% |
| Random Forest | 78.85% |

Logistic Regression achieved the higher accuracy on the test dataset.

## Key Findings
- Month-to-month customers showed higher churn.
- Customers with shorter tenures were more likely to leave.
- Fiber optic customers showed relatively high churn.
- Electronic check users showed higher churn.
- Customers who churned generally had higher monthly charges.

## Business Recommendations
- Improve retention strategies for month-to-month customers.
- Engage new customers early.
- Investigate customer concerns about monthly charges.
- Review service experiences and payment-related issues.

## Project Files
- `Customer_Churn_Prediction.ipynb` – Python analysis and machine learning.
- `customer_churn.csv` – Original dataset.
- `cleaned_customer_churn.csv` – Cleaned dataset.
- `Customer_Churn_Prediction_Project_Report.docx` – Project report.

## Conclusion
This project demonstrates the application of data analysis and machine learning to a practical business problem. The models provide a starting point for identifying customers who may be at risk of leaving.

The predictions should be treated as decision-support information rather than guaranteed outcomes.
