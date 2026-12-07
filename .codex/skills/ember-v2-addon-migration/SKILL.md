---
name: ember-v2-addon-migration
description: Migrate or review classic Ember addons using Upfluence's v2 authoring pattern, including pnpm workspaces, Rollup exports and resolver registrations, declarations, test apps, coverage, CI, and packaging.
---

# Ember v2 addon migration

Migrate authoring and packaging while preserving the addon's supported consumer
contract. Hyperevents, UEdit, and OSS Components provide examples of different
parts of this workflow. Inspect their current files and relevant migration
commits before borrowing a pattern. Their later Ember upgrades, Vite adoption,
and style or Storybook modernization are separate choices.

Use the [implementation guide](references/migration-guide.md) for export and
Rollup examples, build and coverage orchestration, CI authentication, macro
configuration, Vite consumer fixes, consumer rollout, and optional generator
setup. Read the relevant sections as those parts of the migration arise.

## Establish the migration contract

- Inspect the active checkout, branch, working diff, and existing Rollup config.
  Reconcile local changes before proposing a replacement for existing work.
- Inventory canonical package imports and directory aliases separately from app
  resolver registrations. Include named exports, component aliases, initializers,
  test support, app-only helpers, and templates under `app/templates`.
- Record supported Ember versions, declaration families, styles and import
  order, translations, public asset URLs, dependency ownership, and every v1
  build hook's responsibility.
- Agree which contracts are deliberately changing. Keep framework upgrades,
  consumer rollout, template-tag adoption, style colocation, and publishing
  within the user's requested scope. Treat an approved removal of a hook as a
  removal rather than rebuilding it in another form.
- Inspect workspace commands, Storybook, Makefile, optional hooks, release-it,
  CI triggers and dependencies, registry/auth configuration, and Sonar paths.
- Expect the default branch to keep moving during a long migration. Sync it
  into the migration branch regularly and port changes made under `addon/` or
  `app/` to their new `src` locations. Rename detection misses files that the
  codemod moved and the migration then edited.

## Codemod and immediate audit

`ember-codemod-v1-to-v2@4.1.1` under Node 24 was verified in these migrations.
Use this known baseline or verify another version explicitly. The codemod's
tooling runtime and the addon's consumer Ember support are separate constraints.

```sh
npx ember-codemod-v1-to-v2@4.1.1 \
  --addon-location 'packages/<addon-name>' \
  --test-app-location packages/test-app \
  --test-app-name test-app
```

Audit generated defaults immediately. Restore supported Ember ranges,
registry/authentication settings, lint policy, omitted registrations, private
dependencies, and public assets. Replace generated `@ijlee2-frontend-configs/*`
dependencies and imports with the repository's Upfluence configuration. Keep
the workspace root private.

## Package and registration contracts

- Move implementations to `src` and test helpers to `src/test-support`. Move
  app-only implementations into the addon and colocate loose `.hbs` templates
  with their existing classes. Preserve component alias modules and initializer
  runtime behavior unless an API change was approved.
- Use `ember-addon.version: 2`, `type: "addon"`, `main: "addon-main.cjs"`, and
  `@embroider/addon-shim`. Publish the shim, `dist`, and `declarations` through
  the package's `files` list alongside its other owned public files.
- Prefer static wildcard exports for intended public module namespaces, with
  `types` targets under `declarations` and runtime targets under `dist`. Keep
  real directory aliases and explicit style, CommonJS, and other special
  entrypoints. Exclude internal paths explicitly when covered by a wildcard.
  Add a root entrypoint only when the package actually builds it.
- Keep every `ember-addon.app-js` target reachable through `exports`, with
  `"./_app_/*": "./dist/_app_/*"` or a `"./*"` wildcard into `dist`. Without it
  Embroider and Vite consumers fail on every app re-export while classic
  consumers build fine, so the gap ships unnoticed (UEdit 4.1.0).
