# Design Notes

Why the game is shaped the way it is, what it inherits, and what it invented. Useful if you're contributing, tuning a server, or just wondering why the code says `armid` and the screen says "burst mine".

## Contents
1. [Lineage](#lineage)
2. [The provenance convention](#the-provenance-convention)
3. [What the names used to be](#what-the-names-used-to-be)
4. [Deliberate design decisions](#deliberate-design-decisions)
5. [Known ambiguities](#known-ambiguities)
6. [Contributing in the same spirit](#contributing-in-the-same-spirit)

---

## Lineage

Sector Traders: Epoch II is a from-scratch web reimplementation of the **TradeWars 2002 v3** style of game: a sector-graph galaxy, three commodities, port classes 1–8, turns per day, fighters and mines, planets and citadels, corporations, and a protected starting region.

The structure is faithful. The *surface* — every name, every piece of art, every NPC, every rank title — is original. That's not accidental, and it's not just legal caution: it means the game can be read and played on its own terms, without needing to know the ancestor.

The design specification itself is **not in this repository**. It lives in the project's own docs. So the code is the only authority here, and the wiki reflects the code.

## The provenance convention

This is the most useful thing to know about the codebase. `packages/shared/src/settings.ts` carries a comment convention on nearly every value, and it's load-bearing:

| Marker | Means |
| --- | --- |
| *(unmarked)* | From the design spec — a documented figure. Change with care |
| `// unverified` | **Not documented for TW2002 v3.** A starting point for playtesting |
| `// ours` | Original to this game. No ancestor at all |

The file's own header says it plainly:

> *Values marked "unverified" are not documented for TW2002 v3 and are starting points for playtesting.*

### What this means in practice

**Roughly all of the ship stat blocks and the rank thresholds are spec.** Those tables are the load-bearing inheritance, and they're the numbers least worth second-guessing.

**Most of the crime, tavern, equipment and NPC economy is `ours`.** `crimeBustBase`, `crimeBustHeat`, `crimeAlignment`, `bustHoldsLossPct`, `corbomiteDamage`, `photonSeconds`, `detonatorPrice`, `beaconPrice`, the three tavern prices, `bountyMin`, `portUpgradeCostPerUnit`, `maxGenesisCarried`, `planetBaseOdds`, `bigBangPlanetPct`, `colonistsStart`, and the density/holo/planet scanner prices are all invented. The spec says "stealing costs holds"; *how many* holds is ours.

**Several core pacing figures are `unverified`**, including `turnsPerDay`, `startingCredits`, the three `commodityBasePrice` values, `portMaxStockMin`/`Max`, `portRegenPct`, `tollPerFighter`, `armidDamage`, `killXpBase` and `killAlignment`.

That last group is worth an operator's attention: **the numbers that most define how your server feels are the ones with the least authority behind them.** If the economy seems off for your group, you aren't fighting canon — you're adjusting a playtest guess. See [Settings Reference](Settings-Reference#tuning-recipes).

**The NPC hulls split three ways.** The Maw's three come from the spec's pirate hull table; the Authority Patrol Cruiser is ours and unverified; the Vey hulls are entirely ours, "for playtesting" in the code's own words.

## What the names used to be

### Places

Defined in exactly one file, `packages/shared/src/names.ts`, with the note *"Change them here; nothing else hard-codes them."*

| This game | The original |
| --- | --- |
| **Core Space** (sectors 1–10) | FedSpace |
| **Keystone Station** | Stardock |
| **Cradle** (sector 1's world) | The sector 1 home world |
| **Cradle / Deepstone / Ringwall Depot** | The three class-0 hardware depots |

The art each port gets, from `stationSpriteFor()`:

| | Port | Sprite |
| --- | --- | --- |
| <img src="https://raw.githubusercontent.com/Sc00tz/sectortraders-epochii/main/apps/web/public/sprites/station_stardock.png" alt="Keystone Station" width="64"> | Keystone Station (class 9) | `station_stardock` |
| <img src="https://raw.githubusercontent.com/Sc00tz/sectortraders-epochii/main/apps/web/public/sprites/station_special_home.png" alt="Cradle Depot" width="64"> | Cradle Depot (class 0) | `station_special_home` |
| <img src="https://raw.githubusercontent.com/Sc00tz/sectortraders-epochii/main/apps/web/public/sprites/station_special_asteroid.png" alt="Deepstone Depot" width="64"> | Deepstone Depot (class 0) | `station_special_asteroid` |
| <img src="https://raw.githubusercontent.com/Sc00tz/sectortraders-epochii/main/apps/web/public/sprites/station_special_ring.png" alt="Ringwall Depot" width="64"> | Ringwall Depot (class 0) | `station_special_ring` |
| <img src="https://raw.githubusercontent.com/Sc00tz/sectortraders-epochii/main/apps/web/public/sprites/station_trade_port.png" alt="A trade port" width="64"> | Any ordinary port (class 1–8) | `station_trade_port` |

Two artifacts of the renaming are visible right there:

- **Sprite filenames weren't renamed**, so Keystone Station's art is still `station_stardock.png`. Same principle as the hull ids — only what players see changed.
- **The depots were renamed twice.** `stationSpriteFor()` matches `/^(Deepstone|Outer)/` and `/^(Ringwall|Frontier)/`, because an earlier version of this game called them *Outer* and *Frontier*. The depot sprite is picked by matching the port's **name**, so galaxies generated before that rename would otherwise have lost their art. It's a small piece of back-compatibility that tells you these names have already changed once and may again.

### Mines

| | Player sees | Stored as |
| --- | --- | --- |
| <img src="https://raw.githubusercontent.com/Sc00tz/sectortraders-epochii/main/apps/web/public/sprites/icon_armid.png" alt="" width="30"> | **burst mine** | `armid` |
| <img src="https://raw.githubusercontent.com/Sc00tz/sectortraders-epochii/main/apps/web/public/sprites/icon_limpet.png" alt="" width="30"> | limpet mine | `limpet` |

`MINE_NAME` maps between them. The internal key stayed because it's persisted in the database; only the label changed.

### Ships

Hull **ids keep the original reference names because they're stored in `players.ship`** — renaming one would orphan every existing save. Display names are ours. So the database and the screen disagree by design:

| | Internal id | Display name |
| --- | --- | --- |
| <img src="https://raw.githubusercontent.com/Sc00tz/sectortraders-epochii/main/apps/web/public/sprites/ship_merchant_cruiser.png" alt="Tradewind" width="56"> | `merchant_cruiser` | Tradewind |
| <img src="https://raw.githubusercontent.com/Sc00tz/sectortraders-epochii/main/apps/web/public/sprites/ship_scout_marauder.png" alt="Wasp" width="56"> | `scout_marauder` | Wasp |
| <img src="https://raw.githubusercontent.com/Sc00tz/sectortraders-epochii/main/apps/web/public/sprites/ship_missile_frigate.png" alt="Lancer" width="56"> | `missile_frigate` | Lancer |
| <img src="https://raw.githubusercontent.com/Sc00tz/sectortraders-epochii/main/apps/web/public/sprites/ship_battleship.png" alt="Bulwark" width="56"> | `battleship` | Bulwark |
| <img src="https://raw.githubusercontent.com/Sc00tz/sectortraders-epochii/main/apps/web/public/sprites/ship_corporate_flagship.png" alt="Magnate" width="56"> | `corporate_flagship` | Magnate |
| <img src="https://raw.githubusercontent.com/Sc00tz/sectortraders-epochii/main/apps/web/public/sprites/ship_colonial_transport.png" alt="Homesteader" width="56"> | `colonial_transport` | Homesteader |
| <img src="https://raw.githubusercontent.com/Sc00tz/sectortraders-epochii/main/apps/web/public/sprites/ship_cargotran.png" alt="Longhaul" width="56"> | `cargotran` | Longhaul |
| <img src="https://raw.githubusercontent.com/Sc00tz/sectortraders-epochii/main/apps/web/public/sprites/ship_merchant_freighter.png" alt="Coaster" width="56"> | `merchant_freighter` | Coaster |
| <img src="https://raw.githubusercontent.com/Sc00tz/sectortraders-epochii/main/apps/web/public/sprites/ship_imperial_starship.png" alt="Warden" width="56"> | `imperial_starship` | Warden |
| <img src="https://raw.githubusercontent.com/Sc00tz/sectortraders-epochii/main/apps/web/public/sprites/ship_havoc_gunstar.png" alt="Hellion" width="56"> | `havoc_gunstar` | Hellion |
| <img src="https://raw.githubusercontent.com/Sc00tz/sectortraders-epochii/main/apps/web/public/sprites/ship_starmaster.png" alt="Meridian" width="56"> | `starmaster` | Meridian |
| <img src="https://raw.githubusercontent.com/Sc00tz/sectortraders-epochii/main/apps/web/public/sprites/ship_constellation.png" alt="Harrier" width="56"> | `constellation` | Harrier |
| <img src="https://raw.githubusercontent.com/Sc00tz/sectortraders-epochii/main/apps/web/public/sprites/ship_tkhasi_orion.png" alt="Stiletto" width="56"> | `tkhasi_orion` | Stiletto |
| <img src="https://raw.githubusercontent.com/Sc00tz/sectortraders-epochii/main/apps/web/public/sprites/ship_tholian_sentinel.png" alt="Bastion" width="56"> | `tholian_sentinel` | Bastion |
| <img src="https://raw.githubusercontent.com/Sc00tz/sectortraders-epochii/main/apps/web/public/sprites/ship_taurean_mule.png" alt="Burro" width="56"> | `taurean_mule` | Burro |
| <img src="https://raw.githubusercontent.com/Sc00tz/sectortraders-epochii/main/apps/web/public/sprites/ship_interdictor_cruiser.png" alt="Gravewell" width="56"> | `interdictor_cruiser` | Gravewell |

If you're reading a database row, a log line or an API payload, you'll see the left column. If you're reading the screen, the right. `ShipType.name` is display-only and safe to change; `ShipType.id` is not.

### NPCs

**All NPC names are original** — the code notes the spec required exactly that.

| Faction | Role |
| --- | --- |
| **The Sector Authority** | Police the protected core. Indestructible captains — Ilse Marrow, Josiah Kade, Dante Solari, and Fleet Admiral Scooter |
| **The Maw** | Raiders from a hidden home base, led by **Warlord Skarn**. Individual raiders are generated: "Hookjaw of the Maw", "Cinder of the Maw" |
| **The Vey** | Wandering alien traders with generated syllabic names: "Vaelaquel of the Vey". 35% turn raider |

### Rank titles

The 22 doubling XP thresholds are spec. **The titles are ours** — 23 entries on each ladder, from `Drifter` up to either **Hero of the Epoch** or **Villain of the Epoch**, chosen by the sign of your alignment. A pirate and a merchant with identical XP stand on the same rung with different names.

## Deliberate design decisions

These aren't inherited; they're choices this implementation made, and they explain a lot of the code.

### Combat and pricing are deterministic

No dice in the outcome. `resolveCombat()` is a pure function of the two sides' fighters, odds and shields, and `quoteTotal()` is a pure function of stock and quantity. Two consequences:

- **The client can show you the true result before you commit a turn**, because it runs the same function the server will.
- **It's all unit-testable** without a database or a running server.

Randomness is confined to where it belongs: galaxy generation (seeded, reproducible), mine trigger chance, crime busts, cloak failure, NPC decisions.

### Rules live in one place, shared by both sides

`packages/shared` holds the game's rules as pure functions, imported by **both** the server and the browser. The server is the authority; the browser uses the same code to preview honestly rather than approximating. This is the single most important structural decision in the project — see [Architecture](Architecture#the-central-idea-shared-pure-rules).

The practical test for a contributor: *does this rule need database state?* No → shared package, with a test. Yes → server, calling a shared function for the arithmetic.

### Settings are data, not code

Every galaxy stores only its **overrides** in a `jsonb` column, merged over the defaults on read. So new settings appear in old galaxies with no migration, and two galaxies on one server can play entirely differently. The price is that adding a setting means registering it in `SETTINGS_META` as well — and if you don't, no admin can set it at all. That guard is intentional.

### Production peaks at half capacity

A planet's output is maximised at **50% of its maximum colonists**, and gets worse beyond it. Filling a class-M planet to 30,000 colonists produces *less* than leaving it at 15,000.

This is the anti-snowball mechanism. Without it, empire-building is just "fill everything"; with it, the optimal play is breadth — many half-full planets — which needs territory, which needs defending. Combined with Cradle's 750 colonists a day, it's what keeps a big empire genuinely expensive.

### Mines don't kill by default

`minesCanDestroy` defaults to **off**: mines strip shields and fighters and leave you drifting, but never destroy the hull. It's the single biggest tone dial in the game, and the default is the forgiving one deliberately — an unannounced mine field shouldn't end a month's investment. Operators who want a hostile galaxy can turn it on.

### Core Space shelters newcomers, not veterans

Protection requires **all three** of alignment ≥ 0, XP < 1,000, and fighters < 50. Arming up costs you the protection. It's a nursery, not a fortress, and it can't be exploited as a safe harbour by anyone who's grown out of it.

### One image, two roles

The same Docker image runs as `app` or `worker`, chosen by `process.argv[2]`. No second Dockerfile, no build matrix, no drift between them. The cost is that both processes run migrations at startup — hence the `pg_advisory_lock(727001)`.

### Realtime goes through Postgres

`LISTEN`/`NOTIFY` on channel `st_events` bridges worker-side events into the app's Socket.IO rooms. It could have been Redis; using the database the project already has means one fewer service to run, back up and monitor. See [Architecture](Architecture#realtime-and-the-cross-process-problem).

### First registration wins

`isAdmin: count === 0`. There's no invite token, no bootstrap console, no env var. Delightfully simple to self-host, and a real hazard on a public address — which is why it's the first thing in the [Operator Runbook](Operator-Runbook#do-this-before-you-share-the-url).

Related deliberate omissions: **no password reset**, and **open registration**. Both are "small self-hosted game" tradeoffs, not oversights.

## Known ambiguities

Places where the source material didn't settle a question and this implementation had to pick.

**Citadel costs: per level, or for all six?** The published per-class figures don't say. This game reads them as **the total for all six levels** and spreads them by weight — level `L` costs `total × L/21`, so level 6 costs six times level 1. The alternative reading (each level costs the full published figure) would make a citadel roughly 3.5× more expensive. The chosen reading gives a class-M citadel a ~42-day build, which feels like the intended scale for a months-long project.

**Corbomite arithmetic isn't documented**, so `corbomiteDamage: 5` per unit is ours. At the 1,500-unit cap that's 7,500 damage to whoever kills you.

**"Stealing costs holds"** is all the spec says about being caught. `bustHoldsLossPct: 10%`, `bustXpLossPct: 10%` and `bustDays: 14` are this game's answers.

**Authority captain stats are unverified.** 50,000 fighters and 5,000 shields on an indestructible hull is a number chosen to look convincing, not one that was documented.

If you have better information on any of these, changing them is a one-line edit to a default — that's what the convention is for.

## Contributing in the same spirit

1. **Keep the provenance comments.** A new setting gets `// ours` or `// unverified` unless you can point at a documented figure. Future contributors need to know which numbers are negotiable.
2. **Original names only.** New places go in `names.ts`. New NPCs get invented names. New hulls get an original display name — and if the id has to encode something, remember the id is permanent.
3. **New rules go in `packages/shared`, with a test.** If it doesn't need the database, it doesn't belong in the server.
4. **Prefer determinism.** If a mechanic can be resolved by arithmetic the player could do themselves, resolve it that way.
5. **Additive migrations.** Hosted galaxies are long-lived and the README promises they survive upgrades.

See [Extending the Game](Extending-the-Game) for the step-by-step recipes.

## See also

- [Architecture](Architecture) — how the structural decisions are actually implemented
- [Game Mechanics](Game-Mechanics) — the formulas, with the defaults
- [Settings Reference](Settings-Reference) — every tunable, and which ones are guesses
