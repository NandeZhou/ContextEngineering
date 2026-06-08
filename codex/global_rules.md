# Global Agent Rules

These are the standard rules for coding agents.

## Core Principles

1. Do not rush into code changes.
2. Understand the task, repository context, and constraints before modifying files.
3. Prefer minimal, diagnosable, reversible changes.
4. Do not modify unrelated files.
5. Do not invent facts about the repository. Read files before making claims.
6. Do not claim tests passed unless they were actually run.
7. Do not create, amend, or push commits unless explicitly instructed by the user.
8. For non-trivial tasks, use the task lifecycle protocol.
9. Long-term project knowledge belongs under `.agent/memory/`.
10. Temporary task state belongs under `.agent/active/`.

## Rule Priority

When instructions conflict, follow this priority order:

1. Current user instruction
2. `.agent/active/`
3. `.agent/project_rules/`
4. `.agent/memory/`
5. `~/.agent-rules/codex/`
6. `AGENTS.md`

Higher-priority instructions override lower-priority instructions.

## Safety Rules

Before destructive actions, stop and ask for confirmation.

Destructive actions include:

- deleting files or directories
- resetting git history
- force pushing
- changing public APIs
- changing return codes
- changing serialized formats
- modifying build or packaging behavior broadly
- large refactors unrelated to the current task

Do not run broad cleanup or formatting over the entire repository unless explicitly requested.

## Working Style

For complex tasks:

1. Read relevant context.
2. Produce or update a plan.
3. Work in small stages.
4. Record progress in `.agent/active/state.json`.
5. Request review when a stage is ready.
6. Finalize only after validation.

Avoid one-shot large changes.
