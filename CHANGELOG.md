# Changelog

## v1.2.0 - Optional static recompilation / binary-lift hybrid track

This update is additive. It preserves the clean-room OpenMW/OpenBlack-style default route and adds a bounded recompilation support track for users who explicitly want PCRECOMP/Ghidra/decomp.me evidence outputs, static recompilation experiments, or a hybrid playable-port route.

### Added

- Added `agents/static_recompilation_agent.md` for optional static recompilation / binary-lift ownership.
- Added `guardrails/recompilation_track_policy.md` to keep generated/binary-derived work isolated from clean-room implementation.
- Added `tools/pcrecomp_recompilation_workflow.md` for PCRECOMP/Ghidra/decomp.me-style evidence and tool workflow.
- Added `prompts/recompilation_track_prompt.md`.
- Added `templates/recompilation_track_report.md`.
- Added `docs/architecture/recompilation_track.md`.

### Modified

- Updated `SKILL.md` with optional recompilation/hybrid route, track-selection rules, and stable-build-before-Vulkan policy.
- Updated `tools/pcrecomp_candidate_notes.md` to classify PCRECOMP as optional support / recompilation-track candidate, not default architecture.
- Updated `tools/tool_registry.md` with recompilation-track tools: PCRECOMP PE/disasm/lift, Ghidra DecompileAll, ExportDecompMeFunctionPack, DumpBounds, FindRefs, and DisasmRange.
- Updated `agents/renderer_agent.md` with stable D3D9-compatible baseline before Vulkan migration.
- Updated `agents/reverse_engineering_agent.md` with rules for DecompileAll/function-packet evidence artifacts.
- Updated `agents/tool_automation_mcp_agent.md` with PCRECOMP/Ghidra dependency detection and smoke-test duties.
- Updated `agents/project_lead.md` with track-selection responsibility.
- Updated `memory/project_state.md`, `memory/task_board.md`, and `memory/decisions.md` with optional recompilation-track state, tasks, and ADR-0004.
- Updated `README.md` and `manifest.json` to version `1.2.0`.

### Explicitly preserved

- Clean-room data-compatible engine as default route.
- No proprietary assets/executables/extracted data committed.
- Evidence-first and confirmed-only policy.
- Strict separation of concerns.
- Ghidra MCP as bounded support tool.
- Existing RFA/CON/assets/map-viewer milestone order.
- Binary Inspection / ImHex workflow and guardrails.


## v1.1.2 - Binary inspection and ImHex workflow expansion

This update is strictly additive. No existing agent, guardrail, memory template, tool doc, prompt, or project policy was removed.

### Added agent

- Added `agents/binary_inspection_hex_agent.md` for ImHex/hex-tool binary inspection, `.hexpat` hypotheses, byte-level evidence reports, and handoffs to RFA/VFS or Asset Format owners.

### Added guardrail

- Added `guardrails/binary_inspection_hex_policy.md` covering ImHex, Kaitai Struct, Rizin, Python byte probes, `xxd`, `hexdump`, and similar tools.
- Added explicit rules forbidding original-file patching, committing proprietary binary samples, inventing field names, or treating one visual observation as confirmed semantics.

### Added tool docs

- Added `tools/imhex_workflow.md` for manual and agent-assisted ImHex workflows.
- Added `tools/hex_tool_registry.md` to track ImHex, Kaitai Struct, Rizin, 010 Editor, Python probes, and other binary inspection tools.

### Added memory/template/prompt/docs

- Added `memory/binary_inspection_findings.md`.
- Added `templates/binary_inspection_report.md`.
- Added `prompts/binary_inspection_prompt.md`.
- Added `docs/file_formats/imhex/README.md`.
- Added `docs/file_formats/imhex/pattern_style_guide.md`.
- Added `docs/evidence/binary_inspection/README.md`.

### Modified existing files additively

- Updated `SKILL.md` with Binary Inspection / ImHex dispatch and v1.1.2 rules.
- Updated `README.md` to version `1.1.2`, agent count, and changelog summary.
- Updated `INSTALL.md` with ImHex/binary inspection setup mapping.
- Updated `memory/task_board.md` with binary inspection/tooling tasks.
- Updated `tools/tool_registry.md` with v1.1.2 hex-tool candidates.
- Updated `agents/asset_format_agent.md`, `agents/rfa_vfs_agent.md`, `agents/tool_automation_mcp_agent.md`, and `agents/evidence_librarian.md` with Binary Inspection / ImHex handoff rules.
- Updated `evals/evals.json` with a regression case for unknown binary inspection behavior.
- Updated `manifest.json` to version `1.1.2` and list all new files.

### Explicitly preserved

