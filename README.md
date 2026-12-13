# Open Lakehouse — Delta Lake & Apache Iceberg

Reference materials and best practices for building an **Open Lakehouse** with **[Delta Lake](https://delta.io/)** and **[Apache Iceberg](https://iceberg.apache.org/)** — open table formats bringing ACID transactions, time travel, schema evolution, and interoperability to cloud object storage.

## Contents

| File / Folder | Description |
|------|-------------|
| [`iceberg-v3-demo/`](./iceberg-v3-demo/) | Complete Apache Iceberg V3 features demo notebook (`iceberg_v3_demo.py`) and walkthrough guide on Databricks. |
| `Delta Lake Tips, Tricks, and Best Practices.pdf` | Practical guidance on optimizing Delta tables — file sizing, `OPTIMIZE`, clustering, `VACUUM`, and common pitfalls. |
| `What's New in Delta 4.0.pdf` | Overview of the features introduced in Delta Lake 4.0. |
| `Deprecated_Rapid-Start_ Delta Lake.dbc` | A Databricks archive (`.dbc`) with an older "rapid start" Delta Lake demo notebook. Kept for reference. |
| `Deprecated_Delta_Lake_Demo` | Older Delta Lake demo material. Kept for reference. |

## Using the `.dbc` Archive

`.dbc` is Databricks' notebook-archive format. To open it:

1. In a Databricks workspace, go to **Workspace → (folder) → Import**.
2. Upload the `.dbc` file and choose **Import**.

The notebooks will expand into the target folder.

> **Note:** Items prefixed with `Deprecated_` are retained for historical reference and may use older APIs. Prefer the official [Delta Lake](https://docs.delta.io/latest/index.html) and [Apache Iceberg](https://iceberg.apache.org/docs/latest/) documentation and the PDFs above for up-to-date guidance.

## Runnable Notebooks (Delta Lake & Apache Iceberg)

For actively maintained, runnable Databricks notebooks covering both formats, see:
- **Delta Lake:** [`youssefmrini/Databricks-Assets/Delta-Lake`](https://github.com/youssefmrini/Databricks-Assets/tree/main/Delta-Lake) — Liquid Clustering, Deletion Vectors, UniForm, Variant, Type Widening, and Delta vs. Iceberg comparisons.
- **Apache Iceberg V3:** [`youssefmrini/Databricks-Assets/Apache-Iceberg`](https://github.com/youssefmrini/Databricks-Assets/tree/main/Apache-Iceberg) — Iceberg V3 lifecycle, Variant on Iceberg, Liquid Clustering, UniForm V3, row-level concurrency, and managed Iceberg tables.
