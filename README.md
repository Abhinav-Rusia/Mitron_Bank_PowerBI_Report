# 🏦 Mitron Bank – Credit Card Strategy Dashboard

A Power BI analytics project built as part of a pilot study for **Mitron Bank**, a legacy financial institution headquartered in Hyderabad. The goal of this project is to analyze customer demographics and spending behavior across 4,000 customers in five cities, and deliver actionable insights to support the launch of a new line of credit cards.

---

## 📌 Problem Statement

Mitron Bank wants to expand its product portfolio into the credit card segment. To do so effectively, they need data-driven answers to:

- Who are their high-value customers? (by age, gender, city, occupation)
- Which customer segments have the highest income utilization and credit card potential?
- What are the dominant spending categories and payment preferences?
- What credit card features would best serve their target segments?

---

## 📁 Dataset Overview

The analysis is based on two tables:

### `dim_customers` – Customer Demographics

| Column | Description |
|---|---|
| customer_id | Unique identifier for each customer |
| gender | Male / Female |
| age_group | 21-24, 25-34, 35-45, 45+ |
| marital_status | Single / Married |
| city | Mumbai, Delhi-NCR, Chennai, Hyderabad, Bengaluru |
| occupation | Salaried IT, Salaried Other, Business Owners, Freelancers, Government Employees |
| average_income | Monthly average income in INR |

### `fact_spends` – Customer Spending Details

| Column | Description |
|---|---|
| customer_id | Links to dim_customers |
| month | May to October |
| category | Entertainment, Apparel, Electronics, Bills, Groceries, etc. |
| payment_type | Credit Card, Debit Card, UPI, Net Banking |
| spends | Total amount spent in INR |

---

## 📊 Key Metrics Analyzed

- **Total Customers** – 4,000
- **Total Spend** – ₹531M
- **Average Spend** – ₹614.46
- **Average Income** – ₹51.66K
- **Income Utilization %** – Avg Spend / Avg Income = 1.19%
- Spend by Payment Type, City, Gender, Age Group, Category, and Occupation

---

## 🖥️ Dashboard Pages

### Page 1 – Demographics

An overview page with high-level KPIs and key breakdowns:

- **High-Value Customer Segments by Utilization:** Salaried IT Employees lead at 40.59%, followed by Freelancers (37.17%) and Salaried Other Employees (33.57%)
- **Top Spending Categories:** Bills (₹105M) > Groceries (₹86M) > Electronics (₹80M) > Health & Wellness (₹66M) > Travel (₹59M)
- **Top Spending Cities:** Visualized on a Bing Maps geo-chart; Mumbai dominates
- **Spend by Gender:** Male 67.27% | Female 32.73%
- **Spend by Payment Type:** Credit Card 40.74% | UPI 26.53% | Debit Card 22.52% | Net Banking 10.21%

### Page 2 – Deep Analysis + Segmentation

A deeper analytical page focused on trends and targeting:

- **Highest Spending Age Group:** 25–34 (₹203M), followed by 35–45 (₹191M)
- **Top Revenue Segment:** Salaried IT Employees (₹0.24bn)
- **Peak Spending Month:** September (₹116M), with a consistent growth trend from May to September
- **Monthly Spending Trend:** Steady rise from ₹68M (May) to ₹116M (September), followed by a dip in October
- **Spending Category × Age Group:** 25–34 leads in Groceries (₹38M), Travel (₹27M), and Health & Wellness (₹19M)

---

## 💡 Key Insights & Recommendations

| Insight | Recommendation |
|---|---|
| Salaried IT Employees have ~40% utilization — highest among all segments | Target with premium, high-limit credit cards |
| Mumbai generates the highest city-level spend | Launch city-specific campaigns and city-focused offers |
| Bills & Groceries are the top spending categories | Introduce cashback offers and auto-pay features |
| Credit cards already account for ~40% of transactions | Upsell with rewards programs and loyalty benefits |
| The 25–34 age group drives the most spending | Design digital-first products tailored to young professionals |
| September is peak month; May–August shows steady growth | Time promotions around mid-year to capitalize on the upswing |

---

## 🛠️ Tools & Technologies

- **Power BI Desktop** – Dashboard design and visualization
- **DAX** – Calculated measures (Income Utilization %, segment aggregations)
- **Bing Maps** – Geographic spend visualization
- **Power BI Filters** – Slicers for Payment Type, Month, City, and Occupation

---

## 📂 File Structure

```
📦 MitronBank-Dashboard
 ┣ 📊 MitronBank_Dashboard.pbix
 ┣ 🖼️ PowerBi1.png        ← Demographics page screenshot
 ┣ 🖼️ PowerBi2.png        ← Deep Analysis page screenshot
 ┗ 📄 README.md
```

---

## 🎯 Project Objective (Summary)

This project demonstrates how raw transactional and demographic data can be transformed into strategic business recommendations. The findings help Mitron Bank's product team identify which customers to target, what features to offer, and how to position a new credit card product in the market.
