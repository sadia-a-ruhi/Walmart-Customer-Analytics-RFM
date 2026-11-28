# 🛒 Walmart: Customer Analytics & RFM Segmentation
**An end-to-end data analytics project using SQL Server, Python, and Power BI**  
**Author:** Sadia Afrin Ruhi

---

> ⚠️ **Disclaimer**  
> This is an independent educational portfolio project and is not affiliated with, endorsed by, or connected to Walmart Inc. All financial figures and business metrics shown in this project are derived entirely from a public, anonymized transactional dataset (UCI Online Retail II) and do not reflect Walmart's actual corporate performance.

---

## 📌 Project Overview
This project simulates a real-world retail analytics engagement modeled for **Walmart's** e-commerce and retail operations. The goal was to take raw, messy transactional data and transform it into a decision-ready business intelligence dashboard. 

The workflow mirrors a real corporate environment:
1. Define the business problem first (via a Business Requirements Document).
2. Clean, deduplicate, and sample the data in **SQL Server**.
3. Build the RFM analytical logic and churn flags in **Python**.
4. Deliver executive insights through an interactive **Power BI** report.

---

## 🧠 Thinking Process & Strategic Decisions
I modeled this analysis around a mass-market retail giant because high-volume omnichannel retail spans both frequent everyday shoppers and high-value bulk buyers, making RFM analysis particularly effective for segmenting customer behavior and identifying retention priorities. I started by writing a Business Requirements Document (BRD) to define exactly what business decisions this analysis needed to support.

### ⚡ Strategic Data Sampling for Efficiency
The original raw dataset contained over **1 million rows**. While a SQL database can easily handle this volume, exporting 1M+ rows to a local machine for Python processing and Power BI visualization introduces significant latency and performance bottlenecks.

To optimize the pipeline for speed and seamless user experience on the final dashboard, I executed a strategic, randomized sampling query in SQL:
* Randomly selected **1,500 unique customers** and extracted all of their associated transactions.
* Resulted in a robust sample of **~210,000 rows**.
* Maintained the statistical validity of the RFM segments while drastically improving processing speed and dashboard load times.

---

## 🎯 Business Problem
Walmart wants to identify its most valuable customers and reduce churn among shoppers who are at risk of leaving. Without a structured, segmented view of customer value across transaction frequency and spend, retention efforts risk becoming reactive rather than targeted.

---

## 🔍 Key Findings
* **Revenue Concentration:** A small segment of `"Champion"` customers is driving the vast majority of total revenue.
* **Churn Risk:** Overall churn sits at **~50.4%** (using a 90-day inactivity threshold), indicating a significant risk to baseline revenue.
* **Seasonality:** Revenue shows clear seasonal spikes, likely correlating with major holiday shopping seasons and promotional retail events.

---

## 📊 The Dashboard

### Business Overview
![Business Overview](Business%20Overview.png)

### RFM Analysis & Geography
![RFM Analysis](RFM%20Analysis.png)

---

## 🛠️ Tools & Tech Stack
* **SQL Server (SSMS):** Data import, cleaning, deduplication (`ROW_NUMBER`), and randomized customer sampling.
* **Python (Jupyter Notebook):** RFM calculation, customer scoring (`pandas`), and churn flagging.
* **Power BI Desktop:** 2-page interactive dashboard using custom DAX measures and a custom JSON theme.
