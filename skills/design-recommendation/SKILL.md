---
name: design-recommendation
description: Design and simulate recommendation score formulas. Requires /analyze correlation completed first. Generates formula candidates and validates against orders.
allowed-tools:
  - Bash(python *)
---

# Design Recommendation

Recommendation score formula design and simulation.

## Usage

```bash
python -m scripts.analyzers.recommendation
```

## Prerequisites

**REQUIRED - Must complete first:**
- `/sync` - Generate `schema/tables.json`
- `/analyze correlation` - Generate correlation matrix

## Analysis Items

### Formula Generation
- Correlation-based weighted formula
- Normalized signal formula
- Time-decay enhanced formula
- Alternative scoring approaches

### Simulation
- Backtest against actual order data
- Top-N overlap with real conversions
- Precision metrics
- Formula comparison

### Recommendation
- Best-performing formula selection
- Implementation guidelines
- A/B test recommendations

## Output Files

- `reports/recommendation/score_design.json`
- `reports/recommendation/score_design.md`

## Implementation Guide

After design, implement the recommended formula in production:

1. **Create scoring view/materialized view:**
   ```sql
   CREATE MATERIALIZED VIEW product_scores AS
   SELECT
     product_id,
     (w1 * signal_1 + w2 * signal_2 + w3 * signal_3) *
     exp(-lambda * extract(epoch from now() - last_action_at) / 86400) as score
   FROM product_signal_aggregates;
   ```

2. **Refresh strategy:**
   - Real-time: Update on each signal event
   - Batch: Refresh hourly/daily via cron

3. **A/B testing:**
   - Control: Random ranking
   - Treatment: Score-based ranking
   - Measure: Conversion rate, revenue per user

## Evaluation Metrics

- **Precision@N**: % of top-N recommendations that converted (target: >60%)
- **Overlap**: How many actual orders appear in top-N (target: >70%)
- **Time Decay**: `exp(-lambda * days)`, typical lambda: 0.05-0.2
