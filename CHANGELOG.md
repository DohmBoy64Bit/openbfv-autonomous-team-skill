# Changelog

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
