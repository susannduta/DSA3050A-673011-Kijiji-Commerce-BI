# DAX measure catalogue (Part C)

All calculations are **measures** in the `_Measures` table including `Profit Bridge Value` in the disconnected `Profit Bridge` table. Ratios use `DIVIDE`. KES measures use the format `KES #,0` and rates use `0.0%`.

## 1. Filter-context choices

1. **`KEEPFILTERS(order_lines[OrderStatus] = "Completed")` in every sales measure.** A plain boolean filter inside `CALCULATE` would *overwrite* an existing OrderStatus filter. A user who sliced on Cancelled would then still see completed sales. `KEEPFILTERS` *intersects* instead, so Completed ∩ Cancelled = blank. Every other filter in date, store, channel, product, customer still flows in normally.
2. **Target grain protection in `Revenue Target`.** Targets exist only per store-month. The measure returns BLANK when `ISFILTERED` or `ISCROSSFILTERED` detects a filter on SalesChannel, PaymentMethod, OrderStatus, products or customers. Without this, a channel slicer would show the *full* store target against *one channel's* revenue, giving a falsely low attainment. Store, region, year and month filters reach targets through the relationships Targets → stores and Targets → Calendar, so a single store-month returns exactly one target row ,`VAL_04`.
3. **Order-date vs return-date timeline.** The active Calendar relationship is on OrderDate, so Returns Value is attributed to the original sale month, and Net Revenue uses one consistent timeline. `Units Returned (Return Date)` uses `USERELATIONSHIP(returns[ReturnDate], Calendar[Date])` together with `CROSSFILTER(order_lines[OrderDate], Calendar[Date], NONE)`. The return-event view therefore never mixes the two date definitions.

Also: **`DISTINCTCOUNT(order_lines[OrderID])`** counts orders, not lines. `RELATED(products[UnitCostKES])` brings cost from the product dimension row by row inside `SUMX`. The `SUMX` iterators compute line-level products (qty × price × discount) before summing, which is the correct order of operations.

## 2. Measures

### Gross Sales
*Folder:* 1 Sales Waterfall · *Unit:* KES · *Format:* `KES #,0` · *Filters / rules:* Status = Completed; responds to date, store, product, customer and channel filters

Quantity × unit selling price before discount, completed orders only.

```DAX
Gross Sales =
CALCULATE (
    SUMX ( order_lines, order_lines[Quantity] * order_lines[UnitPriceKES] ),
    KEEPFILTERS ( order_lines[OrderStatus] = "Completed" )
)
```

### Net Sales Before Returns
*Folder:* 1 Sales Waterfall · *Unit:* KES · *Format:* `KES #,0` · *Filters / rules:* Completed only

Sales after line discount, before returns. Blank discounts are 0.

```DAX
Net Sales Before Returns =
CALCULATE (
    SUMX (
        order_lines,
        order_lines[Quantity] * order_lines[UnitPriceKES] * ( 1 - order_lines[DiscountPct] / 100 )
    ),
    KEEPFILTERS ( order_lines[OrderStatus] = "Completed" )
)
```

### Discount Amount
*Folder:* 1 Sales Waterfall · *Unit:* KES · *Format:* `KES #,0` · *Filters / rules:* Inherits completed filter

Gross Sales − Net Sales Before Returns the discount step of the waterfall.

```DAX
Discount Amount =
[Gross Sales] - [Net Sales Before Returns]
```

### Discount Rate %
*Folder:* 1 Sales Waterfall · *Unit:* % · *Format:* `0.0%` · *Filters / rules:* DIVIDE avoids divide-by-zero

Discount as a share of gross sales.

```DAX
Discount Rate % =
DIVIDE ( [Discount Amount], [Gross Sales] )
```

### Returns Value
*Folder:* 2 Returns and Profitability · *Unit:* KES · *Format:* `KES #,0` · *Filters / rules:* Completed only; returns valued on original order date

ReturnedQty × UnitPrice × (1 − Discount/100). Shown as a positive value and subtracted exactly once in Net Revenue.

```DAX
Returns Value =
CALCULATE (
    SUMX (
        order_lines,
        order_lines[ReturnedQty] * order_lines[UnitPriceKES] * ( 1 - order_lines[DiscountPct] / 100 )
    ),
    KEEPFILTERS ( order_lines[OrderStatus] = "Completed" )
)
```

### Net Revenue
*Folder:* 2 Returns and Profitability · *Unit:* KES · *Format:* `KES #,0` · *Filters / rules:* Completed only

Net Sales Before Returns − Returns Value. Shipping is excluded.

```DAX
Net Revenue =
[Net Sales Before Returns] - [Returns Value]
```

### COGS
*Folder:* 2 Returns and Profitability · *Unit:* KES · *Format:* `KES #,0` · *Filters / rules:* Completed only; RELATED to products

