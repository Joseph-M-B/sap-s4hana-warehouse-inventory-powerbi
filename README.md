SAP S/4HANA Warehouse & Inventory Control Analytics (Power BI)

An end-to-end Supply Chain, Warehouse & Procurement Analytics solution built in Power BI, modeled on SAP S/4HANA (MM/WM) workflows across three Nigerian operational hubs (WH-UYO, WH-EKT, and WH-PHC).

Disclaimer: This project uses a synthetic dataset engineered to replicate real-world oil & gas and heavy construction ERP tables, complete with intentional data quality anomalies (mixed date formats, duplicate master records, orphan IDs, null movement quantities, and vendor naming typos) to demonstrate end-to-end Power Query ETL and DAX modeling.

Business Problem

In oil & gas and heavy infrastructure projects, manual spreadsheet tracking creates blind spots:
• Hidden Stockout Risks: Critical spare parts drop below reorder thresholds without early alerts.
• Warehouse Space Misallocation: High bin occupancy masks low physical cubic volume utilization.
• Unprioritized Vendor Delays: Late purchase orders are chased equally rather than ranked by overdue financial exposure and supplier reliability.

Architecture & Data Pipeline


1. Data Extraction & Cleaning (Power Query)

Ingested and transformed 5 synthetic ERP tables containing realistic data anomalies:
• Dim_Warehouse_Bins: Trimmed bin identifiers, stripped unit suffixes (m3), and normalized mixed boolean flags (1/0, Yes/No) into logical True/False.
• Dim_Materials: Deduplicated material master records, standardized category casing, stripped currency symbols (₦), and cleaned negative/null unit costs.
• Fact_Stock_Snapshot: Standardized mixed DD/MM/YYYY and YYYY-MM-DD dates via locale parsing and aligned warehouse codes via Left Outer Merge on Bin_ID.
• Fact_Inventory_Movements: Standardized GR (Goods Receipt) and GI (Goods Issue) movement types, handled negative quantities, and quarantined 30 incomplete/null movement records (25% of raw rows) to protect KPI integrity.
• Fact_Purchase_Orders: Normalized vendor naming inconsistencies, stripped currency text, and reconciled closed vs. open PO statuses.

2. Star Schema Data Model

• Dimensions: Dim_Materials, Dim_Warehouse_Bins, Dim_Date
• Facts: Fact_Stock_Snapshot, Fact_Inventory_Movements, Fact_Purchase_Orders
• All relationships modeled as One-to-Many (1:*) single-direction filters flowing from Dimensions to Facts.

Dashboard Pages & Key Insights


Page 1: Warehouse & Stock Control (1. Warehouse & Stock)

• Total Stock Value: ₦19.664M across active storage locations.
• Capacity Utilization: 2.0% Cubic Volume Utilization vs. 14.0% Bin Utilization (tracked against an 85% congestion threshold), signaling opportunities for bin consolidation.
• Stock Availability & Accuracy: 33.0% Stockout Rate and 80.0% Inventory Record Accuracy (IRA), paired with a conditional-formatted replenishment table flagging SKUs Below ROP and Dead Stock % (>180 days unissued).

Page 2: Suppliers & Flow (2. Suppliers & Flow)

• Supplier Performance: 55.56% On-Time In-Full (OTIF) and ₦48.24M Delayed PO Exposure.
• Supplier Risk Matrix (Scatter Chart): Cross-plotting Supplier OTIF % against Delayed PO Exposure isolated Aveon Offshore as a high-exposure outlier requiring immediate procurement escalation.
• Inventory Velocity & Receiving: 2.48 Inventory Turnover, 147 Days on Hand (DOH), and 18.88 Hours Average Dock-to-Stock Cycle Time.

Repository Contents

• Warehouse_Inventory_Analytics.pbix — Complete Power BI Desktop file containing Power Query transformations, Star Schema relationships, and 14 custom DAX measures.
• Warehouse_Inventory_Analytics_Messy.xlsx — Raw 5-sheet synthetic ERP workbook prior to ETL cleaning.
• page1_warehouse_stock.png & page2_suppliers_flow.png — Dashboard visual previews.

Tools & Technologies

• Business Intelligence: Power BI Desktop, DAX, Power Query (M)
• Domain Workflows: SAP S/4HANA (MM/WM), Cycle Counting, Reorder Point (ROP) Governance, Vendor OTIF
