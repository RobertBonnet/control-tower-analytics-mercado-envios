# Control Tower Analytics – Mercado Envíos

## 📦 Overview

This project studies a Control Tower analytics system for last-mile logistics**, inspired by the operational challenges of Mercado Envíos.

The goal is to demonstrate how data, analytics and applied AI can be used to:

* Monitor operational performance in real time
* Detect bottlenecks and root causes
* Prioritize actions to improve SLA compliance
* Support cross‑functional decision making

The project is designed **from an operations-first mindset**.

---

## 🎯 Business Problem

In large-scale logistics operations, meeting promised delivery dates is critical for customer experience.

Operations teams need to answer questions like:

* Where are we breaching SLA today?
* Is the problem capacity, carrier performance, or operational delays?
* Which shipments should we prioritize *right now* to prevent delays?

This project replicates how a **Control Tower** answers those questions using data.

---

## 🛠️ Tech Stack

* **Python** (pandas, numpy, scikit-learn)
* **SQL-style analytics** (implemented in pandas, BigQuery-ready logic)
* **Data modeling & feature engineering**
* **Applied Machine Learning (interpretable models)**
* **Operational dashboards** (matplotlib)

---

## 📊 Data Model

The project uses four realistic datasets:

* **shipments.csv** – shipment-level operational data (promise vs delivery)
* **events.csv** – tracking events (picked, dispatched, delivered)
* **capacity.csv** – regional daily capacity vs usage
* **incidents.csv** – root cause classification

These datasets are combined into a curated analytical table used across all notebooks.

---

## 📂 Project Structure

```
control-tower-analytics-mercado-envios/
│
├── data/
│   ├── shipments.csv
│   ├── events.csv
│   ├── capacity.csv
│   ├── incidents.csv
│   └── analytical_control_tower.csv
│
├── notebooks/
│   ├── 01_data_ingestion.ipynb
│   ├── 02_sql_kpi_analysis.ipynb
│   ├── 03_control_tower_dashboard.ipynb
│   └── 04_delay_risk_prediction.ipynb
│
└── README.md
```

---

## 📘 Notebook Breakdown

### **Notebook 01 – Data Ingestion & Modeling**

* Loads and validates raw datasets
* Performs data quality checks
* Engineers core metrics:

  * Delivery delay (days)
  * SLA breach flag
  * On-Time Delivery flag
* Builds a curated analytical dataset

📌 *Outcome:* A clean, analytics-ready table suitable for SQL, BI and ML.

---

### **Notebook 02 – SQL KPI Analysis**

* SQL-first KPI analysis (written in pandas with SQL equivalents)
* Global and segmented KPIs:

  * SLA breach rate
  * On-time delivery
  * Capacity utilization
* Breakdown by region and carrier
* Root cause contribution analysis

📌 *Outcome:* Clear identification of underperforming regions, carriers and operational stress points.

---

### **Notebook 03 – Control Tower Dashboard**

* Executive KPI view (Control Tower style)
* Daily SLA breach trends
* Regional and carrier performance comparisons
* Capacity utilization overview
* Operational alerts based on thresholds

📌 *Outcome:* A dashboard designed for **daily operational reviews**, not just reporting.

---

### **Notebook 04 – Delay Risk Prediction (Applied AI)**

* Builds an interpretable ML model to predict **risk of SLA breach**
* Uses only **pre-delivery features** (real operational constraint)
* Logistic Regression for transparency and stability
* Generates a **delay risk score per shipment**
* Creates a ranked list of shipments for operational prioritization

📌 *Outcome:* Applied AI that directly supports decision-making and reduces SLA breaches.

---

## 🤖 Applied AI Philosophy

This project intentionally avoids complex deep learning models.

Instead, it focuses on:

* Interpretability
* Operational trust
* Actionable outputs

The model is designed to be **used by operations**, not just evaluated by data scientists.

---

## 📈 Business Impact (Simulated)

* Early identification of high-risk shipments
* Better prioritization without increasing capacity
* Reduced SLA breaches through proactive intervention
* Improved seller and buyer experience

---

## 🧾 Key Skills Demonstrated

* End-to-end data projects
* SQL-based analytics
* KPI design for operations
* Root cause analysis
* Applied machine learning
* Business-oriented communication

---

## 🚀 Next Steps (Optional Extensions)

* Integration with real-time data pipelines
* Automated alerting
* Scenario simulation for capacity planning
* A/B testing of operational interventions

---

## 📌 Final Note

This project was built to closely mirror the **real responsibilities of a Data Analyst in a logistics Control Tower**, with a strong focus on impact, clarity and decision-making.

It is intentionally practical, realistic and business-driven.
