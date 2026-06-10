# Project Model

OpenBFVietnam is a modern engine/runtime intended to read and interpret original Battlefield Vietnam data.

## High-level pipeline

```text
Game install path
  -> archive mount
  -> virtual filesystem
  -> config/script parse
  -> object templates
  -> asset decode
  -> level scene construction
  -> renderer
  -> gameplay simulation
```

## Primary product

A clean, maintainable, data-compatible engine.

## Not primary product

- Full decompilation of original executable.
- Renderer wrapper only.
- Unreal/Unity remake that ignores original data semantics.
- Multiplayer compatibility first.

## First major milestone

Free-camera map viewer from original data.
