# Confirmed-Only Policy

## Rule

Everything added as fact must be 100% confirmed by acceptable evidence.

## Allowed confirmed evidence

- Public documentation from a reputable/project-relevant source.
- Direct observation of original game files.
- Official/community tool output.
- Runtime trace from original game.
- Debugger observation.
- Ghidra/IDA/Binary Ninja address-backed analysis.
- Automated test proving behavior.
- Cross-source agreement between independent evidence types.

## Not enough for confirmed status

- AI memory.
- A guess.
- A single ambiguous forum comment.
- A decompiler variable name.
- A pattern from a different game unless verified in BF Vietnam.
- "It works in my quick test" without reproduction steps.

## Required language

Use:

- `CONFIRMED:`
- `HYPOTHESIS:`
- `NEEDS VERIFICATION:`
- `REJECTED:`

## Source code rule

If behavior is not confirmed, the code must either:

1. avoid implementing it;
2. implement it behind a clearly named experimental path;
3. log it as unknown;
4. include a TODO with evidence requirement.
