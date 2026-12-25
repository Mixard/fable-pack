---
name: nextjs-turbopack
description: Use when working on or reviewing Next.js 16+ projects. Covers the proxy.ts middleware rename (do not flag it as misnamed), Turbopack-by-default dev behavior, filesystem caching, and when to fall back to webpack.
---

# Next.js 16 and Turbopack

Version-specific facts about Next.js 16+ that differ from earlier training-data conventions.

## proxy.ts replaces middleware.ts

Next.js 16 renamed the middleware file convention:

- **Next.js 16+**: `proxy.ts` at the project root
- **Pre-16**: `middleware.ts` at the project root

The rename is tied to the Next.js version, not to the bundler in use.

**Do not flag `proxy.ts` as a misnamed or missing middleware file in a Next.js 16 project.** It is correct and intentional. Suggesting a rename back to `middleware.ts` will break middleware execution.

Reference: https://nextjs.org/docs/app/getting-started/proxy

## Turbopack is the default dev bundler

From Next.js 16, `next dev` runs Turbopack (incremental Rust bundler) by default:

- **Filesystem caching**: restarts reuse previous work (typically under `.next`); large projects see roughly 5-14x faster restarts. No extra config needed; from 16.3 `next build` caches by default too.
- **Fallback to webpack**: only if you hit a Turbopack bug or depend on a webpack-only dev plugin. Disable with `--webpack`.
- **Production**: Next.js 16 also defaults `next build` to Turbopack (Turbopack production builds reached stable in this line); pass `--webpack` to opt back into a webpack production build.

## Bundle analysis

The Turbopack Bundle Analyzer (16.1+) is a CLI command, not a config flag: `npx next analyze` (16.4+; named `next experimental-analyze` before that). It serves an interactive report on port 4000 without producing a build; `--output` writes it to `.next/diagnostics/analyze` instead. Webpack builds use the `@next/bundle-analyzer` plugin.

## Practical notes

- Stay on a recent 16.x for stable Turbopack and caching behavior.
- If dev feels slow, confirm Turbopack is active (it is unless explicitly disabled) and that the `.next` cache is not being wiped between runs.
- Bundler/CLI flags move fast between minor releases — double-check exact flag names against the current changelog before relying on them in scripts.
