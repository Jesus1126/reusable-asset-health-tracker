# Reusable Asset Health Tracker

A portfolio project that tracks the health of reusable assets (totes and pallets) across a set of fictional fulfillment sites. It covers the full path from raw data to a dashboard: a star-schema data model in MySQL, a Python data generator, KPI queries in SQL, and a Tableau dashboard.

> **All data in this project is invented.** It contains no real company data, no internal system or table names, and no internal documents. Site codes, volumes and costs are made up for practice.

## Questions this project answers

- Are assets coming back from sites after they ship? (return rate)
- How much of what comes back is unusable? (damage rate)
- How long will current inventory last at each site? (days of supply)

## Status

**Stage 1 (in progress):** data model, sample data, three KPIs, simple dashboard.

- [x] Create the MySQL schema
- [ ] Finish all five tables
- [ ] Python data generator (fixed random seed, one CSV per table)
- [ ] Load the CSVs into MySQL and check row counts
- [ ] KPI queries
- [ ] Tableau dashboard

**Later stages:** automated ETL with data quality checks, a demand forecast compared with actuals, and a one-page written recommendation.

## Data model

A star schema: two fact tables surrounded by dimension tables.

| Table | One row is | Type |
|---|---|---|
| `dim_site` | one site | dimension |
| `dim_asset` | one asset type | dimension |
| `dim_date` | one calendar day | dimension |
| `fact_movement` | one day, site, asset and movement type | fact |
| `fact_inventory` | end-of-day stock for one day, site and asset | fact |

`movement_type` is `SHIPPED`, `RETURNED` or `DAMAGED`. Damaged units are a subset of returned units.

## KPIs

| KPI | Formula |
|---|---|
| Return rate | returned units / shipped units |
| Damage rate | damaged units / returned units |
| Days of supply | latest on-hand units / average daily shipped units over the last 28 days |

Every denominator is protected with `NULLIF` to avoid division by zero. Each fact table is summarized to site and asset level before joining, so totals are not double counted.

## Tools

- MySQL (schema, loading and queries)
- Python (data generation)
- Tableau Public (dashboard)
- Git and GitHub (version control)

## Repository layout

```
sql/      table definitions and KPI queries
python/   data generator script
data/     generated CSV files
docs/     dashboard screenshots and the written memo
```

## How to run

Instructions will be added once the generator and load scripts are finished.

## Author

Jesus Ayala
