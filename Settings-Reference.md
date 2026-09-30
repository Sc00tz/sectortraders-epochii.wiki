# Settings Reference

Every galaxy carries its own complete copy of the rules, so two galaxies on the same server can play very differently. Admins edit them from the settings page in the lobby.

<p align="center">
  <img src="https://raw.githubusercontent.com/Sc00tz/sectortraders-epochii/main/apps/web/public/guide/admin.png" alt="The per-galaxy settings page" width="860">
  <br><em>The per-galaxy settings page. Groups match the sections below; "fixed" marks the creation-only settings.</em>
</p>

Two things on that page worth knowing before you go hunting: there's a **"Find a setting"** search box, which is faster than expanding fourteen groups, and a **"Run the daily reset now"** button, which is the quickest way to apply a queued change — or to confirm your worker is alive.

## How settings work

Stored as `jsonb` on the `games` row — only your **overrides** are kept, and they're merged over the defaults on every read. Two consequences:

- **A new release's new settings appear in existing galaxies with their defaults**, with no migration and no action from you. Worth a skim of the settings page after an upgrade.
- **Reverting a setting to its default is the same as removing your override.** Nothing is baked in at creation except the creation-only group below.

Values are validated on save against per-setting bounds, and a handful of cross-checks reject contradictory combinations. A setting the code doesn't know about is rejected outright, so the settings page is the complete surface — there's no hidden tunable.

## When a change takes effect

This is the part that trips people up. There are four classes:

| Class | Meaning |
| --- | --- |
| **Immediate** | The default. Applies to the next action anyone takes |
| **Creation-only** | Fixed when the galaxy is generated. Editing it later is **rejected** — make a new galaxy |
| **At the next daily reset** | Queued until midnight in the server's `TZ` |
| **To new arrivals only** | Applies to players, raiders or Vey ships that appear *after* the change; existing ones keep what they got |

### Creation-only

These describe the shape of the galaxy itself, which is generated once and never regenerated:

`sectors` · `fedspaceSectors` · `portDensity` · `portsBuiltPct` · `twoWayWarpDensity` · `oneWayWarpDensity` · `maxWarpsPerSector` · `portMaxStockMin` · `portMaxStockMax` · `portPriceSpread` · `bigBangPlanetPct` · `colonistsStart` · `seed`

