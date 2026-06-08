# Memory Rules

This protocol defines how project memory should be maintained.

## Memory Purpose

Project memory stores long-term knowledge that will affect future development.

It is not a task log.

## Memory Location

Long-term project knowledge belongs under:

```text
.agent/memory/
```

Recommended files:

```text
.agent/memory/project_overview.md
.agent/memory/module_map.md
.agent/memory/architecture.md
.agent/memory/api_contracts.md
.agent/memory/platform_notes.md
.agent/memory/testing_rules.md
.agent/memory/known_issues.md
```

## What Should Be Written To Memory

Write only information that is likely to remain useful across future tasks.

Good memory candidates:

- architecture decisions
- module ownership and boundaries
- API compatibility constraints
- platform-specific behavior
- known pitfalls
- testing requirements
- important debugging conclusions
- recurring build or environment constraints

## What Should Not Be Written To Memory

Do not write:

- temporary plans
- every review comment
- intermediate failed attempts
- ordinary command output
- full logs
- full diffs
- guesses
- stale information
- details that only matter for the current task

## Task Completion Memory Update

At task finalization:

1. Generate `.agent/active/final_report.md`.
2. Extract only durable knowledge.
3. Update the appropriate `.agent/memory/` file.
4. Keep updates concise.
5. Avoid duplicating existing memory.
6. If uncertain whether something is long-term, put it in `final_report.md` instead of memory.

## Global Rule Candidates

If a lesson may apply across projects, do not directly edit global rules.

Instead write it to:

```text
.agent/active/global_rule_candidates.md
```

The user decides whether to promote it to global rules.

## Memory Update Limit

Each task should normally add no more than 10-20 lines of long-term memory.

If more is needed, summarize aggressively.
