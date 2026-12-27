# AGENTS.md — AI Coding Guide for shimmer-from-structure

> This file is the authoritative guide for AI coding assistants (Copilot, Claude, Gemini, Cursor, etc.) working in this repository. Read it fully before making any changes.

---

## 1. Project Overview

**Shimmer From Structure** is a structure-aware skeleton/shimmer loading library. It mirrors the rendered DOM structure at runtime to automatically generate pixel-accurate shimmer effects — no manual skeleton maintenance required.

- **Author:** Olebogeng Mbedzi
- **License:** MIT
- **Repository:** https://github.com/darula-hpp/shimmer-from-structure
- **Documentation site:** https://shimmer-from-structure.vercel.app
- **Current stable version:** `2.4.2`

### Core Philosophy

The library measures the real DOM (via `getBoundingClientRect`) when `loading={true}`, then renders absolutely-positioned shimmer overlays that match each element's actual position and size. This means **there is zero layout duplication** — the shimmer always matches the real component.

---

## 2. Monorepo Structure

This is an **npm workspaces** monorepo. All packages live under `packages/`, example apps under `examples/`, and the documentation Next.js app under `docs/`.

```
shimmer-from-structure/
├── packages/
│   ├── core/                    # Framework-agnostic DOM utilities (ALWAYS build first)
│   ├── react/                   # React adapter (@shimmer-from-structure/react)
│   ├── vue/                     # Vue 3 adapter (@shimmer-from-structure/vue)
│   ├── svelte/                  # Svelte 5 adapter (@shimmer-from-structure/svelte)
│   ├── angular/                 # Angular adapter (@shimmer-from-structure/angular)
│   ├── solid/                   # SolidJS adapter (@shimmer-from-structure/solid)
│   └── shimmer-from-structure/  # Legacy main package (re-exports React for backward compat)
├── examples/
│   ├── react-example/           # React demo app (Vite)
│   ├── vue-example/             # Vue demo app (Vite)
│   ├── svelte-example/          # Svelte demo app (Vite)
│   ├── angular-example/         # Angular demo app
│   ├── solid-example/           # SolidJS demo app (Vite)
│   └── react-benchmark/         # React performance benchmarks
├── docs/                        # Next.js documentation site (Tailwind, deployed to Vercel)
│   └── app/docs/                # Doc pages: react/, vue/, svelte/, angular/, solid/,
│                                #            api/, getting-started/, installation/,
│                                #            best-practices/, changelog/, examples/
├── AGENTS.md                    # ← You are here
├── CHANGELOG.md
├── CONTRIBUTING.md
├── MIGRATION.md
├── package.json                 # Root workspace config + all shared dev scripts
├── tsconfig.base.json           # Shared TS config extended by each package
├── eslint.config.mjs            # Root ESLint flat config
├── .prettierrc
└── vitest.config.ts
```

### Package Dependency Order

`core` has no internal dependencies. All framework adapters depend on `core`. Always build `core` before any adapter.

```
core → react, vue, svelte, angular, solid, shimmer-from-structure (main)
```

---

## 3. Key Source Files

### `packages/core/src/`

| File                        | Purpose                                                                                                                                                                                                                                                                  |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `index.ts`                  | Public exports: `extractElementInfo`, `isLeafElement`, `shimmerDefaults`, `createResizeObserver`, `SHIMMER_CONTAINER_STYLES`, and types                                                                                                                                  |
| `extractElementInfo.ts`     | Reads `getBoundingClientRect()` and computed styles on a DOM element to produce an `ElementInfo` object                                                                                                                                                                  |
| `isLeafElement.ts`          | Decides whether an element is a "leaf" (should get a shimmer block). Ignores void elements (`br`, `wbr`, `hr`)                                                                                                                                                           |
| `createResizeObserver.ts`   | Shared `ResizeObserver` utility with `requestAnimationFrame` throttling — used by all adapters                                                                                                                                                                           |
| `shimmerContainerStyles.ts` | Exports `SHIMMER_CONTAINER_STYLES` — the CSS string applied to measure containers. Handles `data-shimmer-ignore` and `data-shimmer-no-children` exclusions                                                                                                               |
| `captureIgnoredColors.ts`   | Captures computed colors of `[data-shimmer-ignore]` subtrees **before** shimmer CSS is applied, storing them as `data-shimmer-original-color` attributes. **Not yet exported from `index.ts`** — do not call directly in adapters until it is wired into the public API. |
| `constants.ts`              | `shimmerDefaults` — default prop values shared across adapters                                                                                                                                                                                                           |
| `types.ts`                  | Shared TypeScript interfaces: `ElementInfo`, `ShimmerConfig`, `ShimmerContextValue`                                                                                                                                                                                      |

