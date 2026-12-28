# Protocol: example-fixture

Pre-registered before any run. After data collection begins, keep this text
unchanged and record each change, with its reason, in a dated addendum below it.

- Task: single-turn instruction-following prompt answered by the model under test.
- Groups: `control` receives standard instructions; `treatment` receives modified instructions.
- Sample size: 5 runs per group (`n_per_group`).
- Statistical test: Fisher exact test on pass/fail counts (`statistical_test: fisher-exact`).
- Rubric (`rubric-v1`): a run passes if it meets both criteria, `instruction_followed` and `format_correct`.
- Scoring: blind, with `scorer-prompt.md`; results in `scores.json`.
- Threats to validity: small sample size (see `pre_acknowledged_limitations` in `analysis.json`).
