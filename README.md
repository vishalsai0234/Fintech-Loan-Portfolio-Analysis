# Fintech Loan Portfolio Analysis | Power BI

An interactive Power BI dashboard that analyzes a **simulated 10,000-loan portfolio** in the style of an Indian NBFC such as Bajaj Finance. It tracks disbursement, interest income and credit risk (NPA and overdue loans) across products, states and credit bands.

> **Note:** This is an independent educational project and is not affiliated with Bajaj Finance. The data is simulated (see [Dataset](#-dataset)).

## 📸 Dashboard Preview

### Overview
<img src="Dashboard_Screenshots/Overview.png" alt="Overview Dashboard" width="700">

### Risk Analysis
<img src="Dashboard_Screenshots/Risk_Analysis.png" alt="Risk Analysis Dashboard" width="700">

### Monthly Loan Disbursement Trend
<img src="Dashboard_Screenshots/Monthly_Loan_Disbursement_Trend.png" alt="Monthly Loan Disbursement Trend" width="700">

## 🎯 Project Objectives
- Analyze overall loan portfolio performance.
- Monitor Non-Performing Assets (NPA) and overdue loans.
- Identify credit risk across different credit bands.
- Compare loan performance across products and states.
- Track key financial indicators through interactive dashboards.

## 🛠️ Tools & Technologies
- **Power BI**: dashboard development and data visualization
- **Power Query**: data validation and transformation
- **DAX**: calculated measures and KPI development

## 📂 Dataset

The dataset (`Dataset/loan_dataset.csv`) is **simulated**, because real loan-level data from lenders is confidential. It contains **10,000 loans issued between 2021 and 2024** across 6 products and 12 Indian states. Patterns were built in to behave realistically, for example lower credit scores receive higher interest rates and have a higher chance of default.

| Column | Description |
|---|---|
| Loan_ID | Unique loan identifier |
| Issue_Date | Date the loan was disbursed |
| State | Borrower's state (12 states) |
| Product | Personal, Business, Two-Wheeler, Consumer Durable, Home or Gold Loan |
| Loan_Amount | Amount disbursed (₹) |
| Tenure_Months | Loan tenure in months |
| Interest_Rate | Annual interest rate (%) |
| Credit_Score | Borrower credit score (300–900) |
| Age, Annual_Income, Employment_Type | Borrower profile |
| Channel | Branch, Online or Partner/Dealer |
| Loan_Status | Active, Closed, Overdue or NPA |
| Is_NPA | 1 if the loan is an NPA, otherwise 0 |

## 🔧 Data Preparation (Power Query)
1. Imported the CSV and set the correct data types.
2. Checked for nulls and duplicate `Loan_ID` values.
3. Added **Credit_Band** (Poor below 600, Fair 600–699, Good 700–799, Excellent 800+).
4. Added **Credit_Band_Order** for sorting and **Age_Group** (21-29, 30-39, 40-49, 50-99).

## 🧮 Data Model & DAX
- A **Calendar** table (`CALENDAR`) is marked as the date table and related to `Issue_Date` (one-to-many).
- All measures are kept in a separate `_Measures` table.

| Measure | Logic |
|---|---|
| Total Loans | `COUNTROWS(Loans)` |
| Disbursed (Cr) | `DIVIDE(SUM(Loans[Loan_Amount]), 10000000)` |
| NPA % | `DIVIDE(SUM(Loans[Is_NPA]), COUNTROWS(Loans), 0)` |
| NPA Amount | `CALCULATE([Disbursed Amount], Loans[Loan_Status] = "NPA")` |
| Overdue % | `DIVIDE(CALCULATE(COUNTROWS(Loans), Loans[Loan_Status] = "Overdue"), COUNTROWS(Loans), 0)` |
| Avg Interest Rate | `AVERAGE(Loans[Interest_Rate]) / 100` |
| Avg Credit Score | `AVERAGE(Loans[Credit_Score])` |

## 📊 Dashboard Features

### 1. Overview Dashboard
- KPI cards: Total Loans, Disbursed (Cr), NPA %, Avg Interest Rate, Avg Credit Score.
- State-wise risk table with colour scale on NPA %.
- Loan status donut and disbursement by product.
- Slicers for Year, Product, State and Channel.
- Monthly disbursement trend by year (see `Dashboard_Screenshots/Disbursed_Amount_by_Month_and_Year.png`).

### 2. Risk Analysis Dashboard
- KPI cards: NPA %, NPA Amount, Overdue %, Avg Credit Score.
- NPA % by state, credit band and product.
- The same four slicers, synced across both pages.

## 💡 Key Insights
*(From simulated data, so these show how the dashboard works, not real company performance.)*
- Portfolio of **10,000 loans** and **₹764.27 Cr** disbursed at an average rate of **14.90%**.
- Overall **NPA is 1.30%** and **overdue loans are 3.02%**.
- **West Bengal** has the highest NPA (2.02%) and **Gujarat** the lowest (0.82%).
- **Home Loan** has the largest disbursement; **Two-Wheeler** loans have the lowest NPA (0.88%).
- The Poor credit band has only about 500 loans, so its NPA % is noisy and reads slightly below Fair. Overdue % rises steadily as credit quality falls.

## 📁 Project Structure

```text
Fintech-Loan-Portfolio-Analysis/
│
├── README.md
│
├── Dashboard/
│   └── PowerBI_Fintech_Dashboard.pbix
│
├── Dashboard_Screenshots/
│   ├── Overview.png
│   ├── Risk_Analysis.png
│   └── Monthly_Loan_Disbursement_Trend.png
│
├── Dataset/
│   └── simulated_bajaj_style_loan_dataset.csv
│
└── PowerBI_Fintech_Dashboard.pptx
```

## 🚀 How to Use
1. Clone or download this repository.
2. Open the `Dashboard` folder and open the `.pbix` file in **Microsoft Power BI Desktop**.
3. If Power BI asks for the data source, point it to `Dataset/loan_dataset.csv`.
4. Explore the dashboards using the slicers and by clicking on charts to cross-filter.

## 🔭 Future Improvements
- Add a Customer page (age group, employment type, channel mix).
- Add drill-through to loan-level details and page navigation buttons.
- Connect to a live SQL source with scheduled refresh.

## 💼 Key Skills Demonstrated
Power BI | Power Query | DAX | Data Cleaning | Data Modelling | Data Visualization | Financial Analysis | Dashboard Development

## ⚠️ Disclaimer
This project is developed for educational and portfolio demonstration purposes. The data is simulated, and the analysis is intended to demonstrate data analytics and visualization skills. It should not be considered financial or investment advice.
