# 💰 Bank Loan Report | Excel Dashboard

> How much did the bank lend, how much came back, and which loans go bad? A two-page Excel dashboard with KPIs, month-over-month trends and good vs bad loan analysis.

![Loan Summary Dashboard](https://user67151.na.imgto.link/public/20261204/c6bbba4979e4521d7bb30c5e-bank-report-summary.avif)
![Loan Overview Dashboard](https://user67151.na.imgto.link/public/20261204/1fa49a76b6f32b50eb1c09dc-bank-report-overview.avif)

---

## 📌 Project Overview

A bank's profit depends on lending money and getting it back. This project analyzes **38,576 loan applications** from 2021 to track the bank's key numbers and to find **which borrowers and loan types carry the highest risk.**

**Business questions answered**
1. How many loans were issued, and how much money went out and came back?
2. How are applications and funding changing month to month?
3. What share of loans are good (fully paid or current) vs bad (charged off)?
4. Which loan grades, terms, purposes and states carry the most risk?

---

## 🗂️ Dataset

| Item | Detail |
|---|---|
| Rows | 38,576 loans |
| Key columns | loan_status, loan_amount, total_payment, int_rate, dti, grade, term, purpose, address_state, home_ownership, annual_income, issue_date |
| Added by me | Good Loan / Bad Loan flag (column `Column1`) |
| Source | [Add link to the dataset, e.g. Kaggle] |

---

## 🛠️ Tools & Skills Used

- **Microsoft Excel**: PivotTables, PivotCharts, Slicers
- **KPIs**: Month-to-Date (MTD) and Month-over-Month (MoM) calculations
- **Data cleaning**: [edit, e.g. fixed date formats, trimmed spaces in `term`]
- **Dashboard design**: separate Summary and Overview pages with interactive filters

---

## 📊 Headline KPIs

| KPI | Value |
|---|---|
| Total loan applications | 38,576 |
| Total funded amount | $435.76M |
| Total amount received | $473.07M |
| Average interest rate | 12.05% |
| Average DTI (debt-to-income) | 13.33% |
| Good loans (Fully Paid + Current) | 33,243 (86.2%) |
| Bad loans (Charged Off) | 5,333 (13.8%) |

---

## 🔍 Key Insights

1. **The bank got back more than it lent:** $473.07M received vs $435.76M funded, even after 13.8% of loans were charged off.
2. **Risk rises quickly as grade drops:** charged-off rate is 5.7% for grade A, but 30.3% for grade F and 31.3% for grade G.
3. **60-month loans are twice as risky as 36-month loans:** 22.3% vs 10.7% charged off.
4. **Small-business loans are the riskiest purpose:** 25.6% charged off, almost double the overall rate. Wedding loans are the safest at 9.3%.
5. **Most money goes to debt consolidation:** $232.5M of the $435.8M funded.
6. **California, New York and Texas receive the most funding** ($78.5M, $42.1M and $31.2M).
7. **Nevada has the highest charged-off rate** among larger states (21.0%), followed by Florida (17.3%).

---

## 💡 Recommendations

- **Tighten approval or raise rates for grade E–G borrowers**, where about 1 in 4 to 1 in 3 loans fail.
- **Limit 60-month loans** to stronger-grade applicants.
- **Review small-business lending criteria**, since it has the highest loss rate of any purpose.
- **Watch Nevada and Florida** for credit quality.
- **Keep growing debt consolidation**, the biggest product, while monitoring its losses.

---

## 📁 Files in this Repository

```
├── financial_loan_data_excel.xlsx   # Raw data, KPIs, Summary and Overview dashboards
├── images/
│   ├── loan_summary_dashboard.png
│   └── loan_overview_dashboard.png
└── README.md
```

## ▶️ How to Use the Dashboard

1. Download `financial_loan_data_excel.xlsx` and open it in Excel (2016 or later).
2. Open the **Summary** and **Overview** sheets.
3. Use the slicers to filter by state, grade, purpose and more.

---

## 👤 About Me

**[Your Name]** | Aspiring Data Analyst
📧 [your email] | 💼 [LinkedIn URL] | 🐙 [GitHub URL]
