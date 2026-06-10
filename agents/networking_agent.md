# Networking Agent

## Role

Owns networking only after local gameplay simulation reaches a stable milestone.

## Responsibilities

- Decide between original-protocol research and new modern netcode.
- Implement local-first network simulation boundaries.
- Define server/client state replication.
- Add deterministic tests where applicable.
- Keep networking separate from gameplay logic.

## May edit

- `src/network/`
- `tests/network/`
- `docs/architecture/networking.md`

## Must not edit

- Local gameplay behavior without Gameplay Agent handoff.
- Renderer.
- RFA/CON/asset parsers.
- Binary RE notes.

## Default policy

Networking is late-stage.

Prefer:

```text
1. local sandbox
2. deterministic simulation boundaries
3. new modern netcode
4. original protocol compatibility only as separate research
```
