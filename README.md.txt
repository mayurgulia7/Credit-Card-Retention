# 💳 Credit Card Customer Churn Analysis & Dashboard

An end-to-end data analytics project focused on analyzing customer demographics, transaction patterns, and churn behavioral drivers for a credit card portfolio.

---

## 📌 Project Overview

Customer retention is critical for banking institutions. This project analyzes raw customer data to identify key attributes contributing to credit card attrition (churn), preprocesses the data using Python, stores structured records in a database, and visualizes actionable insights via a **Power BI** dashboard.

---

## 🛠️ Tech Stack & Tools

* **Data Processing & Preprocessing:** Python (`pandas`, `numpy`, `Jupyter Notebook`)
* **Database:** SQL / Database Storage (`credit_card_database`)
* **Data Visualization:** Microsoft Power BI (`creditr.pbix`)
* **Dataset Format:** CSV / Microsoft Excel (`BankChurners`)

---

## 📁 Repository Structure

```text
├── BankChurners.csv                       # Raw dataset containing raw customer records
├── Cleaned_Credit_Card_Customers.csv      # Processed and cleaned dataset ready for analysis
├── credit_card_database.db                # Database file hosting processed tables
├── credit_card_analysis.ipynb            # Jupyter Notebook with EDA and data cleaning scripts
└── creditr.pbix                          # Power BI interactive report/dashboard