# Power Query M code

Exported from the PBIX for reference. Step names match the Applied Steps pane.

## SourceFolder; parameter
```m
"C:\...\DSA3050A-673011-Kijiji-Commerce-BI\data\raw\" meta [IsParameterQuery=true, Type="Text", IsParameterQueryRequired=true]
```

## orders
*(staging query – Enable load is off; merged into order_lines)*
```m
let
    Source = Csv.Document(File.Contents(SourceFolder & "orders.csv"), [Delimiter=",", Encoding=65001, QuoteStyle=QuoteStyle.Csv]),
    #"Promoted Headers" = Table.PromoteHeaders(Source, [PromoteAllScalars=true]),
    #"Trimmed and Cleaned Text" = Table.TransformColumns(#"Promoted Headers", {{"OrderID", each Text.Clean(Text.Trim(_)), type text}, {"OrderDate", each Text.Clean(Text.Trim(_)), type text}, {"CustomerID", each Text.Clean(Text.Trim(_)), type text}, {"StoreID", each Text.Clean(Text.Trim(_)), type text}, {"SalesChannel", each Text.Clean(Text.Trim(_)), type text}, {"PaymentMethod", each Text.Clean(Text.Trim(_)), type text}, {"OrderStatus", each Text.Clean(Text.Trim(_)), type text}}),
    #"Standardised Sales Channel" = Table.TransformColumns(#"Trimmed and Cleaned Text", {{"SalesChannel", each let t = Text.Lower(_) in if t = "in-store" then "In-store" else if t = "mobile app" then "Mobile App" else if t = "web" then "Web" else if t = "marketplace" then "Marketplace" else "UNMAPPED: " & _, type text}}),
    #"Flagged Order Date Format" = Table.AddColumn(#"Standardised Sales Channel", "OrderDateSourceFormat", each if Text.Contains([OrderDate], "/") then "dd/mm/yyyy" else if Text.Contains([OrderDate], "-") then "yyyy-mm-dd" else "UNRECOGNISED", type text),
    #"Parsed Mixed Order Dates" = Table.AddColumn(#"Flagged Order Date Format", "OrderDateClean", each if [OrderDateSourceFormat] = "dd/mm/yyyy" then Date.FromText([OrderDate], [Format="dd/MM/yyyy", Culture="en-GB"]) else if [OrderDateSourceFormat] = "yyyy-mm-dd" then Date.FromText([OrderDate], [Format="yyyy-MM-dd", Culture="en-US"]) else null, type date),
    #"Renamed Raw and Clean Dates" = Table.RenameColumns(#"Parsed Mixed Order Dates", {{"OrderDate", "OrderDateRaw"}, {"OrderDateClean", "OrderDate"}}),
    #"Removed Duplicate OrderID" = Table.Distinct(#"Renamed Raw and Clean Dates", {"OrderID"})
in
    #"Removed Duplicate OrderID"
```

