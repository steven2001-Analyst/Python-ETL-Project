# Supermarket ETL Practice Exercises

## Project Overview

This dataset simulates a Tanzanian supermarket chain's operational data across multiple source systems. Your goal is to perform a complete ETL (Extract, Transform, Validate, Clean, Load) process using Python and pandas.

**Difficulty:** Intermediate  
**Estimated Time:** 15-25 hours  
**Technologies:** Python, pandas, NumPy, openpyxl, json, xml.etree.ElementTree, re, pathlib, logging, pyodbc

---

## Dataset Summary

| Source | Format | Records | Location |
|--------|--------|---------|----------|
| POS Sales | CSV (36 monthly files) | ~276,000 | `raw_data/pos/` |
| Products | Excel | 1,000 | `raw_data/excel/products.xlsx` |
| Inventory | Excel | ~324,000 | `raw_data/excel/inventory.xlsx` |
| Promotions | Excel | 87 | `raw_data/excel/promotions.xlsx` |
| Customers | JSON | 30,000 | `raw_data/json/customers.json` |
| Stores | JSON | 18 | `raw_data/json/stores.json` |
| Suppliers | JSON | 150 | `raw_data/json/suppliers.json` |
| Employees | JSON | 116 | `raw_data/json/employees.json` |
| Payments | XML | ~275,000 | `raw_data/xml/payments.xml` |
| Supplier Purchases | Access (.accdb) + CSV | ~17,800 | `raw_data/access/` |
| POS Error Log | Text (.log) | ~30,000 | `raw_data/logs/` |

---

## Level 1 — Extract

### Exercise 1: Read All Monthly POS CSV Files
Read all 36 POS CSV files (`POS_2024_01.csv` through `POS_2026_12.csv`) and combine them into a single DataFrame.

**Hints:**
- Use `pathlib.Path` to find all CSV files
- Use `pd.concat()` to combine DataFrames
- Be careful with date parsing (some dates are in different formats)

**Expected Output:** A single DataFrame with ~276,000 rows.

### Exercise 2: Read Products from Excel
Read the `Products` worksheet from `products.xlsx`.

**Hints:**
- Use `pd.read_excel()`
- The worksheet name is `Products`

### Exercise 3: Read Inventory from Excel
Read the `Inventory` worksheet from `inventory.xlsx`.

**Hints:**
- The file is large (~324,000 rows); use `dtype` parameter for better performance
- Check for negative closing stock values (data quality issue)

### Exercise 4: Read Customers from JSON
Read the `customers` array from `customers.json`.

**Hints:**
- Use `pd.read_json()` or `json.load()` + `pd.DataFrame()`
- The structure is `{"customers": [{...}, {...}]}`

### Exercise 5: Read Stores from JSON
Read the `stores` array from `stores.json`.

### Exercise 6: Read Suppliers from JSON
Read the `suppliers` array from `suppliers.json`.

### Exercise 7: Parse Payments XML
Parse the `payments.xml` file and convert to a DataFrame.

**Hints:**
- Use `xml.etree.ElementTree` to parse
- The file is large (~92 MB); consider streaming or chunked parsing
- Structure: `<payments><payment><PaymentID>...</PaymentID>...</payment></payments>`

### Exercise 8: Extract Supplier Purchases from Access
Extract data from the `supplier_purchases.accdb` file using pyodbc.

**Hints:**
- **Windows:** Use `Driver={Microsoft Access Driver (*.mdb, *.accdb)};DBQ=path;`
- **Linux:** Install `mdbtools` and use `Driver={MDBTools};DBQ=path;`
- The `.accdb` file contains a `Suppliers` table for practicing connection
- Complete data for all 4 tables is in the CSV files:
  - `suppliers.csv`
  - `purchase_orders.csv`
  - `purchase_order_items.csv`
  - `supplier_payments.csv`

