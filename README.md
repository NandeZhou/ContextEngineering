# Agent Rules

Shared agent workflow rules for Codex-style coding agents.

## Layout

```text
AGENTS.md
codex/
  global_rules.md
  context_loading_protocol.md
  task_lifecycle.md
  two_agent_protocol.md
  memory_rules.md
```

`AGENTS.md` is the thin bootloader to copy into each project. The real reusable workflow lives under `codex/`.

## Install

Clone this repository to the standard local path:

```bash
git clone git@github.com:<owner>/agent-rules.git ~/.agent-rules
```

Update it later with:

```bash
git -C ~/.agent-rules pull --ff-only
```

## Use In A New Project

From the project root:

```bash
test -e AGENTS.md || cp ~/.agent-rules/AGENTS.md ./AGENTS.md
mkdir -p .agent/project_rules .agent/memory .agent/active .agent/archive
```

If the project already has an `AGENTS.md`, merge the bootloader content manually instead of overwriting it.

If the project already has a `.agent/` directory, keep its existing content and add only missing subdirectories as needed.

## Design

The project-level `AGENTS.md` should stay small. It only points agents to the global rules and the project-local `.agent/` directory.

Do not duplicate lifecycle, memory, review, or commit rules inside project `AGENTS.md`; keep those rules in `~/.agent-rules/codex/`.
