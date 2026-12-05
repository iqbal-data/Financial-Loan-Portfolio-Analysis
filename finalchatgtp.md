# Financial Loan Portfolio Analysis | Excel Dashboard

## Introduction

This project analyzes a portfolio of **38,576 loan applications** using Microsoft Excel. The goal is to understand loan volume, funding and repayment amounts, borrower and loan characteristics, and portfolio quality. The workbook combines raw loan-level records with PivotTables, calculated fields, KPI summaries, charts, and dashboard views.

The analysis is designed to answer practical portfolio questions: how much was lent, how much payment was recorded, what proportion of loans were fully paid or charged off, and how application activity differs by month, state, loan purpose, term, employment length, and home ownership.

## Dataset File

- **Workbook:** `Financial_Loan_Analysis.xlsx`
- **Raw data sheet:** `Raw_financial_loan`
- **KPI and PivotTable sheet:** `KPIs`
- **Dashboard sheets:** `Summary` and `Overview`
- **Records:** 38,576 loan records
- **Fields:** 25 columns, including one calculated classification field (`Column1`)
- **Issue-date coverage:** 1 January 2021 to 12 December 2021

The uploaded workbook does not identify the original dataset publisher or provide a source URL. Add the original dataset citation here before publishing the repository so that readers can verify the data's provenance. The workbook also does not explicitly label the currency, so the monetary values below are shown without assigning a currency symbol.

## Questions to Solve

1. What is the total number of loan applications and the total amount funded?
2. How much payment has been recorded against the loans?
3. What are the portfolio's average interest rate and average debt-to-income (DTI) ratio?
4. What share of applications is classified as Good Loan versus Bad Loan?
5. How do application volume and portfolio KPIs change month over month?
6. How are loans distributed by status, state, purpose, term, employment length, and home ownership?
7. Do average interest rate and DTI differ across loan statuses?

## Skills and Tools Used

- **Microsoft Excel** — workbook organization and analysis
- **PivotTables** — aggregation and comparison by loan status, month, state, term, purpose, employment length, and home ownership
- **PivotCharts and dashboard visuals** — presentation of portfolio patterns
- **Slicers** — interactive filtering in the dashboard views
- **Excel formulas** — `IF` and `OR` for the Good/Bad Loan classification; `GETPIVOTDATA` for retrieving PivotTable results
- **KPI analysis** — counts, sums, averages, percentages, and month-over-month comparisons
- **Data interpretation** — identifying portfolio concentrations, patterns, and analytical limitations

## Dataset Contains

The raw data sheet contains the following 25 fields:

| Field | Description |
|---|---|
| `id` | Loan/application identifier |
| `address_state` | Borrower's state code |
| `application_type` | Application type |
| `emp_length` | Borrower's employment length |
| `emp_title` | Borrower's employer/job title |
| `grade` | Loan grade |
| `home_ownership` | Home ownership category |
| `issue_date` | Loan issue date |
| `last_credit_pull_date` | Most recent credit-pull date recorded |
| `last_payment_date` | Most recent payment date recorded |
| `Column1` | Calculated Good Loan / Bad Loan classification |
| `loan_status` | Current, Fully Paid, or Charged Off |
| `next_payment_date` | Next payment date recorded |
| `member_id` | Borrower/member identifier |
| `purpose` | Stated loan purpose |
| `sub_grade` | More detailed loan grade |
| `term` | Loan term (36 or 60 months) |
| `verification_status` | Income/borrower verification category |
| `annual_income` | Borrower's annual income |
| `dti` | Debt-to-income ratio |
| `installment` | Scheduled installment amount |
| `int_rate` | Loan interest rate |
| `loan_amount` | Amount funded for the loan |
| `total_acc` | Total accounts recorded for the borrower |
| `total_payment` | Total payment amount recorded for the loan |

**Data-quality note:** `emp_title` is blank for 1,433 records. The other listed fields are populated in the uploaded raw-data range. The workbook does not include a separate data dictionary explaining all field definitions or units.

## KPI Headline

The workbook reports these portfolio-level KPIs:

| KPI | Result | Calculation |
|---|---:|---|
| Total loan applications | **38,576** | Count of `id` |
| Total funded amount | **435,757,075** | Sum of `loan_amount` |
| Total amount received | **473,070,933** | Sum of `total_payment` |
| Average interest rate | **12.05%** | Average of `int_rate` |
| Average DTI | **13.33%** | Average of `dti` |
| Good Loan share | **86.18%** | 33,243 Good Loan records / 38,576 applications |
| Bad Loan share | **13.82%** | 5,333 Bad Loan records / 38,576 applications |

