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


## Optional recompilation track status

- Optional static recompilation / binary-lift track is available as a support/playable-port path.
- The primary project architecture remains clean-room and data-compatible unless the user explicitly selects recompilation or hybrid mode.
- Hybrid mode may use PCRECOMP/Ghidra/decomp.me-style outputs as evidence artifacts while keeping generated/binary-derived code isolated.
- Recompilation renderer order is stable D3D9-compatible baseline first, Vulkan migration later.
