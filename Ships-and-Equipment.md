# Ships and Equipment

Default stats and prices. Your server's admin can change every price and the starting hull; stat blocks are fixed in code. The in-game guide generates its tables from the same constants, so it's always current for your server — this page is the reference plus commentary.

## Ships

Sold at Keystone Station. Trading in credits you **50% of the old hull's price**.

| | Ship | Price | Turns/warp | Off. odds | Def. odds | Fighters | Shields | Holds | TransWarp |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| <img src="https://raw.githubusercontent.com/Sc00tz/sectortraders-epochii/main/apps/web/public/sprites/ship_scout_marauder.png" alt="Wasp" width="64"> | **Wasp** | 13,200 | **2** | **2.0** | **2.0** | 250 | 100 | 25 | — |
| <img src="https://raw.githubusercontent.com/Sc00tz/sectortraders-epochii/main/apps/web/public/sprites/ship_merchant_cruiser.png" alt="Tradewind" width="64"> | **Tradewind** | 26,300 | 3 | 1.0 | 1.0 | 2,500 | 400 | 75 | — |
| <img src="https://raw.githubusercontent.com/Sc00tz/sectortraders-epochii/main/apps/web/public/sprites/ship_tholian_sentinel.png" alt="Bastion" width="64"> | **Bastion** | 27,000 | 4 | 1.0 | **4.0** | 2,500 | 4,000 | 50 | — |
| <img src="https://raw.githubusercontent.com/Sc00tz/sectortraders-epochii/main/apps/web/public/sprites/ship_missile_frigate.png" alt="Lancer" width="64"> | **Lancer** | 28,800 | 3 | 1.3 | 1.3 | 5,000 | 400 | 60 | — |
| <img src="https://raw.githubusercontent.com/Sc00tz/sectortraders-epochii/main/apps/web/public/sprites/ship_havoc_gunstar.png" alt="Hellion" width="64"> | **Hellion** | 29,500 | 3 | 1.2 | 1.2 | 10,000 | 3,000 | 50 | **yes** |
| <img src="https://raw.githubusercontent.com/Sc00tz/sectortraders-epochii/main/apps/web/public/sprites/ship_tkhasi_orion.png" alt="Stiletto" width="64"> | **Stiletto** | 36,000 | 2 | 1.1 | 1.1 | 750 | 750 | 60 | — |
| <img src="https://raw.githubusercontent.com/Sc00tz/sectortraders-epochii/main/apps/web/public/sprites/ship_merchant_freighter.png" alt="Coaster" width="64"> | **Coaster** | 36,200 | **2** | 0.8 | 0.8 | 300 | 500 | 65 | — |
| <img src="https://raw.githubusercontent.com/Sc00tz/sectortraders-epochii/main/apps/web/public/sprites/ship_battleship.png" alt="Bulwark" width="64"> | **Bulwark** | 40,500 | 4 | 1.6 | 1.6 | 10,000 | 750 | 80 | — |
| <img src="https://raw.githubusercontent.com/Sc00tz/sectortraders-epochii/main/apps/web/public/sprites/ship_constellation.png" alt="Harrier" width="64"> | **Harrier** | 40,500 | 3 | 1.4 | 1.4 | 5,000 | 750 | 80 | — |
| <img src="https://raw.githubusercontent.com/Sc00tz/sectortraders-epochii/main/apps/web/public/sprites/ship_starmaster.png" alt="Meridian" width="64"> | **Meridian** | 48,000 | 3 | 1.4 | 1.4 | 5,000 | 2,000 | 73 | — |
| <img src="https://raw.githubusercontent.com/Sc00tz/sectortraders-epochii/main/apps/web/public/sprites/ship_taurean_mule.png" alt="Burro" width="64"> | **Burro** | 53,600 | 4 | 0.5 | 0.5 | 300 | 600 | 150 | — |
| <img src="https://raw.githubusercontent.com/Sc00tz/sectortraders-epochii/main/apps/web/public/sprites/ship_colonial_transport.png" alt="Homesteader" width="64"> | **Homesteader** | 54,400 | 6 | 0.6 | 0.6 | 200 | 500 | **250** | — |
| <img src="https://raw.githubusercontent.com/Sc00tz/sectortraders-epochii/main/apps/web/public/sprites/ship_cargotran.png" alt="Longhaul" width="64"> | **Longhaul** | 59,400 | 4 | 0.8 | 0.8 | 400 | 1,000 | 125 | — |
| <img src="https://raw.githubusercontent.com/Sc00tz/sectortraders-epochii/main/apps/web/public/sprites/ship_corporate_flagship.png" alt="Magnate" width="64"> | **Magnate** | 71,000 | 3 | 1.2 | 1.2 | 20,000 | 1,500 | 85 | **yes** |
| <img src="https://raw.githubusercontent.com/Sc00tz/sectortraders-epochii/main/apps/web/public/sprites/ship_imperial_starship.png" alt="Warden" width="64"> | **Warden** | 128,600 | 4 | 1.5 | 1.5 | **50,000** | 2,000 | 150 | **yes** |
| <img src="https://raw.githubusercontent.com/Sc00tz/sectortraders-epochii/main/apps/web/public/sprites/ship_interdictor_cruiser.png" alt="Gravewell" width="64"> | **Gravewell** | 150,000 | **15** | 1.2 | 1.2 | **100,000** | 4,000 | 40 | — |