## order_lines
```m
let
    Source = Csv.Document(File.Contents(SourceFolder & "order_lines.csv"), [Delimiter=",", Encoding=65001, QuoteStyle=QuoteStyle.Csv]),
    #"Promoted Headers" = Table.PromoteHeaders(Source, [PromoteAllScalars=true]),
    #"Trimmed and Cleaned Text" = Table.TransformColumns(#"Promoted Headers", {{"LineID", each Text.Clean(Text.Trim(_)), type text}, {"OrderID", each Text.Clean(Text.Trim(_)), type text}, {"ProductID", each Text.Clean(Text.Trim(_)), type text}, {"Quantity", each Text.Clean(Text.Trim(_)), type text}, {"UnitPriceKES", each Text.Clean(Text.Trim(_)), type text}, {"DiscountPct", each Text.Clean(Text.Trim(_)), type text}, {"ShippingKES", each Text.Clean(Text.Trim(_)), type text}}),
    #"Flagged Blank Discount" = Table.AddColumn(#"Trimmed and Cleaned Text", "DiscountWasBlank", each [DiscountPct] = "", type logical),
    #"Replaced Blank Discount With Zero" = Table.TransformColumns(#"Flagged Blank Discount", {{"DiscountPct", each if _ = "" then "0" else _, type text}}),
    #"Set Numeric Types" = Table.TransformColumnTypes(#"Replaced Blank Discount With Zero", {{"Quantity", Int64.Type}, {"UnitPriceKES", Currency.Type}, {"DiscountPct", type number}, {"ShippingKES", Currency.Type}}, "en-US"),
    #"Merged Order Header" = Table.NestedJoin(#"Set Numeric Types", {"OrderID"}, orders, {"OrderID"}, "Order", JoinKind.LeftOuter),
    #"Expanded Order Header" = Table.ExpandTableColumn(#"Merged Order Header", "Order", {"OrderDate", "CustomerID", "StoreID", "SalesChannel", "PaymentMethod", "OrderStatus"}),
    #"Grouped Returns By Line" = Table.Group(returns, {"LineID"}, {{"ReturnedQty", each List.Sum([ReturnQty]), Int64.Type}, {"ReturnRecords", each Table.RowCount(_), Int64.Type}}),
    #"Merged Returned Qty By Line" = Table.NestedJoin(#"Expanded Order Header", {"LineID"}, #"Grouped Returns By Line", {"LineID"}, "Ret", JoinKind.LeftOuter),
    #"Expanded Returned Qty" = Table.ExpandTableColumn(#"Merged Returned Qty By Line", "Ret", {"ReturnedQty", "ReturnRecords"}),
    #"Replaced Null Returns With Zero" = Table.ReplaceValue(#"Expanded Returned Qty", null, 0, Replacer.ReplaceValue, {"ReturnedQty", "ReturnRecords"}),
    #"Set Merged Column Types" = Table.TransformColumnTypes(#"Replaced Null Returns With Zero", {{"OrderDate", type date}, {"CustomerID", type text}, {"StoreID", type text}, {"SalesChannel", type text}, {"PaymentMethod", type text}, {"OrderStatus", type text}, {"ReturnedQty", Int64.Type}, {"ReturnRecords", Int64.Type}}),
    #"Added Net Sales Line Component" = Table.AddColumn(#"Set Merged Column Types", "NetSalesBeforeReturnsLine", each [Quantity] * [UnitPriceKES] * (1 - [DiscountPct] / 100), Currency.Type),
    #"Added Line Quality Check" = Table.AddColumn(#"Added Net Sales Line Component", "LineQualityCheck", each if [Quantity] = null or [Quantity] <= 0 then "Invalid quantity" else if [DiscountPct] < 0 or [DiscountPct] > 100 then "Invalid discount" else if [UnitPriceKES] = null or [UnitPriceKES] <= 0 then "Invalid price" else if [ReturnedQty] > [Quantity] then "Returned qty exceeds sold qty" else if [OrderStatus] <> "Completed" and [ReturnedQty] > 0 then "Return on non-completed order" else if [OrderDate] = null then "Missing order date" else "OK", type text)
in
    #"Added Line Quality Check"
```

## products
```m
let
    Source = Csv.Document(File.Contents(SourceFolder & "products.csv"), [Delimiter=",", Encoding=65001, QuoteStyle=QuoteStyle.Csv]),
    #"Promoted Headers" = Table.PromoteHeaders(Source, [PromoteAllScalars=true]),
    #"Trimmed and Cleaned Text" = Table.TransformColumns(#"Promoted Headers", {{"ProductID", each Text.Clean(Text.Trim(_)), type text}, {"ProductName", each Text.Clean(Text.Trim(_)), type text}, {"Category", each Text.Clean(Text.Trim(_)), type text}, {"Subcategory", each Text.Clean(Text.Trim(_)), type text}, {"Brand", each Text.Clean(Text.Trim(_)), type text}, {"UnitCostKES", each Text.Clean(Text.Trim(_)), type text}, {"ListPriceKES", each Text.Clean(Text.Trim(_)), type text}}),
    #"Standardised Category Case" = Table.TransformColumns(#"Trimmed and Cleaned Text", {{"Category", each Text.Proper(_), type text}}),
    #"Set Currency Types" = Table.TransformColumnTypes(#"Standardised Category Case", {{"UnitCostKES", Currency.Type}, {"ListPriceKES", Currency.Type}}, "en-US"),
    #"Removed Duplicate ProductID" = Table.Distinct(#"Set Currency Types", {"ProductID"})
in
    #"Removed Duplicate ProductID"
```

