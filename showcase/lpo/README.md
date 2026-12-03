# LPO Bird Counting

Database and BI pipeline for League for the Protection of Birds count data.

## Overview

Model observers, species, sites, and counts in PostgreSQL, then analyze with Excel and Power BI dashboards for trends and biodiversity.

## Features

- ERD / LDM modeling
- PostgreSQL schema, seeds, and SQL queries
- Excel descriptive stats
- Power BI interactive dashboard

## Stack

- PostgreSQL, SQL, pgAdmin4
- Excel
- Power BI
- Visual Paradigm / PowerAMC

## Layout

```
lpo/
├── 01-modelisation/
├── 02-insert-query/
│   ├── csv-excel/
│   ├── insert-sql/
│   └── insert-txt/
├── 03-view-stat/
├── 04-powerbi/
├── script-oiseau-fonctionnel.sql
└── script-oiseau-fonctionnel.txt
```

## Run

1. Create the PostgreSQL database from the SQL scripts
2. Export query results for Excel analysis
3. Open the Power BI report against the database or extracts
