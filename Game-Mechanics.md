# Game Mechanics

The formulas behind the in-game guide. Every number here is the **default**; your server's admin can change nearly all of them, so check the settings panel if something doesn't add up. See [Settings Reference](Settings-Reference).

The core design rule: **combat and pricing are deterministic**. No dice. You can do the arithmetic in your head before you commit a turn, and the client shows you the same numbers the server will use.

## Contents
1. [Turns](#turns)
2. [Port pricing](#port-pricing)
3. [Haggling](#haggling)
4. [Combat](#combat)
5. [Fighters, mines and tolls](#fighters-mines-and-tolls)
6. [Core Space protection](#core-space-protection)
7. [Experience, alignment and rank](#experience-alignment-and-rank)
8. [Crime and taxes](#crime-and-taxes)
9. [Planets](#planets)
10. [Citadels](#citadels)

---

## Turns

You get **500 turns per day**, restored at the daily reset (midnight in the server's timezone). Turns don't accumulate — the reset sets you back to the full amount rather than adding to what's left, so hoarding is pointless.

| Action | Turns |
| --- | --- |
| Warp one sector | 2–15, depending on hull (`turnsPerWarp`) |
| Dock at a port | 1 |
| Attack | 1 |
| Land on a planet | 1 |
| Deploy a Genesis device | 1 |
| Holo scan | 1 |
| Steal or rob | 1 |
| TransWarp jump, **any distance** | 1 + 3 Fuel Ore per sector |
| Density scan | free |

Warp cost is the single biggest practical difference between hulls. A Wasp at 2 turns per warp covers five times the ground of a Gravewell at 15.

<p align="center">
  <img src="https://raw.githubusercontent.com/Sc00tz/sectortraders-epochii/main/apps/web/public/guide/map.png" alt="The galaxy map" width="820">
  <br><em>The galaxy map shows sectors you've visited (with port classes) and their neighbours. Scroll to zoom, drag to pan, click a sector to plot a course.</em>
</p>

---

## Port pricing

Three commodities: **Fuel Ore** (base 22), **Organics** (base 36), **Equipment** (base 58).

A port's class fixes which commodities it handles and which way:

| Class | Ore | Organics | Equipment |
| --- | --- | --- | --- |
| 1 | Buys | Buys | **Sells** |
| 2 | Buys | **Sells** | Buys |
| 3 | **Sells** | Buys | Buys |
| 4 | **Sells** | **Sells** | Buys |
| 5 | **Sells** | Buys | **Sells** |
| 6 | Buys | **Sells** | **Sells** |
| 7 | **Sells** | **Sells** | **Sells** |
| 8 | Buys | Buys | Buys |

Classes 1–3 are ~60% of all ports, so the bread-and-butter routes pair a port that sells what its neighbour buys. Class 0 is a hardware depot and class 9 is Keystone Station; neither trades commodities.

<p align="center">
  <img src="https://raw.githubusercontent.com/Sc00tz/sectortraders-epochii/main/apps/web/public/guide/port.png" alt="A class 3 port" width="380">
  <br><em>A class 3 port: it sells Fuel Ore and buys Organics and Equipment.</em>
</p>

### The price curve

Price moves with how full the slot is. With `f` = fill level (0 to 1):

```
port is SELLING to you:   unit = base × portFactor × (1.3 − 0.4f)
port is BUYING from you:  unit = base × portFactor × (0.9 + 0.4f)
```

Read that as one idea: **a port pays well for what it's short of and charges dearly for what it's out of.**

- Buying from a **full** port costs `0.9×` base. Buying from a nearly empty one costs `1.3×`.
- Selling to a port with **lots of unmet demand** earns `1.3×`. Selling to a nearly satisfied one earns `0.9×`.

`portFactor` is a per-port constant randomised at galaxy creation within ±10%, so two class-3 ports aren't identical. It never changes — a genuinely cheap port stays cheap, and finding one is worth remembering.

Your whole lot is priced at the **midpoint** of the stock change, not the starting price:

```
mid = (stock − qty/2) / max
total = round(qty × unitPriceAt(base, slot, mid))
```

So big loads get a worse average price than small ones. Clearing out a port's last units is expensive; dumping a full hold of Organics on one buyer walks the price down as you go.

### Restocking

Each daily reset restores **10% of every slot's capacity**. Capacity per slot is set at creation between 1,000 and 3,000 units. Ports do *not* restock during the day, so a route you've been working hard gets steadily less profitable until midnight.

---

## Haggling

Every trade is a negotiation. The port shows a quote it will always accept; hidden behind it is a better price it *will* go to if you ask well.

<p align="center">
  <img src="https://raw.githubusercontent.com/Sc00tz/sectortraders-epochii/main/apps/web/public/guide/haggle.png" alt="The port's offer" width="380">
  <br><em>The port's offer. Type your own price and press Counter-offer, or accept.</em>
</p>

**Haggle room** grows with experience and then plateaus:

```
room = 3% + (10% − 3%) × min(1, XP / 1000)
```

A new trader can find 3% off. At 1,000 XP you can find 10%, and no more — experience past that buys you nothing at the bargaining table.

The port's hidden limit is `quote × (1 − room)` when you're buying, `quote × (1 + room)` when you're selling.

### Resolving an offer

**Offer at or past the quote** — accepted instantly, **0 XP**. If you're buying you just pay the asking price (you can't overpay). If you're selling, you get *exactly what you asked for*, so don't lowball yourself out of habit.

**Offer between the quote and the hidden limit** — accepted at your price, and you earn XP for precision:

```
skill = |quote − offer| / |quote − limit|      (0 to 1)
XP    = round(5 × skill)
```

Hitting the limit exactly is the full 5 XP. This is the only XP in the game you get purely for playing well rather than for scale, and at ~5 XP a trade, 1,000 XP is a long grind of sharp haggling.

**Offer past the limit** — the port counters, and *it gets worse*:

```
limit  moves against you by |limit − offer| × 30%
quote  becomes halfway between the new limit and the old quote
```

You get **3 rounds**. A fourth overbid and the port refuses the trade outright. Greedy opening offers are actively punished — the limit you were reaching for recedes as you push.

Practical approach: open just inside where you think the limit is, and accept the counter. Don't try to find the floor by bracketing it; each miss moves the floor.

---

## Combat

Deterministic, in two stages. Fighters kill fighters, then survivors grind through shields.

```
powerA = attackerFighters × attackerOdds
powerD = defenderFighters × defenderOdds
```

**If `powerA ≤ powerD`** — the attack wave is wiped out. The attacker loses every committed fighter; the defender loses `floor(powerA / defenderOdds)` fighters and no shields. Attacking into a stronger stack destroys your fighters for a dent.

**If `powerA > powerD`** — all defending fighters die. Then:

```
spentOnFighters = ceil(powerD / attackerOdds)
remaining       = attackers − spentOnFighters
shieldsLost     = min(shields, ceil(remaining / 2))      ← each shield point absorbs 2 fighters
remaining      −= shieldsLost × 2
ship destroyed  = all shields gone AND remaining > 0
```

So you need enough fighters to beat the defending stack, *plus* twice the defender's shield points, *plus* at least one more to land the kill. Falling one fighter short of that total means the target survives with zero shields and zero fighters — and gets to act next.

**Odds come from the hull** (`offensiveOdds` / `defensiveOdds`), and they matter more than raw numbers. A Bastion defends at **4.0** — its 2,500 fighters fight like 10,000 defensively. See [Ships and Equipment](Ships-and-Equipment).

Destroying a ship earns **25 XP** and **+25 alignment**, and pays out any [bounty](#crime-and-taxes) on the target. Your victim escapes in an escape pod; equipment and cargo go down with the hull.

---

## Fighters, mines and tolls

**Deployed fighters** fight at 1:1 regardless of whose they are, in one of three modes:

| Mode | Behaviour |
| --- | --- |
| Defensive | Hold the sector, attack anyone hostile entering |
| Offensive | Attack anyone entering. Commits up to `1.25 × (max shields + max fighters)` of the owner's hull |
| Toll | Charge passage — **5 credits per fighter** — instead of attacking |

<p align="center">
  <img src="https://raw.githubusercontent.com/Sc00tz/sectortraders-epochii/main/apps/web/public/guide/sector.png" alt="Blocked by toll fighters" width="560">
  <br><em>Blocked by toll fighters, with a Maw raider and another trader in the sector.</em>
</p>

You can always retreat to the sector you came from, whatever is blocking the way forward. `prevSector` is tracked for exactly that reason, so a blockade can trap you in place but never strand you with no legal move.

<img src="https://raw.githubusercontent.com/Sc00tz/sectortraders-epochii/main/apps/web/public/sprites/icon_armid.png" alt="" width="22"> **Burst mines** (internally `armid`): each has a **50% chance** to detonate when a ship enters, doing **50 damage** apiece. Damage hits shields first, then fighters. By default mines **cannot destroy a hull** (`minesCanDestroy: false`) — they strip you and leave you drifting. Up to 99 mines per sector, 50 carried per type.

<img src="https://raw.githubusercontent.com/Sc00tz/sectortraders-epochii/main/apps/web/public/sprites/icon_limpet.png" alt="" width="22"> **Limpet mines** attach to a hull and report that ship's position to whoever laid them, indefinitely. Removal costs **5,000 credits** at Keystone Station. If you're being hunted with uncanny accuracy, this is why.

---

## Core Space protection

Sectors 1–10 are Core Space. You're protected there only while **all three** hold:

- alignment **≥ 0**
- experience **< 1,000**
- fighters **< 50**

Lose any one and the protection lapses — including by arming up. Deliberate: Core Space shelters genuine newcomers, not veterans parking in safety. Authority captains patrol here and hunt pilots at **−100 alignment or below**.

Keystone Station sits outside the Core Space ring but counts as protected.

---

## Experience, alignment and rank

**Rank is XP only**, on 22 thresholds that double: 2, 4, 8, 16 … up to **4,194,304** XP.

**Alignment picks your title set.** At or above zero you climb the lawful ladder (Drifter → Spacer → Trader → Captain → Marshal → *Hero of the Epoch*). Below zero you get the outlaw ladder at the same thresholds (Drifter → Smuggler → Bandit → Corsair → Pirate Lord → *Villain of the Epoch*).

So a feared pirate and a decorated merchant with identical XP sit on the same rung with different names. Alignment is reputation, not power — but it gates real things: Core Space protection, the Warden hull, and whether the Authority shoots at you.

---

## Crime and taxes

### Stealing and robbing

You need **−100 alignment or lower** to try either.

```
holds you can steal = XP / 20
credits you can rob = XP × 10
```

Chance of getting caught: **10% base, plus 8% per crime already committed at that port today.** Port "heat" resets daily, so working one port repeatedly is how you get arrested. Spread crimes around.

Each success costs **5 alignment**. Getting caught costs **10% of your experience**, **10% of your cargo holds**, and the port **refuses to trade with you for 14 days**.

That XP penalty is the sting: experience is your rank and your haggle room, and it's the one resource you can't buy back.

### Taxes

Lawful pilots pay for the privilege. If taxes are on and you hold more than **49,999 credits** at the start of a day, you lose **10%** of it. Credits in a planet's treasury or a corporate account aren't counted — parking your money is the intended answer.

Paying tax buys alignment at roughly **1,500 credits per point**.

### Buying alignment

| Route | Rate |
| --- | --- |
| Paying taxes | ~1,500 credits per point |
| Posting a bounty | ~1,000 credits per point (minimum 1,000 credits) |
| Upgrading a port | ~5,000 credits per point, at 15 credits per unit of capacity |

### Commissions

At **500 alignment** you can request a commission from the Authority office, which raises you to **1,000** and unlocks the **Warden** (`imperial_starship`) — 50,000 fighters, 2,000 shields, TransWarp. The lawful path's payoff.

---

## Planets

Seven classes. `ratio` is **colonists needed per 1 unit per day** — *lower is better*:

| | Class | Type | Ore | Organics | Equipment | Max colonists | Fighter divisor |
| --- | --- | --- | --- | --- | --- | --- | --- |
| <img src="https://raw.githubusercontent.com/Sc00tz/sectortraders-epochii/main/apps/web/public/sprites/planet_m.png" alt="Class M" width="52"> | **M** | Earth-like | 3 | 7 | 13 | 30,000 | 10 |
| <img src="https://raw.githubusercontent.com/Sc00tz/sectortraders-epochii/main/apps/web/public/sprites/planet_k.png" alt="Class K" width="52"> | **K** | Desert | 2 | 100 | 500 | 40,000 | 15 |
| <img src="https://raw.githubusercontent.com/Sc00tz/sectortraders-epochii/main/apps/web/public/sprites/planet_o.png" alt="Class O" width="52"> | **O** | Oceanic | 20 | 2 | 100 | 200,000 | 15 |
| <img src="https://raw.githubusercontent.com/Sc00tz/sectortraders-epochii/main/apps/web/public/sprites/planet_l.png" alt="Class L" width="52"> | **L** | Mountainous | 2 | 5 | 20 | 40,000 | 12 |
| <img src="https://raw.githubusercontent.com/Sc00tz/sectortraders-epochii/main/apps/web/public/sprites/planet_c.png" alt="Class C" width="52"> | **C** | Glacial | 50 | 100 | 500 | 100,000 | 25 |
| <img src="https://raw.githubusercontent.com/Sc00tz/sectortraders-epochii/main/apps/web/public/sprites/planet_h.png" alt="Class H" width="52"> | **H** | Volcanic | 1 | — | 500 | 100,000 | 50 |
| <img src="https://raw.githubusercontent.com/Sc00tz/sectortraders-epochii/main/apps/web/public/sprites/planet_u.png" alt="Class U" width="52"> | **U** | Gaseous | — | — | — | 3,000 | — |

**M is the all-rounder** — the only class that produces all three commodities at a sane rate. **H is the Fuel Ore engine** at 1 colonist per unit per day. **O scales**: 200,000 colonists and excellent Organics. **U produces nothing** and is the rarest; its only value is as a citadel site.

### Production

```
production per commodity = floor(colonists_assigned × k / ratio)
fighters per day         = floor(total production / figFactor)
```

`k` is the efficiency multiplier, and it's the trap:

```
k = 1                                                  while total ≤ maxColonists / 2
k = (half − (total − half) × 0.5) / total              beyond that
```

**Output peaks at 50% of maximum population.** Past the halfway mark every extra colonist costs you *half a productive colonist*. A class-M planet is at its best at 15,000 colonists, not 30,000 — and cramming it to capacity produces meaningfully less than leaving it half full. Fill planets to half and start another one.

Colonists come from **Cradle** (sector 1), which regenerates **750 per day** up to a pool of 100,000. That's the real constraint on an empire: not credits, but the colonist supply.

<img src="https://raw.githubusercontent.com/Sc00tz/sectortraders-epochii/main/apps/web/public/sprites/icon_genesis.png" alt="" width="22"> Up to 5 planets per sector. A Genesis device costs **25,000 credits**, you can carry 5, and deploying one takes a turn.

<p align="center">
  <img src="https://raw.githubusercontent.com/Sc00tz/sectortraders-epochii/main/apps/web/public/guide/planet.png" alt="The Planet tab" width="400">
  <br><em>The Planet tab: colonists and what they make, storage, citadel, treasury and defenses.</em>
</p>

---

## Citadels

Six levels, built one at a time over several days. Each level needs colonists **present** (a requirement, not a payment) plus Fuel Ore, Organics and Equipment **consumed**.

| | Level | Name | Gives you |
| --- | --- | --- | --- |
| <img src="https://raw.githubusercontent.com/Sc00tz/sectortraders-epochii/main/apps/web/public/sprites/citadel_1.png" alt="Citadel level 1" width="56"> | 1 | Planetary Treasury | Stores credits, pays **2% daily interest** |
| <img src="https://raw.githubusercontent.com/Sc00tz/sectortraders-epochii/main/apps/web/public/sprites/citadel_2.png" alt="Citadel level 2" width="56"> | 2 | Combat Control Computer | Planet fighters fight at **2:1 attacking, 3:1 defending** |
| <img src="https://raw.githubusercontent.com/Sc00tz/sectortraders-epochii/main/apps/web/public/sprites/citadel_3.png" alt="Citadel level 3" width="56"> | 3 | Quasar Cannon | Fires on enemy ships in the sector, burns Fuel Ore |
| <img src="https://raw.githubusercontent.com/Sc00tz/sectortraders-epochii/main/apps/web/public/sprites/citadel_4.png" alt="Citadel level 4" width="56"> | 4 | Planetary TransWarp | Moves the planet — 400 Fuel Ore per sector |
| <img src="https://raw.githubusercontent.com/Sc00tz/sectortraders-epochii/main/apps/web/public/sprites/citadel_5.png" alt="Citadel level 5" width="56"> | 5 | Planetary Shield | Converts ship shields to planetary shields, **10:1** |
| <img src="https://raw.githubusercontent.com/Sc00tz/sectortraders-epochii/main/apps/web/public/sprites/citadel_6.png" alt="Citadel level 6" width="56"> | 6 | Interdictor Generator | Stops enemy ships leaving the sector, 500 Fuel Ore per attempt |

The citadel's art changes with each level, and it's drawn in the **sector view** for every planet — not just your own. So you can read an enemy planet's citadel level, and whether it's shielded or running an interdictor, before you commit to anything. What you *can't* see without a **planet scanner** is the actual fighter and shield counts.

Costs scale with level. Given a class's published all-six total, level `L` costs `total × L/21` of each commodity and `total.colonists × L/6` colonists present:

```
level 1 → 1/21 of the total       level 4 → 4/21
level 2 → 2/21                    level 5 → 5/21
level 3 → 3/21                    level 6 → 6/21   ← the last level is 6× the first
```

For a class-M planet (totals: 6,000 colonists, 3,300 ore, 3,300 org, 5,000 equ, 43 days):

| Level | Colonists | Ore | Organics | Equipment | Days |
| --- | --- | --- | --- | --- | --- |
| 1 | 1,000 | 157 | 157 | 238 | 2 |
| 2 | 2,000 | 314 | 314 | 476 | 4 |
| 3 | 3,000 | 471 | 471 | 714 | 6 |
| 4 | 4,000 | 629 | 629 | 952 | 8 |
| 5 | 5,000 | 786 | 786 | 1,190 | 10 |
| 6 | 6,000 | 943 | 943 | 1,429 | 12 |

Roughly 42 days of building for the full set, which is the intended scale — a level 6 citadel is a months-long project, not a weekend's work.

> The published per-class figures don't state whether they're per level or for all six. This game reads them as **all six** and spreads them by weight. See [Design Notes](Design-Notes).

### Defending a planet

Attackers hit **planetary shields first** — each absorbs **20** fighters, far better than a ship's 2. Only once every shield is gone do the planet's fighters fight back, at **3:1** with a Combat Control Computer. If the attacker's remaining wave beats them, the planet is captured.

Planetary shields are converted from ship shields at 10:1, so 10,000 ship shields become 1,000 planetary shields — which soak 20,000 fighters. **Shields, not fighters, are what make a planet hard to take.**

**Quasar Cannon** burns a configurable share of stored Fuel Ore:

```
burned = floor(stored_ore × pct / 100)
sector shot:      damage = floor(burned / 3)
atmospheric shot: damage = floor(burned × 0.5)
```

---

## See also

- [Ships and Equipment](Ships-and-Equipment) — the stat tables
- [Settings Reference](Settings-Reference) — what your server may have changed
- [Design Notes](Design-Notes) — which of these numbers are canon and which are ours
