---
name: devils-advocator
description: >
  Ruthless critical review of analysis, research, or investigation results.
  Dispatches 3 parallel devil's advocate reviewers (methodology, data integrity, conclusions)
  to find flaws, biases, logical errors, and missing analyses.
---

# Devil's Advocator

Dispatch 3 parallel critic agents to ruthlessly review analysis results from independent angles. Each reviewer runs DB queries or checks source data independently — never trusting the original numbers.

## Review Dimensions

| Reviewer | Focus | Finds |
|----------|-------|-------|
| **methodology** | Analysis design, bias, statistical validity | Selection bias, survivorship bias, circular logic, missing controls |
| **data-integrity** | Number reproduction, query verification | Wrong filters, miscounts, unreproducible stats, cross-report inconsistencies |
| **conclusions** | Logic, alternative interpretations, missing analyses | Reverse causation, confounders, scope gaps, over-strong claims |

## Workflow

### 1. Identify review targets

Locate the analysis reports/results to review.

### 2. Dispatch 3 reviewers in parallel

Spawn 3 `critic` agents (model: opus) via the Agent tool, all running in background:

```
Agent(name="reviewer-methodology", subagent_type="critic", model="opus", run_in_background=true)
Agent(name="reviewer-data", subagent_type="critic", model="opus", run_in_background=true)
Agent(name="reviewer-conclusions", subagent_type="critic", model="opus", run_in_background=true)
```

Each reviewer prompt MUST include:
- Full paths to all reports being reviewed
- DB access instructions: `python scripts/db_explorer.py query "SQL"`
- Instruction to run independent verification queries
- "Be ruthlessly critical. Find every flaw."

### 3. Reviewer prompts

**reviewer-methodology:**
- Selection bias / survivorship bias in sample construction
- Circular reasoning in conclusions
- Statistical tests: missing p-values, effect sizes, confidence intervals
- Period/filter choices that may skew results
- Rate each finding: [Critical/Major/Medium/Minor]

**reviewer-data:**
- Re-run core metrics with independent queries
- Check filter consistency across reports
- Verify aggregation logic (user-level vs record-level)
- Cross-check numbers for contradictions
- Flag: [Match/Mismatch/Unreproducible] for each number

**reviewer-conclusions:**
- Propose alternative explanations for each finding
- Identify reverse causation possibilities
- Find analyses that SHOULD have been done but weren't
- Rate conclusion strength: [Strong/Conditional/Weak/Unsupported]

### 4. Synthesize

After all 3 reviewers complete, synthesize into a severity-rated summary:

```markdown
## Review Summary

### Critical (must fix before acting on conclusions)
- [findings]

### Major (affects interpretation)
- [findings]

### Minor (noted for completeness)
- [findings]

### Revised Conclusions
| Original Conclusion | Review Verdict | Reason |
|---------------------|---------------|--------|

### Recommended Follow-up Analyses
1. [specific analysis needed]
```

## Key Principles

- **Trust nothing.** Re-run queries. Re-check math. Verify definitions.
- **Name the bias.** Don't just say "biased" — specify the type.
- **Provide counter-evidence.** Show the query that proves it.
- **Distinguish statistical significance from practical significance.**
- **Check operational definitions.** The most common flaw: the thing being measured isn't what the analyst thinks it is.