- Let Rollup's `publicEntrypoints` control emitted modules and `appReexports`
  control app registrations through globs, exclusions, and named-export rules.
  These are distinct APIs. Preserve the inventoried app contract unless its
  narrowing is approved. A separate registration manifest or export-generation
  plugin is unnecessary for this pattern. Every re-export must name a real
  value export: Rolldown fails on a missing or type-only binding where webpack
  only warned. Exclude abstract bases without a default export.
- Align `typesVersions` with generated declarations and real aliases. Adopt
  canonical imports and document removal of obsolete consumer TypeScript
  mappings to `addon` or `addon-test-support` sources.

## Authoring build and dependencies

- Convert internal package self-imports to extensionless relative imports so a
  clean build can resolve source modules before `dist` exists. Use `import type`
  for type-only relationships.
- Use Rollup, node resolution for `.ts`/`.js`, Babel TypeScript stripping,
  decorator transforms, template colocation, and addon-dev declaration
  generation. Use `rollup --config` for `build` and `prepack`.
- Match declaration sources to supported Ember versions in both workspace
  packages. Ember 3.28 migrations used compatible 4.x DefinitelyTyped packages.
  Modern Ember types belong only in migrations targeting compatible Ember
  versions. Audit generated imports and component/helper/modifier signatures.
- Declare runtime, build-tool, and test-support dependencies where they are
  imported. Consumer-owned framework singletons need compatible peer ranges and
  local development dependencies. Document optional test-support peers.
- Keep helper addons that templates reach by name, such as
  `ember-truth-helpers` or `@ember/render-modifiers`, as dependencies on their
  v2 releases. Moving them to peers left them unregistered in apps that lacked
  them. Libraries with addon-owned global setup, such as DOMPurify hooks, stay
  behind an addon API, since a consumer's own import resolves to another copy.
- Preserve normal pnpm isolation. Resolve a missing dependency or config import
  at its owner rather than introducing lint hoisting or peer-resolution
  overrides to conceal it.
- Ignore generated output in Git, lint, and formatting. Builds must be able to
  precede checks with `dist` and `declarations` present.

## Vite and Embroider consumers

The authoring migration is when the addon becomes usable from Vite apps, even
if its own test app stays classic. Classic consumers tolerate what Embroider's
static resolution and Rolldown reject, so audit the addon for these and fix
them in the addon rather than through consumer escape hatches:

- `{{component}}` with a value Embroider can't prove is a component, such as a
  name string or `(concat …)`. Map the addon's own names to imported classes,
  resolve consumer-provided names through the owner, and invoke values with
  angle brackets. Keep accepting the old string arguments.
- App re-exports of missing modules or type-only bindings, including those
  carried over from the v1 `app` tree.
- Imports of anything outside `dependencies` and `peerDependencies`, such as
  test-app modules or Storybook packages from colocated stories.
- Dependencies on v1 addons that `app.import` AMD vendor shims, such as
  `@ember/jquery`. Without `loader.js` they throw `define is not defined`.
- Default imports from ESM-only namespaces, such as `import d3 from 'd3'`.
- Absolute `/@upfluence/<addon>/…` asset URLs in shipped styles, templates,
  or JS. They stay off the CDN under a Vite `base`.
- Test support importing `sinon` below 15.2, whose `browser` field points at
  its Node build.

The guide's Vite consumer section has the fixes. Validate from a Vite consumer:
the test app moved to Vite, or a real app built against a packed tarball or
link. Moving the test app to Vite is its own step after the migration.

## Styles, assets, test app, and Storybook

- Preserve the existing stylesheet entrypoint, hierarchy, contents, and import
  order through the agreed migration. Removing build hooks requires explicit
  consumer stylesheet setup. Runtime CSS injection and style colocation require
  their own decision.
- Ship raw stylesheets at the package root under a `./styles/*` export, not in
  `dist`. Consumers lose the v1 merge of the addon's `app/styles` into their
  styles tree, so bare `@import`s and `app/styles` paths in apps, engines, and
  other addons break. Each engine compiles its own styles and needs the
  addon's LESS path helper in its own `lessOptions`.
