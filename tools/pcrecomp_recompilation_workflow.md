# PCRECOMP / Static Recompilation Workflow

## Status

Optional support workflow for the Static Recompilation / Binary-Lift Agent and Tool Automation / MCP Integration Agent.

This file documents how PCRECOMP-style tools may support OpenBFVietnam without becoming the primary clean-room architecture by default.

## Relevant tool groups

From the PCRECOMP-Next bundle, the potentially relevant groups are:

- `tools/pe/`: PE metadata, imports, delay imports, section/entropy/DRM checks, install-tree cataloging.
- `tools/disasm/`: 32-bit disassembly and call graph discovery.
- `tools/lift/`: x86-32 lifting and generated-code pipeline experiments.
- `tools/ghidra/`: `DecompileAll.java`, `DumpBounds.java`, `FindRefs.java`, `DisasmRange.java`, `ExportDecompMeFunctionPack.java`, stats and function export scripts.
- `runtime/recomp32/`: generated-code runtime model and dispatch/crash-trace concepts.
- `runtime/compat/`: Win32 compatibility/shim examples.

## Recommended BFVietnam order

### R0: Baseline PE inventory

Inputs:
- user-owned `BfVietnam.exe` path;
- hash;
- installed dependency DLLs where available.

Suggested commands:

```bash
python tools/pe/pe_analyze.py BfVietnam.exe --json > docs/recomp/pe_analysis.json
python tools/pe/extract_imports.py BfVietnam.exe > docs/recomp/imports.txt
python tools/pe/delay_imports.py BfVietnam.exe > docs/recomp/delay_imports.txt
python tools/pe/analyze_sections.py BfVietnam.exe > docs/recomp/sections.txt
```

Evidence level: `E3` until cross-checked.

### R1: Ghidra project and function evidence

Use Ghidra MCP or headless scripts. Preferred outputs:

- one-file decompile: `BfVietnam_decompiled.c` from `DecompileAll.java`;
- per-function packets from `ExportDecompMeFunctionPack.java`;
- function bounds CSV from `DumpBounds.java`;
- find-ref reports for key globals/strings/functions;
- call graphs from PCRECOMP callgraph tools.

Treat these as evidence artifacts, not implementation source.

### R2: Function classification

Classify functions into:

- runtime/CRT/library;
- Win32/platform;
- renderer/D3D9;
- VFS/RFA;
- script/console;
- asset loading;
- map/level loading;
- gameplay/game mode/player;
- AI/bots;
- networking/GameSpy;
- audio/video middleware;
- unknown.

Every classification must cite the evidence source: strings, imports, xrefs, function packet, runtime log, or test.

### R3: Optional lift experiment

Only after R0-R2 are useful and the user chooses the recompilation track:

```bash
python -m tools --exe BfVietnam.exe --all --output recomp/generated/
```

or step-by-step:

```bash
python tools/disasm/disasm32.py BfVietnam.exe --output docs/recomp/functions.json
python tools/lift/lift32.py --functions docs/recomp/functions.json --output recomp/generated/
```

Generated output must remain isolated.

### R4: Stable baseline first

Before Vulkan or OpenGL replacement:

- preserve/wrap D3D9 behavior;
- shim filesystem, windowing, input, timing, DirectInput, Miles, Bink, GameSpy as needed;
- log boot/menu/map-load progress;
- build a repeatable crash/trace loop;
- prove a stable baseline with QA reports.

### R5: Vulkan migration later

Only after stable baseline:

- capture/log D3D9 device/resource/draw behavior;
- identify renderer boundaries;
- define a Vulkan renderer contract;
- migrate in slices;
- preserve parity tests.

## Adoption levels

- `T1`: Docs reviewed and applicability assessed.
- `T2`: Tool installed locally.
- `T3`: Smoke-tested on a harmless/sample PE or BFVietnam metadata-only task.
- `T4`: Used for function inventory/classification or isolated generated-code experiment.
- `T5`: Required dependency. Do not promote to T5 without reproducible benefit and explicit project decision.

## Handoffs

- Tool install/config: Tool Automation / MCP Integration Agent.
- Function evidence: Reverse Engineering Agent + Evidence Librarian.
- Generated-code experiments: Static Recompilation / Binary-Lift Agent.
- Runtime crashes: Debugging / Runtime Trace Agent.
- D3D9 logging and Vulkan plan: Renderer Agent.
- Compatibility checks: QA / Parity Agent.
