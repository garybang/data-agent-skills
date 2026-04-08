---
name: analyze-correlation
description: Analyze signal correlations for recommendation design. Requires /analyze distribution and /analyze behavior completed first.
allowed-tools:
  - Bash(python *)
---

# Analyze Correlation

Signal correlation analysis for recommendation system design.

## Usage

```bash
python -m scripts.analyzers.correlation
```

## Prerequisites

**REQUIRED - Must complete first:**
- `/sync` - Generate `schema/tables.json`
- `/analyze distribution` - Generate distribution stats
- `/analyze behavior` - Generate funnel and segment data

## Analysis Items

### Correlation Matrix
- Signal-to-signal correlations
- Signal-to-purchase correlations
- Pearson correlation coefficients

### Regression Analysis
- Logistic regression coefficients
- Signal impact on conversion
- Statistical significance (p-values)

### Multicollinearity Check
- Variance Inflation Factor (VIF)
- Identifies redundant signals
- Guides feature selection

## Output Files

- `reports/correlation/correlation_matrix.json`
- `reports/correlation/correlation_matrix.md`

## Interpretation Guide

### Correlation Coefficients
- `0.7+`: Strong positive correlation
- `0.4-0.7`: Moderate positive correlation
- `0.0-0.4`: Weak positive correlation

### VIF (Variance Inflation Factor)
- `VIF < 5`: Acceptable
- `VIF 5-10`: Moderate multicollinearity (caution)
- `VIF > 10`: High multicollinearity (consider removing signal)

### Regression Coefficients
- Higher absolute value = stronger impact on conversion
- Positive = increases conversion probability
