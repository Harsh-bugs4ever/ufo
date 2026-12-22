# AGENTS.md — ufo

Onboarding guide for autonomous coding agents working in this repository (target `ufo`).

## Overview

`ufo` is a zero-dependency TypeScript library of "URL utils for humans" (parse, join, normalize, encode/decode, query handling, punycode). It ships dual ESM/CJS output built with `unbuild`, docs generated with `automd`, and is tested with `vitest`.

The repository is clean-room/mirror-scoped here: **you are expected to work only in `src/` and `test/`**, and only with the confirmed commands below. The install and build pipeline is verified green; `lint` and `test` are known baseline failures (`baselineFailures: ["test"]`), meaning `pnpm run test` currently exits non-zero even on an untouched checkout (it runs `pnpm lint && vitest run --typecheck`, and lint is failing). Do not treat an existing lint/test failure as your bug unless your change adds a *new* distinct failure.

Primary goal for most tasks: add or fix a URL utility in `src/`, cover it in `test/`, and make sure the library still builds.

## Architecture

- `src/index.ts` — the public entrypoint; re-exports the whole public API surface. New public functions must be exported here.
- `src/parse.ts` — `parseURL`, `parseHost`, `parsePath`, `parseAuth`, `parseFilename`, etc. Decomposes a URL string into `protocol`, `auth`, `host`, `pathname`, `search`, `hash`.
- `src/url.ts` — `parseURL`/`stringifyParsedURL` round-tripping and URL assembly.
- `src/encoding.ts` — `encode`/`decode` and section-specific encoders (`encodePath`, `encodeParam`, `encodeQueryKey`, `encodeQueryValue`, `encodeHash`, `encodeHost`).
- `src/query.ts` — query string parsing/serialization (`parseQuery`, `stringifyQuery`, `withQuery`, `getQuery`, etc.).
- `src/punycode.ts` — internal IDN/punycode implementation used by host encoding; do not add external dependencies.
- `src/utils.ts` — small helpers shared across modules (e.g. string/segment utilities).
- `test/*.test.ts` — one file per feature area (`parse`, `join`, `normalize`, `query`, `encoding`, `resolve`, `trailing-slash`, `double-slash`, `punycode`, `url`, `utilities`, `is-same`, `base`). `test/types.test-d.ts` holds TypeScript type-level assertions.
- `test/fixture/` — fixture data for tests.

Docs in `README.md` are **generated** from JSDoc in `src/` via `automd` (`<!-- automd:jsdocs src=./src ... -->`). Write accurate JSDoc on exported functions; do not hand-edit generated JSDoc blocks in the README.

## Conventions

- Language: TypeScript, strict-ish ESM-first, `sideEffects: false`. Prefer explicit types on all exported functions and return values.
- Formatting: Prettier (`.prettierrc`) — 2-space indent, double quotes, semicolons-off style as configured. Lint: `eslint.config.mjs` (`eslint-config-unjs`).
- Pure functions, no Node built-in dependencies in `src/` (the library must run in browsers/Deno/edge); avoid `node:` imports.
- Keep `src/` dependency-free. Do not add `dependencies` to `package.json` for library code.
- Each new feature/fix needs tests in a matching `test/<area>.test.ts`. Use existing files as templates for style and imports.
- No use of global `URL`/`URLSearchParams` as the implementation for core helpers unless the existing code already does — ufo deliberately reimplements behavior for perf and edge-case parity. Match the surrounding module's approach.
- Keep exports tree-shakeable: export individual named functions, no default export.
- Match existing naming: `parseX`, `stringifyX`, `encodeX`, `decodeX`, `isX`, `withX`, `withoutX`.
- Do not rename or remove existing public exports — this is a published package at 1.6.4; changes are semver-sensitive.
- Commit-sized, focused diffs. Never reformat unrelated files (Prettier diffs outside your touched files will break the lint check further).
- When touching types, also consider `test/types.test-d.ts` expectations.

## Commands

Only these commands are confirmed to succeed in this environment:

Install:
```sh
pnpm install --frozen-lockfile
```

Build (runs `automd && unbuild`; regenerates README JSDoc and `dist/`):
```sh
pnpm run build
```

Not confirmed / known baseline failures — you may run them to inspect, but do not assume green and do not rely on them as gates:
- `pnpm run lint` — exits 1 on baseline.
- `pnpm run test` — exits 1 on baseline (it chains lint + `vitest run --typecheck`).

Prefer `pnpm run build` as your verification step. If you must run vitest, run it for a single file (`pnpm vitest run test/<file>.test.ts`) to avoid depending on the lint stage.

## NO-GO zones

Never edit automatically (do not write, format-with, or regenerate these paths):

- `**/auth/**`
- `**/*crypto*`
- `**/payment*/**`
- `**/migrations/**`
- `.github/**`
- `**/*.lock`
- `pnpm-lock.yaml`
- `package-lock.json`
- `.env*`
- `**/secrets/**`

Also treat as human-owned unless a task explicitly targets them: `package.json`, `CHANGELOG.md`, `LICENSE`, `SECURITY.md`, `renovate.json`, `.editorconfig`, `eslint.config.mjs`, `tsconfig.json`, and the generated blocks in `README.md` (regenerate via `pnpm run build` only).

## How Tron works here

Tron is the autonomous agent working this repository inside a mirrored workspace. Operating rules:

1. **Scope**: only modify files under `src/` and `test/` (plus generated output via `pnpm run build`). Anything outside, or in a NO-GO zone, is off-limits — skip it and report rather than editing.
2. **Bootstrap**: at the start of a task, run `pnpm install --frozen-lockfile`. Do not change the lockfile or upgrade dependencies.
3. **Verify**: after changes, run `pnpm run build`. If you added tests, optionally run the single relevant test file with vitest, but remember the full `pnpm run test` and `pnpm run lint` are baseline-red — a failing lint/test run is not by itself a task failure.
4. **Diff discipline**: make the smallest coherent change that satisfies the task. Do not "fix" pre-existing lint failures, do not broaden formatting, do not touch unrelated tests. The final diff should ideally contain only: the `src/` change, its `test/` coverage, and any build-regenerated `dist/`/README churn caused by your JSDoc (avoid gratuitous README churn by writing stable JSDoc).
5. **Public API discipline**: additive changes only unless the task explicitly says otherwise. Preserve existing signatures and behavior; keep `src/index.ts` exports in sync.
6. **Stop conditions**: if a task requires touching a NO-GO zone, modifying `package.json`/lockfiles, adding dependencies, or changing a published export's behavior contrary to instructions, stop and report a blocker instead of proceeding.
7. **Report**: finish with a concise summary of what changed (files, functions), what you verified (`pnpm run build`), and any known-baseline failures you observed that are unrelated to your diff.
