<img src="assets/hero.svg" width="100%" alt="Pablo Pérez, data engineer in Seville, Spain. Animated banner where raw data flows through bronze, silver and gold layers and comes out clean.">

**English** | [Español](README.es.md)

I'm a data engineer with three years in consulting. I build and optimise PySpark pipelines for a banking client, where I also worked on Databricks with declarative pipelines, Lakeflow Jobs and Unity Catalog on AWS. Before that I built an event-driven pipeline on AWS with Lambda, Glue and EventBridge.

I enjoy the unglamorous parts that make data trustworthy: identity rules for sources that don't have keys, data quality checks that quarantine bad rows instead of silently dropping them, and lineage you can actually follow.

<img src="assets/about.svg" width="100%" alt="About me as a SQL query. Name: Pablo Pérez. Role: Data Engineer at Accenture. Based in Seville, Spain. Experience: 3 years across NTT Data, Izertis and Accenture. Works with PySpark, Databricks, Delta Lake and AWS. Building the Madrid Real Estate Lakehouse. Learning RAG, LLM agents and MLOps on Databricks. Speaks Spanish and English.">

## Featured work

<p>
  <a href="https://github.com/PabloPerezTI/real-estate-lakehouse"><img src="assets/project-lakehouse.svg" width="49%" alt="Madrid Real Estate Lakehouse: batch and streaming lakehouse on Databricks for an Idealista-style property portal"></a>
  <a href="https://github.com/PabloPerezTI/databricks-lakebase-tickets-app"><img src="assets/project-tickets.svg" width="49%" alt="Lakebase Tickets App: early prototype of a support ticket system on Databricks Apps and Lakebase"></a>
</p>

**[Madrid Real Estate Lakehouse](https://github.com/PabloPerezTI/real-estate-lakehouse)** is where I practise end-to-end platform work. It loads about 21,000 real Madrid listings once and then ingests a stream of simulated portal events (price changes, new listings, withdrawals and property updates) that a stateful simulator lands in S3. The pipeline runs on Lakeflow Spark Declarative Pipelines: silver sends bad rows to quarantine tables instead of dropping them, and gold is a star schema with a price change fact table and a property dimension that keeps its history (SCD2 with AUTO CDC). Everything is defined as code with Declarative Automation Bundles, with separate dev and prod catalogs, and a Lakeflow Job runs the pipeline when new files arrive. GitHub Actions runs the unit tests on every pull request, and nothing reaches main if they fail. Gold runs in dev for now; automated deployment to prod is next. The project's README explains the main modelling decisions, including the hash-derived property key for a source that has no natural one.

**[Lakebase Tickets App](https://github.com/PabloPerezTI/databricks-lakebase-tickets-app)** is an early prototype of a support ticket system built to run as a Databricks App. The data layer is in place: a Flask service connects to Lakebase (managed Postgres) through a secret scope and picks up user identity from the app's forwarded headers. The ticket endpoints are next.

## Stack

<img src="assets/stack.svg" width="100%" alt="Tech stack by pipeline stage. Ingest: Auto Loader, AWS Glue, AWS Lambda, Amazon EventBridge. Process: PySpark, Spark SQL, Declarative Pipelines, Python. Store and govern: Delta Lake, Unity Catalog, Amazon S3, PostgreSQL. Orchestrate: Lakeflow Jobs, Asset Bundles, GitHub Actions, Apache Airflow. Serve: Amazon Athena, Amazon QuickSight, Databricks Apps, Flask.">

## Certifications

<img src="assets/certs.svg" width="100%" alt="Certifications: AWS Certified Data Engineer Associate, Databricks Certified Data Engineer Associate, Databricks Certified Associate Developer for Apache Spark, Snowflake SnowPro Core.">

## Contributions

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/PabloPerezTI/PabloPerezTI/output/snake-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/PabloPerezTI/PabloPerezTI/output/snake-light.svg">
  <img alt="Contribution graph being eaten by a snake, colored from bronze to gold by activity" src="https://raw.githubusercontent.com/PabloPerezTI/PabloPerezTI/output/snake-light.svg">
</picture>

## Get in touch

Happy to talk about lakehouse design, Databricks or anything data engineering. Email me at [pabloperezorti@gmail.com](mailto:pabloperezorti@gmail.com).
