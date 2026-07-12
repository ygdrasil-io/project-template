# PR Contributing Guardrails Design

## Goal

Make the machine-verifiable rules in `CONTRIBUTING.md` blocking requirements for pull requests targeting `master`, while keeping a maintainer-controlled exception path for rules that require human judgment.

## Scope

- Add a versioned TOML policy containing the allowed Conventional Commit types, scopes, branch prefixes, required changelog files, and required PR sections.
- Add a Python validator using only the standard library. It receives PR metadata, changed paths, and commit subjects as files/arguments so it can be tested without GitHub.
- Add a pull-request workflow that runs the validator and the existing test workflow as required checks.
- Update the PR template and `CONTRIBUTING.md` to describe the enforced contract.
- Remove the obsolete `CONTRIBUTING.fr.md` link from `README.md` and delete the file.
- Document the repository ruleset settings that maintainers must enable on `master`.

## Policy

The validator blocks a PR when:

- the title is not `<type>(<scope>): <description>` with an allowed type and scope;
- the source branch is not `feat/*`, `fix/*`, or `chore/*`;
- the PR body is missing required sections, has more than one selected change type, or does not select exactly one changelog decision;
- the changelog decision claims an update without both `CHANGELOG.md` and `CHANGELOG.fr.md`, or claims no update without a non-empty justification;
- the PR changes `docs/` without selecting the documentation update decision;
- a commit subject in the PR is not Conventional Commits compliant;
- the base commit is not an ancestor of the head commit, or the PR contains merge commits.

The validator does not attempt to infer whether documentation or changelog content is semantically sufficient. It requires an explicit contributor declaration and leaves semantic review to maintainers.

## GitHub enforcement

The repository ruleset for `master` must require the `PR policy` and `KMP Starter Pack CI / build-and-test` checks, one approval, conversation resolution, an up-to-date branch, linear history, no direct pushes, and squash-only merging. Maintainers may use an explicit exception label and justification for a policy rule that cannot be automated.

## Compatibility

- The workflow uses Python 3.12+ and no third-party Python dependency.
- Existing Gradle CI commands remain unchanged.
- `CONTRIBUTING.md` becomes the sole contribution guide; `CHANGELOG.fr.md` remains part of the bilingual changelog contract.
