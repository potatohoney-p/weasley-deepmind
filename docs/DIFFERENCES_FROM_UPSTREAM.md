# Differences from upstream

Weasley DeepMind is a modified fork of AnchorMind (formerly memento-mcp). This
document records where the code came from, how much of it is still upstream
code, and what was changed in this fork.

## Upstream

| Item | Value |
| --- | --- |
| Project | AnchorMind (formerly memento-mcp), <https://github.com/JinHo-von-Choi/anchormind> |
| Copyright holder | Jinho Choi. Upstream `LICENSE` line 189 at the import commit reads `Copyright 2026 Jinho Choi`. Upstream commit authors up to that commit include further contributors. |
| License at the import point | Apache License 2.0 (upstream `LICENSE` and `package.json` `"license": "Apache-2.0"` at `6e6afca`). The upstream had no `NOTICE` file at that commit. |
| Import commit | upstream `6e6afca1e5e40d33df3df0358553a8f26d53c3fc` (2026-07-27 22:28 +0900), the upstream main tip at import time and two commits after tag `v5.3.1` (`f50c74b`); the commit between them is `29a31b7` |
| Imported in this repository as | root commit `30d0530` (2026-08-01). The upstream git history (851 commits up to `6e6afca`) was not carried over. |
| Later upstream license | The upstream relicensed to AGPL-3.0 plus a commercial license in upstream commit `48367f4` (2026-11-10). Nothing from upstream after `6e6afca` has been imported. Upstream code dated after 2026-11-10 must not be ported into this Apache-2.0 repository. |

Attribution in this repository: [LICENSE](../LICENSE) keeps the upstream text
verbatim plus a separate line for the modifications, [NOTICE](../NOTICE) names
the upstream project and summarizes the changes, and source files keep the
upstream author line (`작성자: 최진호`, or `author: 최진호` in YAML front matter).
Files that differ from upstream carry `Modified by potatohoney-p (2026)` (or
`modified_by: potatohoney-p (2026)` in front matter) right after that line.
Changed upstream files that have no such author line carry a
`Modified by potatohoney-p (2026) from AnchorMind (Apache-2.0); see NOTICE.`
comment near the top instead, except Markdown documents, JSON files and
`LICENSE`; both groups are listed under "What remains upstream code" below.

## How the import base and the overlap were measured

These measurements come from the portfolio audit of 2026-12-21, which cloned the
upstream repository and compared it with this repository at `762f5c7` (the main
branch before the attribution fixes). The git blame row can be reproduced with
this repository alone. Its figures are from a re-run on macOS; an earlier
version of this document, from a run on Windows, reported a total 2 lines
higher with the same percentages.

- **Import base.** An exact blob-SHA scan compared root `30d0530` with every
  upstream commit on every branch. `6e6afca` and `29a31b7` tie at 597
  same-path identical blobs; `29a31b7..6e6afca` only adds
  `scripts/backfill-reflect-workspace.js`, which the root contains, so the base
  is `6e6afca`.
- **Root import vs `6e6afca`.** 643 files: 597 identical blobs, 1 pure rename
  (the logo), 45 files with content changes, and 2 upstream files deleted
  (`LICENSE`, `docs/Requirements.md`). A token-level diff of the 45 changed
  files found only brand-name swaps, BOM insertions, removed README sections
  (license section, author footer, logo block) and 7 removed `author: 최진호`
  front-matter lines.
- **Brand normalization.** For the line comparisons, product names
  (weasley-deepmind, Weasley Open Source, memento(-mcp), anchormind and the
  author name) were replaced by one token on both sides, BOMs were stripped,
  CRLF was converted to LF and trailing whitespace was trimmed.

| Method (at `762f5c7`) | Result |
| --- | --- |
| difflib line matching against the same-path upstream file, brand-normalized | 116,809 of 125,551 text lines (93.04%) match upstream; 8,742 (6.96%) are new or changed |
| multiset of non-blank, whitespace-collapsed, brand-normalized lines (independent verification) | 92.84% of 107,432 non-blank lines match upstream; 7.16% do not |
| `git blame -w` at `762f5c7`, last commit touching each line (re-run 2026-12-21, command below) | 114,053 of 124,838 lines (91.36%) from the import commit `30d0530`; 3,855 (3.09%) from the launch commit `956b122`, mostly the rename; 6,930 (5.55%) from later commits: 6,865 from the 41 later non-merge commits and 65 from conflict resolution in the merge commit `a4c744b` |
| function, class and method names in `lib/`, `bin/`, `scripts/`, `server.js` | all 990 upstream identifiers are still present; 31 of 1,021 (3.0%) are new |
| test titles | 2,927 of 3,174 (92.2%) are shared with upstream; 247 are new |

