# 🩺 Diabetes Prediction | Machine Learning Classification

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.12%2B-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/Machine%20Learning-Classification-orange?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Scikit--Learn-ML-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white"/>
  <img src="https://img.shields.io/badge/Healthcare-AI-red?style=for-the-badge"/>
</p>

---

## 📌 About The Project

**Diabetes Prediction** is an end-to-end Machine Learning classification project designed to predict diabetes status using demographic information and health-related features.

The project implements a complete ML workflow, including Exploratory Data Analysis (EDA), data preprocessing, class imbalance handling, model training, cross-validation, hyperparameter tuning, and final model evaluation.

Five classification algorithms are compared, and the one with the best cross-validation F1 is tuned.

The final selected model is a tuned **Decision Tree Classifier**.

> ⚠️ This project is developed for educational and research purposes only. It is not intended for clinical diagnosis or medical decision-making.

---

## 🎯 Project Objectives

- Analyze and understand diabetes-related healthcare data.
- Perform data cleaning and exploratory data analysis.
- Identify patterns and relationships between medical features.
- Test SMOTENC for handling class imbalance.
- Build and compare multiple classification models.
- Apply Stratified K-Fold Cross-Validation.
- Optimize model hyperparameters using GridSearchCV.
- Evaluate model performance using classification metrics.
- Analyze feature importance using Permutation Importance.

---

## 📂 Dataset Overview

