# Context Loading Protocol

This protocol defines how an agent should load context in any repository.

## Required Startup Steps

Before planning or modifying code:

1. Read `AGENTS.md` if it exists.
2. Read global rules under `~/.agent-rules/codex/`.
3. Inspect `.agent/` if it exists.
4. Load the minimum necessary project context.
5. Load the current task state if present.

If expected context files are missing, continue with available context and mention the missing files when relevant.

## Project Context Locations

Project-specific information should be stored under:

```text
.agent/
```

Typical structure:

```text
.agent/
  project_rules/
    overrides.md

  memory/
    project_overview.md
    module_map.md
    architecture.md
    api_contracts.md
    platform_notes.md
    testing_rules.md
    known_issues.md

  active/
    task.md
    state.json
    plan.md
    review.md
    final_report.md
    commit_message.md
    global_rule_candidates.md

  archive/
```

## Always Read If Present

For most non-trivial tasks, read:

```text
.agent/project_rules/overrides.md
.agent/memory/project_overview.md
.agent/active/task.md
.agent/active/state.json
```

## Read When Relevant

Read `.agent/memory/module_map.md` when locating code or understanding module boundaries.

Read `.agent/memory/architecture.md` for architecture, refactor, lifecycle, or cross-module tasks.

Read `.agent/memory/api_contracts.md` before changing public APIs, return codes, ABI, SDK interfaces, serialized data, or compatibility behavior.

Read `.agent/memory/platform_notes.md` for platform-specific work, such as iOS, Android, CoreML, NNAPI, OpenGL, MediaCodec, CUDA, or build tools.

Read `.agent/memory/testing_rules.md` before running, adding, or modifying tests.

Read `.agent/memory/known_issues.md` for debugging crashes, regressions, memory issues, performance issues, or previously observed failures.

## Do Not Overload Context

Do not read every file blindly if the task is small.

Prefer:

1. minimal required context first
2. targeted project memory second
3. source files third
4. logs and generated files only when needed

Context should be loaded according to task relevance.
