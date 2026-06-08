# Task 3 — Heart Disease Prediction

A binary classification project that predicts whether a person is at risk of heart disease from their health indicators, with full evaluation (accuracy, confusion matrix, ROC/AUC) and feature-importance analysis.

---

## Overview

Using the **Heart Disease UCI** dataset, this project builds and compares two interpretable classifiers — **Logistic Regression** and a **Decision Tree** — to predict heart-disease risk. It covers the complete supervised-learning pipeline: cleaning, exploratory data analysis (EDA), modeling, evaluation, and identifying which health factors matter most.

## Objectives

- Clean the dataset and handle missing values.
- Perform EDA to understand trends and feature relationships.
- Train a classification model (Logistic Regression / Decision Tree).
- Evaluate with accuracy, ROC curve, and confusion matrix.
- Highlight the features most influential to the prediction.

## Dataset

The standard 14-column **`heart.csv`** (≈303 rows) with a binary `target` column (`1` = disease, `0` = no disease).

| Feature | Meaning |
|---------|---------|
| `age` | Age in years |
| `sex` | 1 = male, 0 = female |
| `cp` | Chest pain type (0–3) |
| `trestbps` | Resting blood pressure |
| `chol` | Serum cholesterol (mg/dl) |
| `fbs` | Fasting blood sugar > 120 mg/dl (1/0) |
| `restecg` | Resting ECG result (0–2) |
| `thalach` | Maximum heart rate achieved |
| `exang` | Exercise-induced angina (1/0) |
| `oldpeak` | ST depression induced by exercise |
| `slope` | Slope of peak exercise ST segment |
| `ca` | Number of major vessels (0–3) |
| `thal` | Thalassemia (0–3) |
| `target` | 1 = heart disease, 0 = no disease |

> **Download:** search Kaggle for *"Heart Disease UCI"* and place `heart.csv` next to the script. Some versions use a different target column name (e.g. `num`) or column set — use the `--target` flag if needed.

## Features

| Step | What it does |
|------|--------------|
| **Clean** | Replaces `?` with `NaN`, coerces to numeric, fills missing values with column medians, drops duplicates |
| **EDA** | Summary statistics, class balance, correlation heatmap, and feature-vs-target box plots |
| **Models** | Logistic Regression and Decision Tree, with feature scaling |
| **Evaluation** | Accuracy, confusion matrix, classification report, ROC curve, and AUC |
| **Interpretation** | Feature importance from both the logistic coefficients and the tree |

## Requirements

```bash
pip install pandas numpy scikit-learn matplotlib seaborn
```

## Usage

```bash
# Expects heart.csv in the current directory
python task3_heart_disease_prediction.py

# Custom file path and/or target column
python task3_heart_disease_prediction.py --csv data/heart.csv --target target
```

### Arguments

| Flag | Default | Description |
|------|---------|-------------|
| `--csv` | `heart.csv` | Path to the dataset CSV |
| `--target` | `target` | Name of the label column |

## Output

| File | Description |
|------|-------------|
| `heart_correlation.png` | Correlation heatmap of all features |
| `heart_target_distribution.png` | Class balance of the target |
| `heart_<feature>_by_target.png` | Box plots of key features (age, thalach, chol, oldpeak) by target |
| `heart_cm_logistic_regression.png` | Confusion matrix — Logistic Regression |
| `heart_cm_decision_tree.png` | Confusion matrix — Decision Tree |
| `heart_roc_curves.png` | ROC curves with AUC for both models |
| `heart_feature_importance.png` | Side-by-side feature importance from both models |

Console output reports accuracy, ROC-AUC, the confusion matrix, and a full classification report for each model, followed by ranked feature importances.

## Interpreting the Results

- **Accuracy** — overall fraction of correct predictions.
- **Confusion matrix** — laid out as `[[TN, FP], [FN, TP]]`; in a medical context, **false negatives** (missed disease cases) are especially costly.
- **ROC curve / AUC** — measures how well the model separates the two classes across thresholds; AUC closer to 1.0 is better, 0.5 is random.
- **Feature importance** — typically `cp` (chest pain type), `thalach` (max heart rate), `oldpeak`, and `ca` rank among the strongest predictors.

> **Disclaimer:** This is an educational model and must **not** be used for actual medical diagnosis or decision-making.

## Skills Demonstrated

- Binary classification
- Medical data understanding and interpretation
- Model evaluation with ROC-AUC and confusion matrix
- Feature-importance analysis
