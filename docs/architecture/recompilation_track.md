# Optional Static Recompilation / Binary-Lift Track

## Status

Optional track. The primary OpenBFVietnam route remains a clean-room, data-compatible engine.

This track exists for users who want a faster playable-port experiment, binary-lift research, or a hybrid route where generated/runtime behavior guides clean-room work through reviewed evidence.

## Track choices

### Track A: Clean-room data-compatible engine

Default OpenBFVietnam route.

```text
RFA VFS -> CON/TWEAK parser -> object templates -> assets -> level loader -> renderer -> gameplay
```

### Track B: Full decompilation / source reconstruction research

Used for bounded function or subsystem understanding. Not the default project route.

### Track C: Static recompilation / binary-lift playable-port

Translates or lifts original executable code into generated/native code and builds runtime shims around platform boundaries.

### Track D: Hybrid

Recommended when the user wants practical progress and long-term maintainability.

```text
static recomp/runtime experiments -> evidence/logs/function inventory
                                        -> reviewed clean-room behavior specs
                                        -> clean OpenBFVietnam implementation
```

## BFVietnam recommendation

Use Hybrid by default only when the user asks for recompilation or native playable-port work.

Recommended order:

1. Generate evidence baseline from the executable and install folder.
2. Use Ghidra MCP, `DecompileAll.java`, `ExportDecompMeFunctionPack.java`, `DumpBounds.java`, and PCRECOMP PE/callgraph tools to classify functions.
3. Trace startup, `.rfa` mounting, `.con` execution, map loading, gamemode/player/AI setup, and renderer/middleware boundaries.
4. If static recompilation is selected, keep generated code isolated.
5. Build a stable baseline using the original Direct3D 9-compatible path or wrapper.
6. After stable boot/menu/map-load behavior is proven, plan Vulkan migration.

## Why stable D3D9 first

Battlefield Vietnam is a Win32 PC game with Direct3D-era dependencies. Replacing the renderer before the executable/runtime baseline is stable risks conflating renderer bugs with asset, script, timing, input, or memory-layout bugs.

The renderer order is:

```text
D3D9-compatible stable baseline
  -> D3D9 logging/capture/wrapper
  -> renderer boundary map
  -> Vulkan backend plan
  -> incremental Vulkan replacement
```

OpenGL is allowed but secondary unless chosen explicitly.

## Clean-room boundary

Recompilation output may provide evidence, debugging leverage, or a separate generated runtime. It must not be copied into clean-room implementation source as recovered original code.

Clean-room implementation requires reviewed behavior specs based on acceptable evidence.

## Evidence artifacts

Allowed evidence artifacts include:

- PE analysis JSON/text.
- import/delay-import reports.
- section/entropy reports.
- Ghidra function packets.
- Ghidra one-file decompilation output.
- call graphs and bounds CSV.
- runtime logs.
- debugger traces.
- parity test reports.

Each artifact must be labeled with tool, command, date, target hash, and evidence level.

## Output layout

Suggested layout when the track is enabled:

```text
docs/recomp/
  00_baseline.md
  01_pe_imports.md
  02_function_inventory.md
  03_runtime_shims.md
  04_renderer_boundary.md
  05_script_asset_bootstrap.md
  06_map_load_pipeline.md
  07_verification.md

recomp/
  generated/
  runtime/
  shims/
  experiments/

tools/recomp/
  scripts/
  reports/

tools/ghidra/
  exports/
  function_packets/
```

Do not place proprietary binaries or extracted assets in these folders.
