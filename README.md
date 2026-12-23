# Retail Medallion Data Pipeline

A practical PySpark project demonstrating a Bronze → Silver → Gold data pipeline for retail orders.

The project is designed as a starter repository for learning and extending data engineering patterns used in Azure Databricks. It includes sample CSV data, data-quality checks, deduplication, dimension enrichment, aggregations, and Delta Lake writes.

## Architecture

```text
data/customers.csv ─┐
                    ├─> Bronze (raw Delta tables)
data/orders.csv ────┘
                           |
                           v
                 Silver (cleaned orders)
                 - trim and normalize fields
                 - cast data types
                 - remove invalid records
                 - deduplicate by order_id
                 - enrich with customer details
                           |
                           v
                 Gold (business aggregates)
                 - daily revenue
                 - revenue by customer segment
```

## Technology

- Python
- Apache Spark / PySpark
- Delta Lake
- Pytest
- Designed for Azure Databricks; can also be adapted to a local Spark environment.

## Repository layout

```text
retail-medallion-data-pipeline/
├── data/
│   ├── customers.csv
│   └── orders.csv
├── src/
│   └── pipeline.py
├── tests/
│   └── test_pipeline.py
├── .gitignore
├── requirements.txt
└── README.md
```

## Run in Azure Databricks

1. Upload this repository to a Git folder in your Databricks workspace, or import the files.
2. Place the sample CSV files in a location accessible to your cluster (for example, a Unity Catalog Volume).
3. Update the input and output paths in the example below.
4. Run the pipeline with a cluster that supports Delta Lake.

```python
from src.pipeline import run_pipeline

run_pipeline(
    spark=spark,
    orders_path="/Volumes/main/default/retail_data/orders.csv",
    customers_path="/Volumes/main/default/retail_data/customers.csv",
    output_path="/Volumes/main/default/retail_data/output"
)
```

The pipeline creates these Delta tables under the output path:
- `bronze_orders`
- `bronze_customers`
- `silver_orders`
- `gold_daily_revenue`
- `gold_segment_revenue`

## Run locally

Install Java (a Spark-compatible JDK), then:

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
pytest -q
```

To execute locally, use the `run_pipeline` function with local file paths and an output directory. Delta Lake compatibility depends on the installed Spark/Delta versions; use a matching pair from the Delta Lake compatibility documentation.

## Data-quality rules

- `order_id` must be present.
- `customer_id` must be present.
- `order_date` must parse as a date.
- `quantity` must be greater than zero.
- `unit_price` must be zero or greater.
- Duplicate `order_id` values are reduced to one record.

Invalid records are excluded from Silver. In a production implementation, route rejected rows to a quarantine table and add metrics/alerts rather than silently dropping them.

## Important implementation notes

- The sample data is synthetic and contains no personal information.
- This is an educational starter project, not a production-ready ingestion framework.
- Before production use, add schema contracts, structured logging, orchestration, secrets management, access controls, monitoring, and incremental processing.
- Do not commit credentials, connection strings, or real customer data.

## Suggested extensions

1. Add Auto Loader ingestion from an ADLS Gen2 landing container.
2. Add an incremental `MERGE` into Silver using Delta Lake.
3. Add a quarantine table for rejected records with rejection reasons.
4. Add expectations and pipeline metrics.
5. Parameterize paths and run settings using Databricks job parameters.
6. Add CI with linting and unit tests.
7. Add Unity Catalog grants and table ownership documentation.

## Contributing

Open an issue describing the proposed change before making a substantial change. Use a feature branch and submit a pull request with tests and a concise explanation.