## customers
```m
let
    Source = Csv.Document(File.Contents(SourceFolder & "customers.csv"), [Delimiter=",", Encoding=65001, QuoteStyle=QuoteStyle.Csv]),
    #"Promoted Headers" = Table.PromoteHeaders(Source, [PromoteAllScalars=true]),
    #"Trimmed and Cleaned Text" = Table.TransformColumns(#"Promoted Headers", {{"CustomerID", each Text.Clean(Text.Trim(_)), type text}, {"CustomerSegment", each Text.Clean(Text.Trim(_)), type text}, {"County", each Text.Clean(Text.Trim(_)), type text}, {"JoinDate", each Text.Clean(Text.Trim(_)), type text}, {"AcquisitionChannel", each Text.Clean(Text.Trim(_)), type text}}),
    #"Parsed Join Date" = Table.TransformColumns(#"Trimmed and Cleaned Text", {{"JoinDate", each Date.FromText(_, [Format="yyyy-MM-dd", Culture="en-US"]), type date}}),
    #"Removed Duplicate CustomerID" = Table.Distinct(#"Parsed Join Date", {"CustomerID"})
in
    #"Removed Duplicate CustomerID"
```

## stores
```m
let
    Source = Csv.Document(File.Contents(SourceFolder & "stores.csv"), [Delimiter=",", Encoding=65001, QuoteStyle=QuoteStyle.Csv]),
    #"Promoted Headers" = Table.PromoteHeaders(Source, [PromoteAllScalars=true]),
    #"Trimmed and Cleaned Text" = Table.TransformColumns(#"Promoted Headers", {{"StoreID", each Text.Clean(Text.Trim(_)), type text}, {"StoreName", each Text.Clean(Text.Trim(_)), type text}, {"Region", each Text.Clean(Text.Trim(_)), type text}, {"StoreType", each Text.Clean(Text.Trim(_)), type text}}),
    #"Removed Duplicate StoreID" = Table.Distinct(#"Trimmed and Cleaned Text", {"StoreID"})
in
    #"Removed Duplicate StoreID"
```

## returns
```m
let
    Source = Csv.Document(File.Contents(SourceFolder & "returns.csv"), [Delimiter=",", Encoding=65001, QuoteStyle=QuoteStyle.Csv]),
    #"Promoted Headers" = Table.PromoteHeaders(Source, [PromoteAllScalars=true]),
    #"Trimmed and Cleaned Text" = Table.TransformColumns(#"Promoted Headers", {{"ReturnID", each Text.Clean(Text.Trim(_)), type text}, {"LineID", each Text.Clean(Text.Trim(_)), type text}, {"ReturnDate", each Text.Clean(Text.Trim(_)), type text}, {"ReturnQty", each Text.Clean(Text.Trim(_)), type text}, {"ReturnReason", each Text.Clean(Text.Trim(_)), type text}}),
    #"Parsed Return Date" = Table.TransformColumns(#"Trimmed and Cleaned Text", {{"ReturnDate", each Date.FromText(_, [Format="yyyy-MM-dd", Culture="en-US"]), type date}}),
    #"Set Return Qty Type" = Table.TransformColumnTypes(#"Parsed Return Date", {{"ReturnQty", Int64.Type}}, "en-US"),
    #"Removed Duplicate ReturnID" = Table.Distinct(#"Set Return Qty Type", {"ReturnID"})
in
    #"Removed Duplicate ReturnID"
```

## monthly_targets
```m
let
    Source = Csv.Document(File.Contents(SourceFolder & "monthly_targets.csv"), [Delimiter=",", Encoding=65001, QuoteStyle=QuoteStyle.Csv]),
    #"Promoted Headers" = Table.PromoteHeaders(Source, [PromoteAllScalars=true]),
    #"Trimmed and Cleaned Text" = Table.TransformColumns(#"Promoted Headers", {{"TargetID", each Text.Clean(Text.Trim(_)), type text}, {"StoreID", each Text.Clean(Text.Trim(_)), type text}, {"MonthStart", each Text.Clean(Text.Trim(_)), type text}, {"RevenueTargetKES", each Text.Clean(Text.Trim(_)), type text}}),
    #"Parsed Month Start" = Table.TransformColumns(#"Trimmed and Cleaned Text", {{"MonthStart", each Date.FromText(_, [Format="yyyy-MM-dd", Culture="en-US"]), type date}}),
    #"Set Target Currency Type" = Table.TransformColumnTypes(#"Parsed Month Start", {{"RevenueTargetKES", Currency.Type}}, "en-US"),
    #"Removed Duplicate Store-Month" = Table.Distinct(#"Set Target Currency Type", {"StoreID", "MonthStart"})
in
    #"Removed Duplicate Store-Month"
```

