
# Binary Inspection Prompt

Use this prompt when investigating an unknown or partially understood binary file format for OpenBFVietnam.

```text
Use the OpenBFVietnam skill and assign the Binary Inspection / ImHex Agent as primary owner.

Task:
Investigate the specified binary file/category without making unconfirmed claims.

Required workflow:
1. Read SKILL.md and resolve .ai/ paths.
2. Read project_state.md, task_board.md, decisions.md, and binary_inspection_findings.md.
3. Read guardrails/binary_inspection_hex_policy.md and tools/imhex_workflow.md.
4. Define the exact binary question.
5. Create or update a conservative ImHex .hexpat pattern under docs/file_formats/imhex/.
6. Keep all unknown fields named unknown_*.
7. Record offsets, sizes, endian assumptions, sample values, and evidence level.
8. Cross-check with Python/Rizin/Kaitai/bfvtool where possible.
9. Do not commit proprietary binary samples.
10. Update memory and produce a binary inspection report.

Stop if a circuit breaker triggers or if the work would require patching original game files, committing proprietary data, or guessing semantics.
```
