# AI Starter Kit

A TypeScript monorepo for a reusable AI core and its local playground.

## Requirements

- Node.js 26 LTS (or Node.js 22.12+)
- pnpm 12.26+

## Getting started

```sh
pnpm install
pnpm dev
```

The playground binds to `127.0.0.1`. Type-check all workspace packages with
`pnpm typecheck` and build available packages with `pnpm build`.

## Workspace layout

- `apps/playground`: local Next.js application.
- `packages/ai-core`: reusable AI core package; its public API and provider
  implementation will be added in a later stage.