## Analysis

The workbook uses the `Raw_financial_loan` sheet as the underlying loan-level dataset. A calculated field in `Column1` classifies records as **Good Loan** when `loan_status` is Fully Paid or Current, and as **Bad Loan** when `loan_status` is Charged Off.

PivotTables on the `KPIs` sheet summarize application counts, funded amounts, recorded payments, average interest rates, and average DTI. Additional PivotTables break the portfolio down by loan status, issue month, state, loan term, employment length, loan purpose, and home ownership. `GETPIVOTDATA` formulas retrieve summary values for the KPI area and month-over-month calculations. The `Summary` and `Overview` sheets provide dashboard-style visual summaries and filtering controls.

The monthly application trend rises from 2,332 applications in January to 4,314 in December, with a small decrease in February before increasing in each subsequent month. The workbook also compares December values with November values under its MTD/PMTD headings.

## Every KPI Explained and Insights

### 1. Total Loan Applications — 38,576

This is the count of loan IDs in the dataset. It measures the volume of applications represented in the workbook. It is not, by itself, a count of approved loans or a measure of lending quality.

### 2. Total Funded Amount — 435,757,075

This is the sum of `loan_amount`. It represents the total amount funded across the 38,576 records and provides a view of the portfolio's lending scale.

### 3. Total Amount Received — 473,070,933

This is the sum of `total_payment`. It represents payments recorded in the dataset. It should **not** be interpreted as profit, net income, or a final return on the portfolio because the workbook does not provide cost of funds, operating expenses, cash-flow timing, or a complete loss/recovery calculation.

### 4. Average Interest Rate — 12.05%

This is the average of `int_rate` across all loan records. It gives a portfolio-level view of the interest rates recorded, but it does not show how rates vary by risk band unless the data is segmented.

### 5. Average DTI — 13.33%

This is the average of the borrowers' `dti` values. DTI provides context about borrowers' debt obligations relative to income. The portfolio average is useful for a high-level overview, but individual borrower risk cannot be assessed from the average alone.

### 6. Good Loan and Bad Loan Share — 86.18% and 13.82%

The workbook classifies **33,243 records (86.18%)** as Good Loans and **5,333 records (13.82%)** as Bad Loans. The Good Loan category combines Fully Paid and Current loans; the Bad Loan category contains Charged Off loans.

This is the workbook's own classification rule, not an independent credit-risk model. In particular, Current loans have not necessarily completed repayment and could change status later. For that reason, the Good Loan share should not be described as the final repayment-success rate.

### 7. Loan Status Breakdown

| Loan status | Applications | Share of applications | Funded amount | Recorded payments |
|---|---:|---:|---:|---:|
| Fully Paid | 32,145 | 83.33% | 351,358,350 | 411,586,256 |
| Charged Off | 5,333 | 13.82% | 65,532,225 | 37,284,763 |
| Current | 1,098 | 2.85% | 18,866,500 | 24,199,914 |

The Charged Off segment represents 13.82% of applications and 15.04% of the total funded amount. Its recorded payments total 37,284,763. These values highlight a segment that merits further investigation, but the difference between funded amount and recorded payments should not automatically be labelled a final loss without recovery, outstanding-balance, and timing information.

Average interest rate and DTI also differ by status:

| Loan status | Average interest rate | Average DTI |
|---|---:|---:|
| Fully Paid | 11.64% | 13.17% |
| Charged Off | 13.88% | 14.00% |
| Current | 15.10% | 14.72% |

These are descriptive comparisons. They do not prove that a higher interest rate or DTI caused a loan to become charged off.

### 8. Month-over-Month Comparison — December vs November

| KPI | December (MTD) | November (PMTD) | Change shown in workbook |
|---|---:|---:|---:|
| Loan applications | 4,314 | 4,035 | +6.91% |
| Funded amount | 53,981,425 | 47,754,825 | +13.04% |
| Amount received | 58,074,380 | 50,132,030 | +15.84% |
| Average interest rate | 12.36% | 11.94% | +3.47% |
| Average DTI | 13.67% | 13.30% | +2.73% |

