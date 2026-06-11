# Recompilation Track Policy

## Purpose

This policy controls optional static recompilation, binary-lift, decomp.me, and generated-code workflows for OpenBFVietnam.

The primary OpenBFVietnam route remains a clean-room, data-compatible engine. The recompilation track is an optional support/playable-port path and must not weaken legal, evidence, or separation-of-concerns rules.

## Non-negotiable rules

1. Do not claim static recompilation recovers original source code.
2. Do not mix binary-derived generated code into clean-room source without an explicit architecture decision and boundary review.
3. Do not commit proprietary Battlefield Vietnam executables, archives, extracted assets, or copied decompiled source.
4. Require the user to provide their own legal install/executable locally.
5. Keep generated/lifted output under clearly labeled paths such as `recomp/generated/` or `tools/recomp/experiments/`.
6. Treat Ghidra C, DecompileAll output, ExportDecompMeFunctionPack output, decomp.me attempts, and PCRECOMP output as evidence artifacts, not clean-room implementation source.
7. Every function name, subsystem claim, and behavior claim needs evidence and an evidence level.
8. Do not promote tool output to confirmed behavior until it is cross-checked by disassembly, runtime behavior, or tests.
9. Runtime shims must log unknown behavior instead of silently guessing.
10. Renderer modernization must follow stable-build-first order: original/D3D9-compatible baseline first, Vulkan/OpenGL migration later.

## Allowed artifacts

Allowed in repo:

- scripts that operate on user-owned binaries locally;
- metadata reports, hashes, import lists, address maps, function inventories, and call graphs;
- generated code only in explicitly labeled recompilation experiment folders when the project has opted into that track;
- clean-room notes derived from reviewed evidence;
- synthetic tests and non-proprietary fixtures.

Not allowed in repo:

- original game executables;
- original archives/assets;
- extracted proprietary files;
- copied decompiled proprietary source in clean-room implementation folders;
- DRM circumvention artifacts unless legally reviewed and explicitly approved for local-only research.

## Source-of-truth hierarchy for recomp work

Use evidence in this order:

1. Runtime behavior from the original legal install (`E4`).
2. Binary analysis/disassembly confirming behavior (`E5`).
3. Repeatable compatibility/parity tests (`E6`).
4. Tool output from Ghidra, PCRECOMP, DecompileAll, ExportDecompMeFunctionPack, call graphs, PE analysis (`E3`).
5. Public modding/tool docs (`E1`) and observed original data files (`E2`).

Tool output can guide work but does not become a confirmed source-level fact by itself.

## Required track-selection question

When the user asks about recompilation, static recompilation, binary lifting, full EXE decompilation, generated C, pcrecomp, decomp.me, or renderer replacement from original executable behavior, ask or infer the intended track:

- clean-room data-compatible engine;
- full decompilation/source reconstruction research;
- static recompilation/binary-lift playable-port;
- hybrid track.

If the user already clearly selected hybrid or static recompilation, do not ask again; proceed with the bounded task.

## Stable build before Vulkan

For Battlefield Vietnam, the default recompilation renderer order is:

1. Import/analyze executable.
2. Build PE/import/function inventory.
3. Generate or export function packets/call graphs.
4. Establish runtime/shim boundary.
5. Preserve or wrap original Direct3D 9 enough to get a stable boot/menu/map-load baseline.
6. Add render logging/capture.
7. Identify high-level renderer boundaries.
8. Plan Vulkan backend migration.

Do not make Vulkan the first milestone unless the user explicitly chooses a renderer-rewrite experiment.

## Circuit breakers

Stop and report if:

- the tool repeatedly produces invalid output for the same binary without new evidence;
- generated code starts being edited into clean-room source;
- the agent claims a function name or subsystem without evidence;
- the work requires committing proprietary files;
- renderer replacement starts before a stable baseline or explicit user approval;
- more than one subsystem boundary is being rewritten in one task.
