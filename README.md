Credit Risk Prediction Using Machine Learning
📌 Project Overview

This project focuses on predicting credit risk using Machine Learning techniques. It uses the German Credit Dataset to analyze customer financial information and classify applicants into Risk and No Risk categories.

The project also explores loan amount prediction using Linear Regression.

📂 Dataset
Dataset Name: German Credit Dataset
File Name: german_credit_data.csv
Target Variable: Risk (derived from kredit)
Data Source: German Credit Dataset
🛠️ Technologies & Libraries Used
Python
Jupyter Notebook
Pandas
NumPy
Matplotlib
Seaborn
Scikit-learn
📊 Project Workflow
Importing Required Libraries
Loading the German Credit Dataset
Data Exploration and Understanding
Feature Selection
Train-Test Split (70% Training, 30% Testing)
Building Machine Learning Models
Model Evaluation
Decision Tree Visualization
Feature Importance Analysis
Loan Amount Prediction using Regression
🤖 Machine Learning Models
Classification Models

Three classification algorithms are used to predict credit risk:

Logistic Regression
Decision Tree Classifier
Random Forest Classifier
Regression Model
Linear Regression: Used to predict loan amounts based on customer-related features.
📈 Model Performance

Reported classification accuracy in the notebook:

Model	Accuracy
Logistic Regression	74.3%
Decision Tree Classifier	65.5%
Random Forest Classifier	74.7%
Regression Evaluation
RMSE: 1501.69
R-squared: 0.63
📁 Project Structure
text
Credit-Risk-Prediction/
│
├── Lab_1_1_Credit_Risk_Prediction.ipynb
├── german_credit_data.csv
└── README.md

🚀 How to Run the Project
Clone this repository:
bash
git clone YOUR_REPOSITORY_URL

Install the required libraries:
bash
pip install pandas numpy matplotlib seaborn scikit-learn

Keep the dataset CSV file in the project folder.
Open the Jupyter Notebook:
bash
jupyter notebook

Open Lab_1_1_Credit_Risk_Prediction.ipynb and run all cells.

Note: Update the dataset path in the notebook to:

python
df = pd.read_csv('german_credit_data.csv')

🎯 Project Objective

The main objective is to understand how Machine Learning techniques can be applied in financial services to assess credit risk, analyze customer creditworthiness, and predict loan amounts.

👨‍💻 Author

Misha Hindocha
