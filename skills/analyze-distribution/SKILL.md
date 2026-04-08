---
name: analyze-distribution
description: Analyze column distributions (numeric, categorical, time-series). Run after /sync. Supports --table and --column flags for targeted analysis.
allowed-tools:
  - Bash(python *)
---

# Analyze Distribution

Distribution analysis for database columns (numeric, categorical, time-series).

## Usage

```bash
# Analyze all columns in all tables
python -m scripts.analyzers.distribution

# Analyze all columns in specific table
python -m scripts.analyzers.distribution --table products

# Analyze specific column
python -m scripts.analyzers.distribution --table products --column price
```

## Prerequisites

- `/sync` must be run first to generate `schema/tables.json`
- Database connection configured in `.env`

## Analysis Items

### Numeric Columns
- Min, max, mean, median, standard deviation
- Percentiles: 25th, 50th, 75th, 90th, 95th, 99th
- Skewness and kurtosis

### Categorical Columns
- Top 20 value frequencies
- Unique value count
- Value distribution

### Time-Series Columns
- Daily/weekly/monthly trends
- Day-of-week patterns
- Hour-of-day patterns

## Output Files

- `reports/distribution/{table}_{column}_dist.json`
- `reports/distribution/{table}_{column}_dist.md`

## Parallel Execution

Distribution analysis for different columns can run in parallel:

```python
Task(subagent_type="scientist", model="haiku", prompt="/analyze distribution products price")
Task(subagent_type="scientist", model="haiku", prompt="/analyze distribution orders created_at")
```
