# Fable 5.2 and Opus 5.6 planning for Sonnet 5.6 on 157 SWE-rebench tasks

Exploratory runs of December 23 and 24, 2026, described in [issue #49](https://github.com/josemanosalvas/orchestrator-bench/issues/49). They are outside the leaderboard and not part of the [published records](../../../records/README.md).

`results.jsonl` holds 1,565 records of `plan-execute-evals/sbp-result@1`: five arms with the suffix `-b1` (defined in `harness/swebench/arms.json` of this branch) on 157 tasks, two trials. It was scrubbed with `harness/scripts/scrub-results.mjs`; its sha256 is `fe7bfc168d08c8bb170c7f1b5cd859dde19d6055ad7e04e80fd2e9655f002124`.

```sh
node analysis/scripts/compare-settings.mjs --a arm=ext-pi-opus56-high-sonnet56-medium-b1 --b arm=base-pi-opus56-high-b1 docs/reports/2026-12-24-fable-opus-sonnet-157-tasks/results.jsonl
```
