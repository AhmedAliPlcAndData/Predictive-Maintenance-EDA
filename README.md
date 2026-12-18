# Predictive Maintenance – Exploratory Data Analysis

## Project Overview
This project explores a Predictive Maintenance dataset containing machine operating conditions and failure information.

The objective is to understand machine failure patterns and explore relationships between operational variables and failure types.

## Dataset
- Total records: 10,000
- Total features: 10
- Numerical variables:
  - Air Temperature
  - Process Temperature
  - Rotational Speed
  - Torque
  - Tool Wear
- Categorical variables:
  - Product Type
  - Failure Type

## Tools & Libraries
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn

## Data Analysis Process
1. Data loading and inspection.
2. Data quality checks.
3. Missing values and duplicate checks.
4. Exploratory Data Analysis (EDA).
5. Distribution analysis.
6. Relationship analysis between operational variables.
7. Failure type analysis.
8. Target consistency correction.

## Key Findings

1. Failure Distribution:
   No Failure represents the majority of observations, while some failure categories are relatively rare.

2. Torque:
   Overstrain Failure appears more frequently at higher torque levels, followed by Heat Dissipation Failure and Power Failure in the observed analysis.

3. Tool Wear:
   Higher tool wear values were associated with more Tool Wear Failure observations, particularly beyond 200 minutes in the explored data. This is an exploratory observation, not a confirmed maintenance threshold.

4. Process Temperature:
   Average process temperature is relatively similar across failure categories, suggesting that it does not clearly distinguish failure types on its own.

## Data Quality Note
The Target column was checked against Failure Type.

The project uses the following definition:
- 0 = No Failure
- 1 = Any Failure Type

## Conclusion
This exploratory analysis provides an initial understanding of machine failure patterns and operational variables.

The findings can support further investigation into predictive maintenance and machine failure analysis.

## Project Scope
This is a beginner-level Exploratory Data Analysis project. It does not include predictive model development or deployment.
