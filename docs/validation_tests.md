# Validation tests

**Method.** For each test I filtered the raw CSVs in `data/raw/` for the stated IDs, worked out the expected value by hand from the business rules, and compared it with the PBIX. The PBIX results come from the DAX queries saved in the PBIX DAX query view → *Query 1*; text in `docs/validation_queries.dax`. Screenshots of the results are in `screenshots/evidence/VAL_*.jpg`; they support the written checks below and do not replace them.

Rules used: Gross = Qty × UnitPrice; Net before returns = Qty × UnitPrice × (1 − Disc/100) with blank Disc = 0; Returns = ReturnQty × UnitPrice × (1 − Disc/100); Net Revenue = Net − Returns; COGS = (Qty − ReturnedQty) × UnitCost; completed orders only.

---

## Test 1 – Completed order **O000001** blank discount, multiple lines, no return

Source: `orders.csv` → O000001, 2024-05-11, C01747, S05, In-store, M-Pesa, **Completed**. No row in `returns.csv` for O000001.

| LineID | ProductID | Qty | UnitPriceKES | DiscountPct raw | Gross | Net before returns | UnitCostKES | COGS |
|---|---|---|---|---|---|---|---|---|
| O000001-L1 | P017 | 3 | 10,090.58 | *(blank → 0)* | 30,271.74 | 30,271.74 | 7,764 | 23,292 |
| O000001-L2 | P094 | 1 | 15,378.41 | 0 | 15,378.41 | 15,378.41 | 8,792 | 8,792 |
| O000001-L3 | P085 | 2 | 9,224.32 | 20 | 18,448.64 | 14,758.91 | 6,595 | 13,190 |
| O000001-L4 | P072 | 3 | 21,202.65 | 10 | 63,607.95 | 57,247.16 | 13,198 | 39,594 |
| **Total** | | | | | **127,706.74** | **117,656.22** | | **84,868** |

| Measure | Expected | PBIX | Status |
|---|---|---|---|
| Gross Sales | 127,706.74 | 127,706.74 | Pass |
| Discount Amount | 127,706.74 − 117,656.22 = 10,050.52 | 10,050.52 | Pass |
| Net Sales Before Returns | 117,656.22 | 117,656.22 | Pass |
| Returns Value | 0 | 0 | Pass |
| Net Revenue | 117,656.22 | 117,656.22 | Pass |
| COGS | 84,868 | 84,868 | Pass |
| Gross Profit | 117,656.22 − 84,868 = 32,788.22 | 32,788.22 | Pass |
| Completed Orders | 1 4 lines, 1 order | 1 | Pass |

Also shows that a blank discount is treated as 0, so L1 is not lost from revenue. Evidence: `VAL_01_completed_order_O000001.jpg`.

## Test 2 – Cancelled order **O000030**

Source: `orders.csv` → O000030, 2025-07-21, S05, Web, **Cancelled**.

| LineID | Qty | UnitPriceKES | Disc | Gross |
|---|---|---|---|---|
| O000030-L1 | 1 | 12,087.37 | 0 | 12,087.37 |
| O000030-L2 | 4 | 1,252.08 | 20 | 5,008.32 |
| O000030-L3 | 4 | 754.28 | 0 | 3,017.12 |
| **Total** | | | | **20,112.81** |

| Measure | Expected | PBIX | Status |
|---|---|---|---|
| Gross Sales | 0 / blank cancelled excluded | blank | Pass |
| Net Revenue | blank | blank | Pass |
| Completed Orders | blank | blank | Pass |
| Cancelled Orders | 1 | 1 | Pass |
| Cancelled Gross Value Excluded | 20,112.81 | 20,112.81 | Pass |

Evidence: `VAL_02_cancelled_order_O000030.jpg`.

## Test 3 – Return **R00001** on line **O000011-L2**

Source: `returns.csv` → R00001, LineID O000011-L2, ReturnDate 2025-10-05, ReturnQty 1, Damaged. `order_lines.csv` → O000011-L2: P018, Qty 4, UnitPrice 18,064.06, Disc 15. `products.csv` → P018 UnitCost 12,867. `orders.csv` → O000011 Completed, 2025-09-11, S03.

