# Extending the Game

Task-by-task recipes. Each one lists every file you need to touch, in order.

## Where does my change belong?

Ask one question: **does the rule need database state?**

- **No** → it goes in `packages/shared`, as a pure function, with a unit test. Pricing, combat, costs, thresholds, production curves.
- **Yes** → it goes in `apps/server/src`, and it *calls* a pure function from `packages/shared` for the arithmetic.

The payoff is that the browser can import the same rule and preview outcomes honestly. A rule buried in the server can only be guessed at by the client. See [Architecture](Architecture#the-central-idea-shared-pure-rules).

---

## Add a tunable setting

No migration needed. Settings live in `games.settings` as `jsonb`, and `resolveSettings()` merges stored overrides over `DEFAULT_SETTINGS` on every read — so **existing galaxies pick up the new default automatically**.

**1. Declare it** in `packages/shared/src/settings.ts`, in the `GameSettings` interface and in `DEFAULT_SETTINGS`. Group it with its neighbours and comment the provenance:

```ts
salvagePct: number;   // share of a destroyed ship's cargo left behind (ours)
```

Mark it `// ours` or `// unverified` if it isn't a documented TradeWars figure. That convention is load-bearing — see [Design Notes](Design-Notes).

**2. Expose it** in `packages/shared/src/settingsMeta.ts`, in `SETTINGS_META`:

```ts
{ key: "salvagePct", label: "Cargo left by a kill", group: G.combat, kind: "pct",
  min: 0, max: 100, help: "Share of the victim's cargo that survives." },
```

| Field | Meaning |
| --- | --- |
| `kind` | `int`, `num`, `pct`, `bool`, `ship`. **`pct` is stored as a fraction (`0.25`) and shown as `25`** — `min`/`max` are in *shown* units |
| `group` | One of the `G` constants; drives the admin panel's sections |
| `creation` | `true` = fixed once the galaxy exists. Editing it later is rejected |
| `when` | Human text for when a change takes effect, e.g. `"at the next daily reset"` |
| `min`/`max` | Enforced by `validateSettingsPatch()` |

A setting **absent from `SETTINGS_META` cannot be set by an admin at all** — `validateSettingsPatch()` throws `Unknown setting: <key>`. That's the guard against arbitrary jsonb writes, so this step isn't optional.

**3. Add a cross-check** if it interacts with another setting, in `crossCheckSettings()`:

```ts
if (s.haggleRoomMin > s.haggleRoomMax) return "...";
```

**4. Use it.** It arrives as `s.salvagePct` wherever settings are in scope.

**5. Test it** if it changes a pure function; `settingsMeta.test.ts` already asserts the metadata and the interface agree, so a typo in the key will fail the suite.

---

## Add a ship

**1.** Add a `ShipType` to `SHIP_TYPES` in `packages/shared/src/ships.ts`:

```ts
frontier_runner: {
  id: "frontier_runner", name: "Pathfinder",
  turnsPerWarp: 2, offensiveOdds: 1.1, defensiveOdds: 1.1,
  maxFighters: 1200, maxShields: 800, maxHolds: 70,
  transwarp: false, sprite: "ship_frontier_runner", buyable: true,
},
```

The **`id` is stored in the database** (`players.ship`), so it's permanent — renaming it breaks existing saves. `name` is display-only and safe to change. `requires: "commission" | "corporation"` gates purchase; `npc: true` keeps it out of the shipyard.

**2.** Add a price to `DEFAULT_SETTINGS.shipPrices` in `settings.ts`. A hull with no price can't be bought.

**3.** Add the sprite as `apps/web/public/sprites/ship_frontier_runner.png`, matching the existing art's scale and framing. `sprite: null` means "drawn in code" — only the escape pod does that.

**4.** Nothing else. The shipyard UI, the admin panel's starting-ship dropdown, and the in-game guide's ship table are all generated from `SHIP_TYPES`.

---

## Add a piece of equipment

**1.** Extend `GearId` and `GEAR` in `packages/shared/src/gear.ts`:

```ts
{ id: "tug", label: "Salvage tug", kind: "count",
  price: "tugPrice", max: "maxTugs",
  blurb: "Recovers cargo from a wreck in this sector." },
```

`kind: "flag"` = installed once, stored as `1`. `kind: "count"` = carried and consumed, needs a `max`. Both live in `players.gear` (`jsonb`), and **equipment is lost with the ship** — that's handled centrally in `destroyShip()`, so you get it for free.

`price` and `max` are *keys into `GameSettings`*, not numbers. So:

**2.** Add `tugPrice` and `maxTugs` as settings — follow [Add a tunable setting](#add-a-tunable-setting) above, group `G.gear`.

**3.** Implement the action in `apps/server/src/gear.ts`, then wire the route in `routes.ts` with the existing helper:

```ts
gearPost("/tug", (g, u, b) => gear.useTug(g, u, Number(b.sector)));
```

`gearPost` handles the `:id` param, the authenticated user, and error translation. If your body needs a field the shared `GearBody` type lacks, add it there.

**4.** Add UI in `apps/web/src/ShopPanel.tsx` (buying) and wherever it's used — usually `SectorActions.tsx`.

---

## Add a database migration

```bash
# 1. edit apps/server/src/db/schema.ts
npm run db:generate
# 2. review the generated SQL — drizzle-kit guesses, it doesn't always guess right
# 3. commit the .sql AND drizzle/meta/
```

Non-negotiables:

- **Commit `drizzle/meta/` alongside the SQL.** The journal and snapshots are how Drizzle knows what's applied and what to diff next time.
- **Additive only, where you possibly can.** Hosted galaxies are long-lived, and the README promises accounts and galaxies survive upgrades. `0000`–`0009` only add tables and columns.
- **Never edit an applied migration.** Write a new one.
- Migrations run automatically on startup for both `app` and `worker`, serialized by `pg_advisory_lock(727001)`.

If your feature is only a new *setting*, you do **not** need a migration. That's the point of the jsonb settings blob.

---

## Add an API endpoint

Routes are grouped in `apps/server/src/routes.ts`. A `preHandler` already enforces login for everything under `/api/games` and `/api/admin`, so you never repeat that check.

```ts
app.post<P & { Body: { target?: number } }>("/api/games/:id/salvage", async (req, reply) => {
  try { return await actions.salvage(gid(req.params), req.user!.id, Number(req.body?.target)); }
  catch (e) { return fail(reply, e); }
});
```

Conventions to follow:

- **Throw `GameError`** for anything the player should read ("Not enough turns"). The error handler turns it into its status and message. Everything else becomes a generic 500 with the detail logged server-side — `hideInternals()` makes sure SQL and stack traces never reach the browser.
- **Wrap state changes in `withMail()`**, which gives you a transaction and a `mail` collector. Messages queued through `mail` are only delivered if the transaction commits.
- **Take row locks up front** — `lockPlayer(tx, id)`, `.for("update")` on ports and fighter stacks.
- **Return the fresh `StateDto`** where the client needs to re-render; that's why most actions resolve to a state object rather than `{ ok: true }`.
- **Admin routes** get `{ preHandler: requireAdmin }`.

---

## Add an NPC behaviour

`apps/server/src/npc.ts` runs once a minute (`npc-tick`, exclusive, no retry). Faction data and target selection live in `packages/shared/src/npc.ts`.

- NPCs are rows in `players` with `npc` set to a faction and `userId` null. Anything that queries "real players" must filter `isNull(players.npc)`.
- `wouldDestroy()` in the shared package is how an NPC decides whether to attack — it runs the real `resolveCombat()` and only commits if the outcome is a kill. **NPCs never pick fights they'd lose**; keep that property or they'll grind themselves down.
- `npcMoveChance` gates movement per tick, so behaviour scales with galaxy size rather than being fixed.
- Authority captains are indestructible by design and re-arm every tick; they hunt players at or below `authorityHostileAlignment` inside Core Space.

---

## Add a sector event players see live

```ts
events.emit(gameId, { kind: "salvage", sector: p.sector, alias: p.alias, message: "..." });
```

Routing is automatic and depends only on `kind`: `"reset"` goes to the whole galaxy (`g:<id>`), everything else to that sector's room (`g:<id>:s:<n>`). Emit from either process — the worker's emitter publishes through Postgres `NOTIFY` and the app relays it. See [Architecture](Architecture#realtime-and-the-cross-process-problem).

Emit **inside** the transaction only if you're happy for the event to fire on a path that might roll back; prefer emitting after commit, or use `mail` for anything that must match committed state.

---

## Checklist before a PR

```bash
npm run typecheck
npm test
npm run build          # catches esbuild/Vite resolution problems tsc won't
```

Then:

- New rule in `packages/shared`? It has a unit test.
- New setting? It's in `SETTINGS_META`, or no admin can set it.
- Schema change? `drizzle/meta/` is committed too.
- Changed a rule the guide documents? Check `apps/web/src/Guide.tsx` — its tables regenerate from constants, its prose doesn't.
- Changed the UI? Refresh the affected screenshots in `apps/web/public/guide/`. **The wiki hotlinks these straight from `main`**, so a refreshed screenshot updates the wiki with no separate edit — and a renamed or deleted one breaks wiki images silently.
- Added a ship, planet class, citadel level, gear item or corp emblem? The wiki's tables embed those sprites by filename from `apps/web/public/sprites/`. Keep the naming convention and they keep working.

## See also

- [Architecture](Architecture) · [Development Setup](Development-Setup) · [Settings Reference](Settings-Reference)
