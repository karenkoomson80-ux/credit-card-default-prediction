# Credit Card Default Prediction

## Project Overview

This project applies machine learning and exploratory data analysis to predict credit card default risk using R.

The analysis examines customer demographics, repayment history, credit limits, billing information, and payment behavior to identify factors associated with default and evaluate the predictive performance of two classification models.

This individual graduate project was completed at George Mason University in Spring 2026 and refined in December 2026.

## Business Problem

Credit card defaults expose financial institutions to significant financial risk. Identifying customers at higher risk of default can support more informed risk assessment and credit management decisions.

### Research Questions

1. Is repayment history associated with credit card default?
2. How does credit limit relate to default risk?
3. Are payment amounts associated with credit card default?
4. Which classification model demonstrates stronger predictive performance?

## Tools and Technologies

- R
- RStudio
- R Markdown
- tidyverse
- tidymodels
- ggplot2
- ranger
- readxl
- skimr

## Dataset Overview

The dataset was obtained from the UCI Machine Learning Repository.

- 30,000 customer records
- 23 predictor variables
- 1 binary target variable
- 6,636 default cases
- 23,364 non-default cases
- Overall default rate: 22.12%

**Dataset:** [Default of Credit Card Clients](https://archive.ics.uci.edu/dataset/350/default+of+credit+card+clients)

### Variable Categories

- Customer demographics
- Credit limits
- Repayment history
- Monthly bill statements
- Monthly payment amounts

## Analytical Methodology

### 1. Data Preparation

- Imported and inspected the original Excel dataset.
- Reviewed variable types and summary statistics.
- Assessed missing values.
- Converted categorical variables into factors.
- Removed the customer ID column.
- Examined the distribution of the target variable.

### 2. Exploratory Data Analysis

Investigated relationships between default status and:

- Repayment history
- Credit limits
- Payment amounts

Used summary tables, proportional bar charts, and boxplots to identify patterns associated with default risk.

### 3. Feature Engineering

Developed a preprocessing pipeline using the recipes package:

- Dummy encoding of categorical predictors
- Removal of zero-variance predictors
- Normalization of numeric predictors

### 4. Training and Testing

Applied a stratified 70/30 train-test split to preserve the distribution of the target variable.

| Dataset | Observations |
|---|---:|
| Training | 20,999 |
| Testing | 9,001 |
| Total | 30,000 |

A random seed of 123 was used to support reproducibility.

### 5. Predictive Modeling

Two classification models were developed using the tidymodels framework.

**Logistic Regression**

- Used as an interpretable baseline model.
- Implemented using the GLM engine.

**Random Forest**

- Implemented using the ranger engine.
- Configured with 500 decision trees.
- Evaluated its ability to capture nonlinear relationships and interactions.

## Model Performance

Both models were evaluated on the held-out test dataset using Receiver Operating Characteristic (ROC) curves and Area Under the Curve (AUC).

| Model | ROC-AUC |
|---|---:|
| Logistic Regression | 0.728 |
| Random Forest | 0.769 |

Random Forest achieved an absolute improvement of 0.041 in ROC-AUC compared with Logistic Regression, demonstrating stronger discrimination between defaulting and non-defaulting customers on the test dataset.

## Key Findings

### Repayment History

Customers with delayed repayments generally exhibited higher observed default rates.

Approximately 69.1% of customers with a two-month repayment delay defaulted, compared with 12.8% of customers with a repayment status of zero.

### Credit Limits

Customers who defaulted generally had lower median credit limits than non-defaulting customers.

### Payment Behavior

Customers who defaulted tended to make smaller payments, suggesting that payment behavior may provide useful information for credit risk assessment.

### Predictive Performance

Random Forest demonstrated stronger discriminatory performance than Logistic Regression on the held-out test dataset.

## Selected Visualizations

### Default Rate by Repayment Status

![Repayment Status](repayment-status.png)

### Credit Limit Distribution by Default Status

![Credit Limit](credit-limit.png)

### Payment Amount vs. Default

![Payment Amount](payment-amount.png)

## Model Evaluation Visualizations

### Logistic Regression — ROC Curve

![Logistic Regression ROC](logistic-regression-roc.png)

**ROC-AUC: 0.728**

### Random Forest — ROC Curve

![Random Forest ROC](random-forest-roc.png)

**ROC-AUC: 0.769**

Random Forest demonstrated stronger discriminatory performance on the held-out test dataset, achieving an absolute ROC-AUC improvement of 0.041 over Logistic Regression.

## Business Applications

The findings demonstrate potential applications in:

- Credit risk assessment
- Early identification of high-risk accounts
- Customer risk segmentation
- Portfolio risk monitoring
- Data-driven financial decision-making

## Limitations

- The analysis uses a historical dataset from Taiwan and may not generalize to other populations or current lending environments.
- Model evaluation was based on a single train-test split.
- Hyperparameter tuning and cross-validation were not performed.
- Probability calibration and threshold-specific performance were not evaluated.
- Demographic predictors require fairness assessment before any real-world lending application.
- Exploratory associations do not establish causation.

## Future Improvements

- Implement cross-validation and hyperparameter tuning.
- Explore additional classification algorithms.
- Evaluate precision, recall, F1-score, and precision-recall AUC.
- Assess feature importance and model explainability.
- Evaluate probability calibration and demographic fairness.

## Reproducibility

1. Download the dataset from the UCI Machine Learning Repository.
2. Save the Excel dataset as `Credit Card Data Set.xls`.
3. Place the dataset in the same directory as the R Markdown file.
4. Install the required R packages.
5. Open the R Markdown file in RStudio.
6. Run the analysis or knit the document to generate the report.

## Skills Demonstrated

- R Programming
- Data Cleaning and Preparation
- Exploratory Data Analysis
- Feature Engineering
- Machine Learning
- Binary Classification
- Logistic Regression
- Random Forest
- Model Evaluation
- Data Visualization
- Financial Risk Analytics
- Reproducible Research

## Project Information

- Institution: George Mason University
- Program: MS Data Analytics Engineering
- Project Type: Individual Graduate Project
- Completed: March 2026
- Refined: December 2026

## Data Source

UCI Machine Learning Repository — Default of Credit Card Clients.

This project is intended for educational and professional portfolio purposes and is not a production credit scoring system.
