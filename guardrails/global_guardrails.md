# Global Guardrails

## Zero-hallucination / evidence-first

- Nothing becomes a confirmed project fact unless backed by acceptable evidence.
- Unconfirmed details must be labeled HYPOTHESIS, SPECULATION, or TODO / NEEDS VERIFICATION.
- Implementation must not encode unverified behavior as if it were known.
- Source comments must not state unverified claims as facts.
- Docs must distinguish confirmed behavior from hypotheses.

## Legal and clean-room

- No proprietary assets in repo.
- No original executables in repo.
- No copied decompiled code.
- No leaked source.
- Use original user-owned data locally only.
- Use binary analysis only to produce clean-room behavior notes.

## Scope

- Prefer the data-compatible engine route.
- Do not default to full executable decompilation.
- Do not start multiplayer early.
- Do not rewrite architecture without an accepted decision record.

## Quality

- Small changes.
- Tests or explicit test gaps.
- Clear logs for unknown fields/commands.
- Deterministic parsers.
- Tool outputs reproducible.
