# Repomixr Reference Repo Pipeline

## Purpose

Use `DohmBoy64Bit/repomixr` as a first-class workflow for collecting public GitHub repositories into AI-readable reference bundles when the project needs to repeatedly read docs, examples, or prior art.

## Important distinction

Repomixr bundles are **reference material**, not confirmed project facts.

A claim found in a bundle must still be confirmed through acceptable evidence before it becomes a project fact.

## Best uses

- OpenBlack reference architecture
- OpenMW reference architecture
- BattlefieldRespawn / Refractor prior art
- Ghidra MCP docs/code reference
- pcrecomp candidate evaluation
- public RFA/file-format tools
- renderer architecture examples
- public modding/tool docs mirrored in repos

## Required registry entry

Every bundled repo must be recorded in `.ai/memory/reference_repos.md` with:

- repo URL
- commit hash
- date bundled
- license
- reason for inclusion
- adoption/reference level
- generated bundle path
- whether it may be used as code, docs reference, test oracle, or research-only material

## Allowed storage

Generated bundles should go under ignored/reference-only paths such as:

- `.ai/reference/repomixr/`
- `reference_repos/`
- external workspace folder outside the main repo

Do not mix generated bundles with source code.

## Safety rules

- Do not commit large generated bundles unless the project explicitly wants them versioned.
- Do not copy incompatible licensed code into OpenBFVietnam source.
- Do not use leaked/proprietary repositories.
- Track source commit hashes for reproducibility.

## Suggested workflow

1. Research Agent identifies candidate repos.
2. Tool Automation Agent checks Repomixr availability.
3. Dependency policy verifies Python/Node/npm/repomix availability.
4. Repomixr generates bundles from a JSON repo list.
5. Evidence Librarian records bundle metadata.
6. Subagents use bundles for search/reference, then confirm facts independently.
