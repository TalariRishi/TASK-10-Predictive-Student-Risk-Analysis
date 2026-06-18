# 🎓 Predictive Student Risk Analysis & Early Warning System

## 📌 Project Overview

The Predictive Student Risk Analysis & Early Warning System is a Machine Learning project designed to identify students who are at risk of poor academic performance, low engagement, or potential dropout.

The system analyzes student behavioral, engagement, and assessment data and classifies students into:

* 🔴 High Risk
* 🟡 Medium Risk
* 🟢 Low Risk

The goal is to provide early intervention recommendations that help institutions improve student success and retention rates.

---

# 🎯 Objectives

* Predict student risk categories using machine learning.
* Identify key factors influencing student risk.
* Compare multiple machine learning models.
* Build an Early Warning System for educators.
* Generate actionable recommendations for at-risk students.

---

# 📂 Dataset Description

The dataset contains student behavioral and academic performance indicators.

### Features

| Feature                    | Description                          |
| -------------------------- | ------------------------------------ |
| Student ID                 | Unique Student Identifier            |
| Attendance Percentage      | Attendance rate of student           |
| Assessment Score           | Assessment performance               |
| Assignment Completion Rate | Assignment completion percentage     |
| Login Frequency            | Number of LMS logins                 |
| Study Hours                | Weekly study hours                   |
| Activity Count             | Learning activities completed        |
| Communication Score        | Student interaction score            |
| Course Progress Percentage | Overall course completion percentage |
| Risk Category              | Target Variable                      |

### Target Classes

* High Risk
* Medium Risk
* Low Risk

---

# 🛠 Technologies Used

### Programming Language

* Python

### Libraries

* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-Learn
* Joblib

### Development Environment

* Jupyter Notebook
* VS Code

---

# 📊 Project Workflow

## Step 1: Data Collection

Load student risk dataset.

## Step 2: Data Preprocessing

* Missing Value Handling
* Duplicate Removal
* Target Cleaning
* Feature Scaling

## Step 3: Exploratory Data Analysis

* Risk Distribution
* Feature Distribution
* Correlation Analysis
* Outlier Detection

## Step 4: Feature Engineering

* Label Encoding
* Standardization

## Step 5: Model Development

### Model 1

Random Forest Classifier

### Model 2

Gradient Boosting Classifier

### Model 3

Support Vector Machine (SVM)

## Step 6: Model Evaluation

Evaluation Metrics:

* Accuracy
* Precision
* Recall
* F1 Score
* ROC-AUC

## Step 7: Risk Prediction

Predict:

* High Risk
* Medium Risk
* Low Risk

## Step 8: Intervention Recommendations

Provide suitable interventions for each risk category.

---

# 📈 Visualizations

The project includes:

### 1. Student Risk Distribution

Shows distribution of risk categories.

### 2. Correlation Heatmap

Displays feature relationships.

### 3. Feature Importance Chart

Highlights top predictive features.

### 4. ROC Curve Comparison

Compares classification performance.

### 5. Model Performance Dashboard

Compares all models.

### 6. Risk Category Analysis

Analyzes behavioral differences among categories.

---

# 🤖 Machine Learning Models

## Random Forest Classifier

Advantages:

* Handles non-linearity
* Robust to noise
* Provides feature importance

## Gradient Boosting Classifier

Advantages:

* High prediction accuracy
* Strong generalization

## Support Vector Machine

Advantages:

* Effective in high-dimensional data
* Strong classification capability

---

# 📏 Evaluation Metrics

The following metrics are used:

* Accuracy Score
* Precision Score
* Recall Score
* F1 Score
* ROC-AUC Score
* Confusion Matrix

---

# 🔍 Key Findings

### Top Risk Indicators

* Assessment Score
* Attendance Percentage
* Course Progress Percentage
* Assignment Completion Rate
* Communication Score

### High Risk Students

Characteristics:

* Low attendance
* Low assessment scores
* Low LMS engagement
* Low course progress

### Low Risk Students

Characteristics:

* High attendance
* Strong academic performance
* High engagement
* Consistent learning activity

---

# 💡 Business Recommendations

## High Risk Students

* Weekly mentoring sessions
* Attendance monitoring
* Personalized study plans
* Early intervention support

## Medium Risk Students

* Progress tracking
* Assignment reminders
* Additional learning resources

## Low Risk Students

* Advanced learning opportunities
* Peer mentoring roles
* Leadership development

---

# 📁 Project Structure

```text
TASK-10/
│
├── dataset/
│   └── student_risk_dataset.csv
│
├── notebooks/
│   └── risk_prediction.ipynb
│
├── models/
│   └── student_risk_model.pkl
│
├── visualizations/
│   ├── risk_distribution.png
│   ├── correlation_heatmap.png
│   ├── feature_importance.png
│   ├── roc_curve.png
│   └── model_comparison.png
│
├── README.md
│
└── REPORT.pdf
```

---

# 🚀 How to Run

### Clone Repository

```bash
git clone https://github.com/your-username/student-risk-analysis.git
```

### Install Dependencies

```bash
pip install pandas numpy matplotlib seaborn scikit-learn joblib
```

### Run Notebook

```bash
jupyter notebook
```

Open:

```text
risk_prediction.ipynb
```

and execute all cells.

---

# 📌 Future Enhancements

* Real-time Risk Prediction Dashboard
* Streamlit Web Application
* Automated Alerts
* Student Performance Tracking
* Recommendation Engine
* Faculty Dashboard
* Early Warning Notification System

---

# 🎓 Learning Outcomes

This project demonstrates:

* Predictive Analytics
* Student Behavior Analysis
* Risk Classification
* Feature Engineering
* Model Comparison
* Machine Learning Evaluation
* Educational Data Mining
* Early Warning Systems

---

## Author

**TALARI RISHI**

B.Tech Computer Science Engineering

AI & Machine Learning Engineer
