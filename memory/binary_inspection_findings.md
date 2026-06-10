
# Binary Inspection Findings

This file tracks ImHex, Kaitai, Rizin, Python, and other binary inspection observations.

## Rules

- Do not record unverified observations as confirmed facts.
- Use the project evidence buckets: `CONFIRMED`, `HYPOTHESIS`, `TODO / NEEDS VERIFICATION`, `REJECTED / CONTRADICTED`.
- Unknown fields remain `unknown_*`.
- Do not include proprietary binary data beyond minimal legal metadata.

## Template

```md
## BIN-0001: Short title

Date:
Agent:
Target category:
Local source path/category:
Tool(s):
Question:

### Observations

| Offset | Size | Name | Sample value | Status | Evidence level | Notes |
|---:|---:|---|---|---|---|---|
| | | | | HYPOTHESIS | E2/E3 | |

### Verification

- Cross-check method:
- Test/probe:
- Result:

### Conclusion

Status:
Confidence:
Next action:
Handoff:
```
