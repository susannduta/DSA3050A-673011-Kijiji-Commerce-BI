# Data quality log and Power Query transformation log

Raw CSVs are never edited. Every change below is a named Power Query step in the PBIX. Open **Transform data** to see the Applied Steps. The parameter `SourceFolder` points every query at `data/raw/`.

## 1. Data-quality issues

| # | Field | Issue | Detection evidence | Power Query step | Records affected | Post-cleaning validation |
|---|---|---|---|---|---|---|
| DQ1 | orders.OrderDate | Mixed date formats: `yyyy-mm-dd` and `dd/mm/yyyy` | Column profile on the raw text column: 973 distinct values, two text patterns, `PQ_00`, `PQ_03`. 174 of the 292 slash dates have day > 12, and no slash date has a value > 12 in the second position, so the format is **day/month/year** | `Flagged Order Date Format` → `Parsed Mixed Order Dates`, explicit `dd/MM/yyyy` en-GB and `yyyy-MM-dd` parsing → `Renamed Raw and Clean Dates` | 292 orders | OrderDate: 0 errors, 0 empty, 731 distinct, min 1/1/2024, max 12/31/2025, `PQ_04`. O000041 in raw `26/09/2025` → 26 Sep 2025, `VAL_06` |
| DQ2 | order_lines.DiscountPct | Blank discount = zero discount. Left blank, it would give null net sales | Column profile: 99% valid, 1% empty, **539 empty strings**, `PQ_05` | `Flagged Blank Discount`, keeps an audit flag `DiscountWasBlank` → `Replaced Blank Discount With Zero` → `Set Numeric Types` | 539 lines, 1.5% | DiscountPct: 0 empty, 5 distinct (0, 5, 10, 15, 20), 15,711 zeros, `PQ_06` |
| DQ3 | orders.SalesChannel | Inconsistent case and whitespace | Distribution shows **8 distinct** values: In-store, Web, Mobile App, Marketplace plus ` in-store `, ` web `, ` mobile app `, ` marketplace `, `PQ_01` | `Trimmed and Cleaned Text` → `Standardised Sales Channel` | 226 orders | 4 distinct values, 0 `UNMAPPED`, `PQ_02` |
| DQ4 | products.Category | Inconsistent case and whitespace | **7 distinct, 3 unique**: ` home `, ` lifestyle `, ` office `, `PQ_09` | `Trimmed and Cleaned Text` → `Standardised Category Case`, `Text.Proper` | 3 products | 4 distinct: Electronics, Home, Lifestyle, Office, `PQ_10` |
| DQ5 | All tables | Wrong or unsafe data types on import: the default import promoted no headers for some files and typed every column as Text, and auto type detection would mis-parse the mixed dates | `PQ_00_orders_as_imported_auto_types.jpg` | Each query rebuilt with `Promoted Headers` and explicit, locale-aware typing, `Set Numeric Types`, `Set Currency Types`, `Parsed … Date` with culture en-US / en-GB | All 7 tables | Type icons in Applied Steps screenshots: 1.2/$/123/calendar icons on numeric and date columns |
| DQ6 | returns vs order_lines | Return-quantity validity and multiplication risk: a line could in principle have several returns, which would multiply line revenue if joined directly | Profiled ReturnQty; checked line-level ReturnedQty vs Quantity | `Grouped Returns By Line`, sum ReturnQty per LineID → `Merged Returned Qty By Line` → `Replaced Null Returns With Zero` → `Added Line Quality Check` | 2,353 lines with a return; 33,720 lines set to 0 | order_lines still 36,073 rows = 36,073 distinct LineID; ReturnRecords max = 1; Σ ReturnedQty = Σ ReturnQty = 4,067, `PQ_08`, `VAL_05`; LineQualityCheck = "OK" for all 36,073 lines, `PQ_07` |
| DQ7 | Keys / foreign keys | Duplicate keys or orphan rows would break 1:* relationships | Column profile distinct = unique on every key; DAX `ISBLANK(RELATED())` check after load | `Removed Duplicate …ID` safeguard step on every master and fact | 0 duplicates, 0 orphans | Relationships created as 1:* without errors; integrity query = 0 for all |
| DQ8 | customers.JoinDate | **Unresolved anomaly:** on 740 orders the customer joined *after* the order date | Comparing JoinDate with OrderDate | **Not changed.** It does not affect any KPI, and editing it would be guessing | 740 orders | Recorded here as a known limitation |
| DQ9 | returns.ReturnDate | 66 returns dated Jan 2026, after the order period | Column profile max date 29 Jan 2026 | **Kept.** Returns are valued on the original order date. Calendar runs to 31 Jan 2026 so the inactive ReturnDate relationship has no unmatched keys; a report filter hides Jan 2026 from slicers | 66 returns | No member in Calendar; Year slicer shows 2024 and 2025 only |
| DQ10 | orders.OrderStatus | Cancelled orders must not count as sales | 2 distinct: Completed 11,564 / Cancelled 436 | Kept in the data. Excluded **in DAX** with `KEEPFILTERS(order_lines[OrderStatus] = "Completed")`, so cancellations stay auditable | 436 orders, KES 34.76M gross | Cancelled order O000030 gives blank sales `VAL_02` |

