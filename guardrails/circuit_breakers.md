# Agent Circuit Breakers

## Purpose

Stop autonomous agents before they loop, mangle the codebase, hallucinate implementation details, or drift out of scope.

When any breaker triggers, the agent must stop, report, and request a smaller diagnostic step or handoff.

## Loop detection breakers

Stop if:

- The same fix has been attempted 3 times with no new evidence.
- The same test fails 3 times for the same reason.
- The same files are repeatedly edited without improving test output.
- The agent repeats investigation already recorded in memory.
- The agent cannot explain what changed since the previous attempt.
- The agent is cycling between tools without producing new evidence.

## Codebase mangling breakers

Stop if:

- More than 5 unrelated files are modified for a bounded task.
- Parser, renderer, gameplay, tooling, and docs changes are mixed without a Project Lead task split.
- Public APIs are renamed without an accepted decision record.
- Existing tests are deleted, weakened, or bypassed.
- Unknown behavior is hardcoded as confirmed fact.
- Large generated files are about to be committed.
- Proprietary assets, archives, binaries, or extracted data are about to be committed.
- A subagent edits outside its allowed ownership boundary.

## Evidence breakers

Stop if:

- Implementation requires an unconfirmed file-format field.
- A claim cannot be traced to acceptable evidence.
- Public docs and runtime behavior contradict each other.
- Decompiled proprietary code is about to be copied into project source.
- Tool output is being treated as fact without validation.

## Context/token breakers

Stop if:

- Context is being filled with repeated logs or giant file dumps.
- The task has drifted from its definition of done.
- The agent cannot summarize current task, evidence, files changed, and next step in under 10 lines.
- The agent needs files it has not inspected but is about to edit anyway.

## Recovery report

When a breaker triggers, report:

- breaker triggered
- evidence seen
- files changed
- tests/tool output
- safe rollback suggestion
- smallest next diagnostic step
- recommended handoff target
