# AGENTS.md

## Project overview

<!-- One paragraph: research question, scope, and dataset overview. -->

## Stack & Commands

```bash
# test:   uv run python validate_schema.py --self-test && uv run python validate_schema.py
# lint:   actionlint && zizmor --min-severity medium .github/workflows && bunx markdownlint-cli2 '**/*.md'
```

## Standards

- GPG sign and DCO sign-off every commit: `git commit -S --signoff -m "type(scope): subject"`.
- Branch from `origin/main`, squash-merge via PR after `CI Result` and `DCO` pass.
- Commit `protocol.md`, `runner-prompt.md`, and `scorer-prompt.md` before running any experiment.
- Treat all repositories as public: no secrets, API keys, credentials, or PII.
- Pin all GitHub Actions and reusable workflows to full commit SHAs; validate with `actionlint` and `zizmor --min-severity medium`.
- Runner policy: private repos run every job on `oci-arm` only; public repos use `ubuntu-26.04-arm` only.
- Add new check jobs to `CI Result`'s `needs` in `.github/workflows/ci.yml`.
- Verify APIs and versions against installed packages or live docs before citing them.

## Testing

- One happy path and one edge case per behavior; AAA pattern (Arrange, Act, Assert).

## Labels and Milestones

- Prefer Conventional Commits labels (`feat`, `fix`, `docs`, `chore`, `refactor`, `ci`, `test`, `perf`) plus domain (`dependencies`, `security`) and meta labels (`good first issue`, `help wanted`, `duplicate`, `invalid`, `question`, `wontfix`).
- Theme-based milestones with due dates; close a milestone with its last issue and move carry-over to the current quarter.

## Do not

- Add dependencies without justification in the PR description.
- Implement features or modify files outside the assigned issue scope.

## Read before editing

- `METHODOLOGY.md`: pre-registration and blind-scoring contract.
- `DATA_DICTIONARY.md`: schema for `analysis.json` and `scores.json`.
- `CONTRIBUTING.md`: commits, branches, PR flow.
- `docs/REPO-STANDARDS.md`: repo-specific artifacts, decisions, post-clone checklist (shared baseline lives in `clouatre-labs/.github`).

## Issues and pull requests

Before writing an issue or PR body, run `gh repo view --json issueTemplates,pullRequestTemplates` and fill in every heading of the matching template. Templates are inherited from [clouatre-labs/.github](https://github.com/clouatre-labs/.github), so this repo has no copies.
