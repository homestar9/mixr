# AGENTS.md (models)

`Mixr.cfc` owns settings and driver choice, each driver owns resolution and its own caches, and
`TagRenderer` owns HTML. How settings resolve is in the `effectiveSettings()` docblock; how
`driver: "auto"` decides is in `resolveDriverName()`. This file holds the rules that span files.

## Add a public method in five places

`Mixr.cfc`, `MixrScope.cfc` (each forwarder is written out, nothing is proxied), both drivers (or
`AbstractDriver`), and the README "Fluent methods" table. No interface enforces driver parity, so a
missed spot fails only when called. Cover it in `ViteDriverTest` and `ManifestDriverTest`.

## Keep every module's settings self-contained

- Declare a default only in `Mixr.systemDefaults()`; `ModuleConfig.cfc` ships an empty settings
  struct on purpose. A new key also goes in the README configuration table.
- Settings resolve per module: system defaults, then the module's own settings, then the host's
  `moduleSettings.mixr.modules.<name>`. Nothing inherits from the root app, because a host's
  `devMode = true` would make an installed module emit dev-server URLs it has no server for.
  `MixrSettingsCascadeTest` guards this.
- Substructs (`cache`, `criticalCss`) merge key by key through `mergeInto()`, so a partial override
  keeps the other defaults.
- Read a submodule's settings through the `coldbox:moduleSettings:<name>` WireBox DSL. `Mixr.cfc`
  stays a plain component with no `FrameworkSupertype` parent.

## Keep the hot path free of disk I/O

After warmup a `mixr()` call is struct lookups and cache hits; drivers are pinned per module for the
life of the app. Put any new derived driver cache where `AbstractDriver.clearCaches()` empties it,
since `ManifestStore.onReload` fires that when a dev manifest changes.

## ViteDriver

- Read only `file`, `css` and `imports` from a manifest node. Leave `dynamicImports` unwalked: lazy
  chunks stay out of the eager CSS and modulepreload output.
- Build every production URL through `assetUrl()`, which applies `buildPath` and, when
  `prependModuleRoot` is on, the module root. `prependPath` belongs to `ManifestDriver` alone,
  because a Vite manifest already places files under `buildPath`. Dev-server URLs are absolute and
  skip `assetUrl()`.
- Stitch `criticalCss` onto each `bundle()` result outside the `_bundles` cache. It varies by event
  and by the file's mtime.

## Critical CSS

- `tags()` and `cssTags()` set `mixr:criticalInlined:<module>` only when that call actually emits an
  inline `<style>`, so a `skipCritical` or critical-less call never suppresses a later real one.
  `bundle()` and `criticalCss()` are pure reads; only `criticalCss( event, { markRendered: true } )`
  sets the flag.
- When `readCriticalCss()` returns `""`, output must match the standard tags byte for byte.
- Inline CSS is written unescaped, so `readCriticalCss()` rejects a file containing `</style>`
  (`MalformedCriticalCss`). Give any new source of inline CSS the same check.

## TagRenderer

- Escape attributes here, and only here. Drivers pass raw values.
- `options.attributes` decorate the tag the entry renders: a JS entry's `<script>`, or a CSS-only
  entry's stylesheet `<link>` (the `cssAttrs` gate). `cssTags()` applies them to every stylesheet
  link, which is how a JS entry's imported CSS gets attributes. The inline `<style>` takes none.
  README "HTML attributes" states this for users: change both together.
