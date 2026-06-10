# GitLab Setup Guide

## Purpose

Provide safe, evidence-backed setup for GitLab remotes, GitLab CLI, CI templates, issue labels, and project metadata.

## Detection commands

Read-only commands:

```sh
git status --short
git remote -v
git branch --show-current
git config --get remote.origin.url
glab --version
glab auth status
```

Do not print tokens, credential helpers, or secret environment variables.

## GitLab CLI

Use `glab` only after confirming it is installed and the user wants GitLab integration.

Recommended auth pattern:

```sh
glab auth status
glab auth login
```

Prefer interactive/keyring flows. Do not store token values in repo files.

## Repository creation flow

Only with explicit approval:

```sh
glab repo create <namespace/project> --private
# or use interactive mode if the exact target is not confirmed
```

Then confirm before:

```sh
git remote add origin <url>
git push -u origin main
```

## Minimal CI template policy

Initial `.gitlab-ci.yml` should only run safe local build/test commands and must not upload proprietary assets.

Suggested initial stages:

- validate
- build
- test

Do not add deploy/release jobs until the user asks.

## Issue labels / board plan

Suggested labels:

- `area:rfa-vfs`
- `area:con-tweak`
- `area:assets`
- `area:renderer`
- `area:gameplay`
- `area:re`
- `area:tools`
- `status:blocked`
- `evidence:needed`
- `priority:high`

Create labels only with explicit user approval.
