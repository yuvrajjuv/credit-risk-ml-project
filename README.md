# Credit Risk Assessment Using Machine Learning

## Project Overview
This project focuses on predicting credit risk using machine learning techniques. 
The objective is to classify whether a loan applicant is likely to default or not 
based on structured financial and demographic data.

The project follows a complete machine learning workflow including data preprocessing,
feature engineering, model training, evaluation, and result generation.

## Project Structure
data/
└── raw/
└── credit_data.csv

docs/
├── project_overview.txt
└── research_questions.txt

notebooks/
└── 01_data_exploration.ipynb

src/
├── data_preprocessing.py
├── feature_engineering.py
├── model_training.py
└── model_evaluation.py

results/
└── predictions.csv

README.md
requirements.txt

## Dataset
- File: `credit_data.csv`
- Contains applicant information such as:
  - Age
  - Job type
  - Credit amount
  - Loan duration
  - Default status (target variable)

## Machine Learning Model
- Algorithm used: Logistic Regression
- Encoding: Label Encoding for categorical features
- Train-test split used for evaluation
- Model performance evaluated using accuracy metrics

## Results
- Model predictions are stored in:
results/predictions.csv

## How to Run the Project
1. Install dependencies:
pip install -r requirements.txt

2. Open and run:
notebooks/01_data_exploration.ipynb

## Tools & Technologies
- Python
- Pandas
- NumPy
- Scikit-learn
- Jupyter Notebook
- VS Code

## Author
Yuvraj Malviya
