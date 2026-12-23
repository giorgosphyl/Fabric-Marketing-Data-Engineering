# Marketing Data Engineering with Microsoft Fabric

An end-to-end data engineering project built in Microsoft Fabric using PySpark, Delta Lake and a Medallion Architecture. The project processes synthetic marketing campaign data, checks its quality, calculates daily KPIs and makes the results available in Power BI.

## Architecture

```mermaid
flowchart LR
    A[Raw CSV batches] --> B[Bronze: Ingestion]
    B --> C[Silver: Cleaning and validation]
    C --> D[Gold: Daily KPIs]
    C --> Q[Rejected records]
    D --> E[Direct Lake semantic model]
    E --> F[Power BI report]
```

Each layer has its own Fabric workspace and Lakehouse. A Data Factory pipeline runs the three notebooks in order, starting each activity only when the previous one succeeds.

| Layer | Workspace | Lakehouse | Output tables (dbo schema) |
| --- | --- | --- | --- |
| Bronze | `Marketing_Bronze` | `lh_bronze` | `marketing_campaigns_raw` |
| Silver | `Marketing_Silver` | `lh_silver` | `marketing_campaigns_clean`, `marketing_campaigns_rejected` |
| Gold | `Marketing_Gold` | `lh_gold` | `marketing_daily_kpis` |

![Fabric workspace architecture](screenshots/workspaces.png)

## Tools and technologies

- Microsoft Fabric: Lakehouses, Data Factory pipelines and notebooks
- PySpark for data ingestion, transformation and aggregation
- Delta Lake for table storage
- Power BI with a Direct Lake semantic model (on SQL)

## Data ingestion and transformation

The source data consists of two synthetic CSV batches with ten columns, including campaign identifiers, dates, channels, impressions, clicks, conversions, spend and revenue. The files are manually uploaded to the Bronze Lakehouse under `Files/raw/`.

![Raw CSV batches](screenshots/bronze_raw_data.png)

### Bronze

The Bronze notebook reads all CSV files from the raw folder, preserves the original fields as strings and writes the data to a Delta table.

### Silver

The Silver notebook removes exact duplicates, casts columns to the appropriate data types and validates the data. Records with missing values, negative metrics, clicks exceeding impressions or conversions exceeding clicks are rejected. Rejected records are stored in a separate table instead of being discarded.

A reconciliation check confirms that the number of clean and rejected records matches the number of unique input rows.

![Silver data quality check](screenshots/silver_data_quality.png)

### Gold

The Gold notebook aggregates clean records by date and marketing channel. It calculates the following KPIs from the aggregated totals:

| KPI | Calculation |
| --- | --- |
| Click-through rate (CTR) | Clicks / impressions × 100 |
| Cost per click (CPC) | Spend / clicks |
| Conversion rate | Conversions / clicks × 100 |
| Return on ad spend (ROAS) | Revenue / spend |

Ratios are rounded to two decimal places. A zero denominator produces a null value. A revenue reconciliation check confirms that the total revenue in Gold matches the clean Silver data.

## Pipeline orchestration

The `pl_marketing_daily` pipeline executes the notebooks sequentially:

`Bronze_Ingestion` → `Silver_Transformation` → `Gold_Aggregation`

Both manual pipeline runs completed successfully. A fixed daily schedule was also configured for 20:00 Cyprus time from 24 to 30 December 2026. Scheduled execution itself had not yet been verified when the project was documented.

![Successful pipeline execution](screenshots/pipeline_execution.png)

![Configured daily pipeline schedule](screenshots/pipeline_schedule.png)

Adding the second CSV batch and rerunning the same pipeline required no changes to the notebooks. All source files are reread, and the Delta tables are overwritten on each run. This demonstrates repeated batch processing, rather than incremental ingestion.

## Results and validation

| Metric | First batch | Both batches |
| --- | ---: | ---: |
| Bronze rows | 126 | 138 |
| Exact duplicates removed | 3 | 3 |
| Silver clean rows | 120 | 132 |
| Silver rejected rows | 3 | 3 |
| Gold rows | 40 | 44 |
| Gold columns | 11 | 11 |

The initial execution screenshots show the first batch. The second manual run was checked separately after adding the second CSV file.

## Reporting

The Gold table is exposed through the `sm_marketing_analytics` semantic model. The Power BI report (`Marketing_Performance_Report`) includes total revenue, total spend and revenue by marketing channel.

![Marketing performance report](screenshots/powerbi_report.png)

## Repository structure

```text
.
├── data/
│   ├── marketing_campaigns_batch_01.csv
│   └── marketing_campaigns_batch_02.csv
├── notebooks/
│   ├── nb_bronze_ingestion.ipynb
│   ├── nb_silver_transformation.ipynb
│   └── nb_gold_aggregation.ipynb
├── pipeline/
│   └── pl_marketing_daily.json
├── screenshots/
│   ├── workspaces.png
│   ├── bronze_raw_data.png
│   ├── silver_data_quality.png
│   ├── pipeline_execution.png
│   ├── pipeline_schedule.png
│   └── powerbi_report.png
└── README.md
```

## Reproducing the project

1. Create the three Fabric workspaces and schema-enabled Lakehouses using the names in the architecture table.
2. Upload the CSV files from `data/` to `lh_bronze/Files/raw/`.
3. Import each notebook into its corresponding workspace and attach the matching Lakehouse as its default Lakehouse.
4. Create a pipeline in the Gold workspace with the three notebook activities and success dependencies shown above. The included JSON is a reference to the original configuration: environment-specific IDs have been replaced with placeholders and must be mapped to your own workspace and notebook IDs.
5. Run the pipeline, then check the resulting tables and reconciliation messages. Configure a schedule if required.
6. Create a semantic model from the Gold table and build the Power BI report.

The notebook code is unchanged from the original project; exported execution outputs and environment-specific metadata have been removed for public sharing. The pipeline reference is not a ready-to-import deployment package.

## Limitations and future improvements

- Source files are uploaded manually, and the pipeline performs a full refresh rather than incremental ingestion.
- Data validation covers the defined rules for this dataset. Handling malformed values and recording rejection reasons could be improved.
- Production enhancements could include parameterized paths, incremental Delta merges, retries, monitoring and automated data quality tests.

