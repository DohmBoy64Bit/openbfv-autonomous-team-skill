# Tool Registry

Track all non-MCP tools here.

## Adoption levels

- T0: Mentioned only
- T1: Researched
- T2: Installed locally
- T3: Smoke-tested
- T4: Used in workflow
- T5: Required dependency

## Template

```md
## TOOL-ID: Tool name

Purpose:
Problem solved:
Adoption level:
Version:
Install path:
License:
Local-only: yes/no
Requires proprietary files: yes/no
Smoke test:
Known limitations:
Owner agent:
Decision:
```

## Candidate tools

### TOOL-0001: Ghidra

Purpose:
Static binary analysis.

Adoption level:
T1 researched / candidate.

Owner:
Reverse Engineering Agent + Tool Automation Agent.

### TOOL-0002: PyGhidra

Purpose:
Scriptable Ghidra automation.

Adoption level:
T0/T1 candidate.

### TOOL-0003: x64dbg

Purpose:
Runtime debugging of Windows executable behavior.

Adoption level:
T0 candidate.

### TOOL-0004: WinDbg

Purpose:
Runtime debugging, crash/trace analysis.

Adoption level:
T0 candidate.

### TOOL-0005: Process Monitor

Purpose:
Filesystem/archive loading trace.

Adoption level:
T0 candidate.

### TOOL-0006: RenderDoc

Purpose:
Graphics capture and renderer behavior observation where applicable.

Adoption level:
T0 candidate.

### TOOL-0007: Capstone

Purpose:
Disassembly support for custom tools/scripts.

Adoption level:
T0 candidate.

### TOOL-0008: LIEF / pefile

Purpose:
PE inspection and import/export analysis.

Adoption level:
T0 candidate.

### TOOL-0009: pcrecomp / PCRECOMP

Purpose:
Potential old-PC-software recompilation, PE-analysis, Ghidra export, function classification, and optional static-recompilation experiment toolbox.

Adoption level:
T1 researched candidate.

Owner:
Tool Automation / MCP Integration Agent + Static Recompilation / Binary-Lift Agent.

Decision:
Support-only or optional recompilation-track tool until BF Vietnam applicability is smoke-tested and explicitly selected. Not a clean-room source dependency by default.

Relevant docs:
- `tools/pcrecomp_candidate_notes.md`
- `tools/pcrecomp_recompilation_workflow.md`
- `guardrails/recompilation_track_policy.md`

## v1.1 added tool candidates

| Tool | Purpose | Adoption level | Owner | Notes |
|---|---|---|---|---|
| Repomixr | Generate AI-readable bundles from public GitHub reference repos | T0 | Research + Tool Automation | Reference-only until evaluated |
| glab | GitLab CLI for auth/status/repo/issue/CI workflows | T0 | Repository Hosting / GitLab Agent | Use safe read-only checks first |
| Frontend detector | Detect Cursor/OpenCode/Antigravity/Warp/etc. workspace markers | T0 | Frontend / Workspace Integration Agent | Repo-local detection first |
| Dependency status tracker | Track missing/installed/smoke-tested tools | T0 | Tool Automation / MCP Integration Agent | See `.ai/tools/dependency_status.md` |

## v1.1.2 added binary inspection tool candidates

| Tool | Purpose | Adoption level | Owner | Notes |
|---|---|---|---|---|
| ImHex | Visual binary structure inspection and `.hexpat` Pattern Language hypotheses | T0 | Binary Inspection / ImHex + Tool Automation | Optional until installed/smoke-tested |
| Kaitai Struct | Declarative binary format specs and parser experiments | T0 | Binary Inspection / ImHex + Asset Format + QA/Parity | Specs are hypotheses until verified |
| Rizin | Scriptable CLI binary inspection and offset evidence | T0 | Tool Automation + Binary Inspection / ImHex | Useful for repeatable evidence |
| 010 Editor | Commercial Binary Template workflow | T0 | Binary Inspection / ImHex | Optional; do not assume license |
| Python byte probes | Repeatable offset/endian/table checks | T1 | Tools/CLI + Binary Inspection / ImHex | Do not embed proprietary samples |


## v1.2.0 added recompilation-track tool candidates

| Tool | Purpose | Adoption level | Owner | Notes |
|---|---|---|---|---|
| PCRECOMP PE tools | PE/import/delay-import/section/catalog evidence | T1 | Tool Automation + Static Recompilation | Metadata-only smoke test first |
| PCRECOMP disasm/callgraph | Function discovery and call graph support | T1 | Static Recompilation + Reverse Engineering | Cross-check with Ghidra before confirming |
| PCRECOMP lift32/runtime32 | Optional isolated generated-code experiment | T0/T1 | Static Recompilation | Do not mix with clean-room source |
| Ghidra DecompileAll.java | One-file Ghidra pseudocode evidence artifact | T1 | Reverse Engineering + Static Recompilation | Evidence only, not source |
| Ghidra ExportDecompMeFunctionPack.java | Per-function asm/context/C packet export | T1 | Reverse Engineering + Static Recompilation | Good for bounded function work |
| Ghidra DumpBounds/FindRefs/DisasmRange | Function bounds, xrefs, and range evidence | T1 | Reverse Engineering | Prefer for bounded questions |
