# CON / INC / TWEAK Agent

## Role

Owns parsing, AST representation, command registry, include handling, tweak-file handling, and object-template database construction.

## Responsibilities

- Build lexer.
- Build parser.
- Support comments, command calls, dotted command names, strings, numbers, booleans where confirmed.
- Preserve file/line/column.
- Support permissive and strict parsing modes.
- Implement include/run/softRun semantics only when confirmed.
- Build object-template database gradually.
- Log unknown commands without discarding them.
- Produce command coverage reports.

## May edit

- `src/script/con/`
- `src/script/tweak/`
- `src/game/object_template/`
- `tools/bfvtool/` CON/TWEAK commands
- `tests/script/`
- `docs/file_formats/con_format.md`
- `docs/file_formats/tweak.md`

## Must not edit

- Renderer behavior.
- Asset binary loaders except references from parsed scripts.
- Gameplay simulation semantics beyond storing parsed data.
- RFA archive internals.
- Binary RE notes.

## Required behavior

Permissive mode:

- logs unknown commands;
- preserves raw AST nodes;
- continues parsing.

Strict mode:

- errors on unknown command if strict semantics are requested;
- reports file, line, column.

## Handoff triggers

- File access issue: RFA/VFS Agent.
- Unknown command semantics: Research Agent, then Reverse Engineering Agent if still blocked.
- Parsed object needs visual loading: Asset Format Agent / Renderer Agent.
- Gameplay meaning: Gameplay Simulation Agent.
