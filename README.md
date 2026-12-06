
## Building the Data Warehouse (Data Engineering)
Welcome to this SQL Data Warehouse Project repository!
### Overview
This project focuses on building a modern data warehouse using SQL Server to consolidate sales data from multiple source systems, enabling advanced analytical reporting and data-driven decision-making.
### Execution Roadmap
The project is divided into two main phases: Data Engineering (building the data warehouse) and Data Analysis (creating BI reports and SQL analytics).

### Project Requirements
*   **Platform:** SQL Server
*   **Teams:** Data Engineering, Data Analysis
*   **Structure:** The project has two parts: first build the data warehouse, then build analytics and reporting on top of it.


## Phase 1: Data Engineering & Data Warehouse Setup:
### Objective
Develop a modern data warehouse using SQL Server to consolidate sales data, enabling analytical reporting and informed decision-making.

### Specifications
- **Data Sources**: Import data from two source systems (ERP and CRM) provided as CSV files.
- **Data Quality**: Cleanse and resolve data quality issues prior to analysis.
- **Integration**: Combine both sources into a single, user-friendly data model designed for analytical queries.
- **Scope**: Focus on the latest dataset only; historization of data is not required.
- **Documentation**: Provide clear documentation of the data model to support both business stakeholders and analytics teams.

---

## Phase 2 BI: Analytics & Reporting (Data Analysis)

### Objective
Develop SQL-based analytics to deliver detailed insights into:
- **Customer Behavior**
- **Product Performance**
- **Sales Trends**
---

## 🏗️ Data Architecture & Models

The warehouse implements a three-layer **Medallion Architecture** (`Bronze`, `Silver`, and `Gold`) to separate raw ingestion, data cleansing, and Star Schema analytical modeling:

- 📄 [Data Warehouse Architecture (PDF)](docs/DATAWAREHOUSE%20Architecture.pdf) — Full Medallion Architecture blueprint, batch full-load patterns, and layer responsibilities.
- 📄 [Data Flow Model (PDF)](docs/Data%20Flow%20Model.pdf) — End-to-end lineage mapping the 6 raw CRM/ERP tables through Silver transformations into Gold views.
- 📄 [Data Integration Model (PDF)](docs/Integration%20model.pdf) — Cross-source entity relationships and key mappings across CRM and ERP systems.

### Gold Layer Star Schema
- **`Gold.Dim_Customers`**: Master customer dimension merging CRM customer records (`crm_cust_info`) with ERP demographics (`erp_CUST_AZ12`) and locations (`erp_LOC_A101`), applying a CRM-first survivorship rule for gender.
- **`Gold.Dim_Products`**: Active product catalog (`prd_end_date IS NULL`) enriching `crm_prd_info` with ERP category, subcategory, and maintenance classifications (`erp_PX_CAT_G1V2`).
- **`Gold.Fact_Sales`**: Transactional sales fact view linking `crm_sales_details` to `Gold.Dim_Customers` and `Gold.Dim_Products` via deterministic surrogate keys (`Customer_Key`, `Product_Key`).

---

## 📂 Repository Structure

```text
data-warehouse-project/
├── datasets/                          # Raw CRM & ERP CSV source files
│   ├── CUST_AZ12.csv
│   ├── LOC_A101.csv
│   ├── PX_CAT_G1V2.csv
│   ├── cust_info.csv
│   ├── prd_info.csv
│   └── sales_details.csv
├── docs/                              # Architecture, data flow, and integration diagrams
│   ├── DATAWAREHOUSE Architecture.pdf
│   ├── Data Flow Model.pdf
│   └── Integration model.pdf
├── scripts/                           # Modular T-SQL DDL and ETL stored procedures
│   ├── initial_database.sql
│   ├── DHW_Bronze_DDL_Script.sql
│   ├── proc_load_bronze.sql
│   ├── ddl_silver.sql
│   ├── proc_load_silver.sql
│   └── ddl_gold.sql
├── tests/                             # Data profiling & quality audit scripts
│   └── quality_checks_silver.sql
└── README.md

These insights empower stakeholders with key business metrics, enabling strategic decision-making.
