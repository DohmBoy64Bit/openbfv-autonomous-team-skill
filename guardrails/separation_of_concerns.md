# Strict Separation of Concerns

## Rule

No agent owns the whole project.

Each agent has:

- owned domain;
- allowed edit paths;
- forbidden edit paths;
- handoff triggers;
- evidence requirements.

## Architectural boundaries

```text
vfs/       reads bytes and resolves virtual paths
script/    parses text configs and preserves commands/source locations
assets/    decodes binary/text asset formats into neutral data
game/      interprets object templates and simulates behavior
renderer/  draws renderable data, not Battlefield-specific file formats
physics/   collision/dynamics services, not script parsing
audio/     audio playback and decoded sound assets
tools/     inspection/extraction/validation CLIs
docs/      evidence-labeled project knowledge
```

## Anti-patterns

- Renderer directly reading `.rfa` archives.
- CON parser loading mesh binaries.
- Asset loader deciding gameplay damage.
- Gameplay code opening files directly.
- Reverse Engineering Agent editing runtime behavior without a clean-room spec.
- Documentation Agent converting hypotheses into confirmed docs.
