# Project 1 — Operational Data ETL Pipeline (Excel / Power Query)

## Status
**Work in Progress (WIP)**

---

## Objective
Design and implementation of an automated ETL pipeline for the consolidation of monthly operational datasets into a single structured reporting layer.

The system is designed to reduce manual data handling and enable consistent, repeatable reporting processes based on operational data flows.

---

## Business Context
The project simulates a logistics/operations environment where monthly datasets (e.g., shipments, orders, or warehouse movements) are generated from multiple sources and require consolidation for reporting and analysis.

Typical challenges addressed:
- fragmented monthly files
- inconsistent data formats
- manual consolidation processes
- lack of standardized reporting structure

---

## System Overview
The pipeline is based on Excel Power Query and follows a structured ETL approach:

**Extract**
- Import of multiple Excel files from a folder structure
- Automated ingestion of monthly datasets

**Transform**
- Data cleaning and normalization
  - standardization of date formats
  - handling missing values
  - removal of duplicates
  - type casting (numeric, date, text)

**Load**
- Consolidation into a single unified dataset
- Output table used for downstream reporting (Pivot / KPI layer)

---

## Key Features
- Folder-based ingestion (scalable monthly updates)
- Fully automated refresh mechanism
- Structured transformation steps via Power Query
- Single source of truth dataset for reporting
- No manual data manipulation required after setup

---

## Expected Output
- Unified operational dataset across multiple time periods
- Clean and standardized data model ready for analysis
- Refreshable reporting layer via Excel

---

## Downstream Usage
The output of this pipeline is intended to feed:
- KPI dashboards (Project 2)
- operational performance monitoring
- trend and volume analysis
- SLA / efficiency tracking

---

## Technologies
- Microsoft Excel
- Power Query (ETL engine)
- Excel Tables for structured output
- Pivot Tables (downstream layer)

---

## Design Principle
Operational data should be structured once at ingestion level and reused consistently across all reporting and analysis layers, minimizing manual intervention and ensuring data integrity.