### Framework Adapters

Each adapter exposes:

- `<Shimmer>` component (Angular: `<shimmer>` / `ShimmerComponent`)
- A global config provider (`ShimmerProvider` / `provideShimmerConfig` / `setShimmerConfig`)
- A config accessor hook/composable/injector (`useShimmerConfig` / `getShimmerConfig` / `injectShimmerConfig`)

---

## 4. HTML Attribute Controls (v2.4.0+)

Two special HTML attributes give fine-grained control over shimmer measurement:

| Attribute                  | Behaviour                                                                                                                                       |
| -------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| `data-shimmer-ignore`      | Excludes the element **and all descendants** from measurement and shimmer rendering. Text and media within remain fully visible during loading. |
| `data-shimmer-no-children` | Treats the element as a **single shimmer block** — no recursion into children. Uses the element's own bounding rect.                            |

These are implemented in `SHIMMER_CONTAINER_STYLES` in core and are consistent across all adapters. **Do not duplicate this logic in individual adapters.**

---

## 5. `<Shimmer>` Props API

| Prop                   | Type                      | Default                    | Description                                                                                          |
| ---------------------- | ------------------------- | -------------------------- | ---------------------------------------------------------------------------------------------------- |
| `loading`              | `boolean`                 | `true`                     | Show shimmer or real content                                                                         |
| `children`             | framework-specific        | required                   | Content to render/measure                                                                            |
| `shimmerColor`         | `string`                  | `'rgba(255,255,255,0.15)'` | Shimmer wave colour                                                                                  |
| `backgroundColor`      | `string`                  | `'rgba(255,255,255,0.08)'` | Shimmer block background                                                                             |
| `duration`             | `number`                  | `1.5`                      | Animation duration in seconds                                                                        |
| `fallbackBorderRadius` | `number`                  | `4`                        | Border radius (px) for elements with no CSS `border-radius` (prevents sharp rectangles on text)      |
| `templateProps`        | `Record<string, unknown>` | —                          | Props spread onto the first child during measurement so dynamic components can render with mock data |

Props passed directly to `<Shimmer>` always override values from the global provider/context.

---

## 6. Development Commands

Run these from the **repository root** unless specified otherwise.

```bash
# Install all workspace dependencies
npm install

# Build all packages in dependency order (core first, then adapters, then main)
npm run build

# Build individual packages
npm run build:core
npm run build:react
npm run build:vue
npm run build:svelte
npm run build:angular
npm run build:solid
npm run build:main

# Run all tests (Vitest)
npm test

# Lint all workspaces
npm run lint

# Format entire repo (Prettier)
npm run format

# Run all example dev servers (runs all workspace dev scripts)
npm run dev
```

> **Important:** `npm run build` must always be run in the order defined in the root `package.json` script. Core must build before any adapter. If you're only changing a single adapter, rebuild `core` first anyway to be safe.

---

## 7. Testing

