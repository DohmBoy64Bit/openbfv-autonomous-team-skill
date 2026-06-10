# GitLab / Repository Hosting Setup Policy

## Purpose

Guide safe automatic GitLab/GitHub remote detection, GitLab CLI setup, CI template creation, issue-board planning, and repository metadata configuration.

## Main rule

Detect first, ask before destructive or remote-changing actions.

## Detection levels

- `G0`: No repo or unknown host
- `G1`: Git repo detected
- `G2`: Remote detected
- `G3`: Host classified as GitLab/GitHub/other
- `G4`: CLI installed and auth status checked
- `G5`: Repo/CI setup applied and smoke-tested

## Safe automatic actions

- `git status --short`
- `git remote -v`
- `git branch --show-current`
- `git config --get remote.origin.url`
- `glab --version`
- `glab auth status` without printing secrets
- generating `.gitlab-ci.yml` draft
- generating label/milestone plan

## Requires explicit approval

- `glab auth login`
- `glab repo create`
- `git remote add` / `git remote set-url`
- pushing branches/tags
- creating issues/labels/milestones
- editing protected branches
- setting CI variables
- changing default branch

## Auth/token handling

- Never print tokens.
- Never store tokens in memory/docs.
- Prefer keyring/interactive CLI authentication.
- Use least-privilege tokens.
- Document scopes needed without capturing the secret value.

## CI rules

Initial CI should be minimal and non-destructive:

- configure/build/test only
- no deployment by default
- no proprietary asset upload
- no cache of original game files
- no secret-dependent jobs until explicitly requested
