# Retail Analytics Database Project

A comprehensive retail analytics solution built on Databricks with Unity Catalog, designed to provide business intelligence and insights for retail operations.

## 📊 Overview

This project provides a **retail_q** catalog containing curated gold-layer tables for analyzing sales transactions, inventory management, customer behavior, and product performance. The data model supports a wide range of analytical queries from simple lookups to complex root-cause analysis.

## 🗄️ Database Schema

### Catalog Structure
- **Catalog**: `retail_q`
- **Schema**: `retail_gold`
- **Tables**: 5 dimensional and fact tables

### Available Tables

#### 1. **dim_calendar** - Date Dimension
Complete calendar dimension table with comprehensive date attributes.

**Key Columns:**
- `date` - Primary date field (2020-01-01 to 2026-12-31)
- `year`, `quarter`, `month` - Time hierarchy
- `week_of_year`, `day_of_month`, `day_of_year` - Additional granularity
- `day_of_week_name`, `day_of_week_short_name` - Day attributes
- `is_weekend`, `is_weekday` - Boolean flags
- `year_quarter`, `year_month` - Formatted period strings
- `is_first_day_of_month`, `is_last_day_of_month` - Period boundary flags

#### 2. **dim_customer** - Customer Dimension
Customer master data with demographics and attributes.

**Key Columns:**
- `customer_id` - Unique customer identifier
- `customer_name` - Customer business name
- `customer_type` - Channel (Customer - Channel / Customer - Direct)
- `billing_city`, `billing_state`, `billing_country` - Location attributes
- `industry` - Customer industry classification
- `annual_revenue`, `number_of_employees` - Firmographic data
- `phone`, `website` - Contact information

#### 3. **dim_product** - Product Dimension
Product catalog with categorization and pricing.

**Key Columns:**
- `product_id` - Unique product identifier
- `product_name` - Product name (e.g., Dell Xps 13, Airpods Pro, iPhone 15)
- `category`, `subcategory` - Product hierarchy
- `brand` - Brand name
- `product_segment` - Market segment classification
- `unit_price` - Standard product price
- `supplier_name` - Supplier information
- `launch_date` - Product launch date

#### 4. **fact_sales** - Sales Transactions
Detailed transaction-level sales data.

**Key Columns:**
- `transaction_id` - Unique transaction identifier
- `product_id`, `store_id`, `customer_id` - Foreign keys
- `opportunity_name` - Sales opportunity name
- `quantity` - Units sold
- `selling_price` - Actual selling price per unit
- `discount_amount` - Discount applied
- `amount` - Total transaction amount
- `transaction_timestamp`, `transaction_date` - Transaction timing
- `payment_mode` - Payment method (Crypto, Card, UPI, Cash, Net Banking)
- `sales_channel` - Sales channel (Store, Online)
- `stage_name` - Sales stage (Closed Won, Closed Lost, etc.)
- `owner_id` - Sales owner identifier

**Date Range**: 2026-01-01 to 2026-05-01

#### 5. **fact_inventory** - Inventory Status
Current inventory levels and warehouse information.

**Key Columns:**
- `inventory_id` - Unique inventory record identifier
- `product_id` - Product reference
- `stock_quantity` - Current stock level
- `reorder_level` - Reorder threshold
- `inventory_status` - Status indicator (LOW_STOCK, HEALTHY)
- `warehouse_location` - Warehouse name
- `last_stock_update` - Last update timestamp

## 💡 Common Use Cases

### Sales Analytics
- Revenue analysis by time period, product, customer, or channel
- Top-performing products and customers
- Sales trends and seasonality analysis
- Discount impact analysis
- Payment method preferences

### Customer Analytics
- Customer segmentation by revenue, type, or location
- Customer lifetime value analysis
- Geographic sales distribution
- Direct vs. channel customer comparison

### Product Analytics
- Product performance by category and brand
- Price point analysis
- Product launch effectiveness
- Category contribution analysis

### Inventory Management
- Stock level monitoring
- Reorder point analysis
- Warehouse capacity utilization
- Low stock alerts

