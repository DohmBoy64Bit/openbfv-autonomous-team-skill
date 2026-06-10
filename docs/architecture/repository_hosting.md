# Repository Hosting Architecture

OpenBFVietnam can use GitHub, GitLab, or another Git host. Hosting configuration is separate from engine architecture and must not change source layout without a Project Lead decision.

## GitLab support goals

- detect existing remotes
- support `glab` setup when selected
- generate safe CI templates
- propose issue labels/milestones
- avoid secret leakage
- preserve existing GitHub setup unless migration is requested

## CI rule

CI must never upload or cache proprietary Battlefield Vietnam assets, archives, executables, or extracted data.

## Initial CI scope

- formatting/linting when tools exist
- configure/build/test when build system exists
- no deployment/release by default
