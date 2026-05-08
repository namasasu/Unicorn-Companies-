# Unicorn-Companies-
Data warehouse and analytics solution analyzing 1,074 unicorn companies worldwide 

An end-to-end data warehouse and analytics solution analyzing 1,074 unicorn companies representing $3.7 trillion in market value across 46 countries using Databricks Unity Catalog and medallion architecture.

Key Accomplishments:

Data Engineering: Designed and deployed a three-tier medallion architecture (Bronze/Silver/Gold) with automated data quality validation achieving 100% data quality score across 1,074 records; implemented error handling with 5 boolean quality flags and rejected records audit trail

Analytics Development: Built 4 gold-layer analytical datasets (executive summary, industry metrics, geographic distribution, temporal trends) using SQL aggregations, window functions, and complex transformations to derive business-critical KPIs including capital efficiency ratios (11.3x average), market share analysis, and year-over-year growth trends

Dashboard and Visualization: Created a professional 4-page interactive dashboard with 25+ widgets including KPI counters, detailed tables, time-series line charts, and pie charts; applied custom color theming and responsive layouts for executive-level presentations

Business Intelligence: Delivered actionable insights revealing Fintech sector dominance (20.86% market share with 224 unicorns), San Francisco's ecosystem leadership (152 unicorns, 14.15% global share), and temporal market dynamics including the 2021 peak (520 new unicorns) and 2022 correction (78% decline)

Technical Implementation: Leveraged Databricks Local Metric Views (DLMV) for analytics-ready datasets, implemented TRY_CAST for safe type conversions, COALESCE for NULL handling, and complex SQL queries for multi-dimensional analysis across industry, geography, and time dimensions

Technologies: Databricks, Unity Catalog, SQL, Delta Lake, Lakeview Dashboards, Metric Views, Medallion Architecture, Data Quality Management

Dashboard: https://dbc-ca9bcb57-4aa3.cloud.databricks.com/dashboardsv3/01f14acf828413cb927ce84df358305b/published?o=7474656912461022
