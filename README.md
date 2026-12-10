# FraudShield
AI-Assisted Financial Fraud Detection and Early Scam Prevention System using Machine Learning, Explainable AI and Accessible Warnings.

readme_content = f"""
# FraudShield

## Explainable AI and Accessible Fraud Warning System

FraudShield is a research prototype developed for
MBIS5015 at the Australian Institute of Higher Education.

The application explores how machine learning,
explainable AI and accessible warning interfaces
can support financial fraud risk communication.

## Research Objectives

- Detect potentially fraudulent transactions.
- Explain fraud predictions using SHAP.
- Provide plain-language fraud warnings.
- Improve accessibility through visual and speech controls.
- Compare three fraud warning interfaces.

## System Comparison

| System | Description |
| --- | --- |
| System A | Generic fraud warning |
| System B | Technical SHAP explanation |
| System C | Accessible FraudShield warning |

All three systems use the same trained classifier
and classification threshold.

## Machine Learning Model

- Selected model: {model_config.get("model_name", "Unavailable")}
- Classification threshold: {model_config.get("classification_threshold", "Unavailable")}
- SHAP explainer: {shap_config.get("explainer_type", "Unavailable")}

## Application Features

- Research dashboard
- Transaction analysis
- Machine learning performance
- Demographic and fairness analysis
- Explainable AI
- Fraud warning simulator
- System comparison
- Research findings
- Plain-language warnings
- Large warning text
- High contrast warnings
- Text-to-speech
- Verification guidance

## Technology Stack

- Python
- Streamlit
- Pandas
- NumPy
- Scikit-learn
- XGBoost
- SHAP
- Plotly
- Joblib

## Dataset

Sparkov Credit Card Transactions Fraud Detection Dataset:

https://www.kaggle.com/datasets/kartik2112/fraud-detection

The dataset contains simulated credit card transactions.
Raw transaction records are not included in this application.

## Run Locally

Install the required dependencies:

```bash
pip install -r requirements.txt
