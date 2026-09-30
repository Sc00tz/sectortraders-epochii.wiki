# Ships and Equipment

Default stats and prices. Your server's admin can change every price and the starting hull; stat blocks are fixed in code. The in-game guide generates its tables from the same constants, so it's always current for your server — this page is the reference plus commentary.

## Ships

Sold at Keystone Station. Trading in credits you **50% of the old hull's price**.

| Ship | Price | Turns/warp | Off. odds | Def. odds | Fighters | Shields | Holds | TransWarp |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **Wasp** | 13,200 | **2** | **2.0** | **2.0** | 250 | 100 | 25 | — |
| **Tradewind** | 26,300 | 3 | 1.0 | 1.0 | 2,500 | 400 | 75 | — |
| **Bastion** | 27,000 | 4 | 1.0 | **4.0** | 2,500 | 4,000 | 50 | — |
| **Lancer** | 28,800 | 3 | 1.3 | 1.3 | 5,000 | 400 | 60 | — |
| **Hellion** | 29,500 | 3 | 1.2 | 1.2 | 10,000 | 3,000 | 50 | **yes** |
| **Stiletto** | 36,000 | 2 | 1.1 | 1.1 | 750 | 750 | 60 | — |
| **Coaster** | 36,200 | **2** | 0.8 | 0.8 | 300 | 500 | 65 | — |
| **Bulwark** | 40,500 | 4 | 1.6 | 1.6 | 10,000 | 750 | 80 | — |
| **Harrier** | 40,500 | 3 | 1.4 | 1.4 | 5,000 | 750 | 80 | — |
| **Meridian** | 48,000 | 3 | 1.4 | 1.4 | 5,000 | 2,000 | 73 | — |
| **Burro** | 53,600 | 4 | 0.5 | 0.5 | 300 | 600 | 150 | — |
| **Homesteader** | 54,400 | 6 | 0.6 | 0.6 | 200 | 500 | **250** | — |
| **Longhaul** | 59,400 | 4 | 0.8 | 0.8 | 400 | 1,000 | 125 | — |
| **Magnate** | 71,000 | 3 | 1.2 | 1.2 | 20,000 | 1,500 | 85 | **yes** |
| **Warden** | 128,600 | 4 | 1.5 | 1.5 | **50,000** | 2,000 | 150 | **yes** |
| **Gravewell** | 150,000 | **15** | 1.2 | 1.2 | **100,000** | 4,000 | 40 | — |

**Magnate** requires corporation membership. **Warden** requires an Authority commission (500 alignment to request). Everything else is available to anyone with the credits.

### Reading the table

**Odds multiply your fighters.** They matter more than raw fighter capacity, because they apply to whatever you actually commit. The **Bastion** at 4.0 defensive is the clearest case: 2,500 fighters that defend like 10,000, behind 4,000 shields that soak 8,000 attacking fighters. For 27,000 credits it is extremely hard to kill, and nearly useless on offence at 1.0.

**The Wasp is the sharpest early buy.** 2.0 on both sides and 2 turns per warp for 13,200 credits. Only 250 fighters, so it dies to anything serious, but pound for pound and turn for turn nothing else comes close at that price.

**Turns per warp is the hidden cost.** At 500 turns a day, a 2-turn hull makes 250 jumps and a 6-turn Homesteader makes 83. The Homesteader's 250 holds only pay off on short, dense routes; over distance the turn cost eats the capacity advantage.

**The Gravewell is a fortress, not a ship.** 100,000 fighters and 4,000 shields, at 15 turns per warp — 33 jumps a day. It exists to sit somewhere and deny it to everyone else.

**Hellion is the cheap TransWarp.** 29,500 credits for a transwarp-capable hull, versus 71,000 for the Magnate and 128,600 for the Warden. If you want to cross the galaxy for one turn and 3 Fuel Ore per sector, this is the budget entry.

**Cargo hulls in order of holds per credit:** Burro (150 holds / 53,600) and Homesteader (250 / 54,400) are the volume options; the Homesteader wins on holds but loses badly on turns. Longhaul's 125 holds come with 1,000 shields, making it the survivable freighter.

---

## Hardware

Sold at the three depots (**Cradle Depot**, **Deepstone Depot**, **Ringwall Depot**, class 0) and at Keystone Station.

| Item | Price | Notes |
| --- | --- | --- |
| Fighter | 150 | Up to your hull's maximum |
| Shield point | 100 | Each absorbs **2** attacking fighters |
| Cargo hold | **250 + 5 × holds owned** | Gets progressively more expensive |
| Burst mine | 100 | 50 carried, 99 per sector |
| Limpet mine | 250 | 50 carried |
| Genesis device | 25,000 | 5 carried |
| Limpet removal | 5,000 | Keystone Station only |

