📊 Sales Analysis Dashboard – Power BI
📌 Overview
This project is a Power BI interactive dashboard for sales analysis, built using sales transaction data. It includes:

Data cleaning and transformation in Power Query

Creation of dimension tables for a star schema

DAX measures for KPIs

Interactive slicers, tooltips, and drill-through features

Professional formatting and styling for better insights

🗂 Dataset
The dataset was provided as an Excel/CSV file from Google Sheets, containing:

Customer information

Product details

Sales transactions

Regions and channels

⚙️ Steps to Build
1️⃣ Download & Load Data
Download as .xlsx or .csv

In Power BI Desktop:
Home → Get Data → Excel (or CSV) → Load into Power Query

2️⃣ Data Cleaning in Power Query
Remove extra spaces and null values

Rename columns for clarity

Ensure correct data types

3️⃣ Create Dimension Tables
Duplicate original table and keep only relevant unique columns:

Dim_Customers → Customer Name Index

Dim_Products → Product Description Index

Dim_Channels → Channel

Dim_Warehouses → Warehouse Code

Dim_Regions → Delivery Region Index

4️⃣ Create Relationships
Use Model View to link Fact table with Dimension tables

One-to-many relationships (Dimension → Fact)

5️⃣ Create DAX Measures
Examples:

DAX
Copy
Edit
Total Sales = SUM(FactTable[Sales Amount])
Total Orders = DISTINCTCOUNT(FactTable[Order ID])
Average Sales = AVERAGE(FactTable[Sales Amount])
Profit Margin % = DIVIDE([Total Profit], [Total Sales], 0)
6️⃣ Build Visuals
KPI cards for Total Sales, Profit, Orders

Bar/Column charts for Sales by Product/Region

Line charts for Sales trend over time

Map visual for sales by region

7️⃣ Add Interactivity
Slicers: Date, Channel, Region, Currency

Drill-through: Customer details, Product details

Tooltips: Show extra metrics on hover

Bookmarks: Create multiple dashboard views

8️⃣ Formatting & Styling
Color theme: Blue (Sales), Green (Profit), Red (Cost)

Add dashboard title

Apply consistent font styles

Keep visuals uncluttered (1 insight per chart)

🛠 Tools Used
Power BI Desktop

Power Query

DAX

📬 Contact
If you have any questions or suggestions:
Email: dsakthivel114@gmail.com
