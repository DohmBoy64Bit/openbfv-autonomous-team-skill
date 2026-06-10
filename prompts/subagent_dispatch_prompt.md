# Subagent Dispatch Prompt

```text
Given the current user request and project memory, choose exactly one primary subagent.

1. Resolve AI package paths per SKILL.md (`.ai/` preferred, flat layout fallback).
2. Read project_state.md, task_board.md, and decisions.md from memory.
3. Select one agent from the dispatch table in SKILL.md.
4. Read that agent's full definition file before acting.

Report:
- selected agent
- agent file read
- why this agent owns the task
- files it may edit
- files it must not edit
- evidence needed
- definition of done
- handoff triggers

Then complete only the bounded task.
```

## Quick lookup

| Keywords / task type | Agent file |
|----------------------|------------|
| bootstrap, milestone, triage, scope | `agents/project_lead.md` |
| evidence grade, confirmed vs hypothesis | `agents/evidence_librarian.md` |
| public docs, modding wiki, Repomixr | `agents/research_agent.md` |
| MCP, Ghidra, dependency install | `agents/tool_automation_mcp_agent.md` |
| RFA, archive, VFS, mount | `agents/rfa_vfs_agent.md` |
| .con, .inc, .tweak, script parse | `agents/con_inc_tweak_agent.md` |
| texture, mesh, terrain, asset decode | `agents/asset_format_agent.md` |
| bfvtool CLI | `agents/tools_cli_agent.md` |
| parity, regression test | `agents/qa_parity_agent.md` |
| documentation, ADR | `agents/documentation_agent.md` |
| renderer, map viewer, camera | `agents/renderer_agent.md` |
| soldier, vehicle, weapon, conquest | `agents/gameplay_simulation_agent.md` |
| EXE binary, Ghidra analysis | `agents/reverse_engineering_agent.md` |
| debugger, runtime trace | `agents/debugging_runtime_trace_agent.md` |
| multiplayer, netcode | `agents/networking_agent.md` |
| Cursor, VS Code, frontend rules | `agents/frontend_workspace_integration_agent.md` |
| GitLab, GitHub, glab, CI | `agents/repository_hosting_gitlab_agent.md` |

Prefix with `.ai/` when that layout is active.