### Time Series Analysis
- Daily/weekly/monthly/quarterly trends
- Year-over-year comparisons
- Seasonality patterns
- Weekday vs. weekend performance

## 📝 Query Examples

### Basic Sales Query
```sql
SELECT 
  DATE_TRUNC('month', `transaction_date`) AS month,
  SUM(`amount`) AS total_revenue,
  COUNT(DISTINCT `transaction_id`) AS transaction_count
FROM `retail_q`.`retail_gold`.`fact_sales`
WHERE `stage_name` = 'Closed Won'
GROUP BY DATE_TRUNC('month', `transaction_date`)
ORDER BY month;
Product Performance
SELECT 
  p.`product_name`,
  p.`category`,
  SUM(s.`amount`) AS revenue,
  SUM(s.`quantity`) AS units_sold
FROM `retail_q`.`retail_gold`.`fact_sales` s
JOIN `retail_q`.`retail_gold`.`dim_product` p 
  ON s.`product_id` = p.`product_id`
WHERE s.`stage_name` = 'Closed Won'
GROUP BY p.`product_name`, p.`category`
ORDER BY revenue DESC
LIMIT 10;
Inventory Health Check
SELECT 
  `warehouse_location`,
  `inventory_status`,
  COUNT(*) AS product_count,
  SUM(`stock_quantity`) AS total_stock
FROM `retail_q`.`retail_gold`.`fact_inventory`
GROUP BY `warehouse_location`, `inventory_status`
ORDER BY `warehouse_location`;
Customer Revenue Analysis
SELECT 
  c.`customer_name`,
  c.`customer_type`,
  c.`billing_state`,
  SUM(s.`amount`) AS total_revenue,
  COUNT(DISTINCT s.`transaction_id`) AS transaction_count
FROM `retail_q`.`retail_gold`.`fact_sales` s
JOIN `retail_q`.`retail_gold`.`dim_customer` c 
  ON s.`customer_id` = c.`customer_id`
WHERE s.`stage_name` = 'Closed Won'
GROUP BY c.`customer_name`, c.`customer_type`, c.`billing_state`
ORDER BY total_revenue DESC
LIMIT 20;



🛠️ Technical Details
Platform: Databricks with Unity Catalog
SQL Dialect: Spark SQL
Naming Convention: Three-level identifiers (catalog.schema.table)
Column Naming: Use backticks for all table and column references
Data Model: Star schema with dimension and fact tables



📋 Data Quality Notes
Calendar dimension covers 2020-2026
Sales transactions are currently available through May 2026
Inventory data includes real-time stock updates
All monetary values are in decimal format for precision
Foreign key relationships maintained between fact and dimension tables



🚀 Getting Started
Access: Ensure you have read access to the retail_q catalog
Exploration: Start by querying dimension tables to understand available values
Analysis: Join fact tables with dimensions for comprehensive analysis
Time Period: Most recent sales data is in 2026 (Q1-Q2)
Quick Start Example
-- Get overall sales summary for 2026
SELECT 
  COUNT(DISTINCT `transaction_id`) AS total_transactions,
  SUM(`amount`) AS total_revenue,
  AVG(`amount`) AS avg_transaction_value,
  SUM(`quantity`) AS total_units_sold
FROM `retail_q`.`retail_gold`.`fact_sales`
WHERE `stage_name` = 'Closed Won'
  AND YEAR(`transaction_date`) = 2026;


  
📊 Entity Relationship Diagram
dim_calendar
    ↓ (date)
fact_sales ← dim_customer (customer_id)
    ↓ (product_id)
dim_product
    ↓ (product_id)
fact_inventory



🤝 Contributing
Contributions are welcome! Please follow these guidelines:
Fork the repository
Create a feature branch
Submit a pull request with detailed description



📄 License
This project is licensed under the MIT License - see the LICENSE file for details.


📞 Support
For questions about data definitions, schema changes, or access issues:
Contact your data team or Databricks administrator
Open an issue in this repository
Review the documentation in the /docs folder
Last Updated: December 2026
Version: 1.0.0