Holds are priced incrementally, so the cost of your *next* hold depends on how many you already have:

```
cost of holds n+1 … n+q  =  Σ (250 + 5 × i)  for i = n … n+q−1
```

Going from 20 to 30 holds costs 3,725. Going from 100 to 110 costs 7,725. Expanding a Homesteader to its full 250 holds is a serious investment, and it's why buying a bigger hull is often cheaper than growing a small one.

**Shields are the best credit-for-survival buy in the game.** At 100 credits each and 2 fighters absorbed apiece, a shield point stops 300 credits of enemy fighters. Fighters cost 150 and stop roughly one enemy fighter at even odds.

---

## Equipment

Sold at **Keystone Station** only. Two kinds: **installed** (bought once, permanent) and **carried** (consumed, capped).

### Installed

| Item | Price | Does |
| --- | --- | --- |
| **TransWarp drive** | 50,000 | Jump to any sector for 1 turn + 3 Fuel Ore per sector. Only on hulls built for it |
| **Density scanner** | 2,500 | **Free** scan of what's massed in each neighbouring sector |
| **Holo scanner** | 12,000 | 1 turn to see ports, ships, planets and fighters next door |
| **Planet scanner** | 20,000 | See a planet's defences and stock before you land or attack |

The **density scanner at 2,500 credits costs no turns to use** and is the single best-value purchase in the game. Buy it first. It won't tell you *what's* next door, only how much mass is there — but that's enough to avoid walking into a fighter stack, and it's free forever.

### Carried

| Item | Price | Max | Does |
| --- | --- | --- | --- |
| **Marker beacon** | 500 | 10 | Leaves a message in a sector for anyone arriving |
| **Corbomite** | 100/unit | 1,500 | **5 damage** to whoever destroys you, per unit |
| **Ether probe** | 3,000 | 25 | Flies a course, reports every sector, until fighters shoot it down |
| **Mine disruptor** | 6,000 | 10 | Clears up to **12** mines here or next door |
| **Cloaking device** | 25,000 | 5 | Hides your parked ship until you next act. **3% chance to fail** each daily reset |
| **Photon missile** | 160,000 | 3 | Disables fighters and weak planet defences next door for **5 minutes** |
| **Atomic detonator** | 150,000 | 5 | Destroys a planet you've landed on. **−50 alignment** |

**Corbomite** at full load is 1,500 units for 150,000 credits and 7,500 damage to your killer — enough to strip a substantial hull. It's a deterrent, not a weapon; it only fires when you die.

**Photon missiles** are a 5-minute window, not a kill. Planets with **200 or more shields shrug them off entirely**, so they're for clearing sector fighters and softening weak planets, not for cracking a real citadel.

**Cloaks fail 3% of the time at each reset.** Over a month of parking cloaked that's better than even odds of being exposed at least once. Don't treat a cloak as permanent cover.

> Equipment is stored on your ship and **lost with the hull**. Everything in this section is gone if you're destroyed — including an unused 150,000-credit detonator.

---

## Who else is out there

Three NPC factions. NPCs move and act on a one-minute tick, and **only attack when the arithmetic says they'd win** — they run the real combat resolver before committing.

| Faction | Hulls | Behaviour |
| --- | --- | --- |
| **The Sector Authority** | Authority Patrol Cruiser (50,000 fighters, 5,000 shields) | Police the protected core. **Captains cannot be destroyed** and re-arm every tick. They hunt pilots at −100 alignment or below inside Core Space |
| **The Maw** | Raider, Battle Cruiser, Dreadnought | Raiders from a hidden home base. Attack anyone they think they can beat and take **25% of the victim's credits**. By default they **leave newcomers alone** — anyone who'd qualify for Core Space protection |
| **The Vey** | Courier, Hauler, Warship | Wandering alien traders. **35%** are hostile; the rest keep to business |

The Maw's home base holds a fighter reserve and a credit treasury that regenerate **20% per day** toward a cap. The reserve is a real defensive stack owned by Warlord Skarn, so **players can grind the Maw down** by repeatedly attacking the home sector — and it will rebuild if you stop.

Raider and Vey counts scale with galaxy size unless the admin pins them: roughly one Maw raider per 200 sectors (2–20) and one Vey ship per 150 sectors (3–25).

---

## See also

- [Game Mechanics](Game-Mechanics) — the combat and pricing formulas these stats feed into
- [Settings Reference](Settings-Reference) — what your admin may have changed
