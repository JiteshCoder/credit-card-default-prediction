# Credit Card Default Prediction & Risk Analytics

An end-to-end credit risk analytics and machine learning project focused on predicting the probability of credit card default using statistical modelling and classification algorithms.

## Project Overview

Credit card default is an important risk-management challenge for financial institutions. Identifying customers who may fail to make their upcoming payments can help support risk monitoring, customer prioritisation, and more informed credit-risk decisions.

This project develops and evaluates classification models to estimate the probability that a customer will default on their credit card payment in the following month.

**Primary objective:** Predict next-month credit card default.

**Target variable:** `default payment next month`

- `1` — Default
- `0` — No default

## Dataset

The project uses the **Default of Credit Card Clients** dataset from the UCI Machine Learning Repository.

- Source: https://archive.ics.uci.edu/dataset/350/default+of+credit+card+clients
- Observations: 30,000 customers
- Original columns: 25, including the customer ID and target
- Predictors: Customer demographics, credit limit, repayment status, bill amounts, and previous payment amounts.
- Dataset context: Historical credit card data from Taiwan.

The dataset is used for academic and portfolio analysis. Findings should not be assumed to generalise directly to Indian banking customers or any specific financial institution.

## Project Workflow

1. **Data Understanding** — Dataset structure, variable definitions, data types, missing values, duplicates, and target distribution.
2. **Exploratory Data Analysis** — Univariate and bivariate analysis, distributions, outliers, default rates, and relationships between predictors.
3. **Data Preprocessing** — Data cleaning, feature engineering, stratified train-test splitting, and preprocessing pipelines.
4. **Statistical Analysis** — Hypothesis testing, association analysis, correlation, confidence intervals, and multicollinearity diagnostics.
5. **Logistic Regression** — Development of an interpretable statistical classification baseline.
6. **Model Comparison** — Comparison of Logistic Regression, Decision Tree, Random Forest, and Gradient Boosting.
7. **Model Optimisation** — Threshold analysis and evaluation of classification trade-offs.
8. **Model Tuning** — Cross-validation and hyperparameter optimisation.
9. **Model Interpretation** — Feature importance, model calibration, customer risk segmentation, and model saving.

## Algorithms

- Logistic Regression
- Decision Tree
- Random Forest
- Gradient Boosting

## Evaluation Metrics

The models are evaluated using multiple metrics rather than accuracy alone:

- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC
- Precision-Recall AUC
- Log Loss
- Brier Score

Recall and precision are particularly relevant in credit-risk classification because false negatives and false positives can have different business implications.

## Repository Structure

```text
Credit_Default_Prediction/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── notebooks/
│   ├── 01_data_understanding.ipynb
│   ├── 02_exploratory_data_analysis.ipynb
│   ├── 03_data_preprocessing.ipynb
│   ├── 04_statistical_analysis.ipynb
│   ├── 05_logistic_regression.ipynb
│   ├── 06_model_comparison.ipynb
│   ├── 07_model_optimisation.ipynb
│   ├── 08_model_tuning.ipynb
│   └── 09_model_interpretation.ipynb
│
├── src/
│   ├── preprocessing.py
│   ├── feature_engineering.py
│   └── model_training.py
│
├── models/
├── reports/
│   ├── figures/
│   └── model_evaluation/
│
├── README.md
├── requirements.txt
└── .gitignore
```

## Installation

Clone the repository:

```bash
git clone https://github.com/YOUR-USERNAME/credit-card-default-prediction.git
cd credit-card-default-prediction
```

Create and activate a virtual environment:

```bash
python -m venv .venv
```

Windows:

```bash
.venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Place the original dataset in:

```text
data/raw/
```

Then open the notebooks in numerical order and execute them.

## Reproducibility

- Random state: 42
- Stratified sampling is used for classification splits.
- Preprocessing transformations are fitted using training data within pipelines.
- Cross-validation is used during model selection and hyperparameter tuning.
- The test set is reserved for final model evaluation.

## Important Notes

- The dataset is historical and originates from Taiwan.
- Risk segments and decision thresholds explored in this project are illustrative, not official lending policies.
- Model predictions represent statistical estimates, not causal explanations or guaranteed future outcomes.
- This project is intended for educational, analytical, and portfolio purposes.

## Author

**Jitesh Yadav**

MSc Applied Statistics & Analytics | Data Science

GitHub: https://github.com/JiteshCoder/

LinkedIn: https://www.linkedin.com/in/jitesh08/