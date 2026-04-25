# Commands (Nitro package root)

Match **lockfile + `package.json`** (`bun.lock`, `pnpm-lock.yaml`, `yarn.lock`, `package-lock.json`, `"packageManager"`). Below: `bun` = shorthand → swap for npm/yarn/pnpm.

## Install

**Run when:** cold start; `package.json` changed; no `node_modules`; lockfile drift.

`bun install` | `npm install` | `pnpm install` | `yarn`

## TypeScript

**Run when:** `.ts`/`.tsx`/`.js`/`.json` touched and types/build matter; pre-publish.

`bun run tsc` or whatever `"build"` / `"tsc"` script repo defines.

## Nitrogen

**Run when:** `*.nitro.ts` change; `nitro.json` change.

**Pin when:** `package.json` locks `nitrogen` / `nitro-modules` version—match that.

- `npx nitrogen` or `npx nitrogen@latest` (team convention)
- `npx nitrogen@<version>` when pinned

Cwd = directory with `nitro.json`.

## Lint (optional)

**Run when:** ESLint (or project linter) exists; user wants fix; CI requires.

`bun run eslint "**/*.{js,ts,tsx}" --fix` or script from `package.json`.