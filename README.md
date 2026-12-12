# UK Railway Business Intelligence & Data Analytics

An end-to-end data analytics and business intelligence project developed
as part of the **Digital Egypt Pioneers Initiative (DEPI) -- Round 5
Graduation Project**.

The project analyzes UK railway transaction and journey data to
understand operational reliability and commercial performance, identify
business challenges, and support data-driven decisions.

## Project Overview

Railway operators need to balance reliable journeys with sustainable
commercial performance. This project brings operational and sales data
together to explore:

-   Journey performance: on-time, delayed, and cancelled journeys.
-   Revenue performance and purchasing behavior.
-   Payment methods and ticket categories.
-   Station-level activity and passenger patterns.
-   Refund requests and reported delay reasons.

The analysis connects operational performance with commercial outcomes
to provide a broader view of railway business performance.

## Tools & Technologies

-   **Python:** data cleaning and preparation.
-   **Pandas:** data manipulation and transformation.
-   **SQL Server:** data warehouse development and analytical queries.
-   **Data Warehouse:** dimensional modeling using a Star Schema.
-   **Power BI:** interactive dashboards and business reporting.
-   **DAX:** measures and KPI calculations.

## Project Workflow

1.  **Data Understanding** --- reviewed the source dataset and its data
    dictionary.
2.  **Data Cleaning** --- used Python and Pandas to inspect, clean, and
    prepare the data.
3.  **Data Warehousing** --- designed a SQL Server data warehouse using
    a Star Schema with fact and dimension tables.
4.  **SQL Analysis** --- prepared analytical queries to investigate
    operational and commercial questions.
5.  **Power BI Reporting** --- built an interactive dashboard to present
    KPIs, trends, and business insights.

## Key Business Findings

The analysis covered **31,653 transactions** and identified the
following results:

  Metric                    Result
  ---------------------- ---------
  Total revenue            741,921
  Total transactions        31,653
  On-time journeys          27,481
  Delayed journeys           2,292
  Cancelled journeys         1,880
  Refund requests            1,118
  Average ticket price       23.44

### Operational Performance

-   Approximately **13.18%** of journeys were delayed or cancelled.
-   The dataset recorded 2,292 delayed journeys and 1,880 cancelled
    journeys.
-   Delay reasons and refund requests were examined to better understand
    service disruption.

### Commercial Performance

-   Online purchases generated 382,754 in revenue, across 18,521
    transactions.
-   Station purchases generated 359,167 in revenue, across 13,132
    transactions.
-   Credit card payments accounted for 469,511 in revenue.
-   Standard Advance tickets represented the largest ticket revenue
    category, generating 242,388.

*Values are presented in the dataset's original currency; no currency
conversion has been applied.*

## Data Model

The SQL Server warehouse uses a Star Schema to organize the analytical
model into a central fact table and supporting dimensions.

The dimensions cover areas such as:

-   Date
-   Station
-   Ticket
-   Payment method
-   Purchase type
-   Journey status
-   Delay reason

This structure supports consistent analysis across different business
perspectives and simplifies reporting in Power BI.

## Repository Structure

``` text
UK-Railway-Analytics/
│
├── Cleaning/
│   ├── Cleand/
│   │   └── railway_cleaned.csv
│   └── Python/
│       └── railway_cleaning.ipynb
│
├── Dashboard/
│   ├── Final Project Dashboard.pbix
│   ├── Icon/
│   └── Pics/
│
├── Questions sql/
│   ├── Data Warehouse.sql
│   └── Ques.sql
│
└── Source Data (Ministry)/
    ├── railway.csv
    └── railway_data_dictionary.csv
```

## Dashboard

The Power BI report presents the project findings through interactive
pages covering the railway business, including operational and
commercial performance.

> Add dashboard screenshots to the `Dashboard/Pics/` folder and embed
> them here when ready.

Example:

``` markdown
![UK Railway Dashboard](https://raw.githubusercontent.com/mahmoudd-amiin/UK-Railway-Analytics/main/Dashboard/Pics/Uk.jpg)
```

## Data Source

The project dataset was provided by the **Ministry of Communications and
Information Technology (MCIT)** for the DEPI graduation project.

The analysis and dashboard were developed collaboratively by our project
team.

## Project Team

**Digital Egypt Pioneers Initiative (DEPI) -- Round 5**

This project was completed as a team graduation project.

## Disclaimer

This repository is intended for educational and portfolio purposes as
part of the DEPI graduation project. Dataset figures and findings
reflect the supplied dataset and the transformations applied during the
project.
