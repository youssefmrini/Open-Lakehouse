# Delta Lake — Tips, Tricks & Best Practices

A small reference collection on [Delta Lake](https://delta.io/), the open-source
storage layer that brings ACID transactions, time travel, and schema enforcement to
data lakes (and the default table format on Databricks).

## Contents

| File | Description |
|------|-------------|
| `Delta Lake Tips, Tricks, and Best Practices.pdf` | Practical guidance on optimizing Delta tables — file sizing, `OPTIMIZE`, clustering, `VACUUM`, and common pitfalls. |
| `What's New in Delta 4.0.pdf` | Overview of the features introduced in Delta Lake 4.0. |
| `Deprecated_Rapid-Start_ Delta Lake.dbc` | A Databricks archive (`.dbc`) with an older "rapid start" Delta Lake demo notebook. Kept for reference. |
| `Deprecated_Delta_Lake_Demo` | Older Delta Lake demo material. Kept for reference. |

## Using the `.dbc` archive

`.dbc` is Databricks' notebook-archive format. To open it:

1. In a Databricks workspace, go to **Workspace → (folder) → Import**.
2. Upload the `.dbc` file and choose **Import**.

The notebooks will expand into the target folder.

> **Note:** items prefixed with `Deprecated_` are retained for historical reference and may
> use older APIs. Prefer the current [Delta Lake documentation](https://docs.delta.io/latest/index.html)
> and the two PDFs above for up-to-date guidance.

> **Looking for runnable Delta Lake notebooks?** Check the actively maintained collection in [`youssefmrini/Databricks-Assets/Delta-Lake`](https://github.com/youssefmrini/Databricks-Assets/tree/main/Delta-Lake) (Liquid Clustering, Deletion Vectors, UniForm, Variant, Type Widening, and Iceberg comparisons).
