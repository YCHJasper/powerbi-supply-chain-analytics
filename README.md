# Supply Chain & Procurement Analytics Dashboard (Power BI)

## Overview
An end-to-end B2B manufacturing procurement and inventory risk dashboard built in Power BI to monitor **$3.55M** across **600 purchase orders**, evaluate vendor delivery reliability, and flag SKUs below reorder thresholds.

## Dashboard Preview
### 1. Procurement & Supplier Performance
![Procurement & Supplier Performance](images/01_procurement_supplier_performance.png)

### 2. Inventory & Stock Risk
![Inventory & Stock Risk](images/02_inventory_stock_risk.png)

## Data Model & Technical Architecture
* **Star Schema Design:** Modeled `Fact_Purchase_Orders` (600 transactions) connected via one-to-many relationships to `Dim_Suppliers`, `Dim_Products`, and a custom DAX `Dim_Calendar` table.
* **Data Hygiene (Power Query):** Standardized date/currency types, verified primary/foreign key integrity, and resolved text-based chronological sorting (`Year_Month`).
* **Explicit DAX Measures:** Built dedicated measures for `Total PO Spend`, `Total Orders`, `On-Time Delivery %`, `Avg Delay Days (Late Orders)`, `Inventory Value`, `At-Risk SKUs`, `Low Stock %`, `Stock Deficit`, and `In-Transit Units`.

## Key Business Insights & Actionable Recommendations
1. **High-Spend Vendor Delivery Bottlenecks:** Overall On-Time Delivery stands at **67.2%** (average delay of **3.14 days** on late orders). Top-spend supplier **Penang Electronics Assembly** ($0.81M spend) recorded the lowest OTD at **36.2%** (3.65 avg delay days), while **Bavaria Sensor Systems** ($0.79M spend) logged **63.5%** OTD with the longest average delay (**4.47 days**).
2. **High-Volume Packaging/Plastics Delays:** **Dongguan Polymer Tech** handled the highest order volume (**136 POs**) at **42.1%** OTD and **4.01** average delay days, creating recurring schedule instability for lower-unit-cost components.
3. **Immediate Stockout Exposure:** **33.3%** of tracked SKUs (**5 of 15 items**, totaling **695 units** in deficit) are currently below reorder levels against **$36.33K** in total on-hand inventory.
4. **Unreplenished Critical Shortages:** While **3,100 units** are currently in transit, the two largest deficits—**Nylon Gear Assembly G4** (-220 units) and **Anti-Static Foam Insert** (-150 units)—currently have **zero in-transit replenishment units**, requiring immediate PO expediting.
