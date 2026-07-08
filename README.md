# Loan-Approval-Prediction-ML
Developed a Loan Status Prediction System using Python and Machine Learning to classify loan applications based on applicant details. The project includes data preprocessing, missing value handling, feature scaling, SMOTE for class balancing, model training, and performance evaluation using Logistic Regression, SVM, and Decision Tree.



# 🏦 Loan Status Prediction Using Machine Learning

## 📌 Project Overview

The **Loan Status Prediction System** is a Machine Learning project developed to predict whether a loan application is likely to be **Approved** or **Rejected** based on an applicant's demographic, financial, and credit history information.

The project applies data preprocessing, feature engineering, class balancing, and machine learning algorithms to build an accurate prediction model. It helps financial institutions make faster and more reliable loan approval decisions while reducing financial risk.

---

## 🎯 Objectives

- Predict loan approval status using Machine Learning.
- Perform data preprocessing and cleaning.
- Handle missing values efficiently.
- Balance the dataset using SMOTE.
- Compare the performance of multiple classification algorithms.
- Evaluate models using standard performance metrics.

---

## 🛠️ Technologies Used

- Python 3.x
- Jupyter Notebook
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Imbalanced-learn (SMOTE)

---

## 📂 Dataset Information

The dataset contains historical loan application records with applicant information.

### Input Features

- Loan_ID
- Gender
- Married
- Dependents
- Education
- Self_Employed
- ApplicantIncome
- CoapplicantIncome
- LoanAmount
- Loan_Amount_Term
- Credit_History
- Property_Area

### Target Variable

- Loan_Status
  - Y = Loan Approved
  - N = Loan Rejected

---

## ⚙️ Project Workflow

```
Load Dataset
        │
        ▼
Data Preprocessing
        │
        ▼
Handle Missing Values
        │
        ▼
Convert Categorical Data
        │
        ▼
Feature Engineering
        │
        ▼
Feature Scaling
        │
        ▼
Train-Test Split
        │
        ▼
Apply SMOTE
        │
        ▼
Train ML Models
        │
        ▼
Evaluate Models
        │
        ▼
Predict Loan Status
```

---

## 🧹 Data Preprocessing

The following preprocessing steps were performed:

- Removed duplicate records
- Handled missing values
- Converted categorical variables into numerical values
- Created Total Income feature
- Applied MinMaxScaler for feature scaling
- Balanced the dataset using SMOTE

---

## 🤖 Machine Learning Algorithms

The following classification algorithms were implemented:

### 1. Logistic Regression

- Binary classification algorithm
- Fast and efficient
- Good baseline model

### 2. Support Vector Machine (SVM)

- Linear Kernel
- Effective for classification problems
- High prediction accuracy

### 3. Decision Tree Classifier

- Tree-based supervised learning algorithm
- Cross-validation used for selecting optimal tree depth

---

## 📊 Data Visualization

Several visualizations were created to analyze the dataset, including:

- Education vs Loan Status
- Gender vs Loan Status
- Married vs Loan Status
- Property Area vs Loan Status
- Total Income vs Loan Amount
- Credit History Distribution
- Confusion Matrix

---

## 📈 Model Evaluation

The models were evaluated using:

- Accuracy Score
- Confusion Matrix
- Classification Report
- Cross Validation

These metrics helped compare the performance of different machine learning algorithms.

---

## 📁 Project Structure

```
Loan-Status-Prediction/
│
├── dataset/
│   └── loan_status_prediction.csv
│
├── notebooks/
│   └── Loan_Status_Prediction.ipynb
│
├── screenshots/
│   ├── confusion_matrix.png
│   ├── credit_history.png
│   ├── education_vs_loan.png
│   └── income_vs_loanamount.png
│
├── docs/
│   └── Project_Report.pdf
│
├── requirements.txt
├── README.md
└── LICENSE
```

---

## 🚀 How to Run the Project

### Step 1

Clone the repository

```bash
git clone https://github.com/your-username/Loan-Status-Prediction.git
```

### Step 2

Move into the project directory

```bash
cd Loan-Status-Prediction
```

### Step 3

Install dependencies

```bash
pip install -r requirements.txt
```

### Step 4

Open Jupyter Notebook

```bash
jupyter notebook
```

### Step 5

Run the notebook

```
Loan_Status_Prediction.ipynb
```

---

## 📦 Required Libraries

```
numpy
pandas
matplotlib
seaborn
scikit-learn
imbalanced-learn
jupyter
```

---

## 💡 Future Enhancements

- Random Forest Classifier
- XGBoost
- Flask Web Application
- Streamlit Deployment
- Hyperparameter Tuning
- Feature Selection
- Model Deployment using Cloud

---

## 📚 References

- https://scikit-learn.org/
- https://imbalanced-learn.org/
- https://numpy.org/
- https://pandas.pydata.org/
- https://matplotlib.org/
- https://seaborn.pydata.org/
- https://www.kaggle.com/

---

## 👨‍💻 Author

**Karthikeyan S**

B.Sc. Information Technology

Machine Learning & Python Enthusiast

GitHub: https://github.com/your-username

LinkedIn: https://linkedin.com/in/your-profile

---

## ⭐ If you found this project useful, please consider giving it a Star!
