# OpenBFVietnam Skill Package Install Notes

## Canonical layout (recommended)

Copy the skill package into your OpenBFVietnam repo using the `.ai/` layout:

```text
SKILL.md              -> repo root (or Cursor skills location)
agents/               -> .ai/agents/
guardrails/           -> .ai/guardrails/
memory/               -> .ai/memory/
tools/                -> .ai/tools/
templates/            -> .ai/templates/
docs/                 -> docs/  (project docs, stays at repo root)
prompts/              -> .ai/prompts/  (optional)
manifest.json         -> .ai/manifest.json  (optional index)
```

All agents and workflows resolve paths per `SKILL.md`: prefer `.ai/` when present.

## Flat layout (skill package development only)

The skill package ships with flat `memory/`, `agents/`, `tools/` folders for authoring and evals. Do not use flat layout in a real OpenBFVietnam repo unless you accept path-resolution fallback behavior.

## Important

Do not commit personal tool configs, original game files, original executables, or extracted proprietary assets.

## v1.1 setup flow

After copying the skill into a project:

1. Run or ask the agent to run the frontend detection prompt in `prompts/frontend_setup_prompt.md`.
2. Run dependency discovery using `guardrails/dependency_install_policy.md` and `.ai/tools/dependency_status.md`.
3. If using public reference repositories, evaluate `tools/repomixr_reference_pipeline.md`.
4. If using GitLab, run the safe detection flow from `prompts/gitlab_setup_prompt.md` before creating remotes or CI files.
5. Do not let any agent install tools, edit global MCP config, authenticate to GitLab, or push to a remote without explicit approval.

## v1.1.2 binary inspection / ImHex setup

When working on unknown binary formats, run or ask the agent to run `prompts/binary_inspection_prompt.md`.

Optional local tool discovery may check:

```powershell
imhex --version
imhex --help
python --version
```

Do not install ImHex, Kaitai Struct, Rizin, 010 Editor, or any other binary inspection tool globally without explicit approval. Do not commit proprietary game files or extracted binary samples.

Recommended install mapping additions:

```text
agents/binary_inspection_hex_agent.md       -> .ai/agents/binary_inspection_hex_agent.md
guardrails/binary_inspection_hex_policy.md -> .ai/guardrails/binary_inspection_hex_policy.md
tools/imhex_workflow.md                     -> .ai/tools/imhex_workflow.md
tools/hex_tool_registry.md                  -> .ai/tools/hex_tool_registry.md
memory/binary_inspection_findings.md        -> .ai/memory/binary_inspection_findings.md
templates/binary_inspection_report.md       -> .ai/templates/binary_inspection_report.md
prompts/binary_inspection_prompt.md         -> .ai/prompts/binary_inspection_prompt.md
docs/file_formats/imhex/                    -> docs/file_formats/imhex/
docs/evidence/binary_inspection/            -> docs/evidence/binary_inspection/
```
