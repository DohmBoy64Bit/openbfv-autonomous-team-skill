# Frontend Registry

This file records AI frontend/editor/terminal detection and setup status.

## Detection levels

- F0 unknown
- F1 user stated
- F2 repo marker detected
- F3 local command/config detected
- F4 official docs verified
- F5 config written and smoke-tested

## Frontends

| Frontend | Status | Evidence | Repo markers | Config/rules target | MCP target | Notes |
|---|---|---|---|---|---|---|
| Generic AGENTS.md | Supported fallback | Project policy | `AGENTS.md` | `AGENTS.md` | N/A | Use when frontend unknown |
| Cursor | Candidate | Verify current docs before writing | `.cursor/`, `.cursor/rules/`, `.cursorrules` | Project rules / AGENTS.md | Cursor MCP settings | Do not assume legacy vs modern rule format without verification |
| OpenCode | Candidate | Verify current docs before writing | `opencode.json`, `.opencode/` | agents/config/permissions | `mcp` option | Use only after config path confirmed |
| Antigravity/Gemini | Candidate | Verify current docs before writing | `.gemini/`, `AGENTS.md` | skills/AGENTS.md where verified | Gemini/Antigravity MCP config | Prefer official docs/local UI over blog/forum claims |
| Warp | Candidate | Verify current docs before writing | Warp workspace metadata if present | agent instructions | Warp MCP JSON snippet/UI | Prefer UI/project guidance if exact config path unknown |
| VS Code | Candidate | Verify current docs before writing | `.vscode/` | workspace recommendations | extension-dependent | Do not assume installed extensions |
| Continue/Roo/Kilo/Codex/Claude Code | Candidate | User/frontend verification required | varies | adapter-specific | adapter-specific | Add only after user selects or repo markers confirm |

## Rule

If multiple candidates are detected, ask the user which one to configure.
