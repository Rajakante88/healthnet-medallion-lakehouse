# Azure Medallion Lakehouse: A Healthcare Data Pipeline for HealthNet Clinics

A Databricks-based data pipeline that ingests messy, multi-source healthcare visit data for a fictional clinic network (HealthNet Clinics), cleans and standardizes it through a medallion architecture (Bronze → Silver → Gold), and produces business-ready reporting tables for clinic operations and finance teams.

## Background

HealthNet Clinics is a fictional clinic network whose patient visit and billing data comes from multiple disconnected sources — an EHR system, a billing platform, and manual intake forms. This leads to common data quality issues: duplicate patient records, missing insurance codes, and inconsistent date formats across sources. This project builds a pipeline to unify, clean, and transform that data into trustworthy, reportable tables.

## Architecture

![Architecture Diagram](HealthNet_Medallion_Architecture.drawio.png)

Data flows from three source systems (EHR, Billing, Intake Forms) into a Bronze layer (raw, untouched), then through a Silver layer (cleaned and standardized), and finally into a Gold layer (business-ready summary tables) consumed by data analysts and dashboards.

## Tech Stack

- **Azure Databricks** — data pipeline development and execution
- **PySpark (Python + Spark)** — data cleaning and transformation logic
- **Unity Catalog (Volumes & Tables)** — data storage and organization
- **draw.io** — architecture diagramming
- **Microsoft Word** — BRD documentation
- **GitHub** — version control and portfolio hosting

## What Each Layer Does

- **Bronze** — Raw patient visit data loaded exactly as received, with no cleaning or modifications. Preserves an untouched copy of the original data.
- **Silver** — Cleaned and standardized data: duplicate visits removed, missing insurance codes labeled as "UNKNOWN," and visit dates converted to a consistent format.
- **Gold** — Business-ready summary tables, including total visits per clinic and total billed amount per clinic, ready for direct use in reporting.

## How to Run It

1. Upload the sample dataset (`healthnet_patient_visits_sample.csv`) into a Unity Catalog volume in Azure Databricks.
2. Open the notebook `HealthNet_Bronze_Layer_Exploration` in Databricks.
3. Run the cells in order to:
   - Load the raw data into the Bronze layer
   - Detect and fix data quality issues (duplicates, missing values, inconsistent dates) to produce the Silver layer
   - Generate summary tables for the Gold layer
4. Query the resulting tables (`silver_patient_visits`, `gold_visits_per_clinic`, `gold_billing_per_clinic`) directly from the Databricks Catalog.

## Key Learnings

This was my first hands-on project using Python and PySpark. Through building this pipeline, I learned how to structure data using Azure Databricks' Unity Catalog, write PySpark code to detect and fix real data quality issues (duplicates, missing values, inconsistent formats), and organize a project using the medallion architecture pattern. This project also reinforced the importance of clear documentation (BRD, architecture diagrams) in translating a business problem into a technical solution.
