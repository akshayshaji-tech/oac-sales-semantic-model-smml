# Retail Sales Analytics – Oracle Analytics Cloud Semantic Model

An end-to-end Business Intelligence project built using **Oracle Autonomous Data Warehouse (ADW)**, **Oracle Analytics Cloud (OAC)**, Oracle SQL, and GitHub.

The project demonstrates dimensional data warehouse development, enterprise-style semantic modelling, analytical calculations, data validation, and version control of semantic model artifacts.

**Project Status:** Core data warehouse and semantic model development completed. Documentation and repository consolidation in progress.

## 1. Project Overview

The objective is to develop a reusable semantic model that transforms retail sales data into business-ready information for analytical reporting.

The project covers:

- Dimensional data warehouse design and implementation.
- Creation and loading of fact and dimension tables using Oracle SQL.
- Physical, Logical, and Presentation layer development in OAC Semantic Modeler.
- Logical joins, aggregation rules, and measure definitions.
- Hierarchies and time-based analytical calculations.
- SQL-based data validation and measure reconciliation.
- GitHub version control for SQL scripts, documentation, and semantic model artifacts.

## 2. Solution Architecture

```text
             Retail Sales Data
                     |
                     v
       Oracle Autonomous Data Warehouse
                     |
             Dimensional Model
                     |
          +----------+----------+
          |                     |
          v                     v
     Dimension Tables       Fact Sales
          |                     |
          +----------+----------+
                     |
                     v
          OAC Semantic Model
                     |
          +----------+----------+
          |                     |
          v                     v
     Presentation Layer    Business Measures
          |                     |
          +----------+----------+
                     |
                     v
          OAC Reports & Dashboard

       GitHub – Version Control
       SQL | Documentation | SMML
```

## 3. Technology Stack

| Technology | Purpose |
|---|---|
| Oracle Autonomous Data Warehouse | Data warehouse and data storage |
| Oracle SQL | Database development and validation |
| Oracle Analytics Cloud | Semantic modelling and analytical reporting |
| OAC Semantic Modeler | Physical, Logical, and Presentation layer development |
| GitHub | Source control and version management |
| Git | Local development, commits, and repository synchronization |

## 4. Data Warehouse Design

The warehouse follows a dimensional modelling approach using a star schema with one fact table and four dimension tables.

### Fact Table

**FACT_SALES**

**Grain:** One row per order line.

Measures and attributes include:

- Quantity
- Gross Sales
- Discount Amount
- Net Revenue
- Cost of Goods Sold (COGS)
- Order ID
- Order Line Number

### Dimension Tables

| Dimension | Description |
|---|---|
| DIM_DATE | Date, month, quarter, and year attributes |
| DIM_PRODUCT | Product, subcategory, and category details |
| DIM_CUSTOMER | Customer and customer segment |
| DIM_GEOGRAPHY | Region, country, state, and city |

### Data Model

```text
                DIM_DATE
                   |
                   |
DIM_PRODUCT --- FACT_SALES --- DIM_CUSTOMER
                   |
                   |
              DIM_GEOGRAPHY
```

### Database Record Counts

| Table | Records |
|---|---:|
| DIM_DATE | 1,096 |
| DIM_PRODUCT | 27 |
| DIM_CUSTOMER | 100 |
| DIM_GEOGRAPHY | 12 |
| FACT_SALES | 30,000 |
| **Total** | **31,235** |

## 5. OAC Semantic Model Development

The semantic model is developed using Oracle Analytics Cloud Semantic Modeler.

### Physical Layer

- Configured the ADW database object and connection pool.
- Imported the five physical database tables.
- Created physical aliases for fact and dimension tables.
- Established physical joins between the fact and dimension tables.

### Logical Layer

Created the following logical tables:

- Dim Date
- Dim Product
- Dim Customer
- Dim Geography
- Fact Sales

Implemented:

- Logical table mappings to physical aliases.
- Logical primary keys.
- Fact-to-dimension joins.
- Many-to-one relationship configuration.
- Measure aggregation rules.
- Logical calculated columns.

### Presentation Layer

Created the **Sales Analytics** subject area with five presentation tables:

- Date
- Product
- Customer
- Geography
- Sales

