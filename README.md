
# 🩺 Diabetes Prediction | Machine Learning Classification

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/Machine%20Learning-Classification-orange?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Scikit--Learn-ML-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white"/>
  <img src="https://img.shields.io/badge/Healthcare-AI-red?style=for-the-badge"/>
</p>

<p align="center">
  <b>An End-to-End Machine Learning Project for Diabetes Prediction</b>
  <br/>
  Data Analysis • Feature Engineering • SMOTENC • Model Selection • Hyperparameter Optimization
</p>

---

## 📌 About The Project

**Diabetes Prediction** is an end-to-end Machine Learning classification project designed to predict diabetes status using demographic information and health-related features.

The project implements a complete ML workflow, including Exploratory Data Analysis (EDA), data preprocessing, class imbalance handling, model training, cross-validation, hyperparameter tuning, and final model evaluation.

Five machine learning classification algorithms are investigated and compared to identify the best-performing model.

The final selected model is a tuned **Decision Tree Classifier**.

> ⚠️ This project is developed for educational and research purposes only. It is not intended for clinical diagnosis or medical decision-making.

---

## 🎯 Project Objectives

- Analyze and understand diabetes-related healthcare data.
- Perform data cleaning and exploratory data analysis.
- Identify patterns and relationships between medical features.
- Handle imbalanced target classes using SMOTENC.
- Build and compare multiple classification models.
- Apply Stratified K-Fold Cross-Validation.
- Optimize model hyperparameters using GridSearchCV.
- Evaluate model performance using classification metrics.
- Analyze feature importance using Permutation Importance.

---

## 📂 Dataset Overview

| Property | Description |
|---|---|
| Dataset | diabetes_prediction_dataset.csv |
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
- Feature relationships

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
| Linear SVM | Margin-Based |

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
- SMOTENC Parameter Tuning
- Decision Tree Optimization

### 08. Model Interpretation
- Permutation Feature Importance
- Confusion Matrix
- Classification Performance Analysis

---

## 🏆 Final Model Performance

**Selected Model: Decision Tree Classifier**

| Evaluation Metric | Test Score |
|---|---:|
| Accuracy | 95.00% |
| Precision | 70.05% |
| Recall | 75.59% |
| F1-Score | 72.72% |
| ROC-AUC | 96.56% |
| PR-AUC | 83.85% |

### Confusion Matrix

| | Predicted Negative | Predicted Positive |
|---|---:|---:|
| Actual Negative | 16,986 | 548 |
| Actual Positive | 414 | 1,282 |

### Best Hyperparameters

```python
{
    "smote__sampling_strategy": 1.0,
    "smote__k_neighbors": 3,
    "model__max_depth": None,
    "model__min_samples_split": 10,
    "model__class_weight": None
}
```

---

## 📊 Feature Importance

Permutation Importance identified the following features as the most influential in the final model:

| Feature | Importance |
|---|---:|
| HbA1c_level | 0.278762 |
| blood_glucose_level | 0.209610 |
| age | 0.004006 |
| bmi | 0.001835 |
| hypertension | 0.001142 |
| smoking_history | 0.000113 |
| gender | 0.000000 |
| heart_disease | -0.000567 |

**Key Observation:** HbA1c and blood glucose levels were the most influential predictive features in this experiment.

These results indicate model-specific predictive importance, not causation or clinical significance.

---

## 📁 Repository Structure

```text
Diabetes-Prediction-Classification/
│
├── Diabetes_Prediction_Classification_Project.ipynb
│
├── diabetes_prediction_dataset.csv
│
├── README.md
│
└── requirements.txt
```

---

## ⚙️ Installation & Usage

### 1. Clone the Repository

```bash
git clone https://github.com/aghamohammadrafipardis-tech/Diabetes-Prediction-Classification.git
```

### 2. Navigate to the Project Directory

```bash
cd Diabetes-Prediction-Classification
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

```text
numpy
pandas
matplotlib
seaborn
scikit-learn
imbalanced-learn
jupyter
ipykernel
joblib
```

---

## 🚀 Future Improvements

- Model deployment using Flask or FastAPI.
- Interactive prediction dashboard using Streamlit.
- Model serialization using Joblib.
- Additional classification algorithms.
- Advanced feature engineering.
- Model explainability using SHAP.
- Model calibration and threshold optimization.
- External validation using independent datasets.
- Automated testing and experiment tracking.

---

## ⚠️ Limitations & Responsible Use

- The model is trained on a single dataset.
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
