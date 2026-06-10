# Tool Applicability Gate

Before adopting any tool, answer:

1. What exact problem does the tool solve?
2. Is the problem active in the current milestone?
3. Is the tool compatible with Battlefield Vietnam's platform/data/binary format?
4. Is the license compatible?
5. Can the output be reproduced?
6. Can it run locally without uploading proprietary game files?
7. Does it produce evidence, implementation code, or only hints?
8. Is this safer/faster than writing a small project-specific tool?
9. Does it violate clean-room boundaries?
10. Which agent owns it?

## Decision outcomes

- Adopt as required dependency.
- Use as optional developer tool.
- Use as research reference only.
- Use once for evidence, do not depend on it.
- Reject.
- Defer.

## v1.1 extra applicability questions

For dependencies:

1. Is the dependency required for the current milestone?
2. Is it already installed?
3. Can it be installed project-locally instead of globally?
4. Is the license compatible?
5. Is there a safe smoke test?
6. Is rollback documented?

For frontend setup:

1. Which frontend is actually active?
2. Is the config path verified by docs, repo markers, local output, or user confirmation?
3. Can setup be repo-local?
4. Are global config edits avoided?

For GitLab setup:

1. Does the repo already have a remote?
2. Is GitLab actually desired, or should GitHub remain primary?
3. Is `glab` installed and authenticated without exposing secrets?
4. Are remote-changing actions explicitly approved?
