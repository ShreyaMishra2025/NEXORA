# NEXORA – End-to-End Data Warehouse

**A SQL Server Data Engineering Project | CRM & ERP Data Integration | Medallion Architecture**

NEXORA is an end-to-end data warehousing project designed to integrate raw business data from CRM and ERP source systems into a centralized analytical data warehouse using SQL Server.

The project follows the Medallion Architecture (Bronze, Silver, and Gold layers) to ingest, clean, transform, and organize data for business reporting and analytics.

## 🎯 Project Objective

The primary objective of NEXORA is to build a modern data warehouse that consolidates sales-related data from multiple source systems and transforms it into a structured, reliable, and analysis-ready format.

### Key Objectives
- Integrate data from CRM and ERP systems.
- Build a structured data warehouse using SQL Server.
- Implement ETL pipelines for data ingestion and transformation.
- Clean and standardize raw datasets.
- Design Fact and Dimension tables using Star Schema.
- Prepare business-ready data for analytical reporting.

## 🏗️ Data Architecture

NEXORA follows the **Medallion Architecture**, consisting of three data layers:

### 1. Bronze Layer – Raw Data
- Stores raw data directly from CRM and ERP CSV files.
- Maintains source data with minimal modifications.
- Acts as the initial data ingestion layer.

### 2. Silver Layer – Cleaned Data
- Performs data cleansing and standardization.
- Handles missing values and data quality issues.
- Resolves inconsistencies and prepares integrated datasets.

### 3. Gold Layer – Business-Ready Data
- Organizes transformed data into Fact and Dimension tables.
- Implements Star Schema for analytical queries.
- Provides structured data for reporting and business insights.

## 🔄 ETL Workflow

The project implements the following ETL workflow:

1. **Extract:** Read raw CRM and ERP datasets from CSV files.
2. **Load:** Ingest source data into the Bronze layer.
3. **Transform:** Clean, validate, standardize, and integrate data in the Silver layer.
4. **Model:** Build business-oriented Fact and Dimension tables in the Gold layer.
5. **Analyze:** Execute SQL queries to generate business insights.

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| SQL Server | Data warehouse database |
| SQL | Data extraction, transformation, and analysis |
| SSMS | Database management and SQL execution |
| CSV | Source data format |
| Git & GitHub | Version control and project management |
| draw.io | Architecture and data model diagrams |

## 📂 Project Structure

```text
NEXORA/
│
├── 00_setup/
│
├── 01_datasets/
│   ├── source_crm/
│   └── source_erp/
│
├── 02_docs/
│
├── 03_scripts/
│   ├── init_database.sql
│   ├── bronze/
│   ├── silver/
│   └── gold/
│
├── 04_tests/
│
└── README.md
```

## 📊 Business Analytics

The warehouse is designed to support analysis in three major areas:

- **Customer Behavior:** Understand customer information and purchasing patterns.
- **Product Performance:** Identify product categories and sales performance.
- **Sales Trends:** Analyze revenue and sales patterns.

These insights can help businesses understand their performance and make informed decisions.

## 📋 Project Requirements

- SQL Server installation and configuration.
- SQL Server Management Studio (SSMS).
- CRM and ERP source datasets.
- Git for version control.

Refer to the `00_setup` directory for setup instructions.

## 🚀 Getting Started

1. Clone this repository:

```bash
git clone https://github.com/ShreyaMishra2025/NEXORA.git
```

2. Open the project in your local environment.

3. Follow the setup instructions in `00_setup`.

4. Configure the source CSV file paths in the Bronze loading script.

5. Execute `03_scripts/init_database.sql`.

6. Run the Bronze, Silver, and Gold layer scripts in the appropriate order.

7. Execute the data quality checks in `04_tests`.

8. Explore the Gold layer using analytical SQL queries.

## 📚 Learning Outcomes

Through this project, the following Data Engineering concepts are explored:

- Data Warehouse Architecture
- ETL Pipeline Development
- Medallion Architecture
- Data Cleaning and Transformation
- Data Integration
- Fact and Dimension Modeling
- Star Schema
- Data Quality Testing
- SQL-Based Analytics

## 👩‍💻 Author

**Shreya Mishra**

B.Tech Information Technology | Aspiring Data Engineer

[GitHub](https://github.com/ShreyaMishra2025)

---

⭐ If you find this project useful, feel free to explore and share your feedback.
