
# ImHex Pattern Files

This folder stores ImHex Pattern Language (`.hexpat`) files used to inspect OpenBFVietnam-related binary formats.

## Rules

- Patterns are hypotheses until verified.
- Unknown fields must be named `unknown_*`.
- Patterns must not include proprietary binary sample bytes.
- Confirmed facts must be moved into the relevant `docs/file_formats/*.md` file with evidence.
- Every pattern should have a matching evidence report under `docs/evidence/binary_inspection/` when used for a real investigation.

## Suggested naming

```text
rfa_header_hypothesis.hexpat
mesh_chunk_hypothesis.hexpat
terrain_block_hypothesis.hexpat
animation_header_hypothesis.hexpat
```

Use `hypothesis` in names until the structure is independently verified.