**Example (Windows):**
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
```

### Exercise 9: Read and Parse the POS Error Log
Parse the `pos_system_errors.log` file using regular expressions.

**Log format:**
```
2025-01-03 08:14:21 | POS-STORE-003 | WARNING | Payment timeout | Transaction TXN202501030014
```

**Hints:**
- Use `re` module to parse each line
- Extract: timestamp, source, log level, message, detail
- Some lines may have no detail section
- Convert to a DataFrame for analysis

**Expected columns:** `timestamp`, `source`, `level`, `message`, `detail`

---

## Level 2 — Transform

### Exercise 10: Standardize Text Fields
Standardize inconsistent text in the POS data:
- StoreID: `S001`, `s001`, `S001 ` → `S001`
- TransactionType: `SALE`, `sale`, `Sale` → `SALE`
- Remove leading/trailing whitespace

**Hints:**
- Use `.str.upper()`, `.str.strip()`, `.str.title()`
- Use `.replace()` with a mapping dictionary

### Exercise 11: Convert Dates
Parse the `TransactionDate` column which has multiple formats:
- `2025-01-15` (YYYY-MM-DD)
- `15/01/2025` (DD/MM/YYYY)
- `15-01-2025` (DD-MM-YYYY)

**Hints:**
- Use `pd.to_datetime()` with `format='mixed'` or try multiple formats
- Or write a custom parser using `datetime.strptime()`

### Exercise 12: Convert Numeric Columns
Fix numeric columns that have data quality issues:
- `Quantity` stored as string → integer
- `UnitPrice` stored as string → float
- `TotalAmount` with comma decimal separator (e.g., `"1,500.00"`) → float
- `DiscountAmount` with blank values → 0 or NaN

**Hints:**
- Use `pd.to_numeric()` with `errors='coerce'`
- Use `.str.replace(',', '.')` for decimal separators

### Exercise 13: Remove Duplicate Transactions
Identify and remove duplicate transactions.

**Hints:**
- Check for exact duplicates using `df.duplicated()`
- Check for duplicate TransactionIDs
- Consider near-duplicates (same date, store, product, quantity, amount)

### Exercise 14: Handle Missing Values
Handle missing values in:
- `CustomerID` (walk-in customers — leave as NULL or use a default like `WALKIN`)
- `CashierID` (investigate — should not be NULL)
- `PaymentID` (investigate — should not be NULL)
- `PromotionID` (NULL is valid — no promotion applied)

**Hints:**
- Use `df.isnull().sum()` to count missing values
- Use `df.fillna()` for imputation
- Document your decisions

### Exercise 15: Calculate Gross Sales
Add a `GrossSales` column: `Quantity × UnitPrice`

### Exercise 16: Calculate Net Sales
Add a `NetSales` column: `GrossSales - DiscountAmount`

### Exercise 17: Calculate Profit
Join with Products table to get `CostPrice`, then calculate:
- `CostAmount = Quantity × CostPrice`
- `Profit = NetSales - CostAmount`

### Exercise 18: Standardize Payment Methods
Standardize payment method names in the Payments data:
- `Cash`, `cash`, `CASH` → `Cash`
- `M-Pesa`, `mpesa`, `M-PESA` → `M-Pesa`

---

## Level 3 — Validate

### Exercise 19: Check Duplicate TransactionIDs
Verify that TransactionIDs are unique. Report any duplicates.

### Exercise 20: Check Missing ProductIDs
Find transactions where `ProductID` is missing or empty.

### Exercise 21: Check Invalid CustomerIDs
Find transactions where `CustomerID` does not exist in the Customers table.

**Hint:** Use `isin()` or `merge()` with `indicator=True`.

### Exercise 22: Check Invalid StoreIDs
Find transactions where `StoreID` does not exist in the Stores table.

### Exercise 23: Check Invalid SupplierIDs
Find products where `SupplierID` does not exist in the Suppliers table.

### Exercise 24: Check Negative Quantities
Find transactions with negative quantities that are NOT returns (TransactionType != RETURN).

### Exercise 25: Check Invalid Prices
Find transactions where:
- `UnitPrice <= 0`
- `UnitPrice` differs significantly from `Products.SellingPrice`
- `TotalAmount` doesn't match `Quantity × UnitPrice - Discount + Tax`

### Exercise 26: Check Payment Mismatches
Compare POS transaction amounts with payment amounts. Report mismatches where:
- `Payments.AmountPaid` differs from `POS_Sales.TotalAmount`
- Payment exists but transaction doesn't
- Transaction exists but payment doesn't

---

## Level 4 — Integration

### Exercise 27: Combine All Monthly POS Files
Combine all 36 monthly POS CSV files into a single clean dataset.

### Exercise 28: Join POS with Products
Join the POS data with the Products table to add product details (ProductName, Category, Brand, CostPrice).

### Exercise 29: Join POS with Customers
Join with Customers to add customer details (CustomerName, LoyaltyTier, Region). Use a LEFT JOIN since some transactions are walk-in.

### Exercise 30: Join POS with Stores
Join with Stores to add store details (StoreName, StoreType, Region).

### Exercise 31: Join POS with Employees
Join with Employees to add cashier details (EmployeeName). Note: some CashierIDs may be invalid.

### Exercise 32: Join POS with Promotions
Join with Promotions to add promotion details. Use a LEFT JOIN since most transactions have no promotion.

### Exercise 33: Compare POS Transactions with Payments
Verify that each transaction has a corresponding payment record and the amounts match.

### Exercise 34: Compare Inventory Sales with POS Sales
For each store-product-month combination, compare:
- `Inventory.SoldQuantity` vs actual POS sales quantity
- Identify discrepancies

### Exercise 35: Connect Supplier Purchases with Products
Join PurchaseOrderItems with Products to verify:
- ProductIDs are valid
- UnitCost matches Products.CostPrice
- Calculate total procurement cost by supplier

---

## Level 5 — Data Quality

### Exercise 36: Create a Rejected-Record Dataset
Create a dataset of records that failed validation:
- Invalid foreign keys
- Negative quantities (non-return)
- Missing required fields
- Duplicate TransactionIDs
- Amount mismatches

Save to `rejected_data/rejected_records.csv`.

### Exercise 37: Create a Data-Quality Report
Generate a report summarizing data quality issues:
- Total records processed
- Records with missing values (by column)
- Duplicate records
- Invalid foreign keys
- Numeric anomalies
- Date format issues

Save to `processed_data/data_quality_report.txt`.

### Exercise 38: Count Missing Values by Column
For each table, count missing values by column and identify patterns.

### Exercise 39: Count Duplicate Records
Count duplicate records in:
- POS Sales (by TransactionID)
- Payments (by PaymentID)
- Inventory (by StoreID + ProductID + InventoryDate)

### Exercise 40: Identify Invalid Foreign Keys
Check all foreign key relationships and list invalid references:
- POS_Sales.ProductID → Products.ProductID
- POS_Sales.CustomerID → Customers.CustomerID
- POS_Sales.StoreID → Stores.StoreID
- POS_Sales.CashierID → Employees.EmployeeID
- POS_Sales.PromotionID → Promotions.PromotionID
- Products.SupplierID → Suppliers.SupplierID

### Exercise 41: Identify Suspicious Transactions
Flag transactions that meet any of these criteria:
- Quantity > 50 (bulk purchases)
- TotalAmount > 500,000 TZS (high value)
- DiscountAmount > 20% of gross
- Transaction at unusual hours (< 7am or > 10pm)
- Multiple transactions with same CustomerID within 1 minute

### Exercise 42: Generate an ETL Processing Summary
Create a final summary report like:

```
====================================
SUPERMARKET ETL PROCESSING REPORT
====================================

