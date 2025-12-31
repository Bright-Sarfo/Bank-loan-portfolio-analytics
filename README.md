# 💳 Bank Loan Portfolio Performance Analysis
**Assessing Credit Risk, Portfolio Health & Profitability Using Excel**

---

## 📌 Project Overview
## Bank Loan Portfolio Analytics for Credit Risk &amp; Performance

Domain: Banking / Credit Risk
Tools: Excel (Pivot Tables, Dashboards), SQL (optional)

This project analyses a bank loan portfolio to assess credit quality, portfolio performance, and risk concentration, with the goal of supporting data-driven lending and risk management decisions.

---

## 🎯 Business Problem
Banks deploy significant capital through lending and must continuously assess portfolio performance, credit risk exposure, and profitability to help balance growth with credit risk.  
Loan profitability depends not only on volume, but on borrower quality and repayment behaviour. Without clear portfolio-level visibility, banks risk elevated defaults, capital inefficiencies, and regulatory pressure.
This project analyzes a loan application portfolio to distinguish **performing vs non-performing loans**, monitor repayments, and assess portfolio health.

The output is a **decision-ready dashboard** designed for **credit, risk, and finance stakeholders**.

---

## 🧠 Objectives
- Evaluate overall portfolio performance using core KPIs
- Distinguish good vs bad loans based on repayment status
- Identify borrower segments and geographies with elevated risk
- Track funded amounts vs repayments 
- Track month-to-date and month-on-month performance trends
- Quantify returns, losses, and net profitability

---

## 🛠 Tools & Technologies
- **Microsoft Excel (Advanced), SQL (Optional)**
- Power Query & Data Modelling
- Pivot Tables & Calculated Fields  
- Financial KPIs & Ratio Analysis
- Dashboard Design & Storytelling 

---

## 💰 Portfolio-Level Financial Summary
- Total loans issued: **38,576**
- Capital deployed: **$435.8M**
- Total repayments received: **$473.1M**
- Net portfolio profit: **~$37.3M**
- Average interest rate: **12.05%**
- Average borrower DTI: **13.33%**

---

## 📊 Dataset Overview
The dataset covers **38,576 unique loan applications** issued from **January 2021 to january 2022** with **25 columns/ fields**.
Each row represents a unique loan application, including:
- Loan-level application data
- Borrower attributes (DTI, employment length, home ownership, location)
- Loan attributes (amount, interest rate, status, repayments)

The dataset supports performance, risk, and trend analysis at both loan and portfolio level.

---

## 🔍 Analytical Approach

### 1. Data Structuring
- Converted raw data in csv format into Excel Tables in xlsx format
- Connected to **PostgreSQL** database to leverage the robust data management capabilities of handling large datasets in the furure.
- Validated unique loan identifiers
- Prepared data for pivot-driven analysis  

### 2. KPI Development
Built executive-level KPIs including:
- Total loan applications  
- Total funded amount  
- Total amount received  
- Average interest rate  
- Average borrower Debt-To-Income (DTI) ratio

All values were formatted for executive readability (K / M). 

### 3. Time-Based Performance Analysis
- Created Month-to-Date (MTD) metrics using loan issue dates
- Calculated Previous MTD (PMTD) for comparison
- Computed Month-on-Month (MoM) growth:

**𝑀𝑜𝑀 = (𝑀𝑇𝐷 − 𝑃𝑀𝑇𝐷)/𝑃𝑀𝑇𝐷**

This enables rapid assessment of portfolio acceleration or deterioration.

### 4. Loan Quality Classification (Good vs Bad Loans)
- **Good Loans:** Fully Paid, Current  
- **Bad Loans:** Charged Off  

The calculated field was created to support:
- loan quality distribution
- percentage contribution analysis
- risk segmentation

### 5. Risk & Segmentation Analysis
The portfolio was further analysed by:
- **Geography**: state-level exposure (map visualisation)  
- **Employment length**: repayment stability
- **Home ownership**: borrower risk profile
- **Long-term trends**: portfolio evolution over time

---

## 📈 Dashboards Delivered
1. **Portfolio Summary Dashboard**
- High-level KPIs
- Good vs Bad loan distribution
- Capital deployed vs repayments
<img width="752" height="375" alt="Summary Dashboard" src="https://github.com/user-attachments/assets/3cc28216-c51a-425d-9d31-2948cfbd0756" />

2. **Risk & Performance Overview Dashboard**
- Geographic exposure
- Borrower segmentation
- Trend and performance analysis
<img width="752" height="374" alt="Overview Dashboard" src="https://github.com/user-attachments/assets/a194b1f2-e700-4e05-afd3-cb2bd8b9af60" />

---

## 💡 Key Financial & Risk Insights
- The bank issued $435.8M across 38,576 loans, generating $473.1M in repayments, resulting in a net portfolio profit of ~$37.3M.
- Good loans accounted for 86.18% of total loan volume (≈33.2k customers), representing $370.2M in issued capital and $435.8M in repayments.
- Bad loans represented 13.82% of total loans (≈5.3k customers), with $65.5M issued but only $37.3M recovered, highlighting concentrated credit risk exposure.
- An average interest rate of 12.05% and DTI of ~13.33% indicate relatively conservative borrower leverage and support portfolio sustainability.
- Segmentation reveals borrower groups and regions contributing disproportionately to defaults, enabling targeted risk mitigation.

What This Means:
- Clear distinction between performing and non-performing loans
- Majority of loans are performing
- Certain borrower profiles exhibit higher default risk
- Geographic and employment-based concentration risk identified
- Portfolio momentum visible through MTD and MoM tracking

---

## 📈 Deliverables
- Executive Brief: High-level credit portfolio summary
- Excel Dashboard: Interactive portfolio and risk views
- Analytical Narrative: Insight-to-decision logic
- Technical Appendix: KPI definitions and assumptions

---

## 🚀 Business Value

This analysis demonstrates how structured analytics can support:
- proactive credit risk management
- improved lending strategy
- clearer visibility into returns vs exposure
- stronger capital allocation decisions

The workflow mirrors real-world practices used in retail banking, credit risk teams, and portfolio management.

---

## 🔧 Skills Demonstrated
- Credit risk analytics
- Financial KPI design
- Excel dashboarding
- Executive communication

---

##📎 Repository Contents
- 📊 Excel dashboards
- 📸 Dashboard screenshots
- 📄 Supporting documentation

---

## 📫 Contact

For questions, collaboration, or discussion:
- **LinkedIn**: https://www.linkedin.com/in/brightsarfo
- **Email**: brightsaf@gmail.com
- **Portfolio Website**: www.brightsarfo.carrd.co
