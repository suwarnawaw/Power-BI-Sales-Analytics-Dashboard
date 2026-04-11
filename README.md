# Power-BI-Sales-Analytics-Dashboard
Power BI Sales Analytics Dashboard
📊 Project Overview
This project showcases a fully interactive Power BI Sales Analytics Dashboard designed to analyze sales performance, shipment efficiency, and product distribution across multiple regions, teams, and sales representatives.
The dashboard provides end-to-end business insights by combining sales KPIs, trend analysis, category performance, shipment analytics, and salesperson productivity into a single reporting solution.
The report helps stakeholders quickly identify revenue drivers, regional performance trends, and operational efficiency metrics to support data-driven decision-making.

🎯 Business Problem
Organizations often struggle with fragmented reporting across sales, logistics, and product performance. Decision-makers need a single unified dashboard that provides visibility into:
      Sales performance by region
      Product category contribution
      Shipment and logistics efficiency
      Salesperson productivity
      Monthly revenue trends
This project solves the problem by building a comprehensive analytical Power BI dashboard with interactive filtering and KPI tracking.

📈 Key Insights from the Dashboard
💰 Sales Performance
      Total Revenue: $44.69M
      Total Shipments: 7,905
      Total Boxes Sold: 3.78M

🌍 Regional Performance
      APAC leads with the highest YTD sales
      Followed by Americas and Europe

📦 Product Category Contribution
      Bars generate the highest revenue
      Followed by Bites and Other products

🚚 Logistics Efficiency
      Average Shipment Value: $5,654
      Average Boxes per Shipment: 479

🧑‍💼 Salesperson Performance
      Top performing sales representatives identified using dynamic Top N ranking.

📊 Dashboard Features
      ✔ Executive KPI Overview
      ✔ Region-wise Sales Analysis
      ✔ Category Revenue Breakdown
      ✔ Monthly Sales Trend Analysis
      ✔ Shipment Efficiency Metrics
      ✔ Salesperson Performance Tracking
      ✔ Dynamic Top N Analysis
      ✔ Interactive Filters (Region, Team, Category, Order Status)

🧠 Data Model & Architecture
The dashboard follows a star schema data modeling approach:
Fact Table
      Sales Transactions
Dimension Tables
      Date
      Product
      Region
      Salesperson
      Order Status
      Team

This structure improves query performance, scalability, and maintainability.

🛠️ Tech Stack
      Tool	Purpose
      Power BI	Data Visualization
      DAX	KPI & Business Logic
      Power Query	Data Transformation
      Star Schema Modeling	Data Model Design
      Excel / CSV Dataset	Data Source

📊 Key DAX Measures
  Examples of important measures used in the report:
      Total Sales = SUM(Sales[Amount])
      Total Boxes = SUM(Sales[Boxes])
      Shipments Count = DISTINCTCOUNT(Sales[ShipmentID])
      Amount per Shipment =  DIVIDE([Total Sales], [Shipments Count])
      Boxes per Shipment =   DIVIDE([Total Boxes], [Shipments Count])

📸 Dashboard Preview
Sales Performance Dashboard
      Provides a high-level overview of revenue, regional performance, and category contribution.
      <img width="1487" height="781" alt="Sales Insight Report1" src="https://github.com/user-attachments/assets/31b45e6e-4b50-4369-bb98-03c499e2373a" />

Order Details Dashboard
      Deep dive into shipment trends, order status distribution, and product-level analysis.
      <img width="1466" height="777" alt="Sales Insight Report_Order details" src="https://github.com/user-attachments/assets/b938d3d5-dacd-49d9-bcd1-87037f82296a" />

Salesperson Dashboard
      Tracks individual performance with dynamic Top N ranking and KPI comparisons.
      <img width="1470" height="793" alt="Sales Insight Report_SalesPerson" src="https://github.com/user-attachments/assets/8e209ea4-fbe9-4e74-b72b-a404064bb0fc" />

  
📈 Business Value
This dashboard enables businesses to:
      Monitor sales growth trends
      Identify top performing regions and products
      Improve shipment efficiency

Insights & Business Impact
      The final dashboard helps stakeholders:
      Identify high-performing regions
      Track monthly sales trends
      Understand product category contribution
      Monitor shipment efficiency
      Evaluate salesperson performance
This transforms raw data into actionable business intelligence.

**Project Architecture Overview**
Raw Data
   │
   ▼
Power Query (Data Cleaning & Transformation)
   │
   ▼
Data Modeling (Star Schema)
   │
   ▼
DAX Measures (Business Logic)
   │
   ▼
Power BI Visualizations
   │
   ▼
Interactive Business Insights


📬 Connect With Me - 
If you are interested in Power BI, Data Analytics, or Business Intelligence solutions, feel free to connect.
suwarna.w@gmail.com
https://www.linkedin.com/in/suwarnamala-wawhal
Evaluate sales team productivity

Make data-driven strategic decisions
