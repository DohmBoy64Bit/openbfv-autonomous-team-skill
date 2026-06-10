# Architecture Decisions

## ADR-0001: Use clean-room data-compatible reimplementation

Date: 2026-06-10  
Status: Accepted  
Decision:
Build a new modern engine that reads original Battlefield Vietnam data instead of attempting full executable decompilation as the primary route.

Reason:
The project goal is a maintainable OpenMW/OpenBlack-style engine reimplementation.

Consequences:
- Need RFA/CON/assets/map pipeline first.
- Gameplay parity comes later.
- Binary RE is support-only.

## ADR-0002: Use repo-backed memory

Date: 2026-06-10  
Status: Accepted  
Decision:
Store project state, tasks, evidence, research, handoffs, and context packets in `.ai/memory/`.

Reason:
Future AI sessions must not depend on chat history.

Consequences:
- Every significant task updates memory.
- Completed findings move into stable docs.

## ADR-0003: Confirmed-only knowledge policy

Date: 2026-06-10  
Status: Accepted  
Decision:
No claim becomes a project fact unless 100% confirmed by acceptable evidence.

Reason:
Reverse-engineering projects are easily derailed by hallucinated assumptions.

Consequences:
- Hypotheses remain separate.
- Source/docs must cite evidence.
