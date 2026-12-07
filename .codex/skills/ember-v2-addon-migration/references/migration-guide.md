# Migration implementation guide

## Contents

- [Baseline and codemod audit](#baseline-and-codemod-audit)
- [Exports and resolver registrations](#exports-and-resolver-registrations)
- [Authoring, dependencies, and types](#authoring-dependencies-and-types)
- [Styles, assets, and consumer integration](#styles-assets-and-consumer-integration)
- [Vite and Embroider consumers](#vite-and-embroider-consumers)
- [Test app and Storybook](#test-app-and-storybook)
- [Consumer rollout](#consumer-rollout)
- [Workspace commands and coverage](#workspace-commands-and-coverage)
- [CI and release](#ci-and-release)
- [Runtime configuration and macros](#runtime-configuration-and-macros)
- [Optional shared generators](#optional-shared-generators)
- [Validation and operational failures](#validation-and-operational-failures)

## Baseline and codemod audit

Capture the current package exports, app registration inventory, build-hook
responsibilities, supported Ember scenarios, and baseline check results. Inspect
the active branch and local diff so later changes to Rollup, Storybook, or
coverage are incorporated. The sibling Hyperevents, UEdit, Hypermarket, and OSS
repositories illustrate different contracts and may have advanced since their
original migrations.

The verified codemod baseline is `ember-codemod-v1-to-v2@4.1.1`, run under Node 24. Confirm another version's behavior if changing that baseline. Immediately
review the generated dependency manifests, lockfile, registry/auth config,
supported Ember range, lint policy, test app name, public imports, and app
registrations. Replace generated `@ijlee2-frontend-configs/*` references with the
repo's Upfluence configuration. Restore private dependencies omitted by the
codemod and declare any newly required direct dependencies.

A migration branch usually lives for weeks while feature PRs keep landing on the
default branch. Merge the default branch in regularly rather than letting it
drift. Git's rename detection loses files that the codemod moved from `addon/`
to `src/` and the migration then edited, so port those changes by hand. List
the default branch's changes under `addon/`, `app/`, and `tests/dummy` since
the last sync and check each against its new location.

## Exports and resolver registrations

Maintain two inventories. Package exports define consumer imports. App
re-exports define resolver registrations in the consuming application. An
importable utility or private base class need not be registered in the app.
Components that alias another component still need their original resolver
paths if that contract is retained.

Prefer namespace wildcards for public modules controlled by Rollup. The
following fragment assumes these modules and aliases exist. Apply the same
mapping to the other public namespaces the addon actually supports.

```json
{
  "exports": {
    "./components/*": {
      "types": "./declarations/components/*.d.ts",
      "default": "./dist/components/*.js"
    },
    "./helpers/*": {
      "types": "./declarations/helpers/*.d.ts",
      "default": "./dist/helpers/*.js"
    },
    "./utils/*": {
      "types": "./declarations/utils/*.d.ts",
      "default": "./dist/utils/*.js"
    },
    "./utils": {
      "types": "./declarations/utils/index.d.ts",
      "default": "./dist/utils/index.js"
    },
    "./test-support": {
      "types": "./declarations/test-support/index.d.ts",
      "default": "./dist/test-support/index.js"
    },
    "./_app_/*": "./dist/_app_/*",
    "./components/private/internal-base": null,
    "./package.json": "./package.json"
  },
  "typesVersions": {
    "*": {
      "utils": ["declarations/utils/index.d.ts"],
      "test-support": ["declarations/test-support/index.d.ts"],
      "*": ["declarations/*"]
    }
  }
}
```

A wildcard matches nested subpaths. Null entries can exclude specific internal
paths covered by it. Test runtime and declaration resolution under the target
consumer's TypeScript resolver because `typesVersions` can expose paths
differently from conditional exports. Preserve real directory aliases,
test-support subpaths, styles, CommonJS utilities, and shim entrypoints as
explicit exceptions. Add a root `.` export and root `types` only when there is a
real root entrypoint. Keep `./_app_/*`, or a `./*` wildcard into `dist` as in
Hyperevents, so every `ember-addon.app-js` target resolves through `exports`.
Classic consumers never check it. Embroider and Vite consumers fail with
"app-js refers to ./dist/_app_/… but that module is not accessible from outside
the package", which blocked every Upfluence app on UEdit 4.1.0. Verify the
generated `app-js` paths against the export patterns.

Rollup config owns emitted entrypoints and registrations. A relevant plugin
fragment is shown below. The helper name and named exports illustrate a rule
that must come from the target addon's inventory.

```js
const plugins = [
  addon.publicEntrypoints(['**/*.js', '**/*.ts'], {
    exclude: ['**/*.stories.*']
  }),
  addon.appReexports(['components/**/*.js', 'helpers/**/*.js', 'modifiers/**/*.js', 'services/**/*.js'], {
    exclude: ['components/**/private/**'],
    exports(filename) {
      if (filename === 'helpers/format-value.js') {
        return ['default', 'formatValue'];
      }
      return ['default'];
    }
  })
];
```

Extend the globs for existing initializer, decorator, or other registrations.
Preserve named-only exports and alias modules where supported. OSS later
deliberately narrowed app registrations to defaults and removed utility app
re-exports. That was a reviewed API change, not a consequence of v2 authoring.
Express the chosen contract with Rollup rules rather than a second JSON
inventory. Wildcard package exports also let generators add modules without
editing package metadata.

Each re-exported name must be a value the module really exports. Vite consumers
bundle with Rolldown, which fails on a missing or type-only binding where
webpack only warned. OSS's old hand-written registration list re-exported a
`transitionTo` helper that didn't exist and a default from the abstract
`wizard/base-step`, which only has a named export. Exclude such modules from the
globs, never list type names in the `exports` rule, and diff the generated
`app-js` against the inventory: a removed entry is consumer-visible.

## Authoring, dependencies, and types

Use `addon-main.cjs` with `addonV1Shim(__dirname)` from `@embroider/addon-shim`.
The package's `ember-addon` metadata declares version `2`, type `addon`, and
main `addon-main.cjs`. Publish the shim, `dist`, and `declarations` in `files`,
alongside the addon's stylesheet, utility, translation, and asset directories
where present.

Convert package self-imports inside `src` to relative, extensionless imports.
A reference to the package's own public path may resolve through exports to
missing `dist` during a clean build. Test app and story imports should resolve
through the built public package.

Use nodeResolve with `.ts`/`.js`, Babel TypeScript stripping,
`@embroider/addon-dev/template-colocation-plugin`, the matching template
compilation and decorator transforms, `addon.hbs()`, and
`addon.declarations('declarations')`. Keep the established plugin order. Build
with `rollup --config`, including from `prepack`. A typecheck-only command can
use Glint or `tsc --noEmit` according to the existing template environment.

Choose types based on consumer support. The Ember 3.28 migration used compatible
4.x DefinitelyTyped declarations with only the direct packages needed in each
workspace package. Modern Ember migrations may use `ember-source/types`.
Copying a modern sibling's type setup can silently raise the consumer baseline.
Verify component, helper, service-registry, and modifier signatures against the
chosen declarations and modifier major.

Audit imports in runtime, test support, build utilities, and tooling. Declare
consumer-owned singletons such as Glimmer or Ember Intl as compatible peers
with development dependencies where appropriate. Declare ordinary runtime
libraries as dependencies. Optional test-support peers still need explicit
installation in consumers that use those helpers. Respect pnpm's dependency
isolation when resolving shared lint config and native build tools.

OSS learned where the peer line sits the hard way. As dependencies,
`@glimmer/component`, `@glimmer/tracking`, and `ember-intl` nested a v1 Glimmer
1.x copy that broke an app on Glimmer 2, so they became peers. Helper addons
that templates reach by name, such as `ember-truth-helpers` and
`@ember/render-modifiers`, went the other way: as peers they weren't
registered in apps that lacked them (27 of 31 tests failed in one app). They
stay dependencies, on their v2 releases. A library the addon configures
globally, such as DOMPurify with OSS's hooks, stays behind an addon export
(`sanitizeHtml`): a consumer's own `dompurify` import resolves to another copy
without the hooks.

Ignore `dist`, `declarations`, copied README/LICENSE, caches, coverage, and
analyzer output in the relevant lint/format configs as well as Git. Keep
required generated output in the publish `files` list.

## Styles, assets, and consumer integration

Preserve the complete LESS/CSS hierarchy and umbrella import order unless style
colocation was separately requested. Publish a stable stylesheet subpath such
as `./styles/*` and document the consumer entrypoint. An authoring migration
must account for styles previously delivered by a v1 build hook. Verify the
actual UI so a passing JavaScript build cannot hide missing CSS.

For LESS imports from addon dependencies under pnpm, resolve the dependency
from an addon-owned Node utility. `require.resolve('bootstrap/package.json')`
inside that utility locates the actual dependency. Derive the containing
directory for the consuming compiler's `paths`. A hardcoded
`<addon-root>/node_modules` path may work in a workspace link but fail in an
installed package.

OSS ships its stylesheets as raw LESS at the package root, outside `dist`, with
`"./styles/*": "./styles/*"` in `exports`. Its helper is exported as
`@upfluence/oss-components/build/less-paths.cjs`:

```js
// classic consumer, ember-cli-build.js
const { ossLessPaths } = require('@upfluence/oss-components/build/less-paths.cjs');

new EmberApp(defaults, {
  lessOptions: { paths: [...ossLessPaths(), 'node_modules'] }
});
```

The v1 addon merged its `app/styles` into each consumer's styles tree, which
let consumers write `@import 'oss-components'` or point at
`@upfluence/oss-components/app/styles/...`. Both break after the migration, in
apps, in engines, and in other addons' stylesheets (Hypertable's bare import
needed a host `paths` entry). Each engine compiles its own styles through its
own `lessOptions`, so it needs the helper too. Vite consumers compile LESS with
Less 4: they need `math: 'always'` for Less 3 division semantics, and OSS pins
Less 4.2.2, since 4.9 fails on `rgb(from …)` with that setting.

Component-level styles are optional and need their own decision. OSS adopted
`rollup-plugin-styles` in inject mode, as in Hypermarket, for new component
styles only:

```js
plugins: [
  // …
  addon.dependencies(),
  styles({ url: false }),
  babel({ babelHelpers: 'bundled', extensions: ['.js', '.ts'] })
  // …
]
```

A component's `import './x.less'` is compiled into its JS and injected into
`<head>` at runtime, with `url()` left for the addon's public assets. Never move
rules out of the global stylesheet, which stays complete for consumers, and
import from it only with `@import (reference)`. The plugin's peer range still
says Rollup 2 but works with Rollup 4. `rollup-plugin-styler` is its maintained
fork. With no style imports, the build output is unchanged.

When extraction of FontAwesome is approved, keep its version/revision, CSS
ordering, and matching fonts explicit in the consumer, test app, and Storybook.
Record existing duplicate imports or broken asset references when evaluating
visual or bundle differences. Decide ownership of each old `treeForPublic` or
`included` responsibility, including hooks the user already declared removed.

Publish translations and addon-owned assets. Use `addon.publicAssets()` and
inspect resulting `public-assets` mappings for the original namespaced URLs.
Keep owned asset-map service/helper and sanitization behavior. Consumer manifest
injection belongs in an explicit build utility when it was previously implicit
in addon hooks. Document required consumer setup and competing addon removals
for that contract. OSS exports one adapter per build: `injectAssetMap` from
`build/classic-asset-map.cjs` wraps a classic app's tree, and `assetMap()` from
`build/vite-asset-map.mjs` is a Vite plugin. Every Vite build hashes `public/`
images, test builds included, so tests resolve expected URLs through the
asset-map service. Storybook builds with a relative base, which the plugin
rejects: filter it out there and inject a disabled map.

Absolute asset URLs in shipped code, such as
`url('/@upfluence/oss-components/assets/fonts/…')` in LESS or a hardcoded
`/@upfluence/<addon>/…` string in a template, are rewritten onto the CDN by
classic fingerprinting but stay root-relative under a Vite CDN `base`. There
they 404 on the page host. OSS's fix (upfluence/oss-components#752, open when
this was written) keeps classic output byte-identical. Its LESS reads an
`@oss-assets-root` variable that defaults to `/@upfluence/oss-components/assets`
and that `assetMap()` sets through `modifyVars` in builds. Template and JS
strings go through the asset-map service or helper. Apply the same split to an
addon that ships asset URLs.

## Vite and Embroider consumers

Upfluence apps move to Vite (`@embroider/vite`) one by one, and an app can only
move once every addon it compiles builds under Embroider's static resolution
and Rolldown. Classic consumers tolerate all of the problems below, so they
survive a migration that only runs the classic test app. Moving apps from
`ember-auto-import` to Vite on OSS 5 surfaced each of them in UEdit,
Ember Identity, Ember Influencer, Hypertable, or Hyperstream. Fix them in the
addon. The consumer-side escape hatches (`allowUnsafeDynamicComponents`,
`shimMissingExports`, `loader.js`) are temporary, per app.

Dynamic component invocation. Embroider resolves invokables statically and
rejects `{{component el}}`, `{{component this.name}}`, or
`{{component (concat "prefix/" this.kind)}}` ("Unsafe dynamic component").
Map the addon's own names to imported classes, resolve names a consumer passes
through the owner, and invoke values with angle brackets:

```js
import BoldTrigger from './default-triggers/bold';

const TRIGGERS = { 'default-triggers/bold': BoldTrigger };

triggerComponent(trigger) {
  if (typeof trigger !== 'string') return trigger;
  return TRIGGERS[trigger] ?? getOwner(this).factoryFor(`component:${trigger}`)?.class;
}
```

```hbs
{{#each this.toolbarComponents as |Trigger|}}
  <Trigger @editor={{this.editor}} />
{{/each}}
```

Keep accepting the old string arguments so consumers don't change.
`ensureSafeComponent` from `@embroider/util` is the alternative for the owner
lookup.

App re-exports. v2 addons follow the `appReexports` rules above. v1 addons that
a migration leaves for later still break Vite apps through their `app/` tree. A
re-export of a module that no longer exists has no escape hatch (Ember Identity's
`app/authorizers/*`, Ember Influencer's `app/utils/format-merge-fields.js`).
A re-export of a type (`export { default, AddonSpec } from …` where `AddonSpec`
is a type) fails with `MISSING_EXPORT`.

Explicit dependencies. Under Embroider an addon may only import its
`dependencies` and `peerDependencies`. Shipped code must not import
devDependencies or test-app modules. Colocated stories are compiled as addon
files too: OSS replaced `storybook/actions` with `fn()` from `storybook/test`,
which the test app's Storybook resolves for them, and pointed stories at the
addon's own test support instead of `test-app/...` modules. Never add
`storybook` to the addon's dependencies or peers.

AMD vendor shims. Without `loader.js`, a dependency that `app.import`s a vendor
file calling `define(...)` throws `define is not defined` at boot. Ember
Identity's `@ember/jquery` dependency does this in every app that uses it. Drop
such dependencies or move to releases without the shim.

ESM interop. Rolldown resolves the ESM entry, which may have no default export.
`import d3 from 'd3'` became `undefined` and crashed Ember Influencer's charts.
Use `import * as d3 from 'd3'`. Webpack's interop had hidden it.

Test support. `sinon` before 15.2 points bundlers at its Node build through the
`browser` field. Require `sinon >= 15.2.0` as the optional peer, as OSS does, and
tell consumers to declare it.

To check, move the test app to Vite or build a Vite app against the packed or
linked addon. The local `setup-vite` skill's preflight, where available, walks
every Ember addon an app compiles and reports these problems per addon.

## Test app and Storybook

Move the dummy app into a standalone package consuming the built addon. Update
its module prefix, HTML references, resolver/config paths, translations, and
initializer loading. Relocate app-only helpers and pair the old
`app/templates` files with their component classes. Exercise resolver aliases,
named exports, relocated templates, translations, and runtime initializers.

Preserve the requested template format. Paired `.ts`/`.hbs` components and
`hbs` rendering tests work with v2 authoring. Adopting `.gts`, a new Glint
environment, or generated template registries is separate work.

Keep Storybook config in the test app. Colocated stories can stay beside addon
components if Rollup entrypoints, declaration input, and published files all
exclude `**/*.stories.*`. Configure test-app discovery explicitly. Stories can
import exported constants and types through compiled package paths. Build the
addon first. Verify both a production test-app build and Storybook build with
the existing framework and stylesheet setup.

Tests import the addon through its public package paths
(`@upfluence/<addon>/components/...`), not the test app's namespace, which only
proves the re-exports. OSS moved the tests that still imported from
`test-app/...`.

Moving the test app to Vite is a separate step, done after the migration in
OSS. It brings the Storybook move with it, because `@storybook/ember` and
`@storybook/ember-cli-storybook` need the classic build. OSS moved to
`ember-storybook` (Storybook 10, Vite builder, Node 24 or later), kept its
legacy `{ template, context }` stories through an adapter decorator, and
injected the app's head with a `pre` `transformIndexHtml` plugin. A
`resolve.alias` for `storybook/test` covers `storybook build` but not Vite's
dependency scan. Use a `pre` resolver plugin, also registered in
`optimizeDeps.rolldownOptions.plugins`. The local `setup-vite` skill's addon
mode covers the move.

## Consumer rollout

The test app can't show what changes for consumers. Build at least one real
consumer against the migrated package, from a packed tarball or with
`pnpm link`, before calling the migration done. A classic app with engines and
other addons that import the addon's styles exercises the most. OSS's run in
Upfluence Web found the `app/styles` import path, an engine's missing LESS
paths, and Hypertable's bare `@import`, none of which the test app could hit.

Write each consumer step in the README under "Breaking migration changes". OSS's
list covers the new `styles/` paths, consumer-owned FontAwesome, canonical
imports instead of `addon/...`, TypeScript `paths` to remove, peers to declare,
the `sinon` floor, `sanitizeHtml` instead of a direct DOMPurify import,
default-only app re-exports, internal modules that are no longer importable,
and removed enums. Link the build utilities consumers must wire, such as the
asset-map adapters.

Developers used to editing `node_modules/@upfluence/<addon>/dist` in an app for
debugging. Classic consumers keep that through `autoImport.watchDependencies`.
Stylesheet edits there still need an `ember serve` restart. Vite consumers
pre-bundle dependencies and ignore those edits unless the app opts in with
`optimizeDeps.exclude` plus a `server.watch.ignored` negation for the package,
a workaround Vite doesn't document. `pnpm link` stays the documented way for
longer work.

Release order follows dependencies. Fixes that unblock Vite consumers ship
before the apps move, and the PR description names the blocked apps.

## Workspace commands and coverage

Use root orchestration with `typecheck` throughout. The minimal script example
below assumes existing addon and test-app package scripts. Insert any existing
addon build-test suite between addon build and Ember tests.

```json
{
  "scripts": {
    "build": "pnpm --filter <addon-package-name> build",
    "typecheck": "pnpm --filter <addon-package-name> --filter test-app typecheck",
    "test": "pnpm build && pnpm --filter test-app test:ember",
    "test:coverage": "COVERAGE=true pnpm test",
    "start": "pnpm --workspace-root run --color --parallel --stream \"/^start:.*/\"",
    "start:addon": "pnpm --filter <addon-package-name> start",
    "start:test-app": "pnpm --filter test-app start"
  }
}
```

The addon's `start` runs Rollup watch and the test app's `start` serves the app.
Check that root startup launches both and interruption stops both. Align
Makefile targets and optional hooks with these commands.

Coverage must be enabled while Rollup builds the addon. In its Babel config,
append the installed coverage helper's plugins to the existing configuration.

```js
const emberCliCodeCoverage = require('ember-cli-code-coverage');

module.exports = {
  plugins: [
    // Keep the addon's existing transforms here.
    ...emberCliCodeCoverage.buildBabelPlugin()
  ]
};
```

Running only test-app coverage can leave the addon uninstrumented. Both Sonar
CI and the local report script must call root `pnpm test:coverage`, propagate
failures, and check a newly produced LCOV file before scanning. A nonempty
report still needs actual addon source records. Resolve or normalize `SF:`
paths against the workspace so Sonar can find `packages/<addon>/src` files.
Fail on missing records or unresolvable paths. Clear stale reports before
validation so an earlier successful run cannot mask missing submission.
Update `sonar.sources`, `sonar.tests`, the LCOV report path, and the TypeScript
config paths in `sonar-project.properties` together with the CI/report scripts.

For test stacks that submit coverage asynchronously, wait for the real
submission before closing the browser. OSS's Vite test app required
`Testem.afterTests` with its completion callback after lazy-loading addon
modules and awaiting `sendCoverage()`. An async `QUnit.done` callback alone did
not keep Testem alive. Use the existing classic integration when it already
handles this lifecycle.

Rebuild with coverage disabled before packing normal output and check that
instrumentation did not leak into the package.

## CI and release

Use the Upfluence composite action for checkout, Git authentication, pnpm/Node
setup, and frozen installation.

```yaml
- uses: upfluence/actions/setup-js@master
  with:
    github-token: ${{ secrets.PAT_TOKEN }}
    node-version: ${{ vars.NODE_VERSION }}
    pnpm-version: ${{ vars.PNPM_VERSION }}
```

Provide `GITHUB_TOKEN` and `GIT_TERMINAL_PROMPT: '0'` for later Git dependency
installs, including Ember Try. Retain required FontAwesome registry tokens and
publication/deployment credentials. Remove redundant SSH-agent bootstrap.
Avoid a `packageManager` version that conflicts with `vars.PNPM_VERSION`.
Confirm the organization Node setting satisfies the chosen tools' engines.

Build the addon before lint and typecheck, then run the supported Ember
compatibility scenarios from `packages/test-app`. For a retained Ember
3.28/4.12 contract, keep both scenarios. A different supported baseline needs
its own compatible scenarios. Preserve branch/tag triggers and gate publication
and deployment on the checks and tests.

Use root release-it with `@release-it-plugins/workspaces` and the published
manifest under `packages/<addon-name>`. Update tag naming and additional
manifests to match the existing release convention. Publish from the addon
package directory. Keep hooks opt-in and update Storybook/deployment paths.
Validate packaging and release wiring with dry-runs in the requested scope.

## Runtime configuration and macros

When moving an existing build-time configuration contract to macros, preserve
its names, defaults, and consumer overrides. Addon-owned defaults belong in
`addon-main.cjs` under `@embroider/macros.setOwnConfig`. Consuming apps supply
app-owned values through `setConfig` using the addon package name. Runtime code
reads `getOwnConfig()`.

Hyperevents uses `buildEnv` defaulting to `process.env.BUILD_ENV ?? 'staging'`
and `activityUrl` defaulting to
`process.env.ACTIVITY_URL ?? 'https://activity.upfluence.co/'`. Consumers supply
`parentAppVersion`, whose runtime fallback is `'unknown'`. These are
Hyperevents defaults, not new requirements for other addons.

Remove configuration singletons and config-loading initializers when macros
fully replace their responsibility. Preserve other initializer responsibilities
such as service overrides or sanitization. If configuration must remain
mutable at runtime, resolve that contract before replacing it with build-time
macros. Keep README examples aligned with the actual configuration owner.

## Optional shared generators

Use `@upfluence/ember-blueprints` when generator support is requested. Inspect
the shared repository's current branch, scripts, and templates. OSS introduced
it from `git+https://github.com/upfluence/ember-blueprints.git#pn/generators-support`.
Use the agreed branch or published version and record its resolution in the
lockfile.

For Git installation, verify a fresh pnpm install builds the CLI and includes
templates through the package's build lifecycle. Allow that package's build in
`onlyBuiltDependencies` where pnpm requires it. Ensure credentials needed by
the tool's own bootstrap are available. Validate frozen reinstall and avoid
packageManager/CI version conflicts.

Configure the addon and test-app roots in `ember-blueprints.config.mjs`, then
add root `generate` and `destroy` scripts invoking the shared executable.
Stories default to disabled in the shared tool. Enable them per repository
when desired. Match component format, helper wrappers, and modifier signatures
to the consuming addon.

Generators create/remove entity files. Static wildcard exports and existing
Rollup globs handle discovery. Check nested names, optional stories, dry runs,
generation/destruction round trips, and collisions with existing `.js`
siblings in mixed JavaScript/TypeScript trees. Validate generated files through
the installed executable and the addon's own declaration/test setup.

## Validation and operational failures

After updating dependencies and lockfile, verify a frozen installation and a
build without preexisting `dist` or `declarations`. Run the user-authorized
checks, supported Ember scenarios, production test-app build, and Storybook
build. Use focused contract assertions or a temporary consumer to cover
aliases, named exports, templates, translations, initializers, and styles where
they are affected. Check package and declaration resolution in the actual
packed tarball. Check CommonJS entrypoints with Node resolution, not only
TypeScript resolution. Keep consumer rollout and benchmark fixtures outside
the addon unless explicitly requested.

Review normal packed contents and coverage records rather than treating
successful test exit or `npm pack --dry-run` alone as sufficient evidence.
Reuse existing verification tools and one-off checks as appropriate. A new
dedicated publishing/package test suite is not a migration prerequisite.

Diagnose native Rollup package, registry, port-binding, and disk failures at
their source. Use a tool-compatible runtime and correct platform dependencies
instead of blindly copying the old Hyperevents Node 20 workaround. Retain
private dependencies and repair their setup or compatible versions. Keep
deferred checks visible in the final report.