Organized business-facing attributes and measures for analytical consumption while excluding unnecessary technical fact-table columns.

## 6. Analytical Measures and Calculations

### Core Business Measures

- Quantity
- Gross Sales
- Discount Amount
- Net Revenue
- COGS
- Order Count
- Gross Margin
- Gross Margin %
- Average Selling Price (ASP)

### Analytical Calculations

- Net Revenue – All Products
- Net Revenue – Category Total
- % of All Products
- % of Category

### Time Intelligence

- Net Revenue Previous Year (PY)
- Net Revenue YoY %
- Net Revenue Year-to-Date (YTD)
- Net Revenue Previous Year-to-Date (PYTD)
- Net Revenue Quarter Ago (QAGO)
- Net Revenue Rolling 3 Months (R3M)

## 7. Hierarchies

Implemented and tested the following dimensional hierarchies:

- **Date:** Year → Quarter → Month → Day
- **Product:** Category → Subcategory → Product
- **Geography:** Region → Country → State → City

Hierarchies support drill-down analysis across different levels of business dimensions.

## 8. Data Validation and Reconciliation

SQL-based validation was performed against the ADW fact and dimension tables.

Validation activities included:

- Fact and dimension record-count verification.
- Fact-to-dimension reference checks.
- Logical model relationship testing.
- Measure aggregation validation.
- Calculated measure testing.
- Time-intelligence calculation testing.
- Hierarchy drill-down testing.

Core and derived measures were reconciled between OAC and ADW SQL results, including:

- Net Revenue
- Quantity
- Order Count
- Gross Sales
- Discount Amount
- COGS
- Gross Margin
- Gross Margin %
- Average Selling Price

## 9. Analytics and Reporting

An executive dashboard was developed in OAC to demonstrate the semantic model's analytical capabilities.

The dashboard includes:

- Net Revenue
- Gross Margin
- Order Count
- Average Selling Price
- Monthly Net Revenue trends
- Category-level revenue analysis
- Gross Margin by Category

The primary focus of the project is semantic model development and reusable business logic rather than dashboard customization.

## 10. Repository Structure

```text
oac-sales-semantic-model-smml/
│
├── physical/                 # OAC physical model artifacts
├── logical/                  # OAC logical model artifacts
├── presentation/             # OAC presentation model artifacts
│
├── sql/
│   └── adw/
│       ├── 00_admin_create_users.sql
│       ├── 01_ddl_tables.sql
│       ├── 02_load_dim_date.sql
│       ├── 03_load_dim_product.sql
│       ├── 04_load_dim_customer.sql
│       ├── 05_load_dim_geography.sql
│       ├── 06_load_fact_sales.sql
│       ├── 07_constraints_stats_grants.sql
│       └── 99_validation.sql
│
├── docs/
│   └── architecture.md
│
├── .gitignore
└── README.md
```

The Physical, Logical, and Presentation directories contain the semantic model artifacts managed through OAC Semantic Modeler's Git integration.

## 11. Reproducing the Project

The implementation sequence is:

1. Provision Oracle Autonomous Data Warehouse.
2. Configure database users and permissions.
3. Execute the SQL table creation scripts.
4. Load dimension and fact data.
5. Configure database constraints and statistics.
6. Execute data validation queries.
7. Configure the OAC connection to ADW.
8. Develop the Physical layer.
9. Develop the Logical layer and configure mappings and joins.
10. Configure measures, calculations, and hierarchies.
11. Develop the Presentation layer.
12. Validate the semantic model using OAC reports.
13. Maintain SQL scripts, documentation, and semantic model artifacts in GitHub.

## 12. Learning Objectives

This project demonstrates practical experience in:

- Dimensional data modelling and star schema design.
- Oracle SQL and database development.
- Oracle Autonomous Data Warehouse.
- Oracle Analytics Cloud semantic modelling.
- Physical, Logical, and Presentation layer architecture.
- Logical joins and aggregation rules.
- Business calculations and time intelligence.
- Data quality validation and measure reconciliation.
- Git and GitHub source control.

---

**Author:** Akshay Shaji

**Project:** Retail Sales Analytics – OAC Semantic Model
