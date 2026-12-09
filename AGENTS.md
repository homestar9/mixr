# AGENTS.md

This file loads every session, so it holds only what you need before you open a file. Rules for one
directory live in that directory's `AGENTS.md` (`models/`, `test-harness/`). A directory's file loads
when you **read** a file there, not when you create one, so read a sibling before creating a file.
How to use Mixr lives in `README.md`. What changed and why lives in `CHANGELOG.md`.

## What this is

Mixr is a **ColdBox module** (CFML), published to ForgeBox as `mixr`. Its global `mixr()` helper
turns a logical asset path into the built file's URL, or into full `<script>`/`<link>` tags. It reads
a Vite manifest (with dev-server hot reload) or a flat src-to-dist manifest (Laravel Mix, Elixir,
custom), and can inline per-event critical CSS.

- `helpers/Mixins.cfm` defines `mixr()`. It is a `.cfm` because ColdBox loads application helpers
  as templates.
- `models/Mixr.cfc` is the singleton facade: it resolves each module's settings, pins one driver per
  module, and delegates. `models/MixrScope.cfc` is the module-bound object `mixr()` returns.
- `models/drivers/` holds `ManifestDriver` and `ViteDriver` on `AbstractDriver`. `models/support/`
  holds the shared singletons `ManifestStore`, `HotFileWatcher` and `TagRenderer`.
- `test-harness/` is a ColdBox app that loads the module from the repo root and runs the suite.

## Public contract

Host apps depend on these. Changing any of them is a major version:

- `mixr( asset )` and `mixr( asset, moduleName )` return a path string. `Mixr.get()` stays an alias
  of `path()`.
- Hosts catch these exception types by name: `ManifestNotFound`, `ManifestAssetNotFound`,
  `EntryNotFound`, `MalformedManifest`, `InvalidDriver`, `MalformedCriticalCss`.
- `manifestPath` has one default, `/includes/build/.vite/manifest.json`. A 2.x app still on the old
  `/includes/mix-manifest.json` default gets a `ManifestNotFound` whose message names the fix. That
  error is the migration path: keep the single default and the hint in place of a legacy-path probe.

## Cross-engine

Code runs on every engine in `release.json` (Lucee 5 and 6, Adobe ColdFusion 2023 and 2025, BoxLang
1). These pass on one engine and break on another, and no spec catches them:

- Hand a mutating helper its collector inside a struct: `bag = { out: [], seen: {} }`, as
  `ViteDriver.walkCss` does. Adobe passes arrays by value, so an array argument comes back unchanged.
- Name URL locals `href` or `devUrl`. A local named `url` collides with the URL scope on Lucee 5.
- Strip leading slashes with `reReplace( x, "^/+", "" )`. Lucee 5's `ltrim()` takes no character
  argument.
- Read optional struct keys with `keyExists()` and a ternary rather than the Elvis operator `?:`.

## Commands

All tooling is CommandBox (`box`); there is no npm.

```bash
box server list                      # every engine uses port 60299: run one at a time
box run-script start:lucee6          # also :lucee5, :2023, :2025, :boxlang; and stop:/logs:/forget:
box run-script install:dependencies  # module + test-harness dependencies
box release check                    # find what would stop a release
box release package                  # build and check the zip without publishing
box run-script test:engines          # full suite on every release.json engine (starts/stops servers)
box release gitflow patch            # from develop: release branch, bump, merge, publish (or minor/major)
```

Run specs at `http://localhost:60299/tests/runner.cfm?reporter=text`, narrowed with
`&directory=tests.specs.unit` or `&bundles=tests.specs.unit.drivers.ViteDriverTest`.

Releases need `commandbox-release` installed globally (`box install commandbox-release --system`).
The version lives only in `box.json`; `ModuleConfig.cfc` reads it through `readPackageVersion()`.
The `box.json` `ignore` list decides what ships.

## Conventions

- The maintainer formats code by hand. Leave `cfformat` and `run-script format` unrun.
- Every method, public and private, carries a javadoc block with an `@param` line per argument.
- Gitflow: branch from `develop`; `master` is the release branch.
- When a setting, method or behaviour changes, update `README.md` in the same change. Write it in
  plain English for a developer new to Mixr, with examples, and use regular dashes in place of
  em-dashes.

## Where new knowledge goes

- Silent, untested, and it bites before any file is open: here.
- Tied to one directory: that directory's `AGENTS.md`.
- How a method works, or why a line is the way it is: its javadoc or a comment beside it.
- How to use Mixr: `README.md`.
- What changed: `CHANGELOG.md`, under `## [Unreleased]`. It becomes the release notes.

Name a rule by what it tells the reader to do, and give its reason in a clause.
