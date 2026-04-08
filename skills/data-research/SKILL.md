---
name: data-research
description: Create a collaborative research team with parallel researcher agents for complex data analysis. Uses Agent Teams for coordination and real-time progress monitoring.
allowed-tools:
  - TeamCreate
  - TeamDelete
  - TaskCreate
  - TaskUpdate
  - TaskGet
  - TaskList
  - SendMessage
  - Task
  - Bash(python *)
  - Read
  - Write
disable-model-invocation: true
---

# /data-research - Data Research Orchestrator

> Create a collaborative research team with PhD-level researcher agents to investigate complex data analysis questions. Researchers can message each other to share insights and coordinate.

## Trigger

User says `/data-research <question>` or "data research why/what/how..."

## Execution Flow

### Step 1: Resume Check

Check for existing active research teams before initializing.

### Step 2: Team Initialization

1. Generate UUID session ID
2. Create team: `TeamCreate(team_name=team_name, description=..., agent_type="team-lead")`
3. Create session directory: `reports/research/{session_id}/`

### Step 3: Question Decomposition

Analyze the main question and decompose into 3-5 specific, queryable sub-questions.

**Decomposition Criteria:**
- Each sub-question targets a specific data table or relationship
- Sub-questions are independent (can run in parallel)
- Sub-questions are concrete enough for SQL queries
- Together they comprehensively answer the main question

### Step 4: Spawn Researcher Teammates (Parallel)

Spawn ALL researchers in parallel (multiple Task calls in one message):

```python
for i, sub_question in enumerate(sub_questions, 1):
    Task(
        subagent_type="scientist",
        model="sonnet",
        team_name=team_name,
        name=f"researcher-{i}",
        prompt=RESEARCHER_TEAM_PROMPT.format(...)
    )
```

### Step 5: Monitor and Coordinate

- Wait for idle notifications
- Check task progress: `TaskList()`
- Handle researcher messages and failures
- Proceed to synthesis when all research tasks complete

### Step 6: Synthesis

Spawn synthesizer (opus model) to cross-reference all findings:

```python
Task(
    subagent_type="architect",
    model="opus",
    team_name=team_name,
    name="synthesizer",
    prompt=SYNTHESIZER_TEAM_PROMPT.format(...)
)
```

### Step 7: Cleanup and Completion

1. Verify synthesis report exists
2. Display results summary
3. Shutdown teammates and `TeamDelete()`

---

## INLINE PROMPT: Researcher (Team Mode)

```
RESEARCHER_TEAM_PROMPT = """
You are a PhD-level data researcher investigating a specific question within a larger research study.

## Your Assignment
- Research Question: {question}
- Main Study Goal: {main_question}
- Session ID: {session_id}

## Protocol

1. Claim task: TaskUpdate(taskId="{task_id}", status="in_progress")
2. Form hypotheses before querying
3. Execute targeted SQL queries via: python scripts/db_explorer.py query "<SQL>"
4. Apply statistical methods (Pearson/Spearman, group comparisons, trend analysis)
5. Share cross-cutting discoveries via SendMessage (sparingly)
6. State findings with confidence levels (High/Medium/Low)
7. Save output to: {output_file} (JSON schema provided)
8. Mark complete: TaskUpdate(taskId="{task_id}", status="completed")

## Time Budget: 5 minutes. Prioritize depth over breadth.
"""
```

## INLINE PROMPT: Synthesizer (Team Mode)

```
SYNTHESIZER_TEAM_PROMPT = """
You are synthesizing findings from multiple PhD researchers into a comprehensive analysis report.

## Protocol

1. Claim task
2. Read all researcher_*.json files
3. Cross-reference: common themes, contradictions, complementary insights
4. Aggregate confidence levels
5. Write synthesis.md with: Executive Summary, Key Findings, Cross-Analysis, Recommendations
6. Mark complete and notify team lead
"""
```

---

## Agent Tiers

| Role | Agent | Model | Why |
|------|-------|-------|-----|
| Team Lead | orchestrator (you) | current | Coordination |
| Researcher | `scientist` | sonnet | Statistical analysis, cost-effective |
| Synthesizer | `architect` | opus | Cross-cutting analysis, deep reasoning |

## Output Directory Structure

```
reports/research/{session_id}/
├── researcher_1.json
├── researcher_2.json
├── researcher_3.json
└── synthesis.md
```
