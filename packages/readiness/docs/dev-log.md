# Readiness: development log

The dated working log behind `packages/readiness` and its packages: what
shipped, the decisions behind it, measurements, and the gaps found along
the way. Entries are newest first and describe the code as it was at the
time, so older entries can be out of date. For the current state, see
[STATUS.md](STATUS.md).

Code comments and other docs that cite "STATUS.md" for a known gap, a
decision or a deferred item (from before 2026-10-02) refer to this log.
Real Salesforce record ids from the maintainer's Developer Edition org are
replaced with placeholders such as `<deal-id-1>`. The original scope notes
and build runbook were internal and are not published; where this log
cites them, it says so.

Governing rules: the ground rules in the root `CONTRIBUTING.md`.

---

## Release: adapters 0.3.0 and CLI 0.2.0, 2026-10-05

Both published through `publish.yml` with npm trusted publishing, each
dispatched from its tag at `94820d4` and approved at the environment gate.

- adapters 0.3.0: run 37245741544. `dist.shasum`
  `59cd85dc00821587025c9cf32cda12f88ccc4e49`, matching the pack dry-run.
- CLI 0.2.0: run 37246591714. `dist.shasum`
  `5c81e7967c4cb0f2647f4b82ee96c7729b3d28e3`, which does **not** match the
  Windows dry-run (`ccf95f5c…`).
- Both: `gitHead` `94820d4`; SLSA provenance names `publish.yml` at the
  release tag. npm keeps that commit ID; after a later history cleanup the
  same commit is `1b1bd15` on `master`; CLI depends on `@gtm-trust-kernel/adapters ^0.3.0`.
- Shasum cause: the published tarball and a local pack extract to identical
  files. `tar -tvzf` shows the only difference is the mode of
  `dist/cli.js` (`-rwxr-xr-x` published, `-rw-r--r--` from Windows);
  sizes and times match. The published shasums are canonical.
- Clean-room, empty folder outside the repo: `npx gtm-trust-kernel@0.2.0
  --version` prints 0.2.0; `scan --demo` prints "4 ready, 3 use with
  caution, 1 not ready" and both reports carry the jump bar and "At a
  glance".
- Decision: RELEASING.md step 7 now verifies by extracted contents,
  provenance and `gitHead`, not by local shasum.

---

## Dark-mode screenshots, 2026-10-04

Docs and demo kit only; no package file changed (pack dry-run shasums for
adapters 0.3.0 and CLI 0.2.0 are the ones in STATUS.md).

- The demo screenshot generator also writes `scan-plain-dark.png` and
  `scan-plain-glance-dark.png`, rendered with `prefers-color-scheme: dark`
  at the light ones' viewport and crop height (1000 x 1696). They are
  returned from `writeSamples` as `dark`, outside `written`, like `glance`,
  so the existing "regenerates every sample" assertion needed no edit.
- README and DEMO.md show the glance image and the full screenshot with
  `<picture>`: a `prefers-color-scheme: dark` source, the light PNG as the
  default `<img>`.
- Tests: the dark PNGs are added to the screenshot existence test, the
  `--write-samples` test and the glance size test as new cases; no
  existing assertion was changed. The light PNGs and all text samples
  regenerate unchanged.

## Re-pack after the use-case section, 2026-10-04

CLI 0.2.0 re-packed (the report sections and use-case section changes live
in the CLI bundle). Nothing tagged, nothing published.

- Adapters 0.3.0: file list (24 files) and shasum unchanged,
  `59cd85dc00821587025c9cf32cda12f88ccc4e49`.
- CLI 0.2.0: same 7 files, 58.3 kB packed / 221.1 kB unpacked, new shasum
  `ccf95f5cac6b579815ec63767eb50ff4f195a114` (STATUS.md, "Releases").
- `npm run ci` green, `lint:pack` passes. Clean-room install of both
  tarballs outside the repository: adapters 0.3.0 under CLI 0.2.0,
  `--version` 0.2.0, `scan --demo` prints "4 ready, 3 use with caution, 1
  not ready" and writes both reports with the jump bar, three verdict
  groups and 8 card ids.

## Use-case section, 2026-10-04

Layout only, after the report sections. No metric, threshold, verdict or
score changed. Visual review approved.

- **Groups.** Part 4 groups the cards under h4 headings in the summary
  strip's order, each with its count ("Ready to use (4)"); empty groups
  are left out; the README lead order holds inside a group. The plain
  report's h2 bucket headings are unchanged.
- **Folds.** Native `<details>`, no script, closed by default. A ready
  card shows its title, tag and reason, then one "All N checks pass" line
  (a single check reads "The 1 check passes"). Any other card shows its
  weak, failing and can't-tell checks and folds the passing ones under
  "N checks pass" ("1 check passes"); with none passing there is no fold.
  Every check stays in the markup, so the existing check-block tests
  needed no change.
- **Ids.** Each card has `id="uc-<capability id>"` (exactly once per
  report) and a `:target` outline; the jump bar is unchanged.
- **Collision check.** The `</details>` placement test uses the first
  `</details>` in latest.html, the plain-summary toggle before the decision
  view, so the new folds don't affect it. No existing assertion was edited.
- **Glance crop.** Nothing above part 4 moved, so "Fix this first" still
  ends at 1688 px and the crop stays 1000 x 1696. Part 4 is now about
  1430 px tall instead of 2150.
- **Tests.** New `useCaseGroups.test.ts` (9 tests): group order and counts
  match the summary strip, ready cards collapsed with every check inside
  the fold, other cards list only non-passing checks openly, each card id
  exactly once.
- **Release.** CLI 0.2.0 re-packed after this change (next entry up).

## Report sections, 2026-10-04

Layout only, from the approved plan. No metric, threshold, verdict or
score changed, and nothing new is sent to the AI summary. Visual review
approved; committed as a62f0a4. CLI 0.2.0 re-packed afterwards (new
shasum in STATUS.md, "Releases"); adapters 0.3.0 unchanged. Part 5 keeps
the heading "Use cases by CRM object".

- **Parts.** The five decision-view parts sit inside the one
  `<section class="dv">` (the placement tests pin it) as
  `<div class="dv-part">` cards with ids `data-health`, `verdict-counts`,
  `fix-first`, `use-cases` and `heatmap`, a numbered `<h3>` ("1 · Data
  health by CRM object" ... "5 · Use cases by CRM object", the current
  words kept) and a one-line lede. `DV_PARTS` in `decisionView/render.ts`
  holds the ids, titles and ledes.
- **Jump bar.** `renderJumpBar()` writes six plain links (Data health,
  Counts, Fixes, Use cases, Grid, Details) right after the header meta
  lines of both reports. No list markup: `render.test.ts` counts `<li`.
  Sticky at 720 px and wider; wraps and scrolls with the page below that.
- **Details band.** The existing content after the decision view (the
  plain report's summary paragraph and bucket lists; `latest.html`'s
  summary cards and both tables) is wrapped in
  `<div class="details-band" id="details">` under an `<h2>Details</h2>`
  and a lede. Both reports sit in `<main class="page">`, at most 1100 px
  wide; `latest.html`'s tables scroll sideways in `.table-wrap`. The
  `--all` comparison page is unchanged.
- **Styles.** New `--accent`, `--accent-tint` and `--band` tokens, light
  and dark. A targeted part or the details band gets a 2 px accent
  outline and a tinted header; targets have `scroll-margin-top: 64px`
  so the sticky bar doesn't cover the heading. Still no script and no
  outside URL.
- **Glance crop.** 1000 x 1450 to 1000 x 1696. The numbered cards made
  the top of the report taller; the nearest card edge to 1450 that is
  not inside "Fix this first" is that card's bottom (1688 px), and the
  next card starts at 1704, so the crop ends in the gap.
  `glanceScreenshot.test.ts` reads the size from `GLANCE_SCREENSHOT`, so
  no assertion changed; its title and comment still say "1000 x 1450".
- **Checks.** At 1200 and 390 px, light and dark, `scrollWidth` equals
  the viewport width for both plain samples and `scan.html`.
- **Tests.** New `reportSections.test.ts` (14 tests). No existing
  assertion was edited.

## Re-pack (C8), 2026-10-04

Adapters 0.3.0 and CLI 0.2.0 packed once, after the README story, demo kit
and decision view. Nothing tagged, nothing published.

- Adapters `package.json` 0.2.1 to 0.3.0 (0.2.1 was never published); CLI
  range `@gtm-trust-kernel/adapters` `^0.2.1` to `^0.3.0`; lockfile
  refreshed (two lines); changelog headings no longer say "unreleased";
  DATA-FLOW.md's "first live run with 0.2.1" now says 0.3.0.
- Pack check, file lists and shasums are in STATUS.md, "Releases".
  `npm run ci` green (about 930 tests, 2 skipped), `lint:pack` passes.
- Clean-room install of both tarballs outside the repository: adapters
  0.3.0 under CLI 0.2.0, `--version` 0.2.0, `scan --demo` writes both
  reports with the "At a glance" section.
- RELEASING.md now records: publish is dispatched from the release tag
  (the environments only accept `adapters-v*` / `cli-v*`); the `master`
  ruleset has Repository admin as an "Always" bypass actor so direct
  pushes keep working; Dependabot ignores `typescript` and `@types/node`
  major versions (`dependabot.yml`).

## Decision view polish, 2026-10-04

One commit after the decision view. No metric, threshold or score changed.

- **Order.** Use-case cards group by verdict in the summary strip's order
  (Ready, Usable with caution, Not ready yet, Can't tell yet), and within
  a group follow the README's lead order (account briefs, forecast
  support, pipeline risk alerts, close-date checks, next-step
  suggestions, pitch and objection-handling answers, bulk clean-up, fully
  automatic updates). The heatmap rows use the same order.
- **Fix groups.** `fixes` stays flat, one entry per check (the model tests
  assert it). The new `fixGroups` merges can't-tell checks that share one
  adapter hint into one row, "One setting unlocks N checks". Groups rank by
  the distinct use cases they hold back (a use case behind three checks
  counts once), then worst status, then the first check's place in
  `THRESHOLDS`. Checks with a static action are never grouped.
- **Screenshot.** `docs/demo/scan-plain-glance.png`, the top 1000 x 1450
  of the plain report, is the README image; DEMO.md keeps the full-length
  PNGs. It is returned from `writeSamples` as `glance`, outside `written`,
  so the existing "regenerates every sample" assertion needed no edit.
  It first cut through the fourth fix row at 1400 px; 1450 ends after the
  last fix row, before the use-case cards.
- **Tests.** New `decisionView.polish.test.ts` and
  `glanceScreenshot.test.ts`. No existing assertion was edited; the demo
  sample comparison failed until the samples were regenerated, as designed.

## Decision view, 2026-10-03

Goal: a sales or RevOps leader sees what to clean and what to do in about
ten seconds. Built from the approved plan in three commits, each green
locally with `npm run ci`, pushed to `master`, CI green.

| Commit | What |
|---|---|
| `68834e7` | `decisionView/objects.ts`, `fixActions.ts`, `model.ts` and the model tests: a pure `buildDecisionView(data)`, no report output change |
| `57dc02e` | `decisionView/render.ts`, the `dv-` styles and light and dark colour tokens in `shell.ts`, insertion into both reports, CLI changelog, regenerated sample HTML, render tests |
| this entry | plain check labels (`labels.ts`), regenerated samples and screenshots, `docs/DEMO.md` and README text and alt text, STATUS, this log |

**Decisions.**
- No new metric, number, weight, threshold or score; `rubric.ts` is only
  read. Statuses are `gateVerdictOf`; use-case sentences and the four
  counts come from `buildFullNarrative`.
- Cross-system checks with no second system are left out of the object
  counts and shown as "N checks need a second system". They keep their
  real verdict on the cards and the grid, labelled "no second system".
  The model infers "no second system" from how `buildReport` marks the
  four D5 rows (`not_instrumented`, not `notMeasured`), because
  `ReportData` carries no flag; a test fails if that marking changes.
- Contact, with no second system, shows as a greyed "needs a second
  system" row, never counted.
- A can't-tell check shows the adapter's own setting hint, or, with none,
  the fixed line "The scan can't see this data. Check field access or the
  integration."
- Bar scale for count, days, months and chars checks is display only:
  1.25 x the largest of the value and the two lines. It is never printed.
- Plain check labels follow the README's use-case table; a few
  (accounts and contacts matched across systems, personal data in notes
  and activities) are new. A test requires one for every metric.
- Unscanned objects (Leads, Quotes, Products / line items, Campaigns,
  Territories / targets) are greyed rows and a Phase 5 backlog item.

**Things that bit.**
- `render.test.ts` counts `<li` in the detailed report. SVG `<line>`
  also matches that prefix, so the pass and weak markers are `<rect>`s.
  No existing assertion was edited.
- The plain-report test forbids `<table` and the `pill` class, so the
  use-case by object grid is built from divs with table roles.
- A repeated hint: when one setting unlocks several checks (Enhanced
  Notes), the fix list repeats it once per check. Left as is.

## Demo kit, README polish and a test flake, 2026-10-03

Each commit green locally with `npm run ci`, pushed to `master`, CI green.

| Commit | What |
|---|---|
| `72a6076` | README: the calibration ask no longer repeats "anonymised scores"; "Check your data before you buy." closes "How a weak spine shows up". The Mermaid diagram was rendered in the default and dark themes (mermaid-cli) and left unchanged |
| `90fc3b0` | Flaky `salesforce.tokenCache.test.ts` fixed (below) |
| `0f6ff5d` | `buildReportData` takes an optional `generatedAt` (default now), so committed samples regenerate byte for byte. No CLI flag |
| `4fee114` | `packages/demo` (private, not in `lint:pack`): `npm run demo:kernel`, committed samples and screenshots in `docs/demo/`, 9 tests. The kernel package gets an exports map for the two modules the demo imports |
| this entry | `docs/DEMO.md`, the screenshots in the README's "Try it in 2 minutes", STATUS, this log |

**The token cache flake.** Root cause: every `SalesforceAdapter`, in every
test file, deletes the real `packages/adapters/.cache/` file and folder
on first token use, and the "deletes the pre-0.2.1 cache file" test
created that same real file. Test files run in parallel workers, so a
delete landing between the test's `mkdir` and `writeFile` failed it with
ENOENT. Reproduced 1 in 20 full adapters-suite runs. Fix, in the test
file only: `vi.mock` points `LEGACY_TOKEN_CACHE_PATH` at a temp folder
the test owns; no assertion changed, and the default-path test still
compares against the real constant. After the fix: 0 of 20 failures with
the file alone, 0 of 20 with the full adapters suite.

**Demo kit decisions (approved by the maintainer):**
- One motion: deal velocity, "next step unclear after first calls",
  next-step suggestions. A rep may change `nextStep`, so the approval is
  the normal path, not a special case.
- The not-measured path uses the mock adapter with `notesComplete: false`
  and the Salesforce adapter's own `NOTES_ACCESS_HINT`; the report side is
  the same code a live org goes through. Running the real Salesforce
  adapter offline would need the fake API (`fakeSalesforce.ts`, built on
  vitest) split from the test runner; not done.
- The suggestion is scripted; no model is called.
- Screenshots: `playwright-core` with the installed Chrome (`channel:
  'chrome'`), so nothing downloads a browser; GitHub's ubuntu runners ship
  Chrome, and the screenshot test ran there. PNGs are excluded from the
  byte-for-byte check.
- DEMO.md: first half for the field (no "kernel" or "invariants"), second
  half the transcript, the mapping to the invariants and the ledger.
- A terminal recording is deferred until after the re-pack (STATUS, Next).

**Correction to the plan:** the plan said the injected suggestion would
be quarantined. The kernel refuses it at `build()`
(`CONTENT_INJECTION_SUSPECTED`), before a proposal exists, so it is
shown as refused and never reaches the ledger. `quarantine()` was not
used.

**Tests:** demo 9 (new), readiness 560 -> 561 (`generatedAt`). No existing
assertion changed.

**Release state:** nothing packed, tagged or published. The demo package
is private and not part of either npm package.

---

## README story, 2026-10-03

Merged to `master` through PR #5 (merge commit `3e5a98b`); the PR's CI
and `master` CI after the merge were green. Each commit green locally
with `npm run ci`.

| Commit | What |
|---|---|
| `d5edf32` | Plain report: the enablement use case is "pitch and objection-handling answers" (was "answers drawn from past deals"); CLI CHANGELOG |
| `fe7951b` | ARCHITECTURE.md: the seven invariants, two examples and the kernel's known gaps (from the README); contract-suite paragraph corrected |
| `865530d` | README rewritten for RevOps and enablement readers: H1 "CRM Data Readiness Scan" |
| `306ab1f` | `.github/ISSUE_TEMPLATE/calibration-scores.yml`: dropdowns and checkboxes only |
| `4893bc1` | CLI README: same opening, verdict-words table, calibration link |
| this entry | STATUS (`untrusted_text_ratio` is built), this log |

**Decisions (approved by the maintainer):**
- Lead use case: account briefs; forecast support second. "AI-suggested
  quote options" is listed as next, not scored; `rubric.ts` untouched.
- User-facing verdict words are the plain report's (Ready to use, Usable
  with caution, Not ready yet, Can't tell yet). The mapping to the raw
  verdicts is in the CLI README, next to `--fail-on`.
- "Also reported" column: reported-only metrics shown next to the use
  case they inform most; PII density is a footnote that applies to all.
- Calibration ask: "share anonymised scores, never data", through an
  issue form with 10-point value ranges. The ranges are for collecting
  data only, not thresholds.

**Live check** (approved once, read-only, default hostname redaction):
wall time 10.7 s including tool start-up; 35 of 35 eligible deals
scanned, detailed checks on 35; preflight passed with 1 warning
(`ContentNote`, on purpose). Quota line: "260 calls planned (up to 255 +
at least 5); your org has 14897 of its 15000 daily calls left and this
tool keeps 1500 in reserve, so 13397 are free for this run". The report
doesn't print the calls actually used; the README quotes the 11
preflight and 12 read calls measured on the same org in the reliability
batch.

**Second round (same day):**

| Commit | What |
|---|---|
| `4cd0838` | Outcome-first top: headline, outcome chain, outcome map, seller-journey Mermaid diagram, "Measure the outcome"; CLI README opening |
| `f267529` | "One data spine, every GTM motion" and "Governance and canonical standards"; old "Why this matters" bullets folded in |
| `3015adf` | STATUS: Phase 5 backlog (five candidate checks) |
| `f03ab30` | `--fail-on blocked` (and the bare flag) also matches anything the plain report shows as "Not ready yet": `showsAsNotReady()` in `plainSummary.ts`, used by `failOn.ts`; help text, CLI README (workaround dropped), CHANGELOG, salesforce-setup |
| `14533d2` | Motions grouped (new business, existing customers, win-back); section order: outcome map, spine, verdict table, governance, who it's for; cadence "before each AI rollout, then quarterly" |
| `e8067ab` | STATUS: five more Phase 5 titles |
| `36cfb25` | Technical review fixes: abridged excerpt; cross-system checks "rated blocked" on live orgs; undeclared activity capture is "not measured"; retries cover 429 and 503 |

**Test assertions changed (approved by the maintainer):**
- `packages/cli/test/failOn.exit.test.ts`: the demo's bare `--fail-on`
  now expects exit 2 (was 0), and stderr names the capability as
  "(degraded, shown as not ready)". Reason: the demo's fully automatic CRM
  updates is degraded, which the plain report shows as "Not ready yet".
- `packages/readiness/test/report/failOn.exit.test.ts`: the healthy
  fixture's `--fail-on blocked` now expects exit 2 (was 0), same reason.
