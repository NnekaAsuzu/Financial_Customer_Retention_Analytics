# Financial Customer Retention Analytics

## Contents
- [Financial Customer Retention Analytics](#financial-customer-retention-analytics)
  - [Contents](#contents)
  - [Objective](#objective)
  - [Business Problem](#business-problem)
  - [Dataset](#dataset)
  - [Methodology](#methodology)
  - [Pipeline / Architecture](#pipeline--architecture)
  - [Tech Stack](#tech-stack)
  - [Deliverables](#deliverables)
  - [Current Status](#current-status)
  - [Folder Structure](#folder-structure)
  - [Limitations](#limitations)
  - [Next Steps](#next-steps)
  - [Insights](#insights)

## Objective
Identify high-risk customers likely to churn and estimate Customer Lifetime Value (CLV) to prioritize retention strategies.

## Business Problem
Customer churn reduces revenue and increases acquisition costs. Predictive models allow targeted retention campaigns and maximize CLV.  

**Key questions addressed:**
- Which customers are most likely to churn?  
- How can CLV estimates be used to prioritize retention campaigns?  
- Which interventions will have the highest impact on retention?

## Dataset
- Telco Customer Churn or Online Retail Datasets  
- Source: [Kaggle/UCI Machine Learning Repository](https://www.kaggle.com)  
- Features: customer demographics, transactions, usage patterns  

## Methodology
- SQL for data aggregation  
- Python for feature engineering (churn flag, CLV, transaction ratios)  
- Gradient Boosting classification model  
- Evaluation: ROC-AUC, accuracy, cross-validation  
- Retention simulation via scenario testing  

## Pipeline / Architecture
SQL → Python Feature Engineering → Gradient Boosting Model (Azure ML) → Churn Predictions → Power BI / Tableau Dashboard

## Tech Stack
Python, SQL, Gradient Boosting, Azure ML, Power BI, Tableau, Git/GitHub  

## Deliverables
- Preprocessed datasets  
- Churn prediction model  
- CLV estimation  
- Interactive dashboards for scenario testing  

## Current Status
Phase 1 – Data Collection & Feature Engineering (In Progress)  

## Folder Structure
/data  
/notebooks  
/scripts  
/models  
/dashboard  
/diagrams  
README.md  

## Limitations
- Historical data may not reflect future customer behavior  
- Churn probability is an estimate; interventions should combine analytics with business context  
- Dataset may have class imbalance or missing behavioral variables  

## Next Steps
- Model development & validation  
- Dashboard integration for scenario analysis  
- Automate retraining pipeline in Azure ML  

## Insights
- Key drivers of churn (based on feature importance)  
- High-risk segments identified for targeted interventions  
- CLV estimates allow prioritization of retention spend
