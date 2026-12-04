# Financial Loan Portfolio Analysis

## Introduction

Understanding loan performance is critical for any lending institution. In this project, I analyzed over 38,000 loan applications to evaluate portfolio health, identify risk patterns, and measure month-over-month performance.

### Questions to Analyze

1. **What is the overall performance of the loan portfolio?**
2. **How do Good Loans compare to Bad Loans in terms of volume and amount?**
3. **What is the Month-to-Date vs Previous Month-to-Date performance?**
4. **Which factors (term, purpose, employment length, home ownership) show higher risk?**

### Excel Skills Used

- **📊 Pivot Tables**
- **📈 Pivot Charts & Dashboards**
- **🧮 Calculated Measures (MoM, MTD, PMTD)**
- **🔍 Data Analysis & KPI Tracking**
- **💪 Conditional Formatting**

### Dataset

The dataset contains 38,576 loan records with key fields including:
- Loan Amount, Interest Rate, DTI
- Loan Status (Fully Paid, Charged Off, Current)
- Term, Purpose, Employment Length
- Home Ownership, State, and Verification Status

## 1️⃣ Overall Portfolio Performance

### 📊 Skill: Pivot Tables + KPIs

Key Metrics:
- Total Loan Applications: **38,576**
- Total Funded Amount: **$435.76 Million**
- Total Amount Received: **$473.07 Million**
- Average Interest Rate: **12.05%**
- Average DTI: **13.33%**

### 💡 Insights
The portfolio has collected more than the funded amount, indicating overall healthy recovery. Average interest rate and DTI are within reasonable ranges.

## 2️⃣ Good Loan vs Bad Loan Analysis

### 📊 Skill: Pivot Tables + Percentage Calculations

### 💡 Insights
- **Good Loans**: 86.18% of applications (33,243)
- **Bad Loans**: 13.82% of applications (5,333)
- Bad loans account for a disproportionately higher share of risk despite being smaller in volume.

### 🤔 So What
Focusing on reducing the Bad Loan percentage (even by 1–2%) can significantly improve overall portfolio profitability.

## 3️⃣ Month-over-Month Performance (MTD vs PMTD)

### 🧮 Skill: Calculated Fields

I calculated:
- Month-to-Date (MTD) metrics
- Previous Month-to-Date (PMTD)
- Month-over-Month growth rates

### 💡 Insights
Loan applications and funded amounts showed positive growth from November to December.

### 🤔 So What
Tracking MTD vs PMTD helps the business react quickly to changes in application volume or risk levels.

## 4️⃣ Risk Analysis by Key Dimensions

### 📊 Skill: Multi-dimensional Pivot Tables

Analyzed by:
- Loan Term (36 vs 60 months)
- Purpose
- Employment Length
- Home Ownership
- State

### 💡 Insights
Certain purposes (e.g., small business) and longer terms tend to show higher risk profiles.

## Conclusion

This project provides a clear view of loan portfolio health, risk distribution, and monthly performance trends. By continuously monitoring Good vs Bad loan ratios and key risk segments, lenders can make better underwriting and collection decisions.
