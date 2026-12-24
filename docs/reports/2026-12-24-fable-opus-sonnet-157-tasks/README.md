# Fable 5.2 and Opus 5.6 planning for Sonnet 5.6 and Haiku 5.5 on 157 SWE-rebench tasks

Exploratory runs of December 23 and 24, 2026, described in [issue #49](https://github.com/josemanosalvas/orchestrator-bench/issues/49). They are outside the leaderboard and not part of the [published records](../../../records/README.md).

`results.jsonl` holds 2,821 records of `plan-execute-evals/sbp-result@1` on 157 tasks, all defined in `harness/swebench/arms.json` of this branch:

- five arms with the suffix `-b1`, three trials (2,350 records): two planners with Sonnet 5.6 as the executor, and the three models alone;
- three arms with the suffix `-b2`, one trial (471 records, one of them void): the same two planners with Haiku 5.5 as the executor, and Haiku 5.5 alone.

The first 1,565 records are the two trials of the first post and are unchanged. The file was scrubbed with `harness/scripts/scrub-results.mjs`; its sha256 is `af62bdecd04dc3e12cfd290ad87cc74b985a24bc59e480f00840055f4fe3a1c9`.

```sh
node analysis/scripts/compare-settings.mjs --a arm=ext-pi-opus56-high-sonnet56-medium-b1 --b arm=base-pi-opus56-high-b1 docs/reports/2026-12-24-fable-opus-sonnet-157-tasks/results.jsonl
node analysis/scripts/compare-settings.mjs --a arm=ext-pi-opus56-high-haiku55-medium-b2 --b arm=ext-pi-opus56-high-sonnet56-medium-b1 docs/reports/2026-12-24-fable-opus-sonnet-157-tasks/results.jsonl
```
