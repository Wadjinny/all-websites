# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

One-page bookmark gallery (React, Vite) that reads its entries from a PocketBase server.

## Commands

Run in the repo root.

```bash
pnpm install
cp .env.example .env    # then set VITE_PB_URL
pnpm dev
pnpm build              # type check, then build into dist/
pnpm lint
```

There are no tests. The build passes without `VITE_PB_URL`, but the page then cannot load bookmarks.

A push to `main` deploys the live site: the workflow builds the app, rsyncs `dist/` to the server, then installs `Caddyfile` and reloads Caddy.
Push only when the user asks. `VITE_PB_URL` is fixed at build time; the shared workflow writes `.env` from the `DOTENV` repo secret.

## Architecture

- The app only reads. Bookmarks are added and edited in PocketBase, in the `bookmarks` collection, whose schema is not in this repo.
- `App.tsx` loads the whole collection without logging in, sorts it, and copies each record field by field into a `LinkItem`. A new field needs the
  PocketBase column, `types/bookmark.ts` and that copy, or it never reaches the components.
- Sorting: an `order` of 0 or empty counts as not set, and those entries go last.
- `DetailPanel` is mounted twice, as a side panel on wide screens and as a bottom sheet on small ones. Check both after a change.
