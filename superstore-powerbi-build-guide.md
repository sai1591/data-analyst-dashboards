# Superstore Sales Dashboard — Power BI build guide

**Sample project using public data (Superstore dataset) — not client work.** Currency is as in the source dataset (not AUD).

A .pbix file cannot be produced outside Power BI Desktop, so this pack gives you everything needed to build the report yourself in about 30 minutes: star-schema CSVs, ready-to-paste DAX measures, this guide, and a preview image of the finished page (`powerbi-page-preview.png`).

## Files in this pack

- `FactOrderLines.csv` — 8,399 order lines (measures: Quantity, Sales, Profit, UnitPrice, SizeBand, IsLoss)
- `DimDate.csv` — calendar 2009–2012 (DateKey, Date, Year, YearMonth, MonthName, Quarter)
- `DimProduct.csv` — product categories
- `DimGeography.csv` — provinces
- `DimCustomer.csv` — customer segments
- `dax-measures.md` — all measures, ready to paste
- `powerbi-page-preview.png` — what the finished page looks like

## Build steps (~30 minutes)

1. Open Power BI Desktop → **Get data → Text/CSV** and import all five CSVs. Check that `FactOrderLines[Sales]` and `[Profit]` load as decimal numbers and `DimDate[Date]` as a date.
2. In **Model view**, create relationships (all many-to-one, single direction from dimension to fact):
   - `FactOrderLines[DateKey]` → `DimDate[DateKey]`
   - `FactOrderLines[ProductKey]` → `DimProduct[ProductKey]`
   - `FactOrderLines[GeographyKey]` → `DimGeography[GeographyKey]`
   - `FactOrderLines[CustomerKey]` → `DimCustomer[CustomerKey]`
3. Right-click `DimDate` → **Mark as date table** (date column: `Date`). Sort `MonthName` by `MonthNumber` and `YearMonth` by `DateKey` if needed.
4. Hide the key columns in `FactOrderLines` (right-click → Hide in report view) so the field list stays clean.
5. Create the measures from `dax-measures.md` (Modeling → New measure). Format `Profit Margin %` and `Loss-making Share %` as percentages, money measures as currency with no decimals.
6. Build the report page to match `powerbi-page-preview.png`:
   - Slicers across the top: `DimDate[Year]`, `DimProduct[Category]`, `DimGeography[Province]`, `DimCustomer[Segment]`.
   - Five KPI cards: Total Sales, Total Profit, Profit Margin %, Orders, Loss-making Share %.
   - Line chart: Sales by `DimDate[YearMonth]` (add Sales Rolling 3M as a second series if you like).
   - Column chart: Sales by `DimProduct[Category]`.
   - Bar chart: Profit Margin % by `DimProduct[Category]`.
   - Bar chart: Sales by `DimGeography[Province]` (top 6 via a Top N filter).
7. Format: page background light grey (#F2F2F2), visuals white with a light border, title band navy (#1F3864), accents teal (#2E75B6) and orange (#C55A11). Add a text box: "Sample project using public data (Superstore dataset)".
8. Save as `.pbix`, then **File → Export → PDF** if you want a shareable copy. Check the KPI cards against the verified figures in the talk track below before sharing.

## Interview talk track (60 seconds)

"This is a sample project on the public Superstore dataset — 8,399 order lines from 2009 to 2012. I cleaned the data, fixed a province spelling error across 913 rows, and built a star schema with a fact table and date, product, geography and customer dimensions. The headline: $14.92m in sales at a 10.2% margin, but sales were flat over four years and Furniture earned only 2.3% despite being the second-largest category. Over half the order lines lost money, which points to line-level pricing and discounting. The measures use DIVIDE so ratios behave under any slicer selection, and the rolling three-month sales measure uses the marked date table."