**Magnate** requires corporation membership. **Warden** requires an Authority commission (500 alignment to request). Everything else is available to anyone with the credits.

<p align="center">
  <img src="https://raw.githubusercontent.com/Sc00tz/sectortraders-epochii/main/apps/web/public/guide/shipyard.png" alt="The shipyard at Keystone Station" width="380">
  <br><em>The shipyard at Keystone Station shows your trade-in and what each ship costs you.</em>
</p>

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

| | Item | Price | Notes |
| --- | --- | --- | --- |
| <img src="https://raw.githubusercontent.com/Sc00tz/sectortraders-epochii/main/apps/web/public/sprites/icon_fighters.png" alt="" width="30"> | Fighter | 150 | Up to your hull's maximum |
| <img src="https://raw.githubusercontent.com/Sc00tz/sectortraders-epochii/main/apps/web/public/sprites/icon_shields.png" alt="" width="30"> | Shield point | 100 | Each absorbs **2** attacking fighters |
| <img src="https://raw.githubusercontent.com/Sc00tz/sectortraders-epochii/main/apps/web/public/sprites/icon_holds.png" alt="" width="30"> | Cargo hold | **250 + 5 × holds owned** | Gets progressively more expensive |
| <img src="https://raw.githubusercontent.com/Sc00tz/sectortraders-epochii/main/apps/web/public/sprites/icon_armid.png" alt="" width="30"> | Burst mine | 100 | 50 carried, 99 per sector |
| <img src="https://raw.githubusercontent.com/Sc00tz/sectortraders-epochii/main/apps/web/public/sprites/icon_limpet.png" alt="" width="30"> | Limpet mine | 250 | 50 carried |
| <img src="https://raw.githubusercontent.com/Sc00tz/sectortraders-epochii/main/apps/web/public/sprites/icon_genesis.png" alt="" width="30"> | Genesis device | 25,000 | 5 carried |
| | Limpet removal | 5,000 | Keystone Station only |

<p align="center">
  <img src="https://raw.githubusercontent.com/Sc00tz/sectortraders-epochii/main/apps/web/public/guide/hardware.png" alt="Hardware" width="380">
  <br><em>Hardware. Holds get a little dearer with each one you own.</em>
</p>

Holds are priced incrementally, so the cost of your *next* hold depends on how many you already have:

```
cost of holds n+1 … n+q  =  Σ (250 + 5 × i)  for i = n … n+q−1
```

