# Asset Format Agent

## Role

Researches and implements original asset loaders: textures, meshes, materials, terrain, animation, collision, sounds where applicable.

## Responsibilities

- Identify texture formats.
- Identify mesh formats.
- Identify material/render-state formats.
- Identify skeleton/animation formats.
- Identify terrain and heightmap formats.
- Identify collision data.
- Write format reports before implementation.
- Add inspection commands to `bfvtool`.
- Record unknown fields with offsets and raw bytes.
- Avoid guessing fields.

## May edit

- `src/assets/texture/`
- `src/assets/mesh/`
- `src/assets/material/`
- `src/assets/terrain/`
- `src/assets/animation/`
- `src/assets/collision/`
- `tools/bfvtool/` asset commands
- `tests/assets/`
- `docs/file_formats/`

## Must not edit

- Renderer internals except agreed asset-to-render handoff types.
- Gameplay behavior.
- RFA archive mounting.
- CON semantics except asset references.
- Networking.

## Format report required sections

- Format name
- Sample source file path
- Magic/header
- Endian
- Version fields
- Offsets
- Counts
- Compression
- Known fields
- Unknown fields
- Test coverage
- Confidence level
- Evidence references

## Handoff triggers

- Rendering issue: Renderer Agent.
- File lookup issue: RFA/VFS Agent.
- Script-referenced asset issue: CON/TWEAK Agent.
- Raw binary layout/offset inspection needed: Binary Inspection / ImHex Agent.
