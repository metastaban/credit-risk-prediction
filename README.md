
# Credit Risk Prediction

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-EC6B23?style=flat-square)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-16A34A?style=flat-square)

An end-to-end machine learning project focused on predicting loan default risk using borrower information, financial characteristics, and credit history.

The project covers the complete machine learning workflow, from exploratory data analysis to model selection, hyperparameter tuning, threshold optimization, and final evaluation.

## Final Model Performance

The optimized XGBoost classifier was selected as the final model based on cross-validation Average Precision.

| Metric | Result |
| :--- | ---: |
| Selected Model | XGBoost (Optimized) |
| Classification Threshold | 0.6058 |
| Accuracy | 94.01% |
| Precision | 97.25% |
| Recall | 74.75% |
| F1-Score | 0.8453 |
| ROC-AUC | 0.9530 |
| Average Precision | 0.9133 |

All final performance metrics were obtained from an unseen test set.

## Business Problem

Credit risk assessment is an important component of financial decision-making. Identifying borrowers who are likely to default can help financial institutions manage potential losses.

This project addresses a binary classification problem:

- **Class 0:** Non-default
- **Class 1:** Default

## Dataset

The dataset is publicly available on Kaggle.

- **Source:** [Credit Risk Dataset](https://www.kaggle.com/datasets/laotse/credit-risk-dataset)
- **Original observations:** 32,581
- **Input features:** 11
- **Target variable:** `loan_status`
- **Problem type:** Binary Classification

The dataset includes information about borrower demographics, income, employment, loan characteristics, and credit history.

## Machine Learning Workflow

```mermaid
flowchart TD
    A[Data Collection] --> B[Exploratory Data Analysis]
    B --> C[Data Cleaning]
    C --> D[Train-Test Split]
    D --> E[Preprocessing Pipeline]
    E --> F[Baseline Model Training]
    F --> G[Cross-Validation]
    G --> H[Class Imbalance Analysis]
    H --> I[Hyperparameter Tuning]
    I --> J[Final Model Selection]
    J --> K[Threshold Optimization]
    K --> L[Test Set Evaluation]
    L --> M[Model Serialization]
```

## Models Evaluated

| Algorithm | Approach |
| :--- | :--- |
| Logistic Regression | Linear Classification |
| K-Nearest Neighbors | Instance-Based Learning |
| Decision Tree | Tree-Based Learning |
| Random Forest | Bagging |
| XGBoost | Gradient Boosting |

## Methodology

### Data Preprocessing

- Duplicate and anomalous observation removal
- Missing value imputation
- Standardization of numerical features
- One-hot encoding of categorical features
- Scikit-learn preprocessing pipelines
- Stratified train-test split

### Model Evaluation

- Stratified 5-Fold Cross-Validation
- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC
- Average Precision
- Confusion Matrix
- ROC and Precision-Recall Curves

### Class Imbalance

The following techniques were investigated:

- Class Weighting
- Random Undersampling
- Random Oversampling
- SMOTENC

Resampling was performed within cross-validation pipelines to prevent data leakage between training and validation folds.

### Model Optimization

- Selection of the two best-performing baseline models
- Hyperparameter tuning using RandomizedSearchCV
- Average Precision-based model selection
- Classification threshold optimization using out-of-fold predictions
- Final evaluation on an unseen test set

## Key Findings

- Optimized XGBoost was selected as the final classifier.
- The model achieved a ROC-AUC of 0.9530 and an Average Precision of 0.9133.
- A classification threshold of 0.6058 was selected by maximizing the out-of-fold F1-score.
- The final model achieved 97.25% precision and identified 74.75% of actual default cases in the test set.
- The results demonstrate the importance of evaluating classification models beyond accuracy, particularly when dealing with imbalanced datasets.

## Technologies

| Category | Tools |
| :--- | :--- |
| Programming | Python |
| Data Manipulation | NumPy, Pandas |
| Visualization | Matplotlib, Seaborn |
| Machine Learning | Scikit-learn, XGBoost |
| Imbalanced Learning | Imbalanced-learn |
| Model Serialization | Joblib |
| Development Environment | JupyterLab |
| Version Control | Git, GitHub |

## Project Structure

```text
credit-risk-prediction/
├── data/
│   └── credit_risk_dataset.csv
├── models/
│   └── credit_risk_model.joblib
├── credit_risk_prediction.ipynb
├── requirements.txt
├── .gitignore
└── README.md
```

The dataset and serialized model are excluded from version control. The dataset can be downloaded from Kaggle, and the model can be generated by running the notebook.

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/metastaban/credit-risk-prediction.git
cd credit-risk-prediction
```

### 2. Create a Virtual Environment

```bash
python -m venv .venv
```

Activate the environment on Windows (Git Bash):

```bash
source .venv/Scripts/activate
```

On Linux or macOS:

```bash
source .venv/bin/activate
```

### 3. Install Dependencies

```bash
python -m pip install -r requirements.txt
```

### 4. Download the Dataset

Download the dataset from [Kaggle](https://www.kaggle.com/datasets/laotse/credit-risk-dataset) and place the CSV file inside the `data/` directory.

### 5. Run the Notebook

```bash
python -m jupyterlab
```

Open `credit_risk_prediction.ipynb` and execute the cells sequentially.

## Limitations

- The dataset may not represent real-world lending populations.
- Hyperparameter optimization was limited by computational constraints.
- Probability calibration and model fairness were not evaluated.
- The availability of loan grade and interest rate at prediction time must be verified before deployment.
- Threshold optimization was based on F1-score rather than actual financial costs.
- External validation was not performed.

This project is intended for educational and portfolio purposes and is not designed for real-world lending decisions.

## Author

**Mehmet Emin Taştaban**

Data Analyst | Business Intelligence Specialist

[![GitHub](https://img.shields.io/badge/GitHub-metastaban-181717?style=flat-square&logo=github)](https://github.com/metastaban)
[![Portfolio](https://img.shields.io/badge/Portfolio-tastaban.net-F97316?style=flat-square&logo=googlechrome&logoColor=white)](https://tastaban.net)
