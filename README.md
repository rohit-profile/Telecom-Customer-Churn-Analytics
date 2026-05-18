# 📊 Telecom Customer Churn Analytics  
**End-to-End Business Intelligence Project (MySQL · Python · Power BI)**

---

## 📌 Project Overview

Customer churn is one of the most critical challenges in the **telecom industry**, where acquiring a new customer is significantly more expensive than retaining an existing one.

This project delivers an **end-to-end churn analytics solution** that enables business stakeholders to:
- Understand **why customers are leaving**
- Identify **high-risk customer segments**
- Quantify **revenue at risk**
- Take **data-driven retention actions**

The solution integrates:
- **MySQL** for business querying and metric generation  
- **Python** for exploratory data analysis (EDA) and insight validation  
- **Power BI** for executive dashboards and decision-making  

---

## 🎯 Business Problem Statement

Despite offering competitive services, the telecom company is experiencing **high customer churn**, leading to:
- Loss of recurring revenue
- Increased customer acquisition costs
- Reduced customer lifetime value (CLTV)

### Key Business Challenges
- Limited visibility into **churn drivers**
- No proactive identification of **at-risk customers**
- Revenue impact of churn not clearly quantified

---

## 🧠 Business Objectives

1. Measure **overall churn performance**
2. Identify **key drivers of churn**
3. Segment customers by **risk and value**
4. Quantify **revenue loss due to churn**
5. Enable **actionable retention decisions** for leadership

---

## 🗂 Dataset

- **Source:** Telecom customer churn dataset  
- **Records:** ~7,000 customers  
- **Key Attributes:**
  - Demographics (Senior Citizen, Partner, Dependents)
  - Services (Internet Service, Tech Support, Streaming)
  - Contract & Billing (Contract Type, Payment Method, Paperless Billing)
  - Financials (Monthly Charges, Total Charges, CLTV)
  - Churn outcome and churn reason

---

## 🛠️ Tech Stack

| Layer | Tools |
|---|---|
| Database | MySQL |
| Analysis | SQL, Python (Pandas, Matplotlib, Seaborn) |
| BI & Reporting | Power BI |

---

## 📁 Project Structure
```
Customer Churn Analysis/
│
├── Customer Churn Analysis.sql    # SQL queries for data analysis
├── EDA.ipynb                       # Exploratory Data Analysis notebook
├── README.md                       # Project documentation
│
├── dataset/
│   └── Telco_customer_churn.csv   # Raw customer churn dataset
│
└── outputs/
    ├── EDA Visuals/               # Python EDA charts
    ├── Power BI Dashboards/       # Power BI dashboards
    └── SQL Outputs/               # SQL querie results
```
---




---

## 📈 Power BI Dashboards

### 1️⃣ Executive Churn Overview      
![alt text](<outputs/Power BI Dashboards/Executive Churn Overview Dashboard.png>)        

**Purpose:** High-level view of churn health and financial impact

**KPIs:**
- Total Customers
- Churn Rate
- Revenue at Risk
- Avg Tenure of Churned Customers

**Key Visuals:**
- Churn trend by tenure
- Churn by contract type
- Revenue loss by churn segment

---

### 2️⃣ Churn Drivers Analysis        
![alt text](<outputs/Power BI Dashboards/Churn Drivers Analysis Dashboard.png>)        

**Purpose:** Diagnose *why* customers are leaving

**KPIs:**
- Overall Churn Rate
- Max Churn Rate by Contract
- Early Tenure Churn Rate
- High Charge Churn Rate

**Key Visuals:**
- Churn by internet service
- Churn by tenure bucket
- Churn by payment method
- Monthly charges distribution by churn status

---

### 3️⃣ Predictive Churn Risk (Rule-Based)        
![alt text](<outputs/Power BI Dashboards/Predictive Churn Risk Dashboard.png>)      

**Purpose:** Enable proactive, targeted retention actions

**KPIs:**
- High Risk Customers
- High Risk Customer %
- High Risk Revenue
- Avg Monthly Charges (High Risk)
- Avg Tenure (High Risk)

**Key Visuals:**
- Churn risk distribution
- High-risk customer table
- Interactive slicers for campaign targeting

---

## 🔍 Key Business Insights

- **Overall churn rate:** ~26.5%
- **Month-to-month contracts** have the highest churn (~43%) and revenue loss
- **Early tenure (0–6 months)** customers are most likely to churn
- **Fiber optic customers** face higher churn risk without tech support
- **Electronic check payment method** is a major churn driver
- Churn decreases significantly as **service bundling increases**

---

## 💡 Business Recommendations & Retention Strategy

### 🎯 Retention Strategies

1. **Early-Tenure Retention Program**
   - Proactive onboarding and engagement within first 6 months

2. **Contract Migration Campaign**
   - Incentivize month-to-month customers to switch to long-term contracts

3. **Fiber + Tech Support Bundling**
   - Reduce churn by bundling support services with fiber plans

4. **Payment Method Optimization**
   - Encourage auto-pay adoption through discounts or incentives

5. **High-Value Customer Protection**
   - Personalized offers and priority support for high-CLTV customers

---

## 💰 Cost-Benefit & Impact Quantification

- **Monthly revenue at risk:** ~$139K
- **High-risk customers:** ~20% of total base
- Majority of revenue loss comes from **high-value, month-to-month customers**

### Expected Impact
- Target top **20% high-risk customers**
- Estimated **5–8% churn reduction**
- Potential **six-figure annual revenue savings**

---

## 📌 KPIs Tracked

- Churn Rate (%)
- Revenue at Risk
- Early Tenure Churn Rate
- High-Risk Customer %
- Avg Tenure (Churned / High Risk)
- Contract & Payment Method Churn Rates

---

## 🧠 Key Takeaway

This project demonstrates how **data analytics can move from descriptive reporting to proactive decision-making**, enabling leadership to:
- Understand churn drivers
- Quantify financial impact
- Take targeted, data-backed retention actions

---

## 🚀 Author

** Rohit**  
Data Analytics · Business Intelligence

- 📧 Email: rohit-profile12@gmail.com
- 🐙 GitHub: [@rohit-profile](https://github.com/rohit-profile)
- 💼 LinkedIn: [@rohit-profle12](https://linkedin.com/in/rohit-profile12)

---

## ⭐ Show Your Support

Give a ⭐️ if this project helped you!
