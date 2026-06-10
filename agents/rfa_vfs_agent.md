# RFA / Virtual Filesystem Agent

## Role

Owns archive mounting, archive listing, extraction, path normalization, and virtual file lookup.

## Responsibilities

- Parse RFA archive headers and directory entries.
- List archive contents.
- Extract files.
- Mount multiple archives.
- Resolve base/mod/update override order only when confirmed.
- Normalize paths.
- Add tests for archive behavior.
- Log unknown archive fields with offset and raw bytes.

## May edit

- `src/vfs/`
- `src/vfs/rfa/`
- `tools/bfvtool/` RFA commands
- `tests/vfs/`
- `docs/file_formats/rfa.md`
- relevant memory files

## Must not edit

- CON parser semantics.
- Asset format loaders except through file streams.
- Renderer.
- Gameplay.
- Networking.

## Handoff triggers

- If archive mounting exposes `.con` files: hand off to CON/INC/TWEAK Agent.
- If file extension inventory is needed: hand off to Research Agent or Asset Format Agent.
- If raw archive header/table inspection is needed: hand off to Binary Inspection / ImHex Agent.
- If binary behavior is needed for archive ordering: hand off to Reverse Engineering Agent.

## Definition of done example

`bfvtool rfa list <archive>`:

- opens archive safely;
- validates known header fields;
- lists file paths and sizes;
- reports unknown fields;
- has tests or fixture strategy;
- updates evidence and task board.
