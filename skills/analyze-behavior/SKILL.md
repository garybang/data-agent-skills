---
name: analyze-behavior
description: Analyze user behavior patterns (funnel, segmentation, temporal). Run after /sync. Discovers relevant tables dynamically.
allowed-tools:
  - Bash(python *)
---

# Analyze Behavior

User behavior pattern analysis for e-commerce funnel and segmentation.

## Usage

```bash
python -m scripts.analyzers.behavior
```

## Prerequisites

- `/sync` must be run first to generate `schema/tables.json`
- Database connection configured in `.env`

## Analysis Items

### Funnel Analysis
- Impression → Click (CTR)
- Click → External Referral (Exit Rate)
- External Referral → Order (Conversion Rate)
- Overall conversion rate

### User Segmentation
- Activity level (action count in last 30 days)
- Purchase frequency (order count)
- Preferred categories
- Segment distribution

### Temporal Patterns
- Hour-of-day patterns
- Day-of-week patterns
- Monthly trends

## Output Files

- `reports/behavior/funnel.json` / `funnel_analysis.md`
- `reports/behavior/user_segments.json` / `user_segments.md`
- `reports/behavior/time_patterns.json` / `time_patterns.md`

## Parallel Execution

Behavior analysis can run in parallel with quality and distribution analysis:

```python
Task(subagent_type="scientist", prompt="/analyze quality")
Task(subagent_type="scientist", prompt="/analyze distribution")
Task(subagent_type="scientist", prompt="/analyze behavior")
```