```bash
git ls-tree -r --name-only 762f5c7 | while read -r f; do
  git blame -w --line-porcelain 762f5c7 -- "$f" | grep -E '^[0-9a-f]{40} [0-9]+ [0-9]+' | cut -c1-7
done | sort | uniq -c | sort -rn
```

**Own-authored share.** About 93% of the code base at `762f5c7` is upstream
AnchorMind code. Work authored in this fork is about 5.5% to 7% of the lines.
Both line-based figures are upper bounds for the fork's share, because
reformatting and renaming count as changes. The audit found no code ported from
upstream after the import: of the 31 new identifiers only `isLoopbackHost` also
exists in current upstream main, with a different implementation in a different
file, and none of the 247 new test titles exists upstream.

## Changes made in this fork

### Import commit `30d0530` (2026-08-01)

The upstream tree with small edits in 45 files (product and package-name
swaps, BOM insertions, removal of the README license section and author
footer, removal of 7 front-matter author lines), the logo renamed, and the
upstream `LICENSE` and `docs/Requirements.md` deleted. Environment variables,
metrics and most other names were renamed later, in the launch commit
`956b122`, which also rewrote the per-file author lines. The removed
attribution has since been restored (see "Attribution restoration" below).

### Post-import commits

All commits after the import were authored by potatohoney-p. The table lists
every non-merge commit from the import to `762f5c7`, from
`git log --reverse --no-merges --numstat --date=short 30d0530..762f5c7`
(files = files touched, + / - = added and deleted lines). The three merge
commits `a4c744b`, `8c8e31d` and `762f5c7` (2026-10-29) merge these commits
and are not listed; `a4c744b` also resolves merge conflicts, which leaves 65
lines attributed to it by `git blame` (30 in `CHANGELOG.md`, the rest in four
test files, `docs/features.md`, `docs/api-reference.en.md` and
`lib/memory/read/ContextBuilder.js`).

