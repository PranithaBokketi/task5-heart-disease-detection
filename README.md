Project Overview
This task builds a binary classification model to predict whether a patient has heart disease based on clinical attributes such as age, sex, chest pain type, blood pressure, cholesterol, and related features. The goal is to practice train–test splitting, model training (Logistic Regression), and key evaluation metrics (accuracy, precision, recall, confusion matrix).

Dataset
Name: Heart Disease Dataset (UCI / Kaggle variant).

Problem type: Binary classification (heart disease vs no heart disease).

Typical target column:

target or output

1 = heart disease present

0 = no heart disease.

If you cannot upload the CSV, add the public dataset link (UCI or Kaggle) here.

Tech Stack
Language: Python

Libraries:

pandas, numpy

scikit-learn (train_test_split, LogisticRegression, metrics).

Steps Performed
1. Data Loading & Inspection
Loaded the heart disease CSV into a pandas DataFrame.

Checked shape, data types, missing values, and basic statistics using head(), info(), and describe().

2. Feature and Target Selection
Defined feature matrix X by dropping the target column (for example, target).

Defined label vector y as the target column indicating presence or absence of heart disease.

3. Train–Test Split
Split the data into training and testing sets using train_test_split (e.g., 80% train, 20% test, random_state=42).

Used stratify=y to keep class distribution similar in train and test sets.

Purpose: training set for learning model parameters, test set for evaluating performance on unseen data and avoiding overfitting.
​

4. Model Training – Logistic Regression
Initialized LogisticRegression(max_iter=1000) from sklearn.linear_model.

Trained the model on the training data using .fit(X_train, y_train).

Logistic Regression is a common baseline for binary classification, especially in healthcare because it is interpretable and efficient.

5. Predictions on Test Data
Generated predictions on X_test using .predict(X_test).

Stored predictions in y_pred for later evaluation.
​

6. Evaluation Metrics
Calculated the following metrics using sklearn.metrics:

Accuracy: proportion of all correct predictions out of total samples 
(TP+TN)/(TP+TN+FP+FN)
Precision: among all samples predicted as “heart disease”, how many truly had heart disease 
(TP/(TP+FP)).

Recall: among all patients who actually had heart disease, how many the model correctly caught 
(TP/(TP+FN)).

Confusion Matrix:

Displayed confusion_matrix(y_test, y_pred) as a 2×2 table:

TN: true negatives (correctly predicted no disease)

FP: false positives (predicted disease but actually no disease)

FN: false negatives (predicted no disease but actually disease)

TP: true positives (correctly predicted disease).

Also printed classification_report to get precision, recall, and F1-score per class.

7. Result Interpretation
Commented on overall accuracy (how often the model is correct) and whether it is reasonable for this medical task.
​

Interpreted precision: how reliable “positive” (disease) predictions are.

Interpreted recall: how many true heart disease cases the model detects, which is critical to avoid missing sick patients.

Used the confusion matrix to discuss trade-offs between false positives and false negatives in a healthcare context.
​

Key Concepts Learned
Why we split data into training and test sets to estimate real-world performance and detect overfitting.

How Logistic Regression can be used for binary classification problems like heart disease prediction.

How to compute and interpret accuracy, precision, recall, and confusion matrix for model evaluation.

Repository Structure
Example structure (adapt paths to your project):

text
heart-disease-task5/
│
├── data/
│   └── heart.csv              # dataset (or keep only link in README)
│
├── notebooks/
│   └── 01_heart data.ipynb # main notebook with code and plots
│
├── models/
│   └── heart_log_reg.pkl      # saved model (optional)
│
└── README.md                  # this file
How to Run
Clone the repository.

Install dependencies: pip install -r requirements.txt (or install pandas, numpy, scikit-learn manually).
​

Open the notebook in Jupyter / VS Code.

Run all cells to reproduce the train–test split, model training, and evaluation metrics.