- New unit test in `failOn.test.ts` for the rule. Tests: readiness 559 ->
  560.

**Also:**
- The `calibration` label was created on GitHub for the issue form.
- The maintainer's GitHub edit to the motions table never reached the
  remote; the grouped table was built from the motions listed in the
  request.
- Flaky once, passed on re-run, not changed:
  `salesforce.tokenCache.test.ts` "deletes the pre-0.2.1 cache file"
  hit ENOENT writing the legacy cache file (`packages/adapters/.cache/`),
  probably a race with another test removing that folder.
- The README describes CLI 0.2.0 (verdict summary, `--fail-on`,
  `--narrative-preview`); npm still has 0.1.0 until the re-pack.

**Release state:** nothing packed, tagged or published. The label rename
and the `--fail-on` change reach users with the CLI 0.2.0 re-pack.

---

## Reliability batch, 2026-10-03

From the go-public gate (gap audit L3, L5, L6, L10). Each commit pushed
with `npm run ci` and GitHub CI green.

| Commit | What |
|---|---|
| `78af85e` | L6: retry with backoff in `SalesforceAdapter` (`retry.ts`); daily `REQUEST_LIMIT_EXCEEDED` becomes `rate_limit` |
| `889054c` | L5: `CrmAdapter.preflight?()`; Salesforce checks token, API version, object and field access against `SALESFORCE_READS` |
| `a047b06` | L5: `npm run report -- --live` runs the preflight first (`runPreflight`, `PreflightError`); one stderr line per retry wait |
| `329c8c8` | L10: the org's daily usage from `Sforce-Limit-Info` (or `/limits`); `rateLimit.remaining/reserve/source`; stop at the reserve |
| `43a3e09` | L10: the plan's quota line uses the calls left; a run that doesn't fit stops before any read (`QuotaError`) |
| `c598a66` | L3: `.env` from the folder the command ran in (`INIT_CWD`), then the repo root; stderr names which |
| this entry | Docs: STATUS, this log, adapters and CLI changelogs, SECURITY, DATA-FLOW, salesforce-setup |

**Decisions (approved by the maintainer):**
- **D1, retry:** 4 attempts, 1 s base, 30 s per wait, 60 s in total, full
  jitter. `Retry-After` is honoured exactly; one longer than a single
  wait or the time left gives up at once. Retried: 429, 503, and 403
  `REQUEST_LIMIT_EXCEEDED` whose message starts "Concurrent". Never: 400,
  401 (beyond the one token refresh), other 403s, 404, 500. Network
  errors aren't retried (out of scope).
- **D2:** the daily `TotalRequests` limit (and any other
  `REQUEST_LIMIT_EXCEEDED` message) fails at once as `rate_limit`,
  `retryable: false`. It used to be reported as `permission`: **breaking**
  for code that switches on `kind`, noted in the adapters CHANGELOG.
- **D3, required objects:** Opportunity, Account, OpportunityContactRole,
  Task, Event, OpportunityHistory; Contact only with a second source.
  Asked for Event and OpportunityHistory as warnings, but checked first:
  the report has no not-measured path for them (missing Events would
  undercount activity; missing OpportunityHistory would make
  `close_date_history_enabled` read 0, "not enabled", which gates
  Close-date realism), so they stay required. Note, ContentDocumentLink
  and ContentNote are warnings: queries skipped, `notesComplete` false, so
  the six note metrics are not measured (an end-to-end test checks this).
- **D4:** 10% of the daily maximum is kept in reserve
  (`DAILY_LIMIT_RESERVE_FRACTION`).
- **D5:** adapters becomes **0.3.0** (was 0.2.1); the CLI's range
  becomes `^0.3.0`. Both are set at the re-pack.
- **D6:** the fake API's `adapter()` passes a no-op sleep;
  `apiCallEstimate.perRun` stays 4, and preflight calls are outside the
  estimate.
- **D7:** the mid-run stop at the reserve is in. Preflight and `health()`
  aren't stopped by it; preflight reports an org already at the reserve as
  an `api_limit` failure.
- **Preflight wiring:** `runPreflight()` is called from `cli.ts`, not
  inside `buildLiveReportData`, so the existing redaction tests (which
  build a live report on a fake org with no preflight answers) are
  unchanged.
- **Fake API:** sends `Sforce-Limit-Info` like the live org (not on the
  token or the version list), starting at 10/15000 and counting calls;
  `apiUsage()` sets it or turns it off.
- **Re-pack (was the last commit of this batch) is held until right
  before going public:** the README story and the demo kit change the
  package contents again.

**Live check** (approved once, read-only, after C2): 44 passed, 0
failed, 0 shape violations. Preflight: 0 failures, 1 warning, 11 calls.
The warning is `ContentNote` by elimination (Note and ContentDocumentLink
were read in the same run). The live org is left without ContentNote
access **on purpose**, as a demo of the not-measured path.
`Sforce-Limit-Info` came back on 11 of 12 responses, as
`api-usage=<used>/<max>` (the version list has none). Version list,
global describe, per-object describe fields and `/limits` shapes all
match what the adapter reads. Read pass: 12 calls (budget 25).

**Tests:** adapters 172 -> 246 (2 POSIX-only skipped on Windows),
readiness 537 -> 559, CLI 28 and kernel 40 unchanged. No test from before
this batch was edited: new tests only, plus test-support additions (the
fake API's no-op sleep, `tokenAnswers`, `apiVersions`, `globalDescribe`,
`apiUsage`, `registerPreflightOrg`) and new shape kinds in
`salesforceShapes.ts`. A drift guard fails if any queried field is
missing from `SALESFORCE_READS` (checked by removing one field).

**Release state:** nothing packed, tagged or published. Adapters
`package.json` still says 0.2.1.

## Privacy minimum batch, 2026-10-03

From the go-public gate check (gap audit C1-C5, L7). Each commit pushed
with `npm run ci` and GitHub CI green.

| Commit | What |
|---|---|
| `2b70267` | `rubric.ts` header reworded to a neutral protected-file note (comment only) |
| `75c246a` | `narrativeRequest.ts`: the exact Messages API request, built without the SDK; the client sends exactly what `buildNarrativeRequest()` returns |
| `cc395d5` | Canary on the narrative request: no seeded record text, hostname or record ids (mock org and fake Salesforce), with a positive control |
| `e2378cc` | `--narrative-preview` (CLI and `npm run report`): prints the request, sends nothing, writes nothing, needs no key |
| `f0ede44` | Consent for `--narrative`: a terminal prompt, or `--narrative-consent` |
| `fd1e0bc` | Fix: a "no" at the prompt writes the report without the AI summary; in-process "y"/"n" tests with a stubbed model client |
| `7e3160f` | Token cache moved to the user's config folder, owner-only (adapters `src/tokenCache.ts`) |
| `f68d941` | Report banners state what left the machine |
| `0eebaf5` | Live reports hide the org hostname by default; `--show-org` includes it |
| `bb8fd3c` | `docs/DATA-FLOW.md`, linked from the README and SECURITY.md |

**Decisions (approved by the maintainer):**
- **Consent flag** is `--narrative-consent` (not `--yes`). It applies to
  `scan --demo` too. The API key is checked first, then consent, both
  before any data is read. With no terminal and no flag the run exits 1;
  `--narrative-consent` without `--narrative` is bad usage.
- **Declining** at the prompt runs the report without the AI summary
  (the deterministic summary), writes it, exits 0 and prints "AI summary
  skipped; nothing was sent." on stderr.
- **`--narrative-preview`** prints only and writes no reports; it can't be
  combined with `--narrative`, `--json`, `--fail-on` (or `--all`).
- **Org hostname** is hidden by default in the JSON and both HTML reports
  ("Salesforce org (hostname not shown; --show-org includes it)").
  `--show-org` (live only) includes it, and both reports then carry "This
  report names your Salesforce org's hostname; remove --show-org before
  sharing."