| Commit | Date | Summary | Files | + | - |
|---|---|---|---:|---:|---:|
| `956b122` | 2026-08-02 | Launch Weasley DeepMind open-source edition (#1) | 567 | 3895 | 4651 |
| `c562c6e` | 2026-10-20 | fix: align context injection budgets and deduplication | 7 | 196 | 56 |
| `eac045e` | 2026-10-20 | test: make offline integration checks portable and isolated | 7 | 64 | 18 |
| `fb25176` | 2026-10-20 | fix: validate cached recall against durable rows | 6 | 404 | 14 |
| `7070dce` | 2026-10-20 | fix: persist the weekly Transformers.js model cache | 9 | 137 | 31 |
| `4e139bf` | 2026-10-20 | feat: evaluate offline recall across cached revisions | 14 | 905 | 0 |
| `3162143` | 2026-10-20 | test: canonicalize installed model-cache paths | 2 | 33 | 3 |
| `c72f9d6` | 2026-10-21 | fix: exclude superseded memories from linked recall | 8 | 321 | 11 |
| `8df922b` | 2026-10-21 | fix: preserve recall cursor ranking anchor across pages | 4 | 125 | 13 |
| `58954be` | 2026-10-22 | fix: rank graph neighbors before limiting candidates | 4 | 151 | 2 |
| `754eda6` | 2026-10-22 | fix: reject nonfinite link weights before persistence | 7 | 117 | 5 |
| `9b04234` | 2026-10-23 | feat: recall durable keywords from text without embedding providers | 14 | 485 | 20 |
| `9bbc48b` | 2026-10-23 | fix: complete scoped topic forgetting atomically | 14 | 509 | 41 |
| `dc7b414` | 2026-10-23 | fix: honor explicit superseded history in temporal recall | 7 | 133 | 3 |
| `92e6951` | 2026-10-24 | fix: read scoped history for superseded fragments | 6 | 144 | 5 |
| `8605b76` | 2026-10-24 | fix: exclude deleted causal links from history reconstruction | 5 | 121 | 2 |
| `cd9f655` | 2026-10-24 | test: bind narrative fixture columns independently | 1 | 1 | 1 |
| `99f4685` | 2026-10-24 | fix: skip self without truncating remember topic links | 2 | 56 | 1 |
| `0f198b0` | 2026-10-25 | fix: preserve pairwise adjacency in batch link creation | 5 | 141 | 3 |
| `3021a65` | 2026-10-25 | fix: match batch link upsert to the migrated schema | 5 | 9 | 5 |
| `ca22848` | 2026-10-25 | fix: preserve long URL-free reflection summary sentences | 6 | 139 | 3 |
| `b5ed285` | 2026-10-26 | fix(cli): restore required content hashes and original timestamps | 4 | 176 | 9 |
| `63f5a7d` | 2026-10-26 | fix(cli): defer input consumption until database setup completes | 3 | 55 | 10 |
| `9f75fd1` | 2026-10-26 | fix(memory): reject stale asynchronous embedding publication | 4 | 169 | 12 |
| `7a2c5b1` | 2026-10-26 | fix: enforce recall budget after linked memory expansion | 3 | 154 | 1 |
| `1736fdb` | 2026-10-27 | fix: decode exact embedding cache binary payloads | 3 | 122 | 3 |
| `54a39ba` | 2026-10-27 | fix(memory): keep reranker deadline active through response body | 3 | 140 | 5 |
| `01dc6b0` | 2026-10-27 | fix(memory): refresh token metadata atomically on content amendment | 4 | 180 | 1 |
| `3b718fc` | 2026-10-27 | fix(memory): isolate repeated conflict targets in batch inserts | 4 | 177 | 1 |
| `748a3ad` | 2026-10-28 | fix(memory): archive the locked current amendment snapshot | 5 | 165 | 19 |
| `9755b77` | 2026-10-28 | fix(memory): promote repeated single-memory inserts | 5 | 161 | 36 |
| `cbb3bee` | 2026-10-28 | test(memory): isolate duplicate promotion index fixture | 2 | 24 | 1 |
| `7a7c027` | 2026-10-28 | fix(memory): hydrate session context from current durable rows | 7 | 276 | 16 |
| `760bcab` | 2026-10-28 | fix: exclude deleted relationships from linked recall | 7 | 164 | 0 |
| `9a2c715` | 2026-10-29 | test: preserve migrated schema during core flow E2E | 6 | 136 | 43 |
| `ee43cbb` | 2026-10-29 | fix(memory): preserve locked reconsolidation audit values | 6 | 229 | 6 |
| `13226a5` | 2026-10-29 | fix(memory): retain decay retries after failed transactions | 6 | 174 | 67 |
| `695de99` | 2026-10-29 | fix(memory): commit link edges and adjacency atomically | 6 | 162 | 65 |
| `8a04a2e` | 2026-10-29 | fix: bound external NLI response body consumption | 4 | 149 | 5 |
| `9d051fb` | 2026-10-29 | fix: cancel unread external NLI error responses | 4 | 36 | 8 |
| `3dfa104` | 2026-10-29 | test: observe amendment lock waits outside blocker transaction | 1 | 14 | 3 |
| `a7437a1` | 2026-10-29 | test: prime a nonmatching idle query for stale observer regression | 1 | 4 | 1 |

Totals: 42 non-merge commits, 788 file changes, +10,953 / -5,200 lines.
The launch commit `956b122` alone is +3,895 / -4,651, mostly the mechanical
rename; after brand normalization about 1,650 lines of it differ from upstream.
The other 41 commits (2026-10-20 to 2026-10-29) are +7,058 / -549. The net
`git diff 956b122 762f5c7` is 127 files, +7,015 / -493: tests +4,822 / -80,
docs +893 / -35, `lib/` +583 / -367, `scripts/` +541 / -0, other +176 / -11.

What these commits contain:

- **Launch commit `956b122`:** the rename to Weasley DeepMind; the stdio
  transport (`lib/cli/stdio.js`, tested by `tests/unit/stdio-transport.test.js`);
  fail-closed HTTP authentication (`lib/auth.js`,
  `tests/unit/auth-fail-closed.test.js`) and the loopback-only authentication
  opt-out (`lib/network-safety.js`, `tests/unit/network-safety.test.js`); the
  updater's refusal to update a dirty git checkout
  (`lib/updater/update-executor.js`); MCP Registry metadata (`server.json`) and
  the npm publish workflow; a new README, `CODE_OF_CONDUCT.md`, `SECURITY.md`
  and `NOTICE`.
- **October 2026 commits:** mostly correctness fixes with regression tests,
  several with a note under `docs/validation/` or `docs/research/`: cached-recall
  validation against durable rows, superseded and deleted link exclusion in
  linked recall and history, recall cursor and graph-neighbor ranking, link
  weight validation, atomic batch link adjacency, scoped topic forgetting,
  token-budget enforcement after linked expansion, reranker and NLI deadlines,
  amendment snapshot locking and token metadata, insert promotion, embedding
  freshness and cache decoding, reconsolidation audit values, decay retries and
  CLI import fixes. New features: embedding-free durable keyword recall
  (`9b04234`) and the offline correction/retraction recall evaluation
  (`4e139bf`, `npm run eval:recall`; results in [bench/RESULTS.md](../bench/RESULTS.md)).

Open pull requests in the GitHub repository are not part of main and are not
counted here.

### Attribution restoration (branch `portfolio-upgrade-2026-12`, 2026-12-21)

- The upstream author line was restored in 478 files: 469 files where the
  launch commit `956b122` had rewritten it to `작성자: Weasley Open Source`,
  plus 9 files where it had been removed (the 7 `docs/getting-started/*.md`
  front matters in the import commit; `bin/weasley-deepmind.js` and
  `docs/architecture.md` in `956b122`). Each restored line is identical
  to the line in the upstream blob at `6e6afca`.
- Each of those files was compared with its upstream blob at `6e6afca`
  (ignoring only BOM and CRLF differences). 175 differ and carry the
  `Modified by potatohoney-p (2026)` line (174 found by the restoration script,
  plus `docs/operations/upstream-porting.md`, which then received a note that it
  describes the upstream workflow); 303 are identical to upstream and do not. `docs/Requirements.md` was deleted at import and was not restored.
- A follow-up commit on the same branch added a
  `Modified by potatohoney-p (2026)` comment near the top of the 41 changed
  upstream files that have no upstream `작성자: 최진호` author line but accept
  comments (JavaScript, shell, YAML, the Dockerfile, the dotenv templates and
  the admin console HTML). The 27 changed upstream files left without the line
  (23 Markdown documents, 3 JSON files and `LICENSE`) are listed under
  "What remains upstream code" below.
- `LICENSE` is the upstream text verbatim plus one line,
  `Modifications copyright 2026 potatohoney-p`. `NOTICE`, the README license
  section, the CHANGELOG (upstream history marked from 5.3.1 down) and the
  upstream benchmark reports (`docs/benchmark.md`, `docs/benchmark.en.md`,
  labeled as upstream measurements) were corrected in the same branch.
- Package metadata: the `package.json` and `server.json` descriptions name
  AnchorMind and Jinho Choi, `package.json` lists Jinho Choi under
  `contributors`, and the `author` field names potatohoney-p instead of
  "Weasley Open Source". The npm package `weasley-deepmind@1.0.0` was
  published from `956b122` and does not include these corrections; npm and
  MCP Registry metadata change only with a new release. Version numbers were
  not changed in this branch.

## What remains upstream code

Almost all runtime code is upstream code: the fragment store and recall
pipeline under `lib/memory/` (indexing, ranking, linking, consolidation,
reflection, embeddings), the JSON-RPC/MCP handling, HTTP/OAuth gateway, admin
API and admin console (`lib/jsonrpc.js`, `lib/http/`, `lib/oauth.js`,
`lib/admin/`, `assets/admin/`), the LLM provider layer (`lib/llm/`), the MCP
tool definitions (`lib/tools/`), the CLI commands (`lib/cli/` except
`stdio.js`), all database migrations, most of the documentation and most of the
test suite. The fork's runtime changes are edits inside these upstream files
(see the commit table) plus `lib/cli/stdio.js` and `lib/network-safety.js`.

File-level status of the working tree on this branch, compared with upstream
`6e6afca` after BOM and CRLF normalization (`bin/memento.js` was renamed to
`bin/weasley-deepmind.js`):

| Status | Files |
| --- | --- |
| From upstream, identical to `6e6afca` | 387 (303 with an author line, 84 without) |
| From upstream, changed in this fork, author line plus `Modified by` line | 175 |
| From upstream, changed in this fork, no upstream `작성자: 최진호` author line, `Modified by` comment added (listed below) | 41 |
| From upstream, changed in this fork, no upstream author line, no `Modified by` line (listed below) | 27 |
| New in this fork | 92 (88 at `762f5c7`, plus this document and the 3 files under `bench/`) |
| Upstream files not in this repository | 15 (listed below) |

The new files are mostly tests (34 in `tests/unit/`, 15 in `tests/e2e/`, 2 in
`tests/integration/`, plus fixtures and helpers), validation and research notes
(`docs/validation/`, `docs/research/`), the offline recall evaluation
(`scripts/evaluate-recall.js`, `scripts/recall-eval/`), `lib/cli/stdio.js`,
`lib/network-safety.js`, `server.json`, the publish workflow, `NOTICE`,
`SECURITY.md`, `CODE_OF_CONDUCT.md` and two images.

<details>
<summary>Upstream files changed in this fork that have no upstream `작성자: 최진호` author line, with a `Modified by` comment (41)</summary>

These files had no `작성자: 최진호` author line upstream, so there was no line to
put the notice under. Each now carries a `Modified by potatohoney-p (2026)`
comment near the top: a `#`, `//` or `<!-- -->` comment line, or, in
`tests/unit/mcp-protocol-reanchor-integration.test.js`, a line under its
upstream `작성자: codex` author line.

- `.env.example`
- `.env.test`
- `.github/FUNDING.yml`
- `.github/workflows/e2e-local-embed.yml`
- `.github/workflows/test.yml`
- `Dockerfile`
- `assets/admin/index.html`
- `docker-compose.dev.yml`
- `docker-compose.test.yml`
- `lib/cli/backfill.js`
- `lib/cli/cleanup.js`
- `lib/cli/completion.js`
- `lib/cli/migrate.js`
- `lib/cli/serve.js`
- `lib/cli/update.js`
- `lib/opencode.js`
- `lib/tool-registry.js`
- `lib/tools/index.js`
- `lib/tools/prompts.js`
- `lib/tools/resources.js`
- `lib/tools/update-tools.js`
- `lib/updater/cache.js`
- `lib/updater/install-detector.js`
- `lib/updater/update-executor.js`
- `lib/updater/version-checker.js`
- `setup.sh`
- `tests/unit/admin-test-helper.js`
- `tests/unit/cache.test.js`
- `tests/unit/cli-completion.test.js`
- `tests/unit/db-vector-planner.test.js`
- `tests/unit/install-detector.test.js`
- `tests/unit/llm-chain-deadline.test.js`
- `tests/unit/mcp-protocol-reanchor-integration.test.js`
- `tests/unit/morpheme-tokenizer-integration.test.js`
- `tests/unit/morpheme-tokenizer.test.js`
- `tests/unit/opencode-client.test.js`
- `tests/unit/origin-policy.test.js`
- `tests/unit/split-chain-config.test.js`
- `tests/unit/streamable-sse.test.js`
- `tests/unit/tenant-isolation.test.js`
- `tests/unit/update-executor.test.js`

</details>

<details>
<summary>Upstream files changed in this fork without a `Modified by` line (27)</summary>

JSON has no comment syntax, `LICENSE` keeps the upstream text plus its own
`Modifications copyright 2026 potatohoney-p` line, and the Markdown documents
have no upstream author line to put the notice under. This list is the
change notice for them.

- `.github/ISSUE_TEMPLATE/bug_report.md`
- `.github/pull_request_template.md`
- `CHANGELOG.md`
- `CONTRIBUTING.md`
- `LICENSE`
- `README.en.md`
- `README.md`
- `SKILL.md`
- `docs/INSTALL.en.md`
- `docs/INSTALL.md`
- `docs/admin-console-guide.md`
- `docs/api-reference.en.md`
- `docs/architecture.en.md`
- `docs/benchmark.en.md`
- `docs/benchmark.md`
- `docs/cli.en.md`
- `docs/cli.md`
- `docs/concurrency.md`
- `docs/configuration.en.md`
- `docs/configuration.md`
- `docs/features.md`
- `docs/internals.en.md`
- `docs/internals.md`
- `lib/memory/modes/onboarding.json`
- `package-lock.json`
- `package.json`
- `tests/README.md`

</details>

<details>
<summary>Upstream files not in this repository (15)</summary>

`docs/Requirements.md` and 13 images were removed in the import or launch commit; `assets/images/anchormind_logo.png` was first renamed to `assets/images/weasley-deepmind_logo.png` and later removed.

- `assets/images/anchormind_logo.png`
- `assets/images/architecture.png`
- `assets/images/context_injection.svg`
- `assets/images/contradiction_detection.svg`
- `assets/images/fragment_lifecycle.svg`
- `assets/images/knowledge-graph.png`
- `assets/images/lifecycle.png`
- `assets/images/maintenance-cycle.png`
- `assets/images/memento_architecture.en.svg`
- `assets/images/memento_architecture.svg`
- `assets/images/memento_mcp_logo.png`
- `assets/images/retrieval.png`
- `assets/images/retrieval_flow.svg`
- `assets/images/token-efficiency.png`
- `docs/Requirements.md`

</details>