POS Records Extracted:       276,313
Duplicates Removed:            2,026
Invalid Records:                 804
Missing Values Fixed:          4,731
Invalid Product IDs:             ~25
Invalid Customer IDs:            ~20
Invalid Store IDs:               ~22
Payment Mismatches:              545
Clean Records Loaded:        ~273,000
Rejected Records:                804
```

Save to `processed_data/etl_summary_report.txt`.

---

## Additional Challenge Exercises

### Challenge A: Time Series Analysis
- Analyze sales trends by month, day of week, and hour
- Identify seasonal patterns (Ramadan, Eid, Christmas, Back-to-school)
- Compare performance across store types

### Challenge B: Customer Analytics
- RFM Analysis (Recency, Frequency, Monetary)
- Customer segmentation by loyalty tier
- Churn analysis (customers who haven't purchased in 90+ days)

### Challenge C: Inventory Optimization
- Identify products with consistent stockouts
- Calculate optimal reorder points based on sales velocity
- Identify slow-moving products (high stock, low sales)

### Challenge D: Supplier Performance
- On-time delivery rate (ExpectedDate vs actual receipt)
- Supplier ranking by TotalAmount purchased
- Payment terms compliance analysis

### Challenge E: Error Log Analytics
- Parse the error log and categorize errors by type
- Identify stores with the most errors
- Find time periods with elevated error rates
- Correlate errors with peak business hours

---

## Tips for Success

1. **Start small:** Begin with one month of POS data, then scale up
2. **Document everything:** Keep track of data quality decisions
3. **Use logging:** Implement Python's `logging` module for ETL tracking
4. **Validate incrementally:** Check data after each transformation
5. **Save intermediate results:** Save cleaned data to `processed_data/`
6. **Handle memory:** For large files (payments.xml, inventory.xlsx), use chunked processing
7. **Use type hints:** Add type hints to your ETL functions for clarity
8. **Write unit tests:** Test your transformation functions with sample data

---

## File Output Structure

```
processed_data/
├── pos_combined.csv          # All POS data combined
├── pos_clean.csv             # Cleaned POS data
├── payments_clean.csv        # Cleaned payment data
├── inventory_clean.csv       # Cleaned inventory data
├── data_quality_report.txt   # DQ summary
└── etl_summary_report.txt    # ETL summary

rejected_data/
├── rejected_records.csv      # Records that failed validation
├── invalid_foreign_keys.csv  # FK violations
└── duplicates.csv            # Duplicate records

final_data/
├── pos_final.csv             # Final clean dataset with all joins
├── sales_summary.xlsx        # Summary analytics
└── customer_analytics.xlsx   # Customer insights
```

Good luck with your ETL journey!
