# Telco Customer Churn Analysis

![Python](https://img.shields.io/badge/Python-3.11-blue)
![Pandas](https://img.shields.io/badge/Pandas-2.0-green)
![Seaborn](https://img.shields.io/badge/Seaborn-0.12-orange)
![Platform](https://img.shields.io/badge/Platform-Google%20Colab-orange)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen)

## Overview
This project analyses customer churn for a telecommunications company
using a dataset of 7,043 customers and 21 features. It identifies the
key drivers of churn, quantifies monthly revenue loss, segments customers
by risk level, and provides actionable business recommendations that a
retention team could act on immediately.

The analysis is structured around four business questions a real telecoms
company like Airtel, MTN, or Zamtel would ask.

---

## Business Questions Answered

### Section 1 — Business Performance
| # | Question |
|---|----------|
| Q1 | What is the overall churn rate? |
| Q2 | Which contract type has the highest churn? |
| Q3 | How does monthly revenue break down by contract type? |
| Q4 | Which internet service generates the most revenue? |

### Section 2 — Customer Behaviour
| # | Question |
|---|----------|
| Q5 | Do senior citizens churn more than younger customers? |
| Q6 | Does having a partner or dependants affect churn? |
| Q7 | Which internet service type is most associated with churn? |
| Q8 | How does tenure relate to churn? |

### Section 3 — Trend Analysis
| # | Question |
|---|----------|
| Q9  | How does churn rate change as tenure increases? |
| Q10 | At what monthly charge threshold do customers start leaving? |
| Q11 | Which customer group is at highest risk of churning? |
| Q12 | What does the overall risk profile look like? |

### Section 4 — Operational Efficiency
| # | Question |
|---|----------|
| Q13 | Which service combinations are most profitable? |
| Q14 | Are month-to-month customers costing more in churn losses? |
| Q15 | What is the estimated monthly revenue lost due to churn? |
| Q16 | What does the full customer value picture look like? |

---

## Key Findings

1. **Churn Rate** — 26.5% of customers have churned, representing
   significant recurring revenue loss.

2. **Contract Type is the Biggest Driver** — Month-to-month customers
   churn at roughly 3x the rate of two-year contract customers.

3. **The First 12 Months are Critical** — New customers churn at the
   highest rate. Churn drops sharply after the first year.

4. **Senior Citizens are High Risk** — Senior citizens churn at nearly
   double the rate of non-senior customers.

5. **Fiber Optic Concern** — Fiber optic internet generates strong
   revenue but carries the highest churn rate — a product satisfaction
   issue that needs investigation.

6. **Revenue Loss** — The company loses an estimated $1,669,570.20
   per year to churn. Month-to-month contracts account for the
   largest share.

7. **Critical Risk Segment** — A defined group of customers combining
   month-to-month contracts, short tenure, and fiber optic internet
   represent the highest churn risk and should be the first priority
   for any retention campaign.

---

## Sample Charts

### Overall Churn Rate
![Churn Rate](outputs/q1_churn_rate.png)

### Churn by Contract Type
![Contract Churn](outputs/q2_churn_by_contract.png)

### Tenure vs Churn Trend
![Tenure Trend](outputs/q9_tenure_trend.png)

### Risk Profile Heatmap
![Risk Heatmap](outputs/q12_risk_heatmap.png)

### Revenue Lost to Churn
![Revenue Loss](outputs/q15_revenue_loss_pie.png)

---

## Dataset

| Detail | Value |
|--------|-------|
| Source | [IBM Telco Customer Churn — Kaggle](https://www.kaggle.com/datasets/blastchar/telco-customer-churn) |
| Rows | 7,043 customers |
| Columns | 21 features |
| Target Column | `Churn` (Yes / No) |

**Key Columns Used:**

| Column | Description |
|--------|-------------|
| `customerID` | Unique customer identifier |
| `tenure` | Months the customer has been with the company |
| `Contract` | Contract type (Month-to-month, One year, Two year) |
| `MonthlyCharges` | Current monthly charge amount |
| `TotalCharges` | Total amount charged over customer lifetime |
| `InternetService` | Internet service type (DSL, Fiber optic, None) |
| `Churn` | Whether the customer left (Yes / No) |

---

## Data Cleaning Steps

| Issue | Fix Applied |
|-------|-------------|
| `TotalCharges` stored as text | Converted with `pd.to_numeric(errors='coerce')` |
| 11 missing `TotalCharges` | Filled with 0 (new customers, no charges yet) |
| `SeniorCitizen` stored as 0/1 | Converted to Yes/No for readability |
| No tenure grouping | Added `Tenure_Group` with `pd.cut()` |
| No charge grouping | Added `Charge_Band` with `pd.cut()` |
| Churn stored as text | Added `Churn_Numeric` (1/0) for correlation |

---

## Tools and Skills Used

| Tool / Skill | Where Used |
|---|---|
| `pandas` — `df.query()` | Filtering churned vs retained customers |
| `pandas` — `groupby()` | Revenue and churn aggregation |
| `pandas` — `pd.cut()` | Tenure and charge banding |
| `pandas` — `.apply()` | Risk scoring and bundle labelling |
| `pandas` — `pd.pivot_table()` | Churn heatmap data preparation |
| `matplotlib` | Bar, line, scatter, pie, dual-axis charts |
| `seaborn` | Heatmaps, distribution charts, styled bar charts |

---

## Project Structure

```
telco-churn-analysis/
├── notebooks/
│   └── analysis.ipynb        ← full analysis notebook (Google Colab)
├── outputs/
│   └── (16 chart images)     ← all saved charts
├── README.md
└── requirements.txt
```

---

## How to Run This Project

This project was built entirely in **Google Colab** — no local
installation required. You can run it directly in your browser
for free.

**Step 1 — Download the dataset:**

Go to [Kaggle](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)
and download `WA_Fn-UseC_-Telco-Customer-Churn.csv`.

**Step 2 — Open the notebook in Google Colab:**

Click the badge below to open the notebook directly in Colab:

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/shom072-beep/telco-churn-analysis/blob/main/notebooks/analysis.ipynb)

**Step 3 — Upload the dataset to Colab:**

Once the notebook is open, run the first cell and upload the
CSV file when prompted. All required libraries (pandas, matplotlib,
seaborn, numpy) come pre-installed in Google Colab — no pip
install needed.

**Step 4 — Run all cells:**

Click **Runtime** → **Run all** and the full analysis will
execute from top to bottom.

---

## Requirements

All libraries used in this project come pre-installed in
Google Colab. If you want to run this locally instead,
install the following:

```
pandas
numpy
matplotlib
seaborn
openpyxl
jupyter
```

```bash
pip install pandas numpy matplotlib seaborn openpyxl jupyter
```

---

## Business Recommendation

> Focus retention spend on the highest-risk segment:
> **Month-to-month contract + Fiber optic internet + 0–12 months tenure.**
> Converting just 10% of this group to annual contracts would
> meaningfully reduce the overall churn rate and recover a significant
> portion of the estimated annual revenue loss.

---

## Author

**Gershom**
Aspiring Data Analyst | Zambia

[![GitHub](https://img.shields.io/badge/GitHub-shom072--beep-black?logo=github)](https://github.com/shom072-beep)
[LinkedIn](https://www.linkedin.com/in/gershom-chimpinde-702a85344)

