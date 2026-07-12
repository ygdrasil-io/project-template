# Required `master` Branch Ruleset

This document records the repository settings required for the protected `master` branch.

## Branch protection intent

- Do not allow direct pushes to `master`.
- Require pull requests before merging.
- Allow bypasses only for maintainers explicitly configured in the ruleset.

## Required pull request protections

- Require at least 1 approval.
- Require all review conversations to be resolved before merge.
- Require branches to be up to date before merging.

## Required status checks

Configure these checks as required and blocking:

- `PR policy`
- `build-and-test`

## History and merge settings

- Require linear history.
- Allow squash merges only.
- Do not allow merge commits.
- Delete head branches automatically after merge.

## Maintainer-only exceptions

If the repository needs an emergency or administrative bypass, configure it only through the ruleset's maintainer-only bypass list. Do not relax the default protections for general contributors.
