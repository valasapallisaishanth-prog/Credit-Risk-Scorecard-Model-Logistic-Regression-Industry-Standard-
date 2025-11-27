# Credit-Risk-Scorecard-Model-Logistic-Regression-Industry-Standard-
This model assigns each customer a credit score (300–900 scale) based on their repayment history, spending patterns, demographic profiles, and financial behavior—enabling automated credit approval, pricing, portfolio risk management, and targeted marketing.

**Business Objective**
Banks and lending institutions must determine whether a customer is likely to default before approving a loan or credit line. This model helps:
Predict Probability of Default (PD)
Assign a Credit Score (300–900 scaling) using logistic regression coefficients
Enable risk-based pricing, portfolio monitoring, and regulatory reporting

****Why Logistic Regression**
Logistic Regression is widely used in credit scoring because:
It provides probability outputs (PD)
It is interpretable and legally explainable under Basel II/III and RBI guidelines
It works well with WOE-transformed monotonic variables

**Project Structure**
Credit-Risk-Scorecard-Project
│
├── data
│ └── credit_default_dataset.csv
│
├── notebooks
│ └── Credit_Risk_Scorecard.ipynb
│
├── models
│ └── logistic_model.pkl
│
├── outputs
│ ├── IV_Report.csv
│ ├── credit_scorecard_output.csv
│ └── score_bins.json
│
├── dashboards
│ └── PowerBI/Tableau dashboards (optional)
│
├── README.md
└── requirements.txt

**Methodology (CRISP-DM Framework)**
Stage	Description
Business Understanding	Understand requirement to predict creditworthiness and assign scores
Data Understanding	Explore dataset features such as balance, repayment history, and payment behavior
Data Preparation	WOE transformation, binning, missing value handling, IV-based feature selection
Modeling	Logistic Regression with monotonic WOE variables
Evaluation	ROC-AUC, KS Statistic, Gini Coefficient, PSI Stability Check
Deployment	Assign customer score and export scoring file

**Model Performance Summary**
Metric	Score
ROC-AUC	Value from notebook
KS Statistic	Value from notebook
Gini Coefficient	2*AUC - 1
PSI	Stable / Unstable (optional future monitoring)
Higher AUC, KS, and Gini indicate strong separation between good and bad borrowers.

**Scorecard Formula**
The model score is derived using:
Score = Offset + Factor × ln(Odds)
Where:
Odds = (1-PD)/PD
Factor = PDO / ln(2)
PDO = Points to Double Odds (Industry standard: 50)
Base Score = 600
Odds Base = 50
This ensures interpretability and consistency across lending portfolios.

**Outputs**
The model generates:
Customer Probability of Default (PD)
Risk Score (Higher = Safer)
Decile and Score Band Classification
Example of output table:
Customer ID	PD	Score	Risk Category
100532	0.22	588	High Risk
103298	0.04	720	Low Risk
109283	0.09	655	Medium Risk

**How to Run**
pip install -r requirements.txt
jupyter notebook notebooks/Credit_Risk_Scorecard.ipynb

**Skills Demonstrated**
Logistic Regression (Interpretable ML)
Scorecard Development (Banking Standard)
WOE + Information Value Feature Engineering
Model Evaluation (KS, Gini, ROC-AUC)
Credit Risk Modelling Framework (Basel II/III Compliant)

**Next Enhancements**
Reject inference logic
Challenger model using XGBoost
Deploy on Streamlit as a scoring API