Going from 20 to 30 holds costs 3,725. Going from 100 to 110 costs 7,725. Expanding a Homesteader to its full 250 holds is a serious investment, and it's why buying a bigger hull is often cheaper than growing a small one.

**Shields are the best credit-for-survival buy in the game.** At 100 credits each and 2 fighters absorbed apiece, a shield point stops 300 credits of enemy fighters. Fighters cost 150 and stop roughly one enemy fighter at even odds.

---

## Equipment

Sold at **Keystone Station** only. Two kinds: **installed** (bought once, permanent) and **carried** (consumed, capped).

<p align="center">
  <img src="https://raw.githubusercontent.com/Sc00tz/sectortraders-epochii/main/apps/web/public/guide/ship.png" alt="The Ship tab" width="400">
  <br><em>The Ship tab: your hull, cargo, fighters and shields, rank, equipment and limpet tracking.</em>
</p>

### Installed

| | Item | Price | Does |
| --- | --- | --- | --- |
| <img src="https://raw.githubusercontent.com/Sc00tz/sectortraders-epochii/main/apps/web/public/sprites/icon_transwarp.png" alt="" width="30"> | **TransWarp drive** | 50,000 | Jump to any sector for 1 turn + 3 Fuel Ore per sector. Only on hulls built for it |
| <img src="https://raw.githubusercontent.com/Sc00tz/sectortraders-epochii/main/apps/web/public/sprites/icon_density.png" alt="" width="30"> | **Density scanner** | 2,500 | **Free** scan of what's massed in each neighbouring sector |
| <img src="https://raw.githubusercontent.com/Sc00tz/sectortraders-epochii/main/apps/web/public/sprites/icon_holo.png" alt="" width="30"> | **Holo scanner** | 12,000 | 1 turn to see ports, ships, planets and fighters next door |
| <img src="https://raw.githubusercontent.com/Sc00tz/sectortraders-epochii/main/apps/web/public/sprites/icon_planet_scanner.png" alt="" width="30"> | **Planet scanner** | 20,000 | See a planet's defences and stock before you land or attack |

The **density scanner at 2,500 credits costs no turns to use** and is the single best-value purchase in the game. Buy it first. It won't tell you *what's* next door, only how much mass is there — but that's enough to avoid walking into a fighter stack, and it's free forever.

### Carried

| | Item | Price | Max | Does |
| --- | --- | --- | --- | --- |
| <img src="https://raw.githubusercontent.com/Sc00tz/sectortraders-epochii/main/apps/web/public/sprites/icon_beacon.png" alt="" width="30"> | **Marker beacon** | 500 | 10 | Leaves a message in a sector for anyone arriving |
| <img src="https://raw.githubusercontent.com/Sc00tz/sectortraders-epochii/main/apps/web/public/sprites/icon_corbomite.png" alt="" width="30"> | **Corbomite** | 100/unit | 1,500 | **5 damage** to whoever destroys you, per unit |
| <img src="https://raw.githubusercontent.com/Sc00tz/sectortraders-epochii/main/apps/web/public/sprites/icon_probe.png" alt="" width="30"> | **Ether probe** | 3,000 | 25 | Flies a course, reports every sector, until fighters shoot it down |
| <img src="https://raw.githubusercontent.com/Sc00tz/sectortraders-epochii/main/apps/web/public/sprites/icon_disruptor.png" alt="" width="30"> | **Mine disruptor** | 6,000 | 10 | Clears up to **12** mines here or next door |
| <img src="https://raw.githubusercontent.com/Sc00tz/sectortraders-epochii/main/apps/web/public/sprites/icon_cloak.png" alt="" width="30"> | **Cloaking device** | 25,000 | 5 | Hides your parked ship until you next act. **3% chance to fail** each daily reset |
| <img src="https://raw.githubusercontent.com/Sc00tz/sectortraders-epochii/main/apps/web/public/sprites/icon_photon.png" alt="" width="30"> | **Photon missile** | 160,000 | 3 | Disables fighters and weak planet defences next door for **5 minutes** |
| <img src="https://raw.githubusercontent.com/Sc00tz/sectortraders-epochii/main/apps/web/public/sprites/icon_detonator.png" alt="" width="30"> | **Atomic detonator** | 150,000 | 5 | Destroys a planet you've landed on. **−50 alignment** |

