# 🏦 Bank Loan Analysis Dashboard | Excel

![Tool](https://img.shields.io/badge/Tool-Microsoft%20Excel-217346?logo=microsoftexcel&logoColor=white)
![Focus](https://img.shields.io/badge/Focus-Credit%20Risk%20%26%20Loan%20Performance-1f4e79)
![Records](https://img.shields.io/badge/Records-38%2C576%20loans-informational)

> An interactive Excel dashboard that turns 38,576 loan records into a clear view of lending performance, borrower behavior, and credit risk.
<p align="center">
  <img src="https://user67151.na.imgto.link/public/20261205/39db8a8679c2419775740d07-bank-report-overview.avif" width="400">
  <img src="https://user67151.na.imgto.link/public/20261205/3d9373f55236aeb4c111eb6e-bank-report-summary.avif" width="400">
</p>

---

## 📌 Introduction

Banks make money by lending, and they lose money when borrowers stop paying. Knowing **how much is being lent, to whom, at what price, and how often it goes wrong** is the foundation of healthy lending decisions.

This project analyzes a full year (January to December 2021) of loan applications for a U.S. lender. I built an interactive two-page Excel dashboard that tracks the bank's key lending KPIs, compares **good loans** with **bad loans**, and breaks the portfolio down by month, state, loan term, employment length, loan purpose, and home ownership.

**Why it matters:** The dashboard gives a loan manager or risk team a single place to monitor growth, spot risky segments early, and decide where to tighten or expand lending.

---

## 📂 Dataset File

| Item | Details |
|---|---|
| **File** | [`Financial_Loan_Analysis.xlsx`](Financial_Loan_Analysis.xlsx) |
| **Location** | Included in this repository |

The workbook contains four sheets:

| Sheet | Purpose |
|---|---|
| `Raw_financial_loan` | The raw loan-level data (38,576 rows × 25 columns), stored as an Excel Table |
| `KPIs` | All pivot tables and chart sources that feed the dashboards |
| `Summary` | Dashboard 1: headline KPIs, MTD/MoM trends, and good vs. bad loan comparison |
| `Overview` | Dashboard 2: loan applications by month, state, term, employment length, purpose, and home ownership |

---

## ❓ Question To Solve

**Primary question:** *How healthy is the bank's loan portfolio, and where are the biggest risks and opportunities?*

To answer it, the project works through these supporting questions:

- How many loans were applied for, funded, and repaid, and is the business growing month over month?
- What share of loans are **good** (Fully Paid or Current) versus **bad** (Charged Off)?
- How much money was lent versus how much has come back?
- How do interest rate and debt-to-income (DTI) ratio differ between good and bad loans?
- Which states, loan purposes, loan terms, and borrower groups drive the most applications?

---

## 🛠️ Skills Used or Tools Used

**Tool:** Microsoft Excel

**Skills demonstrated:**

- **Pivot Tables and Pivot Charts** for aggregating 38K+ records
- **Calculated columns** using `IF` / `OR` logic to classify loans as Good or Bad
- **`GETPIVOTDATA`** formulas to calculate Month-to-Date (MTD), Previous MTD (PMTD), and Month-over-Month (MoM) change
- **Slicers** (Grade and Purpose) that filter both dashboard pages at once
- **Data visualization:** doughnut charts, line chart, bar charts, treemaps, and a filled map chart
- **Dashboard design and data storytelling** with navigation buttons between pages
- **Credit risk and financial KPI analysis**

---

## 🗃️ Dataset Contains

**38,576 loan records**, one row per loan, covering applications issued between **1 Jan 2021 and 12 Dec 2021**. The dataset has **25 columns**:

| Category | Columns |
|---|---|
| **Loan identifiers** | `id`, `member_id` |
| **Loan terms** | `loan_amount`, `term` (36 or 60 months), `int_rate`, `installment`, `grade`, `sub_grade`, `purpose` |
| **Loan outcome** | `loan_status` (Fully Paid, Current, Charged Off), `total_payment`, `Column1` (calculated Good/Bad flag) |
| **Borrower profile** | `address_state`, `home_ownership`, `emp_length`, `emp_title`, `annual_income`, `dti`, `total_acc`, `verification_status`, `application_type` |
| **Dates** | `issue_date`, `last_payment_date`, `next_payment_date`, `last_credit_pull_date` |

**Data notes**

- **Good Loan** = `Fully Paid` or `Current`. **Bad Loan** = `Charged Off`.
- `Current` loans are still being repaid, so their outcome is not final. They are grouped with good loans, which slightly flatters the bad-loan rate.
- `emp_title` is missing for 1,438 records (3.7%). It is not used in the KPIs.
- All records are `INDIVIDUAL` applications, so application type is not used as a segment.
- Several date columns do not follow a consistent timeline (for example, a credit pull date earlier than the issue date). For this reason, **only `issue_date` is used for time analysis**.

---

## 📊 KPI Headline

### Core KPIs

| KPI | How it is calculated | Total (2021) | Dec (MTD) | MoM change |
|---|---|---|---|---|
| **Total Loan Applications** | Count of `id` | **38,576** | 4,314 | ▲ 6.9% |
| **Total Funded Amount** | Sum of `loan_amount` | **$435.76M** | $54.0M | ▲ 13.0% |
| **Total Amount Received** | Sum of `total_payment` | **$473.07M** | $58.1M | ▲ 15.8% |
| **Average Interest Rate** | Average of `int_rate` | **12.05%** | 12.36% | ▲ 3.5% |
| **Average DTI** | Average of `dti` | **13.33%** | 13.67% | ▲ 2.7% |

*MTD = Month-to-Date (December). MoM = December compared with November (PMTD). Interest rate and DTI changes are relative changes, not percentage-point changes.*

### Good Loan vs. Bad Loan KPIs
<p align="left">
  <img src="https://user67151.na.imgto.link/public/20261205/8ba8a6812ea7f40c67859cb2-screenshot-2026-12-05-183902.avif" alt="Bank Loan KPI Summary" width="450">
</p>

| Metric | ✅ Good Loan | ❌ Bad Loan |
|---|---|---|
| **Share of applications** | **86.18%** | **13.82%** |
| Total applications | 33,243 | 5,333 |
| Total funded amount | $370.22M | $65.53M |
| Total amount received | $435.79M | $37.28M |
| Average interest rate | 11.76% | 13.88% |
| Average DTI | 13.22% | 14.00% |

### 📊 Portfolio Growth & Time-Series KPIs

#### 1. Month-to-Date (MTD) Measures 
Captures current-month lending activity through the end of the year (December), tracking applications, funded capital, collections, interest rates, and DTI.

<p align="left">
  <img src="https://user67151.na.imgto.link/public/20261205/bbd174dc06adec31fe013e75-mtd.avif" alt="MTD Measures" width="750">
</p>

#### 2. Previous Month-to-Date (PMTD) Measures 
Serves as the prior-month baseline (November) across the full Jan–Dec reporting cycle for direct month-over-month benchmarking.

<p align="left">
  <img src="https://user67151.na.imgto.link/public/20261205/6476e893fb83530a331b4c90-ptmd.avif" alt="PMTD Measures" width="750">
</p>

#### 3. Month-over-Month (MoM) Growth Measures
Measures the percentage change between November (PMTD) and December (MTD) to evaluate portfolio momentum.
* **Formula Used:** `MoM % = (MTD - PMTD) / PMTD`

<p align="left">
  <img src="https://user67151.na.imgto.link/public/20261205/26e999bef912e77279c70a46-mom.avif" alt="MoM Measures" width="750">
</p>

---

## 🔍 Analysis

**Approach and process**

1. **Prepared the data.** Loaded the raw loan data into an Excel Table so every pivot table and formula updates automatically.
2. **Classified loans.** Added a calculated column that tags each loan as *Good* (Fully Paid or Current) or *Bad* (Charged Off).
3. **Built the KPI layer.** Created pivot tables for the five headline KPIs and for the Good vs. Bad comparison.
4. **Measured growth.** Used `GETPIVOTDATA` to compute MTD, PMTD, and MoM change for every KPI.
5. **Segmented the portfolio.** Built pivot tables by loan status, month, state, term, employment length, purpose, and home ownership.
6. **Visualized and connected.** Turned the pivots into charts and assembled two dashboard pages with Grade and Purpose slicers for interactive filtering.

**Dashboard pages**

| Page | What it shows |
|---|---|
| **Summary** | Headline KPIs with MTD and MoM, a Good vs. Bad loan split, and loan status breakdowns for applications, funded amount, amount received, interest rate, and DTI |
| **Overview** | Applications by month (line), state (map), term (doughnut), employment length (bar), purpose (treemap), and home ownership (treemap) |

---

## 💡 Every KPI Depth Explained and Insights
<p align="center">
  <img src="https://user67151.na.imgto.link/public/20261205/cbdb492d0feaae4aacb49306-screenshot-2026-12-05-183045.avif" alt="Bank Loan KPI Summary" width="850">
</p>

### 1. Total Loan Applications: 38,576
**What it means:** The number of loans issued in 2021, a direct measure of business volume.
- December alone brought in **4,314 applications**, up **6.9%** from November's 4,035.
- Volume grew almost every month, from **2,332 in January to 4,314 in December (+85%)**. February was the only dip.
- **Q4 (Oct to Dec) contributed 31.5%** of the whole year's applications, so demand is accelerating into year-end.

### 2. Total Funded Amount: $435.76M
**What it means:** The total money the bank lent out.
- December funded **$54.0M**, up **13.0%** from November, which is growing about **twice as fast as application count**. Customers are borrowing larger amounts per loan.
- The average loan is about **$11,300**, with loans ranging from $500 to $35,000.
- Good loans account for **$370.2M (85%)** of the money lent; bad loans account for **$65.5M (15%)**.

### 3. Total Amount Received: $473.07M
**What it means:** The total money collected from borrowers, including principal and interest.
- The bank has collected **$37.3M more than it lent** (about 8.6% above funded amount). This is a gross collection ratio, not net profit, since it excludes operating costs and loss provisions.
- December collections of **$58.1M grew 15.8% MoM**, outpacing funding growth (13.0%), which is a healthy sign for cash flow.
- **Bad loans are the leak:** the bank funded $65.5M of loans that were charged off but recovered only **$37.3M (about 57%)**, a shortfall of roughly **$28.2M**.

### 4. Average Interest Rate: 12.05%
**What it means:** The average price borrowers pay for credit.
- December's average rose to **12.36%** (up 3.5% relative to November, about +0.4 percentage points).
- **Bad loans carry higher rates (13.88%) than good loans (11.76%)**, so riskier borrowers are being charged more. This is the right direction for risk-based pricing.
- By loan status, fully paid loans average **11.64%**, charged-off **13.88%**, and current loans **15.10%**. Current loans, which are likely more recent, are priced noticeably higher.

### 5. Average DTI: 13.33%
**What it means:** DTI (debt-to-income) shows how much of a borrower's income already goes to debt payments. Higher DTI means higher repayment strain.
- December's DTI rose to **13.67%** (up 2.7% MoM).
- **Charged-off borrowers had higher DTI (14.00%)** than fully paid borrowers (13.17%). The gap is small, so DTI alone is a weak predictor and should be combined with other signals.
- **Current loans show the highest DTI (14.72%)**, which is worth watching as those loans mature.

### 6. Good Loan vs. Bad Loan: 86.18% vs. 13.82%
**What it means:** The portfolio's overall quality at a glance.
- **About 6 in 7 loans are performing well.** The 13.82% bad-loan rate is the central risk figure to manage.
- Bad loans are not just fewer, they are costlier per loan: they collect far less than they lend, while good loans return about **18% more than funded**.

### 7. Portfolio Mix (Overview Dashboard)

<table>
  <tr>
    <td align="center"><b>Employer Span</b><br><img src="https://user67151.na.imgto.link/public/20261205/7454ced29742ca4ce53699eb-employer.avif" width="420"></td>
    <td align="center"><b>Home Ownership Status</b><br><img src="https://user67151.na.imgto.link/public/20261205/88d950c54b0d129df9a183eb-home.avif" width="420"></td>
  </tr>
  <tr>
    <td align="center"><b>Loan Purpose</b><br><img src="https://user67151.na.imgto.link/public/20261205/ebc4f4fde099e99c838f7486-purpose.avif" width="420"></td>
    <td align="center"><b>Loans by State</b><br><img src="https://user67151.na.imgto.link/public/20261205/dbd8840cc753d32bcb330a72-state.avif" width="420"></td>
  </tr>
  <tr>
    <td colspan="2" align="center"><b>Loan Term Breakdown</b><br><img src="https://user67151.na.imgto.link/public/20261205/d694cb18a8a2671d4e452de6-term.avif" width="420"></td>
  </tr>
</table>

| Dimension | What the data shows |
|---|---|
| **By Term** | **36-month loans make up 73.2%** (28,237) and 60-month loans 26.8% (10,339) |
| **By Purpose** | **Debt consolidation is the clear leader at 47.2%** (18,214 loans), followed by credit card (13.0%), other (9.9%), and home improvement (7.5%). Renewable energy is the smallest at 94 loans |
| **By State** | **California leads with 6,894 loans (17.9%)**, followed by NY (3,701), FL (2,773), TX (2,664), and NJ (1,822). These top 5 states hold **46.3%** of all loans |
| **By Employment Length** | **10+ years is the largest group at 8,870 (23.0%)**, followed by under 1 year (4,575) and 2 years (4,382) |
| **By Home Ownership** | **Renters (47.8%) and mortgage holders (44.6%)** dominate; homeowners with no mortgage are only 7.4% |

### 8. Risk Deep Dive: Charged-Off Rate by Segment
*The overall charged-off rate is 13.8%. These rates show where risk concentrates.*

| Segment | Lowest-risk group | Highest-risk group |
|---|---|---|
| **Credit grade** | **Grade A: 5.7%** | **Grade G: 31.3%** (rises steadily from A to G) |
| **Loan term** | **36 months: 10.7%** | **60 months: 22.3%** (double) |
| **Loan purpose** | **Wedding: 9.3%**, Major purchase: 9.8%, Credit card: 10.2% | **Small business: 25.6%**, Renewable energy: 18.1% |
| **Large states** | **TX: 11.3%**, PA: 11.4% | **FL: 17.3%**, CA: 15.3% |

---

## 🎯 Key Insights

1. **The business is growing fast.** Applications rose 85% from January to December, and December funding is up 13.0% MoM.
2. **Portfolio quality is solid but not risk-free.** 86.18% of loans are good, but the 13.82% charged-off rate drags down returns.
3. **Bad loans destroy value.** The bank recovered only about 57 cents per dollar on charged-off loans, a shortfall of about $28.2M.
4. **Risk-based pricing is working directionally.** Bad loans carry higher rates (13.88% vs. 11.76%), and rates rise from about 7% for Grade A to about 21% for Grade G.
5. **Credit grade and term are the strongest risk signals.** Charge-offs climb from 5.7% (Grade A) to 31.3% (Grade G), and 60-month loans default at **twice the rate** of 36-month loans.
6. **Small business loans are the problem purpose.** At 25.6%, they have the highest charge-off rate, and they are the only purpose where the bank collected less than it lent.
7. **Debt consolidation dominates.** Nearly half of all loans (47.2%) fund debt consolidation, and together with credit card refinancing, this is **60%** of the book.
8. **Lending is geographically concentrated.** Five states hold 46.3% of loans, and Florida combines large volume with the highest charge-off rate among them.
9. **Rates and DTI are creeping up.** Both rose in December, so riskier borrowers may be entering the pipeline as volume scales.

---

## ✅ Recommendations to Improve

1. **Tighten lending on 60-month loans and Grades E to G.** These segments carry charge-off rates of 22% to 31%. Options include lower loan caps, stricter income checks, or higher pricing for these groups.
2. **Rework the small business loan policy.** With a 25.6% charge-off rate and negative net collections, consider collateral requirements, smaller limits, or additional underwriting for this purpose.
3. **Set a DTI guardrail and monitor it monthly.** DTI and interest rate both rose in December while volume grew. Add an alert when average DTI for new loans crosses a threshold (for example, above 14%).
4. **Strengthen collections and recovery.** Recovering only about 57% on charged-off loans leaves roughly $28M uncollected. Earlier outreach and repayment plans could recover a meaningful share.
5. **Diversify beyond debt consolidation and the top 5 states.** Grow lower-risk purposes (credit card, wedding, major purchase, car) and under-penetrated states to reduce concentration risk.
6. **Apply state-specific risk policies.** Florida's charge-off rate (17.3%) is much higher than Texas (11.3%) or Pennsylvania (11.4%). Tailor approval criteria by state.
7. **Review the income verification process.** Verified loans show a *higher* charged-off rate (15.7%) than not-verified loans (12.2%). This is likely because verified loans are larger (about $16.0K vs. $8.5K on average) and priced higher, so verification should be reviewed alongside loan size and grade.
8. **Prepare for continued growth.** With Q4 volume surging, make sure underwriting, servicing, and collections capacity scale with demand.
9. **Improve data quality.** Track final outcomes for `Current` loans, and fix inconsistent date fields so repayment-timing and delinquency analysis becomes possible.

---

## 🏁 Conclusion

This project shows a lender in **strong growth mode**. Applications, funding, and collections are all rising, and **86% of loans are performing well**. The main concerns are the **13.82% of loans that are charged off**, a **$28M recovery shortfall**, and a mix that leans heavily on **long-term, lower-grade, small business, and debt-consolidation loans** concentrated in a handful of states.

By focusing on the segments that carry the most risk (60-month terms, Grades E to G, small business purpose) and by monitoring DTI and interest rate trends, the bank can protect its returns while continuing to grow. The interactive dashboard makes this monitoring easy to repeat as new data arrives.

---

## ⬇️ How to Download and Use Project

### Requirements
- **Microsoft Excel for desktop** (Excel 2016 or later, or Microsoft 365). The map and treemap charts need Excel 2016+, and slicers need Excel 2010+.
- ⚠️ Excel Online, Google Sheets, and LibreOffice may not display the map charts, treemaps, or slicers correctly.

### Steps
1. **Download the project**
   - Click the green **Code** button on this repository, then choose **Download ZIP**, and unzip it, **or**
   - Clone it with Git:
     ```bash
     git clone https://github.com/<your-username>/<your-repo-name>.git
     ```
2. **Open** `Financial_Loan_Analysis.xlsx` in Excel. If prompted, click **Enable Editing**.
3. **Explore the dashboards**
   - Start on the **Summary** sheet for headline KPIs and the Good vs. Bad loan comparison.
   - Move to the **Overview** sheet for the breakdowns by month, state, term, employment length, purpose, and home ownership.
   - Use the navigation buttons on each dashboard to jump between pages.
4. **Filter interactively.** Click the **Grade** and **Purpose** slicers to filter the dashboards. Hold `Ctrl` to select multiple values, and click the clear-filter icon to reset.
5. **Inspect the logic.**
   - **`KPIs` sheet:** pivot tables and `GETPIVOTDATA` formulas behind every number.
   - **`Raw_financial_loan` sheet:** the source data and the Good/Bad loan calculated column.
6. **Refresh with new data.** Paste new rows into the Raw data table, then go to **Data → Refresh All** to update all pivots and charts.

### Repository structure
```
├── Financial_Loan_Analysis.xlsx   # Dataset, pivot tables, and dashboards
├── images/                        # Dashboard screenshots
└── README.md                      # Project documentation
```

---

## 👋 About Me

Hi, I'm **[Your Name]**, an aspiring **Data Analyst** passionate about turning raw data into clear, decision-ready insights.

- 🎓 **Background:** _[Your degree / certification / current role]_
- 🛠️ **Skills:** Excel, _[SQL, Python, Power BI, Tableau, etc.]_
- 💼 **Interests:** _[Finance analytics, business intelligence, dashboarding, etc.]_
- 🎯 **Currently:** _[Looking for a Data Analyst role / learning X / building Y]_

**Let's connect**

- 💼 LinkedIn: _[your-linkedin-url]_
- 🐙 GitHub: _[your-github-url]_
- 📧 Email: _[your-email]_

⭐ *If you found this project helpful, please consider giving the repository a star!*
