# Credit Risk Prediction

An end-to-end machine learning project focused on predicting loan default risk using borrower characteristics, loan information, and historical credit behavior.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)
![Status](https://img.shields.io/badge/Status-In%20Progress-orange?style=flat-square)

## Project Overview

The objective of this project is to develop, evaluate, and compare machine learning models that estimate the likelihood of loan default.

The project explores the complete machine learning workflow, with a particular focus on classification algorithms, class imbalance, model optimization, and explainability.

## Dataset

The project uses the [Credit Risk Dataset](https://www.kaggle.com/datasets/laotse/credit-risk-dataset) available on Kaggle.

- **Observations:** 32,581
- **Features:** 11
- **Target variable:** `loan_status`
- **Problem type:** Binary Classification

Target classes:

- `0` — Non-default
- `1` — Default

The dataset is not included in this repository. Download it from Kaggle and place the CSV file in the `data/` directory.

## Project Roadmap

- [x] Business Problem Definition
- [x] Exploratory Data Analysis
- [x] Data Cleaning
- [x] Train-Test Split
- [x] Data Preprocessing and Pipelines
- [x] Logistic Regression
- [x] Cross-Validation and Evaluation Metrics
- [x] K-Nearest Neighbors
- [x] Decision Tree
- [x] Random Forest
- [x] XGBoost
- [x] Class Imbalance and Resampling
- [ ] Hyperparameter Optimization
- [ ] Model Comparison and Selection
- [ ] Classification Threshold Optimization
- [ ] Model Explainability with SHAP
- [ ] Final Model Evaluation
- [ ] Conclusion and Business Insights

## Evaluation Strategy

Models are evaluated using stratified 5-fold cross-validation on the training dataset.

The following evaluation metrics are considered:

- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC
- Average Precision

Average Precision is used as the primary model selection metric due to class imbalance.

The held-out test set is reserved for final model evaluation.

## Technologies

| Category | Tools |
|---|---|
| Programming | Python |
| Data Manipulation | NumPy, Pandas |
| Data Visualization | Matplotlib, Seaborn |
| Machine Learning | Scikit-learn, XGBoost |
| Imbalanced Learning | Imbalanced-learn |
| Model Explainability | SHAP |
| Development Environment | JupyterLab |

## Installation

Clone the repository:

```bash
git clone https://github.com/metastaban/credit-risk-prediction.git
cd credit-risk-prediction
```

Create a virtual environment:

```bash
python -m venv .venv
```

Activate the virtual environment on Windows using Git Bash:

```bash
source .venv/Scripts/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Download the dataset from Kaggle and place it at:

```text
data/credit_risk_dataset.csv
```

Launch JupyterLab:

```bash
python -m jupyterlab
```

Open `credit_risk_prediction.ipynb` and run the notebook.

## Disclaimer

This project is developed for educational and portfolio purposes. It is not intended for production credit scoring or real-world lending decisions.

## Author

**Mehmet Emin Taştaban**

Data Analyst | Business Intelligence Specialist

[GitHub](https://github.com/metastaban) · [Website](https://tastaban.net)