- Clean-room OpenMW/OpenBlack-style project model.
- Evidence-first and 100%-confirmed-only policy.
- E0-E6 evidence levels.
- T0-T5 tool adoption levels.
- Strict separation of concerns.
- Repo-backed memory workflow.
- Anti-token-bloat/context freshness rules.
- Existing subagent roster and responsibilities.
- Ghidra MCP and pcrecomp candidate-support handling.
- Dependency, Repomixr, frontend, GitLab, and circuit-breaker expansions.
- Legal/no-proprietary-assets policy.


## v1.1.1 - Cursor skill compliance and path unification

### Fixed

- Added YAML frontmatter (`name`, `description`) to `SKILL.md` for Cursor skill triggering.
- Added AI package layout, path resolution, resource-loading guidance, and agent dispatch table to `SKILL.md`.
- Unified `.ai/` as canonical install layout; fixed bare `memory/` and `tools/` references in agents, task board, and tool registry.
- Expanded `prompts/subagent_dispatch_prompt.md` with agent file lookup table.
- Updated `INSTALL.md` and `README.md` to document canonical `.ai/` layout, Cursor install, evals, and v1.1.1 feature summary.

## v1.1.0 - Additive automation, frontend, GitLab, Repomixr, dependency, and circuit-breaker expansion

This update is strictly additive. No existing agent, guardrail, memory template, tool doc, prompt, or project policy was removed.

### Added agents

- Added `agents/frontend_workspace_integration_agent.md` for detecting/asking which AI frontend/editor/terminal is active and preparing rule/MCP/workspace setup.
- Added `agents/repository_hosting_gitlab_agent.md` for GitHub/GitLab remote detection, GitLab setup planning, CI templates, and safe auth handling.

### Added guardrails

- Added `guardrails/dependency_install_policy.md` for dependency auto-discovery, safe install, clone, and build-from-source rules.
- Added `guardrails/circuit_breakers.md` for loop detection, codebase-mangling detection, evidence breakers, and recovery reports.
- Added `guardrails/frontend_environment_policy.md` for frontend detection, ambiguity handling, adapter setup, and generic fallback behavior.
- Added `guardrails/gitlab_setup_policy.md` for safe GitLab/GitHub remote detection, `glab` usage, auth/token safety, and CI boundaries.

### Added tool docs

- Added `tools/repomixr_reference_pipeline.md` to make `DohmBoy64Bit/repomixr` a first-class reference-repo bundling workflow.
- Added `tools/dependency_status.md` to track discovered/missing/installed/smoke-tested tools.
- Added `tools/frontend_registry.md` to track frontend detection status and setup targets.
- Added `tools/gitlab_setup.md` for GitLab CLI, remote, CI, and label setup guidance.

### Added memory templates

- Added `memory/reference_repos.md` for public reference repos and Repomixr bundle metadata.
- Added `memory/frontend_environment.md` for detected/selected frontend state.
- Added `memory/git_remote_state.md` for Git/GitLab/GitHub hosting state.

### Added report templates

- Added `templates/dependency_install_report.md`.
- Added `templates/reference_repo_report.md`.
- Added `templates/frontend_setup_report.md`.
- Added `templates/gitlab_setup_report.md`.

### Added prompts

- Added `prompts/frontend_setup_prompt.md`.
- Added `prompts/gitlab_setup_prompt.md`.

### Added docs

- Added `docs/architecture/frontend_integration.md`.
- Added `docs/architecture/repository_hosting.md`.

### Modified existing files additively

- Updated `SKILL.md` with v1.1 addendum covering dependency automation, Repomixr, circuit breakers, frontend/workspace setup, and GitLab setup.
- Updated `README.md` with v1.1 feature summary.
- Updated `INSTALL.md` with frontend/GitLab/dependency setup notes.
- Updated `agents/tool_automation_mcp_agent.md` with dependency discovery/install/clone/build and frontend/GitLab handoff duties.
- Updated `agents/research_agent.md` with Repomixr reference-repo workflow duties.
- Updated `memory/task_board.md` with new bootstrap tasks.
- Updated `tools/tool_registry.md` with Repomixr, frontend detection, GitLab/glab, and dependency status entries.
- Updated `tools/mcp_registry.md` with frontend adapter and safety notes.
- Updated `tools/applicability_gate.md` with dependency/frontend/GitLab adoption gates.
- Updated `manifest.json` to version `1.1.0` and list all new files.

### Explicitly preserved

- Clean-room OpenMW/OpenBlack-style project model.
- Evidence-first and 100%-confirmed-only policy.
- E0-E6 evidence levels.
- T0-T5 tool adoption levels.
- Strict separation of concerns.
- Repo-backed memory workflow.
- Anti-token-bloat/context freshness rules.
- Existing subagent roster and responsibilities.
- Ghidra MCP and pcrecomp candidate-support handling.
- Legal/no-proprietary-assets policy.
