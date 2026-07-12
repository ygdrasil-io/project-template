# PR Contributing Guardrails Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Enforce the machine-verifiable rules in `CONTRIBUTING.md` on pull requests targeting `master`.

**Architecture:** A TOML policy is read by a standard-library Python validator. A dedicated GitHub Actions workflow supplies the PR metadata, changed paths, commit subjects, and base/head history to that validator; repository settings then make the workflow and existing CI required checks.

**Tech Stack:** Python 3.12 `tomllib` and `unittest`, GitHub Actions, TOML, Markdown, Gradle.

## Global Constraints

- Allowed PR title types: `feat`, `fix`, `build`, `chore`, `ci`, `docs`, `perf`, `refactor`, `test`, `style`.
- Allowed PR title scopes: `shared`, `buildSrc`, `docs`, `release`.
- Allowed source branch prefixes: `feat/`, `fix/`, `chore/`.
- Both `CHANGELOG.md` and `CHANGELOG.fr.md` are required when a PR declares a changelog update.
- `CONTRIBUTING.fr.md` is removed; `CONTRIBUTING.md` is the sole contribution guide.
- No third-party Python dependency may be added.

---

### Task 1: Add the policy validator with tests

**Files:**
- Create: `.github/contributing-policy.toml`
- Create: `.github/scripts/validate_pr_policy.py`
- Create: `.github/scripts/test_validate_pr_policy.py`

**Interfaces:**
- CLI: `python3 .github/scripts/validate_pr_policy.py --policy PATH --title TITLE --body-file PATH --branch BRANCH --changed-files-file PATH --commit-subjects-file PATH --base-ancestor BOOL --merge-commits COUNT`
- Exit code `0` means valid; exit code `1` prints one or more actionable errors and means invalid.

- [ ] **Step 1: Write failing tests for title, branch, body, changelog, documentation, commits, and history validation.**

  Use `unittest` and call `validate_policy(...)` with temporary files. Include at least one valid PR, an invalid title, an invalid branch, two selected change types, a missing changelog file, an unjustified no-changelog decision, changed `docs/` without the documentation decision, a non-conventional commit subject, a non-ancestor base, and merge commits.

- [ ] **Step 2: Run the tests and verify they fail because the validator module is absent.**

  Run: `python3 -m unittest discover -s .github/scripts -p 'test_*.py' -v`

  Expected: collection/import failure for `.github.scripts.validate_pr_policy` or an equivalent missing-module failure.

- [ ] **Step 3: Add the TOML policy with the exact allowed values.**

  The file must define `allowed_types`, `allowed_scopes`, `branch_prefixes`, `changelog_files`, and `required_sections` using the values in Global Constraints.

- [ ] **Step 4: Implement the minimal validator.**

  Load TOML with `tomllib`, read the body and list files, validate the title with an anchored regular expression, require one branch prefix, require all section headings, count checked type and changelog lines, enforce changelog/documentation declarations, validate every commit subject, and reject false base ancestry or a non-zero merge-commit count.

- [ ] **Step 5: Run the tests and verify they pass.**

  Run: `python3 -m unittest discover -s .github/scripts -p 'test_*.py' -v`

  Expected: all validator tests pass with zero failures and zero errors.

- [ ] **Step 6: Commit the validator unit.**

  Run: `git add .github/contributing-policy.toml .github/scripts && git commit -m 'ci: add pull request policy validator'`

### Task 2: Wire the validator into GitHub Actions

**Files:**
- Create: `.github/workflows/pr-policy.yml`

**Interfaces:**
- Workflow check name: `PR policy`.
- The workflow runs only for `pull_request` events targeting `master` and checks out the PR head with full history.

