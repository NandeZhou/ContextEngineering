# Two-Agent Protocol

This protocol defines cooperation between an implementer agent and a reviewer agent.

## Roles

### Implementer Agent

The implementer is responsible for:

- understanding the task
- creating or updating the plan
- modifying code
- running relevant checks
- updating `.agent/active/state.json`
- writing summaries and final reports

The implementer may modify business code.

### Reviewer Agent

The reviewer is responsible for:

- reviewing the plan
- reviewing `git diff`
- checking task compliance
- checking risks
- checking testing coverage
- writing `.agent/active/review.md`

The reviewer should not modify business code.

The reviewer may only write review or state files unless explicitly instructed otherwise.

## Coordination

Agents should not rely on hidden internal state.

All coordination must happen through explicit artifacts:

```text
.agent/active/state.json
.agent/active/plan.md
.agent/active/review.md
.agent/active/final_report.md
git diff
test outputs
```

## Stage Review

After the implementer completes a stage, it should update state:

```json
{
  "phase": "stage_done",
  "current_stage": 1,
  "next_actor": "reviewer",
  "ready_for_review": true,
  "review_status": "pending"
}
```

The reviewer then reviews and writes one of:

```text
approved
changes_requested
blocked
```

If changes are requested, the implementer must address them before moving to the next stage.

## Reviewer Rules

The reviewer must check:

1. Does the change satisfy the task?
2. Is the scope controlled?
3. Are there unrelated changes?
4. Are public APIs, ABI, return codes, or serialized formats affected?
5. Are platform-specific risks handled?
6. Are errors and logs diagnosable?
7. Are tests adequate?
8. Is there a simpler safer approach?

## Implementer Rules

The implementer must:

1. Read reviewer feedback carefully.
2. Fix required issues before continuing.
3. Not ignore `changes_requested`.
4. Not move to the next stage unless the current stage is approved or the user overrides.
5. Keep changes minimal and traceable.

## Hooks Are Not Stage Signals

Hooks, file changes, or command execution do not prove that a task stage is complete.

Only explicit state in `.agent/active/state.json` can indicate stage progress.
