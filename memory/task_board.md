# Task Board

## Active

### SETUP-001: Install skill package into repo

Owner: Project Lead Agent  
Status: Not started  
Definition of done:
- `SKILL.md` present at repo root or AI rules folder.
- `.ai/memory/`, `.ai/agents/`, `.ai/tools/`, `.ai/templates/` created.
- Project state initialized.
- User confirms target repo/tool environment.

## Backlog

### EVID-001: Build public research index

Owner: Research Agent  
Definition of done:
- public docs/tools/repos listed;
- each source classified;
- license/status noted;
- unverified claims separated.

### TOOL-001: Evaluate Ghidra MCP

Owner: Tool Automation / MCP Integration Agent  
Definition of done:
- install requirements documented;
- MCP config example created;
- smoke test plan written;
- adoption level assigned.

### TOOL-002: Evaluate pcrecomp applicability

Owner: Tool Automation / MCP Integration Agent + Research Agent  
Definition of done:
- confirmed whether pcrecomp helps BF Vietnam;
- role classified as dependency/reference/candidate/ignore;
- no adoption without evidence.

### RFA-001: Implement RFA archive listing

Owner: RFA/VFS Agent  
Definition of done:
- can open user-provided archive locally;
- list paths/sizes;
- report unknown fields;
- tests/fixture strategy documented.

### CON-001: Build CON lexer/parser first pass

Owner: CON/INC/TWEAK Agent  
Definition of done:
- parse comments/commands/args/source locations;
- preserve unknown commands;
- permissive and strict mode plan;
- tests.

### ASSET-001: Asset extension inventory

Owner: Asset Format Agent  
Definition of done:
- inventory file extensions from mounted archives;
- classify known/unknown;
- prioritize texture/mesh/terrain.

### RENDER-001: Empty renderer/window proof

Owner: Renderer Agent  
Definition of done:
- opens window;
- free camera scaffold;
- no direct BF parser dependency.

## Blocked

None.

## v1.1 bootstrap tasks

### DEP-001: Run dependency discovery

Owner: Tool Automation / MCP Integration Agent  
Status: Not started  
Definition of done:
- run safe read-only version/path checks
- update `.ai/tools/dependency_status.md`
- list missing tools
- propose install/build actions requiring approval

### REF-001: Evaluate Repomixr reference workflow

Owner: Research Agent + Tool Automation / MCP Integration Agent  
Status: Not started  
Definition of done:
- identify candidate public repos
- check Repomixr availability
- record candidates in `.ai/memory/reference_repos.md`
- generate no bundles unless approved

### FRONTEND-001: Detect active AI frontend

Owner: Frontend / Workspace Integration Agent  
Status: Not started  
Definition of done:
- inspect repo markers
- classify detection level
- update `.ai/memory/frontend_environment.md`
- if ambiguous, ask user which frontend to configure

### GITLAB-001: Detect repository hosting state

Owner: Repository Hosting / GitLab Agent  
Status: Not started  
Definition of done:
- run safe Git remote checks
- classify GitHub/GitLab/other/no remote
- check glab availability only if GitLab is selected
- update `.ai/memory/git_remote_state.md`

### TOOL-HEX-001: Configure binary inspection toolchain

Owner: Tool Automation / MCP Integration Agent + Binary Inspection / ImHex Agent  
Status: Not started  
Definition of done:
- ImHex/Kaitai/Rizin/Python/xxd/hexdump availability discovered safely;
- no global installs performed without approval;
- `.ai/tools/hex_tool_registry.md` updated;
- smoke test plan recorded;
- no proprietary game files opened or committed during setup.

### FORMAT-HEX-001: Create binary inspection workflow for first unknown format

Owner: Binary Inspection / ImHex Agent  
Status: Not started  
Definition of done:
- exact binary question recorded;
- `.hexpat` pattern drafted under `docs/file_formats/imhex/` if useful;
- all unknown fields named `unknown_*`;
- binary inspection report written;
- independent cross-check planned or performed;
- owning implementation agent identified for handoff.



## v1.2 optional recompilation-track tasks

### RECOMP-001: Establish BFVietnam recompilation evidence baseline

Owner: Static Recompilation / Binary-Lift Agent + Tool Automation / MCP Integration Agent  
Status: Not started  
Definition of done:
- target executable path and hash recorded;
- PE/import/delay-import/section reports generated locally;
- tool commands and output paths recorded;
- no proprietary executable or extracted asset committed;
- evidence levels assigned.

### RECOMP-002: Generate Ghidra function evidence artifacts

Owner: Reverse Engineering Agent + Static Recompilation / Binary-Lift Agent  
Status: Not started  
Definition of done:
- Ghidra project created or opened;
- `DecompileAll.java` or `ExportDecompMeFunctionPack.java` output generated for selected bounded functions first;
- `DumpBounds.java` or function inventory produced if useful;
- outputs classified as evidence artifacts;
- key startup/map/script/render functions recorded with addresses and confidence.

### RECOMP-003: Stable D3D9-compatible baseline plan

Owner: Static Recompilation / Binary-Lift Agent + Renderer Agent + Debugging / Runtime Trace Agent  
Status: Not started  
Definition of done:
- import/middleware shim list created;
- original D3D9 path preservation/wrapping strategy documented;
- boot/menu/map-load smoke-test definition written;
- Vulkan migration explicitly deferred until stable baseline evidence exists.

### RECOMP-004: Vulkan migration plan after stable baseline

Owner: Renderer Agent  
Status: Blocked until RECOMP-003 passes  
Definition of done:
- D3D9 renderer boundary evidence exists;
- capture/logging strategy exists;
- Vulkan abstraction contract proposed;
- parity risks documented.
