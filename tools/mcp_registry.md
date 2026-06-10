# MCP Registry

Track all MCP servers here.

## Safety rules

- Use trusted MCP servers only.
- Prefer local-only.
- Do not expose proprietary game files to remote services.
- Do not allow arbitrary shell execution unless explicitly approved.
- Do not store secrets or personal absolute paths in committed configs.
- Disable MCP tools not needed for current task.

## Template

```md
## MCP-ID: Server name

Purpose:
Adoption level:
Repository:
Version:
Local-only:
Tools exposed:
Risks:
Allowed operations:
Forbidden operations:
Config path:
Smoke test:
Owner:
Decision:
```

## MCP-0001: Ghidra MCP

Purpose:
AI-assisted Ghidra automation for bounded reverse-engineering questions.

Repository:
https://github.com/bethington/ghidra-mcp

Adoption level:
T1 researched candidate.

Best use:
- function discovery
- string/xref search
- `.con` command handler discovery
- asset-loader investigation
- structure/vtable investigation
- batch comments/renames
- p-code emulation if configured
- debugger-assisted runtime checks if configured

Forbidden use:
- copying decompiled code into OpenBFVietnam source
- full-program decomp by default
- replacing public-data-driven implementation
- unreviewed edits to project source

Owner:
Tool Automation / MCP Integration Agent + Reverse Engineering Agent.

## v1.1 frontend MCP adapter notes

MCP configuration is frontend-specific. Before writing config:

1. detect the frontend;
2. verify current config path or UI workflow;
3. prefer repo-local or user-approved config;
4. do not write secrets;
5. smoke-test the MCP server;
6. record the result in the frontend setup report.

Candidate frontends include Cursor, OpenCode, Antigravity/Gemini, Warp, Claude Code, Codex, Continue, Roo/Kilo Code, and VS Code-compatible environments. If config path is not verified, create only documentation and ask the user.
