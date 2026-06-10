# Frontend Integration Architecture

OpenBFVietnam's autonomous-team skill is frontend-agnostic. It should work in Cursor, Antigravity, Warp, OpenCode, Codex, Claude Code, VS Code-compatible setups, Continue/Roo/Kilo-style tools, and future agentic environments.

## Design principle

Repo-backed memory and `SKILL.md` are the source of truth. Frontend-specific files are adapters.

```text
SKILL.md + .ai/memory
        -> generic AGENTS.md
        -> frontend adapter files
        -> MCP/tool config
```

## Adapter requirements

Each adapter must:

- preserve global guardrails
- link to repo-backed memory
- define allowed tools/MCP servers
- state safety restrictions
- avoid duplicating huge context
- include a smoke-test checklist

## Unknown frontend behavior

If a frontend's config layout is unknown or changed, do not guess. Use generic `AGENTS.md` and ask the user which frontend to configure.
