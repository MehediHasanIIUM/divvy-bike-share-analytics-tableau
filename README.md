# Divvy Bike-Share Analytics | Tableau BI Case Study

A data analytics and visualization project exploring Chicago's Divvy bike-sharing system using historical trip data from **2013–2025**. The project combines data preparation, exploratory analysis, Tableau dashboards, and business-focused insights to investigate ridership, station activity, demand patterns, and estimated sales revenue.

> **Portfolio note:** The complete dataset is approximately 6 GB and the packaged Tableau workbook is approximately 1 GB. The full workbook is therefore provided separately rather than stored in this GitHub repository. This repository is intended to showcase the analysis, report, dashboard design, and findings. Figures and estimates are those reported in the project analysis.

## Dashboard Preview

![Divvy Tableau Performance Dashboard](assets/dashboard-overview.png)

*Performance dashboard created in Tableau Desktop. The dashboard brings together KPIs, ridership and revenue trends, demand patterns, station activity, and interactive filters.*

## Project Goals

The analysis explores how Divvy could:

- Improve rider experience by understanding ride patterns and demand.
- Support station planning and bike availability through station performance analysis.
- Understand revenue trends and opportunities across bike types and stations.

## Dataset & Sources

Trip records were collected and consolidated from two source periods:

- **2013–2019:** Historical trip data from the U.S. government open-data catalog.
- **2020–October 2025:** Trip data from the Divvy system-data website.
- **2025 pricing:** Pricing information from Divvy's website, used as the basis for revenue estimates.

Sources:
- [Divvy system data](https://divvybikes.com/system-data)
- [Divvy pricing](https://divvybikes.com/pricing)
- [Data.gov – Divvy trips](https://catalog.data.gov/dataset/divvy-trips)

The older and newer datasets used different field names and formats. The project mapped fields to a common structure, cleaned and merged the data, and added analytical fields for trip duration, seasons, time-of-day categories, trip counts, and estimated revenue.

## Methodology

1. **Collect data:** Obtain historical trip data from the two source periods.
2. **Clean and standardize:** Process raw monthly files, harmonize fields and formats, and prepare data for analysis using Python.
3. **Merge datasets:** Consolidate the historical and newer data into a common dataset for long-term trend analysis.
4. **Exploratory data analysis:** Review distributions, summary statistics, trends, and demand patterns.
5. **Visualize in Tableau:** Build interactive charts, maps, KPIs, filters, ranking parameters, and a dashboard/story sequence.
6. **Interpret results:** Translate the charts into findings and recommendations for station planning, demand management, and revenue analysis.

The visualization approach references **Munzner's nested visualization framework**, connecting stakeholder needs and analytical tasks with visual encodings and interaction choices.

## Analysis Areas & Selected Findings

### 1. Ridership Trend (2013–2025)

![Ridership Trend](assets/ridership-trend.png)

- The analysis reports an overall upward ridership trend over the period, with notable changes during the COVID-19 period and in the beginning of 2025.
- The report identifies 2024 as the highest year in the decade analyzed, with **5.86 million rides** in the analyzed dataset.
- The report notes that comparisons with external reporting may differ, including possible missing scooter records in the source data.

### 2. Station Performance (2020–2025)

![Station Performance](assets/station-performance.png)

- **Streeter Dr & Grand Ave** is identified as the highest-ridership station, with **352,652 rides** reported for the analysis period.
- The report identifies **318 stations** that did not exceed six rides over the five-year period described in the report.
- Map, ranking, and histogram views were used to explore high- and low-performing stations.

Additional station views:

![High performing stations](assets/high-performing-stations.png)

![Low performing stations](assets/low-performing-stations.png)

### 3. Seasonal & Hourly Demand

![Seasonal Demand](assets/seasonal-demand.png)

![Hourly Demand](assets/hourly-demand.png)

- The report identifies **3:00 PM–6:00 PM** as the peak afternoon time window in its hourly demand analysis.
- Summer is reported as the highest-demand and most stable season in the seasonal comparison.
- Demand patterns are examined by season, time of day, bike type, and rider category.

### 4. Sales Revenue Analysis

![Sales by Station](assets/sales-by-station.png)

- Streeter Dr & Grand Ave is identified as the highest-sales station in the report, with estimated revenue including unlock fees of **$2.65 million**.
- Michigan Ave & Oak St is listed second, at **$1.66 million**.
- Revenue is estimated using pricing information and calculated fields; it is not directly supplied as a revenue field in the trip data.

![Sales by Bike Type](assets/sales-by-bike-type.png)

- The report describes increasing electric-bike revenue and declining classic-bike revenue over the period analyzed.
- Docked-bike sales are reported to have declined substantially after 2020 and to be absent after September 2022 in the analysis.
- Scooter revenue cannot be reliably represented because the report notes missing scooter data in the source dataset.

## Dashboard Design & Interactivity

The Tableau dashboard includes:

- Key performance indicators (KPIs)
- Ridership and revenue trend charts
- Station map and station rankings
- Low-performing station histogram
- Seasonal and hourly demand box plots
- Filters for time, bike type, and rider/member category
- Top-N parameter and tooltip details to support exploration and reduce visual clutter

## Analytical Report

The full analytical report documents the project overview, objectives, data sources, data cleaning and merging workflow, problem statement, methodology, exploratory analysis, chart design decisions, findings, and Tableau dashboard.

**Add the report file to this repository** (recommended PDF export for convenient viewing) and link it here:

- `[Read the analytical report](report/Divvy-Analytical-Report.pdf)`

## Tableau Workbook

The complete packaged Tableau workbook (`.twbx`) is large (approximately 1 GB) and is hosted separately.

- **Full workbook download:** `[Add your Google Drive / OneDrive share link here]`
- **Dashboard walkthrough video:** `[Optional: add video link]`
- **Online interactive demo:** `[Optional: add Tableau Public link if you publish a reduced, public-safe demo]`

The full project dataset is approximately 6 GB. The full workbook/data are not included in this GitHub repository.

## Limitations & Notes

- The trip dataset is large and spans source periods with different schemas; field standardization and merging were required.
- The analysis uses pricing information as a basis to **estimate** revenue. Estimated revenue should not be treated as verified financial/accounting revenue.
- The report notes missing electric-scooter data in some source records, which affects comparison and revenue interpretation.
- The findings reflect the time coverage and assumptions described in the analytical report.

## Tools & Skills

- **Tableau Desktop:** Dashboard development, KPI calculations, calculated fields, maps, box plots, filters, ranking, Top-N parameter, tooltips, and dashboard/story design.
- **Python:** Data cleaning, file processing, field harmonization, and merging.
- **Data analytics:** Exploratory data analysis, trend analysis, demand analysis, station comparisons, and revenue estimation.
- **Data storytelling:** Translating analysis into business-oriented insights and recommendations.

## Contributors

Group project contributors as listed in the analytical report:

- Rehnuma Kainat
- Shaharul Hisham Shah
- Muhammed Sameer Waris
- Hasan MD Mehedi

---

*This repository presents a portfolio overview of the group project. For full context, methodology, detailed charts, and discussion, refer to the analytical report.*