| Property | Description |
|---|---|
| Dataset | [Diabetes Prediction Dataset (Kaggle)](https://www.kaggle.com/datasets/iammustafatz/diabetes-prediction-dataset) |
| Original Records | 100,000 |
| Features | 8 |
| Target Variable | diabetes |
| Missing Values | 0 |
| Duplicate Records | 3,854 |
| Cleaned Records | 96,146 |

### Features Description

| Feature | Description |
|---|---|
| gender | Gender category |
| age | Age |
| hypertension | Hypertension status |
| heart_disease | Heart disease status |
| smoking_history | Smoking history |
| bmi | Body Mass Index |
| HbA1c_level | HbA1c measurement |
| blood_glucose_level | Blood glucose level |
| diabetes | Target variable (0 / 1) |

### Target Distribution

The dataset contains an imbalanced target variable:

- No Diabetes: approximately 91.2%
- Diabetes: approximately 8.8%

---

## 🛠️ Technologies & Tools

| Technology | Purpose |
|---|---|
| Python | Programming Language |
| Pandas | Data Manipulation |
| NumPy | Numerical Computing |
| Matplotlib | Data Visualization |
| Seaborn | Statistical Visualization |
| Scikit-learn | Machine Learning |
| Imbalanced-learn | SMOTENC |
| Jupyter Notebook | Experimentation |

---

## 🔬 Machine Learning Workflow

### 01. Data Understanding & Cleaning
- Dataset inspection
- Data type analysis
- Missing value detection
- Duplicate removal
- Statistical analysis

### 02. Exploratory Data Analysis (EDA)
- Target distribution
- Numerical feature distributions
- Categorical feature analysis
- Box plots
- Correlation heatmap
- Error analysis by group

### 03. Data Preprocessing
- Train-Test Split (80/20)
- Stratified Sampling
- StandardScaler
- OneHotEncoder
- ColumnTransformer

### 04. Imbalanced Data Handling
- Minority class analysis
- SMOTENC oversampling
- Imbalanced-learn Pipeline

### 05. Model Development

The following classifiers were implemented:

| Algorithm | Category |
|---|---|
| Logistic Regression | Linear Model |
| K-Nearest Neighbors (KNN) | Distance-Based |
| Gaussian Naive Bayes | Probabilistic |
| Decision Tree | Tree-Based |
| RBF SVM (Nystroem approximation) | Kernel-Based |

### 06. Model Validation
- Stratified 5-Fold Cross-Validation
- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC
- PR-AUC

### 07. Hyperparameter Optimization
- GridSearchCV
- Stratified Cross-Validation
- F1-Score Optimization
- Comparison With and Without SMOTENC
- Decision Tree Optimization

### 08. Model Interpretation
- Permutation Feature Importance
- Confusion Matrix
- Classification Performance Analysis

---

## 🏆 Results

### Cross-Validation (default settings, with SMOTENC)

| Model | F1 | Recall | ROC-AUC | PR-AUC |
|---|---:|---:|---:|---:|
| Decision Tree | 0.714 | 0.741 | 0.855 | 0.534 |
| RBF SVM | 0.613 | 0.900 | 0.971 | 0.851 |
| KNN | 0.603 | 0.824 | 0.928 | 0.623 |
| Logistic Regression | 0.586 | 0.867 | 0.961 | 0.818 |
| Naive Bayes | 0.288 | 0.987 | 0.904 | 0.407 |

### Tuned Decision Tree (test set)

| Evaluation Metric | Test Score |
|---|---:|
| Accuracy | 97.16% |
| Precision | 99.14% |
| Recall | 68.34% |
| F1-Score | 80.91% |
| ROC-AUC | 97.14% |
| PR-AUC | 85.17% |

### Confusion Matrix

| | Predicted Negative | Predicted Positive |
|---|---:|---:|
| Actual Negative | 17,524 | 10 |
| Actual Positive | 537 | 1,159 |

### Best Hyperparameters

```python
{
    "model__max_depth": 8,
    "model__min_samples_split": 10,
    "smote": "passthrough"  # no oversampling
}
```

---

## 📊 Feature Importance

| Feature | Importance |
|---|---:|
| HbA1c_level | 0.353 |
| blood_glucose_level | 0.270 |
| bmi | 0.003 |
| heart_disease | 0.002 |
| age | 0.001 |
| gender | 0.000 |
| hypertension | 0.000 |
| smoking_history | 0.000 |

HbA1c and blood glucose drive almost all predictions. This is model-specific importance, not causation.

---

## 📁 Repository Structure

```text
diabetes_prediction/
│
├── Diabetes_Prediction_Classification_Project.ipynb
│
├── diabetes_prediction_dataset.csv
│
├── .gitignore
│
├── README.md
│
└── requirements.txt
```

---

## ⚙️ Installation & Usage

### 1. Clone the Repository

```bash
git clone https://github.com/aghamohammadrafipardis-tech/diabetes_prediction.git
```

### 2. Navigate to the Project Directory

```bash
cd diabetes_prediction
```

### 3. Create a Virtual Environment

```bash
python -m venv .venv
```

Activate it on Windows:

```bash
.venv\Scripts\activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

### 5. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open the following notebook:

```text
Diabetes_Prediction_Classification_Project.ipynb
```

Run the notebook cells sequentially.

---

## 📦 Requirements

Python 3.12+. Package versions are listed in [requirements.txt](requirements.txt).

---

## 🚀 Future Improvements

- Model deployment using Flask or FastAPI.
- Interactive prediction dashboard using Streamlit.
- Model serialization using Joblib.
- Ensemble models (Random Forest, Gradient Boosting).
- Advanced feature engineering.
- Model explainability using SHAP.
- Model calibration and threshold optimization.
- External validation using independent datasets.
- Automated testing and experiment tracking.

---

## ⚠️ Limitations & Responsible Use

- The model is trained on a single dataset.
- 25.5% of `bmi` values are exactly 27.32, probably imputed.
- 35.8% of `smoking_history` is `No Info`.
- The data source is not documented, and a [2026 BMC Medicine study](https://doi.org/10.1186/s12916-026-04981-y) suggests the dataset may be synthetic.
- Recall is 68%, so about one third of diabetic cases are missed.
- Performance may differ across populations.
- The model has not undergone clinical validation.
- Feature importance does not establish causality.
- Dataset licensing and redistribution permissions should be verified.

This project must not be used as a replacement for professional medical diagnosis.

---

## 👩‍💻 Author

**Pardis Aghamohammadrafi**

---

<p align="center">
  <b>Exploring the intersection of Machine Learning, Healthcare, and Artificial Intelligence.</b>
  <br/><br/>
  ⭐ If you find this project useful, consider giving it a star!
</p>
