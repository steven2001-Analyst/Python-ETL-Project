# Supermarket ETL Project

A realistic, intermediate-level **Point-of-Sale (POS) dataset** for a Tanzanian supermarket chain, designed for practicing Python ETL (Extract, Transform, Validate, Clean, Load) with pandas.

## Overview

This project simulates operational data exported from multiple real-world business systems of a supermarket chain operating in Tanzania. The data spans **January 2024 to December 2026** and contains intentional data quality issues for realistic ETL practice.

**Currency:** TZS (Tanzanian Shilling)  
**Total POS Records:** ~276,000 across 36 monthly CSV files

## Project Structure

```
supermarket_etl_project/
│
├── raw_data/
│   ├── pos/                          # 36 monthly POS CSV files (Jan 2024 - Dec 2026)
│   │   ├── POS_2024_01.csv
│   │   ├── POS_2024_02.csv
│   │   ├── ...
│   │   └── POS_2026_12.csv
│   │
│   ├── excel/
│   │   ├── products.xlsx             # 1,000 products
│   │   ├── inventory.xlsx            # ~324,000 inventory records
│   │   └── promotions.xlsx           # 87 promotions
│   │
│   ├── json/
│   │   ├── customers.json            # 30,000 customers
│   │   ├── stores.json               # 18 stores
│   │   ├── suppliers.json            # 150 suppliers
│   │   └── employees.json            # 116 employees (cashiers)
│   │
│   ├── xml/
│   │   └── payments.xml              # ~275,000 payment records
│   │
│   ├── access/
│   │   ├── supplier_purchases.accdb  # Microsoft Access database
│   │   ├── suppliers.csv             # 100 suppliers (Access table data)
│   │   ├── purchase_orders.csv       # ~2,261 purchase orders
│   │   ├── purchase_order_items.csv  # ~14,037 PO line items
│   │   └── supplier_payments.csv     # ~1,745 supplier payments
│   │
│   └── logs/
│       └── pos_system_errors.log     # ~30,000 log entries
│
├── processed_data/                   # (empty - for learner's output)
├── rejected_data/                    # (empty - for learner's output)
├── final_data/                       # (empty - for learner's output)
│
├── documentation/
│   ├── data_dictionary.xlsx          # Column definitions for all tables
│   ├── data_relationships.xlsx       # Foreign key relationships
│   └── etl_exercises.md              # 42 progressive ETL exercises
│
└── README.md                         # This file
```

## Data Sources

### POS Sales (CSV) — The Main Dataset
- **36 monthly files** covering Jan 2024 – Dec 2026
- **~276,000 transaction records** total
- **15 columns** per file
- Realistic shopping patterns:
  - Higher volume on Friday, Saturday, Sunday
  - Peak hours: 07:00-10:00, 12:00-14:00, 17:00-21:00
  - Seasonal effects: Ramadan, Eid, Christmas, Back-to-school
  - Fast-moving products sell more frequently
  - Large stores have more transactions

### Products (Excel)
- 1,000 products across 4 categories: Food & Grocery, Household, Fresh Produce, Stationery
- Realistic Tanzanian supermarket products with TZS pricing
- 12 columns including cost price, selling price, supplier, tax rate

### Inventory (Excel)
- ~324,000 monthly inventory snapshots
- 500 products × 18 stores × 36 months
- Stock movement: Opening + Received - Sold + Returned - Damaged = Closing

### Customers (JSON)
- 30,000 customers with Tanzanian names
- Loyalty tiers: Silver, Gold, Platinum, Diamond
- 13 attributes per customer

### Stores (JSON)
- 18 stores across 10 Tanzanian regions
- Store types: Hypermarket, Large Supermarket, Medium Supermarket, Express Store

### Suppliers (JSON)
- 150 suppliers with various types (Food, Beverage, Dairy, Household, etc.)
- 12 attributes per supplier

### Payments (XML)
- ~275,000 payment records corresponding to POS transactions
- Payment methods: Cash, M-Pesa, Tigo Pesa, Airtel Money, CRDB Card, NMB Card, Visa, Mastercard, Bank Transfer
- Properly structured XML

### Supplier Purchases (Access Database)
- **supplier_purchases.accdb** — Microsoft Access database with a `Suppliers` table for practicing pyodbc connection
- **CSV files** — Complete data for all 4 tables:
  - Suppliers (100 records)
  - PurchaseOrders (~2,261 records)
  - PurchaseOrderItems (~14,037 records)
  - SupplierPayments (~1,745 records)

**Note on the .accdb file:** The Access database contains a `Suppliers` table for practicing database connection with pyodbc. The complete supplier purchases data (all 4 tables) is provided as CSV files in the same directory. This allows learners to:
1. Practice connecting to an Access database with pyodbc
2. Practice loading CSV data with pandas
3. Compare both extraction methods

### POS Error Log (Text)
- ~30,000 log entries
- Format: `YYYY-MM-DD HH:MM:SS | POS-STORE-XXX | LEVEL | Message | Detail`
- Log levels: INFO, WARNING, ERROR, CRITICAL
- For practicing regex parsing and text processing

## Data Quality Issues

The dataset intentionally contains realistic data quality problems:

