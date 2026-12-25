# DAX measures — Operations Performance model

Paste each measure into Power BI Desktop (Modelling → New measure). All measures
sit on FactDailyOperations; percentages use DIVIDE so blanks never error.

```dax
Scheduled Trips = SUM ( FactDailyOperations[ScheduledTrips] )
Operated Trips  = SUM ( FactDailyOperations[OperatedTrips] )
On-Time Trips   = SUM ( FactDailyOperations[OnTimeTrips] )
Cancelled Trips = SUM ( FactDailyOperations[CancelledTrips] )
Patronage       = SUM ( FactDailyOperations[Patronage] )
Service Km      = SUM ( FactDailyOperations[ServiceKm] )

On-Time %       = DIVIDE ( [On-Time Trips], [Operated Trips] )
Delivery %      = DIVIDE ( [Operated Trips], [Scheduled Trips] )
Cancellation %  = DIVIDE ( [Cancelled Trips], [Scheduled Trips] )
Pax per Trip    = DIVIDE ( [Patronage], [Operated Trips] )

On-Time % (prev month) =
CALCULATE ( [On-Time %], DATEADD ( DimDate[Date], -1, MONTH ) )

On-Time % MoM (pp) = ( [On-Time %] - [On-Time % (prev month)] ) * 100

Patronage (rolling 28d) =
CALCULATE (
    [Patronage],
    DATESINPERIOD ( DimDate[Date], MAX ( DimDate[Date] ), -28, DAY )
)
```

Format On-Time %, Delivery % and Cancellation % as percentages (1 decimal).
Format the counts with thousand separators.

## Page 2 (Route detail) measures

```
Network On-Time % =
CALCULATE ( [On-Time %], ALL ( DimRoute[Route] ) )

On-Time Gap to Network (pp) = ( [On-Time %] - [Network On-Time %] ) * 100

Cancelled Trips (route share %) =
DIVIDE (
    [Cancelled Trips],
    CALCULATE ( [Cancelled Trips], ALL ( DimRoute[Route] ) )
)
```

Network On-Time % ignores the route slicer so page 2 can benchmark the
selected route against the whole network; the gap measure expresses the
difference in percentage points (Route 902 sits near −4.9 pp).
