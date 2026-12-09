# Devlog — .github

Newest entry first. Format: `standards/devlog.md` in emolysis/rules (private).

## 2026-12-09 · profile: the status restored a second time (green)

- Landed: the Status section of `profile/README.md` carries the words of pull request #3 again. Commit `444595c` of 2026-12-05 had put the older text back ("In private development. Nothing is released yet"), as commit `3073f4b` did on 2026-11-10. `check_profile_status` caught it: CI run 18 on `main` failed at `gate` the same minute. `ROADMAP.md` follows.
- Numbers: one section of four lines; `main` was red from 2026-12-05 20:46 UTC to this change; `task gate` green with 60 tests.
- Still open: the source of the older text lies outside this repository and is unchanged, so it can come back with its next run.

## 2026-12-02 · profile: the status says public beta again, and a check holds it (green)

- Landed: the Status section of `profile/README.md` carries the words of pull request #3 again ("Public beta for macOS, free with your own model key…"). Since commit `3073f4b` of 2026-11-10 it had said "In private development. Nothing is released yet". `check_profile_status` in `scripts/check.py` fails `task test` when the profile has no Status section or the section lacks the status label that `AGENTS.md` says; `tests/test_check.py` covers it. `ROADMAP.md` follows.
- Numbers: one section of four lines; one check; `task gate` green with 60 tests (36 test functions).
- Still open: where commit `3073f4b` took the older text from; the profile, `README.md` and `AGENTS.md` name macOS only.

## 2026-12-02 · docs: ROADMAP says what is true on 2026-12-02 (green)

- Landed: `ROADMAP.md` assessment, focus, gaps and done list rewritten from what was read and run on 2026-12-02. Findings: the profile Status section on `main` still says "In private development. Nothing is released yet" while `README.md` and `AGENTS.md` say public beta (commit `3073f4b` restored the old text); `main` is not protected; one CodeQL run (2026-11-11) had a `startup_failure`, the latest (2026-11-26) succeeded, cause not verified.
- Numbers: 3 merged pull requests, 0 open; 3 issue forms, 5 workflows, 1 starter; 37 functions in `scripts/check.py`; 53 tests; 21 runs on `main`, 1 failed to start.
- Still open: the profile Status text; branch protection with `gate` and the `ci-docs.yml` twin; the CodeQL startup failure; the preview guard comes off with the release that publishes `emo check` and `emo --version`.

## 2026-11-10 · profile: the status line says public beta (green)

- Landed: `profile/README.md`, `README.md` and `AGENTS.md` say "public beta for macOS, free with your own model key" in place of "in private development, nothing is released yet", as the founder's decision of 2026-11-08 (D31) sets the status label. The profile keeps "not yet available" for the CLI as a package, `emo` on the PATH and paid plans, and names the website without linking it (links stay on github.com/emolysis). The reusable `emo check` workflow and its starter keep their preview guard: the standalone CLI is still not published.
- Numbers: three files, no check changed.
- Still open: the preview guard comes off with the release that publishes `emo check` and `emo --version`.

## 2026-10-23 · ci: a draft pull request runs its checks when it is marked ready (green)

- Landed: `ci.yml` lists `ready_for_review` in its `pull_request` types, so a draft runs the gate when it is marked ready instead of on its next push; `scripts/check.py` refuses a workflow whose jobs skip drafts without it (`draft_trigger_problems`), with three tests.
- Numbers: one workflow line, one check, 53 tests.
- Still open: none.

## 2026-10-20 · ci: minute saving in the workflows (green)

- Landed: `claude-review.yml` reviews once per pull request (`opened`, `ready_for_review`, the `review` label), never on every push, with a cancel group per pull request; `ci.yml` cancels the run a newer push supersedes on every ref and skips draft pull requests; the `review` label; the starter workflow ignores Markdown and `docs/` on push and pull request and cancels on every branch (spec updated); `scripts/check.py` refuses a review workflow that runs on push events (`review_trigger_problems`), with four tests. Founder decision of 2026-10-20 after the organization ran out of Action minutes.
- Numbers: four workflow files, one label, one check, 50 tests.
- Still open: a twin `ci-docs.yml` for the required check once branch protection exists.

## 2026-10-19 · workflows: the reusable checks take an Emolysis machine token (green)

- Landed: `emolysis-checks.yml` gains the optional secret `token`, passed to `emo check` as `EMOLYSIS_TOKEN` and never printed; the starter workflow passes the caller's `EMOLYSIS_TOKEN` repository secret; spec, README and the checker (`secret_problems`, unknown secrets in a starter call) with four tests. Preview guard unchanged. Architecture: go (2026-10-19).
- Numbers: one secret, 35 tests.
- Still open: leaving preview when the CLI ships `emo check`; `emo token create` so a repository owner never needs a curl command.
## 2026-10-18 · profile: present tense (green)

