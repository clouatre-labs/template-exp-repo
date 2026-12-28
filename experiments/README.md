# Experiments

One directory per pre-registered experiment: `experiments/<slug>/`.

`experiments/example-fixture/` is a minimal scaffold and the CI schema-validation fixture; copy it when starting a real experiment, and add `label-map.json` before scoring. CI validates every `experiments/*/analysis.json`, so an experiment directory without `analysis.json` fails the build.

## Required Layout

```text
experiments/<slug>/
  protocol.md        # pre-registered design: task, groups, sample size, statistical test
  runner-prompt.md   # exact prompt given to the runner/agent
  scorer-prompt.md   # exact prompt given to the scorer
  label-map.json     # sealed group assignments, committed before scoring
  analysis.json      # run metadata and scores (schema in DATA_DICTIONARY.md)
  scores.json        # per-criterion rubric scores with justifications
  sessions/          # raw session logs or database exports
```

## Workflow

1. Commit `protocol.md`, `runner-prompt.md`, and `scorer-prompt.md` BEFORE running anything.
2. Run the experiment; store raw artifacts under `sessions/`.
3. Seal the group assignments in `label-map.json` and commit it BEFORE scoring.
4. Score blind against the rubric; write `scores.json`.
5. Summarize into `analysis.json` and validate: `uv run python validate_schema.py`. Validation iterates every `experiments/*/` directory; one missing `analysis.json` is a validation error (exit 1).
6. Write derived tables and figures to `results/` and `figures/` respectively; keep raw artifacts in `sessions/`.
7. Update the experiment index table in the repository README.
