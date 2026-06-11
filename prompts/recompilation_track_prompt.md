# Recompilation Track Prompt

Use this prompt when the user asks for static recompilation, binary lifting, pcrecomp, decomp.me function packets, generated C, or a hybrid playable-port path for Battlefield Vietnam.

```text
Use the OpenBFVietnam skill and assign the Static Recompilation / Binary-Lift Agent as primary owner.

Task:
Pursue the requested recompilation/binary-lift work without weakening the clean-room route.

Required workflow:
1. Read SKILL.md and resolve .ai/ paths.
2. Read project_state.md, task_board.md, decisions.md, and evidence_index.md.
3. Read agents/static_recompilation_agent.md.
4. Read guardrails/recompilation_track_policy.md.
5. Read tools/pcrecomp_recompilation_workflow.md and tools/ghidra_mcp_notes.md when relevant.
6. Define the selected mode: tool-evaluation, static recompilation, or hybrid.
7. Record target executable path, hash, version, and legal source status.
8. Gather PE/import/function evidence before generating or modifying code.
9. Keep generated/binary-derived output isolated under recomp/generated or tools/recomp/experiments.
10. Treat DecompileAll.java and ExportDecompMeFunctionPack.java outputs as evidence artifacts, not clean-room source.
11. For renderer work, target stable D3D9-compatible baseline first, then plan Vulkan migration.
12. Update memory and produce a recompilation track report.

Stop if the task would commit proprietary files, copy decompiled code into clean-room source, or replace renderer/platform subsystems without a stable baseline or explicit user approval.
```
