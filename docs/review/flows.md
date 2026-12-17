# Review flow map — ETL-Documentation

The thorough code review (`claude-sessions/standards/code-review.md`) uses this map. A **file pass** reads every file. A **flow pass** traces each flow below end to end, through every file it crosses, and checks the invariants listed against it. When a reviewer finds a flow that is missing, they add it here in the ledger PR.

This repository has no .NET code. It is the MkDocs (Material) site for the Wolfgang.Etl framework, built by `mkdocs build --strict` and deployed to GitHub Pages, plus the fleet changelog and security-alert scripts. Its flows are the reader journeys through the site, the docs build and deploy, and the repository gates.

## Areas

A file belongs to the first area whose pattern it matches. The whole repository is under 10k lines (about 1.5k of them generated `svgbob` SVGs), so it is one area.

| # | Area | Paths | Files | Lines (approx.) |
|---|---|---|---|---|
| 1 | docs-site | `docs/`, `changelog/`, root `*.md`, `LICENSE`, `mkdocs.yml`, `requirements.in` / `requirements.txt`, `.github/`, `scripts/`, `.githooks/`, `.gitignore`, `.gitleaks.toml` | 95 | 9.6k |

## Invariants

| Id | Name | Meaning |
|---|---|---|
| I1 | api-accuracy | Every type, member, option and code sample matches the current published packages (Abstractions 0.29.0 surface: `ExtractorBase` / `TransformerBase` / `LoaderBase`, `ExtractWorkerAsync` / `TransformWorkerAsync` / `LoadWorkerAsync`, `CreateProgressReport`, `CurrentItemCount`, `SkipItemCount` / `MaximumItemCount`, `EtlPipeline`); no obsolete members (`Report.CurrentCount`) and no invented APIs. |
| I2 | sample-correctness | Code samples compile against the package versions they name, follow the fleet C# style (Allman braces, multi-line argument lists, fluent chains with the entry call on its own line), use async I/O, and call `IncrementCurrentItemCount` once per item. |
| I3 | version-consistency | Package names and versions in `installation.md`, library pages and samples agree with each other and with the released packages; library pages stay thin catalog pages that link out to each library's repository, README, examples and releases. |
| I4 | links-and-nav | `mkdocs build --strict` passes: every page is in the `mkdocs.yml` nav, every internal link and anchor resolves, and reference-page anchors linked from other pages exist. |
| I5 | diagrams | Each `docs/assets/*.bob` source has matching `-light.svg` and `-dark.svg` renders that show the same diagram, and pages reference them with `#only-light` / `#only-dark`. |
| I6 | pinned-toolchain | The docs build uses the hash-locked `requirements.txt` (`pip install --require-hashes`) compiled from `requirements.in`, a fixed Python minor, and SHA-pinned actions; `pr.yaml` and `deploy-docs.yaml` share one `build-docs` composite action so they cannot drift. |
| I7 | fail-closed | A gate that cannot evaluate fails: the strict build, the changelog fragment format check, gitleaks, actionlint / zizmor and the alert sweep report a failure instead of passing silently. |
| I8 | least-privilege | Workflows default to `contents: read`; write scopes are granted per job and only where needed (`pages` / `id-token` for the Pages deploy, `security-events` for SARIF upload and autofix, `issues` for the alert sweep); checkouts use `persist-credentials: false`; the job token is passed per command, never written to git config. |

## Flows

| Id | Flow | Path | Invariants |
|---|---|---|---|
| F1 | Getting started | `docs/index.md` → `getting-started/installation.md` → `your-first-etl.md` → `your-first-extractor.md` / `your-first-transformer.md` / `your-first-loader.md` | I1 I2 I3 I4 |
| F2 | Concepts and guides | `architecture.md` (+ `architecture`, `interface-diamond`, `pipeline-type-flow*` diagrams) → `guides/` (pipeline composition, error handling, progress reporting, custom parsers, performance, compressed streams + its diagram) | I1 I2 I4 I5 |
| F3 | Library catalog and API reference | `libraries/` (FixedWidth, DbClient, XML, JSON, TestKit) and `reference/` (extractor, transformer, loader, testkit) → links out to each library's repository, README, examples and releases | I1 I3 I4 |
| F4 | Cookbook | `cookbook/` (file to database, database to file, transform chains) | I1 I2 I3 I4 |
| F5 | Docs build (PR) | `pr.yaml` → `.github/actions/build-docs` (setup-python 3.12 → `pip install --require-hashes -r requirements.txt` → `mkdocs build --strict` over `mkdocs.yml` + `docs/`) | I4 I6 I7 I8 |
| F6 | Docs deploy | push to `main` → `deploy-docs.yaml` → `build-docs` → `upload-pages-artifact` → `deploy-pages` (`github-pages` environment) | I4 I6 I7 I8 |
| F7 | Changelog fragments | `changelog.yaml` → `scripts/changelog.ps1 check` (fragment required only for `src/` changes, which this repo has none of; every fragment's format validated; `no-changelog` label) → `assemble` / `bump` / `dependabot` → `CHANGELOG.md` | I7 I8 |
| F8 | Repository security gates | `secrets-scan.yaml` + `.githooks/pre-commit` (gitleaks, `.gitleaks.toml`) → `actions-audit.yaml` (actionlint, zizmor with `.github/requirements/zizmor.txt`) → `scorecard.yaml` → nightly `security-alerts.yml` → `scripts/security-alerts.ps1` → `dependabot.yml` (pip at `/` and `/.github/requirements`, github-actions) | I6 I7 I8 |
