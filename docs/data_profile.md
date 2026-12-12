# Data profile – source inventory (Part A1)

**Data:** Kijiji Commerce, a fictional Kenyan omnichannel retailer. The records are synthetic teaching data, not real customer transactions.
**Source folder:** `data/raw/`. The CSVs are untouched; all cleaning is done in Power Query.
**How profiled:** In Power BI Desktop, Get data → Text/CSV, then Power Query Editor with **Column quality**, **Column distribution** and **Column profile** switched on, and *Column profiling based on entire data set*. Evidence is in `screenshots/evidence/PQ_*.jpg`.

## 1. Source inventory

| File | Rows | Columns | Grain | Primary key | Foreign keys | Date |
|---|---|---|---|---|---|---|
| orders.csv | 12,000 | 7 – OrderID, OrderDate, CustomerID, StoreID, SalesChannel, PaymentMethod, OrderStatus | One row per order | OrderID | CustomerID → customers, StoreID → stores | OrderDate |
| order_lines.csv | 36,073 | 7 – LineID, OrderID, ProductID, Quantity, UnitPriceKES, DiscountPct, ShippingKES | One row per order line | LineID | OrderID → orders, ProductID → products | Quantity, UnitPriceKES, DiscountPct, ShippingKES |
| products.csv | 120 | 7 – ProductID, ProductName, Category, Subcategory, UnitCostKES, ListPriceKES, Brand | One row per product | ProductID | – | UnitCostKES, ListPriceKES |
| customers.csv | 2,200 | 5 – CustomerID, CustomerSegment, County, JoinDate, AcquisitionChannel | One row per customer | CustomerID | – | JoinDate |
| stores.csv | 12 | 4 – StoreID, StoreName, Region, StoreType | One row per store | StoreID | – | – |
| returns.csv | 2,353 | 5 – ReturnID, LineID, ReturnDate, ReturnQty, ReturnReason | One row per return event | ReturnID | LineID → order_lines | ReturnDate, ReturnQty |
| monthly_targets.csv | 288 | 4 – TargetID, StoreID, MonthStart, RevenueTargetKES | One row per store per month | TargetID | StoreID → stores | MonthStart, RevenueTargetKES |
| DATA_DICTIONARY_AND_RULES.txt | – | – | Authoritative definitions and business rules | – | – | – |

Row counts for orders, order_lines, returns and monthly_targets were confirmed in Power BI: the column profile Count, `PQ_02`, `PQ_06`, and the DAX query `V5 – Grain safety`, `VAL_05_grain_safety.jpg`.

## 2. Column-level observations

| Table.Column | Valid / Error / Empty | Distinct | Observation |
|---|---|---|---|
| orders.OrderID | 100% / 0 / 0 | 12,000 distinct, 12,000 unique | Unique key, no duplicates |
| orders.OrderDate | 100% valid as **text** | 973 distinct | **Two formats**: 11,708 `yyyy-mm-dd` and 292 `dd/mm/yyyy`. Auto type detection on import would turn some into errors and silently misread others, 05/04/2025 → 4 May |
| orders.SalesChannel | 100% valid | **8 distinct** | Four valid channels plus four lower-case, space-padded variants, ` in-store `, ` web `, ` mobile app `, ` marketplace `, on 226 orders |
| orders.OrderStatus | 100% valid | 2 | Completed 11,564; Cancelled 436 |
| orders.PaymentMethod | 100% valid | 4 | M-Pesa, Card, Cash, Bank Transfer |
| order_lines.LineID | 100% valid | 36,073 distinct, 36,073 unique | Unique key |
| order_lines.DiscountPct | **99% valid, 1% empty** | 6 | **539 empty strings**; other values 0, 5, 10, 15, 20 |
| order_lines.Quantity | 100% valid | 4 | 1–4; no zero or negative values |
| order_lines.UnitPriceKES | 100% valid | 120 | Equals product list price; no zero or negative prices |
| order_lines.ShippingKES | 100% valid | 4 | 0, 150, 250, 400 |
| products.Category | 100% valid | **7 distinct, 3 unique** | ` home `, ` lifestyle `, ` office ` are case and whitespace variants of Home, Lifestyle, Office |
| products.ProductID | 100% valid | 120 unique | Unique key |
| customers.CustomerID | 100% valid | 2,200 unique | Unique key; 4 customers have no orders |
| customers.JoinDate | 100% valid | – | On 740 orders the customer's JoinDate is **after** the order date |
| stores.StoreID | 100% valid | 12 unique | 4 regions × 3 stores; 9 Retail, 3 Online Fulfilment |
| returns.LineID | 100% valid | 2,353 distinct = 2,353 rows | At most one return per line in this extract, but the model must not rely on that |
| returns.ReturnQty | 100% valid | 4 | 1–4; never above the line Quantity |
| returns.ReturnDate | 100% valid | – | 05 Jan 2024 – 29 Jan 2026; **66 returns fall in Jan 2026**, after the order period |
| monthly_targets | 100% valid | 288 unique TargetID; 12 stores × 24 MonthStart | One target per store-month; no duplicates |

## 3. Keys, nulls and duplicates summary

* **Duplicates:** none on any primary key OrderID, LineID, ProductID, CustomerID, StoreID, ReturnID, TargetID, StoreID+MonthStart.
* **Foreign-key integrity:** 0 orphan orders, 0 orphan lines, 0 orphan returns. This was confirmed after loading with a DAX `RELATED` check,`ISBLANK(RELATED(...))` = 0 for every relationship.
* **Suspected nulls:** DiscountPct blanks only. No null order dates after cleaning, `VAL_05`: Null order dates = 0.
* **Potential anomalies:** mixed date formats, categorical text variants, JoinDate after OrderDate, returns dated after 31 Dec 2025, cancelled orders that must be excluded from sales.
