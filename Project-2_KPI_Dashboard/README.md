# Project 2 — Operational KPI Dashboard (Excel / Pivot System)

## Status
**Work in Progress (WIP)**

---

## Objective
Design and implementation of an interactive KPI dashboard for monitoring operational performance, based on structured datasets and aggregated business metrics.

The system is designed to transform raw operational data into clear, decision-oriented indicators.

---

## Business Context
The project simulates an operational monitoring environment where key performance indicators are required to evaluate efficiency, volume, and service level performance across operational units.

Typical use cases include:
- logistics performance tracking
- order fulfillment monitoring
- operational efficiency analysis
- SLA compliance evaluation

---

## System Overview
The dashboard is built using Excel and Pivot Tables as the core analytical engine.

It is structured around three main layers:

**Data Layer**
- structured dataset (from ETL pipeline or equivalent source)
- standardized fields for consistent analysis

**Aggregation Layer**
- Pivot Tables for KPI computation
- dynamic grouping by time, category, and operational unit

**Visualization Layer**
- interactive dashboard page
- KPI cards and charts
- slicers for filtering dimensions

---

## Key KPIs
- Total operational volume
- On-time vs delayed operations (% SLA compliance)
- Operational efficiency ratio (completed vs total)

---

## Key Features
- Interactive filtering via slicers
- Time-based trend analysis
- Category and operational unit breakdown
- Single-page dashboard design
- Pivot-driven dynamic updates

---

## Expected Output
- One-page operational dashboard
- Real-time KPI visibility via refresh
- Structured decision-support view for operational performance

---

## Downstream Usage
- operational decision-making
- performance monitoring
- identification of process bottlenecks
- reporting automation layers

---

## Technologies
- Microsoft Excel
- Pivot Tables
- Slicers
- Charts (line, bar, KPI cards)
- Structured data model (input layer)

---

## Design Principle
Operational data is only valuable when transformed into clear, actionable indicators that support decision-making in real time.
