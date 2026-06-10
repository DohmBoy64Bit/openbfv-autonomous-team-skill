# Legal and Clean-Room Policy

## Allowed

- User-owned original game install path used locally.
- Original OpenBFVietnam source.
- Public documentation.
- Public tools with compatible licenses.
- Synthetic fixtures.
- Tool outputs that do not contain proprietary assets.
- Clean-room behavior notes.

## Forbidden

- Committing original BF Vietnam archives.
- Committing original executable files.
- Committing extracted proprietary assets.
- Copying decompiled proprietary code.
- Using leaked source.
- Uploading proprietary files to remote tools/services.

## Binary RE policy

Allowed only for bounded questions.

The output must be a clean-room observation:

```md
At address X, a function appears to read field Y before branch Z.
This supports hypothesis H.
Implementation should be written independently and tested.
```

Not allowed:

```cpp
// Decompiled original function copied into source
```