- Landed: the present-tense lines follow the founder's Notion page word for word
  ("Emolysis puts a team of agents at your direction from your laptop"; "Direct a team of
  agents from your laptop").
- Landed: `profile/README.md` describes Emolysis in the present tense as a product
  (founder decision of 2026-10-18); "What it does" instead of "What we're building";
  the Status section stays the only place that says it is not released. The same rule
  in `AGENTS.md`.
- Numbers: docs only; 41 tests.
- Still open: none.

## 2026-10-18 · docs: architecture review in AGENTS.md (green)

- Landed: one ground rule in `AGENTS.md`: a contract change is checked with the architect
  session before code; milestones and deviations are reported to it (emolysis/rules
  `standards/architecture-review.md`).
- Numbers: docs only.
- Still open: none.

## 2026-10-18 · profile: the new positioning and banner (green)

- Landed: `profile/README.md` opens with the banner `profile/banner.png` and the approved
  positioning: "An entire data team. One download.", the agentic lakehouse for data
  engineering and analytics, a team of agents you direct from your laptop. Unreleased
  features in the future tense; status unchanged ("Nothing is released yet").
- Landed: `check_profile_images` in `scripts/check.py`: every profile image has alt text,
  loads from this repository's main branch and is at most 1 MB. Nine new cases in
  `tests/test_check.py`. `AGENTS.md` opens with "What we are building".
- Numbers: 41 tests pass; banner 2000x500 PNG, 212 KB.
- Decisions: the founder supplied the banner; it shows the organization's contact address
  and website as part of the image. The text rule (no email addresses) still holds and
  passes.
- Still open: the banner renders on the organization page once this reaches `main`.

## 2026-10-12 · workflows: review fixes, CI reports as `gate`, agent form label (green)

- Landed: `.github/workflows/ci.yml` job `gate` now reports as `gate` (was `task gate`), the required status check.
- Landed: `.github/ISSUE_TEMPLATE/agent-task.yml` no longer applies `agent`; a maintainer adds it after review, so an outside issue author cannot start `claude.yml` through the form.
- Landed: `scripts/check.py` checks that no issue form applies a label that starts a workflow (read from `claude.yml`), that CI reports as `gate`, that the reusable workflow's preview guard is its first step and stays off while `CLI_PUBLISHED` is false, and that `platform` accepts exactly `databricks`, `snowflake`, `fabric` or empty, as the spec and README list. `tests/test_check.py` (pytest 9.1.1, run by `task test`) covers each check with failing inputs.
- Landed: branches are `<area>/<topic>` in `AGENTS.md`, `CONTRIBUTING.md` and `docs/contributing.md`; `docs/specs/emolysis-checks.md` says `emo check` and `emo --version` are planned and not in the CLI yet (interface unchanged); this devlog in the standard format.
- Numbers: 6 workflow files pass actionlint 1.7.12 with shellcheck 0.11.0; `scripts/check.py test` runs 7 check groups (+1); 31 pytest tests pass (new).
- Decisions: shared `claude.yml` trigger unchanged; outside `@claude` comments end in a failed run by design. Reasoning in `docs/development.md`, "Claude in this repository".
- Still open: enable the reusable workflow when the CLI ships `emo check` and `emo --version`; end-to-end test from a sample project; release tags; private vulnerability reporting org-wide.
- Next: get this repository live (`ROADMAP.md` Current focus).

## 2026-10-12 · scaffold: org profile, default community files, preview reusable workflow (green)

- Landed: `profile/README.md`; default issue forms `bug`, `feature`, `agent-task` (applied label `agent`) and chooser `config.yml`; `.github/PULL_REQUEST_TEMPLATE.md`; `SECURITY.md` (private vulnerability reporting only); `CONTRIBUTING.md`.
- Landed: reusable workflow `.github/workflows/emolysis-checks.yml` (inputs `path`, `platform`, `emolysis-version`) and starter workflow `workflow-templates/emolysis-checks.yml`, both preview and gated off; spec `docs/specs/emolysis-checks.md`.
- Landed: CI, Claude, Claude review and Labels workflows; `Taskfile.yml` (`setup`, `fmt`, `lint`, `test`, `gate`); `scripts/check.py`.
- Numbers: 6 workflow files pass actionlint 1.7.12 with shellcheck 0.11.0; `scripts/check.py test` runs 6 check groups.
- Still open: enable the reusable workflow when the CLI ships; end-to-end test from a sample project; release tags; enable private vulnerability reporting org-wide.
