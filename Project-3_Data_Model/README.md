# Project 3 — Relational Data Model (Excel / Operational Structure)

## Status
**Work in Progress (WIP)**

---

## Objective
Design and implementation of a relational data model to structure operational datasets into a normalized and scalable format.

The system is designed to reduce redundancy and improve data consistency through relational logic applied in Excel.

---

## Business Context
The project simulates an operational environment where data is typically fragmented across multiple entities (customers, products, transactions).

The goal is to structure information in a way that supports:
- traceability
- consistency
- scalable analysis across multiple dimensions

---

## System Overview
The model is structured around three core entities:

**Customers**
- Customer ID
- Name
- Region

**Products**
- Product ID
- Product Name
- Category

**Operations (Orders / Transactions)**
- Order ID
- Customer ID
- Product ID
- Date
- Quantity
- Price
- Operational Center
- Status

---

## Relational Design
The system is based on classic 1:N relationships:

- Customers → Operations (1 to many)
- Products → Operations (1 to many)

This structure enables:
- elimination of data duplication
- consistent lookup logic
- scalable aggregation across dimensions

---

## Key Features
- Normalized dataset structure
- Relational mapping via ID keys
- Lookup-based enrichment (XLOOKUP / INDEX-MATCH)
- Error handling for missing or inconsistent IDs
- Multi-dimensional analysis capability

---

## Expected Output
- Structured relational dataset
- Clean separation between entities and transactions
- Consistent analytical layer for reporting and KPIs

---

## Analytical Use Cases
- Customer-based analysis
- Product performance tracking
- Operational volume breakdown by center
- Cross-dimensional reporting

---

## Technologies
- Microsoft Excel
- XLOOKUP / INDEX-MATCH
- Structured Tables
- Relational logic modeling

---

## Design Principle
Data should be structured as a relational system rather than a flat file to ensure scalability, consistency, and analytical reliability.
