🩺 Diabetes Prediction – Machine Learning Classification
<p align="center">
  <strong>A machine learning classification project for predicting diabetes using demographic and health-related features.</strong>
</p><p align="center">
  <img src="https://img.shields.io/badge/Python-3.10%2B-blue?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Scikit--learn-Machine%20Learning-orange?logo=scikitlearn&logoColor=white" alt="Scikit-learn">
  <img src="https://img.shields.io/badge/Status-Completed-success" alt="Project status">
  <img src="https://img.shields.io/badge/Domain-Healthcare%20AI-red" alt="Healthcare AI">
</p>📌 About The Project
Diabetes Prediction – Classification is an end-to-end machine learning project that explores how demographic information, medical history, and clinical measurements can be used to classify whether a person has diabetes.

The project follows a structured machine learning workflow, starting with data inspection and exploratory data analysis (EDA), continuing through data preprocessing and class-imbalance handling, and ending with model comparison, hyperparameter optimization, and evaluation on a held-out test set.

Five classification algorithms are investigated. Their performance is compared using stratified cross-validation, and the best-performing candidate according to the F1-score is selected for hyperparameter tuning.
Important: This project is for educational and research purposes only. It is not a medical device and must not be used to diagnose diabetes or replace professional medical advice.

🎯 Project Objectives
- Explore and understand a diabetes-related tabular dataset.
- Identify data quality issues, duplicate records, and class imbalance.
- Prepare numerical and categorical features for machine learning.
- Apply an oversampling strategy suitable for mixed-type data.
- Compare multiple classification algorithms using consistent evaluation metrics.
- Tune the selected model using Grid Search and cross-validation.
- Evaluate final model performance on unseen test data.
- Investigate feature contributions using permutation importance.

📂 Dataset
The project uses diabetes_prediction_dataset.csv.
- Original dataset size: 100,000 records
- Number of columns: 9
- Number of input features: 8
- Target variable: diabetes
- Missing values detected in the initial dataset: 0
- Duplicate records detected: 3,854
- Records after duplicate removal: 96,146
Dataset Features
Feature	Description	Type
gender	Gender category	Categorical
age	Age of the individual	Numerical
hypertension	Whether the individual has hypertension (0/1)	Binary
heart_disease	Whether the individual has heart disease (0/1)	Binary
smoking_history	Smoking-history category	Categorical
bmi	Body Mass Index	Numerical
HbA1c_level	HbA1c measurement	Numerical
blood_glucose_level	Blood glucose measurement	Numerical
diabetes	Target label: 0 = No diabetes, 1 = Diabetes	Binary target
The target is imbalanced. After duplicate removal, approximately 8.8% of records belong to the positive diabetes class and 91.2% to the negative class.

Dataset provenance, licensing, and original source should be documented here if you have that information. Do not assume that the dataset is cleared for redistribution.

🧰 Technologies & Libraries
- Python – Main programming language
- Pandas – Data loading and manipulation
- NumPy – Numerical operations
- Matplotlib – Data visualization
- Seaborn – Statistical visualization
- Scikit-learn – Preprocessing, model training, validation, tuning, and evaluation
- Imbalanced-learn – SMOTENC oversampling
- Joblib – Imported in the notebook for model persistence workflows
- Jupyter Notebook – Interactive experimentation

🔍 Project Workflow
1. Data Loading & Inspection
- Load the CSV dataset with Pandas.
- Inspect dataset dimensions, column types, and summary statistics.
- Review categorical-value distributions.
- Check missing values and duplicate records.
2. Data Cleaning
- Detect and remove duplicate rows.
- Reset the DataFrame index after cleaning.
- Recheck the target distribution after duplicate removal.
- Inspect notable values such as No Info in smoking_history.
3. Exploratory Data Analysis (EDA)
The notebook explores the data through:
- Diabetes target-class distribution.
- Age distribution by diabetes status.
- Box plots for numerical variables.
- Diabetes rates across categorical features.
- Correlation heatmap for numerical columns.
4. Train-Test Split
- Separate input features (X) from the target (y).
- Split the cleaned data into training and test sets.
- Use an 80/20 split.
- Apply stratification to preserve class proportions.
- Set random_state=42 for reproducibility.
The resulting split contains 76,916 training records and 19,230 test records.
5. Data Preprocessing
The preprocessing workflow distinguishes between numerical and categorical columns.

Numerical features
- age
- bmi
- HbA1c_level
- blood_glucose_level
Numerical features are scaled using StandardScaler.

Categorical features
- gender
- smoking_history
- hypertension
- heart_disease
Categorical features are encoded using OneHotEncoder with handle_unknown="ignore".

A ColumnTransformer combines the numerical and categorical preprocessing pipelines.
6. Handling Class Imbalance
The target variable is imbalanced, so the project uses SMOTENC to oversample the minority class while accounting for categorical features.

SMOTENC is included inside an imbalanced-learn pipeline. This allows resampling to be performed within the cross-validation training folds rather than applying oversampling to the complete dataset before validation.
7. Model Training & Comparison
The following five classifiers are evaluated:
Model	Description
Logistic Regression	Linear classification baseline
K-Nearest Neighbors (KNN)	Distance-based classification
Gaussian Naive Bayes	Probabilistic classification
Decision Tree	Tree-based classification
Linear SVM	Linear Support Vector Machine
Model comparison uses Stratified 5-Fold Cross-Validation.

