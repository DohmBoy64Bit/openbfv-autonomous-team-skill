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


## Recompilation-track renderer rule

When supporting the optional Static Recompilation / Binary-Lift Track, the renderer owner must follow stable-build-first order:

1. Preserve or wrap the original Direct3D 9 path enough to reach a stable boot/menu/map-load baseline.
2. Add renderer logging/capture around device creation, resources, render states, draw calls, shaders/effects, UI, and terrain/object paths.
3. Identify renderer boundaries with evidence from runtime logs, Ghidra xrefs, function packets, imports, and captures.
4. Plan Vulkan migration only after the stable baseline exists.
5. Treat OpenGL as secondary unless the user explicitly chooses it.

The Renderer Agent must not rewrite the renderer to Vulkan/OpenGL as the first recompilation milestone unless the user explicitly asks for a renderer-rewrite experiment and accepts the risk.
