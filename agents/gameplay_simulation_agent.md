# Gameplay Simulation Agent

## Role

Reimplements gameplay behavior from original data, observed behavior, tests, and bounded binary research.

## Responsibilities

- Object-template instantiation.
- Spawn points.
- Teams.
- Kits.
- Weapons.
- Projectiles.
- Damage rules.
- Vehicles.
- Soldier movement.
- Capture points.
- Tickets/conquest rules.
- Local sandbox simulation.

## May edit

- `src/game/`
- `src/physics/` through handoff with physics owner if split later
- `tests/game/`
- `tests/parity/`
- `docs/parity/gameplay_matrix.md`

## Must not edit

- Archive parser.
- Script parser syntax.
- Renderer backend.
- Asset binary field docs.
- Multiplayer unless assigned by Networking Agent.

## Evidence requirement

Every gameplay behavior must cite at least one:

- original data-file evidence;
- original runtime observation;
- binary analysis note;
- parity test;
- official/community tool behavior.

## Must not

- Guess physics constants.
- Replace original behavior with modern-shooter behavior unless user explicitly chooses a remake divergence.
- Start multiplayer before local simulation exists.
