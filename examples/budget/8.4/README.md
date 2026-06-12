# budget §8.4 — CHANGELOG.md

Reference implementation of [OSS_SPEC.md §8.4](../../../OSS_SPEC.md) as it
appears in [budget](https://github.com/niclaslindstedt/budget) at commit
`177b1dc`.

These files implement a changelog that is never hand-edited: every PR
that touches user-visible code drops a small **changeset fragment**
under `.changes/unreleased/` (enforced by a CI job), and the release
workflow collates the accumulated fragments into a new dated
`## [X.Y.Z]` section of `CHANGELOG.md`, deletes them, and feeds the
same section to the GitHub Release body. The result is a
[Keep a Changelog](https://keepachangelog.com/) file written for
*users*, one curated bullet per change, rather than a dump of commit
subjects.

> **Spec deviation, on purpose.** §8.4 says the changelog must be
> generated "from the conventional-commit history". budget instead
> generates it from curated fragments, because commit subjects describe
> code while changelog bullets describe user-visible behaviour (the file
> doubles as the app's in-app "What's new" popup). The spirit of §8.4 —
> `CHANGELOG.md` is machine-written at release time, manual edits are
> forbidden and CI-enforced — is fully kept; only the input corpus
> differs. Pick this variant when your changelog has a real audience.

## File layout

```
CHANGELOG.md                          # the generated artifact — Keep a Changelog, never hand-edited
.changes/unreleased/
  .gitkeep                            # keeps the dir present when no fragments are pending
  1781170332-insights-sheet.md        # live fragments awaiting the next release —
  1781178559-property-sold-date.md    #   <unix-ts>-<slug>.md, front-matter (type/title/doc)
  1781203601-investment-sheet.md      #   + one-sentence body
  1781244221-scenarios-sheet.md
scripts/release/
  collate-changelog.mjs               # release-time: fragments → new CHANGELOG section, deletes fragments
  check-changeset.mjs                 # PR-time gate: user-visible diff must ship a fragment
  extract-section.mjs                 # slices one version's section out for the GitHub Release body
scripts/codegen/
  changelog.mjs                       # CHANGELOG.md → src/generated/changelog.ts for the in-app modal
.github/workflows/
  ci.yml                              # the `changeset` job runs check-changeset.mjs on every PR
  release.yml                         # manual dispatch: bump → collate → extract → commit + tag + Release
```

## How this sits in budget

- **Repo root.** Everything lives at the upstream repo root; budget is
  a single-package Vite/React app, so there is no workspace nesting to
  account for.
- **Fragment format.** A fragment is `<unix-ts>-<slug>.md` with YAML-ish
  front-matter: `type:` (one of `Added | Changed | Fixed | Removed |
  Security | Deprecated` — the Keep a Changelog categories), optional
  `title:` (bolded at the head of the bullet), optional `doc:` (slug of
  a long-form feature doc the in-app modal opens inline via a
  `[Learn more](feature:<doc>)` link). The body is one user-facing
  sentence. The timestamp prefix gives a deterministic lexical sort
  that loosely tracks commit order. `collate-changelog.mjs` validates
  all of this loudly at release time.
- **PR-time enforcement.** The `changeset` job in `ci.yml` runs
  `check-changeset.mjs` against the PR diff. Two escape hatches: a
  skip-list of "obviously not user-visible" paths inside the script
  (tests, CI, docs, lockfile, tooling config), and a `no-changelog`
  label on the PR. Note the `pull_request` trigger explicitly lists
  `labeled` / `unlabeled` so toggling the label re-runs the check
  instead of leaving it stuck red.
- **Release-time consumption.** `release.yml` is `workflow_dispatch`
  only (maintainer picks `patch | minor | major`). After the version
  bump it runs `collate-changelog.mjs <version>` (inserts the new
  section under the `## [Unreleased]` anchor and deletes the
  fragments), then `extract-section.mjs <version>` to produce the
  `gh release create --notes-file` body, and commits
  `CHANGELOG.md` + `.changes/unreleased` together with the version
  bump as `chore(release): vX.Y.Z`. The collator refuses to write an
  empty release if no fragments are pending.
- **Downstream consumer.** `scripts/codegen/changelog.mjs` parses
  `CHANGELOG.md` into `src/generated/changelog.ts`, which drives the
  app's "What's new" modal — the reason the bullets are written in
  user language. It mirrors a Vite build plugin upstream
  (`vite/changelog-plugin.ts`, not copied here) so a fresh checkout
  typechecks before the first build.
- **Secrets.** Nothing changelog-specific. `release.yml` uses the
  default `GITHUB_TOKEN` for the commit, tag, and `gh release create`;
  the two `VITE_*` secrets in its sanity-build step belong to the app
  build, not the changelog flow.
- **Local preview.** `make changelog VERSION=X.Y.Z` runs the collator
  locally so a maintainer can preview the next release's section; it
  deletes the fragments, so upstream guidance is to run it on a
  scratch branch.

Read in this order: a fragment under `.changes/unreleased/` →
`collate-changelog.mjs` → the `changeset` job in `ci.yml` +
`check-changeset.mjs` → the "Collate changelog" / "Extract
release-notes body" steps in `release.yml` → `extract-section.mjs` →
(optional) `codegen/changelog.mjs`.

## How to adopt this in another project

1. **Seed the changelog and fragment dir.** Copy `.changes/unreleased/`
   (keep `.gitkeep`, drop budget's live fragments) and create a
   `CHANGELOG.md` whose history ends with a bare `## [Unreleased]`
   heading — that heading is the anchor `collate-changelog.mjs`
   inserts under, and the collator fails loudly without it.

2. **Drop the scripts in.** Copy
   `scripts/release/{collate-changelog,check-changeset,extract-section}.mjs`.
   They are plain Node with no npm dependencies, so they work in any
   repo that has Node available in CI — including non-Node projects.
   Skip `scripts/codegen/changelog.mjs` unless you also render the
   changelog inside your product.

3. **Rewrite the skip-list in `check-changeset.mjs`.** The
   `SKIP_PATTERNS` array enumerates budget's "not user-visible" paths
   (`tests/`, `e2e/`, `docs/`, `vite/`, `tsconfig*.json`, …). Replace
   them with your repo's equivalents; this list is the difference
   between a helpful gate and a nagging one.

4. **Wire the CI gate.** Add the `changeset` job from `ci.yml` to your
   CI workflow: `fetch-depth: 0` on checkout (the script diffs against
   the PR base), pass `BASE_SHA` and `LABELS` from the
   `pull_request` event as shown, and extend your `pull_request`
   trigger types with `labeled, unlabeled` so the `no-changelog`
   escape hatch re-runs the check. Create the `no-changelog` label in
   the repo.

5. **Wire the release side.** In your release workflow, after the
   version bump and before the release commit, run
   `node scripts/release/collate-changelog.mjs "$VERSION"` and add
   `CHANGELOG.md .changes/unreleased` to the release commit. Feed
   `extract-section.mjs "$VERSION"` to whatever publishes your release
   notes. If you don't have a release workflow yet, budget's
   `release.yml` is a workable single-job template, but its
   e2e-gate, optional `commit` input, and Pages deploy chain are
   budget-specific — see Caveats.

6. **Document the fragment contract.** Tell contributors (in
   CONTRIBUTING.md or your agents file) when a fragment is required,
   the `type:`/`title:`/`doc:` format, and the rule budget encodes in
   its `write-changeset` skill: a fix to a feature that is *itself
   still unreleased* edits the feature's existing fragment instead of
   adding a `Fixed` sibling — users should never read about a
   regression that never shipped.

7. **Dry-run.** Open a PR touching real code without a fragment and
   watch `changeset` fail with its self-explaining message; add a
   fragment and watch it pass; then cut a release and confirm the new
   `## [X.Y.Z]` section lands, the fragments are deleted, and the
   GitHub Release body matches the section.

## Caveats

- **This is the fragment variant of §8.4, not the conventional-commit
  variant.** If you want the changelog derived from commit history
  with zero per-PR effort, use the zag §10.3 showcase
  (`scripts/generate-changelog.sh`) instead. The trade: fragments cost
  each PR one small file but produce prose users can read; commit
  harvesting is free but reads like a commit log.
- The two workflow files are copied whole for context, and both carry
  budget-specific machinery beyond §8.4: `ci.yml`'s `ci` job is the
  ordinary build/lint/test lane, and `release.yml`'s e2e gate,
  detached-`commit` release path, sanity build, and `deploy` chain
  into `pages.yml` belong to §10.3/§10.4. Lift the `changeset` job and
  the collate/extract steps; treat the rest as scenery.
- `check-changeset.mjs` fires on `pull_request: opened` before anyone
  can label the PR, so a docs-only or CI-only PR predictably fails its
  first run unless every touched path is on the skip-list. Upstream
  handles this by applying `no-changelog` immediately after opening
  such PRs.
- The `doc:` front-matter key and the `feature:` link scheme only mean
  something inside budget's in-app changelog modal. Outside budget,
  either drop `doc:` from your fragment contract or repoint the link
  rendering in `collate-changelog.mjs` at your docs site.
- The collator's front-matter parser is deliberately minimal (flat
  `key: value` lines only) — don't feed it nested YAML.

## Provenance

Refreshed by `.agent/skills/copy-example` from `CHANGELOG.md`,
`.changes/unreleased/`,
`scripts/release/{collate-changelog,check-changeset,extract-section}.mjs`,
`scripts/codegen/changelog.mjs`, and
`.github/workflows/{ci,release}.yml` at `niclaslindstedt/budget@177b1dc`.
