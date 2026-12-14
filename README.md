# USA Airport Operations & Flight Delay Analysis

**Power BI | DAX | Power Query | Excel | Operational Analytics**

Which routes and times deserve a closer look for delays? I used Power BI to examine more than 36,000 flight records, including 453 cancellations.

[Power BI report](Airport%20Analysis.pbix) · [Delay analysis](Delays%20%26%20Time%20Analysis.jpg)

## Dashboard preview

![Airport operations executive overview](OverView.jpg)

## Reported key metrics

| Metric | Project result |
| --- | ---: |
| Flight records analysed | 36,000+ |
| Cancelled flights | 453 |
| Flights with measurable delay | 24% |

The metrics above are reported in the original project documentation. Consult the Power BI report for the underlying measures and filters.

## Business objective

Support operational teams in identifying cancellation patterns, monitoring departure and arrival delays, and prioritising further investigation of routes and time periods.

## Data preparation and modelling

- Standardised date/time columns and calculated departure and arrival delay in minutes.
- Preserved missing origin values using an Unknown category.
- Added month, weekday and year fields for time-based reporting.
- Developed DAX measures for total, cancelled, completed and delayed flights and average delay.

## Report pages

### 1. Executive overview

Flight volume, cancellations, monthly trends, weekday patterns and interactive filters for month, year, origin and destination.

### 2. Delays and time analysis

Average delay versus distance, geographic performance and delay KPIs.

![Delay and time analysis](Delays%20%26%20Time%20Analysis.jpg)

### 3. Detailed flight analysis

Flight-level details, monthly arrival and departure delay trends, and destinations ranked by cancellation count.

![Detailed flight analysis](Detailed%20Anlysis.jpg)

## Key findings and recommendations

- The documented analysis found seasonal variation in delays; compare high-delay periods with normal operating patterns.
- Some destinations have higher cancellation counts; assess cancellation rates as well as counts to account for differences in flight volume.
- The project did not observe a strong linear relationship between distance and delay; investigate other operational factors rather than relying on distance alone.

## Project files

| File | Description |
| --- | --- |
| [Airport Analysis.pbix](Airport%20Analysis.pbix) | Interactive Power BI report |
| [Executive overview](OverView.jpg) | Dashboard screenshot |
| [Delays and time analysis](Delays%20%26%20Time%20Analysis.jpg) | Dashboard screenshot |
| [Detailed flight analysis](Detailed%20Anlysis.jpg) | Dashboard screenshot |
| [Cleaned data](Cleaned%20Data.jpg) | Data preparation screenshot |
| [Cleaned data 2](Cleaned%20Data%202.jpg) | Additional data preparation screenshot |

## How to explore

Open the screenshots for a quick overview. Download the PBIX file and open it in Power BI Desktop to inspect report pages, measures and filters. Refresh may require the original data source.

## Limitations

- A standalone source dataset and its provenance are not documented in the repository root.
- The exact date range and definition of a delayed flight should be confirmed in the report before comparing results with external statistics.
- These are descriptive findings, not causal conclusions or real-world operational improvements.

## Author

**Jerry Patrick — Data Analyst**

[GitHub portfolio](https://github.com/Nze-Jerry) · Excel · MySQL · Power BI
