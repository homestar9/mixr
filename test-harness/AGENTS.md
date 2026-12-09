# AGENTS.md (test-harness)

A ColdBox 7 app whose only job is to load Mixr and run its suite. The server's webroot is this
folder, and each `server-*.json` aliases `/moduleroot/mixr` to the repo root, so edits to the module
are live. `config/Coldbox.cfc` registers the module with `invocationPath = "moduleroot"`: the alias
and the invocation path work as a pair, so keep them matched.

Keep `loadApplicationHelpers( force = true )` in `config/Coldbox.cfc`'s `afterAspectsLoad`. Without
it every view-side `mixr()` call fails with "No matching function [MIXR]"; the comment there explains
the load order. The fix belongs to the harness, not to Mixr's `ModuleConfig.cfc`, because real apps
load Mixr before the renderer starts.

## Which module exercises what

Each one reaches `Mixr.effectiveSettings()` by a different route. Put a new spec on the one that
matches.

| Module | Covers |
| --- | --- |
| root (`config/Coldbox.cfc`) | flat manifest set by the host, critical CSS on |
| `modules_app/login` | flat Mix manifest; own `ModuleConfig.cfc` sets only `manifestPath` |
| `modules_app/elixir` | `rev-manifest.json`; own `ModuleConfig.cfc` overrides the prepend settings |
| `modules_app/fooModule` | configured only by the host, under `moduleSettings.mixr.modules.fooModule` |
| `modules_app/vite` | Vite manifest, production |
| `modules_app/viteSpa` | Vite with a hot file and `devMode = true` |
| `modules_app/legacyMix` | 2.x app on the old default path: expects `ManifestNotFound` with the migration hint |

## Specs

- `tests/specs/unit/drivers/`: one driver at a time. `CrossDriverAttributeTest` holds what both
  drivers must agree on.
- `tests/specs/unit/support/`: `ManifestStore`, `HotFileWatcher`, `TagRenderer`.
- `tests/specs/unit/MixrSettingsCascadeTest.cfc`: settings resolution.
- `tests/specs/integration/MixrIntegrationTest.cfc`: through the live app and the global `mixr()`.

Every spec extends `coldbox.system.testing.BaseTestCase` with `appMapping="/"`; there is no shared
base spec.

- Build a driver through WireBox with `initArguments` and the real support singletons. Copy
  `buildDriver()` from `ViteDriverTest`.
- For production behaviour, point `hotFilePath` at a file that does not exist
  (`/tests/resources/vite/__no_hot__`). For dev, use `/tests/resources/vite/hot`.
- Fixtures live in `tests/resources/` (`vite/`, `critical/`, `public/`, `mix-manifest.json`). Add a
  new fixture rather than editing one another spec reads.
- Call `mixr.refresh()` in `beforeAll()` when a spec goes through the facade. Drivers and parsed
  manifests are pinned for the life of the app, so an earlier bundle's state is still there.
