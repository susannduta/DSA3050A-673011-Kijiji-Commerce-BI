# Model design

Screenshot: `screenshots/model_view.png`.

## 1. Fact and dimension tables 

| Table | Role | Grain | Key | Notes |
|---|---|---|---|---|
| **order_lines** | **Fact – sales** | One row per order line; 36,073 | LineID | Order header attributes in OrderDate, StoreID, CustomerID, SalesChannel, PaymentMethod, OrderStatus were merged in Power Query from the `orders` staging query. OrderID stays as a *degenerate dimension* for counting orders. ReturnedQty is pre-aggregated per line |
| **returns** | Fact – return events | One row per return; 2,353 | ReturnID | Used for return reasons and return-event timing |
| **monthly_targets** | Fact – targets | One row per store per month; 288 | TargetID (StoreID + MonthStart) | Kept at its own grain; never joined to order lines |
| **Calendar** | Conformed date dimension | One row per day, 01 Jan 2024 – 31 Jan 2026 | Date | DAX calculated table; marked as the date table |
| **stores** | Conformed dimension | One row per store; 12 | StoreID | Shared by sales and targets |
| **customers** | Dimension | One row per customer; 2,200 | CustomerID | |
| **products** | Dimension | One row per product; 120 | ProductID | Holds UnitCostKES for COGS |
| **_Measures** | Measure table | 1 dummy row | – | Holds all business measures |
| **Profit Bridge** | Disconnected helper table | 4 rows | Step | Drives the profit waterfall through explicit DAX; deliberately not related to anything |
| `orders` | Staging query (**load disabled**) | One row per order | OrderID | Cleaned in Power Query, then merged into order_lines |

Why not a single flattened table? Products, customers, stores and dates are shared descriptive attributes, so keeping them as dimensions avoids repeating them on 36k rows. More importantly, targets and returns have **different grains** from sales and must stay separate facts.

## 2. Relationships

| Name | From many | To one | Cardinality | Cross-filter | Active | Purpose |
|---|---|---|---|---|---|---|
| Sales by Order Date | order_lines[OrderDate] | Calendar[Date] | Many-to-one (*:1) | Single (Calendar → order_lines) | **Yes** | Order date is the commercial timeline for every sales KPI |
| Sales to Store | order_lines[StoreID] | stores[StoreID] | *:1 | Single | Yes | Store / region / store-type analysis |
| Sales to Customer | order_lines[CustomerID] | customers[CustomerID] | *:1 | Single | Yes | Segment, county and acquisition channel |
| Sales to Product | order_lines[ProductID] | products[ProductID] | *:1 | Single | Yes | Category / brand; COGS via `RELATED(products[UnitCostKES])` |
| Returns to Order Line | returns[LineID] | order_lines[LineID] | *:1 | Single (order_lines → returns) | Yes | Return reasons follow every sales filter (date, store, product, channel) |
| Targets to Store | monthly_targets[StoreID] | stores[StoreID] | *:1 | Single | Yes | Store filter applies to targets |
| Targets to Month | monthly_targets[MonthStart] | Calendar[Date] | *:1 | Single | Yes | Year / month filters apply to targets |
| Returns by Return Date | returns[ReturnDate] | Calendar[Date] | *:1 | Single | **No (inactive)** | Return-event timing only, switched on inside one measure with `USERELATIONSHIP` |

* **All relationships are one-to-many with single-direction filtering** (dimension → fact). There is **no bidirectional filter and no circular path**.
* Power BI's auto-detected relationships were deleted and rebuilt deliberately. Auto-detect had created a bidirectional **one-to-one** returns ↔ order_lines link, which is wrong for return events.
* The inactive ReturnDate relationship would create a second path Calendar → returns, so it is kept inactive. The measure `Units Returned (Return Date)` activates it with `USERELATIONSHIP` and disables the order-date path with `CROSSFILTER(…, NONE)`. The two timelines are never mixed.

## 3. Calendar

```DAX
Calendar =
ADDCOLUMNS (
    CALENDAR ( DATE ( 2024, 1, 1 ), DATE ( 2026, 1, 31 ) ),
    "Year", YEAR ( [Date] ),
    "Quarter", "Q" & QUARTER ( [Date] ),
    "Month Number", MONTH ( [Date] ),
    "Month Name", FORMAT ( [Date], "mmm" ),
    "Year-Month", FORMAT ( [Date], "yyyy-mm" ),
    "YearMonthKey", YEAR ( [Date] ) * 100 + MONTH ( [Date] ),
    "Month Start", DATE ( YEAR ( [Date] ), MONTH ( [Date] ), 1 ),
    "Is Order Period", [Date] <= DATE ( 2025, 12, 31 )
)
```

* Contains every date from the first order on 01 Jan 2024 to the last return on 29 Jan 2026, with no gaps.
* **Month Name is sorted by Month Number**, and **Year-Month by YearMonthKey**, so months never sort alphabetically.
* **Marked as date table** Date column is the key; table data category *Time*. Auto date/time is switched off, so no hidden LocalDateTables.
* **Which date drives revenue:** the *active* relationship on **order_lines[OrderDate]**. Returns are valued against their original order date, so Net Revenue = Net Sales − Returns uses one consistent timeline. Return-event timing; ReturnDate is available separately and clearly labelled.
* January 2026 exists only for return dates. A report-level filter `Is Order Period = TRUE` keeps slicers to 2024–2025.

## 4. Granularity and safety

| Risk | How it is prevented | Proof |
|---|---|---|
| Several returns per LineID multiplying line revenue | Returns are **grouped by LineID in Power Query** `Grouped Returns By Line` before being merged into order_lines. returns relates to order_lines many-to-one, so the fact is never expanded | order_lines rows = distinct LineID = 36,073; Σ ReturnedQty = Σ returns[ReturnQty] = 4,067, `VAL_05`; ReturnRecords max = 1, `PQ_08` |
| Counting an OrderID once per line | `Completed Orders = DISTINCTCOUNT(order_lines[OrderID])` under the completed filter | Order O000001 has 4 lines → Completed Orders = 1 ,`VAL_01`; total 11,564 = completed orders in orders.csv |
| Targets duplicated across transactions | Targets stay in their own fact at store-month grain, related only to stores and Calendar. `Revenue Target` = `SUM(monthly_targets[RevenueTargetKES])` | Measure total = raw sum = KES 1,588,090,278, `VAL_05`; S01 Jan 2024 = KES 8,145,028 exactly as in the CSV, `VAL_04` |
| Targets distorted by filters below target grain | `Revenue Target` returns BLANK when SalesChannel, PaymentMethod, OrderStatus, product or customer filters are active, because targets have no such grain | Year 2025 + Web channel → Target Attainment = Blank, `INT_01` |
| Cancelled orders inflating sales | `KEEPFILTERS(order_lines[OrderStatus] = "Completed")` inside every sales measure | O000030 cancelled → Gross Sales blank; excluded value shown separately, `VAL_02` |
