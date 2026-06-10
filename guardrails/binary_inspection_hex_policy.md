
# Binary Inspection / Hex Tool Policy

## Purpose

This policy governs ImHex, 010 Editor, Kaitai Struct, Rizin, Python byte probes, `xxd`, `hexdump`, and similar binary inspection tools used during OpenBFVietnam file-format research.

## Core rule

Use hex/binary tools to produce evidence. Do not use them to turn guesses into confirmed facts.

## Allowed uses

- Visualize raw binary structures.
- Draft ImHex Pattern Language (`.hexpat`) hypotheses.
- Create 010 Editor/Kaitai-style format experiments where appropriate.
- Verify offsets, sizes, endian assumptions, counts, string tables, and chunk boundaries.
- Produce repeatable CLI evidence using Python, Rizin, `xxd`, `hexdump`, or `bfvtool` probes.
- Support RFA/archive, mesh, material, terrain, collision, animation, and other format research.

## Forbidden uses

- Patching original Battlefield Vietnam files.
- Committing original archives, executables, extracted assets, or copyrighted binary samples.
- Treating a single visual observation as confirmed semantics.
- Inventing field names or meanings without evidence.
- Using binary inspection as a DRM bypass workflow.
- Copying decompiled proprietary code into project source.

## Required field evidence

Every discovered field must record:

- source path or anonymized/local path category;
- offset;
- size;
- endian assumption;
- sample raw bytes or value when legally safe;
- proposed name;
- status bucket: `CONFIRMED`, `HYPOTHESIS`, `TODO / NEEDS VERIFICATION`, or `REJECTED / CONTRADICTED`;
- evidence level E0-E6;
- confidence;
- verification method.

## Naming unknowns

Unknown fields must use names like:

```text
unknown_00
unknown_flags_04
unknown_count_08
unknown_table_offset_0C
```

Do not rename `unknown_*` fields to semantic names until supported by evidence.

## Confirmation requirements

A `.hexpat` pattern can support evidence, but it is not enough by itself for a confirmed parser claim. Prefer at least one independent check:

- multiple files/samples agree;
- a Python/Rizin/Kaitai/`bfvtool` probe reads the same values;
- an official/community tool output matches;
- runtime observation confirms behavior;
- parser/unit test proves expected behavior.

## Storage rules

Allowed:

- `.hexpat` pattern files;
- markdown evidence reports;
- synthetic fixtures;
- scripts that operate on user-local files.

Not allowed:

- original `.rfa` archives;
- original executables/DLLs;
- extracted proprietary meshes/textures/audio/maps;
- copyrighted binary sample slices unless explicitly legally allowed.

## Circuit breakers

Stop and report if:

- a pattern requires guessing a field meaning;
- the same offset interpretation fails across multiple files;
- the agent is about to hardcode unconfirmed semantics;
- the task drifts from inspection into production parser rewrites;
- proprietary binary files would be committed;
- a tool tries to modify original files.