(Quantity − ReturnedQty) × product UnitCostKES. Returned units are not costed.

```DAX
COGS =
CALCULATE (
    SUMX (
        order_lines,
        ( order_lines[Quantity] - order_lines[ReturnedQty] ) * RELATED ( products[UnitCostKES] )
    ),
    KEEPFILTERS ( order_lines[OrderStatus] = "Completed" )
)
```

### Gross Profit
*Folder:* 2 Returns and Profitability · *Unit:* KES · *Format:* `KES #,0` · *Filters / rules:* Completed only

Net Revenue − COGS.

```DAX
Gross Profit =
[Net Revenue] - [COGS]
```

### Gross Margin %
*Folder:* 2 Returns and Profitability · *Unit:* % · *Format:* `0.0%` · *Filters / rules:* DIVIDE

Gross Profit / Net Revenue.

```DAX
Gross Margin % =
DIVIDE ( [Gross Profit], [Net Revenue] )
```

### Returns Margin Impact
*Folder:* 2 Returns and Profitability · *Unit:* KES · *Format:* `KES #,0` · *Filters / rules:* Completed only

Gross profit lost on returned units (net price − unit cost) × returned qty.

```DAX
Returns Margin Impact =
CALCULATE (
    SUMX (
        order_lines,
        order_lines[ReturnedQty]
            * ( order_lines[UnitPriceKES] * ( 1 - order_lines[DiscountPct] / 100 ) - RELATED ( products[UnitCostKES] ) )
    ),
    KEEPFILTERS ( order_lines[OrderStatus] = "Completed" )
)
```

### Returns Value by Reason
*Folder:* 2 Returns and Profitability · *Unit:* KES · *Format:* `KES #,0` · *Filters / rules:* Completed only; order_lines filters flow to returns

Return value computed from the returns table so it can be split by ReturnReason. Total equals Returns Value.

```DAX
Returns Value (by Reason) =
CALCULATE (
    SUMX (
        returns,
        returns[ReturnQty] * RELATED ( order_lines[UnitPriceKES] ) * ( 1 - RELATED ( order_lines[DiscountPct] ) / 100 )
    ),
    KEEPFILTERS ( order_lines[OrderStatus] = "Completed" )
)
```

### Completed Orders
*Folder:* 3 Orders and Returns · *Unit:* Count · *Format:* `#,0` · *Filters / rules:* DISTINCTCOUNT on OrderID

Distinct completed OrderIDs.

```DAX
Completed Orders =
CALCULATE (
    DISTINCTCOUNT ( order_lines[OrderID] ),
    KEEPFILTERS ( order_lines[OrderStatus] = "Completed" )
)
```

### Cancelled Orders
*Folder:* 3 Orders and Returns · *Unit:* Count · *Format:* `#,0` · *Filters / rules:* Status = Cancelled

Distinct cancelled OrderIDs.

```DAX
Cancelled Orders =
CALCULATE (
    DISTINCTCOUNT ( order_lines[OrderID] ),
    KEEPFILTERS ( order_lines[OrderStatus] = "Cancelled" )
)
```

### Cancelled Gross Value Excluded
*Folder:* 3 Orders and Returns · *Unit:* KES · *Format:* `KES #,0` · *Filters / rules:* Status = Cancelled

Gross value of cancelled orders, which is excluded from all sales KPIs.

```DAX
Cancelled Gross Value (Excluded) =
CALCULATE (
    SUMX ( order_lines, order_lines[Quantity] * order_lines[UnitPriceKES] ),
    KEEPFILTERS ( order_lines[OrderStatus] = "Cancelled" )
)
```

### Average Order Value
*Folder:* 3 Orders and Returns · *Unit:* KES · *Format:* `KES #,0` · *Filters / rules:* DIVIDE

Net Revenue / Completed Orders.

```DAX
Average Order Value =
DIVIDE ( [Net Revenue], [Completed Orders] )
```

### Units Sold
*Folder:* 3 Orders and Returns · *Unit:* Units · *Format:* `#,0` · *Filters / rules:* Completed only

Units on completed lines.

```DAX
Units Sold =
CALCULATE (
    SUM ( order_lines[Quantity] ),
    KEEPFILTERS ( order_lines[OrderStatus] = "Completed" )
)
```

### Units Returned
*Folder:* 3 Orders and Returns · *Unit:* Units · *Format:* `#,0` · *Filters / rules:* Completed only

Returned units on completed lines.

```DAX
Units Returned =
CALCULATE (
    SUM ( order_lines[ReturnedQty] ),
    KEEPFILTERS ( order_lines[OrderStatus] = "Completed" )
)
```

### Return Rate %
*Folder:* 3 Orders and Returns · *Unit:* % · *Format:* `0.0%` · *Filters / rules:* DIVIDE