**Get these right before you create the galaxy.** Reconsidering the size of a 3,000-sector galaxy after a week of play means starting over. See [sizing guidance](Operator-Runbook#sizing-and-tuning).

> `seed` is worth knowing about: **the same seed and the same creation settings produce the same galaxy**, because generation uses a seeded PRNG. `0` picks a random one. Useful for reproducing a layout you liked, or for testing.

### At the next daily reset

`turnsPerDay` · `inactiveDays` · `portRegenPct` · `colonistsRegen` · `treasuryInterestPct` · `taxThreshold` · `taxPct` · `mawRaiders` · `mawRegenPct` · `mawFighterCap` · `veyTraders`

### To new arrivals only

| Setting | Applies to |
| --- | --- |
| `startingCredits`, `startingHolds`, `startingFighters`, `startingShip` | Traders who join after the change |
| `mawRaiderFighters` | Raiders launched after the change |
| `veyEvilPct` | Vey ships that appear after the change |

Existing players are never retroactively re-equipped. Raising `startingCredits` mid-game advantages newcomers over veterans, which may be exactly what you want in a long-running galaxy.

---

## Galaxy (set at creation)

| Setting | Default | Range | Notes |
| --- | --- | --- | --- |
| `sectors` | 1,000 | 100–30,000 | |
| `fedspaceSectors` | 10 | 1–100 | Sectors 1..n are protected Core Space |
| `portDensity` | 40% | 5–90% | Share of sectors with a port |
| `portsBuiltPct` | 95% | 10–100% | Share of possible ports actually built |
| `twoWayWarpDensity` | 30% | 0–200% | Extra warps beyond the minimum that connects everything |
| `oneWayWarpDensity` | 3% | 0–50% | Added on top of a connected graph, so nothing is stranded |
| `maxWarpsPerSector` | 6 | 2–6 | |
| `portMaxStockMin` | 1,000 | 100–100,000 | |
| `portMaxStockMax` | 3,000 | 100–100,000 | Must be ≥ the minimum |
| `portPriceSpread` | 10% | 0–50% | Per-port price variation, fixed for that port's life |
| `bigBangPlanetPct` | 3% | 0–20% | Unowned planets seeded at creation |
| `colonistsStart` | 100,000 | 0–10,000,000 | Cradle's initial colonist pool |
| `seed` | 0 | 0–2147483647 | 0 = random |

## Turns and new players

| Setting | Default | Range | Timing |
| --- | --- | --- | --- |
| `turnsPerDay` | 500 | 10–100,000 | Reset |
| `maxPlayers` | 200 | 1–10,000 | Immediate |
| `startingCredits` | 20,000 | 0–100,000,000 | New arrivals |
| `startingHolds` | 20 | 1–250 | New arrivals |
| `startingFighters` | 30 | 0–10,000 | New arrivals |
| `startingShip` | Tradewind | buyable, unrestricted hulls | New arrivals |
| `maxCourseLength` | 100 | 10–1,000 | Longest plotted course, in jumps |
| `inactiveDays` | 30 | 0–365 | Reset. **0 = never prune** |

`inactiveDays` removes traders nobody has seen in that long: their fighters, mines, beacons and notices go, their planets pass to a corpmate or become unowned, and bounties on them are refunded. The user account survives — they can rejoin as a new pilot.

## Ports and prices

| Setting | Default | Range | Timing |
| --- | --- | --- | --- |
| `commodityBasePrice.ore` | 22 | 1–100,000 | Immediate |
| `commodityBasePrice.org` | 36 | 1–100,000 | Immediate |
| `commodityBasePrice.equ` | 58 | 1–100,000 | Immediate |
| `portRegenPct` | 10% | 0–100% | Reset |
| `portDockTurns` | 1 | 0–50 | Immediate |

## Haggling

| Setting | Default | Range |
| --- | --- | --- |
| `haggleRoomMin` | 3% | 0–50% |
| `haggleRoomMax` | 10% | 0–50% |
| `haggleXpCap` | 1,000 | 1–1,000,000 |
| `haggleMaxRounds` | 3 | 1–10 |
| `haggleMaxXp` | 5 | 0–1,000 |
| `haggleShiftPct` | 30% | 0–100% |

`haggleRoomMin` must not exceed `haggleRoomMax`. Raising `haggleMaxXp` is the most direct way to speed up rank progression, since haggling is the main skill-based XP source.

## Hardware

| Setting | Default | Setting | Default |
| --- | --- | --- | --- |
| `fighterPrice` | 150 | `armidPrice` | 100 |
| `shieldPrice` | 100 | `limpetPrice` | 250 |
| `holdPriceBase` | 250 | `maxMinesCarried` | 50 |
| `holdPriceStep` | 5 | `maxMinesPerSector` | 99 |
| `genesisPrice` | 25,000 | `limpetRemovalPrice` | 5,000 |
| `maxGenesisCarried` | 5 | | |

A hold costs `holdPriceBase + holdPriceStep × (holds already owned)`.

## Shipyard

| Setting | Default |
| --- | --- |
| `shipTradeInPct` | 50% |
| `shipPrices.<hull>` | One entry per buyable hull — see [Ships and Equipment](Ships-and-Equipment) |

A hull with no price can't be bought. Setting a price to 0 makes it free, not unavailable.

## Combat and deployables

| Setting | Default | Notes |
| --- | --- | --- |
| `attackTurns` | 1 | |
| `shieldOdds` | 2 | Fighters absorbed per shield point |
| `sectorFighterOdds` | 1 | Deployed fighters fight at this |
| `offensiveCommitFactor` | 1.25 | × (target's max fighters + max shields) |
| `tollPerFighter` | 5 | |
| `armidTriggerChance` | 50% | |
| `armidDamage` | 50 | Per detonating mine |
| `minesCanDestroy` | **off** | On, mines can kill a hull outright |
| `fedMaxXp` | 1,000 | Core Space protection ends at this XP |
| `fedMaxFighters` | 50 | ...or this many fighters |
| `killXpBase` | 25 | |
| `killAlignment` | 25 | |

`minesCanDestroy` is the single biggest tone dial in the game. Off (the default), mines strip shields and fighters and leave you drifting. On, a mined sector can end a long-invested ship with no combat and no warning. Turning it on makes the galaxy dramatically more hostile.

## Planets and citadels

| Setting | Default | Setting | Default |
| --- | --- | --- | --- |
| `maxPlanetsPerSector` | 5 | `planetDefensiveOdds` | 3 |
| `landTurns` | 1 | `planetShieldOdds` | 20 |
| `genesisTurns` | 1 | `planetShieldConversion` | 10 |
| `colonistsMax` | 100,000 | `qAtmoMultiplier` | 0.5 |
| `colonistsRegen` | 750 (reset) | `planetWarpOrePerSector` | 400 |
| `treasuryInterestPct` | 2% (reset) | `interdictorOre` | 500 |
| `planetBaseOdds` | 1 | | |
| `planetOffensiveOdds` | 2 | | |

`colonistsRegen` is the real brake on empire-building — 750 a day caps how fast anyone can populate planets, regardless of credits. Raise it for a faster, bigger game.

## Corporations

| Setting | Default | Range |
| --- | --- | --- |
| `maxCorpMembers` | 5 | 2–100 |

Lowering it removes nobody; over-full corporations simply can't recruit.

## Equipment

Prices and carry limits for everything at Keystone Station:

| Setting | Default | Setting | Default |
| --- | --- | --- | --- |
| `transwarpPrice` | 50,000 | `cloakPrice` | 25,000 |
| `transwarpTurns` | 1 | `maxCloaks` | 5 |
| `transwarpOrePerSector` | 3 | `cloakFailPct` | 3% |
| `densityScannerPrice` | 2,500 | `corbomitePrice` | 100/unit |
| `holoScannerPrice` | 12,000 | `maxCorbomite` | 1,500 |
| `holoScanTurns` | 1 | `corbomiteDamage` | 5 |
| `planetScannerPrice` | 20,000 | `disruptorPrice` | 6,000 |
| `probePrice` | 3,000 | `maxDisruptors` | 10 |
| `maxProbes` | 25 | `disruptorMines` | 12 |
| `photonPrice` | 160,000 | `detonatorPrice` | 150,000 |
| `maxPhotons` | 3 | `maxDetonators` | 5 |
| `photonSeconds` | 300 | `detonatorAlignment` | −50 |
| `photonPlanetShieldLimit` | 200 | `beaconPrice` | 500 |
| | | `maxBeacons` | 10 |

Setting any `max*` to 0 effectively removes that item from the game.

## Stealing, robbing, and taxes

| Setting | Default | Notes |
| --- | --- | --- |
| `thiefAlignment` | −100 | Alignment at or below which crime is possible |
| `stealHoldsPerXp` | 0.05 | Holds stealable = XP × this (i.e. XP/20) |
| `robCreditsPerXp` | 10 | Credits robbable = XP × this |
| `crimeTurns` | 1 | |
| `crimeBustBase` | 10% | Base chance of being caught |
| `crimeBustHeat` | 8% | Extra chance per crime at that port today |
| `crimeAlignment` | −5 | Per successful crime |
| `bustXpLossPct` | 10% | Experience lost when caught |
| `bustHoldsLossPct` | 10% | Holds confiscated when caught |
| `bustDays` | 14 | Days the port refuses you |
| `taxesEnabled` | **on** | |
| `taxThreshold` | 49,999 | Reset |
| `taxPct` | 10% | Reset |
| `taxCreditsPerAlignment` | 1,500 | Alignment bought per credit taxed |

Turning `taxesEnabled` off removes the main reason for lawful players to park credits in planet treasuries, and removes one route to buying back alignment.

## Commissions, bounties, and port upgrades

| Setting | Default | Notes |
| --- | --- | --- |
| `commissionAlignment` | 500 | Alignment to request a commission |
| `commissionGrant` | 1,000 | What it raises you to — **the Warden needs 1,000** |
| `bountyMin` | 1,000 | |
| `bountyCreditsPerAlignment` | 1,000 | |
| `portUpgradeCostPerUnit` | 15 | Credits per unit of added capacity |
| `portUpgradeCreditsPerAlignment` | 5,000 | |
| `portMaxCapacity` | 30,000 | No slot grows past this |

If you lower `commissionGrant` below 1,000, a commission no longer unlocks the Warden. The two are linked by the hull's requirement, not by the setting.

## The tavern

| Setting | Default |
| --- | --- |
| `tavernPostPrice` | 100 |
| `tavernRumorPrice` | 2,000 |
| `tavernTracePrice` | 15,000 |

## NPCs

| Setting | Default | Timing | Notes |
| --- | --- | --- | --- |
| `npcsEnabled` | on | Immediate | Off **freezes** them; they don't disappear |
| `npcMoveChance` | 10% | Immediate | Per NPC per minute |
| `authorityCaptains` | 4 | Immediate | 0–4. New ones appear within a minute |
| `authorityFighters` | 3,000 | Immediate | Captains are indestructible and re-arm each tick |
| `authorityHostileAlignment` | −100 | Immediate | Attacks at or below this, in Core Space |
| `mawRaiders` | 0 | Reset | **0 = scale with galaxy size** (~1 per 200 sectors, 2–20) |
| `mawRaiderFighters` | 400 | New raiders | Drawn from the Maw treasury |
| `mawAggression` | 50% | Immediate | Chance of attacking a target it expects to beat |
| `mawSparesNewbies` | on | Immediate | Leaves pilots who'd qualify for Core Space protection alone |
| `mawLootPct` | 25% | Immediate | Share of a victim's credits taken |
| `mawRegenPct` | 20% | Reset | Toward the cap |
| `mawFighterCap` | 5,000 | Reset | |
| `mawStartFighters` | 5,000 | First appearance only | |
| `mawStartCredits` | 100,000 | First appearance only | |
| `veyTraders` | 0 | Reset | **0 = scale** (~1 per 150 sectors, 3–25) |
| `veyEvilPct` | 35% | New Vey | Share that turn raider |
| `veyAggression` | 25% | Immediate | |

`mawStartFighters` and `mawStartCredits` are read **only when the Maw first appear in a galaxy**. Changing them later does nothing — use `mawFighterCap` and `mawRegenPct` to adjust an established Maw.

Turning `npcsEnabled` off freezes NPCs in place rather than removing them, so you can pause them without losing the Maw's accumulated state.

## Cross-checks

Rejected on save:

- `haggleRoomMin` > `haggleRoomMax`
- `portMaxStockMin` > `portMaxStockMax`
- `fedspaceSectors` ≥ `sectors`

## Tuning recipes

**Faster, friendlier game** — `turnsPerDay` 1,000+, `portRegenPct` 20–30%, `colonistsRegen` 2,000+, `mawAggression` down, `minesCanDestroy` off, `taxesEnabled` off.

**Harder, more hostile game** — `minesCanDestroy` **on**, `mawAggression` 80%, `veyEvilPct` 60%, `mawSparesNewbies` off, `fedMaxFighters` down so Core Space shelters fewer people.

**Long, grindy game** — keep the defaults. They're tuned for it: 500 turns, 10% restock, 750 colonists a day, taxes on.

**Solo or two-player** — 300–500 sectors at creation, `turnsPerDay` 1,000, `npcsEnabled` on for company, `inactiveDays` 0 so nobody gets pruned during a break.

## See also

- [Operator Runbook](Operator-Runbook) — sizing, and what to check after an upgrade
- [Game Mechanics](Game-Mechanics) — the formulas these values feed
- [Extending the Game](Extending-the-Game) — adding a setting of your own