| Measure | Hand calculation | Expected | PBIX | Status |
|---|---|---|---|---|
| Net Sales Before Returns | 4 × 18,064.06 × 0.85 | 61,417.80 | 61,417.80 | Pass |
| Returns Value | 1 × 18,064.06 × 0.85 positive | 15,354.45 | 15,354.45 | Pass |
| Net Revenue | 61,417.80 − 15,354.45 subtracted once | 46,063.35 | 46,063.35 | Pass |
| COGS | (4 − 1) × 12,867 | 38,601 | 38,601 |  Pass |
| Gross Profit | 46,063.35 − 38,601 | 7,462.35 | 7,462.35 | Pass |
| Units Returned | 1 | 1 | 1 | Pass |

The return is dated October, but it is valued in **September 2025** the order month, because the order date drives revenue. Evidence: `VAL_03_return_R00001.jpg`.

## Test 4 – Store-month target **S01 (Nairobi Hub 1), January 2024**

Source: `monthly_targets.csv` → T202401S01, S01, 2024-01-01, **8,145,028**. Actuals: all *Completed* orders in `orders.csv` with StoreID = S01 and an order date in January 2024 including any `dd/mm/yyyy` rows. That is 49 orders and 153 lines, joined to their lines and returns.

| Item | Expected | PBIX | Status |
|---|---|---|---|
| Revenue Target | 8,145,028 one row, not repeated per order | 8,145,028 | Pass |
| Net Sales Before Returns | 3,871,499.28 | – | – |
| Returns Value | 198,245.20 | – | – |
| Net Revenue | 3,871,499.28 − 198,245.20 = 3,673,254.08 | 3,673,254.08 | Pass |
| Completed Orders | 49 | 49 | Pass |
| Target Attainment % | 3,673,254.08 / 8,145,028 = 45.10% | 0.45 (45.1%) | Pass |
| Target Variance | 3,673,254.08 − 8,145,028 = −4,471,773.92 | −4,471,773.92 | Pass |

Filter checks in the report: Store only Central Hub 1, 2025 → attainment 52.8% `INT_02`; Year only 2025 → 52.5%, hand 413,562,187.49 / 787,453,876 = 52.52%. Evidence: `VAL_04_target_S01_2024-01.jpg`.

## Test 5 – Grain safety

| Check | Expected | PBIX | Status |
|---|---|---|---|
| order_lines rows = distinct LineID | 36,073 = 36,073 | 36,073 = 36,073 |  |
| returns rows | 2,353 | 2,353 |  |
| Σ ReturnQty returns = Σ ReturnedQty order_lines | 4,067 = 4,067 | 4,067 = 4,067 |  |
| monthly_targets rows | 288 | 288 | |
| Raw target sum = Revenue Target measure | 1,588,090,278 | 1,588,090,278 |  |
| Null order dates | 0 | 0 blank |  |

Evidence: `VAL_05_grain_safety.jpg`.

## Test 6 – Mixed date parsing 

O000041 raw OrderDate `26/09/2025` → parsed 26 Sep 2025 on all three lines, `VAL_06_mixed_date_O000041.jpg`. 

## Overall control totals

| Measure | PBIX |
|---|---|
| Gross Sales | KES 926,851,979.91 |
| Discount Amount | KES 65,589,587.40 |
| Net Sales Before Returns | KES 861,262,392.51 |
| Returns Value | KES 40,896,212.43 |
| Net Revenue | KES 820,366,180.09 |
| COGS | KES 591,135,626.00 |
| Gross Profit | KES 229,230,554.09 |
| Gross Margin % | 27.9% |
| Completed Orders | 11,564 |
| Average Order Value | KES 70,941.39 |
| Revenue Target | KES 1,588,090,278 |
| Target Attainment % | 51.7% |

Evidence: `VAL_00_overall_totals.jpg`.

## Interaction checks

| Test | Result | Evidence |
|---|---|---|
| Year = 2025 | All KPIs and charts change (Net Revenue KES 414M, Completed Orders 5,802, attainment 52.5%) | `INT_01` / page 1 |
| Year = 2025 + SalesChannel = Web | Sales KPIs recalculate (KES 127M, 1,788 orders); **Target Attainment = (Blank)** because targets have no channel grain | `INT_01_year2025_channel_web_target_blank.jpg` |
| Year = 2025 + Store = Central Hub 1 | Net Revenue KES 34M, 486 orders, attainment 52.8%; target line shows that one store's monthly targets | `INT_02_year2025_store_CentralHub1.jpg` |
| Page navigation | Page-navigator buttons on all four pages move between pages | all page screenshots |
| Year slicer values | 2024 and 2025 only. No (Blank) member, no 2026 | report filter `Is Order Period = TRUE` |

## Refresh test
Closed and reopened the PBIX and ran Refresh schema and data from `data/raw/` on 12 Dec 2026: no errors, and all control totals were unchanged.
