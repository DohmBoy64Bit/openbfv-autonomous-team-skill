
# ImHex Workflow

## Purpose

ImHex is the preferred free visual hex editor / binary structure workbench for OpenBFVietnam. Use it to draft and validate `.hexpat` Pattern Language files for unknown or partially understood Battlefield Vietnam/Refractor-era binary data.

ImHex is evidence support, not final proof by itself.

## Adoption level

Initial status: `T0` candidate until detected locally.

Recommended progression:

- `T1`: researched and considered useful;
- `T2`: installed locally;
- `T3`: smoke-tested with `imhex --version` or a GUI/manual test;
- `T4`: used in a documented binary inspection report;
- `T5`: only if the project decides ImHex is required, which is not the default.

## Owner agents

- Binary Inspection / ImHex Agent
- Asset Format Agent
- RFA/VFS Agent
- Evidence Librarian Agent
- Tool Automation / MCP Integration Agent

## Standard paths

```text
docs/file_formats/imhex/              # .hexpat patterns and style notes
docs/evidence/binary_inspection/      # binary inspection reports
.ai/tools/hex_tool_registry.md        # tool availability/status
.ai/memory/binary_inspection_findings.md
```

Use flat paths only when the package is not installed into `.ai/` yet.

## Manual UI workflow

1. Open ImHex.
2. Open the user-local binary target.
3. Import or open a `.hexpat` pattern from `docs/file_formats/imhex/`.
4. Run the pattern.
5. Inspect Pattern Data / highlighted fields.
6. Record offsets, sizes, raw values, and unknown fields in an evidence report.
7. Cross-check observations with a repeatable script or tool before confirming semantics.

## Agent workflow

The agent may create or update `.hexpat` files, but should not claim they are confirmed unless independently verified.

Required steps:

1. Define the binary question.
2. Create/update a `.hexpat` pattern with conservative names.
3. Keep unknown fields as `unknown_*`.
4. Add comments showing evidence status and TODOs.
5. Ask the user to run ImHex manually when GUI confirmation is required.
6. Add a repeatable Python/Rizin/Kaitai/`bfvtool` check if possible.
7. Write a binary inspection report.

## CLI detection

Safe discovery commands:

```powershell
imhex --version
imhex --help
```

Some ImHex builds expose Pattern Language CLI features. Do not assume this is available until verified locally.

## Pattern rules

- Use conservative struct names.
- Use explicit endian declarations.
- Prefer `unknown_*` until semantics are confirmed.
- Do not use one file sample as final proof.
- Do not encode proprietary sample bytes into committed patterns.

## Example skeleton

This is a generic skeleton only; it is not a confirmed Battlefield Vietnam format:

```cpp
#pragma endian little

struct UnknownHeader {
    char magic[4];
    u32 unknown_04;
    u32 unknown_08;
    u32 unknown_0C;
};

UnknownHeader header @ 0x00;
```

## When to hand off

- If a pattern suggests archive layout: hand off to RFA/VFS Agent.
- If a pattern suggests asset layout: hand off to Asset Format Agent.
- If a repeatable probe is needed: hand off to Tools/CLI Agent.
- If evidence classification is unclear: hand off to Evidence Librarian Agent.