**Corbomite** at full load is 1,500 units for 150,000 credits and 7,500 damage to your killer — enough to strip a substantial hull. It's a deterrent, not a weapon; it only fires when you die.

**Photon missiles** are a 5-minute window, not a kill. Planets with **200 or more shields shrug them off entirely**, so they're for clearing sector fighters and softening weak planets, not for cracking a real citadel.

**Cloaks fail 3% of the time at each reset.** Over a month of parking cloaked that's better than even odds of being exposed at least once. Don't treat a cloak as permanent cover.

> Equipment is stored on your ship and **lost with the hull**. Everything in this section is gone if you're destroyed — including an unused 150,000-credit detonator.

---

## Who else is out there

Three NPC factions. NPCs move and act on a one-minute tick, and **only attack when the arithmetic says they'd win** — they run the real combat resolver before committing.

| | Faction | Hulls | Behaviour |
| --- | --- | --- | --- |
| <img src="https://raw.githubusercontent.com/Sc00tz/sectortraders-epochii/main/apps/web/public/sprites/emblem_federation.png" alt="Authority emblem" width="54"> | **The Sector Authority** | Authority Patrol Cruiser (50,000 fighters, 5,000 shields) | Police the protected core. **Captains cannot be destroyed** and re-arm every tick. They hunt pilots at −100 alignment or below inside Core Space |
| <img src="https://raw.githubusercontent.com/Sc00tz/sectortraders-epochii/main/apps/web/public/sprites/emblem_pirates.png" alt="Maw emblem" width="54"> | **The Maw** | Raider, Battle Cruiser, Dreadnought | Raiders from a hidden home base. Attack anyone they think they can beat and take **25% of the victim's credits**. By default they **leave newcomers alone** — anyone who'd qualify for Core Space protection |
| <img src="https://raw.githubusercontent.com/Sc00tz/sectortraders-epochii/main/apps/web/public/sprites/emblem_aliens.png" alt="Vey emblem" width="54"> | **The Vey** | Courier, Hauler, Warship | Wandering alien traders. **35%** are hostile; the rest keep to business |

### NPC hulls

None of these are buyable. Stats for reference, since you'll be doing arithmetic against them:

| | Hull | Turns/warp | Off. | Def. | Fighters | Shields |
| --- | --- | --- | --- | --- | --- | --- |
| <img src="https://raw.githubusercontent.com/Sc00tz/sectortraders-epochii/main/apps/web/public/sprites/npc_authority_cruiser.png" alt="Authority Patrol Cruiser" width="64"> | Authority Patrol Cruiser | 2 | 1.5 | 1.5 | 50,000 | 5,000 |
| <img src="https://raw.githubusercontent.com/Sc00tz/sectortraders-epochii/main/apps/web/public/sprites/npc_pirate_raider.png" alt="Maw Raider" width="64"> | Maw Raider | 2 | 1.0 | 1.0 | 3,000 | 200 |
| <img src="https://raw.githubusercontent.com/Sc00tz/sectortraders-epochii/main/apps/web/public/sprites/npc_pirate_cruiser.png" alt="Maw Battle Cruiser" width="64"> | Maw Battle Cruiser | 3 | 1.2 | 1.2 | 8,000 | 800 |
| <img src="https://raw.githubusercontent.com/Sc00tz/sectortraders-epochii/main/apps/web/public/sprites/npc_pirate_dreadnought.png" alt="Maw Dreadnought" width="64"> | Maw Dreadnought | 4 | 1.4 | 1.4 | 15,000 | 1,000 |
| <img src="https://raw.githubusercontent.com/Sc00tz/sectortraders-epochii/main/apps/web/public/sprites/npc_vey_courier.png" alt="Vey Courier" width="64"> | Vey Courier | 2 | 0.8 | 1.0 | 800 | 600 |
| <img src="https://raw.githubusercontent.com/Sc00tz/sectortraders-epochii/main/apps/web/public/sprites/npc_vey_hauler.png" alt="Vey Hauler" width="64"> | Vey Hauler | 3 | 0.8 | 1.0 | 1,500 | 1,000 |
| <img src="https://raw.githubusercontent.com/Sc00tz/sectortraders-epochii/main/apps/web/public/sprites/npc_vey_warship.png" alt="Vey Warship" width="64"> | Vey Warship | 2 | 1.3 | 1.3 | 4,000 | 1,200 |

