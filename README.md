# 💳 FinSight | Finance Transactions Analytics in Power BI

![Overview Dashboard](Images/Dashboard.png)

> An end-to-end Power BI project for a banking/finance scenario: data cleaning in Power Query, a star-schema model, DAX time-intelligence measures, a dynamic metric switcher, and a drill-through page for transaction-level detail.

**Tools:** Power BI Desktop · Power Query · DAX · Data Modeling

---

## 📌 Business Problem

A banking partner wants one dashboard to monitor transactions, customers and risk. Leadership needs to answer:

- How much money is moving, and how does it compare with the previous year?
- Which months, states, customer segments and transaction types drive the value?
- How reliable are transactions (success vs. failed vs. pending)?
- How much revenue comes from fees, and how much tax is collected on them?

**Goal:** Build an interactive two-page report. Page 1 is an executive overview with KPIs and charts. Page 2 is a drill-through grid showing the records behind every number.

---

## 📊 About the Data

Two related tables from a sample finance dataset (not real bank data):

| Table | Type | Rows | Columns | Notes |
|---|---|---|---|---|
| Finance Transactions | Fact | ~50K | 15 | Transaction ID, date, account, customer, type, channel, merchant category, amount, fee, tax, currency, status, fraud flag, risk score, reference number |
| Customers | Dimension | 5,000 | 11 | Customer ID, name, gender, date of birth, city, state, occupation, segment (Retail / Premium / SME / Corporate / Wealth), annual income, join date |

### 🧹 Data Cleaning (Power Query)
- Checked data types on every column
- Used **column quality / distribution / profile** to find problems
- **Removed duplicate Transaction IDs** so the primary key is truly unique (count = distinct = unique)
- Found **~2% null `Fee Amount`** values and replaced them with the column average (₹14.52), after considering the alternatives (zero, filter out, or ask the business)
- Merged first and last name into a single **Customer Name** column
- Validated that `Customer ID` is unique in the Customers table (primary key)

### 🗂️ Data Model

```mermaid
erDiagram
    CUSTOMERS ||--o{ TRANSACTIONS : "Customer ID (1 to many)"
    CALENDAR  ||--o{ TRANSACTIONS : "Date (1 to many)"
    CUSTOMERS {
        string Customer_ID PK
        string Customer_Name
        string Gender
        string State
        string Occupation
        string Segment
    }
    TRANSACTIONS {
        string Transaction_ID PK
        date   Transaction_Date
        string Customer_ID FK
        string Transaction_Type
        decimal Amount
        decimal Fee_Amount
        decimal Tax_Amount
        string Status
    }
    CALENDAR {
        date Date PK
        int  Year
        int  Month_Number
        string Month
    }
```

A dedicated **Calendar table** was created so time-intelligence functions (same period last year) work correctly without missing dates.

![Model View](Images/Model%20View.png)

---

## 🎯 KPIs (2023 view)

| Total Amount | Total Transactions | Avg Transaction Value | Total Fees | Total Tax |
|---|---|---|---|---|
| **₹137.07M** | **15.03K** | **₹9.12K** | **₹216.56K** | **₹38.98K** |

Each KPI has a year-over-year comparison card (see Limitations).

---

## ⚙️ Features & DAX

- **Dynamic Metric switcher:** a *field parameter* lets the user flip the monthly trend, state chart and titles between Total Amount, Fees, Tax and Transactions
- **Dynamic titles:** `SELECTEDVALUE` + `SWITCH` so the card title follows the selected metric
- **Year-over-year:** time intelligence on the Calendar table
- **Drill-through:** right-click any data point (a month, a state) to jump to the **Transactions** page filtered to just those records
- **Navigation buttons** between the two pages, plus slicers for Year, Occupation and Category

```DAX
Total Amount        = SUM ( Transactions[Amount] )
Total Transactions  = COUNT ( Transactions[Transaction_ID] )
Avg Transaction     = DIVIDE ( [Total Amount], [Total Transactions] )

Previous Year Amount =
    CALCULATE ( [Total Amount], SAMEPERIODLASTYEAR ( 'Calendar'[Date] ) )

YoY % =
    DIVIDE ( [Total Amount] - [Previous Year Amount], [Previous Year Amount] )
```
*(Column and table names shown are illustrative.)*

---

## 📈 Dashboard Pages

### Page 1: Overview Analysis
![Overview](Images/KPI.png)
![Overview](Images/BY Gender.png)
![Overview](Images/BY State.png)

| Question | Visual |
|---|---|
| Monthly trend | Area / line chart |
| Success vs. failed vs. pending | Donut |
| Which customer segment matters? | Horizontal bar |
| Top states | Horizontal bar |
| Amount, fees, tax and count by type | Matrix with conditional-format heat map |
| Gender split | Donut |

### Page 2: Transactions (drill-through)
![Transactions](Images/Transactions%20Data.png)

A detailed grid of every underlying record (ID, date, customer, type, status, segment, state, amount, fee, tax).

---

## 🔍 Key Insights (2023)

1. **Two transaction types dominate.** **Loan EMI (₹38.7M)** and **Transfer (₹36.5M)** make up about **55% of total value**, and also generate about 53% of fees.
2. **Retail is the core segment.** Retail customers bring in **₹74M (~54%)**, followed by Premium (₹25M) and SME (₹23M). Wealth is the smallest at ₹6M.
3. **Geography is concentrated.** Maharashtra (₹19.9M), Karnataka (₹16.3M) and Gujarat (₹15.0M) together contribute about **37%** of value.
4. **Reliability has room to improve.** **85.6%** of value succeeds, but **10.3% (₹14.2M) fails** and 4.0% is pending. That is a clear operational target.
5. **Fees are thin, and tax follows fees.** Fees are about **0.16% of transaction value**, and tax equals about **18% of fees**.
6. **Gender is balanced.** Female customers account for 51.1% of value and male for 48.9%.
7. **No strong seasonality.** Monthly value stays within roughly ₹10.5M to ₹12.3M, with a peak around May and a dip in October.

---

## 💡 Recommendations

- Focus retention and product offers on **Retail**, and look for growth levers in **Corporate** and **Wealth**
- Investigate the **~10% failure rate**, starting with high-value types like Loan EMI and Transfer, since failures there cost the most
- Review fee structure on Loan EMI and Transfer, which are the biggest fee earners
- Study the lower-performing states (Haryana, Delhi, Rajasthan) for expansion opportunities

---

## ⚠️ Limitations & Next Steps

**Limitations**
- Sample data, not real bank data, so some patterns are flatter than real life
- YoY cards show "--" when the selected year has no previous year in the data [update this once you check]
- The fraud flag and risk score columns exist in the data but are not yet analysed
- The date range and channel columns are not explored in this version

**Next Steps**
- Add a **fraud and risk** page using `Is Fraud` and `Risk Score`
- Add a channel analysis (ATM, branch, net banking)
- Segment customers by age and income
- Publish to Power BI Service with scheduled refresh

---

## 📂 Repository Contents

```
├── README.md
├── FinSight_Dashboard.pbix
├── data/
│   ├── Finance_Transactions.csv
│   └── Customers.csv
├── docs/
│   └── Business_Requirements.pdf
└── images/
    ├── overview-dashboard.png
    ├── transactions-page.png
    └── model-view.png
```

## 🙏 Acknowledgements
Built while following a Power BI finance-analytics tutorial. Dataset and business requirements provided with the course. All analysis wording and insights are my own.

## 👤 Author
**Adityaraj Thorat** · [LinkedIn](your-link) · [Email](your-email)
