# Telco Customer Churn & Retention Strategy

This project focuses on building a **decision-oriented churn and retention strategy** rather than a traditional reporting dashboard. The goal is to identify high-risk, high-value customers, prioritize retention efforts, and quantify the financial impact of retention strategies.

🔗 **Interactive Power BI Dashboard:**  
[View Live Dashboard](https://app.powerbi.com/view?r=eyJrIjoiMTgwMjk0NDEtMDg0NC00NTJiLWI1ODAtMWI4NmVhYTMxNGQ4IiwidCI6IjcyNzczNWYxLWM3ZGMtNGJlZC1hN2M5LTA5ODdjZWJkYmZkZCJ9)

---

## Project Overview

Rather than treating all churn equally, this project introduces a **Save Priority framework** that combines churn risk with customer value to guide retention decisions. The analysis supports scenario planning and targeted interventions backed by data.

---

## Dashboard Pages

1. **Executive Summary**  
   High-level view of churn, priority customers, and estimated revenue at risk.

2. **Save Priority Model**  
   Customers ranked by a weighted Save Priority Score to identify who should be saved first.

3. **Retention ROI Simulator**  
   What-if analysis estimating customers and revenue saved under different retention success scenarios.

4. **Churn Deep Dive**  
   Analysis of key churn drivers such as contract type, tenure, payment method, and service usage.

---

## Data & Feature Engineering

- Data cleaned and prepared in **MySQL**
- Feature engineering performed in SQL, including:
  - Churn risk indicators
  - Normalized customer lifetime value (CLTV)
  - Weighted Save Priority Score
- Customers segmented into:
  - Priority Save
  - Consider Save
  - Low ROI Save
  - Monitor

---

## Key Insights

- Churn is highly concentrated among **high-value, short-tenure customers on month-to-month contracts**
- Retention impact varies significantly by customer segment
- Scenario-based ROI simulation helps quantify the payoff of retention efforts before execution

---

## Tools Used

- **MySQL** – Data cleaning and feature engineering  
- **Power BI** – Data modeling, analysis, and visualization  

---

## Documentation

- 📄 **Detailed Project Report:** See `PROJECT_REPORT.md` for a full walkthrough of the process, methodology, and recommendations.

---

## Author

**Jacob Olorundare**  
Data Analyst

