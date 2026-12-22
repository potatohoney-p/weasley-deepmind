# Evaluation results

This file records evaluation runs made on this fork. The LongMemEval-S report in
[docs/benchmark.en.md](../docs/benchmark.en.md) is an upstream measurement of
AnchorMind (then memento-mcp) and was not run on this fork.

## Offline correction/retraction recall evaluation

The harness was written in this fork (commit `4e139bf`, files
`scripts/evaluate-recall.js` and `scripts/recall-eval/`). Its design, report
fields and gates are described in
[docs/operations/offline-recall-evaluation.md](../docs/operations/offline-recall-evaluation.md).

It runs the production recall code (`FragmentSearch`, `FragmentStore` /
`FragmentReader`, `FragmentIndex` and the `cl100k_base` content tokenizer) over
a synthetic storage backend. A first child process applies ordered events
(put, amend, supersede, delete) to synthetic rows and to the production index
and cache methods, and saves a snapshot at each checkpoint. A second child
process then queries each snapshot through production `search()`, once with a
cold cache and once with the old cache payloads left in place (warm/stale).

### Run record

| Item | Value |
| --- | --- |
| Commit | `53dad81` on branch `portfolio-upgrade-2026-12`, clean working tree. Later commits change documentation, license notices and package metadata (`package.json`, `server.json`, `.github/FUNDING.yml`). The only other edits are one-line `Modified by` comments added in `551c5a9`: to runtime files (16 files under `lib/` and `assets/admin/index.html`, which the admin route serves) and to `setup.sh`, the Dockerfile, both compose files, both dotenv templates, 2 workflows and 15 files under `tests/unit/`. `scripts/` and the lockfile are unchanged. |
| Date | 2026-12-21 |
| Environment | Windows 11 with Git Bash (MINGW64), Node.js 26.1.0, npm 11.13.0, dependencies installed with `npm ci` from the committed `package-lock.json`. The harness documentation targets Node.js 24, which is what CI uses. |
| Command | `npm run --silent eval:recall > bench/results/eval-recall-current.json` |
| Negative control | `node scripts/evaluate-recall.js --variant legacy-cache > bench/results/eval-recall-legacy-cache.json` |
| Exit codes | 0 for the current code (all gates pass); 1 for the negative control, which is the expected result |
| Corpus | `scripts/recall-eval/fixtures/instrument-revisions.json` (`instrument-revisions-v1`). The reports' `corpusSha256` field is `24c0f80280ef1fe992a745b7b9276086c321764a36cd5d0bf6748a108049a0cb`: the harness hashes `JSON.stringify` of the parsed corpus (`scripts/recall-eval/evaluate.js`), not the file bytes. The SHA-256 of the fixture file itself is `f425c344c26a091637e238d620078eacb5e103d986da12f358f82ed8fdbf1717`. |
| n | 90 cases = 3 scenarios (English, Korean, Japanese) x 5 checkpoints x 3 content-token budgets (8, 32, 256) x 2 cache modes (cold, warm/stale). The corpus has 21 events. |
| Reports | [results/eval-recall-current.json](results/eval-recall-current.json) (SHA-256 `01c694b0e8961286e6087a1477c678f0b63f7cb63bc49db672e6577da8bec9ff`) and [results/eval-recall-legacy-cache.json](results/eval-recall-legacy-cache.json) (SHA-256 `7c9ab90524ad7f22502ef500beaa7c813d902514f0b39823e5be5eb304870449`), hashed as generated, with LF line endings |
| Repeatability | A second run of the current variant produced a byte-identical report. Both reports are also byte-identical to the ones produced at `762f5c7` during the portfolio audit earlier the same day. |
| Reproduction on a second platform | Same day, at `58d7a3a` on this branch (runtime code, scripts and lockfile unchanged since `53dad81`): macOS 27 (arm64, Apple M6), Node.js 26.15.1, npm 11.21.3, `npm ci`. The current variant exited 0 and the negative control exited 1, and both reports were byte-identical to the committed ones (same SHA-256 values as above). |
| Related test | `tests/unit/offline-recall-eval.test.js`: 8 tests, 8 pass (part of `npm test`) |

### Results

Gate counts over all 90 cases:

| Gate | Current code | `legacy-cache` control |
| --- | ---: | ---: |
| Stale returns (superseded, deleted or pre-amendment content returned) | 0 | 40 |
| Content-token budget overflows | 0 | 0 |
| Token-accounting mismatches (production count vs independent `cl100k_base` count) | 0 | 0 |
| Expected answers missed at the largest budget | 0 | 3 |
| Candidate-set mismatches between cold and warm/stale cache | 0 | 0 |
| Returned-result differences between cold and warm/stale cache | 0 | 28 |
| `passed` | true | false |

Recall and precision per budget, summed over both cache modes (30 cases per
budget; the 6 retracted-checkpoint cases per budget have no expected answer):

| Budget (content tokens) | Current recall | Current precision | Control recall | Control precision |
| ---: | --- | --- | --- | --- |
| 8 | 4 / 24 (16.67%) | 4 / 6 (66.67%) | 3 / 24 (12.50%) | 3 / 8 (37.50%) |
| 32 | 18 / 24 (75.00%) | 18 / 32 (56.25%) | 14 / 24 (58.33%) | 14 / 41 (34.15%) |
| 256 | 24 / 24 (100.00%) | 24 / 54 (44.44%) | 21 / 24 (87.50%) | 21 / 72 (29.17%) |

The `legacy-cache` control replaces only the hot-cache reader with the earlier
behavior that trusted cached payloads. That earlier behavior is the upstream
code that commit `fb25176` ("validate cached recall against durable rows")
changed. The control shows that the gates detect the stale-cache defect; the
current code passes them.

### What this measures

- Whether recall returns content that is no longer valid after a correction,
  amendment, supersession or deletion, including when the cache still holds the
  old payload and after the ingest process has exited.
- Whether results stay within a content-token budget, whether the production
  token count matches an independent `cl100k_base` count, and how much recall
  is lost at small budgets (reported, not hidden by a threshold).
- Whether a cold cache and a stale cache give the same results.

### What this does not measure

- No real models: no embedding provider, LLM, reranker or NLI model is used.
  The L3 semantic layer and reranking are excluded.
- No real storage: the synthetic backend answers only the exact by-ID `SELECT`
  that the reader issues. PostgreSQL, pgvector, Redis, real SQL semantics, row
  level security, concurrency and crash recovery are not exercised.
- No retrieval quality: queries are structured (`type: fact` plus a scenario
  `caseId`), not natural-language questions. The results are not comparable to
  LongMemEval or any other retrieval benchmark.
- Small and paired: 3 scenarios, 21 events, 15 checkpoints. The 90 cases are
  paired replays of the same checkpoints, not independent samples, so no
  confidence intervals are given. The fixture is public and was written in the
  same fork as the code; "held out" only means the answer labels are withheld
  from the replay workers.
- No latency or throughput numbers; the reports contain no timings.

### Reproduce

```bash
npm ci
npm run --silent eval:recall > current.json          # exit 0
node scripts/evaluate-recall.js --variant legacy-cache > legacy.json   # exit 1 (expected)
```

No database, model download, provider key or network access is needed after
`npm ci`.
