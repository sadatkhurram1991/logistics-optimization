# Logistics Optimization for Delivery Routes

SQL-driven analysis of delivery, routing, and warehouse data to identify inefficiencies in delivery operations and recommend route/performance improvements.

## What this project does

- **Data cleaning:** Removed duplicate records, filled/handled empty values, and standardized inconsistent date formats across orders, routes, and shipment tracking data.
- **SQL analysis:** Used aggregate functions and window functions to benchmark delivery agent and route performance, and to surface bottlenecks in the delivery pipeline.
- **Reporting:** Findings and recommendations were consolidated into a project report and presentation deck (`sql_analysis_slides.pptx`) aimed at improving route efficiency and reducing delivery delays.

## Tech stack

SQL (aggregate functions, window functions) · Data cleaning & modeling over relational delivery data

## Files

| File | Description |
|---|---|
| `data/orders_cleaned.csv` | Cleaned order records |
| `data/routes.csv` | Delivery route data |
| `data/delivery_agents.csv` | Delivery agent records |
| `data/warehouses.csv` | Warehouse location data |
| `data/shipment_tracking.csv` | Shipment tracking data |
| `project_presentation.pptx` | Full project walkthrough |
| `sql_analysis_slides.pptx` | SQL analysis findings |
| `project_report.pdf` | Written project report/summary |

> Note: this repo documents the analysis and its findings via report/slides; the underlying SQL queries were run against these datasets but the raw `.sql` script wasn't part of the original project export.

## Key takeaway

Window-function-based benchmarking of delivery agent and route performance made it possible to isolate which routes were driving delays, rather than just observing that delays existed — turning a description of the problem into a targeted set of route-level recommendations.
