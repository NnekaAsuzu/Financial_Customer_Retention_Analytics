# Customer Value & Lifecycle Modeling (CLV, Segmentation & A/B Testing)

## Contents
- [Customer Value \& Lifecycle Modeling (CLV, Segmentation \& A/B Testing)](#customer-value--lifecycle-modeling-clv-segmentation--ab-testing)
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
  - [Evaluation Strategy](#evaluation-strategy)

---

## Objective
Develop a customer intelligence system to segment users, predict Customer Lifetime Value (CLV), and evaluate retention strategies using machine learning and experimentation frameworks.

---

## Business Problem
Organizations struggle to understand which customers drive long-term value and how to allocate marketing resources effectively.

**Key questions addressed:**
- Which customers are high-value vs at-risk?
- How can CLV be accurately predicted from behavioral data?
- How should marketing strategies differ across customer segments?
- Do retention campaigns generate measurable uplift?

---

## Dataset
- UCI Online Retail transactional dataset from a UK-based online retail company

- Source:
  https://archive.ics.uci.edu/dataset/352/online+retail

- Time Period:
  2010–2011 transaction data

- Contains:
  - Invoice-level purchase history
  - Customer-level transactions
  - Product quantities and unit prices
  - Timestamped purchase behavior

- Enables:
  - RFM feature engineering (Recency, Frequency, Monetary)
  - Customer segmentation (K-Means clustering)
  - CLV prediction modeling

---

## Methodology

- **Data Engineering:**  
  Aggregated and cleaned customer data using SQL and Python; handled missing values, duplicates, and inconsistencies  
  Performed exploratory data analysis (EDA) to identify skewed revenue distribution and customer purchasing concentration

- **Feature Engineering:**  
  Built RFM features (Recency, Frequency, Monetary), average order value, and engagement metrics  

- **Customer Segmentation:**  
  Applied K-Means clustering to group customers into High-Value, At-Risk, and Low-Value segments  
  Used PCA for dimensionality reduction and visualization  

- **Predictive Modeling (CLV):**  
  XGBoost Regressor to predict 12-month Customer Lifetime Value  
  Captured non-linear relationships in customer behavior  
  Defined CLV proxy using historical monetary value aggregated at customer level and modeled future value using supervised learning

- **Evaluation Metrics:**  
  RMSE and MAE for regression performance  

- **Experimentation Framework:**  
  Designed A/B testing simulations to evaluate retention strategies across customer segments  

- **Decision Support Tool:**  
  Built interactive Streamlit dashboards for segmentation insights and scenario analysis  

---

## Pipeline / Architecture
SQL → Python Data Cleaning → Feature Engineering (RFM) → K-Means Segmentation → PCA Visualization → XGBoost CLV Model → A/B Testing Simulation → Streamlit Dashboard

---

## Tech Stack
Python (Pandas, Scikit-learn, XGBoost), SQL, PCA, K-Means, Streamlit, Git/GitHub  

---

## Deliverables
- Customer segmentation model  
- CLV prediction model (XGBoost)  
- A/B testing simulation framework  
- Interactive Streamlit dashboard for customer insights  

---

## Current Status
Phase 2 – Feature Engineering & Segmentation (In Progress)

---

## Folder Structure
/data  
/notebooks  
/scripts  
/models  
/app  
/diagrams  
README.md  

---

## Limitations
- CLV target is partially estimated (proxy-based in early stages)  
- Simulated or limited behavioral data may impact generalization  
- Real-world constraints (budget, campaign execution) not fully modeled  

---

## Next Steps
- Improve CLV model accuracy with additional features  
- Tune clustering performance and validate segment stability  
- Integrate real A/B testing datasets  
- Enhance Streamlit dashboard with scenario simulation  

---

## Insights
- CLV distribution is highly right-skewed, confirming the presence of a small high-value customer segment driving majority revenue
- Clear separation between high-value and at-risk customers using RFM features  
- Behavioral features strongly influence long-term value prediction  
- Targeted retention strategies outperform generic campaigns in simulations  

## Evaluation Strategy

- CLV model will be evaluated using RMSE and MAE upon completion of model training
- Segmentation quality will be assessed using cluster interpretability and PCA separation
- Final validation will include stability checks across customer segments and business interpretability