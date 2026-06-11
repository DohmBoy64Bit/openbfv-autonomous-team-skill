# pcrecomp / PCRECOMP Candidate Notes

Status:
Optional support tool and optional static-recompilation-track candidate.

Current policy:
Do not make pcrecomp or PCRECOMP the primary OpenBFVietnam architecture by default.

Allowed roles:

- PE/import/export analysis.
- Section, entropy, DRM/packer, and dependency inventory.
- Function discovery and classification support.
- Ghidra helper scripts, including one-file decompile and per-function decomp.me packets.
- Direct call graph and bounds-assisted analysis.
- Static recompilation feasibility study.
- Isolated generated-code experiment only after the user selects the recompilation or hybrid track.

Not allowed roles without explicit project decision:

- Required dependency (`T5`).
- Source of clean-room implementation code.
- Replacement for RFA/CON/assets clean-room milestones.
- Reason to skip evidence review.

Relevant bundled workflow:

- `tools/pcrecomp_recompilation_workflow.md`
- `guardrails/recompilation_track_policy.md`
- `agents/static_recompilation_agent.md`

Open question:
Is PCRECOMP applicable to Battlefield Vietnam's executable and useful enough for the user's selected track?

Required evaluation:

- Read current PCRECOMP docs.
- Check license.
- Check supported binary/tool workflows.
- Run metadata-only PE/import/section smoke test first.
- Test Ghidra helper scripts on known small functions before exporting all functions.
- Determine whether it helps active BFVietnam tasks.
- Keep adoption at `T1`/`T2` until smoke-tested.
- Move to `T3` only after a repeatable smoke test.
- Move to `T4` only after it produces useful evidence or an isolated experiment.
- Do not move to `T5` without explicit decision and reproducible project benefit.
