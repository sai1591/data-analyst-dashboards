# Power BI build guide — Operations Performance report

Sample project using synthetic data (same dataset as the Excel dashboard).
Build time: about 30 minutes in Power BI Desktop.

## 1. Import the data
Get Data → Text/CSV → load all three files:
- `FactDailyOperations.csv` (2,920 rows: one row per route per day)
- `DimRoute.csv` (route → depot, route length)
- `DimDate.csv` (calendar table)

## 2. Model the relationships
In Model view, create:
- FactDailyOperations[Route] → DimRoute[Route] (many-to-one)
- FactDailyOperations[Date] → DimDate[Date] (many-to-one)
Mark DimDate as the date table (Table tools → Mark as date table).

## 3. Add the measures
Paste the measures from `dax-measures.md` into FactDailyOperations.
Format the three percentage measures as % with one decimal.

## 4. Build the report page (16:9)
Layout, top to bottom:
1. Title text box: "Operations Performance — 2026" with the subtitle
   "Sample project using synthetic data".
2. Five KPI cards in a row: On-Time %, Delivery %, Cancelled Trips,
   Patronage, Service Km.
3. Line chart: On-Time % by DimDate[MonthName] (sort by MonthNo).
4. Column chart: Patronage by DimDate[MonthName].
5. Bar chart: On-Time % by DimRoute[Route], sorted ascending so the
   weakest route sits at the top.
6. Bar chart: Cancelled Trips by DimRoute[Route].
7. Slicers: DimDate[MonthName], DimRoute[Depot], DimDate[IsWeekend].
8. A small table: Route | On-Time % | Delivery % | Pax per Trip,
   with conditional formatting on On-Time % (red below 90%).

## 5. Formatting
- Theme colours: navy #1F3864 and teal #2E75B6 to match the Excel version.
- Turn on data labels for the bar charts; set the line chart Y-axis to
  start at 80% so monthly movement is visible.
- Add a footer text box: "Sample project using synthetic data created
  for demonstration — not Transit Systems data."

## 6. Talk track (for interviews)
- "The model is a simple star schema: one fact table at route-day grain,
  route and date dimensions, and measures written with DIVIDE so they
  stay correct under any slicer."
- "The headline finding: the network's 90.8% on-time running hides a
  10-point route spread — Route 902 at 85.9% versus Route 903 at 95.9%.
  Route 902 is the longest and busiest route and holds 27.2% of all
  cancellations, and cancellations are chronic rather than event-driven:
  the ten worst days account for only 3.8% of the year's cancellations.
  So I'd start a timetable review with Route 902, and check Route 905
  separately — it is the shortest route yet runs at only 88.5%, which
  route length cannot explain."

## 7. Page 2 — Route detail

Add a second page, "Route detail", so a manager can drill from the network
view into one route. Preview: `powerbi-page2-preview.png` (Route 902 selected).

1. Duplicate the page-1 title band and footer; title the page
   "Route Detail".
2. Slicers: DimRoute[Route] (set to single-select, default 902),
   DimRoute[Depot], DimDate[MonthName], DimDate[IsWeekend].
3. Five KPI cards: On-Time %, Network On-Time % (the ALL-routes measure
   from dax-measures.md, so the benchmark ignores the route slicer),
   Cancelled Trips, Patronage, Pax per Trip.
4. Line chart: On-Time % by month with two series — the selected route
   and Network On-Time % — so the gap to the network is visible at a
   glance. Set the Y-axis to start at 80%.
5. Column chart: Cancelled Trips by month for the selected route. A flat
   profile (Route 902 sits near 65 every month) signals a chronic
   timetable issue rather than disruption events.
6. Line chart: Pax per Trip by month for the selected route.
7. Bar chart: On-Time % by route (all routes), with conditional
   formatting highlighting the selected route in orange.
8. Optional: set the route bar chart on page 1 to drill through to this
   page (right-click → Drill through → Route detail, pass DimRoute[Route]).

Talk track addition: "Page 2 is the drill-down. Route 902 runs about five
points below the network every single month — 85.9% against 90.8% — and
its cancellations are flat at roughly 65 a month, which is the signature
of a timetable that doesn't fit the route, not of bad days. It also
carries the most passengers per trip at 39.2, so fixing its running time
helps the most people."