- **Test runner:** [Vitest](https://vitest.dev/)
- **DOM environment:** jsdom
- **Unit tests live in:** `packages/core/src/__tests__/`
- **Run tests:** `npm test` (root — runs all workspace tests with `--run` flag)

### Rules

- All new features in `packages/core` **must** include unit tests.
- Framework adapter changes should be manually verified with the corresponding example app.
- Tests must pass before submitting a PR (`npm test`).
- Svelte tests require `resolve.conditions: ['browser']` in the Vite config — do not remove it.

---

## 8. Code Quality

- **Linter:** ESLint (flat config, `eslint.config.mjs` at root)
- **Formatter:** Prettier (`.prettierrc` at root)
- **Pre-commit hooks:** Husky + lint-staged

lint-staged runs on commit:

- `*.{ts,tsx,vue}` → `eslint --fix` + `prettier --write`
- `*.{json,css,md}` → `prettier --write`

Always run `npm run lint` and `npm run format` before opening a PR.

---

## 9. TypeScript Configuration

- Root `tsconfig.base.json` is extended by each package's own `tsconfig.json`.
- Root `tsconfig.json` references all packages.
- Do not change `tsconfig.base.json` without checking the impact on all adapters.
- The TypeScript version is pinned to `5.6.3` — do not upgrade without testing all packages.

---

## 10. Build System

- **Build tool:** Vite + `vite-plugin-dts` (for `.d.ts` generation)
- **Output formats:** ESM (`.esm.js`) + CommonJS (`.cjs`)
- **All `package.json` files declare** `"type": "module"` for explicit ESM

### Package Export Map Convention

Every adapter's `package.json` must have:

```json
{
  "exports": {
    ".": {
      "import": "./dist/index.esm.js",
      "require": "./dist/index.cjs"
    }
  },
  "module": "./dist/index.esm.js",
  "main": "./dist/index.cjs"
}
```

This ensures Vite SSR, bundlers, and Node.js `require()` all resolve correctly (fixed in v2.4.2).

### Angular Special Case

Angular uses `@analogjs/vite-plugin-angular` and requires `ts-morph` as a devDependency. The Angular adapter publishes from `dist/` — use `npm run publish:dist` (not bare `npm publish`) to avoid shipping source files.

---

## 11. Contributing Workflow

### Branch Strategy

- `main` — stable releases only
- `dev` — integration branch; all PRs target `dev`
- Feature branches: `feature/<name>`, fix branches: `fix/<name>`

### Commit Convention

This project follows [Conventional Commits](https://www.conventionalcommits.org/):

```
feat: add support for X
fix: resolve issue with Y
docs: update README for Z
chore: bump dependencies
refactor: extract shared utility
test: add unit tests for isLeafElement
```

### PR Checklist

- [ ] Branch is off `dev`, not `main`
- [ ] `npm run lint` passes
- [ ] `npm run format` applied
- [ ] `npm test` passes
- [ ] If adding a feature: unit tests included
- [ ] If changing public API: README and docs updated
- [ ] If changing core: all adapter example apps manually verified
- [ ] CHANGELOG.md updated (follow Keep a Changelog format, Semantic Versioning)

### Release Process

Releases are triggered by creating a GitHub Release. The `release.yml` workflow automatically:

1. Builds all packages
2. Publishes each workspace package to npm with `--access public`

> **Note:** The `release.yml` workflow currently publishes: core, react, vue, svelte, angular, and the legacy `shimmer-from-structure` main package. **SolidJS (`@shimmer-from-structure/solid`) is not yet included in the automated publish step** — add a publish step for it when releasing SolidJS updates. The Angular adapter also has a special `publish:dist` script; ensure that path is used separately if the workflow step ever needs to be corrected.

---

## 12. Adding a New Framework Adapter

When adding support for a new framework (e.g. React Native — scaffolding exists under `packages/react-native/` with `package.json`, Vite config, and `src/` in place, but the adapter is not yet published or wired into the root build):

1. Create `packages/<framework>/` with its own `package.json`, `vite.config.ts`, `tsconfig.json`
2. Name the npm package `@shimmer-from-structure/<framework>`
3. Import shared utilities from `@shimmer-from-structure/core` (never duplicate core logic)
4. Use `SHIMMER_CONTAINER_STYLES` from core for the measure container
5. Use `createResizeObserver` from core for resize detection
6. Use `shimmerDefaults` from core for default prop values
7. Implement a `<Shimmer>` component, a global config provider, and a config accessor
8. Add an example app under `examples/<framework>-example/`
9. Add build script to root `package.json`: `"build:<framework>": "npm run build -w @shimmer-from-structure/<framework>"`
10. Wire into the root `build` script (after core, before main)
11. Add to CI/CD: both `ci.yml` and `release.yml`
12. Add docs page under `docs/app/docs/<framework>/`

---

## 13. Common Pitfalls & Known Limitations

### Do Not

- ❌ Duplicate core logic (DOM measurement, resize observer, container styles) in adapters
- ❌ Inline `data-shimmer-ignore` CSS rules in adapters — they live in `SHIMMER_CONTAINER_STYLES`
- ❌ Use `opacity: 0` to hide content during loading — use `color: transparent` so container backgrounds/borders remain visible
- ❌ Publish the Angular package with `npm publish` from the package root — always use `npm run publish:dist`
- ❌ Use React 19 APIs in the React adapter dev dependencies — the adapter pins to React 18 to avoid internal React property conflicts; React 19 is only used at the monorepo root level

### Known Limitations (do not "fix" without a design discussion)

- **Async components** (e.g. Recharts `ResponsiveContainer`): render zero-dimension initially; must be given explicit container dimensions for shimmer to work
- **`display: none` elements**: not measured (zero dimension)
- **SVG internals**: only the outer `<svg>` bounding box is captured, not internal paths
- **`<br>` tags**: handled in `isLeafElement` — elements containing only `<br>`, `<wbr>`, `<hr>` are treated as leaf elements and correctly shimmered (fixed in v2.3.2)

---

## 14. Documentation Site (`docs/`)

The docs site is a **Next.js** app with **Tailwind CSS**, deployed to Vercel at **https://shimmer-from-structure.vercel.app**. See **[docs/DEPLOYMENT.md](./docs/DEPLOYMENT.md)** for the deployment playbook (production deploys from `main`, root directory `docs`).

```
docs/app/docs/
├── getting-started/   # Quick start guide
├── installation/      # Per-framework install steps
├── react/             # React API docs
├── vue/               # Vue 3 API docs
├── svelte/            # Svelte 5 API docs
├── angular/           # Angular API docs
├── solid/             # SolidJS API docs
├── api/               # Full prop reference
├── best-practices/    # Patterns and anti-patterns
├── examples/          # Live examples / demos
└── changelog/         # Changelog page
```

To run the docs site locally:

```bash
cd docs
npm install
npm run dev
```

When adding a new feature or adapter, **always update the corresponding doc page**.

---

## 15. Version History Summary

| Version | Highlights                                                                                                         |
| ------- | ------------------------------------------------------------------------------------------------------------------ |
| `2.4.2` | Fixed CommonJS/ESM module resolution; `.cjs` + `"type":"module"` across all packages                               |
| `2.4.1` | Fixed `ReactCurrentDispatcher` conflict by externalizing `react/jsx-runtime`                                       |
| `2.4.0` | Added `data-shimmer-ignore`, `data-shimmer-no-children`, `SHIMMER_CONTAINER_STYLES` export                         |
| `2.3.4` | Svelte security patches (CVE-2026-27125, CVE-2026-27902, CVE-2025-15265); resilient DOM measurement in React + Vue |
| `2.3.3` | Fixed React 18 / Next.js 14 runtime crash from React 19 dev dep bleed                                              |
| `2.3.2` | Fixed `<br>` tag handling in `isLeafElement`                                                                       |
| `2.3.0` | **SolidJS adapter** (`@shimmer-from-structure/solid`)                                                              |
| `2.2.0` | **Angular adapter** (`@shimmer-from-structure/angular`); `createResizeObserver` in core                            |
| `2.1.0` | React responsive shimmer via ResizeObserver + rAF                                                                  |
| `2.0.0` | Svelte 5 migration (breaking for Svelte users)                                                                     |
| `1.1.0` | Svelte adapter                                                                                                     |
| `1.0.0` | Monorepo restructure; Vue 3 adapter                                                                                |
| `0.5.0` | `ShimmerProvider` / Context API                                                                                    |

See [CHANGELOG.md](./CHANGELOG.md) for full details and [MIGRATION.md](./MIGRATION.md) for upgrade guides.

---

## 16. Quick Reference

### Install (consumer)

```bash
npm install shimmer-from-structure                    # React (or legacy)
npm install @shimmer-from-structure/react             # React (explicit)
npm install @shimmer-from-structure/vue               # Vue 3
npm install @shimmer-from-structure/svelte            # Svelte 5
npm install @shimmer-from-structure/angular           # Angular
npm install @shimmer-from-structure/solid             # SolidJS
```

### Minimal Usage Pattern (React)

```tsx
import { Shimmer } from 'shimmer-from-structure';

<Shimmer loading={isLoading} templateProps={{ user: mockUser }}>
  <UserCard user={user ?? mockUser} />
</Shimmer>;
```

### Global Config Pattern (React)

```tsx
import { ShimmerProvider } from '@shimmer-from-structure/react';

<ShimmerProvider config={{ shimmerColor: 'rgba(56,189,248,0.4)', duration: 2 }}>
  <App />
</ShimmerProvider>;
```

### Core Exports (for adapter authors)

```ts
import {
  extractElementInfo, // Measures a DOM element → ElementInfo
  isLeafElement, // Returns true if element should receive a shimmer block
  shimmerDefaults, // Default prop values
  createResizeObserver, // ResizeObserver with rAF throttling
  SHIMMER_CONTAINER_STYLES, // CSS string for the measure container
} from '@shimmer-from-structure/core';
```

- Lets not resort to hardcoding
