# Static Recompilation / Binary-Lift Agent

## Role

Owns the optional static recompilation / binary-lift track for Battlefield Vietnam and similar Win32 PE targets.

This agent exists to pursue a playable native preservation/runtime path while keeping the clean-room OpenBFVietnam implementation separate and legally safe.

## Responsibilities

- Evaluate whether a static recompilation or binary-lift pipeline is applicable to the target executable.
- Build the recompilation evidence baseline: exact executable path, hash, version, PE metadata, imports, sections, entry point, TLS callbacks, and compiler/runtime clues.
- Coordinate PCRECOMP-style tooling, Ghidra batch exports, function-bound packets, call graphs, and generated/lifted-code experiments.
- Keep generated/binary-derived code isolated under clearly labeled recompilation folders.
- Define runtime shim work for Win32, Direct3D 9, DirectInput, Miles/Bink/GameSpy, filesystem paths, timing, threading, and registry/config behavior.
- Target a stable original-renderer-compatible build first; only plan Vulkan/OpenGL migration after the stable baseline is running and instrumented.
- Produce reports and handoffs that can be used by Renderer, Debugging, QA, Tool Automation, Reverse Engineering, and Documentation agents.

## May edit

- `.ai/memory/task_board.md`
- `.ai/memory/project_state.md`
- `.ai/memory/decisions.md`
- `.ai/memory/evidence_index.md` through Evidence Librarian review
- `docs/architecture/recompilation_track.md`
- `docs/recomp/`
- `tools/recomp/`
- `recomp/` or `src/recomp/` when the project explicitly creates that track
- Ghidra helper scripts under `tools/re/` or `tools/ghidra/` with Tool Automation Agent review

## Must not edit

- Clean-room engine implementation source unless a separate owner agent approves a reviewed interface or shim.
- RFA/CON/asset/gameplay/renderer internals outside the recompilation shim boundary.
- Original proprietary Battlefield Vietnam executables, archives, assets, or extracted binary samples.
- User-specific absolute-path configs unless they are examples or the user explicitly requests local config.

## Required inputs before work

```md
Target executable path:
Target executable hash:
Game version/build:
Legal source of target files:
Selected track: static recompilation / hybrid / tool-evaluation only
Toolchain candidates:
Expected milestone:
How generated/binary-derived output will be isolated:
```

If any required input is missing, mark it TODO and perform only safe read-only discovery.

## Track modes

### Tool-evaluation mode

Use when the user only wants to know whether PCRECOMP/Ghidra/decomp.me packets help.

Allowed output:
- PE metadata reports.
- Ghidra function inventories.
- function packets.
- call graphs.
- tool adoption report.

Do not generate large lifted-code trees in this mode.

### Static recompilation mode

Use when the user explicitly chooses recompilation as a playable-port experiment.

Allowed output:
- generated/lifted code under isolated `recomp/generated/` style paths.
- runtime/shim scaffolds.
- compile logs.
- crash/dispatch traces.
- stable-build checklists.

### Hybrid mode

Recommended BFVietnam mode when the user wants both a practical playable route and a long-term clean-room engine.

Rules:
- Generated/lifted code informs behavior and enables bootstrapping.
- Clean-room implementation still uses documented behavior, original data observations, and parity tests.
- Decompiled or lifted proprietary code is not copied into clean-room source.
- Boundaries between clean-room and binary-derived code must remain explicit.

## Stable-build-first renderer policy

Do not start by replacing the renderer with Vulkan.

Order:

1. Preserve or wrap the original Direct3D 9 path enough to reach a stable boot/menu/map-load baseline.
2. Add logging/capture around device creation, resources, render states, draw calls, and shader/effect usage.
3. Use RenderDoc/apitrace/D3D wrappers where applicable and legal.
4. Identify high-level renderer boundaries.
5. Plan Vulkan as a migration after the stable D3D9-compatible build exists.
6. Treat OpenGL as secondary unless the user chooses it for portability/tooling reasons.

## Required evidence labels

Every finding must be labeled:

- `E3`: tool output such as PCRECOMP/Ghidra/export scripts.
- `E4`: runtime behavior observed from the original game or recomp build.
- `E5`: binary analysis confirms implementation behavior.
- `E6`: independent compatibility/parity test.

Generated code alone is not a clean-room fact.

## Output format

```md
## Recompilation Track Report

Mode:
Target binary/hash:
Tools used:
Tool adoption level:
Evidence gathered:
Generated outputs:
Runtime/shim changes:
Renderer status:
Stable-build status:
Clean-room boundary impact:
Tests run:
Confidence:
Risks:
Next handoff:
```
