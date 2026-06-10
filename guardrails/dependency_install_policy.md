# Dependency Discovery / Install / Clone / Build Policy

## Purpose

Allow agents to discover missing dependencies and prepare/install/build tools safely, reproducibly, and without damaging the user's machine or contaminating the clean-room project.

## Default behavior

- Auto-discover: allowed.
- Auto-document: allowed.
- Auto-install: allowed only when preapproved by project policy or explicitly approved by the user.
- Auto-clone/build: allowed only into approved external/reference directories and only after license/source checks.

## Detection order

1. Read repo docs and existing tool registry.
2. Check `.ai/tools/dependency_status.md`.
3. Check PATH with version commands.
4. Check known install locations.
5. Check package manager state.
6. Check frontend-specific tool config.
7. Record results in `.ai/tools/dependency_status.md`.

## Safe read-only checks

Examples:

```sh
git --version
cmake --version
python --version
node --version
npm --version
glab --version
ghidraRun --help
```

Do not treat command presence as tool adoption. A discovered tool is still only `T2` at most until smoke-tested.

## Package manager policy

Preferred on Windows, when applicable and approved:

- `winget`
- `scoop`
- `choco`
- official installers only when package managers are unsuitable

Preferred cross-platform, when applicable and approved:

- project-local Python virtual environments
- project-local Node tool installs when possible
- `vcpkg` or CMake dependency workflows for C++ dependencies

Global installs require explicit approval unless already preapproved in the repository policy.

## Required approval before

- running `npm install -g`
- running `pip install` outside a virtual environment
- running `winget install`, `choco install`, `scoop install`
- modifying PATH
- editing global MCP config
- cloning executable tooling
- building third-party code
- running downloaded binaries
- passing proprietary game paths to tools

## Clone/build-from-source rules

Before cloning/building a tool:

1. Confirm exact repo URL.
2. Confirm license.
3. Record commit hash.
4. Check whether the tool is relevant to the current milestone.
5. Clone into `external_tools/`, `reference_repos/`, or `.ai/reference/`, not into `src/`.
6. Inspect build instructions.
7. Prefer documented build commands.
8. Run a smoke test.
9. Update tool registry and dependency status.

## Required report

Every install/clone/build task must produce a dependency install report with:

- tool name
- purpose
- evidence/applicability level
- install/build commands
- version/commit
- install path
- smoke test result
- rollback/cleanup notes
- remaining risks