## 2. Transformation log – issue → method → result

| Step name | Issue | Method (M) | Result |
|---|---|---|---|
| `SourceFolder`, parameter | Hard-coded file paths are not reproducible | Text parameter used by every `File.Contents` | Refreshes on any computer by changing one value |
| `Promoted Headers` | Header row loaded as data in some imports | `Table.PromoteHeaders` | Correct column names |
| `Trimmed and Cleaned Text` | Leading/trailing spaces, non-printing characters | `Text.Clean(Text.Trim(_))` on every text column | Clean keys and labels |
| `Standardised Sales Channel` | 8 channel variants | Lower-case and explicit mapping to 4 labels; unknown → `UNMAPPED:` | 4 channels |
| `Standardised Category Case` | 7 category variants | `Text.Proper` | 4 categories |
| `Flagged Order Date Format` + `Parsed Mixed Order Dates` + `Renamed Raw and Clean Dates` | Mixed date formats | Detect `/` vs `-`; `Date.FromText` with explicit format and culture; keep raw text | 12,000 valid dates |
| `Flagged Blank Discount` + `Replaced Blank Discount With Zero` | 539 blank discounts | Flag, then replace `""` with `"0"` | No null net sales |
| `Set Numeric Types` / `Set Currency Types` / `Set Target Currency Type` / `Set Return Qty Type` | Text-typed numbers | `Table.TransformColumnTypes` with culture en-US | Correct numeric types |
| `Parsed Join Date` / `Parsed Return Date` / `Parsed Month Start` | Text-typed dates | `Date.FromText` with `yyyy-MM-dd` | Date types |
| `Merged Order Header` + `Expanded Order Header` | Order date, store, customer, channel and status live on the header | Left join to the cleaned `orders` staging query | Line-grain fact with all keys; still 36,073 rows |
| `Grouped Returns By Line` + `Merged Returned Qty By Line` + `Expanded Returned Qty` + `Replaced Null Returns With Zero` | Avoid return multiplication | Group returns by LineID **before** joining | ReturnedQty per line; no duplicated lines |
| `Set Merged Column Types` | Merged columns lose types | Re-type | Correct types |
| `Added Net Sales Line Component` | Line-level net-sales component | `Quantity × UnitPriceKES × (1 − DiscountPct/100)` | Audit column |
| `Added Line Quality Check` | Invalid quantity/discount/price/returns must be flagged, not deleted | Rule-based text flag | 36,073 "OK" |
| `Removed Duplicate …` | Defensive one-row-per-key | `Table.Distinct` on the key | 0 rows removed |
| `orders` load disabled | Avoid a second header-grain fact | Staging query only | Simpler star schema |

**Rows deleted:** none. Every anomaly is flagged or documented rather than removed.

## 3. Before/after evidence

| Change | Before | After |
|---|---|---|
| Import types | `PQ_00` – Column1…Column7, all Text | Named, typed columns |
| SalesChannel | `PQ_01` – 8 distinct | `PQ_02` – 4 distinct |
| OrderDate | `PQ_00` raw text, 2 formats (`PQ_03` flag: 292 dd/mm/yyyy) | `PQ_04` – Date type, 0 errors, 1/1/2024–12/31/2025 |
| DiscountPct | `PQ_05` – 539 empty strings | `PQ_06` – 0 empty, decimal type |
| Category | `PQ_09` – 7 distinct | `PQ_10` – 4 distinct |
| Returns per line | raw returns table | `PQ_08` – ReturnRecords max 1; `PQ_07` – all lines OK |

Composite: `screenshots/PowerQuery_before_after.png`.

## 4. Validation tests after cleaning

1. **No null order dates:** OrderDate Error 0, Empty 0, Count 12,000, `PQ_04`; DAX `COUNTBLANK(order_lines[OrderDate]) = 0`, `VAL_05`.
2. **One cleaned record per master key:** OrderID 12,000 distinct = 12,000 unique; LineID 36,073 = 36,073; ProductID 120 = 120, `PQ_02`, `PQ_06`, `PQ_10`, `VAL_05`.
3. **Returns not multiplied:** `COUNTROWS(order_lines) = DISTINCTCOUNT(order_lines[LineID]) = 36,073`, and Σ ReturnedQty = Σ ReturnQty = 4,067, `VAL_05`.
4. **Targets not multiplied:** `SUM(monthly_targets[RevenueTargetKES])` = `[Revenue Target]` = KES 1,588,090,278 `VAL_05`.
