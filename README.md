# 🍕 Pizza Sales Analysis & BI Dashboard Project

An end-to-end Business Intelligence and Data Analytics portfolio project analyzing pizza sales performance using **SQL**, **Excel**, and **Microsoft Power BI**.

---

## 📦 Project Archive & Repository Structure

* **Archive:** `pizza.zip` (5.25 MB compressed / 12.64 MB uncompressed | 22 Entries)

## Folder Structure

```text
Pizza-Sales-Analysis/
├── Assets/
│   └── Pizza Sales Images/
│       ├── delivery-man.png
│       ├── down-arrow.png
│       ├── filter (1).png
│       ├── filter.png
│       ├── home.png
│       ├── monitor.png
│       ├── order-delivery.png
│       ├── pizza-slice.png
│       ├── profit-growth.png
│       ├── star.png
│       └── test.png
├── Dashboard/
│   └── PIZZA SALES REPORT.pbix
├── Data/
│   ├── pizza_sales (2).csv
│   └── pizza_sales_excel_file (1).xlsx
├── Project_Requirements/
│   └── Project_Requirements.docx
└── SQL QUERIES/
    └── PIZZA SALES SQL QUERIES (1).docx

```

---

## 1. 🔄 End-to-End Analytics Workflow

This project follows a structured data analytics lifecycle from raw ingestion to interactive visualization:

1. **Requirement Gathering (`Project_Requirements/Project_Requirements.docx`):**
   * Defined core business questions, target metrics, and dashboard layout requirements.
2. **Data Extraction & Inspection (`Data/`):**
   * Ingested historical order transaction data from `pizza_sales (2).csv` and `pizza_sales_excel_file (1).xlsx`.
   * Verified data types, date/time formatting, order IDs, pizza categories, and size attributes.
3. **Database Querying & Validation (`SQL QUERIES/PIZZA SALES SQL QUERIES (1).docx`):**
   * Imported the dataset into a relational database environment.
   * Wrote analytical SQL queries to compute baseline KPIs and granular aggregations to serve as the single source of truth.
4. **Data Modeling & DAX Engineering (`Dashboard/PIZZA SALES REPORT.pbix`):**
   * Loaded and transformed data in Power Query, created calculated columns (e.g., Day Name, Month Name), and authored custom DAX measures.
5. **UI/UX Design & Reporting (`Assets/Pizza Sales Images/` & `Dashboard/`):**
   * Integrated custom PNG icons (`pizza-slice.png`, `profit-growth.png`, `order-delivery.png`, etc.) into a clean, multi-page interactive Power BI report.
   * Cross-checked every Power BI visual against the SQL query outputs to ensure 100% data accuracy.

---

## 2. 📊 KPIs & DAX Measures

The dashboard tracks five primary Key Performance Indicators (KPIs) alongside time-intelligence and categorical breakdowns:

| KPI Name | Business Definition | Power BI / DAX Formula |
| :--- | :--- | :--- |
| **Total Revenue** | Total income generated from all pizza orders | `Total Revenue = SUM(pizza_sales[total_price])` |
| **Average Order Value (AOV)** | Average amount spent per unique customer order | `Avg Order Value = [Total Revenue] / [Total Orders]` |
| **Total Pizzas Sold** | Cumulative quantity of individual pizzas sold | `Total Pizzas Sold = SUM(pizza_sales[quantity])` |
| **Total Orders** | Total count of distinct customer orders placed | `Total Orders = DISTINCTCOUNT(pizza_sales[order_id])` |
| **Avg Pizzas Per Order** | Average number of pizzas included in each order | `Avg Pizzas Per Order = [Total Pizzas Sold] / [Total Orders]` |

---

## 3. 💻 SQL Codes

All validation queries are documented in `SQL QUERIES/PIZZA SALES SQL QUERIES (1).docx`. Below are the core SQL patterns used to validate the Power BI report:

