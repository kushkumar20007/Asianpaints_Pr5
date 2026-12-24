<div align="center">
 
# 🎨 Asian Paints Sales & Performance Dashboard
 
### 📊 An interactive Power BI report on sales, regions, products, dealers and growth
 
[📌 Overview](#-overview) • [📈 KPIs](#-headline-kpis) • [🗂️ Pages](#️-report-pages) • [🧩 Model](#-data-model) • [🧮 DAX](#-key-dax-measures) • [🚀 Use](#-how-to-use)
 
</div>
 
---
 ## 🎥 Video Demonstration

[![Watch Video](https://img.shields.io/badge/🎥-Watch_Video-red?style=for-the-badge)](https://drive.google.com/file/d/1RVzDwL4HN7tRSKfFxeK4Q8DvP4GNtHNl/view?usp=sharing)
 
## 📌 Overview
 
This report tracks **revenue, profit, targets, inventory and dealer performance** across India, using data from **January 2022 to December 2025**.
 
> ℹ️ This is a practice project. The figures come from the dataset in the file and are not official Asian Paints results.
 
## 📈 Headline KPIs
 
| 💰 Revenue | 💵 Profit | 📊 Profit Margin | 🧾 Orders |
|:---:|:---:|:---:|:---:|
| **₹758.41 Cr** | **₹228.03 Cr** | **30.07%** | **3,00,000** |
 
*Values are for all data, with no filters applied.*
 
## 🗂️ Report Pages
 
> 👇 Click a page to expand it.
 
<details>
<summary>🏠 <b>Home Page</b></summary>
 
Landing page of the report.
</details>
 
<details>
<summary>📋 <b>Page 1: Executive Overview</b></summary>
 
- 🔢 KPI cards: revenue, profit, margin, orders, target achievement
- 📉 Monthly revenue trend and revenue against target
- 🌳 Category treemap and 🗺️ revenue map
- 🎯 Category table with achievement and growth
- 🎛️ Filters: Category, Zone, State, Dealer Type
</details>
 
<details>
<summary>🌍 <b>Page 2: Regional Analysis</b></summary>
 
- 🗺️ Filled map of revenue by state
- 📊 Revenue by region and state
- 🎯 Regional revenue against target
- 🧮 Profit margin matrix (State × Region)
- 🎛️ Filters: Zone, Region, State, City
</details>
 
<details>
<summary>📦 <b>Page 3: Product & Inventory</b></summary>
 
- 🏷️ Product revenue, profit and target charts
- 🍩 Revenue share by category
- ✨ Revenue vs profit scatter plot
- 🔄 Inventory turnover
- 🎛️ Filters: Year, Category, Sub-category, Product
</details>
 
<details>
<summary>🤝 <b>Page 4: Dealer Performance</b></summary>
 
- 🏪 Total dealers and average revenue per dealer
- 🏆 Revenue by dealer and customer
- 🚶 Dealer visits against visit revenue
- 📍 Dealer map by city
- 🎛️ Filters: Zone, Region, State, City, Dealer Type
</details>
 
<details>
<summary>⏳ <b>Page 5: Growth & Time Intelligence</b></summary>
 
- 📅 YTD revenue and profit
- 🔁 Current vs previous year
- 🚀 Year-over-year growth %
- 🔮 Revenue trend with forecast
- 🎛️ Filters: Category, Zone, Region, Dealer Type
</details>
 
## 🧩 Data Model
 
```mermaid
erDiagram
    DimDate ||--o{ FactSales : DateKey
    DimRegion ||--o{ FactSales : RegionID
    DimDealer ||--o{ FactSales : DealerID
    DimCustomer ||--o{ FactSales : CustomerID
    ProductCostMaster ||--o{ FactSales : ProductID
    ProductCostMaster ||--|| DimProduct : ProductID
    DimDate ||--o{ FactTargets : DateKey
    DimRegion ||--o{ FactTargets : RegionID
    ProductCostMaster ||--o{ FactTargets : ProductID
    DimDate ||--o{ FactInventory : DateKey
    DimRegion ||--o{ FactInventory : RegionID
    ProductCostMaster ||--o{ FactInventory : ProductID
    DimDate ||--o{ FactDealerVisits : DateKey
    DimDealer ||--o{ FactDealerVisits : DealerID
```
 
| Table | Rows | Contains |
|---|---:|---|
| 🧾 FactSales | 3,00,000 | Invoices, quantity, sales, cost, profit |
| 🎯 FactTargets | 30,000 | Revenue and profit targets |
| 📦 FactInventory | 1,00,000 | Opening and closing stock |
| 🚶 FactDealerVisits | 1,00,000 | Visits and revenue generated |
| 👤 DimCustomer | 1,00,000 | Customer name and type |
| 🏪 DimDealer | 5,000 | Dealer name, type, location |
| 🎨 DimProduct | 500 | Product, category, sub-category |
| 📍 DimRegion | 150 | Region, zone, state, city |
| 📅 DimDate | 1,461 | Calendar |
 
The file also has `ProductCostMaster` (product costs) and `MarketingCampaigns` (budget and spend).
 
## 🧮 Key DAX Measures
 
<details>
<summary>💰 <b>Show measures</b></summary>
 
```dax
Total Revenue = DIVIDE(SUM(FactSales[SalesAmount]), 10000000, 0)
 
Total Profit = DIVIDE(SUM(FactSales[ProfitAmount]), 10000000, 0)
 
Profit Margin % =
DIVIDE(SUM(FactSales[ProfitAmount]), SUM(FactSales[SalesAmount]), 0)
 
Total Orders = DISTINCTCOUNT(FactSales[InvoiceID])
 
YTD Revenue = CALCULATE([Total Revenue], DATESYTD(DimDate[Date]))
 
YoY Revenue Growth % =
DIVIDE([Total Revenue] - [Previous Year Revenue], [Previous Year Revenue], 0)
```
</details>
 
## 🚀 How to Use
 
1. 📥 Download `PR_5.pbix`.
2. 🖥️ Open it in **Power BI Desktop**.
3. 🎛️ Use the dropdown slicers to filter.
4. 🖱️ Click any chart element to cross-filter the other visuals.
 
---
 
<div align="center">
  
 
⭐ **If you find this project useful, give it a star!** ⭐
 
[⬆️ Back to top](#-asian-paints-sales--performance-dashboard)
 
</div>
 
