# Ghidra MCP Notes

Status:
Candidate tool, not yet required.

Use when:
- Public docs and original data do not answer a bounded question.
- Ghidra automation can reduce manual RE work.
- The result will be converted into clean-room notes, not copied code.

Setup should be documented by Tool Automation Agent.

Required before use:
- confirm installed Ghidra version;
- confirm local-only operation;
- confirm MCP config path;
- run smoke test;
- define exact RE question.

Example bounded question:

```md
Question:
Which original executable function appears to handle command name `ObjectTemplate.create`?

Evidence needed:
String xrefs, function address, caller/callee context, not copied pseudocode.

Output:
Clean-room note describing observed dispatch pattern and confidence.
```
