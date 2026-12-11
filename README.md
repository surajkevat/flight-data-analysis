# Flight Delay Analysis

**SQL · Power BI · Data analysis · Business intelligence**

A portfolio project exploring flight activity, cancellations and departure delays through SQL analysis and a Power BI dashboard. The analysis compares weekday and weekend activity, airlines and origin locations to make operational patterns easier to investigate.

[View the SQL analysis](Flight%20Delaye%20Analysis%20Dashboard.sql) · [Download the Power BI report](Flight%20Delaye%20Analysis%20Dashboard.pbix?raw=true)

<!-- Add a genuine dashboard screenshot here after uploading it to assets/dashboard-overview.png:
![Flight analysis dashboard with KPI cards, airline comparisons and location filters](assets/dashboard-overview.png)
-->

## Project at a glance

| Area | Details |
| --- | --- |
| Main question | How do flight activity, cancellations and departure delays vary across airlines and origin locations? |
| Analysis | Six SQL queries covering flight totals, selected cancellations and delay breakdowns |
| Reporting | One Power BI report page with KPI cards, charts and dropdown filters |
| Tools in this repository | SQL with MySQL-style syntax; Microsoft Power BI; an Excel-backed model import |
| Project files | A readable SQL script and a downloadable `.pbix` report |

## Questions explored

| Question | What the SQL calculates |
| --- | --- |
| How does flight activity compare between weekdays and weekends? | Flight-record counts grouped by the script's weekday/weekend classification. |
| How many JetBlue flights were cancelled on the first day of each month? | Records where the airline is JetBlue Airways, `CANCELLED = 1` and `DAY = 1`, grouped by month. |
| How do departure delays vary by airline and day category? | Records with `DEPARTURE_DELAY > 15`, grouped by airline and weekday/weekend category. |
| Which origin states have more delayed-flight records? | Records with `DEPARTURE_DELAY > 15`, grouped by origin state and airline. |
| Which origin cities have more delayed-flight records? | Records with `DEPARTURE_DELAY > 15`, grouped by origin city and airline. |
| Which airlines have flights with exactly zero departure and arrival delay in the selected distance range? | Qualifying flight-record counts per airline, with both delay values equal to zero and `DISTANCE` between 2,500 and 3,000 inclusive. |

These comparisons help identify where further investigation may be useful. Counts alone do not establish the causes of delays or prove that one airline performs better: airlines with more flights can also have more delayed flights.

## Power BI dashboard

The report includes:

- **Overview cards:** Total Airlines, Total Flights, Flight Cancelled and Flight Delayed.
- **Weekday/weekend comparison:** a donut chart of flight activity.
- **Airline comparison:** a bar chart of flight totals.
- **Selected cancellation analysis:** a line chart of first-day-of-month cancellations, restricted to JetBlue Airways by a visual filter.
- **Distance-band comparison:** a treemap comparing delayed-flight counts within the 2,500–3,000 distance band by airline.
- **Interactive filters:** weekday/weekend category, city and state.

Use the filters to explore a subset of the report, then clear the selections before comparing overall totals. The dashboard's delayed-flight card uses a `Total_Delay` flag defined as `IF(Sheet1[DEPARTURE_DELAY] > 15, 1, 0)`, matching the SQL's threshold. Align the underlying data and filters before comparing numerical results.

Despite its name, the model's `Distance_Covered` measure counts delayed flights in the selected distance band; it does not add up distance travelled. This is a different question from the final SQL query, which counts flights with exactly zero departure and arrival delay in that band.

## SQL techniques demonstrated

- `CASE` expressions to create weekday/weekend categories.
- `JOIN` operations to connect flight records with airline names and origin-airport information.
- Common table expressions (`WITH`) to organise intermediate results.
- Conditional filters for cancellations, delay thresholds and distance ranges.
- `COUNT`, `GROUP BY` and `ORDER BY` to produce comparison tables.

The project demonstrates translating analytical questions into queries and presenting related information through dashboard visuals.

## Model calculations

The embedded Power BI model contains these definitions:

