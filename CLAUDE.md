# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

@AGENTS.md

## Project

Arcade Vault: online platform to play games and compete for the highest score. Currently a fresh `create-next-app` scaffold (only `app/layout.tsx`, `app/page.tsx`, `app/globals.css`).

Workflow is Spec Driven Design via the `/spec` and `/spec-impl` skills from `Klerith/fernando-skills` (install: `npx skills@latest add Klerith/fernando-skills`). Write/consult the spec before implementing features.

## Commands

- `npm run dev` — dev server (Turbopack)
- `npm run build` — production build
- `npm run start` — serve production build
- `npm run lint` — ESLint (flat config, `eslint-config-next` core-web-vitals + typescript)

No test framework is configured yet.

## Stack notes

- Next.js 16.5 (App Router), React 19.3, TypeScript strict. Path alias `@/*` maps to repo root.
- This Next.js version differs from training data: read `node_modules/next/dist/docs/` (`app/`, `architecture/`, `index.md`) before writing Next.js code.
- `next.config.ts` enables `cacheComponents` and `partialPrefetching` — affects data fetching/caching semantics (Cache Components model); check the docs before using `fetch`, dynamic APIs, or caching directives.
- Tailwind CSS v4, loaded via `@tailwindcss/turbopack` loader rule in `next.config.ts` (no `postcss.config`, no `tailwind.config`). Theme tokens are defined with `@theme inline` in `app/globals.css`.
- Layouts use the global `LayoutProps<"/">` type helper (generated route types), not hand-written props types.
