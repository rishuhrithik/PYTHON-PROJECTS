# Customer Data Analysis for Business Insights

This project analyzes customer data for a mid-sized Indian retail company using Python and pandas. The goal is to clean and combine customer and transaction data, perform RFM-based segmentation, and generate insights to support targeted marketing and customer retention. 

## Business Context

The company wants to better understand its 1,000 customers and 23,050 transactions to:
- Improve targeted campaigns
- Retain high-value customers
- Detect behaviour patterns across demographics and spend 

## Data

Two main datasets are used: 
- **Customer Master Data**: CustomerID, name, email, gender, age, city, marital status, number of children, join date  
- **Transaction Data**: CustomerID, transaction date, transaction amount (₹)

## Approach

1. **Data Loading & Cleaning**
   - Load both CSVs into pandas
   - Convert date columns to datetime
   - Check nulls, types, duplicates, and CustomerID consistency

2. **RFM Computation**
   - Set a reference “today” date
   - For each customer, calculate:
     - Recency (days since last purchase)
     - Frequency (number of transactions)
     - Monetary (total spend) 

3. **RFM Scoring & Segmentation**
   - Use quantiles to assign `R_Score`, `F_Score`, `M_Score` (1–5)  
   - Combine into RFM codes (e.g. 555, 321)  
   - Map codes into business segments like Champions, Loyal, At Risk, Lost, Big Spenders 

## Outcomes

The project delivers a clean RFM table, labelled customer segments, and insights that can guide real marketing actions such as rewards for Champions, re‑engagement for At Risk customers, and strategy decisions for low-value segments. 
