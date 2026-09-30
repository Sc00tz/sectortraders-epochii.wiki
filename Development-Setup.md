# Development Setup

Running the game outside Docker, with hot reload.

## Prerequisites

- **Node 22+** (`engines` requires it; the server bundle targets `node22` and the image ships Node 24).
- **A Postgres you can reach.** Any recent version; the Docker stack uses `postgres:18-alpine`. You don't need the app's own container.

The quickest Postgres for development is the compose file's own service:

```bash
cp .env.example .env     # set POSTGRES_PASSWORD
docker compose up -d postgres
```

That publishes nothing by default, so either add a port mapping or run a standalone Postgres:

```bash
docker run -d --name st-pg -p 5432:5432 \
  -e POSTGRES_PASSWORD=dev -e POSTGRES_USER=sectortraders -e POSTGRES_DB=sectortraders \
  postgres:18-alpine
```

## First run

```bash
npm install
export DATABASE_URL=postgres://sectortraders:dev@localhost:5432/sectortraders
npm run dev:server
```

`dev:server` is `tsx watch src/main.ts app`. It **runs migrations on startup**, so there's no separate migrate step — an empty database becomes a working one.

In a second terminal:

```bash
npm run dev:web
```

Vite serves on **:5173** and proxies `/api` to `127.0.0.1:3000`, including the `/socket.io` WebSocket upgrade. Develop against :5173, not :3000 — :3000 serves the *built* client, which won't exist until you `npm run build`.

Optionally, in a third terminal:

```bash
npm run dev:worker -w apps/server
```

You only need the worker for the daily reset and NPC movement. Without it the game is fully playable, but NPCs sit still and turns never refresh. See [Architecture](Architecture#two-processes-one-image).

## Becoming admin

<p align="center">
  <img src="https://raw.githubusercontent.com/Sc00tz/sectortraders-epochii/main/apps/web/public/guide/login.png" alt="The sign-in screen" width="820">
  <br><em>Sign in, or switch to Create account.</em>
</p>

**The first account registered on a fresh install becomes the admin** (`isAdmin: count === 0` in `auth.ts`). Register first, then create a galaxy from the admin panel. If you seeded a database and registered in the wrong order:

```sql
UPDATE users SET is_admin = true WHERE username = 'you';
```

Only admins can reach `/api/admin/*` — creating galaxies, editing settings, forcing a reset.

## The commands

| Command | Does |
| --- | --- |
| `npm run dev:server` | API + realtime on :3000, watch mode, runs migrations |
| `npm run dev:web` | Vite dev server on :5173, proxies to :3000 |
| `npm run dev:worker -w apps/server` | Daily reset + NPC ticks |
| `npm test` | Vitest, run once |
| `npm run typecheck` | `tsc` over all three workspaces |
| `npm run build` | Web bundle, then server bundle |
| `npm run db:generate` | Generate a migration from the schema |

## Tests

```bash
npm test                              # everything
npx vitest                            # watch mode
npx vitest run packages/shared/src/pricing.test.ts
```

`vitest.config.ts` collects `packages/**/*.test.ts` and `apps/server/src/**/*.test.ts`. There are no browser tests and no database tests — coverage sits on the pure rules in `packages/shared` (pricing, combat, planets, NPCs, settings metadata) plus the universe generator.

This is the direct consequence of keeping the rules pure: the interesting logic needs no fixtures, no container and no mocking. **If you're adding a rule and find yourself needing a database to test it, the rule is probably in the wrong place** — see [Extending the Game](Extending-the-Game).

## Typecheck

```bash
npm run typecheck
```

Three separate `tsc` invocations, one per workspace, all `noEmit`. Settings are `strict: true`. Note `noUncheckedIndexedAccess: false` — indexing an array gives you `T`, not `T | undefined`, which is why the code uses `arr[i]!` sparingly rather than everywhere.

Typecheck is not part of `npm test`. Run both before pushing.

## Builds

```bash
npm run build
```

- **Web**: `vite build` → `apps/web/dist`.
- **Server**: `node build.mjs` → esbuild bundles `src/main.ts` *and* `@st/shared` into `apps/server/dist/main.js` as ESM. Runtime dependencies stay `external` and are installed from `package.json` in the image; only the shared package gets inlined via an esbuild `alias`.

So there are three places that resolve `@st/shared` by path, and all three must agree: `tsconfig.base.json` (`paths`), `vite.config.ts` (`resolve.alias`), `build.mjs` (`alias`), plus `vitest.config.ts` for tests. If you move the shared package, update all four.

## Migrations

Drizzle Kit, config in `apps/server/drizzle.config.ts`, migrations in `apps/server/drizzle/`.

```bash
# 1. edit apps/server/src/db/schema.ts
npm run db:generate
# 2. commit BOTH the new .sql file and the updated drizzle/meta/
```

Migrations are applied automatically at startup by both `app` and `worker`, under `pg_advisory_lock(727001)` so the two can boot at once without racing.

Two rules:

- **Commit `drizzle/meta/` with the SQL.** The journal and snapshots are how Drizzle knows what's already applied and what to diff against. A migration without its snapshot will produce wrong diffs on the next generate.
- **Additive migrations only, if you can help it.** Existing galaxies are long-lived; `0000`–`0009` only add tables and columns, which is why the README can promise that accounts and galaxies survive an upgrade. A destructive migration is a breaking change for every hosted server.

Current migrations, as a rough feature history:

| Migration | Added |
| --- | --- |
| `0000_init` | Users, sessions, games, sectors, warps, ports, players, visited |
| `0001_combat_shop_log` | Fighters, mines, limpet tags, messages |
| `0002_planets` | Planets and citadels |
| `0003_npcs` | NPC players and faction state |
| `0004_corporations` | Corporations and invites |
| `0005_rename_places` | Renaming pass (FedSpace → Core Space, Stardock → Keystone Station) |
| `0006_gear_and_crime` | Equipment, port heat, port busts |
| `0007_bounties` | Bounties |
| `0008_tavern` | Tavern posts |
| `0009_corp_emblems` | Corporation emblems |

## Where things live

```
packages/shared/src     the rules — pure, tested, imported by both sides
apps/server/src
  main.ts               entrypoint; picks app vs worker from argv
  routes.ts             every HTTP endpoint
  game.ts               core state: join, move, dock, trade, dailyReset
  actions.ts            combat, fighters, mines, tolls
  planets.ts            landing, colonists, citadels, assault
  npc.ts                the per-minute NPC tick
  gear.ts corps.ts comms.ts office.ts cleanup.ts
  db/schema.ts          Drizzle tables — the only place tables are defined
apps/server/drizzle     generated migrations + meta (commit both)
apps/web/src            React UI; Game.tsx owns state
apps/web/public/sprites ship, planet, station and portrait art
apps/web/public/guide   screenshots used by the in-game guide
```

## Keeping the in-game guide honest

`apps/web/src/Guide.tsx` is the player-facing guide. Its **tables are generated from the game's own constants** (ships, equipment, ranks, planets, citadels), so they stay correct on their own when you change `packages/shared`.

Its **prose and screenshots do not.** After a UI change, refresh the relevant shots in `apps/web/public/guide/`. After a rules change, re-read the surrounding prose.

## See also

- [Architecture](Architecture) — how it fits together
- [Extending the Game](Extending-the-Game) — task-by-task recipes
