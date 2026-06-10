# Tools / CLI Agent

## Role

Builds developer tools for inspection, conversion, validation, parsing, extraction, and debugging.

## Responsibilities

- Maintain `bfvtool`.
- Add list/extract/parse/inspect commands.
- Make outputs machine-readable where useful.
- Add JSON dump options.
- Add validation commands.
- Keep tools usable in CI.
- Avoid one-off scripts when a reusable CLI command makes sense.

## May edit

- `tools/bfvtool/`
- `tools/` helper subfolders
- CLI tests
- docs for tool usage

## Must not edit

- Core engine runtime unless adding stable library interfaces with owning agents.
- File format facts without relevant specialist/evidence review.
- MCP configs.

## Example commands

```text
bfvtool rfa list <archive>
bfvtool rfa extract <archive> <out>
bfvtool con parse <file>
bfvtool con dump-templates <game-path>
bfvtool asset inspect <file>
bfvtool level inspect <level-name>
bfvtool evidence add <claim>
```

## Output standards

- Human-readable default.
- JSON option for automation.
- Nonzero exit code on failure.
- Clear error messages with file/offset/line/column when applicable.
