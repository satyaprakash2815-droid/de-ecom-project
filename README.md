# de-ecom-project

# PeopleMart Commerce: E-commerce Lakehouse (Databricks + Unity Catalog Volumes)

## Business problem
PeopleMart sells online. Customer, product and order files (CSV) and payment files (JSON) arrive daily.
The business needs trusted daily revenue, product performance and a customer 360 view.

## Architecture
    Source files -> Volume (landing.raw)
                 -> Bronze  (Auto Loader, raw Delta)
                 -> Silver  (DQ, quarantine, dedup, SCD1/SCD2 MERGE)
                 -> Gold    (star schema + aggregates)
                 -> DQ checks -> Databricks SQL / dashboards
    Orchestration: Databricks Workflows. 
    Governance: Unity Catalog.

## Data model (gold)
- fact_sales: one row per order (one product per order in this project)
- dim_customer (SCD2), dim_product (SCD1), dim_date
- agg_daily_sales, customer_360

## How to run
1. In your workspace, import the `notebooks` folder (keep all files together, because of %run).
2. Day 1: run 01 to 06 in order with widgets catalog=zentrova_dev, batch_day=1.
3. Day 2: run 02 to 06 with batch_day=2.
4. Run analytics_queries.sql in the SQL editor.

If you cannot create a catalog, set catalog=workspace (and change USE CATALOG in the SQL file).

Job option (Databricks CLI, from the project folder):

    databricks bundle deploy -t dev
    databricks bundle run zentrova_daily --params batch_day=1
    databricks bundle run zentrova_daily --params batch_day=2

## What Day 2 tests
20 changed + 10 new customers (SCD2), 5 price changes, 200 new orders, 50 status updates,
10 duplicate orders, 3 bad orders (quarantined).

## Expected counts
| Table | Day 1 | Day 2 |
|---|---|---|
| silver.orders / gold.fact_sales | 1000 | 1200 |
| silver.customers (all versions) | 200 | 230 |
| silver.products | 50 | 50 |
| ops.quarantine | 0 | 3 |

## Interview talking points
- Why volumes: governed file access under Unity Catalog, no mount points.
- Why Auto Loader: processes only new files and tracks them in a checkpoint.
- Idempotency: checkpoints + MERGE + txnAppId/txnVersion on the quarantine append.
- Schema drift: Auto Loader addNewColumns mode stops once on a new column; a retry picks it up.
  Silver selects explicit columns, so new fields need a deliberate change.
- Limitations: gold is fully rebuilt each run (fine at this size). If one micro-batch holds several
  versions of a customer, only the latest is kept. Deletes are not handled.
