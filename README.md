# ☕ Coffee Sales Dashboard

## 📌 Project Overview

This project presents an **interactive Power BI dashboard** built on coffee shop transaction data. The goal is to analyze **sales performance, customer preferences, and payment behavior** in a clear and easy-to-understand way. The project is suitable for **GitHub portfolio, academic submission, and entry‑level data analyst roles**.

The dashboard file is created in **Power BI Desktop (.pbix)** and focuses on simple but meaningful business insights.

---

## 📂 Project File

* **Coffee Sales.pbix** – Main Power BI dashboard file

---

## 📊 Dataset Description

The dataset contains coffee purchase transactions with the following fields:

* **date** – Transaction date
* **datetime** – Transaction time
* **cash_type** – Payment method (Cash or Card)
* **card** – Anonymized card ID (available only for card payments)
* **money** – Amount paid per transaction
* **coffee_name** – Coffee type purchased

> Note: For cash payments, the card field is blank. This is handled logically in the analysis without altering raw data.

---

## 🎯 Business Questions Answered

The dashboard answers the following questions:

1. Which coffee generates the highest total sales?
2. How do total sales change over time?
3. What is the contribution of Cash vs Card payments?
4. Which coffee is ordered the most?
5. How is total revenue distributed across coffee types?

---

## 📈 Visualizations Used

* **Bar Chart** – Total sales by coffee type
* **Line Chart** – Sales trend by date
* **Pie Chart** – Cash vs Card payment distribution
* **Bar Chart** – Most frequently ordered coffee
* **Donut Chart** – Revenue contribution by coffee type
* **Table** – Transaction-level details

Each visual is designed to answer a specific business question clearly.

---

## 🎛️ Slicers (Filters)

To make the dashboard interactive, the following slicers are used:

* **Date**
* **Coffee Name**
* **Cash Type (Cash / Card)**

These slicers apply across all visuals for dynamic analysis.

---

## 🛠️ Tools & Technologies

* **Power BI Desktop** – Data modeling and dashboard creation
* **Power Query** – Basic data cleaning and transformation
* **DAX** – Used for simple aggregations (Sum, Count, Average)

---

## 🚀 How to Use

1. Download or clone this repository
2. Open **Coffee Sales.pbix** using **Power BI Desktop**
3. Use slicers to explore sales insights interactively

---

## 📌 Key Learnings

* Creating business-focused Power BI dashboards
* Selecting appropriate charts for different questions
* Working with transactional sales data
* Building clean and user-friendly visual reports

---

## 👤 Author

**Arju Ashok Patil**

---

## 📜 License

This project is created for **learning and portfolio purposes** only.
