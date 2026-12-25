# DAX measures

Sample project using public data (Superstore dataset). Create each measure in Power BI Desktop via **Modeling → New measure** and paste the expression. All ratios use `DIVIDE` so they return blank instead of an error on empty selections.

## Core measures

```dax
Total Sales = SUM ( FactOrderLines[Sales] )
```

```dax
Total Profit = SUM ( FactOrderLines[Profit] )
```

```dax
Profit Margin % = DIVIDE ( [Total Profit], [Total Sales] )
```

```dax
Order Lines = COUNTROWS ( FactOrderLines )
```

```dax
Orders = DISTINCTCOUNT ( FactOrderLines[OrderID] )
```

```dax
Loss-making Lines = SUM ( FactOrderLines[IsLoss] )
```

```dax
Loss-making Share % = DIVIDE ( [Loss-making Lines], [Order Lines] )
```

```dax
Average Line Value = DIVIDE ( [Total Sales], [Order Lines] )
```

## Time intelligence (requires DimDate marked as date table)

```dax
Sales Previous Month =
CALCULATE ( [Total Sales], DATEADD ( DimDate[Date], -1, MONTH ) )
```

```dax
Sales MoM % =
DIVIDE ( [Total Sales] - [Sales Previous Month], [Sales Previous Month] )
```

```dax
Sales Rolling 3M =
CALCULATE (
    [Total Sales],
    DATESINPERIOD ( DimDate[Date], MAX ( DimDate[Date] ), -3, MONTH )
)
```

## Sample 2 extras

```dax
Profit — 21+ Unit Lines =
CALCULATE ( [Total Profit], FactOrderLines[SizeBand] = "21+" )
```

```dax
Loss-making Share — Single-unit Lines % =
CALCULATE ( [Loss-making Share %], FactOrderLines[SizeBand] = "1" )
```

```dax
Furniture Margin by Segment % =
CALCULATE ( [Profit Margin %], DimProduct[Category] = "Furniture" )
```