- Publish translations and owned public assets. Use v2 `public-assets` mappings
  to preserve namespaced URLs. Keep manifest generation/injection an explicit
  consumer build utility when the addon owns such a contract.
- When FontAwesome becomes consumer-owned, configure its CSS and matching fonts
  explicitly in the test app and Storybook. Check icons, fonts, overlays, and
  images in the running UI.
- Turn the dummy app into a standalone consumer of built workspace output.
  Update module names, HTML, config, and initializer loading. Storybook uses
  compiled public imports. Colocated stories stay discoverable in the test app
  and excluded from Rollup entrypoints, declarations, and packed files.
- Tests import the addon through its public package paths, not the test app's
  namespace. The app namespace only proves the re-exports.

## Commands, coverage, CI, and release

- Name type checking `typecheck` across packages, scripts, hooks, and CI.
- Use separate addon-watch and test-app scripts with root startup
  `pnpm --workspace-root run --color --parallel --stream "/^start:.*/"`.
  Verify startup and interruption of both processes.
- Root `test` builds the addon, runs existing addon build tests where present,
  and then runs Ember tests. Root `test:coverage` runs `COVERAGE=true pnpm test`.
  Instrument addon Rollup output through its Babel config using
  `ember-cli-code-coverage.buildBabelPlugin()`.
- Have local Sonar and CI call the same root coverage command. Verify a fresh,
  nonempty LCOV report with actual addon `src` records and resolvable source
  paths before scanning. Browser teardown must wait for asynchronous coverage
  submission where the test stack requires it. Update Sonar source, test, LCOV,
  and TypeScript config paths together for the workspace.
- Use `upfluence/actions/setup-js@master` with `github-token` from
  `secrets.PAT_TOKEN`, `node-version` from `vars.NODE_VERSION`, and
  `pnpm-version` from `vars.PNPM_VERSION`. Keep credentials available for later
  dependency reinstalls. Avoid competing packageManager pins and CI overrides.
- Build before lint and typecheck, then run the supported compatibility
  scenarios from the test app. Gate publication and deployment on checks and
  tests. Preserve branch/tag triggers and existing deployment credentials.
- Adapt Makefile, opt-in hooks, release-it workspace manifests, publish
  directory, and Storybook output paths. Exercise package/release dry-runs in
  the authorized scope.

## Validate and hand off

Scale validation to the changed contracts and the user's requested checks. Reuse
existing suites and focused checks rather than inventing package-test suites as
a migration requirement.

- Verify frozen installation and a clean addon build, lint, and `typecheck`.
- Check resolver aliases, named exports, relocated templates, translations, and
  initializer registration where affected. Run the supported Ember scenarios,
  production test-app build, and Storybook build where present.
- Exercise coverage and inspect source records, then rebuild and pack under
  normal settings. Inspect the actual tarball for modules, declarations,
  stylesheet imports, CommonJS utilities, translations, assets, and excluded
  stories/caches. Confirm normal output has no coverage instrumentation.
- Resolve public imports and declarations from a packed package or verified
  local consumer link. Source-directory aliases can hide packaging failures.
- Build at least one real consumer against the migrated package, preferably a
  classic app with engines and other addons that import the addon's styles.
  That build finds the consumer migration steps that the test app can't.
- Write consumer steps in a README "Breaking migration changes" section: new
  import and stylesheet paths, removed TypeScript `paths`, peers to declare,
  narrowed app re-exports, removed internal modules, and build utilities to
  wire. List consumer apps blocked from Vite by this addon until it releases.
- If generator DX is requested, use the shared `@upfluence/ember-blueprints`
  setup in the guide. It depends on wildcard exports and suitable Rollup globs.
  Future Glint registry generation is a separate capability.
- Report checks performed, deferred validation, consumer migration steps, and
  intentionally changed contracts. Versioning and external publication follow
  the user's authorization.