| Issue Type | Percentage | Examples |
|-----------|-----------|----------|
| Missing values | 1-3% | Missing CustomerID, CashierID, PaymentID |
| Duplicates | 0.5-1% | Duplicate transactions |
| Inconsistent text | ~2% | `Dar es Salaam` vs `dar es salaam` vs `DAR ES SALAAM` |
| Date format inconsistencies | ~1% | `2025-01-15`, `15/01/2025`, `15-01-2025` |
| Numeric problems | ~0.5% | Negative quantities, strings as numbers, comma decimals |
| Referential integrity | ~0.3% | Invalid ProductID, CustomerID, StoreID, etc. |

## Business Logic

Despite the data quality issues, most records follow business rules:
- `Quantity × UnitPrice` ≈ transaction value
- Products referenced by POS generally exist in Products table
- Stores referenced by POS generally exist in Stores table
- Cashiers generally belong to the correct StoreID
- Payments generally correspond to valid transactions
- Only a small percentage intentionally violates these rules

## Technology Stack

- **Python 3.10+**
- **pandas** — Data manipulation
- **NumPy** — Numerical operations
- **openpyxl** — Excel file reading/writing
- **json** — JSON parsing
- **xml.etree.ElementTree** — XML parsing
- **re** — Regular expressions for log parsing
- **pathlib** — File path handling
- **logging** — ETL process logging
- **pyodbc** — Microsoft Access database connection

**Note:** This project does NOT use SQLite. No `.db` files are included.

## Getting Started

1. **Explore the data:**
   ```python
   import pandas as pd
   # Read one month of POS data
   df = pd.read_csv("raw_data/pos/POS_2024_01.csv")
   print(df.head())
   print(df.info())
   ```

2. **Read the documentation:**
   - `documentation/data_dictionary.xlsx` — Column definitions
   - `documentation/data_relationships.xlsx` — Table relationships
   - `documentation/etl_exercises.md` — 42 progressive exercises

3. **Start the exercises:**
   - Begin with Level 1 (Extract)
   - Progress through Transform, Validate, Integration, and Data Quality

4. **Set up your environment:**
   ```bash
   pip install pandas numpy openpyxl pyodbc
   ```

## Access Database Connection

### Windows (Microsoft Access Driver)
```python
import pyodbc
conn = pyodbc.connect(
    r'Driver={Microsoft Access Driver (*.mdb, *.accdb)};'
    r'DBQ=raw_data/access/supplier_purchases.accdb;'
)
cursor = conn.cursor()
cursor.execute("SELECT * FROM Suppliers")
for row in cursor.fetchall():
    print(row)
conn.close()
```

### Linux (MDBTools ODBC Driver)
```bash
# Install mdbtools
sudo apt install mdbtools odbc-mdbtools

# Configure ODBC
# Add to /etc/odbcinst.ini:
# [MDBTools]
# Description = MDB Tools ODBC Driver
# Driver = /usr/lib/x86_64-linux-gnu/odbc/libmdbodbc.so
```

```python
import pyodbc
conn = pyodbc.connect('DRIVER={MDBTools};DBQ=raw_data/access/supplier_purchases.accdb;')
```

### Fallback (CSV Files)
If you cannot connect to the Access database, use the CSV files directly:
```python
import pandas as pd
suppliers = pd.read_csv("raw_data/access/suppliers.csv")
purchase_orders = pd.read_csv("raw_data/access/purchase_orders.csv")
purchase_order_items = pd.read_csv("raw_data/access/purchase_order_items.csv")
supplier_payments = pd.read_csv("raw_data/access/supplier_payments.csv")
```

## Dataset Statistics

| Metric | Value |
|--------|-------|
| Total POS transactions | 276,313 |
| Number of products | 1,000 |
| Number of customers | 30,000 |
| Number of stores | 18 |
| Number of suppliers | 150 |
| Number of employees | 116 |
| Number of promotions | 87 |
| Inventory records | 324,065 |
| Payment records | 275,513 |
| Purchase orders | 2,261 |
| PO line items | 14,037 |
| Supplier payments | 1,745 |
| Error log entries | 30,211 |
| Date range | Jan 2024 – Dec 2026 |
| Currency | TZS |

## Data Quality Issues Summary

| Issue | Count |
|-------|-------|
| Missing values | ~4,700 |
| Duplicate records | ~2,000 |
| Inconsistent text | ~4,500 |
| Referential integrity violations | ~800 |
| Numeric problems | ~1,300 |
| Date format issues | ~2,200 |

## Learning Objectives

By completing this project, you will learn to:

1. **Extract** data from multiple formats (CSV, Excel, JSON, XML, Access, log files)
2. **Transform** data using pandas (standardize, convert, calculate)
3. **Validate** data against business rules
4. **Clean** data by handling missing values, duplicates, and inconsistencies
5. **Load** cleaned data into a structured format
6. **Join** multiple data sources using foreign keys
7. **Generate** data quality reports
8. **Parse** unstructured text data (logs) using regex

## License

This dataset is provided for educational purposes. Feel free to use it for learning, teaching, and practice.

---

**Happy ETL'ing!** 🚀