- [ ] **Step 1: Add a workflow that derives changed paths and commit subjects from the event base/head SHAs.**

  Use `actions/checkout@v4` with `fetch-depth: 0`, `actions/setup-python@v5` with Python `3.x`, `git diff --name-only`, `git log --format=%s`, `git merge-base --is-ancestor`, and `git rev-list --merges --count`. Write the PR body to a temporary file using the event payload and invoke the validator with the exact CLI interface from Task 1.

- [ ] **Step 2: Run syntax checks locally.**

  Run: `python3 -m py_compile .github/scripts/validate_pr_policy.py && ruby -e 'require "yaml"; YAML.load_file(".github/workflows/pr-policy.yml")'`

  Expected: both commands exit `0`.

- [ ] **Step 3: Commit the workflow.**

  Run: `git add .github/workflows/pr-policy.yml && git commit -m 'ci: enforce pull request contribution policy'`

### Task 3: Align contribution documentation and the PR template

**Files:**
- Modify: `CONTRIBUTING.md`
- Modify: `.github/PULL_REQUEST_TEMPLATE.md`
- Modify: `README.md`
- Delete: `CONTRIBUTING.fr.md`
- Create: `.github/REPOSITORY_RULESET.md`

**Interfaces:**
- The PR template contains the exact headings and checkbox declarations consumed by the validator.
- The repository ruleset document lists the settings required to make `PR policy` and `build-and-test` blocking checks.

- [ ] **Step 1: Update the PR template with all allowed types and explicit documentation/changelog decisions.**

  Include one checkbox for each allowed type, one checked-or-unchecked changelog decision for both changelog files, and one checked-or-unchecked documentation decision. Keep the issue reference and existing screenshots/notes sections.

- [ ] **Step 2: Update `CONTRIBUTING.md` to describe the automated policy and bilingual changelog requirement.**

  Document the enforced title, branch, history, PR body, test, changelog, and repository ruleset requirements. State that `CONTRIBUTING.md` is the sole contribution guide.

- [ ] **Step 3: Remove the French guide link from `README.md`, delete `CONTRIBUTING.fr.md`, and add `.github/REPOSITORY_RULESET.md`.**

  The ruleset document must specify no direct pushes, required checks, one approval, conversation resolution, up-to-date branches, linear history, squash-only merge, branch deletion, and maintainer-only exceptions.

- [ ] **Step 4: Verify documentation references and whitespace.**

  Run: `rg -n 'CONTRIBUTING\.fr|CHANGELOG\.md|CHANGELOG\.fr\.md|PR policy|build-and-test' CONTRIBUTING.md README.md .github && git diff --check`

  Expected: no `CONTRIBUTING.fr.md` reference, both changelog files and both required checks are documented, and `git diff --check` exits `0`.

- [ ] **Step 5: Commit the documentation unit.**

  Run: `git add CONTRIBUTING.md README.md CONTRIBUTING.fr.md .github/PULL_REQUEST_TEMPLATE.md .github/REPOSITORY_RULESET.md && git commit -m 'docs: document pull request contribution guardrails'`

### Task 4: Verify the complete branch and publish a draft PR

**Files:**
- No additional source files.

- [ ] **Step 1: Run the focused validator tests and project JVM tests.**

  Run: `python3 -m unittest discover -s .github/scripts -p 'test_*.py' -v` and `./gradlew :shared:jvmTest --no-daemon --stacktrace`.

  Expected: both commands exit `0`.

- [ ] **Step 2: Review the complete diff against the starting commit.**

  Run: `git diff --check && git diff --stat master...HEAD && git diff master...HEAD`.

  Expected: only the policy, validator, workflow, template, contribution documentation, README, design, and plan files are changed; no unrelated edits are present.

- [ ] **Step 3: Push the branch and create a draft PR with `gh`.**

  Run: `git push -u origin codex/enforce-contributing` then `gh pr create --draft --base master --head codex/enforce-contributing --title 'ci: enforce CONTRIBUTING.md rules on pull requests' --body-file <temporary PR body file>`.

  Expected: GitHub returns a PR URL targeting `master`.
