# Telco Customer Churn & Retention Strategy  
## Project Report

🔗 **Interactive Power BI Dashboard:**  
[View Live Dashboard](https://app.powerbi.com/view?r=eyJrIjoiMTgwMjk0NDEtMDg0NC00NTJiLWI1ODAtMWI4NmVhYTMxNGQ4IiwidCI6IjcyNzczNWYxLWM3ZGMtNGJlZC1hN2M5LTA5ODdjZWJkYmZkZCJ9)

---

## 1. Introduction

Customer churn represents a significant revenue risk for subscription-based businesses, particularly in the telecommunications industry where acquisition costs are high and competition is intense. While many churn analyses focus on predicting whether customers will leave, fewer address a more critical business question: **which customers should be prioritized for retention, and what is the financial impact of saving them?**

This project was designed to move beyond traditional churn dashboards by developing a **decision-oriented churn and retention strategy**. Acting as a Data Analyst supporting a hypothetical telco retention team, I was responsible for cleaning and preparing customer data, engineering risk- and value-based features, and designing interactive dashboards that support prioritization, scenario planning, and root-cause analysis.

The project was built end-to-end using **MySQL for data preparation and feature engineering** and **Power BI for modeling, analysis, and visualization**.

---

## 2. Business Problem

The core challenge addressed in this project was not simply identifying customers likely to churn, but understanding how to **allocate limited retention resources effectively**.

Key business questions included:

- Which customers are most likely to churn *and* most valuable to the business?
- How should customers be prioritized for retention efforts?
- What is the potential financial impact of different retention success scenarios?
- What behavioral and contractual factors are driving churn among high-risk customers?

Without a structured prioritization framework, retention teams risk focusing efforts on low-impact customers while losing high-value ones. This project bridges that gap by combining churn risk, customer value, and financial impact into a unified analytical framework.

---

## 3. Data Overview

The analysis was performed on a telecom customer dataset containing **7,032 customer records** after cleaning.

Key data fields included:

- Customer tenure and contract type  
- Service subscriptions (internet, streaming, add-ons)  
- Billing and payment methods  
- Monthly charges and estimated customer lifetime value (CLTV)  
- Churn status  

The dataset contained a mix of numerical and categorical variables, requiring careful preprocessing and feature engineering before analysis.

---

## 4. Data Cleaning & Feature Engineering (SQL)

All data preparation was handled in **MySQL** to ensure a clean, analytics-ready dataset before visualization.

### Data Cleaning
- Removed duplicate and incomplete records  
- Standardized categorical values (contract types, payment methods, services)  
- Validated numerical fields such as tenure, charges, and CLTV  
- Created a staging table (`telco_staging`) to isolate cleaned data  

### Feature Engineering
A second table (`telco_features`) was created to support advanced analysis. Key engineered features included:

- **ServiceCount** – number of services subscribed per customer  
- **Tenure Risk Score** – higher risk assigned to shorter-tenure customers  
- **Contract Risk Score** – higher risk for month-to-month contracts  
- **Payment Risk Score** – risk associated with payment method behavior  
- **Normalized CLTV** – scaled customer lifetime value  
- **ChurnScore** – composite churn risk indicator  
- **SavePriorityScore** – weighted score combining churn risk and customer value  

Customers were segmented into four actionable groups based on the SavePriorityScore:
- **Priority Save**
- **Consider Save**
- **Low ROI Save**
- **Monitor**

This segmentation forms the foundation of the dashboard and subsequent analysis.

---

## 5. Save Priority Model

Rather than treating all churned or at-risk customers equally, the Save Priority model ranks customers based on **expected retention impact**.

Customers receive higher priority if they:
- Have a high likelihood of churning  
- Contribute significant customer lifetime value  

Segment-level analysis shows that:
- **Priority Save** customers exhibit extremely high churn rates  
- **Consider Save** customers present moderate churn risk with strong value potential  
- **Low ROI Save** and **Monitor** segments contribute limited short-term retention impact  

This approach enables retention teams to focus resources where intervention is both urgent and financially meaningful.

---

## 6. Power BI Dashboard Design

The Power BI dashboard is structured into four pages, each answering a specific business question.

### Page 1 – Executive Summary
Provides a high-level overview of:
- Total customers  
- Overall churn rate  
- Priority customer count and churn rate  
- Estimated revenue at risk  

This page frames the churn problem and establishes urgency.

---

### Page 2 – Save Priority Model
Visualizes:
- Customer distribution across Save Priority segments  
- Ranked list of top Priority Save customers  
- Churn and CLTV patterns by segment  
- Contract and tenure insights for high-risk customers  

This page answers the question: **Who should we save first?**

---

### Page 3 – Retention ROI Simulator
Introduces scenario planning using What-If parameters:
- Priority Save success rate  
- Consider Save success rate  

Based on fixed customer counts and average CLTV values, the simulator estimates:
- Customers saved  
- Revenue saved  
- Total retention impact  

This supports financial planning and retention strategy evaluation before execution.

---

### Page 4 – Churn Deep Dive
Focuses on diagnosing **why customers churn**, with emphasis on Priority and Consider segments.

Key churn drivers analyzed include:
- Contract type  
- Tenure buckets  
- Payment methods  
- Service subscriptions  

Insights from this page support targeted retention actions rather than generic interventions.

---

## 7. Key Insights & Recommendations

Based on the analysis, the following actions are recommended:

- Prioritize retention efforts on **Priority Save customers**, especially those on month-to-month contracts with short tenure  
- Introduce early contract-based incentives to reduce churn risk  
- Reduce payment-related friction by promoting more stable billing methods  
- Design targeted retention offers aligned with service usage patterns  
- Use ROI simulation outputs to guide retention budgets and success targets  

---

## 8. Challenges & Trade-offs

Several real-world analytics challenges were encountered:

- Managing Power BI filter context when using What-If parameters  
- Balancing dashboard clarity with analytical depth  
- Making reasonable assumptions to estimate retention success and revenue impact  

These constraints required deliberate design and modeling decisions.

---

## 9. Conclusion

This project demonstrates how churn analysis can be elevated from descriptive reporting to **strategic decision support**. By integrating SQL-based feature engineering, prioritization modeling, and ROI simulation, the dashboard enables stakeholders to act with clarity and confidence.

Rather than asking *“who might churn?”*, this project answers a more valuable question:
**“Who should we save, and what is the impact of doing so?”**


**“Who should we save, and what is the impact of doing so?
