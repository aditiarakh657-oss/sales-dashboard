#Retail Sales Performance Dashboard (Power BI)

##Project Overview
This project is a **Retail Sales Analysis Dashboard** built using **Power BI**.  
The goal of this project is to analyze sales performance, profit trends, customer behavior, and regional performance using a clean retail dataset.

This project is suitable for beginners and demonstrates practical data analysis and visualization skills.

---

##Tools & Technologies Used
- Power BI Desktop
- Microsoft Excel (CSV data handling)
- DAX (Basic Measures)

---

##Dataset Information
The dataset represents retail sales transactions across multiple regions and cities in India.

##Columns Included:
- OrderID
- OrderDate
- Region
- City
- Category
- Product
- SalesAmount
- Quantity
- Discount
- Profit
- CustomerType (New / Returning)

The dataset is clean, structured, and contains no missing values.

---

##Key KPIs Created
- Total Sales
- Total Profit
- Total Quantity Sold
- Average Discount

---

## Dashboard Visualizations
- Sales by Product Category (Bar Chart)
- Profit by Region (Column Chart)
- Sales Trend over Time (Line Chart)
- Customer Type Distribution (Pie Chart)
- Sales by City (Map)

---

## DAX Measures Used
```DAX
Total Sales = SUM('RetailSales'[SalesAmount])

Total Profit = SUM('RetailSales'[Profit])

Total Quantity = SUM('RetailSales'[Quantity])

Average Discount = AVERAGE('RetailSales'[Discount])
