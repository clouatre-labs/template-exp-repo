# Repository Standards

Shared org policy (runner policy, branch protection, golden workflows, common
decisions) lives in the baseline:
[clouatre-labs/.github — docs/REPO-STANDARDS.md](https://github.com/clouatre-labs/.github/blob/main/docs/REPO-STANDARDS.md).
This file lists only this repo's experiment-specific artifacts, decisions, and
post-clone steps.

## Artifacts

| Artifact | Purpose | Source |
|---|---|---|
| `.github/workflows/ci.yml` | Required check `CI Result`; calls golden `lint-commits`, golden `security-lint` (`reuse: false`), and `validate_schema.py` | golden callers + repo |
| `.github/actionlint.yaml` | Declares `oci-arm` to `actionlint` | repo |
| `.github/CODEOWNERS` | `@clouatre-labs/maintainers` on all paths; `@clouatre-labs/security-reviewers` on `.github/workflows/` | org standard |
| `.github/instructions/pr-review.md` | PR review instructions for AI reviewers | repo |
| `.github/renovate.json` | Renovate config extending the org preset `local>clouatre-labs/.github//default` (no root `renovate.json`) | org preset |
| `.github/zizmor.yml` | Targeted zizmor suppressions in `ci.yml`: `ref-version-mismatch` and `stale-action-refs` | repo |
| `.commitlintrc.yml`, `.markdownlint.jsonc` | Commitlint and markdownlint rules read by golden workflows | repo |
| `.gitattributes` | LF line endings; `*.gz` and `*.png` as binary | repo |
| `docs/diagrams/pipeline.mmd`, `docs/diagrams/pipeline.svg` | Pipeline diagram: Mermaid source and the rendered SVG shown in `README.md` | repo |
| `validate_schema.py`, `METHODOLOGY.md`, `DATA_DICTIONARY.md` | Experiment schema validator, design contract, and data dictionary | repo |

## Decisions

- **Golden workflows over per-repo copies.** Golden workflows are called, never copied; drift is checked weekly by `golden-drift-audit.yml` in `clouatre-labs/.github`.
- **Non-SARIF `security-lint.yml` inside `ci.yml`.** Works on public and private repos without Code Security setup and keeps the ruleset to one check name (`CI Result`).

## Post-Clone Checklist

1. Replace all `{{...}}` placeholders in `README.md`, `CITATION.cff`, and `.zenodo.json` (author, ORCID, affiliation from `~/.config/zenodo/author.json`), and fill in `AGENTS.md`.
2. Delete the note at the top of `README.md`.
3. Confirm that `rg '\{\{' README.md CITATION.cff .zenodo.json` finds nothing.
4. Validate the citation metadata: `uvx cffconvert@2.0.0 --validate`.
5. Adapt `docs/diagrams/pipeline.mmd` to the study, update the alt text and caption in `README.md`, and re-render: `mmdc -q -t neutral -b transparent -i docs/diagrams/pipeline.mmd -o docs/diagrams/pipeline.svg`.
6. Verify locally: `actionlint && zizmor --min-severity medium .github/workflows && bunx markdownlint-cli2 '**/*.md' && uv run python validate_schema.py --self-test && uv run python validate_schema.py`.