The workbook shows higher December values across these five measures. However, the latest `issue_date` in the raw data is **12 December 2021**. Validate the reporting cutoff and compare equivalent date ranges before describing this as a like-for-like full-month increase.

## Key Insights

- **Portfolio volume:** The workbook contains 38,576 loan records and a total funded amount of 435,757,075.
- **Loan outcomes:** 83.33% of records are Fully Paid, 13.82% are Charged Off, and 2.85% are Current.
- **Risk mix:** The workbook's Good Loan share is 86.18%, but this includes Current loans that may not have completed repayment.
- **Monthly activity:** Applications increase from 2,332 in January to 4,314 in December, approximately 85% higher across the displayed months.
- **Geographic concentration:** California has the largest number of applications (6,894), approximately 17.87% of the portfolio, followed by New York (3,701).
- **Loan purpose concentration:** Debt consolidation is the largest purpose category, with 18,214 applications (approximately 47.22%).
- **Loan term mix:** 28,237 loans have a 36-month term (73.20%); 10,339 have a 60-month term (26.80%).
- **Home ownership:** RENT is the most common category (18,439; 47.80%), followed by MORTGAGE (17,198; 44.59%).
- **Employment length:** The largest employment-length category is 10+ years, with 8,870 records (approximately 22.99%).
- **Status comparisons:** Charged Off loans have a higher average interest rate and average DTI than Fully Paid loans in this dataset. Further segmented analysis is needed before drawing causal conclusions.

## Recommendations to Improve

1. **Investigate charged-off loans in more detail.** Calculate the charged-off rate within each grade, sub-grade, DTI band, interest-rate band, loan term, purpose, and state. Segment-level rates will be more informative than total counts alone.
2. **Separate Current from Fully Paid.** Report these as distinct outcomes so that loans still in progress are not presented as completed successes.
3. **Review concentration by purpose and geography.** Debt consolidation and California account for the largest application volumes. Compare their charged-off rates and funded amounts with the rest of the portfolio before making lending-policy decisions.
4. **Add a consistent reporting cutoff.** Align MTD and PMTD comparisons to the same number of elapsed days, or compare complete months, to avoid misleading month-over-month conclusions.
5. **Improve data-quality handling.** Track the 1,433 missing `emp_title` values and retain an explicit “Unknown” category where employer-level analysis is required.
6. **Add recovery and outstanding-balance measures.** These would support a more complete view of credit losses and repayment performance. Do not use funded amount minus recorded payments as a definitive loss measure without those fields.
7. **Document data provenance and definitions.** Include the source URL, currency, date conventions, and field definitions so that the analysis is easier to reproduce and audit.

## Conclusion

This Excel project provides a structured view of a 38,576-record loan portfolio through summary KPIs, PivotTables, calculated loan classifications, and dashboard visuals. It shows the portfolio's lending scale, recorded payments, status mix, monthly application trend, and concentration across borrower and loan characteristics.

The main areas for follow-up are the 13.82% Charged Off share, the treatment of Current loans in the Good Loan category, and concentration in debt-consolidation applications and selected states. The findings are descriptive and should be used to guide deeper segmentation—not as proof of risk causation or as a standalone lending decision model.

## How to Download and Use the Project

1. Open the GitHub repository containing this project.
2. Select **Code → Download ZIP**, then extract the downloaded folder. Alternatively, clone the repository with Git if you have its URL.
3. Open `Financial_Loan_Analysis.xlsx` in Microsoft Excel Desktop.
4. Review `Raw_financial_loan` for the loan-level data and `KPIs` for the PivotTables and calculations.
5. Open `Summary` and `Overview` to explore the dashboard visuals and available filters.
6. Use Excel's **Data → Refresh All** after changing the source data, then confirm that PivotTables, formulas, and charts have updated correctly.
7. Keep the original column names unchanged unless you also update the related formulas and PivotTables.

Microsoft Excel Desktop is recommended because the workbook uses Excel PivotTables, PivotCharts, formulas, and slicer controls. Compatibility may vary in other spreadsheet applications.

## About Me

I am a BBA student and aspiring Data Analyst, currently building practical skills in Excel, SQL, Python, Power BI, and statistics. I enjoy working with real-world datasets, finding patterns in business data, and communicating insights through clear analysis and dashboards. This project demonstrates my Excel-based data analysis, KPI development, PivotTable reporting, and technical documentation practice.