| Calculation | Definition |
| --- | --- |
| `Total Airline` | `DISTINCTCOUNT(Sheet1[AIRLINE Name])` |
| `Total_Flight` | `COUNT(Sheet1[FLIGHT_NUMBER])` |
| `Flight_Cancelled` | `SUM(Sheet1[CANCELLED])` |
| `Total_Delay` | A calculated flag: `IF(Sheet1[DEPARTURE_DELAY] > 15, 1, 0)` |
| `Total_Departure_Delayed` | `SUM(Sheet1[Total_Delay])` |
| `Jetblue_First_day_cancelled` | A calculated flag for `DAY = 1` and `CANCELLED = 1`; the line chart separately applies the JetBlue Airways filter. |

These are stored model definitions. Report visuals also use their own aggregations and filters, so a model measure's name alone does not establish which visual uses it.

## Metric definitions and interpretation

| Item | Definition or limitation |
| --- | --- |
| Flight count | The first SQL query uses `COUNT(FLIGHT_NUMBER)`, which counts non-null records rather than distinct flight identifiers. |
| Weekday/weekend | The SQL labels `DAY_OF_WEEK < 6` as weekday and other values as weekend. Confirm the source's day numbering and missing-value handling when using another dataset. |
| Departure-delay threshold | The SQL condition is strictly `DEPARTURE_DELAY > 15`, not `>= 15`. Confirm the delay unit in the original data documentation. |
| Origin geography | State and city are obtained by matching `ORIGIN_AIRPORT` to the airport table. These are origin-location comparisons. |
| Exactly zero delay | The distance-range query requires both departure and arrival delay to equal zero. It does not include early departures or early arrivals. |
| Distance range | The endpoints 2,500 and 3,000 are included. The original distance unit is not documented in this repository. |
| Monthly grouping | The JetBlue query groups by month number. If data spans multiple years, group by year and month to keep periods separate. |

## How to view the project

### Power BI report

1. Install [Microsoft Power BI Desktop](https://learn.microsoft.com/en-us/power-bi/fundamentals/desktop-get-the-desktop).
2. Download [Flight Delaye Analysis Dashboard.pbix](Flight%20Delaye%20Analysis%20Dashboard.pbix?raw=true).
3. Open the file in Power BI Desktop and inspect the saved report.
4. Try the weekday/weekend, city and state filters to explore different views.

Refreshing the report may require access to the original data sources and updates to local source paths. Those source files are not included separately in this repository.

### SQL analysis

1. Use MySQL 8.0 or a compatible environment that supports common table expressions.
2. Make the original `flights`, `airlines` and `airports` data available in your database.
3. Open [Flight Delaye Analysis Dashboard.sql](Flight%20Delaye%20Analysis%20Dashboard.sql).
4. Update the opening `USE` statement if your database is not named `flight_delay_anlysis`.
5. Run each query and inspect the result before comparing it with the dashboard. Align the date range, filters and metric definitions first.

The script contains analysis queries; it does not create or load the source tables.

## Data and reproducibility

The SQL expects these tables:

| Table | Purpose and fields used |
| --- | --- |
| `flights` | Flight number, airline code, origin airport, day/month, day of week, cancellation flag, departure/arrival delay and distance. |
| `airlines` | Airline code (`IATA_CODE`) and airline name (`AIRLINE`). |
| `airports` | Airport code (`IATA_CODE`), city and state. |

The repository currently includes the SQL script and the Power BI file, which contains an embedded data model. Its Power Query expression imports a local Excel workbook, promotes headers, renames columns and sets column data types. The original workbook is not included separately.

Separate raw-data files, table-creation scripts, a public dataset source link and a data dictionary are not yet included. Rebuilding the analysis from a fresh database therefore requires the original source data.

No dataset size, date coverage or numerical findings are asserted here until they can be checked against that source and the report's measures.

## Next improvements

- Add a genuine dashboard screenshot and a PDF export for readers who do not use Power BI Desktop.
- Document the dataset source, date coverage, units and table-loading steps.
- Add a few verified findings with the filters and metric definitions used to produce them.
- Reconcile comparable dashboard and SQL results using the same data and filter context.
- Add delay and cancellation rates alongside counts to make comparisons across differently sized airlines more informative.

## Project profile

Maintained on GitHub by [surajkevat](https://github.com/surajkevat).
