# Apache Iceberg V3 Features - Complete Demo

![Databricks](https://img.shields.io/badge/Databricks-Runtime%2016.0%2B-orange?logo=databricks)
![Apache Iceberg](https://img.shields.io/badge/Apache%20Iceberg-V3-blue)
![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)

An end-to-end Databricks notebook that walks through every major feature introduced in **Apache Iceberg V3**: deletion vectors, the VARIANT data type, row lineage tracking, and the V2-to-V3 upgrade path.

---

## Table of Contents

- [Overview](#overview)
- [Prerequisites](#prerequisites)
- [Features Covered](#features-covered)
  - [Deletion Vectors](#1-deletion-vectors)
  - [VARIANT Data Type](#2-variant-data-type)
  - [Row Lineage](#3-row-lineage)
  - [V2-to-V3 Upgrade](#4-v2-to-v3-upgrade)
- [Architecture and Flow](#architecture-and-flow)
- [How to Use](#how-to-use)
- [V2 vs V3 Comparison](#v2-vs-v3-comparison)
- [References](#references)

---

## Overview

Apache Iceberg V3 introduces significant improvements for modern lakehouse workloads. This notebook provides a hands-on, cell-by-cell walkthrough of:

- Creating Iceberg V3 tables and inserting sample data
- Performing efficient row-level updates and deletes via **deletion vectors**
- Storing and querying semi-structured JSON data with the **VARIANT** data type
- Inspecting change history with automatic **row lineage** tracking
- Upgrading existing Iceberg V2 tables to V3

Each section includes inline explanations, sample queries, and verification steps so you can observe the behavior directly in your workspace.

---

## Prerequisites

| Requirement | Details |
|---|---|
| **Databricks Workspace** | AWS, Azure, or GCP with Unity Catalog enabled |
| **Databricks Runtime** | 16.0 or later (Iceberg V3 support) |
| **Cluster Configuration** | Iceberg V3 preview feature enabled by your workspace admin |
| **Permissions** | Ability to create catalogs, schemas, and tables in Unity Catalog |

> **Note:** Iceberg V3 features are currently in Beta. Ensure your workspace admin has enabled the preview feature before running the notebook.

---

## Features Covered

### 1. Deletion Vectors

Deletion vectors allow efficient row-level deletes and updates without rewriting entire data files. The notebook demonstrates:

- Creating an Iceberg V3 table with deletion vectors enabled by default
- Performing `UPDATE` and `DELETE` operations that leverage deletion vectors
- Inspecting table history to confirm no full-file rewrites occurred

### 2. VARIANT Data Type

The VARIANT column type provides optimized storage and querying for semi-structured JSON data. The notebook demonstrates:

- Creating a table with a `VARIANT` column (which automatically creates a V3 table)
- Inserting rows with varying JSON structures using `parse_json()`
- Querying nested fields with colon notation (`event_data:field_name`)
- Casting extracted fields to typed columns (`::string`, `::int`, `::decimal`)
- Filtering and aggregating on VARIANT fields
- Adding a VARIANT column to an existing table

### 3. Row Lineage

Row lineage is enabled automatically in Iceberg V3 tables, providing a complete audit trail of all data changes. The notebook demonstrates:

- Viewing table history with `DESCRIBE HISTORY`
- Tracking INSERT, UPDATE, DELETE, and MERGE operations
- Using time-travel queries to access historical versions

### 4. V2-to-V3 Upgrade

Existing Iceberg V2 tables can be upgraded to V3 to unlock new capabilities. The notebook demonstrates three upgrade methods:

- **Explicit upgrade** using `ALTER TABLE SET TBLPROPERTIES ('format-version' = '3')`
- **Automatic upgrade** when enabling deletion vectors
- **Automatic upgrade** when adding a VARIANT column

After upgrading, the notebook verifies that all V3 features (row-level operations, VARIANT columns, row lineage) work correctly on the upgraded table.

---

## Architecture and Flow

The notebook follows this progression:

```
1. Setup
   └── Create demo catalog and schema in Unity Catalog

2. Deletion Vectors
   ├── Create Iceberg V3 table (customers_v3, orders_v3)
   ├── Insert sample data
   ├── Perform row-level UPDATE and DELETE
   └── Inspect table history and deletion vector metadata

3. VARIANT Data Type
   ├── Create table with VARIANT column (user_events)
   ├── Insert semi-structured JSON data
   ├── Query nested fields, cast types, filter, and aggregate
   └── Add VARIANT column to existing table

4. V2-to-V3 Upgrade
   ├── Create Iceberg V2 table (products_v2)
   ├── Upgrade to V3 via ALTER TABLE
   ├── Verify V3 features on upgraded table
   └── Compare V2 vs V3 feature matrix

5. Additional Features
   ├── Time-travel queries with row lineage
   ├── Table statistics computation
   └── MERGE operations with deletion vectors

6. Cleanup (optional)
   └── Drop demo tables, schema, and catalog
```

---

## How to Use

1. **Import the notebook** -- Upload `iceberg_v3_demo.py` into your Databricks workspace (Workspace > Import).
2. **Attach to a cluster** -- Use a cluster running Databricks Runtime 16.0+ with Iceberg V3 preview enabled.
3. **Run cells sequentially** -- Execute cells from top to bottom. Each cell builds on the resources created in previous cells.
4. **Clean up** -- Optionally uncomment and run the final cleanup cell to remove all demo resources.

> **Tip:** The notebook creates a dedicated catalog (`iceberg_v3_demo`) and schema (`demo_schema`) to keep demo resources isolated from production data.

---

## V2 vs V3 Comparison

| Feature | Iceberg V2 | Iceberg V3 |
|---|---|---|
| Deletion Vectors | Not available | Enabled by default |
| VARIANT Data Type | Not available | Supported |
| Row Lineage Tracking | Not available | Automatic |
| Row-Level Deletes | Full file rewrite | Optimized with deletion vectors |
| Row-Level Updates | Full file rewrite | Optimized with deletion vectors |
| Semi-Structured Data | JSON strings only | Optimized VARIANT encoding |
| Read/Write Performance | Baseline | Improved |

---

## References

- [Iceberg V3 Features Overview](https://docs.databricks.com/aws/en/iceberg/iceberg-v3/) -- Official Databricks documentation on Iceberg V3
- [Deletion Vectors in Databricks](https://docs.databricks.com/delta/deletion-vectors/) -- Deep dive into deletion vector mechanics
- [VARIANT Data Type](https://docs.databricks.com/sql/language-manual/data-types/variant-type/) -- SQL reference for the VARIANT type
- [Semi-Structured Data with VARIANT](https://docs.databricks.com/semi-structured/index/) -- Working with semi-structured data
- [Apache Iceberg Specification](https://iceberg.apache.org/spec/) -- The upstream Iceberg table format specification
