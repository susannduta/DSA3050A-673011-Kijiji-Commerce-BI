# DSA3050A – Kijiji Commerce Management BI Report

**Student:** Susan Wanjiru (673011) · **Course:** DSA 3050A Business Intelligence & Data Visualisation · **Tool:** Power BI Desktop

> **Data notice:** Kijiji Commerce is a fictional Kenyan omnichannel retailer. All files are synthetic teaching data, not real customer transactions.

## 1. Scenario and aims
Management saw uneven store performance, fluctuating margins, rising returns and unclear target achievement. An earlier report overstated performance because cancelled orders and returns were handled inconsistently. This project builds a **trustworthy, refreshable** Power BI report:
inspect → import → profile → clean → model → calculate → validate → visualise → interpret → document.

## 2. Repository contents
```
README.md                      this file
index.html, app/               interactive project web app (GitHub Pages): overview, cleaning steps, model, DAX, validation, dashboard, findings
.gitignore                     excludes Power BI caches, temp files and credentials
data/raw/                      7 untouched source CSVs + DATA_DICTIONARY_AND_RULES.txt
powerbi/Kijiji_Commerce_Management_Report.pbix   final report (≈1 MB)
docs/data_profile.md           source inventory, grain, keys, profiling observations
docs/data_quality_log.md       10 data-quality issues, transformation log, before/after evidence, validation
docs/model_design.md           facts/dimensions, relationships, Calendar, grain safety
docs/dax_measures.md           every measure: DAX, purpose, unit, filters, 3 filter-context choices
docs/validation_tests.md       4 required spot checks (+2 supporting) with IDs, raw values, expected vs PBIX
docs/validation_queries.dax    DAX queries used for validation
docs/power_query_m_code.md     full M code of every query
docs/executive_summary.pdf     3-page management summary
docs/Kijiji_Commerce_Management_BI_Report.docx   full written report: the brief, Parts A–F with evidence and worked proofs, insights, recommendations, appendices
screenshots/                   PowerQuery_before_after.png, model_view.png, page_01…page_04 PNGs, page_05 drill-through, page_06 tooltip
screenshots/evidence/          profiling (PQ_*), validation (VAL_*) and interaction (INT_*) screenshots
```

## 3. Dataset inventory
| File | Rows | Grain | Key |
|---|---|---|---|
| orders.csv | 12,000 | order | OrderID |
| order_lines.csv | 36,073 | order line | LineID |
| products.csv | 120 | product | ProductID |
| customers.csv | 2,200 | customer | CustomerID |
| stores.csv | 12 | store | StoreID |
| returns.csv | 2,353 | return event | ReturnID |
| monthly_targets.csv | 288 | store × month | TargetID |

## 4. Environment, opening and refreshing
* Power BI Desktop, recent 2026 version and the report uses the PBIR format.
* Clone the repository, then open `powerbi/Kijiji_Commerce_Management_Report.pbix`.
* **To refresh on another computer:** Home → Transform data → **Edit parameters** → set `SourceFolder` to the full path of your `data/raw/` folder, ending in `\`. Then click **Refresh**.
* No credentials are stored. Data source = local CSV files.

## 5. Model sketch
```
 Calendar ──1:*──> order_lines (fact, line grain) <──1:*── stores, customers, products
 Calendar ──1:*──> monthly_targets (fact, store-month) <──1:*── stores
 order_lines ──1:*──> returns (fact, return events)
 Calendar ··1:*··> returns[ReturnDate]   (inactive)
 _Measures (measure table) · Profit Bridge (disconnected helper for the waterfall)
```
All relationships are 1:* and single-direction (dimension → fact). Calendar → order_lines[OrderDate] is the active commercial timeline. Calendar → returns[ReturnDate] is **inactive** and used only via `USERELATIONSHIP`. Details: `docs/model_design.md`.

## 6. Metric definitions for completed orders only
| Metric | Definition |
|---|---|
| Gross Sales | Σ Quantity × UnitPriceKES |
| Discount Amount | Gross Sales − Net Sales Before Returns |
| Net Sales Before Returns | Σ Quantity × UnitPriceKES × (1 − DiscountPct/100); blank discount = 0 |
| Returns Value | Σ ReturnedQty × UnitPriceKES × (1 − DiscountPct/100) – positive, subtracted once |
| Net Revenue | Net Sales Before Returns − Returns Value (shipping excluded) |
| COGS | Σ (Quantity − ReturnedQty) × UnitCostKES |
| Gross Profit / Gross Margin % | Net Revenue − COGS / (Gross Profit ÷ Net Revenue) |
| Completed Orders | DISTINCTCOUNT(OrderID) |
| Average Order Value | Net Revenue ÷ Completed Orders |
| Return Rate % | Units returned ÷ units sold (**unit-based**) |
| Revenue Target / Target Attainment % | Σ store-month targets / Net Revenue ÷ Revenue Target |

## 7. Report-page guide
1. **Executive Overview** – 5 KPI cards, monthly net revenue vs target trend, revenue by region and channel, key-insight and recommendation strips.
2. **Sales and Customers** – category using revenue vs profit, brand, store comparison with a report-page **tooltip**, customer segment, acquisition channel, top and bottom products.
3. **Returns and Profitability** – return KPIs, return value by reason, margin by category and subcategory, profit-bridge **waterfall** in gross sales → discounts → returns → cost of goods → gross profit, shown as the "Total" bar, return-rate trend.
4. **Target Monitoring and Decisions** – target KPIs, monthly actual vs target, attainment by store lowest first, store scorecard, management recommendations.
5. **Store Detail (drill-through, hidden)** – right-click any store bar → *Drill through* → *Store Detail*. Shows that store's KPIs, monthly revenue vs target, return reasons and category margins. The back-arrow button returns to the source page.
6. **Store KPIs (tooltip, hidden)** – appears when hovering store bars on pages 2 and 4.

**Design and interaction**
* Custom theme *Kijiji Teal Serif*: teal for normal values, orange to highlight problems, lowest attainment, weakest margins, largest return reasons, deductions in the waterfall, cream visual backgrounds and Georgia font.
* Three slicers on every page of Year; Store or Region; Sales Channel, Region or Category. A report-level filter keeps the Calendar to the order period 2024–2025.
* Page-navigator buttons under the header. In Power BI Desktop editing mode, hold **Ctrl** and click a button; in reading view or the Power BI Service a normal click works.
* All visuals cross-filter each other. KES and % formats throughout.

## 8. Main findings
* Net revenue **KES 820.4M**, gross profit **KES 229.2M**, margin **27.9%**, 11,564 completed orders during 2024–2025.
* Revenue flat: +1.7% in 2025; Q1 2025 dip of −11.2% vs Q1 2024.
* Electronics has the lowest margin of 24.0% vs 30.5% Office; Sports subcategory 20.2%.
* Returns: 4.7% of units, KES 40.9M value, KES 11.5M margin lost. *Wrong item* + *Late delivery* = 52.8% of return value.
* Targets: 51.7% attainment; 268 of 288 store-months missed. Central Hub 1 is lowest at 48.4%.
See `docs/executive_summary.pdf` for the five insights and four prioritised recommendations.

## 9. Known limitations
* Synthetic data. Returns are valued on the original order date. 740 orders have a customer JoinDate after the order date. Targets have no channel, product or customer grain attainment is blank under those filters. COGS uses the current unit cost.
