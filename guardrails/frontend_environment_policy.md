# Frontend / Workspace Environment Policy

## Purpose

Make the skill portable across Cursor, Antigravity, Warp, OpenCode, Codex, Claude Code, VS Code, Continue, Roo/Kilo Code, and other agentic frontends without assuming one environment.

## Main rule

Detect the frontend when possible. If detection is ambiguous, ask the user which frontend to configure before writing frontend-specific files.

## Detection categories

- `F0`: Unknown, no evidence
- `F1`: User stated frontend
- `F2`: Repo marker detected
- `F3`: Local command/config detected
- `F4`: Official docs verified for current setup
- `F5`: Config written and frontend smoke-tested

## Generic fallback

When frontend is unknown, create or update only generic project-local files:

- `AGENTS.md`
- `SKILL.md`
- `.ai/memory/*`
- setup report templates

Do not write frontend-specific config paths until verified.

## Setup outputs by frontend

The agent may prepare these when selected and verified:

- Cursor: project rules / AGENTS.md / MCP notes
- OpenCode: `opencode.json`, agents, permissions, MCP config
- Antigravity/Gemini: project/shared skills or `AGENTS.md`, MCP config notes
- Warp: MCP JSON snippet and agent instructions
- VS Code-compatible: workspace recommendations and extension notes
- Continue/Roo/Kilo/Codex/Claude Code: adapter notes only until exact config paths are verified

## Safety

- Do not edit global user config unless explicitly approved.
- Prefer repo-local setup over global setup.
- Keep personal paths/secrets out of committed files.
- Mark unverified frontend paths as TODO, not fact.
