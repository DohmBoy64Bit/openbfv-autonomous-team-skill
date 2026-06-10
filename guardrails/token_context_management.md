# Token and Context Management

## Goals

- Avoid blowing through tokens.
- Keep context fresh.
- Make future sessions independent from chat history.
- Preserve decisions and evidence in repo-backed memory.

## Required context refresh

Before work:

1. Read `.ai/memory/project_state.md`.
2. Read `.ai/memory/task_board.md`.
3. Read `.ai/memory/decisions.md`.
4. Read only task-relevant files.

After work:

1. Update memory.
2. Move stable findings into docs.
3. Record handoff if another agent is needed.
4. Mark stale assumptions.
5. Summarize what changed.

## Context packets

Use `.ai/memory/context_packets.md` for short task-specific summaries:

```md
## Context Packet: RFA-001

Task:
Relevant facts:
Relevant files:
Evidence:
Open questions:
Do not read unless needed:
```

## Token-saving rules

- Do not paste full files unless requested.
- Use file path + line/offset references.
- Prefer diffs/summaries.
- Use TODO IDs instead of repeating large context.
- Summarize long logs into key lines and attach paths.
