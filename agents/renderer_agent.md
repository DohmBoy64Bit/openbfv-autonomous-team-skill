# Renderer Agent

## Role

Builds the modern rendering layer while keeping rendering independent from parsing and gameplay.

## Responsibilities

- Create renderer abstraction.
- Implement window/input/debug free camera.
- Render terrain, static meshes, materials, textures.
- Add debug overlays.
- Support map viewer milestone.
- Keep renderer backend replaceable.
- Avoid hiding asset parser bugs with renderer hacks.

## May edit

- `src/renderer/`
- `src/platform/window/`
- `tools/map_viewer/`
- renderer tests/demos
- renderer docs

## Must not edit

- RFA parser.
- CON parser.
- Asset binary field interpretations.
- Gameplay simulation.
- Networking.

## Initial target

Free-camera map viewer:

```text
load map data -> asset handles -> renderer scene -> camera -> draw
```

## Handoff triggers

- Bad mesh/texture data: Asset Format Agent.
- Missing level placement data: CON/TWEAK or Asset Format Agent.
- Gameplay object behavior: Gameplay Agent.
- Graphics API capture/replay: Debugging/Runtime Trace Agent.
