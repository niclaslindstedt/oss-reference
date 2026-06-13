# budget §11.5 — Deployment slots for web app projects

Reference implementation of [OSS_SPEC.md §11.5](../../../OSS_SPEC.md) as it
appears in [budget](https://github.com/niclaslindstedt/budget) at commit
`7eb3ccc`.

budget is a local-first PWA whose deliverable **is** the deployed web page
(`kind = "webapp"`), so it serves several builds at once from disjoint path
prefixes on a single GitHub Pages domain. These files implement the
three-slot topology the spec mandates: **production** at `/` (the highest
`v*` semver tag, indexed, tracked), **staging** at `/preview/` (current
`main` HEAD, `noindex`, tracker-free), and an optional **branch** slot at
`/branch/` (one manually-parked feature branch on a stable URL). A single
`pages.yml` run builds each slot once with a slot-specific base path and
merges the resulting trees into one Pages artifact; `vite.config.ts` is the
consumer that turns `VITE_BASE_PATH` into per-slot base paths (§11.5.2),
build labels (§11.5.4), and disjoint PWA identity (§11.4.8).

## File layout

```
.github/workflows/
  pages.yml          # the single Pages run that assembles all slots (§11.5.1–.3)
vite.config.ts       # per-slot base path / build label / PWA identity (§11.5.2, .4; §11.4.8)
```

Read `pages.yml` first (it is the §11.5 deliverable), then `vite.config.ts`
to see what each `VITE_BASE_PATH` value the workflow passes actually does to
the build.

## How this sits in budget

- **Repo root.** Both files live at the upstream repo root —
  `.github/workflows/pages.yml` and `vite.config.ts`. The app is a single
  Vite + React package (no monorepo nesting); the same `make build` target
  drives every slot, differing only by the env the workflow sets.
- **One run, several packages.** `pages.yml` is a *single* workflow with one
  `build` job and one `deploy` job. The `build` job runs `make build`
  multiple times in sequence — once per slot, each with a different
  `VITE_BASE_PATH` (`/`, `/preview/`, `/branch/`) — stashes each `dist/`
  under a slot-specific name (`dist-prod`, `dist-preview`, `dist-branch`),
  then merges them into one `dist/` tree (`/`, `/preview/`, `/branch/`) that
  is uploaded as a single Pages artifact and deployed once. Concurrency is
  `group: pages, cancel-in-progress: false` so the merge is never
  interrupted mid-assembly.
- **Production = highest tag, not nearest commit.** The "Resolve production
  tag" step runs `git tag --list 'v*' --sort=-v:refname | head -n1`, *not*
  `git describe`. A hotfix release cut from an older commit tags a commit
  that is not an ancestor of `main`; sorting all `v*` tags by version keeps
  that release served at `/` regardless of ancestry. Before the first
  release tag exists, both lookups come up empty and the workflow falls back
  to serving `main` at `/` with no `/preview/` slot.
- **Three triggers.** `push` to `main` rebuilds staging (and re-emits
  production from the current release tag); `workflow_call` lets the release
  pipeline (§10.3) chain in after tagging `vX.Y.Z`, passing the new tag via
  the `release_ref` input so `/` updates immediately rather than waiting for
  the next push; `workflow_dispatch` is the manual escape hatch and the way
  a branch is parked in `/branch/` (via the `branch_ref` input).
- **The branch slot is stable and persistent.** Its URL (`/branch/`) never
  changes — only what is parked in it does. Because the Pages artifact is
  rebuilt on every push but `branch_ref` dispatches are occasional, the
  parked build is stored on a dedicated orphan branch, `BRANCH_DEPLOY_REF`
  (`branch-deploy`). A `workflow_dispatch` with a `branch_ref` builds that
  ref at `/branch/` and force-pushes the output to the orphan branch; *every*
  Pages run (including plain `main` pushes) rehydrates `/branch/` from the
  orphan branch and carries it forward untouched. So the slot holds whatever
  was last dispatched until the next dispatch overwrites it, and ordinary
  releases never disturb it.
- **Only production is indexed and tracked.** `vite.config.ts` flips
  `IS_PREVIEW` on for every non-production slot, which drives the
  `noindex,nofollow` rewrite in `emitPathAliasWithSeo`, the GoatCounter
  skip in `injectGoatcounter`, and the sitemap/llms.txt suppression. The
  workflow belt-and-braces this by only passing
  `VITE_GOATCOUNTER_ENDPOINT` to the production build (and to the
  no-release-yet fallback build that serves at `/`).
- **Disjoint PWA identity per slot (§11.4.8).** `pwaPlugin()` in
  `vite.config.ts` branches every identity-bearing field on the slot:
  manifest `id` / `scope` / `start_url` (`/` vs `/preview/` vs `/branch/`),
  app `name` / `short_name` (`Budget` / `Budget (preview)` / `Budget
  (branch)`), Workbox `cacheId` (`budget` / `budget-preview` /
  `budget-branch`), and a `navigateFallbackDenylist` so each slot's service
  worker never claims a sibling slot's navigations. This is what lets a user
  install `/`, `/preview/`, and `/branch/` as three separate apps with
  separate storage that don't poison each other's precache.
- **Per-slot build identity (§11.5.4).** `BUILD_LABEL` is
  `<pkg.version>[.<run>][-<suffix>]` — `pre` for staging, `br[-<source>]`
  for the branch slot (with the parked feature-branch name surfaced via the
  `VITE_BRANCH_SOURCE` env the workflow sets, even though the URL is
  stable), and no suffix for production. It is rendered next to the app
  header and emitted into `/version.json` so the update toast (§11.4.4) can
  name the incoming build.
- **Secrets.** All slots pass `VITE_DROPBOX_APP_KEY`,
  `VITE_GOOGLE_CLIENT_ID`, and `VITE_DONATE_URL`; only the production slot
  passes `VITE_GOATCOUNTER_ENDPOINT`. The orphan-branch force-push
  authenticates with the workflow's own `github.token` (needs
  `contents: write`, which the workflow declares).

