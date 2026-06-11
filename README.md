# 🎓 Retina AI: Predict Student Dropout Risk with Machine Learning

## 📌 Overview

This project was developed for the **Retina AI: Predict Student Dropout Risk with Deep Learning Hackathon**.

The objective is to identify students who are at risk of dropping out by analyzing academic, demographic, and behavioral information. The model classifies students into three categories:

* 🟢 Low Risk (0)
* 🟠 Medium Risk (1)
* 🔴 High Risk (2)

Early identification of at-risk students can help educational institutions provide timely support and improve student retention.

---

# 📂 Dataset

The competition dataset contains three data sources:

### 1. Tabular Academic Data

* Branch
* Gender
* Hostel Status
* Family Income
* Parent Education
* Scholarship Information
* Commute Time
* Screen Time
* Semester CGPA
* Backlogs

### 2. Attendance Time-Series Data

* Semester-wise attendance records
* Weekly attendance percentage
* Subject-wise attendance trends

### 3. Counsellor Notes

* Textual remarks and observations
* Student behavioral information

---

# ⚙️ Data Preprocessing

The following preprocessing steps were performed:

* Removed student identifiers
* Handled missing values
* Converted categorical features
* Performed exploratory data analysis
* Generated feature importance analysis
* Created train-validation split

---

# 📊 Exploratory Data Analysis

The following visualizations were created:

* Dataset Overview
* Dropout Risk Distribution
* Family Income vs Dropout Risk
* CGPA Distribution
* Average CGPA Across Semesters
* Feature Importance Analysis

---

# 🤖 Model Used

## CatBoost Classifier

CatBoost was selected because:

* Handles categorical variables efficiently
* Requires minimal preprocessing
* Performs well on structured datasets
* Handles missing values effectively

### Hyperparameters

```python
iterations = 300
depth = 6
learning_rate = 0.05
loss_function = "MultiClass"
```

---

# 🏗️ Workflow

```text
Dataset Collection
        ↓
Data Preprocessing
        ↓
Missing Value Handling
        ↓
Exploratory Data Analysis
        ↓
Feature Engineering
        ↓
Train-Test Split
        ↓
CatBoost Training
        ↓
Model Evaluation
        ↓
Prediction Generation
        ↓
Submission File Creation
```

---

# 📈 Model Evaluation

Evaluation was performed using:

* Accuracy Score
* Validation Performance
* Feature Importance Analysis

Important predictors included:

* CGPA
* Backlogs
* Family Income
* Parent Education
* Commute Time

---

# 📁 Project Structure

```text
Retina-AI-Student-Dropout-Risk/
│
├── README.md
├── Student_Dropout_Prediction.ipynb
├── submission.csv
├── images/
│   ├── dataset_overview.png
│   ├── class_distribution.png
│   ├── feature_importance.png
│   └── leaderboard_score.png
│
└── requirements.txt
```

---

# 🚀 How to Run

### Install Dependencies

```bash
pip install pandas numpy scikit-learn catboost matplotlib seaborn
```

### Run Notebook

```bash
jupyter notebook
```

Open:

```text
Student_Dropout_Prediction.ipynb
```

and execute all cells.

---

# 📌 Results

The CatBoost model successfully learned relationships between academic performance, demographic information, and dropout risk.

The generated predictions were submitted to the Kaggle competition leaderboard for evaluation.

---

# 🔮 Future Improvements

* Attendance Trend Analysis
* LSTM-Based Attendance Modeling
* NLP Feature Extraction from Counsellor Notes
* Multimodal Deep Learning Models
* Ensemble Learning Techniques

---

# 👨‍💻 Author

**Khwahish**

Hackathon Project: Retina AI – Predict Student Dropout Risk with Deep Learning

GitHub: https://github.com/Khwa678/ABES-Hackathon-khwahish_CS/new/main?filename=README.md

Kaggle: https://www.kaggle.com/code/khwahishseth/khwahish-cs/edit