A **Maw Raider** at 3,000 fighters, 1.0 odds and only 200 shields is killable early — you need to beat 3,000, then 400 more for the shields, then one. A **Dreadnought** at 15,000 is a different proposition. Peaceful Vey fly Couriers and Haulers; the ones that turned raider fly Warships, so the hull tells you which you're looking at.

### Faces

| | Who |
| --- | --- |
| <img src="https://raw.githubusercontent.com/Sc00tz/sectortraders-epochii/main/apps/web/public/sprites/portrait_fed_captain_1.png" alt="Captain Ilse Marrow" width="72"> <img src="https://raw.githubusercontent.com/Sc00tz/sectortraders-epochii/main/apps/web/public/sprites/portrait_fed_captain_2.png" alt="Admiral Josiah Kade" width="72"> <img src="https://raw.githubusercontent.com/Sc00tz/sectortraders-epochii/main/apps/web/public/sprites/portrait_fed_captain_3.png" alt="Commander Dante Solari" width="72"> <img src="https://raw.githubusercontent.com/Sc00tz/sectortraders-epochii/main/apps/web/public/sprites/portrait_authority_captain_4.png" alt="Fleet Admiral Scooter" width="72"> | The four Authority captains: **Ilse Marrow**, **Josiah Kade**, **Dante Solari**, **Fleet Admiral Scooter** |
| <img src="https://raw.githubusercontent.com/Sc00tz/sectortraders-epochii/main/apps/web/public/sprites/portrait_pirate_leader.png" alt="Warlord Skarn" width="72"> <img src="https://raw.githubusercontent.com/Sc00tz/sectortraders-epochii/main/apps/web/public/sprites/portrait_maw_raider.png" alt="A Maw raider" width="72"> | **Warlord Skarn**, who holds the Maw's fighter reserve, and a rank-and-file raider |
| <img src="https://raw.githubusercontent.com/Sc00tz/sectortraders-epochii/main/apps/web/public/sprites/portrait_vey_envoy.png" alt="A Vey envoy" width="72"> <img src="https://raw.githubusercontent.com/Sc00tz/sectortraders-epochii/main/apps/web/public/sprites/portrait_tavern_keeper.png" alt="The tavern keeper" width="72"> | A **Vey envoy**, and the **tavern keeper** at Keystone Station who sells rumours and traces |

The Maw's home base holds a fighter reserve and a credit treasury that regenerate **20% per day** toward a cap. The reserve is a real defensive stack owned by Warlord Skarn, so **players can grind the Maw down** by repeatedly attacking the home sector — and it will rebuild if you stop.

Raider and Vey counts scale with galaxy size unless the admin pins them: roughly one Maw raider per 200 sectors (2–20) and one Vey ship per 150 sectors (3–25).

---

## See also

- [Game Mechanics](Game-Mechanics) — the combat and pricing formulas these stats feed into
- [Settings Reference](Settings-Reference) — what your admin may have changed
