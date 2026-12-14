

Task 3: Linear Regression | AI & ML Internship

Elevate Labs 

Project Overview

This project focuses on implementing and understanding Simple Linear Regression and Multiple Linear Regression using Python and machine learning libraries.

The objective is to build regression models, train them using a dataset, evaluate their performance, and visualize the relationship between independent and dependent variables.

Objectives

- Understand Simple Linear Regression.
- Implement Multiple Linear Regression.
- Import and preprocess datasets using Pandas.
- Split data into training and testing sets.
- Train models using Scikit-learn.
- Evaluate model performance using MAE, MSE, and R² score.
- Visualize regression lines and interpret model coefficients.

Technologies & Libraries Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib

Dataset

House Price Prediction Dataset

The dataset contains the following features:

- Area (square feet)
- Number of Bedrooms
- Property Age
- Distance to City Centre
- House Price (Target Variable)

Note: A synthetic housing dataset was generated for this implementation.

Project Workflow

1. Dataset creation and data preprocessing.
2. Feature selection and target variable identification.
3. Train-test splitting (80:20).
4. Implementation of Simple Linear Regression.
5. Implementation of Multiple Linear Regression.
6. Model evaluation using MAE, MSE, and R².
7. Visualization of predictions and regression results.

Model Evaluation

The Multiple Linear Regression model achieved the following test results:

Evaluation Metric| Score
MAE| 8.9329
MSE| 117.9328
RMSE| 10.8597
R² Score| 0.9433

Screenshots & Visualizations

The project includes:

- Simple Linear Regression Graph
- Actual vs Predicted Values
- Residual Plot
- Model Evaluation Metrics

Key Learnings

- Understanding regression algorithms.
- Building machine learning models using Scikit-learn.
- Evaluating model accuracy and performance.
- Interpreting regression coefficients.
- Data visualization using Matplotlib.
- Understanding the difference between simple and multiple regression.

Repository Structure

Task-3-Linear-Regression/
│
├── data/
│   └── house_prices.csv
│
├── screenshots/
│   ├── simple_regression.png
│   ├── actual_vs_predicted.png
│   ├── residual_plot.png
│   └── evaluation_metrics.png
│
├── linear_regression.py
├── results.txt
├── requirements.txt
└── README.md

How to Run the Project

Install the required libraries:

pip install -r requirements.txt

Run the Python file:

python linear_regression.py

Conclusion

Successfully implemented Simple and Multiple Linear Regression models using Python. Evaluated model performance using different regression metrics and visualized the results to understand the relationship between housing features and predicted prices.



