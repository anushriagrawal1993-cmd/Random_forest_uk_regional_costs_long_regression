# Random_forest_uk_regional_costs_long_regression

# Machine Learning Assignment: UK Home Improvement Cost Prediction Using Random Forest Regression

## Problem Statement: Predicting Home Improvement Costs Using Random Forest Algorithm

In this assignment, you will build a Machine Learning model using the **Random Forest Regression Algorithm** to predict the typical cost of home improvement jobs in the United Kingdom based on job characteristics and regional information.

You are provided with the **UK Home Improvement Cost Data 2026 (Costwise)** dataset, containing information about different home improvement jobs, geographical regions, regional cost multipliers, and estimated project costs.

Your objective is to understand the dataset, perform exploratory data analysis, preprocess the data, build a Random Forest Regression model, evaluate its performance, and use the trained model to predict the estimated cost of a new home improvement job.

---

## Business Scenario

Imagine you are working for a UK-based home improvement marketplace. Customers want to understand how much different renovation and maintenance activities might cost depending on the type of job and their geographical location.

The company wants to develop an intelligent cost estimation system that predicts the typical project cost using historical cost information, job descriptions, and regional factors.

Your task is to build the first version of this cost prediction model using the **Random Forest Regression Algorithm**.

---

## Dataset Description

The dataset contains information about UK home improvement jobs and their estimated costs.

The following columns are included:

| Column | Description |
| :--- | :--- |
| `slug` | Unique identifier for the home improvement job, generally represented as a URL-friendly name. |
| `job` | Name or description of the home improvement activity (e.g., Loft Conversion, Bathroom Renovation, Roof Repair). |
| `region` | Geographical region where the home improvement work is being carried out. |
| `region_multiplier` | Regional cost adjustment factor used to calculate estimated costs based on geographical location. |
| `from_gbp` | Minimum estimated cost of the home improvement job in GBP (£). |
| `typical_gbp` | Typical or average estimated cost of the home improvement job in GBP (£). This will be the target variable. |
| `up_to_gbp` | Maximum estimated cost of the home improvement job in GBP (£). |
| `unit` | Unit of measurement used for the estimated cost (e.g., per m², per project, per window, per job). |

---

## Assignment Objectives

By completing this assignment, you should be able to:
* Understand a real-world dataset and identify its features.
* Perform data exploration and statistical analysis.
* Identify missing values and duplicate records.
* Perform data cleaning and preprocessing.
* Visualize the distribution of home improvement costs across different jobs and regions.
* Understand the relationship between regional multipliers and estimated project costs.
* Encode categorical variables into numerical representations.
* Split the dataset into training and testing datasets.
* Build a Random Forest Regression model.
* Understand the importance of different features using Feature Importance.
* Evaluate model performance using regression metrics.
* Predict the typical cost of a completely new home improvement job.

---

## New Data Point for Prediction

After training and evaluating your model, use it to predict the typical cost of the following home improvement job.

| Feature | Input Value |
| :--- | :--- |
| `slug` | kitchen-renovation-cost |
| `job` | Kitchen Renovation |
| `region` | London |
| `region_multiplier` | 1.20 |
| `from_gbp` | 8,000 |
| `up_to_gbp` | 25,000 |
| `unit` | for the room |

Students must pass this new data point to their trained model and display the predicted typical home improvement cost in GBP (£).

Explain why the model predicts this particular cost and which features have the greatest influence on its prediction.

---

## Final Deliverables

Every student must submit:
* A Jupyter Notebook (`.ipynb`) containing the complete Python implementation.
* All code cells must be executed and their outputs visible.
* Dataset exploration and column descriptions.
* EDA visualizations and interpretations.
* Data preprocessing and encoding steps.
* Train-test splitting implementation.
* Trained Random Forest Regression model.
* Feature Importance visualization.
* Model evaluation metrics, including:
  * **MAE** (Mean Absolute Error)
  * **MSE** (Mean Squared Error)
  * **RMSE** (Root Mean Squared Error)
  * **R² Score**
* Prediction for the new home improvement job provided above.
* A short conclusion explaining the model's performance and findings.
* Upload the completed assignment to a public GitHub repository.
  * **Suggested GitHub repository name:** `UK-Home-Improvement-Cost-Prediction-Random-Forest`

---

## Submission Instructions

1. Complete the assignment using Python, following all the steps practised in class.
2. Use Scikit-learn to implement the Random Forest Regressor.
3. Upload your Jupyter Notebook and supporting files to GitHub.
4. Ensure your repository is publicly accessible.
5. Copy the GitHub repository URL.
6. Submit the repository link on the LMS portal.

### Mandatory Submission
Submit only your GitHub repository link on the LMS portal.
```[cite: 1]

<FollowUp label="Want me to write the complete Python code for this assignment too?" query="Yes, write the complete Python code cells for Google Colab covering EDA, preprocessing, Random Forest training, evaluation, and predicting the new data point."/>