**Unit-based** return rate: Units Returned / Units Sold. Units are used because returns are recorded in units and a partial return of a line is common; a line-count rate would overstate returns on multi-unit lines. Financial and unit denominators are never mixed.

```DAX
Return Rate % =
DIVIDE ( [Units Returned], [Units Sold] )
```

### Return Value Rate %
*Folder:* 3 Orders and Returns · *Unit:* % · *Format:* `0.0%` · *Filters / rules:* DIVIDE

Financial return rate: Returns Value / Net Sales Before Returns.

```DAX
Return Value Rate % =
DIVIDE ( [Returns Value], [Net Sales Before Returns] )
```

### Units Returned by Return Date
*Folder:* 3 Orders and Returns · *Unit:* Units · *Format:* `#,0` · *Filters / rules:* USERELATIONSHIP + CROSSFILTER NONE

Returned units by **return-event date** activates the inactive ReturnDate relationship and switches off the order-date path.

```DAX
Units Returned (Return Date) =
CALCULATE (
    SUM ( returns[ReturnQty] ),
    USERELATIONSHIP ( returns[ReturnDate], Calendar[Date] ),
    CROSSFILTER ( order_lines[OrderDate], Calendar[Date], NONE ),
    KEEPFILTERS ( order_lines[OrderStatus] = "Completed" )
)
```

### Shipping Cost (Reporting Only)
*Folder:* 3 Orders and Returns · *Unit:* KES · *Format:* `KES #,0` · *Filters / rules:* Completed only

Shipping per line. Reporting only; never added to revenue (rule 8).

```DAX
Shipping Cost (Reporting Only) =
CALCULATE (
    SUM ( order_lines[ShippingKES] ),
    KEEPFILTERS ( order_lines[OrderStatus] = "Completed" )
)
```

### Revenue Target
*Folder:* 4 Targets · *Unit:* KES · *Format:* `KES #,0` · *Filters / rules:* Relationship to stores and Calendar only

Sum of store-month targets. BLANK when a filter below target grain in channel, payment, status, product, customer is active.

```DAX
Revenue Target =
VAR UnsupportedFilter =
    ISFILTERED ( order_lines[SalesChannel] )
        || ISFILTERED ( order_lines[PaymentMethod] )
        || ISFILTERED ( order_lines[OrderStatus] )
        || ISCROSSFILTERED ( products )
        || ISCROSSFILTERED ( customers )
RETURN
    IF ( UnsupportedFilter, BLANK (), SUM ( monthly_targets[RevenueTargetKES] ) )
```

### Target Attainment %
*Folder:* 4 Targets · *Unit:* % · *Format:* `0.0%` · *Filters / rules:* DIVIDE; blank when the target is not meaningful

Net Revenue / Revenue Target.

```DAX
Target Attainment % =
DIVIDE ( [Net Revenue], [Revenue Target] )
```

### Target Variance
*Folder:* 4 Targets · *Unit:* KES · *Format:* `KES #,0` · *Filters / rules:* Blank when the target is blank

Net Revenue − Revenue Target (negative = shortfall).

```DAX
Target Variance =
IF ( ISBLANK ( [Revenue Target] ), BLANK (), [Net Revenue] - [Revenue Target] )
```

### Months Below Target
*Folder:* 4 Targets · *Unit:* Count · *Format:* `#,0` · *Filters / rules:* Iterates the store × month combinations present in monthly_targets

Number of store-months where attainment < 100%.

```DAX
Months Below Target =
SUMX (
    SUMMARIZE ( monthly_targets, stores[StoreID], Calendar[Year-Month] ),
    IF ( [Target Attainment %] < 1, 1, 0 )
)
```

### Profit Bridge Value in table `Profit Bridge`
*Unit:* KES · disconnected table with explicit DAX

Feeds the waterfall on page 3. `Profit Bridge` is a 4-row DATATABLE of Gross sales, Discounts, Returns, Cost of goods; ordered by a hidden StepOrder column with **no relationship**. The measure reads the step on the axis with `SELECTEDVALUE` and returns the matching measure, negated for deductions. The waterfall total therefore equals Gross Profit of KES 229.2M.

```DAX
Profit Bridge Value =
VAR StepName = SELECTEDVALUE ( 'Profit Bridge'[Step] )
RETURN
    SWITCH (
        StepName,
        "Gross sales", [Gross Sales],
        "Discounts", - [Discount Amount],
        "Returns", - [Returns Value],
        "Cost of goods", - [COGS]
    )
```

## 3. Calculated tables

* `Calendar` – see `docs/model_design.md`.
* `_Measures = ROW("Value", "Measures")` – an empty host table for measures.
* `Profit Bridge = DATATABLE("Step", STRING, "StepOrder", INTEGER, {{"Gross sales",1},{"Discounts",2},{"Returns",3},{"Cost of goods",4}})`.
