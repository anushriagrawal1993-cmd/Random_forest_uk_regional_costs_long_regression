# Random_forest_uk_regional_costs_long_regression

# Machine Learning Assignment: 
UK Home Improvement Cost Prediction Using Random Forest Regression

# Problem Statement: 
Predicting Home Improvement Costs Using Random Forest Algorithm
In this assignment, you will build a Machine Learning model using the Random Forest Regression Algorithm to predict the typical cost of home improvement jobs in the United Kingdom based on job characteristics and regional information.
You are provided with the UK Home Improvement Cost Data 2026 (Costwise) dataset, containing information about different home improvement jobs, geographical regions, regional cost multipliers, and estimated project costs.
Your objective is to understand the dataset, perform exploratory data analysis, preprocess the data, build a Random Forest Regression model, evaluate its performance, and use the trained model to predict the estimated cost of a new home improvement job.

# Business Scenario:
Imagine you are working for a UK-based home improvement marketplace. Customers want to understand how much different renovation and maintenance activities might cost depending on the type of job and their geographical location.
The company wants to develop an intelligent cost estimation system that predicts the typical project cost using historical cost information, job descriptions, and regional factors.
Your task is to build the first version of this cost prediction model using the Random Forest Regression Algorithm.

# Dataset Description
The dataset contains information about UK home improvement jobs and their estimated costs.
The following columns are included:
Column	Description
slug	Unique identifier for the home improvement job, generally represented as a URL-friendly name.
job	Name or description of the home improvement activity (e.g., Loft Conversion, Bathroom Renovation, Roof Repair).
region	Geographical region where the home improvement work is being carried out.
region_multiplier	Regional cost adjustment factor used to calculate estimated costs based on geographical location.
from_gbp	Minimum estimated cost of the home improvement job in GBP (£).
typical_gbp	Typical or average estimated cost of the home improvement job in GBP (£). This will be the target variable.
up_to_gbp	Maximum estimated cost of the home improvement job in GBP (£).
unit	Unit of measurement used for the estimated cost (e.g., per m², per project, per window, per job).

# Assignment Objectives
By completing this assignment, you should be able to:
1.Understand a real-world dataset and identify its features.
2.Perform data exploration and statistical analysis.
3.Identify missing values and duplicate records.
4.Perform data cleaning and preprocessing.
5.Visualize the distribution of home improvement costs across different jobs and regions.
6.Understand the relationship between regional multipliers and estimated project costs.
7.Encode categorical variables into numerical representations.
8.Split the dataset into training and testing datasets.
9.Build a Random Forest Regression model.
10.Understand the importance of different features using Feature Importance.
11.Evaluate model performance using regression metrics.
12.Predict the typical cost of a completely new home improvement job.

# New Data Point for Prediction
After training and evaluating your model, use it to predict the typical cost of the following home improvement job.
Feature	Input Value
slug	kitchen-renovation-cost
job	Kitchen Renovation
region	London
region_multiplier	1.20
from_gbp	8,000
up_to_gbp	25,000
unit	for the room
Students must pass this new data point to their trained model and display the predicted typical home improvement cost in GBP (£).
Explain why the model predicts this particular cost and which features have the greatest influence on its prediction.

# Final Deliverables
Every student must submit:
1.A Jupyter Notebook (.ipynb) containing the complete Python implementation.
2.All code cells must be executed and their outputs visible.
3.Dataset exploration and column descriptions.
4.EDA visualizations and interpretations.
5.Data preprocessing and encoding steps.
6.Train-test splitting implementation.
7.Trained Random Forest Regression model.
8.Feature Importance visualization.
9.Model evaluation metrics, including:
oMAE (Mean Absolute Error)
oMSE (Mean Squared Error)
oRMSE (Root Mean Squared Error)
oR² Score
10.Prediction for the new home improvement job provided above.
11.A short conclusion explaining the model's performance and findings.
12.Upload the completed assignment to a public GitHub repository.

