# AGENTS.md

Shared GitHub Actions and reusable workflows for Rust extension repos (Oxide/Carbon). Consumers may live in this org or others. Keep everything project-agnostic.

## Layout

- `.github/workflows/` — reusable workflows (`workflow_call` only)
  - `release.yml` — download, build, publish, cleanup; on `main` also runs force-wipe
  - `force-wipe-merge.yml` — first-Thursday Eastern window: compile **our `staging` source** against **Facepunch production (main) DLLs**, then merge into `main`
- `.github/actions/` — composite actions; workflows should stay thin job graphs

- Nested `uses:` for **composite actions** inside this repo: `$/.github/actions/...` (same commit as the running workflow).
- Nested **reusable workflows**: `owner/repo/.github/workflows/file.yml@ref` (e.g. `@main`). `$/` is not reliable here; `continue-on-error` is not allowed on a job that `uses:` a workflow.

## Consumer contract

Callers keep a thin wrapper (triggers, concurrency, permissions). Example:

```yaml
jobs:
  release:
    uses: ilovepatatos-rust/github-workflows/.github/workflows/release.yml@main
    with:
      project: src/MyExtension/MyExtension.csproj
      asset: Oxide.Ext.MyExtension.dll, Carbon.Ext.MyExtension.dll
      targets: oxide, carbon
      publicize: false
      keep_versions: 3
    secrets: inherit
```

Pin `@main` or a tag/SHA. Prefer a version tag once this repo is versioned.

### `release.yml` inputs

| Input | Required | Notes |
| --- | --- | --- |
| `project` | yes | Repo-relative `.csproj` path (build + `bin/` root only) |
| `asset` | yes | Comma-separated **file names** to publish, not paths |
| `targets` | no | Default `oxide, carbon`. See targets below |
| `publicize` | no | Default `false` |
| `keep_versions` | no | Production (or staging) releases to keep. `-1` skips cleanup |

Consumer repos must have `download-dependencies.ps1` at the repo root and MSBuild configurations matching `Directory.Build.props` (`1. Main` … `6. Carbon Staging`).

## Targets

Comma-separated: `rust`, `rust-staging`, `oxide`, `oxide-staging`, `carbon`, `carbon-staging`.

- `channel: auto` (release build): on `refs/heads/staging`, unsuffixed names become `*-staging`
- `channel: production` (wipe compile): strips `-staging` so **our staging code** is built with production MSBuild configs (`3. Oxide`, `5. Carbon`, …) and production deps (`rust+oxide+carbon`). That is Facepunch **main**, not `rust-staging`.
- Mixed production + staging in one list downloads deps script `all`

Deps scripts are composed as `rust` / `rust-staging` plus `+oxide` / `+carbon` as needed.

## Actions

| Action | Role |
| --- | --- |
| `parse-targets` | Targets → deps script + pipe-separated MSBuild configurations |
| `download-dependencies` | Runs consumer `download-dependencies.ps1` |
| `build-extension` | `setup-msbuild` + restore/build each configuration, `Platform=Windows` |
| `publish-release` | Sequential `vN` / `vN-staging` tags; GitHub release `vN` or rolling `latest-staging` |
| `cleanup-releases` | Prune extra GitHub releases **for the current channel only** |
| `check-force-wipe` | First Thursday 12:00–15:00 America/New_York |
| `check-staging-branch` | Whether `origin` has a `staging` branch |
| `compile-staging-production` | Checkout **our** `staging`; download **production** game DLLs; build; merge only if this succeeds |
| `merge-staging` | Best-effort `staging` → `main`; missing branch / conflicts / push failure must not fail |

## Release / wipe behavior

- Publish and cleanup must succeed independently of wipe. A job that **calls** a reusable workflow cannot set `continue-on-error` (GitHub rejects the file). Inner wipe jobs (`build-staging`, `merge`) already use `continue-on-error`. The main build uses `always() && !cancelled()` so it still runs if wipe fails.
- Wipe merge is skipped if there is no `staging` branch or the window is inactive.
- **Wipe compile uses Facepunch main DLLs.** Assumption: Facepunch has merged their staging into main. `compile-staging-production` checks out *our* staging, downloads `rust+oxide+carbon` (never `rust-staging+…`), and builds production configurations. If that fails, `staging` is not merged and `main` is still rebuilt against those same prod DLLs.
- Merge runs only when `compiled == true`.
- Staging GitHub releases: keep `latest-staging`; keep `vN-staging` **git tags** for numbering (`gh release delete` without `--cleanup-tag` for those).
- Main cleanup only deletes `vN` production releases. Staging cleanup only deletes staging releases. Never cross the streams.
- `keep_versions < 0` skips the cleanup job.

## Conventions for changes

- No consumer project names, DLL names, or org-specific paths in actions/workflows. Examples use `src/MyExtension/MyExtension.csproj`.
- Put reusable **steps** in `.github/actions/`. Put **job graphs** (needs/if/runners) in `.github/workflows/`.
- New actions: `action.yml` only, explicit inputs, `github.token` defaults where a token is needed.
- Windows PowerShell steps: write `GITHUB_OUTPUT` with `Add-Content` (avoid `>>`, which can be UTF-16).
- Composite action `publicize` is a string `'true'`/`'false'`; parse with `[System.Convert]::ToBoolean`.
- Asset lookup: exact file names in each selected configuration’s `bin\Windows\<config>\net48\` folder.

## Do not

- Infer publish asset names from the `.csproj` file name
- Fail the production release because wipe/merge failed
- Put `continue-on-error` on a job that `uses:` a reusable workflow
- Use `./.github/workflows/...` from a reusable workflow called by another repo (that path is the **caller’s** tree)
