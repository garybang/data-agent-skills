---
name: analyze-quality
description: Analyze data quality (missing values, outliers, duplicates). Run after /sync. Can analyze all tables or specific table with --table flag.
allowed-tools:
  - Bash(python *)
---

# Analyze Quality

Data quality analysis for database tables.

## Usage

```bash
# Analyze all tables
python -m scripts.analyzers.quality

# Analyze specific table
python -m scripts.analyzers.quality --table products
```

## Prerequisites

- `/sync` must be run first to generate `schema/tables.json`
- Database connection configured in `.env`

## Analysis Items

| Metric | Description |
|--------|-------------|
| Null Ratio | Missing value percentage per column |
| Outliers | IQR-based outlier detection for numeric columns |
| Duplicates | Duplicate record count |
| Type Consistency | Data type validation |
| Referential Integrity | Foreign key constraint checks |

## Output

- `reports/quality/{table}_quality.json` - Machine-readable analysis
- `reports/quality/{table}_quality.md` - Human-readable report
