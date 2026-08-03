# Customer Churn Prediction Using Machine Learning

## Project Overview

Customer churn prediction is one of the most common real-world business applications of machine learning. Companies in industries such as telecommunications, banking, insurance, and SaaS use churn prediction models to identify customers who are likely to stop using their services.

In this project, a machine learning solution was developed using the **Telco Customer Churn** dataset from Kaggle. Two classification algorithms—**Logistic Regression** and **Decision Tree Classifier**—were trained and compared to predict whether a customer is likely to churn. The project also includes exploratory data analysis, data preprocessing, feature importance analysis, and a business-oriented interpretation of the results.

---

# Project Objective

The objective of this project is to:

* Predict customer churn using machine learning.
* Explore customer behavior through exploratory data analysis (EDA).
* Compare the performance of Logistic Regression and Decision Tree models.
* Identify the most important factors contributing to customer churn.
* Present the findings in a way that is understandable to business stakeholders.

---

# Dataset

**Dataset Name:**

Telco Customer Churn

**Source:**

Kaggle – Telco Customer Churn Dataset

The dataset contains information about telecom customers, including demographic details, services subscribed to, billing information, and whether the customer churned.

### Target Variable

**Churn**

* Yes = Customer left the company
* No = Customer stayed with the company

---

# Features Used

The model uses customer information such as:

* Gender
* Senior Citizen
* Partner
* Dependents
* Tenure
* Phone Service
* Multiple Lines
* Internet Service
* Online Security
* Online Backup
* Device Protection
* Tech Support
* Streaming TV
* Streaming Movies
* Contract Type
* Paperless Billing
* Payment Method
* Monthly Charges
* Total Charges

---

# Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn

---

# Exploratory Data Analysis (EDA)

Exploratory Data Analysis was performed to better understand customer behavior and identify patterns related to churn.

The following visualizations were created:

* Customer Churn Distribution
* Contract Type vs Churn
* Customer Tenure vs Churn
* Monthly Charges vs Churn
* Correlation Matrix

### Key Findings

* Most customers remain with the company, indicating a moderate class imbalance.
* Customers with month-to-month contracts are more likely to churn.
* Customers with shorter tenure show a higher churn rate.
* Higher monthly charges are associated with an increased likelihood of churn.

---

# Data Preprocessing

Several preprocessing steps were applied before training the models.

### Missing Values

* Converted the **TotalCharges** column to numeric.
* Replaced missing values with the median.

### Target Encoding

The target variable was converted into numerical values:

* No → 0
* Yes → 1

### Feature Encoding

Categorical variables were encoded using **OneHotEncoder**.

### Feature Scaling

Numerical features were standardized using **StandardScaler** before training the Logistic Regression model.

### Data Splitting

The dataset was split into:

* 80% Training Data
* 20% Testing Data

The split was stratified to preserve the original churn distribution.

---

# Machine Learning Models

Two supervised learning models were trained and evaluated.

## 1. Logistic Regression

Logistic Regression is a linear classification algorithm commonly used for binary classification problems. It serves as a strong baseline model because of its simplicity and interpretability.

## 2. Decision Tree Classifier

Decision Trees classify observations by learning a sequence of decision rules from the training data. They are easy to visualize and provide feature importance scores that help explain model decisions.

---

# Model Evaluation

The following evaluation metrics were used:

* Accuracy
* Precision
* Recall
* F1-Score
* Confusion Matrix
* Classification Report

---

# Model Performance

| Metric    | Logistic Regression | Decision Tree |
| --------- | ------------------: | ------------: |
| Accuracy  |         YOUR_RESULT |   YOUR_RESULT |
| Precision |         YOUR_RESULT |   YOUR_RESULT |
| Recall    |         YOUR_RESULT |   YOUR_RESULT |
| F1 Score  |         YOUR_RESULT |   YOUR_RESULT |

Replace **YOUR_RESULT** with your actual model results.

---

# Confusion Matrix

Confusion matrices were generated for both models.

The confusion matrix shows:

* Correct predictions
* False positives
* False negatives
* Overall classification performance

Separate confusion matrix images were saved for:

* Logistic Regression
* Decision Tree

---

# Feature Importance

Feature importance was calculated using the Decision Tree model.

### Top 3 Features Driving Customer Churn

Replace these with your actual output.

1. Contract Type
2. Tenure
3. Monthly Charges

These features contributed the most to the model's prediction of customer churn.

---

# Handling Categorical Variables

The dataset contains several categorical features.

These features were encoded using **OneHotEncoder**, allowing machine learning algorithms to process them correctly.

---

# Class Imbalance

During exploratory data analysis, the dataset showed a moderate class imbalance, with more customers staying than leaving.

Although no balancing techniques such as SMOTE or undersampling were applied in this project, the imbalance was considered during model evaluation by using Precision, Recall, and F1-score in addition to Accuracy.

Future improvements could include applying class balancing techniques to improve churn prediction performance.

---

# Business Summary

The machine learning model helps identify customers who are at risk of leaving the company before they actually churn. The analysis indicates that contract type, customer tenure, and monthly charges are among the strongest factors influencing customer churn. Customers with month-to-month contracts and shorter relationships with the company are more likely to leave. These insights can help the business target at-risk customers with retention offers, personalized support, or loyalty programs to improve customer retention and reduce revenue loss.

---

# Project Structure

```text
Customer-Churn-Prediction/
│
├── data/
│   └── customer_churn.csv
│
├── images/
│   ├── churn_distribution.png
│   ├── contract_vs_churn.png
│   ├── tenure_vs_churn.png
│   ├── monthly_charges_vs_churn.png
│   ├── correlation_matrix.png
│   ├── logistic_confusion_matrix.png
│   ├── decision_tree_confusion_matrix.png
│   └── feature_importance.png
│
├── customer_churn_prediction.py
├── README.md
├── requirements.txt
└── .gitignore
```

---

# Installation

Clone the repository:

```bash
git clone https://github.com/your-username/Customer-Churn-Prediction.git
```

Navigate to the project folder:

```bash
cd Customer-Churn-Prediction
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Run the project:

```bash
python customer_churn_prediction.py
```

---

# Key Learnings

Through this project, I learned:

* Exploratory Data Analysis (EDA)
* Data cleaning and preprocessing
* Handling missing values
* Feature encoding using OneHotEncoder
* Feature scaling using StandardScaler
* Building machine learning pipelines
* Training Logistic Regression and Decision Tree models
* Comparing classification models
* Understanding Precision, Recall, and F1-score
* Feature importance analysis
* Translating technical results into business insights

---

# Future Improvements

Possible improvements for this project include:

* Hyperparameter tuning using GridSearchCV or RandomizedSearchCV.
* Handling class imbalance using SMOTE or class weighting.
* Training advanced ensemble models such as Random Forest, XGBoost, or LightGBM.
* Performing feature selection to improve model performance.
* Deploying the model as a web application using Flask or FastAPI.

---

# Conclusion

This project demonstrates a complete end-to-end machine learning workflow for solving a real-world customer churn prediction problem. From data exploration and preprocessing to model training, evaluation, and interpretation, the project highlights how machine learning can support business decision-making. Comparing Logistic Regression and Decision Tree models provides insight into different modeling approaches, while feature importance analysis helps explain the factors most strongly associated with customer churn.

---