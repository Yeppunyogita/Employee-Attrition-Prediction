# Employee Attrition Prediction 📊

## 📌 Project Overview

Employee Attrition Prediction is a Machine Learning project that analyzes employee data and predicts whether an employee is likely to leave an organization.

The project follows an end-to-end machine learning workflow, including data cleaning, exploratory data analysis, feature preprocessing, model development, evaluation, and threshold optimization.

## 🎯 Project Objectives

- Analyze employee data and identify attrition patterns.
- Explore factors associated with employee attrition.
- Build and compare multiple machine learning models.
- Evaluate model performance using classification metrics.
- Optimize the classification threshold to improve attrition detection.

## 🛠️ Technologies & Tools

- **Programming Language:** Python
- **Data Analysis:** Pandas, NumPy
- **Data Visualization:** Matplotlib, Seaborn
- **Machine Learning:** Scikit-learn
- **Development Environment:** Jupyter Notebook
- **Model Saving:** Joblib

## 📂 Dataset Information

**Dataset:** IBM HR Analytics Employee Attrition Dataset

- Total Records: 1,470
- Original Features: 35
- Target Variable: `Attrition`
- Target Classes: Yes / No

The dataset contains employee-related information such as age, department, job role, monthly income, job satisfaction, overtime, and years at the company.

## 🔄 Project Workflow

1. Data Loading
2. Data Cleaning and Preparation
3. Exploratory Data Analysis (EDA)
4. Feature Encoding and Scaling
5. Train-Test Split
6. Machine Learning Model Development
7. Model Evaluation and Comparison
8. Cross-Validation
9. Hyperparameter Tuning using GridSearchCV
10. Classification Threshold Optimization
11. Final Model Evaluation

## 🤖 Machine Learning Algorithms

The following algorithms were implemented and compared:

- Logistic Regression
- Balanced Logistic Regression
- Decision Tree
- Random Forest
- Gradient Boosting

The tuned Logistic Regression pipeline was selected for the final evaluation.

## 📈 Final Model Performance

The final model was evaluated on the test dataset using a classification threshold of **0.40**.

| Evaluation Metric | Score |
|---|---:|
| Accuracy | 86.73% |
| Precision | 61.76% |
| Recall | 44.68% |
| F1-Score | 51.85% |

### Confusion Matrix

| | Predicted: No | Predicted: Yes |
|---|---:|---:|
| Actual: No | 234 | 13 |
| Actual: Yes | 26 | 21 |

## 📊 Project Visualizations

### 1. Employee Attrition Distribution

![Attrition Distribution](images/attrition_distribution.png)

### 2. Correlation Heatmap

![Correlation Heatmap](images/correlation_heatmap.png)

### 3. Machine Learning Model Comparison

![Model Comparison](images/model_comparison.png)

### 4. Final Confusion Matrix

![Confusion Matrix](images/confusion_matrix.png)

## 📁 Project Structure

```text
Employee-Attrition-Prediction/
│
├── data/
│
├── images/
│   ├── attrition_distribution.png
│   ├── correlation_heatmap.png
│   ├── model_comparison.png
│   └── confusion_matrix.png
│
├── models/
│   └── logistic_regression_model.pkl
│
├── Notebooks/
│   ├── Employee_Attrition_Prediction.ipynb
│   └── Employee_Attrition_Visualizations.ipynb
│
├── README.md
├── requirements.txt
└── .gitignore
```

## ⚙️ How to Run This Project

**1. Clone the repository**

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

**2. Navigate to the project folder**

```bash
cd Employee-Attrition-Prediction
```

**3. Install the required libraries**

```bash
pip install -r requirements.txt
```

**4. Prepare the dataset**

Place the IBM HR Analytics CSV file inside the `data/` folder. Refer to the dataset's original source and redistribution terms.

**5. Open Jupyter Notebook**

```bash
jupyter notebook
```

**6. Run the notebooks**

Open the notebooks inside the `Notebooks/` folder and execute the cells.

## 🚀 Key Learnings

- Data cleaning and exploratory data analysis
- Handling categorical and numerical features
- Building Scikit-learn preprocessing pipelines
- Implementing classification algorithms
- Model evaluation using precision, recall, and F1-score
- Cross-validation and hyperparameter tuning
- Classification threshold optimization
- Saving trained machine learning models

## ⚠️ Disclaimer

This project is developed for educational and portfolio purposes using historical employee data. Its predictions should not be used as the sole basis for real-world hiring, promotion, or employment decisions.

## 👩‍💻 Author

**Yogita Tikhatri**

Machine Learning | Data Analytics | Python | Power BI

