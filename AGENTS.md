# AGENTS.md

This repository uses my standard agent workflow.

## Startup

Before doing any work, load and follow the global agent rules from:

```text
~/.agent-rules/codex/
```

If the global rules are missing, stop and ask the user to sync them from the private agent-rules repository.

Do not invent missing global rules.

## Project Context

Project-specific context is stored under:

```text
.agent/
```

Follow the global context-loading protocol to decide which `.agent/` files to read.

Do not put long project explanations directly in this `AGENTS.md`. Project-specific rules, memory, active task state, and archives belong under `.agent/`.
