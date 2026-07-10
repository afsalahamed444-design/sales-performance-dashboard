# 📊 Sales Performance Dashboard

> Interactive sales dashboard built in Excel tracking ₹29.6Cr revenue across 9,500+ transactions — with Power BI DAX measures, SQL queries, and business insights.

![Excel](https://img.shields.io/badge/Excel-217346?style=flat&logo=microsoft-excel&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat&logo=power-bi&logoColor=black)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat&logo=postgresql&logoColor=white)
![Status](https://img.shields.io/badge/Status-Complete-success)

---

## 📌 Overview

This project analyzes two fiscal years of retail sales data (FY2024-25 & FY2025-26) across 4 Indian regions, 25 products, and 3 sales channels. The goal was to build a decision-ready dashboard that tracks revenue growth, profitability, top products, and regional trends — all figures in Indian Rupees (₹).

---

## 📸 Dashboard Preview

> Add screenshots here after uploading to GitHub

![Dashboard](screenshots/dashboard_top.png)
![Dashboard](screenshots/dashboard_bottom.png)

---

## 📊 Key Numbers

| Metric | Value |
|---|---|
| Total Revenue | ₹29.6 Cr |
| Total Profit | ₹10.86 Cr |
| Profit Margin | 36.7% |
| YoY Revenue Growth | 15% |
| Total Orders | 9,524 |
| Avg Order Value | ₹31,086 |
| Top Product | Laptop (₹8.1 Cr) |
| Top Category | Electronics (48% share) |
| Weakest Region | East India (22.3% share) |

---

## 🛠️ Tech Stack

| Tool | Usage |
|---|---|
| Excel | Dashboard, PivotTables, SUMIFS, Power Query, conditional formatting |
| Power BI | DAX measures, data modeling, star schema |
| SQL | Data extraction, aggregation, KPI queries |
| DAX | YoY%, YTD, RANKX, SAMEPERIODLASTYEAR |

---

## 📁 Workbook Structure

| Sheet | Description |
|---|---|
| Dashboard | KPI cards, region filter, 5 charts |
| RawData | 9,524 transaction records (Excel Table) |
| Monthly Summary | Revenue, Profit, MoM & YoY Growth % |
| Regional Summary | Region-wise Revenue, Profit, Market Share |
| Product Summary | Product Revenue, Profit, Rank |
| Category Summary | Category-wise Revenue & Profit mix |
| Channel Summary | Online / Retail Store / Distributor split |
| SQL Queries | 7 reference SQL queries |
| DAX Measures | 15 Power BI DAX measures |
| Insights & Storytelling | Key findings & recommendations |

---

## 💡 Key Insights

- **Electronics dominates** at 48% of total revenue — Laptop alone contributes ₹8.1Cr
- **Festive season spike** — October and November outperform other months by 25–35% driven by Diwali demand
- **East India underperforms** at 22.3% revenue share vs 26%+ in other regions — biggest growth opportunity
- **All 3 channels are balanced** — Online (33%), Retail Store (32.6%), Distributor (34.4%) with similar margins
- **YoY growth of 15%** confirms consistent business expansion across both fiscal years

---

## 🚀 How to Use

1. Download `Sales_Performance_Dashboard.xlsx`
2. Open in **Microsoft Excel** desktop app
3. Go to the **Dashboard** tab
4. Use the **Region dropdown (cell D4)** to filter all KPI cards instantly
5. Scroll down to see all 5 charts
6. Check **SQL Queries** and **DAX Measures** sheets for the technical backend

---

## 📂 Repository Structure
