# Project State

## Current milestone

Milestone 0: Skill/package setup and project planning.

## Current status

- OpenBFVietnam strategy selected: clean-room data-compatible engine reimplementation.
- Original assets required from user-owned Battlefield Vietnam install.
- No original assets, archives, or executable files should be committed.
- Decompilation/binary RE is support-only.
- Agent team and guardrails established.

## Current architecture choice

Data-driven modern engine:

```text
RFA VFS -> CON/TWEAK parser -> object templates -> asset loaders -> level loader -> renderer -> gameplay
```

## Active constraints

- Evidence-first.
- Confirmed facts only.
- Strict separation of concerns.
- Repo-backed memory.
- Token/context control.
- Use automation/tools/MCP when applicable.

## Next recommended task

Create initial repo skeleton and start RFA/VFS archive listing research/implementation.