- **Token cache:** `%LOCALAPPDATA%\gtm-trust-kernel\` (Windows),
  `~/Library/Application Support/gtm-trust-kernel/` (macOS),
  `$XDG_CONFIG_HOME` or `~/.config/gtm-trust-kernel/` (Linux), one
  `salesforce-token-<hash>.json` per instance URL + client id.
  `SF_TOKEN_CACHE_PATH` still overrides it. On macOS/Linux the file is
  written 0600 via temp file and rename, and a folder the tool creates is
  0700. **An existing folder is not chmod-ed**, since it may be one the
  user chose through `SF_TOKEN_CACHE_PATH`. Windows relies on the profile
  folder's default ACL (stated in SECURITY.md and DATA-FLOW.md). The old
  file in the package folder is deleted on first token use, not migrated.
  The 0600/0700 tests ran in the Linux CI job (adapters 172 passed, 0
  skipped; they skip on Windows).
- **Banner:** a narrative result, ok or fallback, counts as sent.

**Tests:** readiness 496 -> 537, CLI 16 -> 28, adapters 153 -> 172 (2 of
them POSIX-only). No test from before this batch was edited; the canary
files only gained new `describe` blocks.

**Release state:** the adapters 0.2.1 and CLI 0.2.0 tarballs prepared on
2026-10-02 are invalidated (their shasums are removed here and in
STATUS.md). The CLI tarball gains a shared chunk (7 -> 8 files) and the
adapters one `tokenCache.js`/`.d.ts`. Both are re-packed once, after the
reliability batch, which changes the adapters again.

**Remaining before going public:** the reliability batch (L5 preflight,
L6 retry on 429); the README story; the demo kit (`demo:kernel`,
committed sample reports, a walkthrough); the re-pack; then, once public,
private vulnerability reporting, secret scanning with push protection,
Dependabot alerts and a `master` ruleset.

## Release prep, 2026-10-02: adapters 0.2.1 and CLI 0.2.0 (not published)

Audit fixes, each pushed with CI green: `b97af2c` (mock fault paths threw
ReferenceError: static AdapterError import, class/kind tests), `5c31c7a`
(`npm run lint:pack`: publint --strict + attw esm-only on both tarballs, a
CI job; proven to catch that bug), `ab0d66b` + `2f28526` (vitest 5 / vite
8, adapters' vitest peer `>=2.1.3 <6`, npm audit 0 incl. dev; the second
commit fixed the `source` condition under Vite 6+), `81aff4f` (`npm run
ci` deletes every `dist/` first), `8e0ff01` + `6f8e032` (CLI: one-line
usage errors, a verdict summary in the plain report's buckets,
`--verbose`), `300088f` (SDK loaded only for `--narrative`; caret ranges),
`9728e8f` (docs: package READMEs, SECURITY, CONTRIBUTING, CLI changelog,
issue templates, Dependabot).

**Versions:** `@gtm-trust-kernel/adapters` 0.2.1 (fix + wider peer + README),
`gtm-trust-kernel` 0.2.0 (`--fail-on`, `--verbose`, summary, usage errors,
lazy SDK, adapters `^0.2.1`). Changelogs updated.

**Local tarballs** (`npm pack` at this commit's package contents): adapters
0.2.1 had 20 files, CLI 0.2.0 had 7. Their shasums were removed on
2026-10-03: the privacy batch changed both packages, so those tarballs
are invalidated (see the 2026-10-03 entry).

Clean-room install of both local tarballs outside the repo: the CLI
resolves to the local adapters 0.2.1; `--version` 0.2.0; `scan --demo`
prints "4 ready, 3 use with caution, 1 not ready" and exits 0; an unknown
flag prints one line, no stack trace, exit 1; a bare `--fail-on` exits 0
and `--fail-on degraded` exits 2; the installed mock throws AdapterError;
the SDK is only in the lazy narrative chunk.

**Live run under vitest 5** (approved once, read-only): 43 passed, 0
skipped, 0 failed, so the read pass stayed within the 25-call budget (the
assertion passed). The call count and child-page lines were not printed:
vitest 5 hides console output from passing tests by default. Fixed in
`vitest.live.config.ts` (`silent: false`, checked offline); the next live
run will print them again.

**Before publishing:** the GitHub repo is private. Its links in the npm
READMEs 404 for outsiders, and `npm publish --provenance` (publish.yml) is
expected to fail from a private repo. Make the repo public, or drop
`--provenance`, before dispatching publish.yml.

## Live child-pagination check, 2026-10-02

**Seed.** 250 Tasks (`CONTRACT-PAGINATION 1`..`250`, Status Completed)
on Opportunity `<pagination-deal-id>`, owned by the connected app's Run As
user `<run-as-user-id>`, inserted by the maintainer through the sObject
Collections API with a one-off script they ran themselves (post-check
COUNT() 250, 0 errors). That script and its matching cleanup script were
kept in a local scratch folder, not this repo; the repo's route is still
`scripts/seed/` (CSV + `sf data import bulk`). An earlier `sf` import
was not visible to the tests; the cause wasn't confirmed, but owning the
Tasks as the Run As user fixed it.

**Run** (`npm run test:live`, read-only, approved once): **43 passed, 0
skipped, 0 failed.**
- Tasks for the deal: **1 child page of 201 rows** (the subquery's
  `LIMIT 201`, cap 200 + 1), **no `nextRecordsUrl` on the child**.
  Events: 1 page, 0 rows. The adapter returned 200 activities and flagged
  the deal truncated, as asserted.
- So Salesforce did not page a 201-row child result. Child paging is
  still unobserved on a real org, and its handling is still covered by
  the doc-based fake tests only. Because the subquery is capped at
  limit + 1, a deal never needs more than 201 child rows.
- API calls: the readiness-shaped read pass **12 of the 25 budget**
  (unchanged; the seeded deal's 201 Tasks came back inline). The
  pagination test's `getActivitiesByOpportunity` used 2 calls (Tasks and
  Events subqueries); it is a separate test, not in the budgeted pass
  (12 + 2 = 14 would still be under 25). Its Task discovery listing was
  not counted.

**Seeded Tasks kept on purpose**, so the weekly live job keeps
exercising the 201-row cap. To remove them later: the
`scripts/seed/README.md` commands.

**Known unobserved path: child pagination.** The subquery caps each
deal's child rows at limit + 1 (201), and Salesforce returned all 201
inline. The adapter's code for a child `nextRecordsUrl` is tested only
against the doc-based fake; no real org has exercised it yet.

**Weekly CI live job switched on.** The maintainer added the `SF_CLIENT_ID`,
`SF_CLIENT_SECRET` and `SF_INSTANCE_URL` repo secrets. One manual dispatch
(run 37017382036): `secrets-check` success, `live-contract` success, 43
passed; same results as above (read pass 12 of 25 calls; Tasks 1 page of
201 rows, no child `nextRecordsUrl`).

**Adapters 0.2.0 published 2026-10-02** (registry time 15:00:12 UTC, by
`pretzelslabs_org`; now `latest`). Route: `npm login` was blocked (its
email OTP never arrived), so the maintainer created a one-day granular
token (read/write on `@gtm-trust-kernel/adapters` only) on npmjs.com,
published from `packages/adapters` with a temporary `--userconfig` file
outside the repo (deleted afterwards), then revoked the token. Verified:
registry `dist.shasum` `5c6698092d30811a55f0eeebc7ff7ffa9493927f` and
`gitHead` `b8304ce` both match the pre-publish `npm pack --dry-run`.
Tagged `adapters-v0.2.0` on `b8304ce` and pushed. A clean-room install
outside the repo imports it (`minPageSize`: mock honours it, Salesforce
declares 200; contract types include `unresolvableId`).

**Trusted publishing: set up in the repo, npm side pending.** Added
`.github/workflows/publish.yml` (manual dispatch with a package input,
`adapters` or `cli`; `id-token: write`, `contents: read`; npm 11.5.1+;
`npm ci`, `npm run ci`, then `npm publish -w <package> --provenance`).
It publishes the code at the release tag and refuses if the tag is
missing, the tag's version differs, or the version is already on npm.
The release flow is in `RELEASING.md`. **npm side configured
2026-10-02:** the maintainer set Trusted Publisher on npmjs.com for both
`@gtm-trust-kernel/adapters` and `gtm-trust-kernel` (GitHub Actions,
`pretzelslab/gtm-trust-kernel`, `publish.yml`, npm publish allowed). Token
publishing stays allowed until the first successful workflow release;
after that, the maintainer may disallow tokens. The workflow has not been
dispatched yet. The CLI's next release depends on adapters `^0.2.0`, which is
on the registry.

## Checkpoint, 2026-10-01 (Phase 3b done)

**HEAD and CI.** Last code commit `df16a4f`, pushed; GitHub CI green (run
36917109263). `npm run ci`: 694 tests.

| Commit | What |
|---|---|
| `b3780e8` | Planned total split: up to N (scan, account hydration, fixed) + at least M (detailed checks) |
| `f761a2f` | Quota line split the same way; salesforce-setup.md section 6 at 5 calls per 200 deals |
| `3b4cbc0` | Salesforce contract tests: response shapes against the fake (CI) and a real org (`npm run test:live`, opt-in) |
| `29b3ec8` | `--fail-on` (opt-in) for `npm run report` and `scan --demo`; exit 2 on a listed verdict, 1 on error |
| `df16a4f` | `live-contract.yml`: weekly + manual, never on PRs, skipped until the `SF_*` secrets exist (checked: run 36917244599) |

**Decisions this round (approved):** `ContractHarness.unresolvableId`
(optional; Salesforce passes well-formed non-existent ids, the
malformed-id guard stays); capability `minPageSize` (optional, default 1;
Salesforce 200); live read-pass budget 25 API calls, provisional (12
measured); child pagination read from a hand-seeded deal
(`CONTRACT-PAGINATION` in Task Subjects), never seeded by the package.

**Live run on the dev org** (read-only): 42 passed, the pagination check
skipped (not seeded yet), read pass 12 API calls.

**Next:**
1. The maintainer seeds about 250 `CONTRACT-PAGINATION` Tasks on one deal, then
   runs `npm run test:live -w @gtm-trust-kernel/adapters`; record whether
   child pagination was observed.
2. The maintainer adds the three `SF_*` repo secrets to switch on the weekly job.
3. Adapters 0.2.0 (interface grew: `minPageSize`, `unresolvableId`); the
   user publishes.
4. Phase 4: calibrate thresholds; `untrusted_text_ratio`.

## Checkpoint, 2026-10-01 (Phase 3b, after batching)

**HEAD and CI.** Last code commit `dd1e99d` (`apiCallEstimate` matched to
the batched checks), pushed; GitHub CI green (run 36804231728).
`npm run ci`: 648 tests.

**Done this round:** detailed checks batched by id through parent-child
subqueries (`4d18beb`, `b580c62`, `752c24e`); smoke run 132 -> 12 API
calls (`2c5eb01`); `apiCallEstimate` 0 per deal, 5 per batch, planned
line labelled a minimum (`dd1e99d`). Details in the next section.

**Next, in order (rest of Phase 3b):**
1. Salesforce contract tests.
2. `--fail-on`: opt-in, default off.
3. CI for the above.

**Still open** (see the Open items list in the 2026-10-01 checkpoint below):
stage-map notice blocked on a custom Stage value in the org; live
child/outer pagination unobserved (planned opt-in live test, about 250
Tasks on one dev-org deal, then cleanup); Enhanced Notes untested on the
org; `untrusted_text_ratio` (Phase 4). Possible later optimisation: the
four subqueries in one Opportunity query.

## Status as of 2026-09-30, Phase 3b: batched detailed checks

All pushed; GitHub CI green after each commit. `npm run ci`: 646 tests.

| Commit | What |
|---|---|
| `4d18beb` | Legacy Notes read through the `Notes` parent-child subquery, batched by id; shared helper `childRowsByOpportunity`; fake gains `subqueryRows` |
| `b580c62` | Tasks and Events through the `Tasks` and `Events` subqueries (one query per relationship) |
| `752c24e` | `OpportunityHistory` through the `OpportunityHistories` subquery; the fake fails on an unregistered subquery |

Shape: `SELECT Id, (SELECT <fields> FROM <Rel> ORDER BY <as before> LIMIT
limit+1) FROM Opportunity WHERE Id IN (<= 200 ids)`. The per-deal cap and
truncation flag are exactly as with the per-deal queries; no row cap was
added. Outer and child `nextRecordsUrl` chains are followed and every page
is counted. Checked on the Developer Edition org before coding: all four
relationship names exist, return every field read, and match the flat
queries' row counts (1, 2, 2, 67 over 35 deals). Neither pagination could
be observed there (35 parents, 67 child rows at most); both are covered by
unit tests on the fake.

**Smoke run** (same org, `SF_ACTIVITY_CAPTURE` unset, then `auto`; 35
eligible, all scanned; both exit 0): **12 API calls per run, down from
132**, counted per request: 1 `ContentNote` describe, 4 scan (2 counts, 1
page, 1 contact-role batch), 7 detailed checks (1 each of the `Notes`,
`Tasks`, `Events` and `OpportunityHistories` subqueries, account,
`ContentDocumentLink`, batched `OpportunityHistory`). Metrics match the
previous live run (28 rows; only `median_days_since_modified` moved, with
the clock): with `auto`, `stage_activity_contradiction_rate` 1.0 on 4
deals and `activity_capture_rate` 0 of 13. No record text in any output.

**`apiCallEstimate` reconciled** (approved): `perSampledOpportunity: 0`,
`perChildRecordBatch: 5` (the 4 subqueries and `ContentDocumentLink`).
The `ContentNote` read is sent only for a batch with linked Enhanced Notes,
so it is left out, like extra pages; the planned detailed-check line now
says "at least ..., a minimum that excludes extra result pages". Against
the smoke run (35 deals): `perRun` 4 (`ContentNote` describe, 2 counts,
org-wide `OpportunityHistory`) + 1 listing page + 1 contact-role batch
(`perScanPage`) + 1 account (account hydration) + 5 (1 batch) = 12, the
measured total. A unit test checks the estimate against the fake's
`apiCallsConsumed` for 35 and 201 deals.

**Open:**
- Possible later optimisation: Tasks and Events (or all four
  relationships) as subqueries of one Opportunity query, 1 call per batch
  instead of 4. The dev org accepted all four in one query. Not done in
  this phase.

## Checkpoint, 2026-10-01

**HEAD and CI.** The last code commit is `fad556f` (new-deal exclusion
for `stage_activity_contradiction_rate`), pushed; GitHub CI green (run
36797045568, `verify` success, `live-contract` skipped). Everything is
pushed; this checkpoint is the only commit after it. `npm run ci`: 633 tests.

**Done since the last checkpoint:** seed top-up (`bd70608`), D6 Task kind
from `TaskSubtype` (`643dbd3`), smoke docs (`6876415`), D7 closed as org
configuration (`99f189d`), 7-day new-deal exclusion (`fad556f`).

**Smoke baseline** (Developer Edition org, `SF_ACTIVITY_CAPTURE=auto`, 35
eligible deals, all scanned): 132 API calls per run;
`stage_activity_contradiction_rate` 1.0 on 4 deals (the 4 signup-sample
late-stage deals have no activity; SEED-Proposal deal is excluded as
new); `activity_capture_rate` 0 of 13.

**No D8.** A not-applicable result (no value) from
`stage_activity_contradiction_rate` was traced through every consumer
and each handles it: the row keeps `value: null` and `tier: null`
(`src/report/buildReport.ts:383`, no reading is recorded); the tables
show "—" and "N/A" (`src/report/render.ts:33`, `:21`); the JSON writes
`null`; the narrative input passes `null` and grounding skips it
(`src/report/narrativeGrounding.ts:132`); the status count card counts it
(`src/report/render.ts:65`). The metric gates no capability
(`src/rubric.ts:603-660`), so no verdict, plain-report entry or overall
result reads it. An absent gate reading would be Blocked
(`src/rubric.ts:767-783`), which is the documented rule, but it doesn't
apply here.

**Open items:**
1. Enhanced Notes (`ContentNote`): not exposed to the Run As user on the
   test org (org configuration, D7 closed). The 255 preview cap, the
   Content endpoint and the SNOTE filter with data stay untested.
2. Stage-map notice: add a custom Stage value to the org and set
   `SEED_CUSTOM_STAGE` in `.env`, then `scripts/seed-dev-org.mjs
   --top-up --apply --allow-no-enhanced` and a smoke run with and
   without a stage map. Rechecked 2026-09-30: still blocked;
   `SEED_CUSTOM_STAGE` is unset and the org's Stage picklist has only the
   10 standard values (all active).
3. `untrusted_text_ratio` treats all Tasks and Events as external and may
   over-block on activity-heavy orgs: Phase 4 (see the open design
   question below).
4. Then Phase 3b, as in the earlier checkpoints.
5. If stage_activity_contradiction_rate becomes a capability gate, null ->
   Blocked (src/rubric.ts:767-783). Intended; confirm before gating.
6. Child/outer pagination not yet observed on real Salesforce. Plan:
   opt-in live test seeding ~250 Tasks on one dev-org deal, then cleanup.

## Status as of 2026-09-30, top-up smoke run

`npm run ci` green after each commit; not pushed yet.

| Commit | What |
|---|---|
| `bd70608` | Seed script: SEED-Earlier meeting (Event, 5 days ago, created after the 2-days-ago Event) and SEED-Logged call (Task, `TaskSubtype` Call, 4 days ago) |
| `643dbd3` | D6 fix: the Task query reads `TaskSubtype`; Call maps to `call`, Email to `email`, anything else to `other`. Every Task was `other` before. No metric reads `Activity.kind` |

`--top-up --apply --allow-no-enhanced` created the two records (Event
`<event-id-1>`, Task `<task-id-1>`). Both runs
(`SF_ACTIVITY_CAPTURE` unset, then `auto`) exit 0 with 132 API calls each,
counted per request: 1 `ContentNote` describe (404), 4 scan (2 counts, 1
page, 1 contact-role batch), 127 detailed checks (35 each of legacy Note,
Task, Event; 19 per-deal `OpportunityHistory`; 1 each of account,
`ContentDocumentLink`, batched `OpportunityHistory`).
Eligible 35, all scanned. No record text in any output.

**Confirmed:** Event ordering across 2 Events (the Event query returns
them by `ActivityDateTime`, not creation order, and the adapter merges
them with Tasks in date order); `TaskSubtype` is queryable on a live org
and the logged call is read as `call`, the older Task as `other`.

**Deferred**, with the reason:

- TextPreview 255 cap, `ContentNote` Content endpoint, SNOTE filter with
  data: `ContentNote` isn't available to the Run As user (System
  Administrator). The describe is still 404 after Notes Settings was
  saved, and `ContentNote` is missing from `GET /sobjects` at v62.0 while
  `ContentDocument`, `ContentDocumentLink` and `Note` are listed.
  **D7 (the 404 as a path or API version bug in the probe) is closed,
  not a defect:** the object is missing from the user's own object list
  at the same version, so this is the org's configuration, not the
  request. The `sf sobject describe` cross-check was skipped.
- Stage-map notice: no custom Stage value in the org yet
  (`SEED_CUSTOM_STAGE` unset).

**Open design question:** `untrusted_text_ratio` treats all Tasks and
Events as external, so it may over-block on activity-heavy orgs; revisit
in Phase 4. On this run it was 0.8 (4 of 5 text items: the legacy note is
user-authored, the 2 Tasks and 2 Events count as external). `TaskSubtype`
(now read, `643dbd3`) is one possible signal for logged calls.

## Status as of 2026-09-30, Developer Edition smoke run

Run against the org in `.env`, which held only the sample data Salesforce
creates at signup (31 opportunities, 13 open and 18 Closed Won, all
created at the same moment on 2026-09-18, with 62 `OpportunityHistory`
rows). The hand seeding from `salesforce-setup.md` section 5 was not in
this org, so the child-record paths ran against empty objects. Two runs,
`SF_ACTIVITY_CAPTURE` unset then `auto`; both exit 0, no errors.

| Commit | What |
|---|---|
| `8a861cb` | The printed plan counts every call (`AdapterCapabilities.apiCallEstimate`); it said 26 calls, 0.2%, for a run that made 118 |
| `7ed9a9f` | Plain report: a blocked use case names the dimensions whose gates are blocked, not a fixed cause |
| `53d142a` | `CrmAdapter.probe()`, ContentNote describe once per run; unreadable Enhanced Notes make the six note metrics not measured with a hint, never a failed run |

**Live-org questions, answered:**

| Question | Result | Evidence |
|---|---|---|
| Token URL on My Domain | Confirmed | Client credentials token request to `{My Domain}/services/oauth2/token` succeeds |
| `COUNT()` responses | Confirmed | 13 open + 18 closed in window = 31 eligible; an independent `SELECT COUNT() FROM Opportunity` gives 31; `closed_deal_count_12m` 18 |
| Daily API limit 15,000 | Confirmed | `/limits` `DailyApiRequests.Max` 15000 |
| Sample data at signup | Confirmed | 31 opportunities as above |
| SNOTE link filter | Partly | The query is accepted (HTTP 200); no Enhanced Notes existed, so the filtering itself is untested |
| Event `ActivityDateTime` ordering | Partly | 31 Event queries accepted; no Events existed, so the order is untested |
| 255 preview cap, full-text endpoint | Untested | `ContentNote` not queryable for the Run As user (describe 404 `NOT_FOUND`, SOQL `INVALID_TYPE`), still after Notes were enabled and with a fresh token; profile access to Notes is the next thing to check |
| Stage-map notice | Untested | No custom stage in the org; the notice correctly didn't show (31 mapped, 0 unmapped) |
| API calls per run | Measured | 118, counted per request: 4 scan (2 counts, 1 page, 1 contact-role batch) and 114 detailed checks (31 each of legacy Note, Task, Event; 19 `OpportunityHistory`; 1 each of account, `ContentDocumentLink`, contact role). About 4 per sampled deal, in line with the estimate. `/limits` `Remaining` lags by minutes and can't measure a single run |

No record names, websites or Salesforce stage labels in any output. The
instance hostname appears once per report, in `orgDescription`, as
documented (narrative-design.md decision 11 keeps it out of the prompt).

**Stage history on a new org.** `OpportunityHistory` starts at signup and
can't be backdated, so `stage_history_months` is 0 on a new org and stays
below its 6-month degraded threshold for 6 months, keeping pipeline risk
alerts Blocked (it gates only that capability; `win_rate_dispersion` also
needs history). Expected, not a defect. Phase 4 needs fixture-based
history tests or an older org to exercise these gates on live data.

**Seeded re-run (same day).** `scripts/seed-dev-org.mjs --apply
--allow-no-enhanced` added 4 deals (3 open, 1 Closed Lost), a contact,
a contact role, a legacy Note, a Task and an Event; Enhanced Notes were
skipped (`ContentNote` still not queryable, with a System Administrator
Run As user, so Notes are likely not enabled or not saved). Both runs
exit 0, 132 API calls each. Confirmed: contact role read
(`contact_linkage_rate` 1/16), legacy Note read (`note_coverage_rate`
1/16, 51 characters), Task and Event read with the Event's time from
`ActivityDateTime`, stage history rows for the stage change
(prospecting then discovery). Eligible 35 = 16 open + 19 closed. No
seeded or sample record text in any output. Still untested: the
TextPreview 255 cap, the ContentNote Content endpoint, the SNOTE filter
with data, Event ordering across several Events, the stage-map notice
(needs `SEED_CUSTOM_STAGE`).

**Next:** enable and save Notes, add the custom Stage value, run
`scripts/seed-dev-org.mjs --top-up --apply` with `SEED_CUSTOM_STAGE`
set, then re-run the smoke test for the rows still untested.

## Status as of 2026-09-30, later (pending decisions resolved)

All pushed; `npm run ci` green after each commit.

| Commit | What |
|---|---|
| `fd5d9e5` | Stage-map hint (`AdapterCapabilities.stageMapHint`, Salesforce names `SF_STAGE_MAP_PATH`) shown once, only when the sample has an unmapped stage; never a stage label |
| `c7e0dc3` | `report`/`narrative:smoke` run `tsx --conditions=source` (no stale adapter `dist/`); `scriptResolution.test.ts`; CI runs the report with nothing built |
| sampling commit (after `c7e0dc3`) | Two-tier sampling, below |

**Two-tier sampling (decided 2026-09-30).** The scan reads every eligible
deal up to 5,000; list-field metrics (`SCAN_TIER_METRICS` in
`buildReport.ts`) run over all of it, population-weighted. Detailed checks
run over a seeded, uniform, stratified sample drawn from the whole scan,
20 per stratum by default (`--hydrate-per-stratum`). `--quick` stops the
scan once every stratum's sample is full (off by default). The report
always states both sizes and the seed, and shows the unread notice
whenever eligible deals went unread. `closed_deal_count_12m` reads the
adapter's population count (`SELECT COUNT()`), not the rows, so it is
exact when the budget is hit; its 40/20 thresholds are kept as real counts
and marked provisional ("calibrate in Phase 4") in `rubric.ts`'s rationale
and `metric-definitions.md`. The adapter contract gained a check that the
count doesn't depend on how much of the listing is read. Fixture values
that moved: `volume` `closed_deal_count_12m` 40 to 60 (viable either way)
and `volume` `stage_mapping_coverage` sample size 115 to 135 (value 1.0
unchanged); no verdict changed.

**Estimated Salesforce API calls per run at 5,000 eligible deals:** scan
tier about 52 (2 counts, 25 list pages of 200, 25 contact-role batches);
detailed checks at 20 per stratum (140 deals) about 565, plus up to 200
Enhanced Note full-text fetches.

**Logged for Phase 3b:** batch the detailed-check queries by id, 200 ids
per query (legacy Notes, Tasks, Events, OpportunityHistory are one query
per deal today), cutting about 565 calls to about 40. A prerequisite for a
future `--deep` mode (detailed checks over more of the scan). Also:
`CoverageSample.closedWonUnderfilled`/`closedLostUnderfilled` no longer
feed any metric; remove them or put them in the report.

## Status as of 2026-09-30 (Phase 3a: Salesforce adapter fixes)

From the product gap audit (kept outside the repo). All on master, not
pushed at the time of writing; `npm run ci` green after each commit.

| Commit | What |
|---|---|
| `7111b08` | "Not measured" verdict (tool can't see the data) vs blocked (data missing); bool gates below target are blocked |
| `1d24255` | D5 with no second source connected is blocked (missing data), not "not measured"; `MetricRow.notMeasured` |
| `93b63e7` | Plain-English blocked reason ignores not-measured gates |
| `6a1ceed` | In-memory Salesforce API fake and adapter unit tests |
| `d0de47b` | Contact roles loaded in the Salesforce listing (contact_linkage_rate was always 0) |
| `c004bea` | `SF_ACTIVITY_CAPTURE` (declared, not detected); adapter setting hints in the plain report |
| `8e1ff75` | Enhanced Notes (ContentNote) and Events read; note length floor past the full-text budget |
| `b49a566` | Sample population listed newest created first and counted; report says when older open deals were excluded |
| `6635956` | Custom stage map file (`SF_STAGE_MAP_PATH`); unmapped history rows skipped by win_rate_dispersion |

Decisions (2026-09-30): definitions in `docs/metric-definitions.md`
("Blocked vs Not measured", "Sample population and order", D1, D3, D5,
D6, D7 notes). The adapters package's public interface changed
(`listOpportunitiesForSample`, `countOpportunitiesForSample`,
`settingHints`, `Note.bodyTruncated`, `StageHistoryEntry.toStageConfidence`),
so its next release is 0.2.0.

**To verify on the Developer Edition smoke run (unverified today):**
the `ContentDocumentLink ... ContentDocument.FileType = 'SNOTE'` filter;
`ContentNote.TextPreview`'s length cap (assumed 255,
`ENHANCED_NOTE_PREVIEW_CAP`); the `sobjects/ContentNote/{id}/Content`
endpoint and its HTML; `SELECT COUNT()` responses; the Event
`ActivityDateTime` ordering; that activity capture can't be detected (not
chased if the org has no activity capture).

**Decided later on 2026-09-30:** the early stop once every stratum is
full is now `--quick` only (off by default); see "Two-tier sampling" below.

**Running the report from source:** `npm run report` (and
`narrative:smoke`) run `tsx --conditions=source`, so
`@gtm-trust-kernel/adapters` resolves to its `src/`, never a stale
`dist/`; no build step first. The published `gtm-trust-kernel` bin still
runs `dist/cli.js` under plain node and resolves adapters to `dist/`.
`test/scriptResolution.test.ts` checks both, and CI runs the report with
no build, so a fallback to `dist/` fails there.

## Status as of 2026-09-26

**Zero deferred metrics.** All seven dimensions (D1–D7) are fully implemented
— the three that were still open as of 2026-09-21
(`median_next_step_age_days`, `close_date_history_enabled`,
`win_rate_dispersion`) shipped this round via the bundled
adapter-contract change (`getStageHistoryByOpportunity`/`nextStepHistory`/
`closeDateHistory`, `450e76c`/`a8eab9c`), then the three metric commits
(`c7f32b9`, `a6f6d96`, `3887860`). `buildReport.test.ts`'s deferral test now
asserts the deferred set is empty.

| Metric group | State | Commit |
|---|---|---|
| D1 coverage, original 6 (`close_date_fill_rate`, `amount_fill_rate`, `next_step_fill_rate`, `activity_capture_rate`, `contact_linkage_rate`, `note_coverage_rate`) | Done, tested | `5134989` |
| D1 `owner_id_fill_rate` | Done, tested. **Report-only** — not wired into any `CapabilitySpec`'s gates | this round, see git log |
| D2 `median_days_since_modified` | Done, tested | `ee2edf9` |
| D2 `past_due_close_date_rate` | Done, tested | `ee2edf9` |
| D2 `median_next_step_age_days` | **Done, tested.** Unblocked 2026-09-26 (adapter-contract change), shipped | `a6f6d96` |
| D3 `stage_activity_contradiction_rate`, `round_amount_rate` | Done, tested | the previous round, see git log |
| D3 `stage_mapping_coverage`, `duplicate_account_rate` | **Done, tested.** D3 is now fully implemented (all 4 metrics) | this round ("D3 part 2b"), see git log |
| D4 `owner_history_enabled`, `stage_history_months` | Done, tested | this round ("D4 part 1"), see git log |
| D4 `close_date_history_enabled` | **Done, tested.** Root cause corrected (Salesforce's `OpportunityHistory` snapshots Close Date unconditionally) — statically `true` on `SalesforceAdapter` | `c7f32b9` |
| D5 part 1: `SecondSourceAdapter` contract + `MockSecondSourceAdapter` + fixtures | Done, tested. **No D5 metric code** — adapter/mock/contract-test/fixture scaffolding only | this round ("D5 part 1"), see git log |
| D5 part 2a: joinability orchestration (independent second-source sampling, hashing at ingestion, contact/account resolution) | Done, tested | the previous round ("D5 part 2a"), see git log |
| D5 part 2b: the 4 D5 metrics + `buildReportData`/`cli.ts`/`--json` wiring | **Done, tested. D5 is now fully implemented** — all 4 metrics live in the report, no longer greyed out | this round ("D5 part 2b"), see git log |
| D6 (4 metrics), D7's `closed_deal_count_12m`/`outcome_evidence_retention_rate` | **Done, tested.** Scoped and locked in `metric-definitions.md`, then implemented in 3 phases (CoverageSample plumbing, the 6 metric functions, fixture support) — all 6 live in the report, no longer greyed out | this round ("D6/D7 phase 1/2/3"), see git log |
| D7 `win_rate_dispersion` | **Done, tested.** Last of the 3-metric bundle — see "Known Gaps" for its single-real-fixture caveat | `3887860` |

`notesByOpportunity`/`activitiesByOpportunity` hydration — the gap flagged
when the visual report shipped (`note_coverage_rate`,
`activity_capture_rate`, `stage_activity_contradiction_rate` were running
over permanently-empty maps) — was fixed in the previous round. This round
additionally consumes the truncation info that fix's adapter methods
already computed but discarded: `MetricResult` gained `floor`, surfaced
as a visible badge in the report. See "Cross-package" and the new
decisions below.

D5 doc decisions are locked (`metric-definitions.md`'s D5 section rewritten, gating fixed to `not_instrumented`) and the second-source adapter design note (`packages/readiness/docs/second-source-adapter-design.md`) is locked, all open questions closed. D5 part 1 (the previous round) implemented `SecondSourceAdapter`/`SecondSourceCapabilities`/`SecondSourceRef` and friends (`packages/adapters/src/types.ts`), `MockSecondSourceAdapter` (`packages/adapters/src/mock.ts`), a shared contract suite (`packages/adapters/test/contract/secondSource.contract.ts`) run against the mock, a mock-only truncation suite (`test/mock.secondSource.test.ts`), and `healthy`/`legacy`/`fresh` second-source fixture data (`packages/readiness/src/fixtures/mockOrgs.ts`).

D5 part 2a (the previous round) added the joinability orchestration layer on top of that: independent second-source sampling (`src/secondSource/sample.ts`), SHA-256+per-run-salt hashing at the ingestion boundary (`src/secondSource/hash.ts`), and contact/account resolution (`src/secondSource/resolve.ts`).

**This round (D5 part 2b) is the payoff: D5 is fully implemented.** `src/metrics/joinability.ts` (new) has all 4 metrics as pure `(sample, config) => MetricResult` functions, exactly like every other dimension — `contactIdentityResolutionRate`, `accountResolutionRate`, `activityAttributionRate`, `temporalAnomalyRate`. `buildReportData` now takes a second `secondSourceAdapter: SecondSourceAdapter | undefined` parameter, hydrates contacts and resolves the second source only when one is provided (skips both entirely otherwise — no wasted I/O), and threads the result through a new `MetricConfig.secondSourceResolution?: SecondSourceResolution` field. `cli.ts` constructs a `MockSecondSourceAdapter` from `fixture.secondSource` when present. The old `D5_METRICS` not-implemented fallback in `buildReport.ts` is deleted — D5 rows now go through the same `IMPLEMENTED` map as everything else, gating internally on `config.secondSourceResolution` the same way `activityCaptureRate` gates on `sample.capabilities.activitySync`. No `render.ts` changes were needed: row styling is purely `status`-driven, so `ok` rows render live automatically.

Verified end to end against a real `cli.ts --fixture healthy --json` run (not just unit tests): `contact_identity_resolution_rate` 0.867 (viable), `account_resolution_rate` 0.867 (degraded), `activity_attribution_rate` 1.0 (viable), `temporal_anomaly_rate` 0.031 (degraded) — and the full JSON output contains zero raw second-source emails. See "Decisions" for the judgment calls this required and "Cross-package" for a legacy-fixture bug this surfaced.

No fault injection (`MockFaults`-equivalent) on `MockSecondSourceAdapter` — deliberately deferred (confirmed D5 part 1, not an oversight). Revisit if a D5-part-2b+ test needs to exercise a second-source failure path.

`SecondSourceCapabilities.maxSampleSizePerType` is caller-enforced by design, not adapter-enforced — `MockSecondSourceAdapter`'s `list*` methods still do not cap themselves. **Now tested** (`test/secondSource/sample.test.ts`, "pagination cap" block): `sampleSecondSource` (`src/secondSource/sample.ts`) stops paging once it hits the cap for each record type independently, even when `nextCursor` is still present — closes the gap D5 part 1 flagged as missing.

`stage_fill_rate` does not exist and never will — `Opportunity.stage` is
required/non-nullable, so there's no "missing" state to measure. See
metric-definitions.md's D1 header for the full explanation. This was the
other half of the "open question" this doc used to carry; it's resolved.

**This round (D6/D7): the 6 shippable metrics are fully implemented,
`win_rate_dispersion` deferred.** Scoped and locked into
`metric-definitions.md` first (six decisions, four doc defects fixed — see
that commit), then built in 3 phases: (1) `CoverageSample` plumbing —
`closedWonUnderfilled`/`closedLostUnderfilled` carried through from
`sample.ts`'s per-stratum `underfilled` flag, plus a new
`test/support/coverageSample.ts` (`makeCoverageSample`) replacing ~16
near-identical hand-built `CoverageSample` literals across
`test/fixtures/*.ts`, so the next new required field doesn't force another
16-file mechanical edit; (2) the metric functions themselves,
`src/metrics/textSubstrate.ts` (D6, new) and `src/metrics/labels.ts` (D7,
new); (3) fixture support — `mockOrgs.ts`'s `healthy` fixture gained real
inbound-email text and PII-pattern text (see "Decisions" below), and a new
4th fixture, `volume`, exists solely to exceed the report's default
per-stratum sample size on both closed strata, the only way to exercise
`closed_deal_count_12m`'s floor path end to end. Verified against real
`report --fixture volume --json` / `--fixture healthy --json` runs, not
just unit tests (see "Decisions"). `buildReport.ts`: all 6 wired into
`IMPLEMENTED`; `win_rate_dispersion` added to `DEFERRED_REASONS` — no
`render.ts` change needed, same as every prior dimension's rollout.

Files:
- `src/metrics/coverage.ts` — D1 (all 7 metrics, including `owner_id_fill_rate`).
- `src/metrics/freshness.ts` — D2 (two of three; see deferral below).
- `src/metrics/consistency.ts` — D3, **all 4 metrics done**: `stage_activity_contradiction_rate`, `round_amount_rate`, `stage_mapping_coverage`, `duplicate_account_rate`.
- `src/metrics/history.ts` — D4, **2 of 3 metrics done** (added this round, D4 part 1): `owner_history_enabled`, `stage_history_months`. `close_date_history_enabled` deferred, see below — not in this file.
- `src/metrics/shared.ts` — helpers used across families, including `hasQualifyingActivity` (see below), `normalizeDomain`, `DEFAULT_SHARED_PROVIDER_DENYLIST` (D3 part 2b), `wholeCalendarMonthsBetween` (D4 part 1), `applyTruncationFloor` (new this round).
- `src/metrics/types.ts` — `MetricResult`, `CoverageSample`, `MetricConfig` (gained optional `sharedProviderDenylist` in D3 part 2b; `CoverageSample` gained `stageHistoryEarliestChangedAt`/`stageHistoryHydrated` in D4 part 1, `notesTruncatedOpportunityIds`/`activitiesTruncatedOpportunityIds` in a the previous round, `contactsByRef`/`contactsHydrated`/`missingContactCount` in D5 part 2a, `closedWonUnderfilled`/`closedLostUnderfilled` this round (D6/D7 phase 1); `MetricResult` gained optional `floor` in a the previous round, docblock generalized this round since it now has two distinct causes; `MetricConfig` gained optional `secondSourceResolution` in D5 part 2b — see "Decisions").
- `src/coverageSample.ts` — builds `CoverageSample` from a `SampleResult` (`buildCoverageSample`) and hydrates it: accounts (`hydrateAccounts`), contacts (`hydrateContacts`), org-wide earliest stage-history entry (`hydrateStageHistory`), and per-opportunity notes/activities (`hydrateNotes`, `hydrateActivities`) — the latter two also carry forward each `GetChildRecordsResult`'s `truncatedOpportunityIds`, unioned across chunks; see decisions below. `buildCoverageSample` also now carries `closedWonUnderfilled`/`closedLostUnderfilled` forward from each closed stratum's `StratumSampleResult.underfilled` (this round, D6/D7 phase 1) — previously discarded when flattening into `closedOpportunities`.
- `src/secondSource/hash.ts`, `sample.ts`, `resolve.ts` (D5 part 2a); `sample.ts` gained `contactsTruncated`/`accountsTruncated` and `resolve.ts` gained `SecondSourceResolution.capabilities` this round (D5 part 2b — see "Decisions").
- `src/metrics/joinability.ts` (new, D5 part 2b) — all 4 D5 metrics: `contactIdentityResolutionRate`, `accountResolutionRate`, `activityAttributionRate`, `temporalAnomalyRate`, plus the shared `candidateOpportunities` join helper the latter two use.
- `src/metrics/textSubstrate.ts` (new, this round) — all 4 D6 metrics: `substantiveNoteRate`, `medianNoteLengthChars`, `piiDensity`, `untrustedTextRatio`. Pools `notesByOpportunity`/`activitiesByOpportunity` (already hydrated for open+closed) directly — no new hydration step.
- `src/metrics/labels.ts` (new, this round) — D7's 2 shippable metrics: `closedDealCountTwelveMonths` (floor on either closed stratum's reservoir filling), `outcomeEvidenceRetentionRate` (deliberately no floor — see "Decisions"). `win_rate_dispersion` is not in this file — deferred, see below.
- `src/metrics/shared.ts` also gained `luhnValid`/`detectPii` this round — the only place `pii_density`'s regex patterns are checked (see "Decisions" for the exact patterns locked).
- `test/fixtures/*.ts`, `test/metrics/*.test.ts` — one golden-fixture file per metric, one test file per metric family. `test/metrics/shared.test.ts` is the exception (added D3 part 2b) — it tests `normalizeDomain`/`wholeCalendarMonthsBetween`/`applyTruncationFloor` directly since those are helpers, not metrics, and have no fixture file of their own. `test/fixtures/joinability.ts` (new, D5 part 2b) is a second, deliberate exception: one shared fixture-builder file for all 4 D5 metrics rather than 4 separate ones — D5 fixtures need both a `CoverageSample` and a `SecondSourceResolution` built together, and that boilerplate wasn't worth duplicating 4x.
- `test/support/coverageSample.ts` (new, this round) — `makeCoverageSample`/`DEFAULT_TEST_CAPABILITIES`, a shared builder every `test/fixtures/*.ts` file (and two hand-built literals in `test/secondSource/resolve.test.ts`) now delegates to, instead of each hand-rolling its own full `CoverageSample` object literal. Added specifically so `closedWonUnderfilled`/`closedLostUnderfilled` (below) didn't need a ~16-file mechanical edit — the next new required `CoverageSample` field won't either.
- `test/coverageSample.test.ts` — builder + hydration tests (not per-metric, so it doesn't follow the `test/fixtures/` + `test/metrics/` split above). Gained `hydrateNotes`/`hydrateActivities` describe blocks in the previous round, plus an integration-style block proving the `activitySync` capability gate survives real hydration.
- `src/report/buildReport.ts`/`render.ts` — `buildReportData` calls `hydrateNotes`/`hydrateActivities` as part of its orchestration (caveat-note logic removed a the previous round, since these 3 metrics now compute over real data); `render.ts` shows a visible "FLOOR" badge (plus a `≥` value prefix) when a row's `floor` is true, in both the single-report table and the `--all` comparison matrix. D5 part 2b: `buildReportData` gained a `secondSourceAdapter` parameter and now conditionally hydrates contacts/resolves the second source (see "Decisions"); the 4 D5 metrics joined `IMPLEMENTED`; the `D5_METRICS` not-implemented fallback was deleted. This round (D6/D7): the 6 shippable metrics joined `IMPLEMENTED`; `win_rate_dispersion` added to `DEFERRED_REASONS`, alongside the two existing D2/D4 entries. `render.ts` untouched both times — no changes needed either time.
- `src/report/cli.ts` — `buildOne` constructs a `MockSecondSourceAdapter` from `fixture.secondSource` when present, passes it to `buildReportData` (D5 part 2b).
- `src/fixtures/mockOrgs.ts` — `healthy`'s `opp-0` seeds 205 notes and 205 activities (over the 200 default per-opportunity cap), so the report's floor badge has something real to show, not just unit-test fixtures. Also carries an optional `MockOrgFixture.secondSource` field (`{ capabilities, data }`, mirroring `capabilities`/`data`'s existing shape — not a pre-built adapter, so a future caller constructs `MockSecondSourceAdapter` the same way `cli.ts` already constructs `MockAdapter`): `healthy` gets good overlap (13 of 15 accounts/contacts resolve), `legacy` gets poor overlap (1 of 6, `hasActivities: false`), `fresh` gets no second source at all (`secondSource` omitted — the actual D5 gate-off case, layered onto `fresh`'s existing "newly onboarded" framing rather than a 4th fixture name). D5 part 2b found and fixed a real bug in this data: `legacy`'s opportunity `contactRefs` were keyed by `con-${n % accounts.length}`, and the `n % 3 === 0` condition gating whether an opportunity got a contact link meant `n % 6` (accounts.length is 6) always landed on `con-0` or `con-3` — the exact two contacts deliberately seeded with no email. Fixed by shifting to `con-${(n + 1) % accounts.length}` (same 1-in-3 linkage frequency, spread across contacts that do have an email).
  This round (D6/D7 phase 3): `makeNote` gained an optional `tier` param (default `UserAuthored`) and `makeActivity` gained an optional options object (`kind`/`direction`/`subject`/`body`/`tier`) — both additive, every pre-existing call site unchanged. `healthy` seeds 3 inbound-email activities (`ExternallySourced`) for `untrusted_text_ratio` and 4 notes covering `pii_density`'s 3 positive patterns plus 1 deliberate negative case (see "Decisions"). New 4th fixture, **`volume`** (`FixtureName`/`FIXTURE_NAMES`/`MOCK_ORG_FIXTURES` all updated): ordinary D1-D5 hygiene, 30 closed_won + 30 closed_lost — the only fixture whose closed-stratum counts exceed `buildReportData`'s default `perStratumSampleSize` (20), needed to exercise `closed_deal_count_12m`'s floor path end to end (`report --fixture volume --json` confirmed `value: 40, floor: true` — see "Decisions").

Cross-package: `packages/adapters` gained `CrmAdapter.getAccounts(refs)`
(D3 part 2a) and `getNotesByOpportunity(oppRefs)` /
`getActivitiesByOpportunity(oppRefs)` (in the previous round, `src/types.ts`,
`src/mock.ts`, plus coverage in `test/contract/adapter.contract.ts` and a
mock-only truncation suite, `test/mock.childRecords.test.ts`) — the same
kind of cross-package addition D1's `activitySync`/`contactLinks` were.
`AdapterCapabilities` gained 3 fields in the previous round: `childRecordBatchLimit`
(advisory ref-batch limit, shared by both new methods, same contract as
`accountBatchLimit`), `notesPerOpportunityLimit`, `activitiesPerOpportunityLimit`
(advisory per-opportunity truncation caps — the mock DOES enforce these
two, reporting a capped opportunity in `GetChildRecordsResult.truncatedOpportunityIds`,
now actually consumed downstream as of this round).

Cross-package, D5 part 2a: `CrmAdapter.getContactsByRef(refs)` added
(`packages/adapters/src/types.ts`, `src/mock.ts`) — same reason `getAccounts`
was added in D3 part 2a: `listContacts` has no ref filter, only a
since-window stream, and hydrating a bounded sample's contacts through it
would mean scanning the whole table. Not something the D5-part-2a plan
originally listed — found while grounding the plan (no CRM contact
hydration path existed at all; `contact_identity_resolution_rate` needs
CRM-side contact emails to hash), confirmed with the maintainer before writing.
`AdapterCapabilities.contactBatchLimit` (new field, default 200) is
advisory-only, same contract as `accountBatchLimit` — kept as its own
field rather than reusing `accountBatchLimit`, same reasoning
`childRecordBatchLimit` got its own field (different ref type, not a
different limit value). `MockFaults.failGetContactsOnCall` added,
mirroring `failGetAccountsOnCall`. Contract-suite coverage added to
`adapter.contract.ts`'s existing shared suite ("batch contact read"),
`ContractHarness` gained `knownContactId`.

`packages/readiness`: `coverageSample.ts` gained `hydrateContacts`,
identical shape to `hydrateAccounts` — derives the distinct contact-ref
set from `sample.openOpportunities`/`closedOpportunities`'s
`contactLinks` (not an independent contact sample), chunks at
`capabilities().contactBatchLimit`, same all-or-nothing chunk-failure
contract. `CoverageSample` gained `contactsByRef`/`contactsHydrated`/
`missingContactCount` (`metrics/types.ts`), same "empty and meaningless
until hydrated" convention as `accountsByRef`/`accountsHydrated`. This
required touching every existing golden-fixture file under
`test/fixtures/*.ts` plus `test/coverageSample.test.ts` and
`src/fixtures/mockOrgs.ts` (17 files) to add the two new required fields
to their hand-built `AdapterCapabilities`/`CoverageSample` object
literals — mechanical, no fixture's existing scenario/expected-value
changed.

`src/secondSource/` (new package-internal module, D5 part 2a):
- `hash.ts` — `generateRunSalt()` (`crypto.randomBytes`, real randomness
  — deliberately NOT `sample.ts`'s deterministic mulberry32/xfnv1a
  stratified-sampling seed, which would defeat "salt differs across
  runs") and `hashEmail(raw, salt)` (`crypto.createHash('sha256')`, same
  idiom `packages/kernel/src/audit/ledger.ts` already uses for the audit
  ledger — no new dependency).
- `sample.ts` — `sampleSecondSource(adapter, salt)`: independently pages
  `listContacts`/`listAccounts`/`listActivities`, each capped at
  `capabilities().maxSampleSizePerType` (enforced here, in orchestration
  — the adapter itself doesn't, see D5 part 1). **Hashing/normalizing
  happens here, per-page, as each record arrives** — this round's one
  change to the plan the maintainer approved before implementation: emails are
  hashed and domains normalized immediately on receipt, never carried
  raw into the returned `SecondSourceSampleResult`. `HashedContact`
  (`emailHash: string | null`) and `NormalizedAccount`
  (`normalizedDomain: string | null`) replace the adapter's raw
  `SecondSourceContact`/`SecondSourceAccount` shapes in the result;
  `SecondSourceActivity` passes through unmodified (no PII field exists
  on that type). Does not pre-check `has*` capability flags before
  calling `list*` — same precedent as `hydrateStageHistory` trusting the
  adapter's own empty-not-throw contract.
- `resolve.ts` — `resolveSecondSource(sample, adapter)`: the actual
  matching step. Throws if `sample.contactsHydrated`/`accountsHydrated`
  is false (an orchestration precondition violation, not a metric's
  gate-off — deliberately not `not_instrumented`, since this isn't a
  metric and there's no graceful degradation to fall back to; a caller
  that hasn't hydrated first has a bug). Generates one salt via
  `generateRunSalt()`, calls `sampleSecondSource` with it, then hashes
  every CRM contact's email (`sample.contactsByRef`) with the *same*
  salt and normalizes every CRM account's domain
  (`sample.accountsByRef`) with the existing `normalizeDomain` — same
  salt across both sides is what makes the hashes comparable. Returns
  `contactMatches`/`accountMatches`: `ReadonlyMap<string /* CRM ref.id
  */, readonly SecondSourceRef[]>` — refs only, never a merged record.
  See "Decisions" for the matching-count semantics.

`npm run ci` green at checkpoint (D5 part 2b, this round): adapters 59 (unchanged this round), kernel 22 (unchanged), readiness 266 (231 at D5-part-2a checkpoint + 29 `joinability.test.ts` + 4 new `sample.test.ts` truncated-flag tests + 2 new `resolve.test.ts` capabilities tests).

Cross-package, D5 part 1: `packages/adapters` gained a wholly separate
`SecondSourceAdapter` interface (`src/types.ts`) — `SecondSourceRef`
(not `RecordRef`: `RecordRef.crm` is typed `CrmVendor`, a closed CRM
union that doesn't fit a non-CRM source), `SecondSourceCapabilities`
(per-record-type `hasContacts`/`hasAccounts`/`hasActivities` flags, plus
`refBatchLimit`/`activitiesPerRefLimit`/`maxSampleSizePerType`),
`SecondSourceContact`/`Account`/`Activity`, `GetSecondSourceRecordsResult<T>`,
`listContacts`/`listAccounts`/`listActivities` (since-window + cursor,
same shape as `CrmAdapter`'s `list*`) and `getContactsByRef`/
`getAccountsByRef`/`getActivitiesByRef` (by-ref batch reads, the last one
with enforced keep-newest/drop-oldest truncation, same contract as
`getActivitiesByOpportunity`). `MockSecondSourceAdapter` (`src/mock.ts`)
is the only implementation; no fault injection (see above). Package
exports gained `./test/contract/secondSource.contract.js`
(`package.json`). `test/fixtures.ts` gained `makeSecondSourceOrgData`/
`makeMockSecondSourceAdapter` plus exported `ORG`/`SECOND_SOURCE`
constants (previously `ORG` was file-private) so the contract-wiring test
can build matching refs without duplicating the literal.

Cross-package, D3 part 2b: `tldts` (`7.4.13`, exact-pinned) added as a
`packages/readiness` dependency — the only domain-normalization library in
the tree, used solely by `normalizeDomain`.

---

## Decisions and conventions established so far

These are not written down anywhere else — re-derive them from the commits
above if this doc ever drifts, but treat this list as authoritative for
*why*, not just *what*.

- **Every metric is `(sample: CoverageSample, config: MetricConfig) => MetricResult`.** Pure function, no exceptions. `CoverageSample` is reused across D1 and D2 even where a metric doesn't need all of its fields (e.g. D2's two metrics ignore `notesByOpportunity`/`activitiesByOpportunity`) — a narrower per-family sample type was considered and deliberately rejected to avoid type proliferation for no behavioral gain.
- **Capability gate-off → `not_instrumented`, never a computed score.** Established for `activity_capture_rate` (gated on `AdapterCapabilities.activitySync`). Confirmed this round for `stage_history_months` (D4), which is gated the same way. **Did not transfer to `owner_history_enabled` (D4)** — it's a pure capability-matrix *read*, not a rate computed *from* a capability gate, so there's no gate to fail: it always returns `'ok'` with `value: 1` or `value: 0`. The distinction: a gated metric needs the capability to compute something else; a capability-check metric's answer *is* the capability value, true or false either way.
- **`activity_capture_rate` qualifying-activity definition** (metric-definitions.md D1, negotiated over several rounds — do not re-derive from first principles): `occurredAt` within `[asOf - 30d, asOf]` inclusive on both ends, and not before the opportunity's own `createdAt`. No completion-status filter (the model has no such field). No `ActivityKind` restriction — every kind qualifies, including `'other'`, because there is no separate `Task` representation in the canonical model.
- **`activity_capture_rate` denominator exclusion:** opportunities created within the trailing **7 days** of `asOf` are excluded from the denominator entirely (not just failed) — they haven't had time to accrue activity. This was originally written as 30 days in the doc; the doc was wrong, not the code — corrected in the D1 commit.
- **Filtered-sample `sampleSize` convention:** when a metric's real denominator is a filtered subset of the raw sample (not the full `openOpportunities` list), `sampleSize` in the `MetricResult` reports the *filtered* count, not the raw sample size. Established by `activity_capture_rate` (denominator = eligible opportunities after the 7-day exclusion) and carried into `past_due_close_date_rate` (denominator = opportunities with non-null `closeDate`).
- **Empty-denominator handling is `not_applicable`, with a note describing *why* it's empty**, not a generic "no data" string — `rateOverOpportunities` in `shared.ts` takes an optional `emptyNote` so a metric can distinguish "no open opportunities in sample" from a more specific cause (e.g. `past_due_close_date_rate` distinguishes that from "no open opportunities with a non-null close date in sample" when the raw sample is non-empty but every close date is null).
- **`amount_fill_rate`:** `amount === 0` counts as unfilled, same as `null` — not treated as "filled with a zero value."
- **`next_step_fill_rate`:** whitespace-only or single-character values (`"-"`, `"."`) count as unfilled — `str.trim().length > 1`.
- **`note_coverage_rate`:** presence only, no length/content judgment — that's `substantive_note_rate`'s job (D6), don't conflate them.
- **`past_due_close_date_rate`:** past-due is `closeDate < asOf`, strict — exactly-`asOf` is not past-due (mirrors `close_date_fill_rate`'s existing exactly-`asOf`-counts-as-filled edge case). Null `closeDate` excluded from both numerator and denominator (that gap belongs to `close_date_fill_rate`, don't double-penalize it).
- **`owner_id_fill_rate`:** empty-string and whitespace-only `ownerId` count as unfilled, same as `undefined` — `(ownerId?.trim().length ?? 0) > 0`, not a bare non-null check (same shape as `next_step_fill_rate`'s edge case, different field). Deliberately **not** added to any `CapabilitySpec.gates` in `rubric.ts` — report-only for now. If a capability should eventually gate on it, that's a separate decision, not implied by this metric existing.
- **`shared.ts`** (`src/metrics/shared.ts`) holds `rateOverOpportunities` (the share-of-denominator-with-a-predicate pattern used by most D1 metrics and by `past_due_close_date_rate`), `median()`, and `DAY_MS`. Originally lived only in `coverage.ts`; extracted when D2 needed the same shape. `coverage.ts`'s behavior/output did not change in that extraction — confirm this stays true if you touch either file.
- **Canonical model additions made to support D1** (not just Phase C internals — these are cross-package changes, already committed in `5134989`): `AdapterCapabilities.activitySync: boolean` (`packages/adapters/src/types.ts`), and `OpportunityContactLink` + `Opportunity.contactLinks: readonly OpportunityContactLink[]` (`packages/adapters/src/model/canonical.ts`). Both went through full interface review before being written — see git history on those files if the rationale is needed again.
- **`stage_activity_contradiction_rate`:** the qualifying-activity predicate is imported, not copied, from `activity_capture_rate` — extracted into `hasQualifyingActivity` (`shared.ts`), parameterized on window start/`asOf` so each caller supplies its own window length. This metric's window is **21 days**, not `activity_capture_rate`'s 30 — a late-stage deal implies more frequent expected touchpoints. "Late-stage" = `CANONICAL_STAGE_ORDER.slice(-2)` (today: `proposal`, `negotiation`), derived rather than hardcoded so it tracks the canonical ladder if it changes. Gated on `AdapterCapabilities.activitySync`, same as `activity_capture_rate` (same underlying activity data) — `not_instrumented` with the same note text when the gate is off.
- **`round_amount_rate`:** denominator excludes null and zero amount, mirroring `amount_fill_rate`'s zero-exclusion and `past_due_close_date_rate`'s null-exclusion pattern — amount = 0 is already counted as unfilled by `amount_fill_rate`, not double-counted here. **Negative amounts are left in the denominator** and evaluated by the same `% 1000 === 0` rule as any other amount (e.g. -5000 counts as round) — this is an **open question for v0.2**, not resolved this round; flag it if negative amounts turn out to be common enough to matter (they generally shouldn't occur in a real CRM, but nothing currently rejects them upstream).
- **Excluded-count reporting (`round_amount_rate`, and now `stage_mapping_coverage`):** `MetricResult` has no dedicated field for "count excluded from the denominator" (or, for `stage_mapping_coverage`, the mapped/inferred/unmapped split), so both surface it via `note` on the `'ok'` path, built by calling `rateOverOpportunities` and then overwriting `note`. **This is now the second use of the pattern** (D3 part 2b, this round) — per the original tech-debt call: **a third metric needing this should stop reusing `note` and add a structured field (`excludedCount` or similar) to `MetricResult` instead.** `duplicate_account_rate`'s note (below) is related but heavier — it packs five distinct counts into one string — and is itself a candidate for that structured field if a third "plain" excluded-count case doesn't show up first.
- **`CrmAdapter.getAccounts(refs)`** (D3 part 2a, `packages/adapters`): added because `listAccounts` has no ref filter — only a since-window, cursor-paginated stream — and using it to hydrate accounts for an already-sampled set of opportunities would mean paging the whole account table regardless of sample size, in tension with the scope doc's "never full-scan a production org" rule. `AdapterCapabilities.accountBatchLimit` (default 200 in the mock, matching Salesforce SOQL `IN` practice) is **advisory only** — the adapter does not enforce or truncate at it; chunking to it is the caller's (`hydrateAccounts`'s) job. Missing refs are absent from the result, never thrown; a ref repeated in one request collapses to one result entry; results are sorted by `ref.id`, independent of backend order. `MockFaults.failGetAccountsOnCall` is a separate fault hook from the existing `listCalls`-based `failListOnCall` — `getAccounts` is a batch read, not a list method, and isn't wired into the `listCalls` counter.
- **`buildCoverageSample`/`hydrateAccounts` split** (`src/coverageSample.ts`): `buildCoverageSample` is pure/sync (wires up `openOpportunities`/`closedOpportunities` from a `SampleResult`); `hydrateAccounts` is the only impure/async step (fetches accounts via the adapter), mirroring `runSample` already being the impure orchestrator while `CoverageSample` and the metrics stay pure. `accountsByRef`/`missingAccountCount` are placeholder empty/zero until `hydrateAccounts` runs; `accountsHydrated: boolean` (false → true) is the explicit signal of that transition. **Any metric that reads `accountsByRef` (i.e. `duplicate_account_rate`, in 2b) must return `not_instrumented` when `accountsHydrated` is false** — the same gate-off-means-`not_instrumented` rule established for `AdapterCapabilities.activitySync`, applied here to a build-order precondition rather than a capability.
- **Account hydration determinism:** the distinct `accountRef` set (deduped by `ref.id` across `openOpportunities + closedOpportunities`) is sorted by `ref.id` before chunking, so `accountsByRef`'s insertion order is always globally `ref.id`-sorted — independent of opportunity order or which opportunities happened to reference which accounts. `missingAccountCount = distinctRefs.length - accountsByRef.size`, only ever computed after every chunk succeeds.
- **Hydration failure is all-or-nothing:** `hydrateAccounts` does not catch, retry, or partially apply — a rejected `getAccounts` call on any chunk propagates as-is out of `hydrateAccounts`. No partial `CoverageSample` is ever returned, and a failed chunk's refs are never counted in `missingAccountCount` (that field only exists on a fully successful hydration).
- **`oppsWithoutAccountRef`:** opportunities with no usable `accountRef` (absent, or `ref.id` empty/whitespace-only — `accountRef` is non-optional in the canonical model, but this guards real adapter data the same way `owner_id_fill_rate` guards `ownerId`) are skipped entirely by both `buildCoverageSample`'s counting and `hydrateAccounts`'s ref derivation. Counted separately from `missingAccountCount`, which is only about refs that *were* requested but didn't resolve.
- **Dry-run budget now includes account hydration:** `SamplePlan.plannedAccountApiCalls` is a worst-case ceiling — `Math.ceil((SAMPLE_STRATA.length * perStratumSampleSize) / accountBatchLimit)`, i.e. as if every sampled opportunity resolved to a distinct account. Real orgs share accounts across opportunities, so actual hydration calls are almost always lower; this is a budget ceiling for the confirmation prompt, not a typical-case estimate — same framing `plannedApiCalls` already uses. `formatRateLimit`'s quota percentage/seconds estimate now uses `plannedApiCalls + plannedAccountApiCalls` (understating it would defeat the point of the quota-discipline display).
- **`stage_mapping_coverage` (D3 part 2b):** denominator is `[...openOpportunities, ...closedOpportunities]`; numerator is `stageConfidence` in `{mapped, inferred}` — only `unmapped` counts against coverage. Uses `rateOverOpportunities` directly (no new helper needed, opportunities are already the right shape). `note` on the `'ok'` path reports the mapped/inferred/unmapped split.
- **`normalizeDomain` (`src/metrics/shared.ts`, D3 part 2b):** the only domain-normalization function in the codebase — every domain-based metric must import it, not re-derive normalization. Implemented as a thin wrapper around `tldts`'s `getDomain(raw, { allowPrivateDomains: true })`, not a hand-rolled trim/lowercase/strip-protocol/strip-www/strip-path/strip-port/strip-trailing-dot pipeline — probed `tldts` directly against the full test table before writing the function and confirmed its default behavior already performs every one of those steps, so duplicating them would have been dead code. `allowPrivateDomains: true` is a deliberate choice (this round, per explicit instruction): without it, PSL private-section hosts (`herokuapp.com`, `github.io`, `blogspot.com`, etc.) collapse every tenant's subdomain down to the shared host domain, which would manufacture false-positive `duplicate_account_rate` groups for unrelated companies both hosted on e.g. Heroku. With it, `acme.herokuapp.com` and `beta.herokuapp.com` normalize to two different values. Covered by `test/metrics/shared.test.ts`'s table, which carries a header comment marking it as `normalizeDomain`'s behavioral contract: a `tldts` version bump that changes any row's expected output must be reviewed and the row updated deliberately, never auto-updated to match new library output.
- **`DEFAULT_SHARED_PROVIDER_DENYLIST` (`src/metrics/shared.ts`) / `MetricConfig.sharedProviderDenylist` (D3 part 2b):** 11 default consumer/free-mail domains (gmail.com, googlemail.com, outlook.com, hotmail.com, live.com, yahoo.com, icloud.com, aol.com, proton.me, protonmail.com, gmx.com). `MetricConfig.sharedProviderDenylist`, when supplied, **replaces** the default rather than merging with it (same `??` pattern as `DEFAULT_SAMPLE_CONFIG` elsewhere in this package) — an org that wants to add one domain must currently repeat the full list; not treated as a problem worth solving until an actual caller needs it. Every denylist entry (default or config-supplied) is itself passed through `normalizeDomain` before comparison, so a config entry like `" Gmail.COM "` still matches a sampled account's `"gmail.com"` — verified by a dedicated test (`duplicateAccountRateConfigDenylistFixture`).
- **`duplicate_account_rate` (D3 part 2b):** gated on `CoverageSample.accountsHydrated` (a build-order precondition, not an `AdapterCapabilities` flag) — `not_instrumented` when false, without reading `accountsByRef`, same rule as `CoverageSample`'s own docblock already specified for this metric. Operates over `sample.accountsByRef.values()` (the distinct hydrated accounts, one row per account — **not** `openOpportunities`/`closedOpportunities`), since the doc's "sampled accounts" language means accounts, not opportunities. Each account's `domain` goes through `normalizeDomain`; accounts with a `null` result, or a denylisted result, are excluded from the denominator and counted separately (`excludedNullDomain`, `excludedDenylisted`). Two `not_applicable` notes are distinguished: `"no hydrated accounts in sample"` (accountsByRef itself is empty) vs. `"no accounts with a resolvable, non-denylisted domain in sample"` (accounts exist but all were excluded) — same "distinguish the empty-denominator cause" convention `past_due_close_date_rate` established. **Group-counting decision (confirmed with the maintainer this round, doc was silent — did not pick unilaterally):** every account in a duplicate group (size >= 2) counts toward the numerator, including the first-created member — not just members beyond the first. The `note` on the `'ok'` path additionally reports the duplicate-group count, so the alternate "beyond first" count (denominator members in groups minus group count) is derivable without a second metric or a rubric.ts change. Does not reuse `rateOverOpportunities` (it's typed to `Opportunity[]`; this is the first Account-shaped metric) — written inline rather than genericizing that helper for a single caller.
- **`owner_history_enabled` (D4 part 1, `src/metrics/history.ts`):** pure `sample.capabilities.ownerHistory` read, first `unit: 'bool'` metric implemented — `value: 1` when true, `value: 0` when false, per the new cross-cutting rule in `metric-definitions.md`. Never `not_instrumented`: the capability read itself is the metric, so there's no gate to fail. **`sampleSize`/`lowConfidence` were not derived mechanically** from `LOW_CONFIDENCE_SAMPLE_SIZE` — both `owner_history_enabled` and `stage_history_months` report `sampleSize: 0` and hardcode `lowConfidence: false`, because neither is a statistical sample of records; mechanically applying `sampleSize < 30` would mark every result "low confidence" forever, which carries no differentiating information for these two metrics. This wasn't specified — flagging as a judgment call, worth revisiting if the report layer treats `lowConfidence` as an actionable warning rather than informational.
- **`stage_history_months` (D4 part 1, `src/metrics/history.ts`):** scope ambiguity resolved this round — **org-wide**, not scoped to the sample's opportunities (see `metric-definitions.md`'s updated D4 entry for the reasoning: answerable in one bounded ascending `listStageHistory` page, `limit: 1`, no `since`; a sample-scoped version would need a new by-ref batched history method or an unbounded scan). Three-level gate cascade: `capabilities.stageHistory` false → `not_instrumented` (standard capability gate); `stageHistoryHydrated` false → `not_instrumented` (build-order precondition, same rule as `duplicate_account_rate`'s `accountsHydrated` gate); `stageHistoryEarliestChangedAt` null (hydrated, zero entries) → `ok`, `value: 0`, `note: "history enabled, no entries yet"` (this round's explicit decision — a freshly-enabled org isn't the same as a missing capability). Otherwise → `ok`, `value: wholeCalendarMonthsBetween(earliest, config.asOf)`.
- **`wholeCalendarMonthsBetween` (`src/metrics/shared.ts`, D4 part 1):** whole calendar months between two ISO timestamps, partial months dropped — standard "age in whole months" rule (raw month difference, minus one if the later date's day-of-month is earlier than the earlier date's), same as most date libraries' `diff('months')`. Floored at 0. Month-end/leap-year behavior is a deliberate choice, not an oversight: Jan 31 → Feb 28 is 0 months (Feb has no 31st); Feb 29, 2028 → Feb 28, 2029 is 11, not 12 (2029 has no 29th) — both pinned by tests in `test/metrics/shared.test.ts`, same "behavioral contract" framing as `normalizeDomain`'s table.
- **`hydrateStageHistory` (`src/coverageSample.ts`, D4 part 1):** minimal glue — one `adapter.listStageHistory({ limit: 1 })` call, no `since`, relying on the method's own ascending-sort contract so the first (and only) returned item is the org's earliest entry. Does **not** special-case `capabilities.stageHistory` itself — relies on `CrmAdapter.listStageHistory`'s existing contract ("must return empty, not throw, when the capability is false") rather than duplicating that check in two places; `stage_history_months` still gates on the capability before trusting the hydrated field. **No new adapter method added** (per this round's explicit scope) and **not wired into the dry-run budget** (`SamplePlan.plannedAccountApiCalls`-equivalent) — this round scoped the glue as CoverageSample-only, not a budget-system update; worth doing if this ships for real quota planning, since account hydration's budget integration (D3 part 2a) didn't get a stage-history counterpart.
- **`CrmAdapter.getNotesByOpportunity(oppRefs)` / `getActivitiesByOpportunity(oppRefs)`** (this round, `packages/adapters`): added for the same reason `getAccounts` was — `listNotes`/`listActivities` are since-window streams with no ref filter, so hydrating a bounded sample's notes/activities through them would mean scanning the whole table regardless of sample size. Both return `GetChildRecordsResult<T>` (`items` flat, sorted by owning opportunity ref.id then by date; `truncatedOpportunityIds`; `apiCallsConsumed`) rather than one-ref-to-one-record like `GetAccountsResult`, since an opportunity maps to zero or more notes/activities, not at most one. Neither method special-cases `AdapterCapabilities.activitySync` — that flag governs whether *absence* of activity is a reliable signal (interpretation), not whether Activity *records* can be read at all; manually-logged activities exist and are readable regardless. Grouping a flat `items` array back into a per-opportunity map (`groupByOpportunity`, `coverageSample.ts`) reads each record's `relatedTo` array, which is multi-valued in the canonical model — a record related to more than one opportunity legitimately appears in more than one bucket.
- **Per-opportunity truncation is real, unlike `accountBatchLimit`/`childRecordBatchLimit`:** `notesPerOpportunityLimit`/`activitiesPerOpportunityLimit` ARE enforced by the adapter (the mock caps each opportunity's returned records and flags it in `truncatedOpportunityIds`) — the one capability-limit pair in this whole family that isn't purely advisory. Callers must treat a truncated opportunity's count as "at least N," never exact. **Now consumed** (this round, see the `applyTruncationFloor`/`CoverageSample.notesTruncatedOpportunityIds`/`activitiesTruncatedOpportunityIds` decisions below) — was flagged as an open item in the previous round, closed this one.
- **`CoverageSample.notesTruncatedOpportunityIds` / `activitiesTruncatedOpportunityIds`** (this round): `hydrateNotes`/`hydrateActivities` now union `GetChildRecordsResult.truncatedOpportunityIds` across every chunk and carry the result forward on `CoverageSample`, instead of discarding it. Placeholder empty `Set()` until the corresponding hydration step runs, same pattern as every other hydrated field.
- **`applyTruncationFloor` (`src/metrics/shared.ts`, this round):** the only place `MetricResult.floor` is ever set. Checks a metric's *actual computed denominator* (not the raw sample — e.g. `activity_capture_rate`'s 7-day-exclusion-filtered `eligible` list, `stage_activity_contradiction_rate`'s late-stage-filtered `lateStage` list) against the truncated-id set, so an opportunity truncated but excluded from THIS metric's denominator anyway (confirmed with the healthy fixture's `opp-0`: truncated for both notes and activities, but `stage_activity_contradiction_rate` correctly shows `floor: false` since `opp-0` is `prospecting`-stage, outside that metric's late-stage denominator) doesn't wrongly flag it. No-op when status isn't `'ok'` or nothing in the denominator was truncated. Wired into the 3 affected metrics: `note_coverage_rate`, `activity_capture_rate` (`coverage.ts`), `stage_activity_contradiction_rate` (`consistency.ts`). **Flags regardless of whether truncation could plausibly change the value** — none of these 3 is count-based (all are presence/rate checks, and the per-opportunity cap defaults to 200, so a truncated opportunity's presence answer is never actually wrong) — this is a deliberate, general data-completeness signal for any reader of the result, not a correction to a wrong number.
- **Report layer (`buildReport.ts`/`render.ts`, this round):** `MetricRow` gained a non-optional `floor: boolean` (always `false` for deferred/D5/not-implemented rows, `result.floor ?? false` otherwise). `render.ts` shows a `≥` prefix on the formatted value plus a distinct "FLOOR" pill (own color, hover tooltip) in both the single-report metrics table and the `--all` comparison matrix. The `healthy` fixture (`src/fixtures/mockOrgs.ts`) now seeds `opp-0` with 205 notes and 205 activities — comfortably over the 200 default per-opportunity cap — specifically so a real report run demonstrates the badge, not just unit-test fixtures. Verified end to end: `note_coverage_rate`/`activity_capture_rate` show `floor: true` on the healthy report; `stage_activity_contradiction_rate` correctly does not.
- **Mock truncation order fixed: oldest-first, not newest-first** (`packages/adapters/src/mock.ts`, this round). `getChildRecordsByOpportunity` previously sorted ascending and kept the FIRST `perOpportunityLimit` items — the oldest ones, dropping the newest. Fixed to keep the LAST `perOpportunityLimit` items of the ascending-sorted array instead (still returned in ascending order, per the contract) — i.e. truncation now drops old records first, keeping recent ones. This matters concretely, not just cosmetically: `activity_capture_rate`'s 30-day and `stage_activity_contradiction_rate`'s 21-day trailing windows are exactly the callers most likely to need the newest records and least likely to care about old ones — the previous behavior could silently drop a genuinely-qualifying recent activity while keeping stale ones nobody asked about. Documented as a MUST on both `AdapterCapabilities.notesPerOpportunityLimit`'s docblock and `GetChildRecordsResult.truncatedOpportunityIds`'s, so a future real adapter (Salesforce, HubSpot) implements the same order, not an arbitrary one — the contract suite doesn't force a specific truncation-selection order (forcing an actual truncation scenario needs adapter-specific seeded data, same reasoning as why the numeric cap itself isn't tested at the shared-contract level), so this is enforced by written contract + the mock's own tests, not by `adapter.contract.ts`.
- **`hydrateNotes`/`hydrateActivities` (`src/coverageSample.ts`, this round):** same shape as `hydrateStageHistory` — chunk the sorted, deduped opportunity-ref set at `capabilities().childRecordBatchLimit`, call the adapter, group results back by opportunity. **Deliberately no new `notesHydrated`/`activitiesHydrated` boolean or gate on `CoverageSample`** (a live option, given `accountsHydrated`'s precedent) — decided against it: `notesByOpportunity`/`activitiesByOpportunity` were never documented with `accountsByRef`'s "empty and meaningless until hydrated" caveat, `note_coverage_rate` has no capability to gate on (presence-of-notes is unconditionally meaningful), and `activity_capture_rate`/`stage_activity_contradiction_rate` already gate on `capabilities.activitySync` *before* ever reading the map — a second gate would be redundant, not additive. Verified directly: a dedicated test (`coverageSample.test.ts`, "activitySync capability gate survives real hydration") hydrates real activity data with `activitySync: false` and confirms both metrics still return `not_instrumented`, not a computed value.
- **`buildReport.ts`'s 3 caveat notes (D1 gap, flagged when the visual report shipped) are removed**, not just silenced — the code that added `"Known gap: CoverageSample does not yet hydrate notes/activities..."` to `note_coverage_rate`/`activity_capture_rate`/`stage_activity_contradiction_rate`'s rows is deleted, since `buildReportData` now calls `hydrateNotes`/`hydrateActivities` for real. Rerunning the report against `healthy`/`fresh` now shows real coverage numbers (e.g. `note_coverage_rate` ~0.8 instead of a caveat) instead of the placeholder 0%/caveat pairing; `legacy` (which seeds no notes) correctly still shows 0%, now for a real reason.
- **`SecondSourceAdapter` (D5 part 1, `packages/adapters/src/types.ts`):** separate interface from `CrmAdapter`, confirmed with the maintainer before implementation (design note). `has*: false` → the corresponding method returns empty, never throws, same contract as `CrmAdapter.listStageHistory` — confirmed with the maintainer, then verified by a dedicated contract-suite describe block (`secondSource.contract.ts`'s "capability gate-off"), not just documented. `SecondSourceCapabilities.maxSampleSizePerType` is caller-enforced, not adapter-enforced — `MockSecondSourceAdapter`'s `list*` methods don't cap themselves; flagged in "Next steps" as untested until D5's orchestration phase exists.
- **Two corrections found while implementing D5 part 1, not caught during the design-note review** (both fixed in the design note before writing any code, then implemented per the corrected sketch): (1) the design note originally reused `RecordRef` for second-source objects; `RecordRef.crm` is typed `CrmVendor` (`'salesforce' | 'hubspot' | 'mock'`), a closed CRM-only union, so it doesn't type-check for a non-CRM source — introduced `SecondSourceRef` (`source: string`, open-ended, instead of `crm: CrmVendor`) instead. (2) `SecondSourceContact`/`SecondSourceAccount` originally had no timestamp field; `listContacts`/`listAccounts`' `SyncWindow.since` filter and `SyncPage.watermark` need one to filter/sort by, so both gained `modifiedAt: string`. `SecondSourceActivity` already had timestamps and needed no change. Neither correction changes any of the five locked decisions (interface separation, `list*` + cap, timezone/precision scope, hashing-at-boundary, per-type capability flags) — both are structural fixes to make the locked shape actually compile and function.
- **`GetSecondSourceRecordsResult<T>.truncatedRefIds` is shared across all three `getXByRef` methods but only ever non-empty for `getActivitiesByRef`** — a contact/account ref resolves to at most one record (same one-ref-to-at-most-one shape as `CrmAdapter.getAccounts`), so there's nothing to truncate there. Not a bug, just an always-empty field on 2 of 3 call sites — flagged as a possible later cleanup (e.g. a narrower `GetSecondSourceByRefResult<T>` without the field for those two), not fixed this round since it doesn't block correctness.
- **Second-source fixture overlap is illustrative, not calibrated** — `healthy`'s 13/15 and `legacy`'s 1/6 match ratios were chosen for "good" vs. "poor" contrast, not derived from any real-org benchmark. Revisit once D5 metrics exist and their thresholds (`rubric.ts`) need realistic fixture behavior to validate against.
- **D5 part 2a: matching-count semantics** (confirmed with the maintainer, doc was silent — same pattern as `duplicate_account_rate`'s group-counting decision in D3 part 2b): a CRM contact/account counts as resolved if it matches **at least one** second-source record by hashed email / normalized domain — no dedup beyond that. If multiple second-source records share a hash/domain (e.g. duplicates in the second source), the CRM record still counts once, but `SecondSourceResolution.contactMatches`/`accountMatches` preserve **every** matching `SecondSourceRef` in an array (not just one arbitrarily chosen), so D5 part 2b's `activity_attribution_rate` can look up activities against any of them without re-deriving the match. Documented in `metric-definitions.md`'s `contact_identity_resolution_rate`/`account_resolution_rate` entries.
- **D5 part 2a: hashing/normalizing happens in `sampleSecondSource`, not `resolveSecondSource`** — a mid-implementation change from the originally-approved plan (user caught it before code was written): `SecondSourceSampleResult` must never hold a raw email or domain, so the transform happens per-page, at the moment each record arrives from the adapter, not later when matching runs. The salt is generated once by `resolveSecondSource` (the only caller) and passed into `sampleSecondSource`, so `sampleSecondSource` itself never generates its own salt — every hash it produces is guaranteed comparable against whatever else that run hashes with the same salt.
- **D5 part 2a: `resolveSecondSource` throws on `contactsHydrated`/`accountsHydrated` false, rather than returning an empty/`not_instrumented`-shaped result.** This isn't a metric, so there's no `MetricStatus` to degrade into — an orchestration caller invoking it before hydration has a bug, and a thrown error surfaces that immediately rather than silently returning an empty resolution that would look identical to "genuinely zero matches." Confirmed as the right shape during D5-part-2a planning, not silently assumed.
- **`AdapterCapabilities.contactBatchLimit`** (D5 part 2a, cross-package, `packages/adapters`): new field, not a reuse of `accountBatchLimit` — same reasoning `childRecordBatchLimit` got its own field over reusing `accountBatchLimit` (different ref type, not actually a different limit value in the mock, but kept distinct for real adapters where the two could legitimately differ). Confirmed with the maintainer before implementation, since this is a cross-package adapter-contract change.
- **"No raw PII in `ReportData`/`--json`" — re-verified against real output, D5 part 2b. RESOLVED, no longer an open item.** D5 part 2a's version of this test covered `SecondSourceResolution` only (an approved stand-in, since nothing wired D5 into the report yet). This round added `test/report/buildReport.test.ts`'s "D5 no-raw-PII" block, asserting no raw second-source email appears in `JSON.stringify(ReportData)` for the `healthy` fixture — the actual `ReportData`/`--json` requirement `second-source-adapter-design.md` decision 4 named. Also spot-checked by hand against a real `cli.ts --fixture healthy --json` run.
- **`activity_attribution_rate`'s gate, locked with the maintainer before implementation:** `hasActivities` AND (`hasContacts` OR `hasAccounts`) — both contact and account data absent means `not_instrumented` ("no contact or account data in second source to attribute through"), never a rate quietly degraded toward zero. This is deliberately stricter/different from `temporal_anomaly_rate`, which gates on `hasActivities` alone — `temporal_anomaly_rate` can still meaningfully run its created-after-modified and future-dated checks with zero contact/account resolution (only its close-date check needs attribution, and that check just doesn't fire for an unattributable activity rather than blocking the whole metric), whereas attribution *is* `activity_attribution_rate`'s entire purpose, so no attribution possible really does mean nothing to measure. Flagging the asymmetry explicitly since it isn't obvious from the metric names alone.
- **`activity_attribution_rate`/`temporal_anomaly_rate`'s "at least one candidate opportunity" attribution rule** (`src/metrics/joinability.ts`'s `candidateOpportunities`): a second-source activity's matched contact/account can link to more than one sampled CRM opportunity (e.g. several open deals on one account). An activity attributes/anomaly-checks against *any* candidate whose window/close-date condition it satisfies — same "at least one, no dedup" style as the resolution matching itself (D5 part 2a), not "exactly one" or "the most recent one." Confirmed with the maintainer, then locked in `metric-definitions.md`'s `activity_attribution_rate` entry.
- **`temporal_anomaly_rate`'s pooled-denominator scope, locked with the maintainer and written into `metric-definitions.md`:** CRM Opportunities + CRM Activities + second-source Activities only — CRM and second-source Contacts/Accounts are excluded entirely. Per-record-type check applicability differs (CRM `Activity` has no `createdAt`/`modifiedAt` at all, so created-after-modified can't apply to it; `closeDate` is excluded from every future-dated check, since a forecasted future close date on an open deal is expected, not an anomaly) — see the doc entry for the full per-type breakdown, not repeated here.
- **Floor extended uniformly to all 4 D5 metrics, not just `activity_attribution_rate`/`temporal_anomaly_rate` as first scoped.** Confirmed with the maintainer: `SecondSourceSampleResult` gained `contactsTruncated`/`accountsTruncated` alongside the already-planned `activitiesTruncated` (`src/secondSource/sample.ts`, same keep-newest-style truncation signal as the rest of D5 — computed by `paginate`'s existing loop, not a new mechanism). Applied per which inputs each metric actually reads: `contact_identity_resolution_rate` → `contactsTruncated`; `account_resolution_rate` → `accountsTruncated`; `activity_attribution_rate` → any of the three (it reads activities AND the contact/account matches used to attribute them); `temporal_anomaly_rate` → `activitiesTruncated` only (per the scope lock above, it never reads second-source contacts/accounts at all, so their truncation is irrelevant to it). Same "general data-completeness signal, not a proven-direction correction" philosophy `applyTruncationFloor` established for D1 — `src/metrics/joinability.ts`'s local `withFloorIf` generalizes that to a plain per-type boolean instead of a per-record truncated-id set, since D5's truncation signal isn't per-record.
- **`MetricConfig.secondSourceResolution?: SecondSourceResolution`** (`metrics/types.ts`, D5 part 2b): threads the D5 orchestration output into every metric function via the existing `(sample, config) => MetricResult` signature, unchanged for every other metric. Deliberately not added to `CoverageSample` — keeps `CoverageSample` CRM-only, same architectural split as `SecondSourceRef` staying separate from `RecordRef` (D5 part 1). Creates a type-only circular import between `metrics/types.ts` and `secondSource/resolve.ts` (each references the other's type) — confirmed this compiles cleanly (`import type` is erased before runtime, so there's no actual circular value dependency), not a design smell to fix.
- **`buildReportData(adapter, secondSourceAdapter, options)`** (D5 part 2b, `report/buildReport.ts`): new second positional parameter, `SecondSourceAdapter | undefined` — not folded into `BuildReportOptions`, matching how `adapter` itself is already separate from options. `hydrateContacts`/`resolveSecondSource` are only called when `secondSourceAdapter` is provided — skipped entirely otherwise, so the no-second-source path costs zero extra I/O (unlike `hydrateAccounts`/`hydrateNotes`/`hydrateActivities`, which run unconditionally regardless of capability gates, because D1-D4 metrics that always run depend on them; nothing depends on `hydrateContacts` except D5, so there's no equivalent reason to pay for it when D5 can't use it). `cli.ts` constructs `MockSecondSourceAdapter` from `fixture.secondSource.data`/`.capabilities` when present. The `D5_METRICS` fallback set and its branch in `buildReportData` are deleted — dead code once D5 joined `IMPLEMENTED`. No `render.ts` changes: row styling is purely `status`-driven, so `ok` D5 rows render live automatically.
- **D6/D7: all six decisions below are now implemented and verified, not just locked.** `pii_density`'s patterns were additionally tightened during implementation, locked into `metric-definitions.md` at the same time: SSN-like is hyphenated-only (`###-##-####`, a bare 9-digit run no longer matches) and phone requires an internal separator or a leading `+` — both were the single biggest false-positive source before tightening, and both are covered by dedicated negative-case tests (a bare-digit internal ID, a comma-separated dollar amount) proving the exclusion actually holds, not just that positives still match. Verified end to end against real `report --fixture healthy --json` / `--fixture volume --json` runs (not just unit tests): `pii_density` 3/400 matched on `healthy` (the 3 seeded positives only), `untrusted_text_ratio` 6/290 fields external (the 3 seeded inbound activities' subject+body only), `closed_deal_count_12m` on `volume` reads `value: 40, floor: true` (2 × the 20-per-stratum default cap, not `volume`'s real 60) — and no raw PII value appears anywhere in either report's JSON output. **These two `healthy` denominators (400/290) are this round's original counts, since superseded: the `outcome_evidence_retention_rate` fix later in this doc added 22 notes to `healthy`'s closed opportunities, moving them to 422/312 — see that entry for the current numbers and re-verification. The ratios and the reasoning above are otherwise unchanged.**
- **D6/D7 scoping round (doc-only, no code): six decisions locked into `metric-definitions.md`, full rationale there, summarized here.** (1) `substantive_note_rate`/`median_note_length_chars` are scoped to open **and** closed sampled opportunities' notes, not open-only — `note_coverage_rate`'s own denominator is open-only, but `substantive_note_rate` gates `enablement_answer_engine`, which reasons over closed-won/lost history, so open-only would have measured the wrong population. (2) `pii_density` now names its population precisely: Note `body`, Activity `subject`/`body`, and Opportunity `nextStep`, counted **per record** (a record with multiple matching fields still counts once), denominator excludes records with no candidate field set at all; card-like matches require a Luhn check, not just a digit-count pattern; the result must report counts only, never a matched value, and the existing D5 no-raw-PII test must be extended to cover it. (3) `untrusted_text_ratio` is no longer capability-gated — it reads `TrustedText.tier === TrustTier.ExternallySourced` directly (Note `body` + Activity `subject`/`body`, not `nextStep`), since every `TrustedText` is guaranteed a `tier` at ingestion; the old "adapter can't distinguish origin → `not_instrumented`" framing described a gate that can't occur in this model and was removed. Its output must caveat that it reflects the adapter's own ingestion-time tier assignment, not verified ground truth. (4) `closed_deal_count_12m` trusts `sample.ts`'s existing `CLOSED_WINDOW_MONTHS` window rather than re-deriving it, and gets a new `floor: true` path: it must be set whenever either the `closed_won` or `closed_lost` reservoir stratum is full (`underfilled: false`), since a full reservoir means `closedOpportunities.length` is a sample-size ceiling, not the org's true volume. This needs two new `CoverageSample` fields carrying both strata's `underfilled` flags forward — `buildCoverageSample` currently discards them. (5) `outcome_evidence_retention_rate` ships as scoped and shares decision 4's window-trust reasoning, but — reversing this round's own first pass — does **not** get `applyTruncationFloor`: truncation can't change its ≥1-record answer, the same fact true of `note_coverage_rate`/`activity_capture_rate` too, but for this metric that's reason enough to skip the floor rather than apply it as a general signal anyway; a policy call, not a logical necessity, made the other way for the other two. (6) `win_rate_dispersion` is **blocked, not shipped** — see "Deferred" below.
- **Why `win_rate_dispersion` is deferred, not scoped-and-ready like the other 6:** it needs win rate grouped by every canonical stage a *closed* deal passed through, but a closed `Opportunity.stage` only ever holds `closed_won`/`closed_lost` — intermediate stages only exist in `StageHistoryEntry`, and there is no by-opportunity-ref adapter method to fetch them (`listStageHistory` is an unfiltered stream; D4's `hydrateStageHistory` only fetches one org-wide earliest entry). Confirmed this requires a new `getStageHistoryByOpportunity(oppRefs)` adapter method — cross-package, plan-and-wait, same as the two existing deferrals. Bundled with them below rather than scoped as a third standalone deferral.
- **`SalesforceAdapter` (`packages/adapters/src/salesforce.ts`, this round): read-only, OAuth 2.0 Client Credentials Flow, native `fetch` only.** Built for a manual live-org smoke test (`cli.ts --live`), not production parity — scope cuts made and why: `applyFieldWrite` always returns `{status:'rejected'}` and never calls Salesforce; `capabilities().writeGranularity: 'none'` so a caller checking capabilities first never even tries. `ownerHistory: false` (Field History Tracking on `OwnerId` isn't on by default, can't be assumed) and `activitySync: false` (Einstein Activity Capture is a separate paid feature) — both honest capability declarations per this file's own design rule, not TODOs. `listNotes`/`getNotesByOpportunity` cover the legacy `Note` object only, not Enhanced Notes (`ContentNote`) — a fresh org using Enhanced Notes will see 0 notes from this adapter. `listActivities`/`getActivitiesByOpportunity` cover `Task` only, not `Event` (calendar meetings) — `ActivityKind: 'meeting'` never occurs from this adapter. `Task` has no reliable inbound/outbound signal without an add-on, so activity direction is always `'unknown'`, which `inferTier()` conservatively resolves to `ExternallySourced` — deliberate, not a placeholder. `Opportunity.currency` is left `undefined` (querying `CurrencyIsoCode` breaks on a non-multi-currency org, the default for a fresh Developer Edition org). `listOpportunities` doesn't hydrate `contactLinks` (would cost one extra query per opportunity); only `getOpportunity(ref)` does, via `OpportunityContactRole`. Pagination uses Salesforce's own `nextRecordsUrl` as the opaque cursor and the `Sforce-Query-Options` batch-size header instead of SOQL `LIMIT` (which caps the *total* result set, not a page) — so a caller requesting a page smaller than Salesforce's 200-record batch-size floor can get back more items than asked for; a real API constraint, not a bug, and a deviation from the mock's exact-limit behavior. `capabilities().rateLimit` is a static Developer-Edition-typical guess (15,000/day), not queried from `/limits/`. Token cache is a local JSON file (`.cache/salesforce-token.json` under the adapters package by default, gitignored) — Salesforce's client-credentials token response has no expiry field, so the adapter reuses the cached token until a request 401s, then refreshes once and retries.
- **`Task.Type` dropped from `SalesforceAdapter`'s SELECT (this round, user-reported: not present on every org).** `mapTaskKind`/`RawTask.Type` removed with it rather than left as dead code referencing an unfetched field — confirmed first that no metric or report reads `Activity.kind` (only unrelated `rateLimit.kind` matches). `mapTask` now hardcodes `kind: 'other'` for every Task-derived Activity, since there's no remaining signal to distinguish call/email/other.

---

## Deferred: `median_next_step_age_days`

Not implemented. Root cause: no adapter can report a per-field "Next Step
last changed" timestamp. `Opportunity` has only one whole-record
`modifiedAt`; `TrustedText.source.capturedAt` (the closest-looking
candidate, on `nextStep`) is documented as citation/audit provenance, not a
field-change date, and using it as a stand-in would silently overload its
meaning.

`metric-definitions.md` now specifies (as of `85ba39b`): no fallback to
`LastModifiedDate`/`approximate: true` — this metric returns
`not_instrumented` until a real `nextStepHistory` adapter capability exists
(field-history backed, the same shape as `stageHistory`/`ownerHistory`).

To unblock: this needs a canonical-model / adapter-contract change first
(new capability flag + presumably a new history record type, or a field on
`Opportunity`), which is a multi-file, cross-package change — show the plan
and wait for approval before writing any of it, same process as
`OpportunityContactLink`.

**Bundled this round** with `close_date_history_enabled` and D7's
`win_rate_dispersion` (see below) into one adapter-contract change, rather
than three separate plan-and-wait rounds — all three need a new
history-tracking capability/method added to `packages/adapters`.

**Unblocked, 2026-09-26: definition locked in `metric-definitions.md`, code
following in dedicated commits this round.** `nextStepHistory` capability
confirmed static `false` (contrast `close_date_history_enabled` below —
Salesforce's `OpportunityHistory` has no `NextStep` field, confirmed via a
live `describe()` call, so this one genuinely has no always-on path). Data
source: new `NextStepChange` type (no text value) +
`getNextStepHistoryByOpportunity(oppRefs)`. Gates zero capabilities today
(confirmed by exhaustively grepping every `CapabilitySpec.gates` array) —
shipping it changes no rubric verdict anywhere.

---

## Deferred: `close_date_history_enabled`

Not implemented. Same fix shape as `median_next_step_age_days` above. Root
cause: no adapter capability represents "field-history tracking on Close
Date" today. `AdapterCapabilities.stageHistory`/`ownerHistory` don't cover
it, and `StageHistoryEntry.closeDateAtChange` (a snapshot of the close
date *at a stage change*, not field-history on Close Date itself) is
explicitly disallowed as a stand-in by this metric's own definition in
`metric-definitions.md` — using it would be exactly the "infer from
whether history records happen to exist" that entry's own rule forbids.

To unblock: needs a new `AdapterCapabilities` field (shape TBD — a boolean
flag at minimum, and depending on how `rubric.ts`'s slip-detection use
case evolves, possibly a new history record type mirroring
`StageHistoryEntry`/`OwnerChange`), which is a multi-file, cross-package
change — show the plan and wait for approval before writing any of it,
same process as `OpportunityContactLink` and the `nextStepHistory`
capability above.

Already wired as a gate in one of `rubric.ts`'s `CapabilitySpec`s
(alongside `close_date_fill_rate` and `past_due_close_date_rate`) — the
threshold entry exists and is unaffected by this deferral; only the
metric's implementation is blocked.

**Bundled this round** with `median_next_step_age_days` above and D7's
`win_rate_dispersion` below into one adapter-contract change — see that
metric's entry for why.

**Unblocked, 2026-09-26 — root cause corrected, not just resolved.** Verified
against Salesforce docs and a live read-only query/describe against a real
dev org: `OpportunityHistory` (the same object `stageHistory` already
reads) snapshots Stage, Amount, Probability, **and Close Date** on every
change to any of those four, individually, and is **not** gated by Field
History Tracking — it's always queryable, unconditionally, same guarantee
`stageHistory: true` already rests on. The original "off by default" root
cause was wrong for Salesforce specifically (right for `ownerHistory`,
which `OpportunityHistory` does not snapshot at all). `AdapterCapabilities.closeDateHistory`
is declared statically `true` for `SalesforceAdapter`, not `false`. Full
evidence and the doc/query sources are in `metric-definitions.md`'s entry.
`rubric.ts`'s question/rationale/remediation prose updated to match
(thresholds unchanged, protected-file rule respected — prose only).

---

## Deferred: `win_rate_dispersion`

Not implemented (D7, scoped this round — see `metric-definitions.md`).
Root cause: a closed `Opportunity.stage` is only ever
`closed_won`/`closed_lost` — the canonical model retains no field for which
intermediate pipeline stages (`prospecting` → ... → `negotiation`) a deal
passed through before closing. That information only exists in
`StageHistoryEntry.toStage`, keyed by `opportunityRef` (D4's
`stageHistory` capability). `CrmAdapter.listStageHistory` is a
since-window/cursor stream with no ref filter — the same shape gap
`getAccounts`/`getContactsByRef`/`getNotesByOpportunity` were each added to
close for accounts/contacts/notes — and D4's existing `hydrateStageHistory`
glue (`coverageSample.ts`) only fetches one org-wide earliest entry, which
is all `stage_history_months` needs but nowhere near a full per-opportunity
transition sequence for every sampled closed deal. Scanning
`listStageHistory` unfiltered and matching client-side against sampled refs
would violate the "never full-scan a production org" rule that justified
the earlier by-ref additions, so that's not an option either.

To unblock: needs a new `getStageHistoryByOpportunity(oppRefs)` method on
`CrmAdapter` (`packages/adapters`), same shape as `getNotesByOpportunity` —
a cross-package, multi-file change. Show the plan and wait for approval
before writing any of it, same process as `OpportunityContactLink`.

**Bundled this round** with the two D2/D4 deferrals above into one
adapter-contract change covering three additions to `packages/adapters` at
once: `getStageHistoryByOpportunity` (this metric), a `nextStepHistory`
capability (`median_next_step_age_days`), and a `closeDateHistory`-shaped
capability (`close_date_history_enabled`). Scoped together because all
three are "add a history-tracking capability + adapter method" changes to
the same package — one plan-and-wait round, not three.

**Unblocked, 2026-09-26: sample-size/gating rules locked in
`metric-definitions.md`** (exclude stages with fewer than 5 closed opps;
`not_applicable` below 2 remaining stages; excluded-stage count in `note`).
**Real fixture gap found while locking this, not previously known:** every
mock fixture seeds exactly one `StageHistoryEntry` per opportunity (its
stage at creation), so today's fixtures carry no genuine multi-hop
transition sequence for any closed deal — this metric would see a
degenerate 1-entry history for every sampled deal until its own commit
adds real multi-hop stage histories to `generateHealthy()` (plus one
deliberate single-entry case to keep exercising the degenerate path). Gates
`forecast_assistance` alongside `closed_deal_count_12m`, which already
reads `degraded` on `healthy` — so `healthy`'s `forecast_assistance`
verdict cannot exceed `degraded` even once this ships, regardless of this
metric's own computed value there.

---

## Known Gaps

- **Plain-English summary added** (`plainSummary.ts`/`plainReport.ts`, this
  round) — deterministic, template-based, no model call. The LLM
  narrative pass (`report/narrative.ts`, Phase E) is still not built.

  **Resolved, 2026-09-27: Phase E is now built, not just planned.**
  `report/narrative.ts` (`buildNarrative`), `AnthropicNarrativeModelClient`,
  `narrativeGrounding.ts`, and the `cli.ts`/`render.ts` wiring all shipped
  across commits 1-4 (`c43fa76` through `1a1e120`) — see
  `docs/narrative-design.md`, now titled "locked, implemented," for the
  full decision history (1-27) and this doc's "Next steps" entry below for
  current status. Operationally: `--narrative` is an opt-in CLI flag only
  (default off; fixture and `--live` modes; rejected with `--all` per
  decision 24) — no automatic report path calls it. `narrative:smoke` (the
  manual live-validation script, decision 4) is excluded from `npm run ci`,
  same manual-only precedent as `--live`. Default model is
  `claude-haiku-4-5-20251001` (`NARRATIVE_MODEL` env override, decision 3),
  never escalated to `claude-sonnet-5` since the live fallback rate stayed
  under the ~20% trigger. The last live smoke run (commit 2f, `--runs 3`)
  measured an 8% grounding-fallback rate (1/12 calls) — a small sample,
  not a statistically robust rate. One open item, not chased further: that
  one failure described a gate-off (`not_instrumented`) metric as "blocked"
  in prose, a colloquial reading decision 6's strict tier-word check
  correctly rejects — see `narrative-design.md`'s "Round checkpoint" section.

- **No `redact.ts` — injection defence relies on typed envelope + omission
  from output surface.** A cold adversarial review (this round) confirmed
  there is no PII-redaction or text-scrubbing module anywhere in this repo.
  Raw text is kept out of the readiness report by the report's data model
  never carrying it, not by a scrub step (see README.md's Design Rules).
  The only live injection defence is `model/trust.ts`'s typed
  `UntrustedEnvelope` + canary token, which is exercised only by unit tests
  on data shape (`packages/kernel/test/signals.test.ts`) — no code in this
  repo yet calls a real model with it. Full redaction module is
  post-deadline scope, same as `narrative.ts` above.

  **Resolved, 2026-09-25: this gap is closed by decision, not by building
  `redact.ts`.** The bullet above was a code-review claim with no regression
  test behind it. This round added one: `test/report/redactionCanary.test.ts`
  seeds a distinct canary fragment into every text-bearing field of every
  CRM and second-source record and asserts none of it survives into
  `--json`, tabular HTML (fixture and live mode), plain HTML, the `--all`
  comparison view, or console output during build/render — with a positive
  control proving the canaries actually reach the hydrated `CoverageSample`
  (and the second-source adapter's pre-hash output), not just the input
  fixture. Findings from the one cold adversarial review that has been run
  (commit `9c99ef9`) are now written up, ranked by severity, in
  `docs/redaction-review.md`, per the review format in the internal build runbook (not published).
  **Decision: `redact.ts`/`redact.test.ts` (per the original scope-doc
  architecture) will not be built** — redaction is by construction (no
  metric function or render surface ever carries raw record text), enforced
  by the canary test rather than a scrub step. See
  `docs/redaction-review.md` for the scope this guarantee covers and the
  rule for extending it.

- **npx packaging — resolved, 2026-09-28.** This gap (no `bin`, no compiled
  output, `adapters` unpublished, no `files` allowlist) is closed: both
  packages are built, allowlisted and published as 0.1.0. See "Release 0.1.0"
  under "Next steps" below.

- **`win_rate_dispersion` has exactly one real-fixture witness.** By
  design, only `generateHealthy()` was given the multi-hop stage-history
  data this metric needs (`3887860`) — `fresh`/`volume` read
  `not_applicable` and `legacy` reads `not_instrumented`, none of which
  exercises the actual dispersion computation (the per-stage win-rate
  split, the closed-stage exclusion, the <5-closed-opps/<2-remaining-
  stages boundaries). `healthy`'s one real value (0.203, degraded) is the
  only end-to-end evidence this logic is correct against fixture data
  shaped like a real org; every other case it handles is currently proven
  only by `test/fixtures/win_rate_dispersion.ts`'s synthetic
  `CoverageSample` literals, not a real report run.

### Open questions / v0.2 backlog (not blocking)

- **`round_amount_rate` and negative amounts.** Currently left in the
  denominator and evaluated by the same `% 1000 === 0` rule as any other
  amount (e.g. -5000 counts as round). Not resolved this round — deferred
  to v0.2. Revisit if negative amounts turn out to be common enough in real
  data to matter; nothing upstream currently rejects them.
- **`duplicate_account_rate`, "beyond first" group-counting variant.** This
  round's decision counts every member of a duplicate group toward the
  numerator (see decisions above). If a future consumer wants the "members
  beyond the first" count instead (e.g. for a remediation-effort estimate —
  "N accounts need merging" reads differently from "N accounts are
  involved"), it's derivable from the existing `note`'s duplicate-group
  count without changing the metric; only becomes a real question if
  something needs it as a first-class number rather than derived from a
  string.
- **`duplicate_account_rate` and cross-TLD dedupe.** `acme.com` and
  `acme.io` are never linked as duplicates in v0.1 — out of scope, per
  `metric-definitions.md`. Revisit if this undercounts duplication enough
  to matter in practice.
- **`duplicate_account_rate` and regional shared-provider domains.**
  `DEFAULT_SHARED_PROVIDER_DENYLIST` has no regional variants (`yahoo.co.uk`,
  etc.) in v0.1 — addable per-org via `MetricConfig.sharedProviderDenylist`,
  which currently *replaces* the default rather than merging with it (see
  decisions above). Revisit if an org needs "default plus a few extras"
  often enough to justify a merge option.
- **`owner_history_enabled`/`stage_history_months` and `lowConfidence`.**
  Both hardcode `sampleSize: 0`/`lowConfidence: false` rather than deriving
  it from `LOW_CONFIDENCE_SAMPLE_SIZE` (see decisions above) — a judgment
  call, not specified by the maintainer. Revisit if the report layer wants some
  other signal for "this number rests on very little underlying data"
  (e.g. `stage_history_months` found its answer from exactly one boundary
  record).
- **`stage_history_months` and the dry-run budget.** `hydrateStageHistory`'s
  one `listStageHistory` call is not reflected in `SamplePlan`'s planned
  API call estimate or the confirmation-prompt display, unlike account
  hydration (D3 part 2a). Minor (it's exactly one bounded call, not a
  chunked scan) but inconsistent with the existing quota-discipline
  display; revisit if this ships for real quota planning.
- **`hydrateNotes`/`hydrateActivities` and the dry-run budget.** Same gap
  as above, but larger in practice — these two calls scale with the
  number of `childRecordBatchLimit`-sized chunks of sampled opportunities,
  not a single bounded call. Not reflected in `SamplePlan` at all yet.
- **`hydrateContacts` and the dry-run budget, `sampleSecondSource` and the
  dry-run budget (D5 part 2a).** Same unresolved gap as the two items
  above, now with two more callers: neither is reflected in `SamplePlan`.
  Not addressed this round — consistent with prior rounds treating
  this as a recurring, deliberately deferred item, not solved once and
  forgotten for the next hydration step.

(The `metric-definitions.md` "runbook" reference and the
`stage_fill_rate`/`owner_id_fill_rate` question that used to live here are
both resolved — the runbook reference now points at the internal build runbook (not published),
confirmed to match: it defines the "one metric per round" prompt loop
the doc describes.)

---

## Next steps (not started, no plan agreed yet)

- **Release 0.1.0, 2026-09-28: `@gtm-trust-kernel/adapters` and the
  `gtm-trust-kernel` CLI are published.** Both were published manually from
  PowerShell with a temporary npm token, since revoked, and each verified by
  a clean-room install from the registry in a temp folder outside the repo.

  | Package | Version | Tag / commit | Registry shasum |
  |---|---|---|---|
  | `@gtm-trust-kernel/adapters` | 0.1.0 | `adapters-v0.1.0` on `5fb6449` | `aedd35eb0da7cda4f6bc81fdc73d9c7db69cb6b7` |
  | `gtm-trust-kernel` (CLI) | 0.1.0 | `cli-v0.1.0` on `c36222b` | `e9f7c81119556c7b7ca5890c457b7cd91f862cc4` |

  npm 0.1.0 package metadata was recorded before a history rewrite, so its gitHead values will not resolve in this repo.

  Verification: `adapters` — installed from the registry, imports of `.`,
  `./fixtures` and `./mock.js` resolved and ran. CLI —
  `npx -y gtm-trust-kernel@0.1.0 --version` printed `0.1.0` and
  `scan --demo --json` piped into `JSON.parse` succeeded. Both checks ran
  on Node v24.16.0, not Node 22 (no Node 22 available on the dev machine);
  CI runs on Node 22.

  Fixes made before publishing:
  - `scan --demo --json` now prints only the report JSON to stdout; the
    sampling plan and "Report written" lines go to stderr. HTML reports are
    still written to `./out`; the old `out/report-*.json` file is gone. The
    scan moved to `packages/cli/src/scan.ts` with in-process tests
    (`test/scan.json.test.ts`).
  - CLI `bin` path changed from `./dist/cli.js` to `dist/cli.js`: npm 12
    drops a `./`-prefixed bin entry at publish time (warning:
    "script name … was invalid and removed"), which would have shipped the
    CLI with no `bin`.
  - `engines.node` is `>=22` in the root, `adapters` and `cli`; CI and the
    CLI's tsup target moved to Node 22.
  - `adapters` exports tidied: `.` (types only), `./fixtures`,
    `./contract/adapter`, `./contract/secondSource` (the contract
    suites need `vitest`, an optional peer dependency); the old
    `./test/...` keys were dropped. The fixture company was renamed
    "Quillfeather" (`quillfeather.example`).

  Next steps:
  1. Trusted publishing via GitHub Actions for 0.1.1 and later (npm trusted
     publisher per package plus a publish workflow), so no long-lived token
     is needed. 0.1.0 cannot be re-published; any fix ships as 0.1.1.
  2. Make the repo public — both packages' `repository`, `homepage` and
     `bugs` links point at it.
  3. Optional: run the clean-room install checks on a real Node 22.
  4. READMEs: a plain-English rewrite of all of them (root README, including
     a user-facing quickstart, is planned for a separate round).

- **Phase F, 2026-09-27: npx packaging done locally, not yet published.**
  `@gtm-trust-kernel/adapters` is now a real buildable library (`tsc`
  build to `dist/`, `files: ["dist"]`, conditional `"source"`/`"types"`/
  `"default"` exports so `kernel`/`readiness` still resolve straight to
  `.ts` source in-repo with no build step) and a new package,
  `packages/cli` (npm name `gtm-trust-kernel`), wraps this package's
  existing report-building functions into an npx-runnable
  `scan --demo` command against a bundled, `healthy`-only mock org —
  see `src/fixtures/healthy.ts`/`mockOrgShared.ts`, the fixture split
  (out of the old single-file `mockOrgs.ts`) that made a healthy-only
  CLI bundle possible without also shipping `fresh`/`legacy`/`volume`'s
  data. Both `npm pack --dry-run` and a clean-folder `npx` install/run
  smoke test passed. Committed: `0b36b9d`
  ("Phase F: npx packaging for adapters library and gtm-trust-kernel
  CLI"), tag `phase-f-packaging`.
  **Remaining before an actual `npm publish`:**
  1. ~~Pick a license~~ — **done**: MIT, root `LICENSE` plus a copy in
     each publishable package directory (`packages/adapters/LICENSE`,
     `packages/cli/LICENSE` — npm only auto-includes a `LICENSE` from the
     package's own directory when packing, so the root copy alone
     wouldn't have shown up in either tarball), `"license": "MIT"` in
     both `package.json` files. Verified in both `npm pack --dry-run`
     listings (commit `633c6c7`, "chore: add MIT license").
  2. ~~Create the `@gtm-trust-kernel` npm org/scope~~ — **done**
     (the `@gtm-trust-kernel` org was created manually on npmjs.com by
     `pretzelslabs_org` before the first publish).
  3. ~~Publish order: `@gtm-trust-kernel/adapters` first, then
     `gtm-trust-kernel`~~ — **done**, in that order (the CLI depends on the
     published `adapters`, not a workspace link). See "Release 0.1.0" below.
- **Superseded, 2026-09-27: Phase E (LLM narrative pass, `report/narrative.ts`)
  is now fully implemented, not a draft plan.** The bullet that used to sit
  here described a 5-commit breakdown agreed but not yet built. All 5
  landed: commits 1-2f (types, prompt/grounding, real client + 4 live-
  validation correction rounds), commit 3 (`narrative.ts` orchestration,
  `ca84b39`), commit 4 (CLI `--narrative` flag + render fallback-notice
  slot, `1a1e120`), and commit 5 (this doc update). `docs/narrative-design.md`
  is now titled "locked, implemented" and its "Round checkpoint" section
  carries the full decision history (1-27) and live-validation results.
  See the "Known Gaps" entry above (the "Plain-English summary added"
  bullet's "Resolved, 2026-09-27" note) for the operational summary:
  `--narrative` is opt-in and CLI-only, `narrative:smoke` stays outside
  `npm run ci`, the default model is `claude-haiku-4-5-20251001`, and the
  last live run measured an 8% grounding-fallback rate (1/12 calls, a
  small sample) with one open, not-yet-chased item (a gate-off metric
  described as "blocked" in prose).
- **Superseded, 2026-09-26: all seven dimensions (D1–D7) are now fully
  implemented, zero deferred metrics.** The bullet that used to sit here
  described D2/D4/D7 each carrying one metric blocked on a new adapter
  capability — that capability shipped this round
  (`getStageHistoryByOpportunity`/`nextStepHistory`/`closeDateHistory`,
  `450e76c`/`a8eab9c`) and all three metrics followed (`c7f32b9`,
  `a6f6d96`, `3887860`). See the "Status as of 2026-09-26" table at the
  top of this doc for the current per-dimension state; the historical
  "Deferred: ..." sections below are kept as the record of *why* each was
  blocked and how it was unblocked, not as current status.
- **`GetSecondSourceRecordsResult.truncatedRefIds`'s always-empty field on
  `getContactsByRef`/`getAccountsByRef`** (see decisions above) — minor
  cleanup candidate, not blocking.
- Whether `owner_id_fill_rate` should ever gate a capability in `rubric.ts`
  (currently report-only, by design, not oversight).
- ~~The bundled adapter-contract change blocking `median_next_step_age_days`
  (D2), `close_date_history_enabled` (D4), and `win_rate_dispersion` (D7)~~
  — **done, 2026-09-26**: `nextStepHistory` capability, `closeDateHistory`
  capability, and `getStageHistoryByOpportunity(oppRefs)` all shipped
  (`450e76c`/`a8eab9c`), followed by the three metrics themselves.
- **`healthy`'s `outcome_evidence_retention_rate` used to read 0%
  (`tier: "blocked"`) — found while spot-checking D6/D7 phase 3, fixed this
  round.** Root cause was `generateHealthy()` (`src/fixtures/mockOrgs.ts`)
  only ever pushing notes/activities inside its `if (!isClosed) { ... }`
  block — every one of `healthy`'s 24 closed opportunities had zero notes
  and zero activities by construction. Fixed by adding an `else` branch to
  that same block: **11 of every 12 closed opportunities per stratum**
  (`i % 12 !== 0`, `i` the loop's per-stratum index, not the global `n`, so
  the fraction is exact regardless of where the closed block starts in the
  generator's id sequence) now get one real closing note — 4 varied
  won/lost-specific templates (all ≥40 chars, off `FILLER_DENYLIST`, no
  PII-like substrings), timestamped at that opportunity's own `closeDate`
  rather than an invented offset. The remaining 1/12 per stratum is
  deliberate, not an oversight — a fixture meant to look "Healthy" should
  still read a real, imperfect rate, not 100%. **Notes only, not
  activities** — deliberately keeps this seeding from touching
  `temporal_anomaly_rate`'s pooled CRM-activity count (D5), confirmed below.
  Verified end to end against a real `report --fixture healthy --json` run
  (not just the loose `status`/`value` shape assertions in
  `test/report/buildReport.test.ts`, which already passed even at the old
  0% value and so couldn't have caught this on their own — a dedicated
  regression test was added: `outcome_evidence_retention_rate` on `healthy`
  now asserts `tier === 'viable'` and `value >= viableAt`, not just
  "computed"):
  - `outcome_evidence_retention_rate`: **0.9167** (22/24), `tier: 'viable'`
    — was 0/`'blocked'`. Comfortably above `rubric.ts`'s `viableAt: 0.8`,
    not a boundary value.
  - `pii_density`: **3/422** (was 3/400) — denominator grew by exactly the
    22 new notes (`textSubstrate.ts`'s `allSampledNotes` pools open+closed);
    numerator unchanged, none of the 4 new templates matches a PII pattern.
  - `untrusted_text_ratio`: **6/312** (was 6/290) — same pooling, same
    reasoning; numerator (the 3 seeded inbound activities' fields) unchanged.
  - `substantive_note_rate` (1.0), `median_note_length_chars` (60, `tier:
    'blocked'` at the time — this was flagged as a pre-existing, unrelated
    gap and later fixed the same day; see the entry below) — both shift with
    the larger note pool but have no pinned value in this doc to reconcile;
    `buildReport.test.ts` only asserts `status === 'ok'` / `value !== null`
    for these, which held before and after.
  - Confirmed **unaffected**, exactly matching this doc's already-written
    numbers: `contact_identity_resolution_rate` 0.8667/`viable`,
    `account_resolution_rate` 0.8667/`degraded`, `activity_attribution_rate`
    1.0/`viable`, `temporal_anomaly_rate` 0.0304/`degraded` (all D5, read
    contacts/accounts/second-source data, never CRM notes), `duplicate_account_rate`
    0/`viable` (reads `accountsByRef`), `stage_mapping_coverage` 1.0/`viable`
    (reads `stageConfidence`, not notes), `closed_deal_count_12m` 24/`blocked`
    at the time (pure `closedOpportunities.length`, unrelated pre-existing
    tier, not touched by this fix — but see the entry below for a later,
    separate fix to *this* metric's rubric.ts thresholds).
- **Two more `healthy`/`volume` `tier: 'blocked'` findings, both fixed same
  day as the entry above: `closed_deal_count_12m` and
  `median_note_length_chars`.** For each, the question asked was: fixture
  bug, an unreachable-by-design threshold, or correct as-is?
  - **`median_note_length_chars` — (a) fixture bug, confirmed exactly.**
    `healthy` read `value: 60, tier: 'blocked'` (`rubric.ts`: `viableAt: 200,
    degradedAt: 80`). Root cause: `opp-0`'s 205 `note-overflow-*` bodies
    (seeded pre-D6, solely to demonstrate D1's per-opportunity truncation
    `floor` badge) were one fixed string, `"Overflow note {i}, seeded to
    exceed the per-opportunity cap."` — 58-60 chars depending on `{i}`'s
    digit count. Once D6's `allSampledNotes` started pooling every sampled
    note org-wide, those 205 notes (67% of the 306-note pool) set the whole
    org's median almost exactly at their own length, drowning out the real,
    varied-length note content. **Fixed:** `opp-0`'s bodies now cycle through
    4 varied, realistic templates (83-102 chars each); count stays 205 (still
    over the 200 cap — the truncation-floor badge this block exists for is
    unaffected, since that check is presence/count-based, not length-based).
    Re-verified against a real `report --fixture healthy --json` run:
    `median_note_length_chars` **101**, `tier: 'degraded'` (was 60/`blocked`)
    — a real, non-dominated value, still below `viableAt: 200` but no longer
    an artifact of one unrelated seeding block. `note_coverage_rate` (0.82,
    `floor: true`) and `activity_capture_rate` (0.88, `floor: true`) on
    `opp-0` unaffected, as expected (presence-only checks); `pii_density`
    (3/422), `untrusted_text_ratio` (6/312), `substantive_note_rate` (1.0)
    all unchanged from the entry above — content length changed, not count,
    tier, or PII/trust-tier status.
  - **`closed_deal_count_12m` — (b) threshold unreachable by design, for any
    org, not just `healthy`.** `healthy` read `value: 24, tier: 'blocked'`
    (`rubric.ts`: `viableAt: 60, degradedAt: 25`). Root cause: `cli.ts`'s
    `buildOne` never passes `perStratumSampleSize` to `buildReportData`, so
    every real `report` run uses `buildReport.ts`'s hardcoded default of 20;
    with exactly 2 closed strata (`closed_won`/`closed_lost`), the sampled
    ceiling is `2 x 20 = 40` — strictly below `viableAt: 60`. Proven, not
    inferred: `volume`'s *real* closed-deal count is 60 (30+30, exactly at
    the old `viableAt`), yet it reported `value: 40, floor: true,
    tier: 'degraded'` — never `viable`, no matter how much real volume an
    org has. **Fixed (with explicit user sign-off — `rubric.ts` thresholds
    are otherwise protected, see this repo's root `CONTRIBUTING.md`):**
    `viableAt: 60 -> 40`, `degradedAt: 25 -> 20`, with a comment noting the
    calibration is ceiling-aware pending a CLI flag for larger samples.
    Re-verified: `volume` (`value: 40, floor: true`) now reads exactly
    `tier: 'viable'`; `healthy` (`value: 24`) now reads `tier: 'degraded'`
    (up from `blocked`) — both changes are exactly what recalibrating to the
    real sampling ceiling predicts. No test pinned the old threshold values
    or asserted `tier` for this metric, so nothing needed updating there;
    `npm run ci` stayed green (59/22/287) across both fixes in this entry.
- **Status-table verification pass (this round): rubric truth table
  re-run, `render.ts` gained its first tests.** `test/rubric.test.ts`'s full
  92-test suite re-run and confirmed green — completeness (thresholds/
  rationale/remediation per metric), threshold-ordering-per-direction, and
  capability-gate coverage, including the `closed_deal_count_12m` threshold
  edit above. `render.ts`'s docblock has long claimed "self-contained ...
  works offline" but was, in its own words, "Not covered by tests" — new
  `test/report/render.test.ts` (2 tests) now asserts both `renderReportHtml`
  and `renderComparisonHtml` (the `--all` path) against the `healthy`
  fixture: no `http://`/`https://`/external `<script src=`/`<link href=`/
  `@import`/`fetch(` (offline-safety), and a well-formed shell (`<!doctype
  html>`, one `<html>`/`</html>` pair, exactly one inline `<style>` block,
  non-empty `<body>`). Deliberately string-only checks, no `jsdom`/
  `linkedom` dependency added — sufficient to catch a regression that
  introduces a network call or a malformed shell, not a full DOM parse.
  `npm run ci`: 287 -> 289 (the 2 new tests), adapters/kernel unchanged
  (59/22). The third check in this pass — a "no raw records reach the LLM
  narrative pass" test — has no module to test against; see "Known Gaps"
  above.
- The `excludedCount`-as-`note` tech debt, now at its second use
  (`round_amount_rate`, `stage_mapping_coverage` — see decisions above) —
  revisit if a third metric needs the same pattern, or if
  `duplicate_account_rate`'s heavier note turns out to need it sooner.
- The v0.2-deferred, non-blocking items (duplicate-account-rate variants,
  D4 `lowConfidence` hardcoding, dry-run budget gaps) are consolidated
  under "Known Gaps" > "Open questions / v0.2 backlog", not repeated here.
  `truncatedOpportunityIds` consumption (`applyTruncationFloor`) and the
  mock's truncation-selection order are both resolved now — see decisions
  above.

---

## Checkpoint, 2026-09-30 (end of round)

**HEAD:** the README and comment fix commit on master, after `b2c197f`
(Salesforce setup guide) and `2f41e5d` (two-tier sampling); everything is
pushed, nothing is local only. **CI:** `npm run ci` green locally after
every commit; GitHub CI green on `c7e0dc3` (run 36757065795), `2f41e5d`
(run 36758920560) and `b2c197f` (run 36760523849).

**Done today:** Phase 3a (see its entry above) and the three pending
decisions: stage-map hint only when a stage is unmapped; report scripts
run from adapter source with a CI guard; two-tier sampling with
`closed_deal_count_12m` from the population count (entries above).

**Live-org questions for the Developer Edition smoke run:**
- Enhanced Notes link filter (`ContentDocumentLink ... ContentDocument.FileType = 'SNOTE'`)
- 255 preview cap (`ContentNote.TextPreview`, `ENHANCED_NOTE_PREVIEW_CAP`)
- full-text endpoint (`sobjects/ContentNote/{id}/Content` and its HTML)
- `COUNT()` responses (now also the source of `closed_deal_count_12m`)
- meeting order (Event `ActivityDateTime` ordering)
- the stage-map notice on an org with custom stages
- real API calls per run against the estimate above (about 52 + 565)

**Next, in order:**
1. Done 2026-09-30 on the unseeded org, see "Developer Edition smoke
   run" at the top; the seeded re-run is still to do. Was: smoke run on
   the Developer Edition org (the maintainer runs it:
   `npm run report -- --live --json` from `packages/readiness`; no build
   step needed any more). Setup, seeding checklist and expected output:
   [salesforce-setup.md](salesforce-setup.md).
2. Phase 3b: batch detailed-check queries by id (logged above), Salesforce
   contract tests, `--fail-on` (opt-in, default off), CI.
3. Phase 4: calibrate `closed_deal_count_12m` (provisional 40/20) and the
   other thresholds against real orgs.
4. Adapters 0.2.0 release (public interface changed; the maintainer publishes).

## Checkpoint, 2026-09-30

**Last green commit:** `05d346f` (pushed; GitHub CI green, run
36784677029). The seed script is `7619ac2`; the smoke-run fixes are
`8a861cb`, `7ed9a9f` and `53d142a`.

**Seeded records** (Developer Edition org, `scripts/seed-dev-org.mjs
--apply --allow-no-enhanced`; `--cleanup --apply` removes them):

| Object | Id | Record |
|---|---|---|
| Account | `<account-id-1>` | SEED-Northwind Seed Co |
| Contact | `<contact-id-1>` | SEED-Contact (Dana) |
| Opportunity | `<deal-id-1>` | SEED-Prospecting deal |
| Opportunity | `<pagination-deal-id>` | SEED-Qualification deal (Prospecting, then Qualification) |
| Opportunity | `<deal-id-2>` | SEED-Proposal deal |
| Opportunity | `<deal-id-3>` | SEED-Closed Lost deal |
| OpportunityContactRole | `<contact-role-id-1>` | SEED-Contact on SEED-Prospecting deal |
| Note | `<note-id-1>` | SEED-Legacy note |
| Task | `<task-id-2>` | SEED-Call about pricing |
| Event | `<event-id-2>` | SEED-Discovery meeting |

Not created: SEED-Custom stage deal (`SEED_CUSTOM_STAGE` unset) and the
Enhanced Note and its link (`ContentNote` not queryable).

**Confirmed live:** the My Domain token URL; `COUNT()` responses; the
15,000 daily limit; sample data at signup; contact roles; legacy Notes
inserted through the API; Tasks; Events, timed by `ActivityDateTime`;
stage history rows from a stage change (prospecting then discovery);
eligible and scanned counts (35 = 16 open + 19 closed); the D2 blocked
reason ("not enough history has been recorded"); no record text in any
output; 132 API calls per run, in line with about 4 per sampled deal.

**Still untested:** the TextPreview 255 cap; the `ContentNote` Content
endpoint; the SNOTE filter with data; the stage-map notice; Event
ordering across several Events.

**Open design question:** `untrusted_text_ratio` treats every Task and
Event as externally sourced, because stock Salesforce has no reliable
inbound/outbound signal (`inferTier` with `activityDirection: 'unknown'`,
`salesforce.ts`). On the seeded org a hand-logged call and meeting made
the ratio 2 of 3. Decide whether logged calls and meetings (for example
by `TaskSubtype`, or Events with no email source) can count as
user-authored, or whether the conservative rule stays.

**Next:**
1. The maintainer: tick and save Setup, Notes Settings, Enable Notes; add a
   custom Stage value and set `SEED_CUSTOM_STAGE`.
2. Extend the seed script with an earlier Event and a call Task (for
   multi-Event ordering and the Task kind), then run
   `scripts/seed-dev-org.mjs --top-up` (plan) and, on the maintainer's yes,
   `--top-up --apply`.
3. Smoke re-run, both `SF_ACTIVITY_CAPTURE` settings, counting API calls
   with the scratchpad fetch counter, for the untested items above.
