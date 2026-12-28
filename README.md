# Retail Sales Data Analysis & Interactive Dashboard

**SWYNEX Technologies — Data Analysis Internship (Final Project)**

## 1. Problem Statement
The goal of this project is to clean, explore and analyse retail sales transactions to identify revenue drivers, purchasing patterns and payment preferences, and to design a Power BI dashboard for clear business reporting.

## 2. Dataset Information
- **Files:** `retail_transactions_raw.csv` and `retail_transactions_clean.csv`
- **Records:** 60,000 raw rows, 57,452 after cleaning, 14 columns
- **Date coverage:** January 2024 to December 2025
- **Key columns:** `transaction_id`, `transaction_date`, `customer_id`, `city`, `product_category`, `product_name`, `quantity`, `unit_price`, `discount_pct`, `payment_method`, `total_amount`
- **Total revenue:** ₹19.52 crore

## 3. Data Cleaning & Preparation
- Removed duplicate rows and standardised inconsistent text.
- Converted dates and numbers to the correct data types.
- Filled missing categories with the mode and missing ages with the median.
- Set missing discounts to 0 and dropped rows without a valid date or quantity.
- Recalculated `total_amount`.

## 4. Exploratory Data Analysis (Python)
Completed in `retail_eda.ipynb` using pandas and Matplotlib.

- **Average order value:** ₹3,397 | **Median:** ₹2,250 | **Range:** ₹128 to ₹14,995
- **Average quantity per order:** 2.99 units
- **Yearly performance:**
  - 2024: ₹9.75 crore | 28,698 transactions | ₹3,397 AOV
  - 2025: ₹9.77 crore | 28,754 transactions | ₹3,397 AOV
- **Monthly pattern (2024):** January and July were highest (about ₹85 lakh each); April was lowest (about ₹77 lakh).

## 5. Power BI Dashboard Design
**KPIs**
- Total Revenue: ₹19.52 crore
- Total Units Sold: 1.72 lakh
- Total Transactions: 57,452
- Average Order Value: ₹3,397
- Total Customers: 7,997
<img width="1326" height="740" alt="Screenshot 2026-12-28 224527" src="https://github.com/user-attachments/assets/c50f3017-d973-4fbc-8115-d4626509f12a" />


**Visuals and filters**
- Monthly revenue trend (line chart)
- Revenue by category and by city
- Top products (bar chart)
- Orders by payment method
- Slicers for year, city and category

## 6. Key Business Insights
- **Price mix drives revenue:** Electronics earns 43% of revenue with about the same number of orders as other categories.
- **Stable sales:** 2024 and 2025 differ by only about 0.2%.
- **Top categories:** Electronics (₹8.47 crore) and Clothing (₹5.51 crore).
- **Payments:** UPI (27.5%), Debit Card (24.3%), Credit Card (24.1%) and Cash (24.1%). UPI is higher mainly because missing values were filled with it.
- **Discounts:** Average quantity stays near 3 at every discount level.

## 7. Repository Structure
```
├── README.md
├── Cleaned_retail_sales.csv
├── retail_store_sales.csv
├── cleaning_sales.ipynb
├── insights and visualization.ipynb
└── Retail_dashboard.pbix
```