### A. Core KPI Summary Queries
```sql
-- 1. Total Revenue
SELECT SUM(total_price) AS Total_Revenue 
FROM pizza_sales;

-- 2. Average Order Value
SELECT (SUM(total_price) / COUNT(DISTINCT order_id)) AS Avg_Order_Value 
FROM pizza_sales;

-- 3. Total Pizzas Sold
SELECT SUM(quantity) AS Total_Pizzas_Sold 
FROM pizza_sales;

-- 4. Total Orders
SELECT COUNT(DISTINCT order_id) AS Total_Orders 
FROM pizza_sales;

-- 5. Average Pizzas Per Order
SELECT CAST(CAST(SUM(quantity) AS DECIMAL(10,2)) / 
       CAST(COUNT(DISTINCT order_id) AS DECIMAL(10,2)) AS DECIMAL(10,2)) AS Avg_Pizzas_Per_Order
FROM pizza_sales;
```

### B. Trend & Categorical Breakdown Queries
```sql
-- Daily Trend for Total Orders
SELECT DATENAME(DW, order_date) AS Order_Day, 
       COUNT(DISTINCT order_id) AS Total_Orders
FROM pizza_sales
GROUP BY DATENAME(DW, order_date);

-- Monthly Trend for Total Orders
SELECT DATENAME(MONTH, order_date) AS Month_Name, 
       COUNT(DISTINCT order_id) AS Total_Orders
FROM pizza_sales
GROUP BY DATENAME(MONTH, order_date)
ORDER BY Total_Orders DESC;

-- Percentage of Sales by Pizza Category
SELECT pizza_category, 
       CAST(SUM(total_price) AS DECIMAL(10,2)) AS Total_Revenue,
       CAST(SUM(total_price) * 100 / (SELECT SUM(total_price) FROM pizza_sales) AS DECIMAL(10,2)) AS PCT
FROM pizza_sales
GROUP BY pizza_category;

-- Top 5 Best-Selling Pizzas by Revenue
SELECT TOP 5 pizza_name, 
       SUM(total_price) AS Total_Revenue
FROM pizza_sales
GROUP BY pizza_name
ORDER BY Total_Revenue DESC;
```

---

## 4. 🖥️ Dashboard Representation

Built in **`Dashboard/PIZZA SALES REPORT.pbix`** and styled with custom visual assets from **`Assets/Pizza Sales Images/`**:

* **Page 1 — Home / Executive Overview (`home.png`):**
  * **Top KPI Banner:** Displays Total Revenue, Average Order Value, Total Pizzas Sold, Total Orders, and Average Pizzas Per Order paired with custom icons (`profit-growth.png`, `pizza-slice.png`, `order-delivery.png`, `delivery-man.png`).
  * **Daily & Monthly Order Trends:** Bar and area charts illustrating peak ordering days and seasonal monthly fluctuations.
  * **Category & Size Distribution:** Donut/pie visuals breaking down revenue share by Pizza Category (*Classic, Supreme, Veggie, Chicken*) and Pizza Size (*S, M, L, XL, XXL*).
  * **Interactive Slicers (`filter.png`, `down-arrow.png`):** Dynamic filtering by Date Range, Pizza Category, and Pizza Size.
  
* **Page 2 — Best & Worst Sellers (`star.png`, `monitor.png`):**
  * **Top 5 vs. Bottom 5 Analysis:** Comparative horizontal bar charts ranking pizzas across three dimensions: **Revenue**, **Quantity Sold**, and **Total Orders**.

---

## 5. 💡 Key Insights & Takeaways

* **Peak Demand Windows:** Orders surge toward the end of the week (especially **Fridays and Saturdays**) and peak during lunch (12:00 PM – 1:00 PM) and dinner hours (5:00 PM – 8:00 PM), guiding staffing and kitchen prep schedules.
* **Category & Size Drivers:** The **Classic** category generates the highest overall order volume and revenue share, while **Large (L)** pizzas account for the largest portion of sales across all sizes.
* **Product Portfolio Optimization:**
  * **Top Performers:** High-revenue specialty pizzas (such as *The Thai Chicken Pizza*, *The Barbecue Chicken Pizza*, and *The California Chicken Pizza*) drive top-line revenue and should be prioritized in promotional bundles.
  * **Underperformers:** Low-volume items (such as *The Brie Carre Pizza*) consistently rank in the bottom 5 across revenue, quantity, and orders—presenting clear candidates for menu revision or targeted marketing.
