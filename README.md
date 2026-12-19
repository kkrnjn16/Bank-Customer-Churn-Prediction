# Bank Customer Churn Prediction

## Project Overview
Customer churn refers to the situation where customers stop using a company's products or services. This project uses Machine Learning techniques to predict whether a bank customer is likely to leave the bank based on customer demographics, account information and banking activities.

The objective is to identify potential customers who may churn and help banks develop effective customer retention strategies.

## Objectives
- Analyze customer data to identify patterns associated with customer churn.
- Perform Exploratory Data Analysis (EDA) to understand customer behaviour.
- Apply feature engineering to improve predictive performance.
- Build and compare multiple Machine Learning classification models.
- Evaluate models using appropriate classification metrics.

## Dataset
- Dataset: Bank Customer Churn (Churn_Modelling.csv)
- Total Records: 10,000
- Target Variable: `Exited`
  - 0 – Customer stayed with the bank.
  - 1 – Customer exited the bank.

## Technologies & Libraries
- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost
- TensorFlow / Keras

## Project Workflow

### 1. Data Preprocessing
- Loaded and inspected the customer dataset.
- Removed irrelevant columns such as RowNumber, CustomerId and Surname.
- Checked data quality and missing values.
- Applied Label Encoding and One-Hot Encoding.
- Split the dataset into training and testing sets (80:20).
- Applied StandardScaler for feature scaling.

### 2. Exploratory Data Analysis (EDA)
- Analyzed customer demographics and banking attributes.
- Examined churn distribution.
- Studied relationships between customer characteristics and churn.
- Used data visualizations and correlation analysis.

### 3. Feature Engineering
Created two additional features:
- Balance-to-Salary Ratio
- Tenure-to-Age Ratio

### 4. Machine Learning Models
Implemented and compared six classification algorithms:

1. Logistic Regression
2. K-Nearest Neighbors (KNN)
3. Naive Bayes
4. Random Forest
5. XGBoost
6. Artificial Neural Network (ANN)

### 5. Model Evaluation
Evaluated model performance using:
- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix

## Model Performance

| Model | Accuracy | F1-Score |
|---|---:|---:|
| Logistic Regression | 81.25% | 30.94% |
| KNN | 83.10% | 46.18% |
| Naive Bayes | 82.75% | 33.01% |
| Random Forest | 86.75% | 58.91% |
| XGBoost | 86.35% | 60.03% |
| ANN | 86.05% | 58.79% |

**Key Observation:** Random Forest achieved the highest accuracy of 86.75%, while XGBoost achieved the highest F1-score of 60.03%.

## Repository Structure

```text
Bank-Customer-Churn-Prediction/
│
├── Bank_Customer_Churn_Prediction.ipynb
├── Churn_Modelling.csv
└── README.md
```

## How to Run the Project

1. Clone this repository:

```bash
git clone https://github.com/your-username/Bank-Customer-Churn-Prediction.git
```

2. Navigate to the project directory:

```bash
cd Bank-Customer-Churn-Prediction
```

3. Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn xgboost tensorflow jupyter
```

4. Launch Jupyter Notebook:

```bash
jupyter notebook
```

5. Open `Bank_Customer_Churn_Prediction.ipynb` and execute the cells.

## Conclusion
This project demonstrates the application of multiple Machine Learning classification algorithms for predicting bank customer churn. The comparison of different models highlights the importance of evaluating classification performance using multiple metrics rather than relying solely on accuracy.
