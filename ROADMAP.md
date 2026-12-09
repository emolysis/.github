# Roadmap — emolysis/.github

## Honest assessment (2026-12-02)

Checked on 2026-12-02 against `main` at `3073f4b`.

- The repository is live: three pull requests are merged (#1, #2, #3), none is open, there
  are no open issues and no tags. `main` is not protected (the branch protection lookup
  returns "Branch not protected").
- `task gate` is green: lint (actionlint with shellcheck, YAML and JSON parse,
  whitespace, ruff), the structural checks in `scripts/check.py` (40 functions), and
  60 pytest cases from 36 test functions in `tests/test_check.py`.
- Content in place: 3 issue forms (bug, feature, agent task) plus `config.yml`, one pull
  request template, `SECURITY.md`, `CONTRIBUTING.md`, the profile with its banner, 5
  workflows in `.github/workflows/` (`ci.yml`, `claude-review.yml`, `claude.yml`,
  `emolysis-checks.yml`, `labels.yml`) and one starter workflow. `.github/labels.yml`
  lists 7 labels; all 7 exist in this repository (13 labels in total).
- Runs on `main`: 21 in the listing. CI succeeded 7 of 7. The Labels workflow succeeded
  2 of 2. The CodeQL runs (code scanning default setup, languages `actions` and `python`,
  weekly) succeeded 11 times and failed to start once: run 43095783330, 2026-11-11,
  `startup_failure`, with no jobs listed. The latest CodeQL run, 2026-11-26, succeeded.
  The cause of the failed start is not verified.
- The reusable `emolysis-checks.yml` workflow (inputs `path`, `platform`,
  `emolysis-version`; secret `token`) and its starter workflow stay a preview with the
  guard on (`EMOLYSIS_CHECKS_AVAILABLE: "false"`, enforced by `task gate`). The
  standalone `emo` command and a CLI package with `emo check` and `emo --version` are
  not yet available, unchanged since 2026-11-10. The workflow has never run against a
  real project.
- Status wording agrees again. `README.md`, `AGENTS.md` and the Status section of
  `profile/README.md` say Emolysis is in public beta for macOS. From 2026-11-10 to
  2026-12-02 the profile said "In private development. Nothing is released yet": commit
  `3073f4b` had put that text back after pull request #3 replaced it. `task test` now
  fails when the profile's Status section does not carry the status label `AGENTS.md`
  says. It came back the same way once more: commit `444595c` of 2026-12-05 put the
  older text back, the check turned CI on `main` red (run 18), and the words of pull
  request #3 were restored on 2026-12-09. The source of the older text lies outside this
  repository and is unchanged, so it can come back again.
- Private vulnerability reporting is enabled on this repository. The organization-wide
  setting is not verified. Whether the Claude workflows work on pull requests is not
  verified: they have no run on `main`.

## Current focus

1. Find where commit `3073f4b` took the older profile text from, so the same source
   cannot put it back.
2. Protect `main` with the CI job `gate` as the required status check, and add the
   `ci-docs.yml` twin so documentation-only changes can still satisfy it.
3. Find out why the CodeQL run of 2026-11-11 had a `startup_failure` and whether it
   recurs.

## Gaps

- The source of the older profile text of commit `3073f4b` is not known (see Current focus 1).
- `main` has no branch protection and no required `gate` check.
- No `ci-docs.yml` twin of the required check for documentation-only changes.
- CodeQL `startup_failure` on 2026-11-11: cause not verified.
- `emolysis-checks.yml` is gated off (`EMOLYSIS_CHECKS_AVAILABLE: "false"`, enforced by
  `task gate`). Turn it on in the release that publishes the emolysis CLI with working
  `emo check` and `emo --version`; neither is available yet.
- No end-to-end test of the reusable workflow: needs a published CLI and a small sample
  project that calls it from another repository.
- No release tags. The starter workflow calls `@main`; tag `v0` (and move it per
  release) once the workflow is usable.
- Private vulnerability reporting for the organization's other public repositories: not
  verified.
- Labels from `.github/labels.yml` are applied per repository by its Labels workflow;
  repositories created later need it too, or the same labels set as organization
  defaults. Other repositories: not verified.
- `emo token create` does not exist, so a repository owner has to create the machine
  token for the `token` secret by hand.

## Done

- 2026-12-09: the profile's Status section restored a second time, after commit `444595c`
  of 2026-12-05 had put the older text back and the status check had turned `main` red.
- 2026-12-02: the profile's Status section says "Public beta for macOS" again, the words
  of pull request #3; `check_profile_status` in `scripts/check.py` holds it to the status
  label `AGENTS.md` says.
- 2026-12-02: `ROADMAP.md` refreshed to what was checked that day.
- 2026-11-10: pull request #3: `README.md` and `AGENTS.md` say "public beta for macOS"
  in place of "in private development"; the profile change was undone by commit
  `3073f4b` the same day (see Gaps).
- 2026-10-23: pull request #2: a draft pull request runs its checks when marked ready for
  review; `scripts/check.py` refuses a workflow that skips drafts without that trigger.
- 2026-10-21: pull request #1: profile with banner and the positioning "An entire data
  team. One download."; the reusable workflow takes an optional `token` secret; Claude
  review runs once per pull request, CI cancels superseded runs; the `review` label;
  CodeQL default setup configured.
- 2026-10-12: scaffold: profile, issue forms (bug, feature, agent task), pull request
  template, `SECURITY.md`, `CONTRIBUTING.md`, preview reusable workflow and starter
  workflow, CI, Claude workflows, `task gate`.
- 2026-10-12: review fixes: CI reports as `gate`; the agent task form no longer applies
  `agent`; checks and tests for both, the preview guard and the accepted `platform`
  values; branches named `<area>/<topic>`.
