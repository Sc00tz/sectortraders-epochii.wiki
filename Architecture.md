# Architecture

How the pieces fit together, and why they're arranged this way.

## Workspaces

npm workspaces, three of them, declared in the root `package.json`:

```
packages/shared   @st/shared  — game rules as pure functions
apps/server       @st/server  — Fastify API, Socket.IO, Drizzle/Postgres, pg-boss worker
apps/web          @st/web     — React + Vite client, PixiJS sector view and galaxy map
```

All three are `"private": true` and unpublished; `@st/shared` is consumed through the workspace, and resolved by path (`paths` in `tsconfig.base.json`, an alias in `vitest.config.ts`, and Vite's own workspace resolution). There is no build step for `@st/shared` — consumers compile its TypeScript source directly.

## The central idea: shared, pure rules

`packages/shared` holds the game's rules as **pure functions with no I/O and no database access**. Both sides import the same code:

- The **browser** calls them to show you a quote, a projected combat outcome, or a citadel cost *before* you commit a turn.
- The **server** calls the same functions to decide what actually happens.

That means the client can be honest and responsive without the server and client ever disagreeing, and the rules are unit-testable with no fixtures. The tests in `packages/shared/src/*.test.ts` are plain function calls.

| File | Holds |
| --- | --- |
| `settings.ts` | `GameSettings` — every tunable, plus `DEFAULT_SETTINGS` and `resolveSettings()` |
| `settingsMeta.ts` | How each setting is labelled, grouped, bounded and validated for the admin panel |
| `pricing.ts` | Port unit pricing, quote totals, and the whole haggle state machine |
| `combat.ts` | Fighter combat, mine damage, Core Space protection test |
| `planets.ts` | Planet classes, daily production, citadel costs, quasar cannon, planet assault |
| `ships.ts` | The hull stat table and hold pricing |
| `ports.ts` | Port classes 1–8 as buy/sell patterns, plus generation weights |
| `ranks.ts` | The 22 rank thresholds and both title sets |
| `gear.ts` | Equipment definitions sold at Keystone Station |
| `npc.ts` | The three factions, their name generators, and NPC target selection |
| `random.ts` | Seeded mulberry32 PRNG — a galaxy regenerates from its seed |
| `protocol.ts` | The DTO types crossing the API boundary |

A deliberate consequence: **nothing in `packages/shared` may import from `apps/`**. If a rule needs database state, the caller loads the state and passes it in as a plain object.

## Two processes, one image

The Docker image has a single entrypoint and picks its role from `argv[2]`:

```dockerfile
ENTRYPOINT ["node", "apps/server/dist/main.js"]
CMD ["app"]        # docker-compose overrides with ["worker"] for the second service
```

```js
const mode = process.argv[2] ?? "app";
(mode === "worker" ? runWorker() : runApp()).catch(...)
```

### `app` — the request path
- Fastify with `trustProxy: true` (so it sees real client IPs behind your reverse proxy).
- `@fastify/cookie` for sessions; a `preHandler` hook resolves `req.user` on every request.
- `@fastify/static` serves `apps/web/dist`, with a not-found handler that returns `index.html` for unknown non-API, non-asset paths — standard SPA fallback. If the web build is missing it logs a warning and serves the API alone.
- `GET /healthz` runs `select 1` against Postgres, so the container healthcheck tests the DB too, not just the process.
- Socket.IO is attached to the same HTTP server on `/socket.io`.

### `worker` — the scheduled path
pg-boss, backed by the same Postgres, runs two queues:

| Queue | Schedule | Notes |
| --- | --- | --- |
| `daily-reset` | `RESET_CRON` in `TZ` | `missed: "once"` — a worker that was down at midnight still runs one reset when it comes back |
| `npc-tick` | `* * * * *` | `policy: "exclusive"`, `retryLimit: 0` — ticks can't pile up if one runs long, and a failed tick is skipped rather than retried |

Both iterate every galaxy (`allGameIds()`), so one worker serves all of them.

## Realtime, and the cross-process problem

Socket.IO connections live in the **app** process. The **worker** has none — but the worker is what causes the daily reset and every NPC action, which players need to see.

The bridge is Postgres itself. Both processes share an `events` emitter whose implementation is swapped at startup:

- **Worker** calls `useNotifyEvents()`, which replaces `events.emit` with `pg_notify('st_events', json)`.
- **App** calls `startRealtime()`, which `LISTEN st_events` on a dedicated pooled client and relays each payload into Socket.IO — and also replaces `events.emit` with a direct local delivery, so events the app itself generates skip the round trip.

No extra broker. Postgres is already a hard dependency, and NOTIFY is enough for this volume.

Rooms are hierarchical:

| Room | Gets |
| --- | --- |
| `g:<gameId>` | Game-wide events (the daily reset) |
| `g:<gameId>:s:<sector>` | Events in one sector — the common case |
| `p:<playerId>` | A `message` nudge telling that one client to refetch its log |

The client sends `watch { gameId }` on connect and after every move; the server leaves all previous rooms and rejoins based on the player's *current* sector read fresh from the database. Socket.IO auth reuses the session cookie from the handshake headers, so an unauthenticated socket never connects.

## Data model

One Postgres database holds **many galaxies**. Almost every table carries a `gameId` and cascades from `games`, so deleting a galaxy removes everything belonging to it:

```
users ──< sessions
users ──< players >── games ──< sectors, warps, ports, planets, factions,
                         │        beacons, bounties, tavern_posts, port_busts
                         └──< corporations ──< corp_invites
players ──< visited, sector_fighters, sector_mines, limpet_tags, messages
```

Points worth knowing before you change anything:

- **`sectors` and `warps` are keyed `(gameId, id)`** — sector numbers restart at 1 in every galaxy. Warps are stored as *directed* edges; a two-way warp is two rows. One-way warps are added only on top of an already-connected two-way graph, so no sector is ever unreachable.
- **`players` holds humans and NPCs in one table.** `npc` is null for humans and a faction id otherwise; `userId` is null for NPCs. Most queries that mean "real players" filter `isNull(players.npc)`. Forgetting that filter is the most common bug in this area.
- **Per-galaxy settings live in `games.settings` as `jsonb`**, typed `$type<GameSettings>()`. Only admin *overrides* are meaningful; `resolveSettings()` merges them over `DEFAULT_SETTINGS` on read, with nested merges for `commodityBasePrice` and `shipPrices`. So adding a new setting needs no migration and no backfill — existing galaxies pick up its default automatically.
- **`ports.slots` is `jsonb`** holding up to three `PortSlot` records, one per commodity. Port class determines which commodities appear and whether the port buys or sells each.
- **Credits are `bigint` with `mode: "number"`** on players, corporations, planets and bounties. Fine up to 2^53; don't add a setting that lets them exceed it.
- **`corporations.ceoId` has no foreign key** to `players`, on purpose — a `players ⇄ corporations` FK cycle would make inserts impossible to order.

## Concurrency

Game actions are short Postgres transactions wrapped in `withMail()`, which gives the body a transaction plus a `mail` collector so log messages are only delivered if the transaction commits.

Contended rows are locked explicitly — `lockPlayer()` and `.for("update")` on ports and fighter stacks — so two players acting in the same sector serialize rather than interleave. Combat, trading and planet actions all take the locks they need up front.

Migrations run on **both** app and worker startup, guarded by `pg_advisory_lock(727001)`, so the two containers can boot simultaneously without racing each other. That's why `depends_on` in the compose file doesn't need to sequence them carefully.

## Client

React with no state-management library — `Game.tsx` owns the authoritative `StateDto` and passes it down. Every action posts to the API and replaces state from the response, so the server stays the source of truth; Socket.IO events trigger a refetch rather than patching state locally.

PixiJS draws the sector view (`SectorScene.tsx`) and the galaxy map (`GalaxyMap.tsx`). Sector positions are generated as 2D coordinates at creation and stored on the `sectors` row, so the map layout is stable and identical for everyone.

## Request flow, end to end

```
browser ──POST /api/games/1/move──▶ Fastify
                                     preHandler → req.user from st_session cookie
                                     requirePlayer(gameId, userId)
                                     transaction: lockPlayer, check warp/turns/blockade
                                     apply shared rules (pure)
                                     events.emit(gameId, sectorEvent)
                                   ◀── StateDto
                                        │
             other clients in that sector ◀── Socket.IO "event"
```

## See also

- [Development Setup](Development-Setup) — running it locally
- [Extending the Game](Extending-the-Game) — adding settings, ships, gear, migrations
- [Design Notes](Design-Notes) — why the rules are shaped the way they are
