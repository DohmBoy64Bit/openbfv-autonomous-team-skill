
# Hex / Binary Inspection Tool Registry

Track binary inspection tools used by OpenBFVietnam.

## Adoption levels

- `T0`: Mentioned only
- `T1`: Researched
- `T2`: Installed locally
- `T3`: Smoke-tested
- `T4`: Used in workflow
- `T5`: Required dependency

## Tools

### HEX-0001: ImHex

Purpose:
Visual binary structure inspection and `.hexpat` Pattern Language experiments.

Adoption level:
T0 candidate.

Owner:
Binary Inspection / ImHex Agent + Tool Automation / MCP Integration Agent.

Safe discovery:

```powershell
imhex --version
imhex --help
```

Notes:
Do not make ImHex a required dependency unless the project explicitly accepts it as T5.

### HEX-0002: Kaitai Struct

Purpose:
Declarative binary format specifications and generated parser experiments.

Adoption level:
T0 candidate.

Owner:
Binary Inspection / ImHex Agent + Asset Format Agent + QA/Parity Agent.

Notes:
Kaitai specs are hypotheses until verified by tests and evidence.

### HEX-0003: Rizin

Purpose:
Scriptable command-line binary inspection, bytes, strings, offsets, and repeatable evidence.

Adoption level:
T0 candidate.

Owner:
Tool Automation / MCP Integration Agent + Reverse Engineering Agent + Binary Inspection / ImHex Agent.

### HEX-0004: 010 Editor

Purpose:
Commercial visual hex editor with Binary Templates.

Adoption level:
T0 optional candidate.

Owner:
Binary Inspection / ImHex Agent.

Notes:
Do not assume the user owns this. Keep optional.

### HEX-0005: Python byte probes

Purpose:
Small reproducible scripts for reading offsets, endian values, tables, counts, hashes, and sanity checks.

Adoption level:
T1 standard technique.

Owner:
Tools/CLI Agent + Binary Inspection / ImHex Agent.

Notes:
Scripts must not embed proprietary sample data.

## Current status

No binary inspection tool is required by default. Detect locally and promote adoption level only after evidence and smoke tests.
