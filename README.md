
# FinGuard AI

### Financial Fraud Detection & Explainable AI

Developed by Mansi Shimpi
MSc Data Science | University of Bristol

## Project Overview

FinGuard AI is a machine learning project designed
to identify fraudulent credit card transactions
while managing class imbalance and false alarms.

The project demonstrates an end-to-end data science
workflow, including data preprocessing, model training,
decision threshold optimisation, performance evaluation
and explainable AI.

## Key Results

| Metric | Test Result |
|---|---:|
| Original dataset | 284,807 transactions |
| Test dataset | 55,133 transactions |
| Accuracy | 99.94% |
| Precision | 86.75% |
| Recall | 76.60% |
| F1-score | 81.36% |
| Fraud cases detected | 72 |
| False positive alerts | 11 |
| Missed fraud cases | 22 |

## Technology Stack

- Python
- Pandas and NumPy
- Scikit-learn
- Logistic Regression
- Random Forest
- SHAP (Explainable AI)
- Matplotlib and Seaborn
- Joblib
- Google Colab
- GitHub

## System Architecture

```mermaid
flowchart TD
    A[Financial Dataset] --> B[Data Quality and Cleaning]
    B --> C[Exploratory Data Analysis]
    C --> D[Train Validation Test Split]
    D --> E[Logistic Regression]
    D --> F[Random Forest]
    E --> G[Model Comparison]
    F --> G
    G --> H[Threshold Optimisation]
    H --> I[Final Test Evaluation]
    I --> J[SHAP Explainability]
    J --> K[Model and Reports]
```

## Machine Learning Implementation

- Data cleaning and duplicate removal
- Exploratory data analysis
- Stratified dataset splitting
- Class imbalance handling using class weights
- Logistic Regression baseline
- Random Forest classifier
- Validation-based model selection
- Decision threshold optimisation
- Independent test evaluation
- SHAP feature importance and model interpretation

## Dataset

ULB Credit Card Fraud Detection Dataset.

Source: https://www.openml.org/d/1597

The dataset contains 284,807 anonymised credit card
transactions, including 492 fraudulent transactions.

## How to Run

1. Download FinGuard_Fraud_Detection.ipynb.
2. Open it in Google Colab.
3. Connect to a CPU runtime.
4. Execute the notebook cells sequentially.
5. Review model performance and SHAP visualisations.

## Business Relevance

This project demonstrates techniques relevant to:

- Banking fraud prevention
- Financial risk analytics
- Payment transaction monitoring
- Machine learning model governance
- Explainable AI

## Limitations

This is a portfolio-scale batch classification system,
not a production or real-time banking platform.

The dataset is historical and anonymised.
The model may not generalise to current fraud patterns.

## Future Enhancements

- Real-time transaction streaming
- Model deployment using FastAPI
- Apache Kafka integration
- Model drift monitoring
- Cloud deployment and MLOps

## Author

Mansi Shimpi

MSc Data Science, University of Bristol

[LinkedIn](https://www.linkedin.com/in/mansi-shimpi87)

[GitHub](https://github.com/Manasi-lang)
