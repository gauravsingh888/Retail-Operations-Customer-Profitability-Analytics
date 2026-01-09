# Retail Operations & Customer Profitability Analytics

## 📌 Project Overview
This project simulates a real-world retail analytics problem where **sales were increasing but profitability was declining**.  
The objective was to identify **profit leakage**, **return-heavy customers**, and **inefficient inventory practices**, and to provide **data-backed business recommendations**.

The analysis covers the full data analyst workflow: **data cleaning, SQL modeling, exploratory analysis, customer segmentation, and executive reporting**.

---

## 🎯 Business Objectives
- Identify why profit declined despite growing revenue  
- Measure the impact of discounts and returns on margins  
- Segment customers based on profitability and risk  
- Analyze product and inventory inefficiencies  
- Deliver actionable insights through dashboards  

---

## 🧰 Tools & Technologies
- **Excel** – Data quality checks, validation  
- **SQL (PostgreSQL)** – Data modeling, CTEs, window functions  
- **Python** – Pandas, NumPy, Matplotlib, Seaborn  
- **Power BI** – Interactive executive dashboards  
- **GitHub** – Version control and documentation  

---

## 🗂 Data Sources
- Superstore Sales Dataset (50,000+ transactions)  
- Simulated operational datasets:
  - Returns data
  - Inventory data
  - Customer support data  

> Note: Simulated datasets were created to reflect real operational complexity typically found in production systems.

---

## 🧱 Data Modeling (SQL)
The data was structured using a **fact–dimension model** to support analytical queries:

- `fact_orders`
- `fact_returns`
- `dim_customers`
- `dim_products`
- `inventory`

Advanced SQL techniques used:
- Common Table Expressions (CTEs)
- Window functions (`ROW_NUMBER`)
- Conditional logic (`CASE WHEN`)
- Multi-table joins

---

## 🔍 Key Analyses Performed
- Data quality audit (duplicates, missing values, anomalies)  
- Discount vs profit impact analysis  
- Category and sub-category margin analysis  
- RFM customer segmentation  
- Return rate and root cause analysis  
- Inventory risk identification  

---

## 📊 Key Insights
- High discounting increased order volume but **reduced overall profit by ~12%**  
- Approximately **20% of customers generated nearly 70% of total returns**  
- Multiple sub-categories showed **high revenue but negative margins**  
- Overstocked products tied up capital with low inventory turnover  

---

## 💡 Business Recommendations
- Reduce or cap discounts on low-margin sub-categories  
- Restrict promotional offers for high-return-risk customers  
- Optimize inventory reorder levels using demand trends  
- Shift sales focus toward high-margin, low-return products  

---

## 📈 Projected Impact
- **4–6% improvement in operating margin**  
- Reduced return-related losses  
- Improved inventory efficiency and working capital utilization  

---

## 📁 Repository Structure

```text
Retail-Operations-Analytics/
│
├── data/
│   ├── raw/
│   ├── cleaned/
│
├── sql/
│   ├── schema.sql
│   ├── analysis_queries.sql
│
├── notebooks/
│   ├── 01_data_quality.ipynb
│   ├── 02_eda.ipynb
│   ├── 03_customer_analysis.ipynb
│
├── dashboard/
│   ├── retail_dashboard.pbix
│
├── insights/
│   ├── business_recommendations.pdf
│
├── README.md
```


---

## ⚠ Limitations & Assumptions
- Customer lifetime value was estimated using historical purchase behavior  
- Return reasons were limited to available categorical data  
- Inventory data assumed static warehouse locations  

---

## 🔮 Future Enhancements
- Predictive modeling for customer churn and returns  
- Dynamic pricing simulations  
- Integration of marketing campaign data  

---

## 👤 Author
**Gaurav**  
Aspiring Data Analyst  
