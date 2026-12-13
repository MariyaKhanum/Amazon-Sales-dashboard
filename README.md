# Amazon India Sales Dashboard

**Student:** Mariya Khanum  
**Tool Used:** Microsoft Power BI

## 1. Project Overview

The Amazon India Sales Dashboard is a data analytics project developed to analyse sales performance, profitability, product categories and order trends.

The main objective of this project is to transform raw sales data into meaningful business insights through interactive visualisations and key performance indicators (KPIs). It helps businesses understand sales patterns, monitor profitability and identify areas for improvement.

## 2. Dataset

The project uses an Amazon India Sales dataset containing **10,000 rows and 13 columns**, covering the period from **1 January 2024 to 30 August 2026**.

The dataset contains the following fields:

- Order_ID
- Order_Date
- Category
- Product
- Quantity
- Unit_Price_INR
- Discount_Pct
- Total_Sales_INR
- Profit_INR
- Payment_Method
- Fulfillment
- Order_Status
- Ship_State

The dataset provides information about orders, products, sales, profits, payment methods, order fulfilment, order status and geographical distribution.

## 3. Data Preparation

The following data preparation activities were performed:

- Reviewed the original dataset and its structure.
- Checked for missing values and duplicate records.
- Verified data types and corrected the Order_Date field to a proper date format in Power BI.
- Ensured numerical fields such as Quantity, Unit Price, Total Sales and Profit were suitable for analysis.
- Created a Month-Year field for monthly sales and profit trend analysis.
- Prepared the data for KPI calculations and dashboard visualisations.

**Data quality checks:**
- Total records: 10,000
- Total columns: 13
- Missing values: 0
- Duplicate records: 0

## 4. KPI Definitions

The dashboard includes the following key performance indicators:

- **Total Sales:** ₹155.79 Million – Calculated using the sum of Total_Sales_INR.
- **Total Profit:** ₹33.17 Million – Calculated using the sum of Profit_INR.
- **Total Units Sold:** 25K – Calculated using the sum of Quantity.
- **Total Orders:** 10,000 – Calculated using the distinct count of Order_ID.
- **Average Order Value:** ₹15.58K – Calculated by dividing Total Sales by Total Orders.
- **Profit Margin:** 21.29% – Calculated by dividing Total Profit by Total Sales and multiplying by 100.
- **Return Rate:** 4.85% – Calculated by dividing the number of returned orders by total orders and multiplying by 100.

## 5. Dashboard Preview

![Amazon India Sales Dashboard]

The Power BI dashboard contains four analytical sections:

1. ![Sales & Profit Overview] (dashboard/AMAZON%20DASHBOARD/sales_profit.png)
2. ![Category & Product Analysis] (dashboard/AMAZON%20DASHBOARD/catergory_analysis.png)
3. ![Order Status & Revenue Loss] (dashboard/AMAZON%20DASHBOARD/order_status.png)
4. ![Payment, Fulfillment & Geographic Performance] (dashboard/AMAZON%20DASHBOARD/payment_geo.png)

## 6. Key Findings

1. **Category Performance:** Electronics & Mobiles generated approximately ₹123.57 million in sales, making it the highest-performing category and contributing around 79.3% of total sales.

2. **Profitability:** The business generated approximately ₹33.17 million in total profit, with an overall profit margin of 21.29%.

3. **Order Status:** Approximately 81.47% of orders were delivered, while 5% were cancelled and 4.85% were returned.

## 7. Recommendations

1. **Focus on High-Performing Categories:** Continue monitoring Electronics & Mobiles and identify opportunities to maintain its strong sales contribution.

2. **Improve Order Management:** Investigate the reasons behind cancelled and returned orders to reduce potential revenue losses and improve customer satisfaction.

3. **Monitor Profitability:** Regularly analyse monthly sales and profit trends to identify performance changes and make better pricing and business decisions.

## 8. How to Use the Dashboard

The dashboard is organised into four pages for easy navigation and analysis.

- **Sales & Profit Overview:** Displays overall business performance through KPIs and monthly sales and profit trends.
- **Category & Product Analysis:** Provides insights into product and category-level sales and profitability.
- **Order Status & Revenue Loss:** Helps analyse order statuses, cancellations, returns and potential revenue loss.
- **Payment, Fulfillment & Geographic Performance:** Provides insights into payment methods, fulfilment methods and state-wise sales performance.

Users can navigate between the pages using the dashboard navigation tabs and interact with available visualisations and filters to explore different aspects of the sales data.

## 9. Limitations

- The analysis is limited to the information available in the provided dataset.
- The dashboard presents historical sales performance and does not predict future sales.
- The dataset does not provide detailed customer-level information or reasons for cancellations and returns.
- The findings depend on the accuracy and completeness of the original dataset.
- External market factors and competitor performance are not included in the analysis.

---

**Project Name:** Amazon India Sales Dashboard  
**Tool:** Microsoft Power BI  
**Project Domain:** Data Analytics & Business Intelligence
