# Week 1: Developing a Retail BI Strategy Framework — Retail Business Intelligence Analyst Internship

## Overview
This repository/folder contains the Python-driven data preparation workflow and strategy reference for **Week 1: Developing a Retail BI Strategy Framework** of the Retail Business Intelligence Analyst Internship. The objective is to design a scalable Retail BI framework covering customer behavior, store/regional performance, inventory management, and market trends—supported by a reproducible `pandas`/`numpy` preprocessing pipeline (`week1_1.ipynb`).

## Repository Structure
- `week1_1.ipynb` — Google Colab notebook containing dataset auditing, cleaning, feature engineering, validation checks, and export of the cleaned retail customer dataset.
- `E-commerce Customer Behavior - Sheet1.csv` — Raw retail customer behavior dataset (`350` rows, `11` columns).
- `Cleaned_Ecommerce_Customer_Behavior.csv` — Cleaned and validated dataset (`350` rows, `13` columns).

## Dataset & Preprocessing Summary (`week1_1.ipynb`)
- **Raw Dataset:** `350` unique customer records (`Customer ID` `101`–`450`) across `11` attributes (`Gender`, `Age`, `City`, `Membership Type`, `Total Spend`, `Items Purchased`, `Average Rating`, `Discount Applied`, `Days Since Last Purchase`, and `Satisfaction Level`).
- **Cleaning & Validation Steps:**
  1. Verified uniqueness of `Customer ID` (`350` unique entries, `0` duplicate rows).
  2. Normalized extra whitespace across text columns (`Gender`, `City`, `Membership Type`, `Satisfaction Level`).
  3. Imputed the `2` missing values in `Satisfaction Level` using the column mode (`Satisfied`) to achieve `0` remaining nulls.
  4. Engineered `Avg_Spend_Per_Item` (`Total Spend / Items Purchased`) and `Age_Group` (`20s (<30)`, `30-35`, `36-45`, `45+`) to support retail segmentation and BI reporting.
- **Key Baseline Insights:**
  - **Gold Members (`117`):** Highest average spend (`1,311.14`), highest average rating (`4.68`), and lowest recency (`17.94` days since last purchase).
  - **Silver Members (`117`):** Average spend `748.43`, average rating `4.05`, average recency `30.26` days.
  - **Bronze Members (`116`):** Average spend `473.39`, average rating `3.32`, average recency `31.61` days.

## Retail BI Strategy Framework Pillars
1. **Customer Behavior:** RFM segmentation, membership tier retention, discount sensitivity, and churn risk alerts.
2. **Store & Regional Performance:** City-wise revenue, basket size (`Items Purchased`), average spend per item, and customer satisfaction benchmarking.
3. **Inventory Management:** Integrating POS/customer demand with SKU stock levels, reorder points, safety stock, and slow-moving inventory tracking.
4. **Market Trends & Forecasting:** Seasonality analysis, promotional lift evaluation, and predictive demand/churn modeling using Python.

## How to Run (Google Colab / Python)
1. Open `week1_1.ipynb` in **Google Colab** (or Jupyter/Python).
2. Ensure `E-commerce Customer Behavior - Sheet1.csv` is uploaded to the working directory.
3. Run all cells (`Runtime -> Run all`) to generate and download `Cleaned_Ecommerce_Customer_Behavior.csv`.
