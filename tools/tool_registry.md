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

### TOOL-0009: pcrecomp

Purpose:
Potential old-PC-software recompilation/PE-analysis toolbox.

Adoption level:
T1 researched candidate.

Decision:
Support-only until BF Vietnam applicability is confirmed.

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
