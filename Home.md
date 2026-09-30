# Sector Traders: Epoch II

A web-based multiplayer space trading game. You get a few hundred turns a day, a small ship, and a galaxy of ports that pay well for what they're short of. What you do with that is up to you: run cargo, plant colonies, lay mines, form a corporation, or hunt the people who do.

The [README](https://github.com/Sc00tz/sectortraders-epochii/blob/main/README.md) is the canonical install guide and the fastest way to get a server running. **This wiki is the depth behind it** — the formulas, the internals, the operational detail, and the reasoning.

## Start here

### Playing

| Page | What's in it |
| --- | --- |
| **[Game Mechanics](Game-Mechanics)** | The actual formulas: port pricing, haggling, combat resolution, crime, planet production, citadel costs |
| **[Ships and Equipment](Ships-and-Equipment)** | All 16 hulls with stats and commentary, hardware, equipment, and who the NPCs are |

If you want one thing: **combat and pricing are deterministic**. There are no dice. You can work out the result before you spend the turn, and the client shows you the same numbers the server will use.

### Running a server

| Page | What's in it |
| --- | --- |
| **[Operator Runbook](Operator-Runbook)** | Reverse proxies, real backups, rollback, monitoring, sizing, hardening, subtle failure modes |
| **[Settings Reference](Settings-Reference)** | Every tunable, its default, and — critically — *when a change takes effect* |

If you want one thing: **the first account to register becomes the admin.** Register yours before you share the URL. [Details](Operator-Runbook#do-this-before-you-share-the-url).

### Contributing

| Page | What's in it |
| --- | --- |
| **[Architecture](Architecture)** | The workspace layout, the shared-rules idea, the two processes, realtime, the data model |
| **[Development Setup](Development-Setup)** | Local install, commands, tests, migrations, and how to become admin locally |
| **[Extending the Game](Extending-the-Game)** | Task recipes: add a setting, a ship, a piece of equipment, a migration, an endpoint, an NPC behaviour |

If you want one thing: **game rules live in `packages/shared` as pure functions**, imported by both the server and the browser. That's why the client can preview outcomes honestly instead of guessing. [Details](Architecture#the-central-idea-shared-pure-rules).

### Design

| Page | What's in it |
| --- | --- |
| **[Design Notes](Design-Notes)** | What's inherited and what's invented, the renaming map, the deliberate choices, the open questions |

---

## The shape of the thing

A **galaxy** is a graph of sectors joined by warps, generated once from a seed. Sectors 1–10 are **Core Space**, where the Sector Authority keeps newcomers safe. Sector 1 holds **Cradle**, the source of every colonist in the game. **Keystone Station** sells hulls and equipment; three **depots** sell fighters, shields, holds and mines.

Around 40% of sectors have a **port**, each of class 1–8, which fixes what it buys and what it sells. Prices move with stock — a port short of Organics pays well for them and a port full of them doesn't. That's the whole economy, and everything else is built on the margin between two ports.

You have a **ship** with a fighter capacity, a shield capacity, cargo holds, and a turn cost per warp. Fighters can be deployed in a sector to hold it, charge a toll, or attack. Mines can be laid. **Genesis devices** make planets; planets make commodities and fighters and eventually **citadels**, which take about six weeks of real time to finish. **Corporations** let up to five players share territory, credits and planets.

Every day at the reset, turns are restored, ports restock 10%, planets produce, treasuries pay interest, taxes are collected, and inactive traders are pruned.

Three **NPC factions** share the galaxy: the **Authority** police the core, **the Maw** raid from a hidden base, and **the Vey** trade — mostly.

## A note on the numbers

Every figure in this wiki is a **default**. Admins can change nearly all of them per galaxy, so if something doesn't match your server, check the settings panel — and if the arithmetic seems wrong, your server probably isn't running stock.

Beyond that: some of these numbers are documented figures from the design the game descends from, and some are playtest guesses the project made up. The code marks which is which, and [Design Notes](Design-Notes#the-provenance-convention) explains how to read those marks. It's worth knowing before you tune anything.

## Links

- [Repository](https://github.com/Sc00tz/sectortraders-epochii) · [README](https://github.com/Sc00tz/sectortraders-epochii/blob/main/README.md) · [Issues](https://github.com/Sc00tz/sectortraders-epochii/issues)
- Licensed **MIT** — see [LICENSE](https://github.com/Sc00tz/sectortraders-epochii/blob/main/LICENSE)

There's also an **in-game guide** with 19 sections and screenshots, reachable from the game itself. Its tables are generated from the same constants the server uses, so for anything version-specific it's the most current reference for *your* server.
