# Fintech Loan Portfolio Analysis | Power BI

An interactive Power BI dashboard that analyzes a **simulated 10,000-loan portfolio** in the style of an Indian NBFC such as Bajaj Finance. It tracks loan disbursement, interest income, and credit risk (NPA and overdue loans) across products, states, and credit bands.

> **Note:** This is an independent educational project and is not affiliated with Bajaj Finance. The dataset is simulated (see [Dataset](#-dataset)).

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
- **Power BI**: Dashboard development and data visualization
- **Power Query**: Data cleaning, validation, and transformation
- **DAX**: Calculated measures and KPI development

## 📂 Dataset

The dataset (`Dataset/simulated_bajaj_style_loan_dataset.csv`) is **simulated**, as real loan-level data from financial institutions is confidential. It contains **10,000 loans issued between 2021 and 2024**, covering 6 loan products and 12 Indian states.

The dataset incorporates realistic patterns, such as lower credit scores being associated with higher interest rates and a greater probability of default.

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
1. Imported the CSV dataset and assigned appropriate data types.
2. Checked for null values and duplicate `Loan_ID` records.
3. Created **Credit_Band** (Poor below 600, Fair 600–699, Good 700–799, Excellent 800+).
4. Created **Credit_Band_Order** for sorting and **Age_Group** (21-29, 30-39, 40-49, 50-99).

## 🧮 Data Model & DAX
- Created a **Calendar** table using `CALENDAR`, marked it as the date table, and established a one-to-many relationship with `Issue_Date`.
- Organized all analytical measures in a separate `_Measures` table.

| Measure | Logic |
|---|---|
| Total Loans | `COUNTROWS(Loans)` |
| Disbursed (Cr) | `DIVIDE(SUM(Loans[Loan_Amount]), 10000000)` |
| NPA % | `DIVIDE(SUM(Loans[Is_NPA]), COUNTROWS(Loans), 0)` |
| NPA Amount (Cr) | `CALCULATE([Disbursed (Cr)], Loans[Loan_Status] = "NPA")` |
| Overdue % | `DIVIDE(CALCULATE(COUNTROWS(Loans), Loans[Loan_Status] = "Overdue"), COUNTROWS(Loans), 0)` |
| Avg Interest Rate | `AVERAGE(Loans[Interest_Rate]) / 100` |
| Avg Credit Score | `AVERAGE(Loans[Credit_Score])` |

**Note:** NPA % and Overdue % represent the proportion of loans by count, rather than by disbursed amount.

## 📊 Dashboard Features

### 1. Overview Dashboard
- KPI cards: Total Loans, Disbursed (Cr), NPA %, Avg Interest Rate, and Avg Credit Score.
- State-wise risk table with conditional colour formatting on NPA %.
- Loan status distribution using a donut chart and disbursement by product.
- Interactive slicers for Year, Product, State, and Channel.
- Monthly disbursement trends with year-wise comparison.

### 2. Risk Analysis Dashboard
- KPI cards: NPA %, NPA Amount, Overdue %, and Avg Credit Score.
- NPA % analysis by state, credit band, and product.
- The same four slicers, synchronized across both dashboard pages.

## 💡 Key Insights

*(Based on simulated data; these findings demonstrate the dashboard's analytical capabilities and do not represent actual company performance.)*

- Analyzed a portfolio of **10,000 loans** with **₹764.27 Cr** in total disbursements and an average interest rate of **14.90%**.
- Identified an overall **NPA rate of 1.30%** and an **overdue loan rate of 3.02%**.
- **West Bengal** recorded the highest NPA rate (2.02%), while **Gujarat** recorded the lowest (0.82%).
- **Home Loans** accounted for the largest disbursement, while **Two-Wheeler Loans** recorded the lowest NPA rate (0.88%).
- The Poor credit band contains approximately 500 loans, resulting in a smaller sample size. Its NPA rate is slightly below the Fair band, while overdue rates increase consistently as credit quality declines.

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
└── PowerBI_Fintech_Dashboard.pdf
```

## 🚀 How to Use
1. Clone or download this repository.
2. Navigate to the `Dashboard` folder and open the `.pbix` file using **Microsoft Power BI Desktop**.
3. If Power BI prompts for the data source, point it to `Dataset/simulated_bajaj_style_loan_dataset.csv`.
4. Explore the dashboards using interactive slicers, filters, and chart interactions.

## 🔭 Future Improvements
- Add a Customer Analysis page covering age groups, employment types, and channel distribution.
- Implement drill-through functionality for loan-level details and add page navigation buttons.
- Integrate a live SQL data source with scheduled refresh capabilities.

## 💼 Key Skills Demonstrated
Power BI | Power Query | DAX | Data Cleaning | Data Modelling | Data Visualization | Financial Analysis | Dashboard Development

## ⚠️ Disclaimer
This project is developed for educational and portfolio demonstration purposes. The dataset is simulated, and the analysis is intended to demonstrate data analytics and visualization skills. It should not be considered financial or investment advice.
