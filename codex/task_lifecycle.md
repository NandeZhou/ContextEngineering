# Task Lifecycle Protocol

This protocol defines how non-trivial coding tasks should be executed.

## Phases

A non-trivial task should usually move through these phases:

```text
intake
planning
plan_review
implementation
implementation_review
testing
final_review
finalize
done
```

Do not skip phases for complex or risky changes unless the user explicitly requests a fast path.

## Active Task Files

Temporary task files live under:

```text
.agent/active/
```

Common files:

```text
.agent/active/task.md
.agent/active/state.json
.agent/active/plan.md
.agent/active/review.md
.agent/active/final_report.md
.agent/active/commit_message.md
.agent/active/global_rule_candidates.md
```

## State File

Use `.agent/active/state.json` to represent the current task state.

Example:

```json
{
  "task_id": "short_task_name",
  "phase": "planning",
  "current_stage": 0,
  "next_actor": "implementer",
  "ready_for_review": false,
  "review_status": "none",
  "round": 1,
  "max_rounds_per_stage": 3
}
```

## Planning

Before implementation:

1. Understand the user request.
2. Read relevant project context.
3. Identify affected modules.
4. Identify risks.
5. Create or update `.agent/active/plan.md`.

The plan should include:

- goal
- scope
- non-goals
- affected files or modules
- staged implementation steps
- validation plan
- risks

## Implementation

Implement one stage at a time.

After each stage:

1. Update `.agent/active/state.json`.
2. Summarize what changed.
3. Set `ready_for_review: true` if review is required.
4. Stop or wait for the next orchestrated step.

Do not continue into later stages if the workflow requires review.

## Review

Review should use:

- user request
- `.agent/active/task.md`
- `.agent/active/plan.md`
- `.agent/active/state.json`
- `git diff`
- relevant `.agent/memory/` files
- test results if available

Review should produce `.agent/active/review.md`.

## Testing

Run relevant tests when possible.

If tests cannot be run, explain:

- which tests should be run
- why they were not run
- what risk remains

Do not claim tests passed unless they were actually run.

## Finalization

After the task is complete:

1. Generate `.agent/active/final_report.md`.
2. Update `.agent/memory/` only with long-term useful knowledge.
3. Write reusable global-rule candidates to `.agent/active/global_rule_candidates.md`.
4. Generate `.agent/active/commit_message.md` if useful.
5. Archive or clean temporary active files.
6. Do not commit unless explicitly instructed.

## Commit Policy

Do not use commits as intermediate stage markers.

Intermediate review should use:

- working-tree diff
- patch snapshots
- active task state
- review files
- test result files

Only commit finalized, reviewed, validated work when the user explicitly asks.