The evaluation metrics include:
- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC
- PR-AUC (Average Precision)
8. Hyperparameter Optimization
The model with the highest mean cross-validation F1-score in the initial comparison is selected for tuning.

The notebook uses:
- GridSearchCV
- Stratified 5-fold cross-validation
- F1-score as the optimization metric
- A parameter grid for the selected classifier and SMOTENC settings
The selected model in the recorded experiment is Decision Tree.

Best parameters recorded in the notebook:
Parameter	Selected value
smote__sampling_strategy	1.0
smote__k_neighbors	3
model__max_depth	None
model__min_samples_split	10
model__class_weight	None
9. Final Model Evaluation
The tuned pipeline is evaluated on the held-out test set, which was not used for model fitting or hyperparameter selection.

Reported test metrics:
Metric	Score
Accuracy	0.9500
Precision	0.7005
Recall	0.7559
F1-score	0.7272
ROC-AUC	0.9656
PR-AUC (Average Precision)	0.8385
Confusion Matrix
	Predicted: No Diabetes	Predicted: Diabetes
Actual: No Diabetes	16,986	548
Actual: Diabetes	414	1,282
The confusion matrix makes the types of classification errors visible:
- True Negative (TN): 16,986
- False Positive (FP): 548
- False Negative (FN): 414
- True Positive (TP): 1,282
For a medical screening-related classification task, recall is particularly important because false negatives represent positive cases that the model failed to identify. Precision and the false-positive count are also important when interpreting model behavior.
10. Feature Importance
The notebook uses Permutation Importance, with F1-score as the scoring metric, to estimate how much shuffling each feature affects model performance.

The strongest features in the recorded experiment are:
Feature	Mean permutation importance
HbA1c_level	0.278762
blood_glucose_level	0.209610
age	0.004006
bmi	0.001835
hypertension	0.001142
smoking_history	0.000113
gender	0.000000
heart_disease	-0.000567
These values describe model-specific predictive contribution in this experiment. They do not establish causation or clinical importance.

📊 Key Results & Observations
- The cleaned dataset contains 96,146 records.
- The target class distribution is imbalanced.
- SMOTENC is used to address class imbalance during model training.
- Decision Tree achieved the highest F1-score in the initial cross-validation comparison.
- The tuned Decision Tree pipeline achieved a test F1-score of approximately 0.7272.
- The final test ROC-AUC was approximately 0.9656.
- HbA1c and blood glucose were the two most influential features according to the notebook's permutation-importance analysis.

🗂️ Repository Structure
Diabetes-Prediction-Classification/
│
├── Diabetes_Prediction_Classification_Project.ipynb
├── diabetes_prediction_dataset.csv
├── README.md
└── requirements.txt

⚙️ Installation & Setup
Prerequisites
- Python 3.10 or later recommended
- Git
- Visual Studio Code (recommended)
- Jupyter support in VS Code, or Jupyter Notebook
1. Clone the repository
git clone https://github.com/aghamohammadrafipardis-tech/Diabetes-Prediction-Classification.git
cd Diabetes-Prediction-Classification
If you choose a different repository name, update the clone URL accordingly.
2. Create a virtual environment
Windows:
python -m venv .venv
.venv\Scripts\activate
macOS / Linux:
python3 -m venv .venv
source .venv/bin/activate
3. Install dependencies
pip install -r requirements.txt
4. Open the project in VS Code
code .
Open Diabetes_Prediction_Classification_Project.ipynb and select the Python interpreter associated with your virtual environment.
5. Run the notebook
Run the notebook cells from top to bottom. Make sure diabetes_prediction_dataset.csv is in the repository root, or update the CSV path in the notebook.

📦 Requirements
Create a requirements.txt file with the following packages:
numpy
pandas
matplotlib
seaborn
scikit-learn
imbalanced-learn
jupyter
ipykernel
joblib
For fully reproducible experiments, record and pin the exact package versions used in your environment. The notebook output reports Scikit-learn version 1.10.0; verify that this version is available in your Python environment before pinning it.

🚀 Future Improvements
Potential next steps for extending the project:
- Add a dedicated inference script for predictions on new records.
- Save and load the complete fitted preprocessing-and-model pipeline with Joblib.
- Add a clear, reproducible prediction interface.
- Evaluate calibration and decision thresholds.
- Perform additional feature analysis and error analysis.
- Compare additional models and more extensive hyperparameter spaces.
- Add external validation on an independent dataset.
- Add automated tests and a reproducible environment file.
- Consider fairness, privacy, dataset provenance, and clinical validation before any real-world use.
These are suggested extensions; they are not claimed to be implemented in the current notebook.

⚠️ Limitations & Responsible Use
- The project uses a single tabular dataset and a single held-out test split.
- Test performance does not guarantee performance on other populations or clinical settings.
- Predictive associations do not imply causal relationships.
- Dataset provenance and licensing should be verified before redistribution.
- The model has not been clinically validated.
- Predictions must not be used as a substitute for diagnosis or professional healthcare advice.
- 
👩‍💻 Author
Pardis Aghamohammadrafi

<p align="center">
  If you find this project useful, consider giving the repository a ⭐ on GitHub.
</p>