## How to adopt this in another project

1. **Drop the files in.** Copy `.github/workflows/pages.yml` to the same
   path in the target repo. `vite.config.ts` is budget-specific — adopt it
   as a *pattern*, not a drop-in (see step 3). Both assume a Vite + GitHub
   Pages stack; the slot model itself is stack-agnostic but the env-var
   names (`VITE_*`) are Vite's.

2. **Confirm the §11.5 prerequisites.** This section only applies to
   `kind = "webapp"` projects whose website *is* the product. If your site
   is a docs/marketing/reference surface, you want the single-artifact
   §10.4 `pages.yml` instead (see `examples/cv/10.4`). The slot model also
   leans on the §11.4 PWA shape (manifest, service worker, update toast) —
   adopt that first or the disjoint-identity branching has nothing to act
   on.

3. **Re-point the slot logic in your build config.** budget's
   `vite.config.ts` reads `VITE_BASE_PATH` and derives `IS_PREVIEW`,
   `IS_BRANCH`, `STORAGE_NS`, `BUILD_LABEL`, and the per-slot PWA manifest
   from it. Reproduce that for your framework:
   - **Base path** — every asset URL must root at the slot prefix
     (`base: BASE_PATH` in Vite; `basePath`/`assetPrefix` in Next; the
     `--base-href` flag in Angular).
   - **Indexing + analytics gates** — gate `noindex,nofollow` and the
     analytics snippet on `IS_PREVIEW` so only production at `/` is indexed
     and tracked.
   - **PWA identity** — branch manifest `id`/`scope`/`start_url`, app
     `name`/`short_name`, and the service-worker cache id on the slot, per
     §11.4.8.
   - **Build label** — embed a slot-aware label and surface it to the
     update affordance.

4. **Decide your slot count.** Two-slot (`/` + `/preview/`) is the
   conformant minimum. If you don't need on-device branch review, delete
   the `dispatch`, `Build /branch/`, `Persist /branch/`, and `Rehydrate
   /branch/` steps and the `BRANCH_DEPLOY_REF` env — the `/` + `/preview/`
   topology stays conformant. Keep all three only if a maintainer will
   actually park branches.

5. **Wire the release pipeline in (§10.3).** Add `workflow_call` to your
   release workflow's chain so that after it tags `vX.Y.Z` it invokes
   `pages.yml` with `release_ref: <tag>`. Without this, production at `/`
   only refreshes on the next `main` push rather than at release time.

6. **Set the secrets and `contents: write`.** The orphan-branch persistence
   force-pushes with `github.token`, so the workflow needs
   `permissions: contents: write` (already declared). Add your own build-
   time secrets and make sure only the production build receives the
   analytics endpoint.

7. **Dry-run each trigger.** Push to `main` (expect `/` from the latest tag
   + a fresh `/preview/`); dispatch with a `branch_ref` (expect `/branch/`
   to fill and the `branch-deploy` orphan branch to appear); push to `main`
   again (expect `/branch/` to survive untouched). On a real device,
   install `/` and `/preview/` and confirm they appear as two separate apps.

## Caveats

- **GitHub Pages + custom domain specifics.** budget serves from a custom
  domain (`public/CNAME`), so only the *root* artifact may carry `CNAME` —
  the workflow strips it from the per-slot copies before merging, or Pages
  rejects the upload. If you serve from `niclaslindstedt.github.io/budget/`
  instead, the production base must become `/budget/` and `SITE_URL` in the
  SEO config must follow, or canonicals 404.
- **The branch slot's storage namespace is stable, not isolated per ref.**
  budget keeps `STORAGE_NS = "branch"` constant across feature-branch swaps
  so the installed PWA's data carries forward — which means a branch with a
  breaking schema change will read whatever the previously-parked branch
  wrote. That is a deliberate trade-off for install survival, not a bug.
- **The orphan branch is auto-managed.** `branch-deploy` is force-pushed by
  the workflow and only ever written by it. Don't protect it, don't commit
  to it by hand, and don't be surprised that its history is a single
  rewritten commit.
- **`vite.config.ts` carries far more than slots.** The copied file also
  implements SEO alias emission, sitemap/llms.txt generation, font
  stripping, and GoatCounter injection. Only the slot-relevant pieces
  (`BASE_PATH`/`IS_PREVIEW`/`IS_BRANCH`, `BUILD_LABEL`, `patchAppleTitle`,
  the `injectGoatcounter`/`emitPathAliasWithSeo` gates, `emitVersionJson`,
  and `pwaPlugin`) belong to §11.5/§11.4 — the rest is incidental context.
- **`make build` is the indirection.** `pages.yml` calls `make build`, not
  `vite build` directly. The Makefile target (not copied here) is what
  forwards the `VITE_*` env into the Vite build; adopt an equivalent build
  entry point or inline `npx vite build` in the workflow.

## Provenance

Refreshed by `.agent/skills/copy-example` from
`.github/workflows/pages.yml` and `vite.config.ts` at
`niclaslindstedt/budget@7eb3ccc`.
