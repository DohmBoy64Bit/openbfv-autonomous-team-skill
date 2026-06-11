# OpenBFVietnam Autonomous Team Skill Package

**Version:** 1.2.0  
**Date:** 2026-06-11

This package defines a comprehensive AI skill/team system for **OpenBFVietnam**: a clean-room, data-compatible modern engine reimplementation / port strategy for **Battlefield Vietnam**.

The intended project style is similar in spirit to OpenMW/OpenBlack-style engine reimplementations:

- original user-owned game data is required at runtime;
- original proprietary assets are never committed to the repository;
- the new engine interprets original data formats, scripts, archives, maps, and assets;
- decompilation and binary reverse engineering are support tools only, used when public data, original files, tools, and runtime observation are insufficient.

## Top-level goals

1. Build a modern engine/runtime that can read original Battlefield Vietnam data.
2. Start with RFA mounting, `.con` / `.inc` / `.tweak` parsing, asset loading, and a free-camera map viewer.
3. Use evidence-backed development only.
4. Use automation, MCP tools, Ghidra MCP, debugger tooling, existing community tools, and pre-existing scripts when applicable.
5. Maintain strict separation of concerns across agents and source modules.
6. Keep context fresh and token usage bounded through repo-backed memory and handoff summaries.
7. Use ImHex/hex-tool workflows for binary format hypotheses without treating visual observations as confirmed facts.
8. Support an optional static recompilation / binary-lift / hybrid track without replacing the clean-room default route.

## Package layout

Flat layout as shipped (authoring, evals, and skill development):

```text
openbfv-autonomous-team-skill/
  SKILL.md              # Cursor skill entrypoint (YAML frontmatter)
  README.md
  INSTALL.md
  CHANGELOG.md
  manifest.json         # machine-readable file index
  agents/               # 18 specialist role definitions
  guardrails/
  memory/
  tools/
  templates/
  docs/
  prompts/
  evals/                # regression test prompts (evals.json)
```

Production OpenBFVietnam repos should deploy under `.ai/` (see `INSTALL.md`). `SKILL.md` includes path resolution so the flat package layout still works during development.

## How to use

### OpenBFVietnam repo (recommended)

Copy this package into your OpenBFVietnam repo using the canonical `.ai/` layout. Full mapping and post-install bootstrap steps are in `INSTALL.md`.

```text
OpenBFVietnam/
  SKILL.md
  docs/                 # project docs (merge with package docs/)
  .ai/
    memory/
    agents/
    tools/
    templates/
    guardrails/
    prompts/
    reference/          # Repomixr bundles, etc.
    manifest.json       # optional index
```

After install, run the v1.1 bootstrap flow in `INSTALL.md` (frontend detection, dependency discovery, optional Repomixr/GitLab setup).

### Cursor Agent Skills

`SKILL.md` includes YAML frontmatter (`name`, `description`) for Cursor skill triggering. Install by copying this entire directory to:

- **Personal:** `~/.cursor/skills/openbfv-autonomous-team-skill/`
- **Project:** `.cursor/skills/openbfv-autonomous-team-skill/`

Keep bundled folders (`agents/`, `guardrails/`, `memory/`, etc.) alongside `SKILL.md`. Cursor loads metadata from frontmatter and reads the body when the skill triggers.

### Single-file fallback

If your tool supports only one skill file, start with `SKILL.md` and selectively inline agent files as needed. The agent dispatch table in `SKILL.md` lists which bundled file to load per task.

## Agents and evidence model

**19 agents** cover planning, evidence, research, formats, binary inspection, tooling, rendering, gameplay, RE, static recompilation/binary-lift, and workspace/GitLab adapters. `SKILL.md` contains the full dispatch table; each role is defined under `agents/`.

**Evidence buckets:** `CONFIRMED`, `HYPOTHESIS`, `TODO / NEEDS VERIFICATION`, `REJECTED / CONTRADICTED`.

**Evidence levels (E0–E6):** from unknown/speculation through public docs, observed game files, tool output, runtime behavior, binary analysis, and independent compatibility tests.

**Tool adoption levels (T0–T5):** from mentioned-only through required project dependency.

## Non-negotiable project principle

**If a claim is not confirmed by acceptable evidence, it is not a project fact.**

Unconfirmed information must use the buckets above. Confirmed information must cite direct evidence: file path, offset, tool output, public source, runtime log, debugger trace, Ghidra address, test result, or official/modding-tool behavior.

## Evals

Regression prompts live in `evals/evals.json`. Use them to compare with-skill vs without-skill behavior after skill changes. Eval workspaces are stored as siblings to this package (e.g. `openbfv-autonomous-team-skill-workspace/`).

## Changelog summary

### v1.2.0

- Optional Static Recompilation / Binary-Lift Agent and Hybrid Track support
- Recompilation track guardrails preserving clean-room boundaries
- PCRECOMP/Ghidra/decomp.me-style evidence workflow
- DecompileAll and ExportDecompMeFunctionPack outputs classified as evidence artifacts, not clean-room source
- Stable D3D9-compatible baseline before Vulkan migration by default


### v1.1.2

- Binary Inspection / ImHex Agent for `.hexpat` hypotheses, byte-level evidence, and format-research handoffs
- ImHex workflow and hex-tool registry covering ImHex, Kaitai Struct, Rizin, 010 Editor, Python probes, `xxd`, and `hexdump`
- Binary inspection guardrails requiring offsets, sizes, endian assumptions, evidence levels, and independent verification
- Binary inspection memory, report template, prompt, and evidence folders


### v1.1.1

- Cursor skill YAML frontmatter and trigger description
- AI package layout, path resolution, resource-loading guidance, agent dispatch table
- Unified `.ai/` as canonical install layout
- `evals/evals.json` for regression testing

### v1.1.0

- dependency auto-discovery/install/clone/build guardrails
- Repomixr reference-repo pipeline for public GitHub references
- circuit breakers for loops, scope drift, hallucinated implementation, and codebase mangling
- frontend/workspace detection and adapter setup (Cursor, Antigravity, Warp, OpenCode, Codex, Claude Code, VS Code-compatible setups, Continue, Roo/Kilo-style tools, generic `AGENTS.md` fallback)
- GitLab/GitHub remote detection and GitLab setup guidance using safe `glab` workflows
- new memory/templates/reports for frontend, GitLab, dependency, and reference-repo state

All additions are additive and preserve the original evidence-first OpenBFVietnam skill behavior.
