# Scrapline Command: Game Design Reference

A complete description of the game as it exists today: how it plays, every
rule, every number, how the computer opponent thinks, what has been tested,
and what is known to be wrong. It is written so that someone (or an AI
assistant) who has never seen the code can reason about the game and plan
improvements.

**Last updated:** 11 October 2026. It covers everything up to and including
the tech tree (upgrades, research, Radar, Repair Pad), the sprite art, the
1.9× bigger map, recycling at the Repair Pad, the October economy retune,
and the October gameplay round: no Transports or Extractor Silos (Extractors
pay straight into storage), Repair Pad waypoint, Guard, unit groups, an
unlimited production queue, Gun Tower upgrades, less traffic jamming, and a
new tactical opponent on Normal and Hard.

All values below are copied from the code. The balance numbers live in
`js/config.js`; a few rules are fixed inside the other files and are named
with their file so they can be found.

---

## Contents

1. [The game in one page](#1-the-game-in-one-page)
2. [Win and loss](#2-win-and-loss)
3. [The battlefield](#3-the-battlefield)
4. [Starting position](#4-starting-position)
5. [Economy: scrap, storage and income](#5-economy-scrap-storage-and-income)
6. [Units](#6-units)
7. [Buildings](#7-buildings)
8. [Tech tree: upgrades and research](#8-tech-tree-upgrades-and-research)
9. [Combat rules](#9-combat-rules)
10. [Unit orders and behaviour](#10-unit-orders-and-behaviour)
11. [Building rules: territory and placement](#11-building-rules-territory-and-placement)
12. [Vision, fog of war and radar](#12-vision-fog-of-war-and-radar)
13. [The computer opponent](#13-the-computer-opponent)
14. [Difficulty levels](#14-difficulty-levels)
15. [Controls](#15-controls)
16. [Screen layout](#16-screen-layout)
17. [Art: how things are drawn, and sprite sizes](#17-art-how-things-are-drawn-and-sprite-sizes)
18. [Derived numbers (for balancing)](#18-derived-numbers-for-balancing)
19. [How the code is organised](#19-how-the-code-is-organised)
20. [What has been tested, and how](#20-what-has-been-tested-and-how)
21. [Known problems and open questions](#21-known-problems-and-open-questions)
22. [Design decisions already made](#22-design-decisions-already-made)
23. [A framework for systematic improvement](#23-a-framework-for-systematic-improvement)
24. [Change log](#24-change-log)

---

## 1. The game in one page

**Genre:** real-time strategy, viewed from directly above, in a web browser.
Plays on desktop (mouse and keyboard) and on phones and tablets (touch).

**Inspirations:** Battlezone 2 (scrap economy, Recycler, Scavengers deploying
onto geysers, Constructors), Battlefield 2 (a battlefield of vehicles with
distinct roles), and 4X / RTS games (gather, build, expand, research, conquer).

**Factions:** four, chosen on the start screen. **Scrapline** (tracked steel
war machines) and the **Kethra Concord** (hovering alien constructs) fight
by exactly the same rules and numbers; only the art and the names differ.
The **Iron Dominion** (slow, tough, long-reaching siege engines) and the
**Vex Swarm** (cheap, fast, frail living beasts that heal and hunt in packs)
play differently, with their own numbers and rules (section 6, "Factions").
Each computer opponent's faction is picked on the start screen, or at random.

**The loop:**

1. Drive your mobile Recycler onto a scrap geyser and deploy it. It becomes
   your headquarters.
2. Scavengers collect loose scrap from the ground and bring it home.
3. Build a Factory, then combat vehicles and Gun Towers.
4. Upgrade the Recycler to **Recycler II**. Only then can you build
   Scavenger IIs, which can claim scrap geysers as Extractors, and
   Repair Drones, which fly to anything of yours that needs fixing.
5. Expand onto geysers for steady income. Build silos to store more scrap.
6. Research Mk II vehicles at a Research Lab and upgrade a Factory to
   **Factory II** to build them. Add a Radar and a Repair Pad.
7. Defend against the enemy's attack waves.
8. Destroy the enemy Recycler.

**Players:** one human (Blue Command) against one, two or three computer
opponents (Red Legion, Amber Host, Violet Order), picked on the start screen
(**Sides**: 2, 3 or 4). With three or four sides it is a free-for-all: every
side against every other, last side standing. A spectator mode lets the
computer players fight it out.

**Match length:** roughly 8 to 50+ minutes, depending on difficulty and play; the bigger map made games longer (see Known problems).

---

## 2. Win and loss

- **You win** when the enemy has no Recycler, whether deployed or still a
  vehicle.
- **You lose** when you have no Recycler.
- **Three or four sides:** a side that loses its Recycler is **out**: what it
  has left falls apart (leaving its wrecks as salvage), every side is told,
  and the last side standing wins. Knocked out yourself, you get a
  **Knocked out** screen and can **Watch the rest** (the whole map revealed)
  or leave.
- Nothing else ends the game: there are no tickets, flags, timers or score
  limits.
- The end screen shows, for every side: vehicles built, enemies destroyed,
  vehicles lost, scrap gathered, when it was knocked out (three or four
  sides), and battle length. A kill counts for whoever fired the last shot.

The Recycler cannot be demolished by its owner.

### Survival (8 December 2026)

Battle → **Survival: endless waves**. You (side 1) against raiders (side 2,
the Raiders faction picked on the start screen, or random). The raiders have
no base, no workers and no computer commander; always two sides.

- **Waves:** the first lands after 3 minutes (a warning 15 s before). Then
  one every 150 s, 3 s sooner each wave, down to 90 s (100 s, 2 s and 60 s
  before 10 December: 50% more time between waves now); waves keep coming
  whether or not you have beaten the last one.
- **Home pocket** (9 December 2026): your corner gets 4 extra geysers 12–24
  squares from your start (toward the middle of the map, with roads cut to
  each) and 3 extra scrap fields close by, so you can build an economy inside
  your defences instead of out where the raiders land.
- **Size:** each wave is worth 280 scrap × 1.11 per wave (1.13 before 9 December) (× 0.65 Easy, × 1.35
  Hard), spent on raiders in a mix (weights: Tank 5, Scout 3, Hornet 3,
  Artillery 1.5, Juggernaut 1). Hornets join from wave 3, Artillery from 4,
  Juggernauts from 6; from wave 10 they are Mk II. At most 150 raiders alive;
  any worth left over makes the wave's raiders tougher (more health).
- **Where:** each landing group comes down 45–70 squares from your Recycler,
  at least 22 squares from any of your buildings and 30 from the other
  groups; one group at first, two from wave 5, three from wave 10. The
  message says which way ("landing to the south and west") and the minimap
  marks the spots.
- **Hunting:** raiders always know where your buildings are and hunt them as
  a pack; any that go idle are sent hunting again.
- **Beating a wave** (every raider of it destroyed): 150 + 40 × wave scrap,
  and a call-in for every 4 waves beaten.
- **The end:** when your Recycler falls. The score is the waves you beat; the
  end screen shows it, how long you held out, and your best at that
  difficulty (kept in the browser).
- **Top bar:** in place of the enemy base, the wave, how many beaten, the
  countdown to the next and how many raiders are alive.
- **Testing:** a player who builds nothing is overrun on wave 5 (about 10
  minutes). The computer playing your side on Normal reached wave 10 (17
  minutes) before the home pocket, gentler growth and bigger rewards; after
  them, wave 28 (37 minutes).
- Numbers: `SURVIVAL` in `config.js`; rules: `updateSurvival` in `sim.js`.

---

## 3. The battlefield

### Three maps

The start screen's **Map** drop-down picks the battlefield for a single
battle (the campaign still uses the wasteland):

- **Wasteland** (`generateMap`): open ground with rock ridges and lakes, as
  described below.
- **Tidal Flats** (`generateTidalMap`, added 14 November 2026): an
  archipelago where the sea comes and goes.
  - Each base sits on a big **home island**; smaller islands carry the other
    geysers, and the scrap lies on little islets.
  - Between them are **sand flats** (`map.tidal`): dry and drivable at low
    tide, under shallow water at high tide. A few narrow **stone causeways**
    stay above water at every tide (from each base through the middle
    islands to a central island, plus flank routes), so the sides are never
    cut off, but at high tide every route runs along them.
  - **The tide** (`updateTide` in `sim.js`, numbers in `CONFIG.TIDE`): 160 s
    of low tide, then 80 s of high tide, over and over; the battle starts at
    low tide. A warning comes 25 s before each turn. Anything still on the
    sand when it floods loses **30% of its health** and is washed up on the
    nearest dry ground. Scrap on the sand can't be gathered while it's under
    water. Each low tide **washes up fresh scrap** on the sand: five mirrored
    pairs of 120-scrap piles.
  - **Nothing can be built** on the sand or the causeways.
  - Drawn with wet sand and shells at low tide, shallow water with foam over
    the sand at high tide (the ground and minimap repaint when it turns),
    and edged stone causeways.
  - In computer-against-computer tests (with the Armory) wins split evenly
    (3–3) and battles last 15–55 minutes: some end quickly when low tide
    opens a short route over the sand, others grind on along the causeways.
- **Ruined city** (`generateUrbanMap`, added 13 November 2026): the same
  size, starting corners, geysers and scrap fields, inside a city.
  - **Streets** run in a grid every 18 squares (5 wide north–south, 4 wide
    east–west). Vehicles drive on them, but **nothing can be built on a
    street** ("Can't build on the streets: use open lots, plazas and
    courtyards"; `map.noBuild`).
  - **City blocks** (13 × 14 squares) are towers (solid), blocks split by a
    2-square alley, walled courtyards with one gateway (open ground inside),
    cleared lots edged with rubble, or parks with trees (trees block
    vehicles).
  - **Barricades:** some stretches of street are choked with rubble, making
    dead ends.
  - **A canal** crosses the city from the top-left to the bottom-right,
    between the bases, with only **five bridges** (on three north–south
    streets and two east–west ones): natural chokepoints.
  - Each base sits in a **plaza** (radius 14), each geyser in a cleared lot
    (radius 5); scrap fields lie in rubble-strewn squares of street; a plaza
    fills the centre of the city.
  - About a fifth of the city can be built on, against most of the
    wasteland. Mirrored through the centre like the wasteland.
  - Drawn as a city: asphalt with kerbs and faded centre lines, rooftops in
    four tints with parapets, vents and tall shadows, broken concrete for
    rubble, tree canopies, stone canal banks and bridge railings.
  - In computer-against-computer tests both sides build full bases (11–18
    buildings, six Extractors) and battles end in 16–46 minutes.

### Size and grid

| Setting | Value |
| --- | --- |
| Map size | 257 × 194 squares ("tiles"): 15% bigger on each side than the 223 × 168 map (November 2026), with the same geysers and scrap fields spread out to match; 2.7× the original 96 × 72 on each side |
| Tile size | 32 pixels |
| Map size in pixels | 8,224 × 6,208 |
| Game updates ("ticks") per second | 30 |

### Terrain

Each tile is one of four types. Rock and water block all vehicles.

| Terrain | Passable | How it is generated |
| --- | --- | --- |
| Grass | Yes | Default |
| Dirt | Yes | Patches from a second noise layer (cosmetic only) |
| Rock | No | Where the height noise is above 0.74 |
| Water | No | Where the height noise is below 0.24 |

Terrain has no effect on speed, sight or combat. It only blocks movement.
The map edge is always rock.

The noise "grain" (how big a hill or lake is) grows with the map: noise
cell sizes 21, 10 and 13 tiles (17, 8 and 11 on the 182 × 137 map; 9, 4 and 6
originally). So rock ridges
and lakes are bigger features rather than many more small ones. On average
about 10% of the map is rock and 5% water (the old map: 11% and 4%).

### Symmetry

Every two-sided map is **point-symmetric**: rotating it half a turn about its
centre gives the same map. Whatever is near one base is also near the other.

### Four-cornered maps (27 November 2026)

With three or four sides, every map (Wasteland, Ruined city and Tidal Flats)
is generated **four-cornered**: mirrored left-right *and* top-bottom, so all
four corners are alike. Bases sit in the four corners, 10 tiles from the
edges. Each side's quarter has (positions in layout tiles, bottom-left side):

| Feature | Positions | Notes |
| --- | --- | --- |
| Geysers | under the start; (33, 146), (60, 143) home; (51, 113), (12, 108) middle distance; (100, 152) toward the neighbour across; (30, 96) toward the neighbour up the map; (90, 101) toward the centre | 8 a side, 32 in all, at least 20 tiles apart (25 in practice). |
| Scrap fields | home (21, 156), (8, 144), (40, 158); near (59, 132), (32, 113), (88, 157), (12, 125); middle (70, 105), (46, 96), (95, 128); contested (60, 87) shared with the side up the map, (108, 141) with the side across, (109, 86) the rich field in the very middle (all four sides' copies land on it) | 13 a side. |
| Clearings | (51, 121), (82, 100), and the centre | |

- **Ruined city:** instead of the canal between two bases, a **ring canal**
  circles the city centre, crossed by eight bridges (two at the top, two at
  the bottom, two each side); rubble barricades are half as common, since
  four-way mirroring doubles them.
- **Tidal Flats:** one island per geyser; causeways run from home to the
  middle island, on to the island toward the centre and the centre itself,
  and from home's flank islands across to each neighbour.
- With **three sides**, one corner (chosen at random) stays empty.
- **Uplinks:** five (the centre, and one between each pair of neighbouring
  corners); hold three to win.
- **Fairness:** routes, where vehicles roll out of buildings, how a
  Recycler sits on its geyser, how groups spread out and where the
  computer places buildings are all worked out as if from the bottom-left
  corner and mirrored, so every corner plays the same (a test checks a
  route to the middle is the same length from all four). Maps
come from a number called the **seed**. The same seed always gives the same
map, and adding `?seed=42` to the address picks one.

After generation the map is checked and repaired: roads are dug so both
bases, every geyser, every scrap field and every clearing can be reached (up
to 80 repair passes, each mirrored).

### Fixed features

Positions are in tiles, given for the bottom-left half. The top-right half
mirrors them (a tile (x, y) becomes (222 − x, 167 − y); a geyser corner
(x, y) becomes (223 − x, 168 − y)).

| Feature | Positions (bottom-left half) | Notes |
| --- | --- | --- |
| Starting position | (10, 157) | Mirrored: (212, 10). Still 10 tiles from the corner edges. A 10-tile radius is cleared. |
| Scrap geysers | (10, 158) under the start; (33, 146), (60, 143) home (the first about 25 tiles out, as on the old map); (51, 113), (14, 90) middle distance; (103, 142), (116, 158), (29, 56) forward on the flanks; (96, 91), (66, 40) contested, toward the centre | 10 per half. |
| Scrap fields | Home (21, 156), (8, 144), (40, 158) (two within about 13 tiles, as on the old map); near (59, 132), (32, 105), (91, 157), (76, 158), (12, 120); middle (10, 69), (64, 93), (47, 73), (30, 70), (80, 90); contested (118, 127), (124, 140), (69, 39), (86, 69), (100, 60) | 36 fields in total, 18 per half. Each has 5 to 7 piles of 400 scrap within about 3 tiles. |
| Open clearings | (51, 47), (80, 116), plus the map centre | Terrain cleared to a 4-tile radius. |

**Geysers:** 20 in total, 10 per half (12 on the 182 × 137 map; the map grew
50% in area and resources grew more, 67%, so scrap is less tight),
positions are tile corners. No two geysers (on either side) are closer than
20 tiles. The two map corners away from the bases have scrap fields but no
geysers.

**Total loose scrap on a fresh map:** about 36 fields × 6 piles × 400 ≈
86,000, so roughly 43,000 per side (26,000 on the 182 × 137 map).

### Starting corner

Which side starts in which corner is **chosen at random every game** (seeded,
so replays match). This is a workaround for a corner advantage; see
[Known problems](#21-known-problems-and-open-questions).

---

## 4. Starting position

Each side begins with:

| Asset | Amount |
| --- | --- |
| Scrap | 300 (storage is full) |
| Storage capacity | 300 (held by the mobile Recycler) |
| Recycler (mobile) | 1, not deployed. Starts selected, with a **Deploy base** button. |
| Scavengers | 2, basic (start collecting loose scrap automatically; cannot deploy on geysers) |
| Constructor | 1, basic (can build; cannot repair) |
| Scouts | 2 |
| Tank | 1 |
| Buildings | None |
| Research | None |

A geyser sits about 66 pixels from the starting Recycler. The next is about
25 tiles (800 pixels) away; it needs a Scavenger II.

---

## 5. Economy: scrap, storage and income

Scrap is the only resource. It pays for every unit, building, upgrade and
research.

### Storage (the cap)

You can only hold as much scrap as your storage allows. Income that would go
over the cap is not lost; it waits:

- Scavengers wait at the base with their load, retrying once a second.
- Extractors hold up to 120 each, then stop pumping; it flows in as soon as
  there is room.
- The Recycler's own trickle is simply not added.

| Source of storage | Adds |
| --- | --- |
| Recycler (mobile, deploying, deployed, or upgraded) | 300 |
| Base Silo | 300 |

If a silo is destroyed and storage drops below what you hold, the excess is
lost. The top bar shows `held / capacity` and turns yellow when full. A
"storage full" warning appears at most every 20 seconds.

### Ways to earn scrap

| Source | Rate | Delivered how | Runs out? |
| --- | --- | --- | --- |
| Scavenger (either tier) collecting loose scrap | Gathers 4 per second, carries 25 per trip. Real income depends on distance: roughly 40 to 70 a minute per Scavenger near home. | Drives it to the Recycler, a Base Silo or an Extractor Silo | Yes. Each pile holds 400, and fields empty over time. |
| Extractor on a geyser (needs a **Scavenger II** to create) | 0.749 per second (44.9 a minute; 7% more since 12 November) | Straight into storage. When storage is full, up to 120 waits in the Extractor until there is room. | No |
| Deployed Recycler | 0.035 per second (2.1 a minute), a twentieth of an Extractor | Straight into storage | No |
| Salvage from destroyed vehicles | 30% of the vehicle's cost, left as a pile on the ground | Collected by Scavengers | Yes |
| Demolishing your own building | 50% of its cost, left as piles of at most 40 on the ground | Collected by Scavengers | Yes |
| Cancelling the vehicle being built | 100% of its cost, straight to storage (if there is room). Vehicles still waiting in the queue haven't been paid for. | Immediate | n/a |

The computer opponent's income is multiplied by its difficulty's
`incomeMult` (see [Difficulty levels](#14-difficulty-levels)). The human
player always has ×1.

### Spending

Buildings, upgrades and research are paid for in full when started. **Vehicles
are paid for when their turn comes** in a building's queue: you can queue as
many as you like (up to 99 per building); if there isn't enough scrap when a
vehicle's turn comes, the queue waits (its button says "Needs scrap"). Each
vehicle button shows the number queued (×N), a fill for the build progress of
the one being made, and a red − that removes one; there is no separate queue
line. Removing a
waiting vehicle refunds nothing (it wasn't paid for); cancelling the one
being built refunds it. Buildings can be demolished (see section 7).

### The flow in words

```
loose scrap ──Scavenger──▶ Recycler / Base Silo ──▶ STORAGE
geyser ──Extractor (from a Scavenger II)──▶ STORAGE (when full, up to 120 waits in the Extractor)
Recycler's own geyser ──(2.1/min)──▶ STORAGE
```

---

## 6. Units

### Full stats

Speed is in pixels per second (a tile is 32 pixels). Sight and range are in
pixels. "Radius" is the unit's collision size. "Tier" shows what is needed
to build it.

| Unit | Role | Cost | Build time | HP | Speed | Sight | Radius | Built at | Needs |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Recycler (mobile) | Headquarters | — | — | 2,500 | 30 | 300 | 22 | Starts on map | — |
| Scavenger | Harvester | 60 | 6 s | 180 | 43 | 200 | 13 | Recycler | — |
| Scavenger II | Harvester | 80 | 7 s | 180 | 43 | 200 | 13 | Recycler II | Recycler upgrade |
| Constructor | Builder | 80 | 8 s | 160 | 43 | 220 | 13 | Recycler | — |
| Repair Drone | Repairer | 90 | 8 s | 150 | 68 | 240 | 10 | Recycler II | Recycler upgrade |
| Scout | Combat | 50 | 5 s | 140 | 98 | 330 | 11 | Factory | — |
| Tank | Combat | 100 | 9 s | 400 | 40 | 260 | 15 | Factory | — |
| Juggernaut (heavy, two turrets) | Combat | 200 | 14 s | 715 | 32 | 270 | 18 | Factory | — |
| Artillery | Combat | 140 | 12 s | 200 | 32 | 220 | 15 | Factory | — |
| Hornet (light rocket tank) | Combat | 75 | 7 s | 250 | 68 | 280 | 13 | Factory | — |
| Sentry (defensive turret) | Combat | 90 | 8 s | 320 | 36 | 260 | 12 | Factory | — |
| Scout Mk II | Combat | 70 | 7 s | 210 | 120 | 420 | 11 | Factory II | Advanced Scouts |
| Tank Mk II | Combat | 145 | 12 s | 620 | 46 | 260 | 15 | Factory II | Advanced Tanks |
| Artillery Mk II | Combat | 200 | 16 s | 300 | 36 | 220 | 15 | Factory II | Advanced Artillery |
| Hornet Mk II | Combat | 110 | 9 s | 380 | 80 | 280 | 13 | Factory II | Advanced Hornets |
| Sentry Mk II | Combat | 130 | 11 s | 500 | 40 | 280 | 12 | Factory II | Advanced Sentries |
| Juggernaut Mk II | Combat | 290 | 18 s | 1,073 | 36 | 270 | 18 | Factory II | Advanced Juggernauts |

**Speeds:** Scavengers and Constructors 43, Tank 40, Sentry 36, Artillery 32
(kept the slowest), Hornet 68, Scout 98. (Transports, removed in October, were 39.)

**The Hornet** fills the gap between Scout and Tank on cost, armour and
speed. Its value per scrap (strength = health ÷ 100 × damage per second, per
100 scrap) is 96, between the Scout's 64 and the Tank's 113: the Tank stays
the most cost-effective brawler, the Hornet trades a little of that for
speed (fast enough to join raids).

**Mk II rule of thumb:** about +50% health, +40% damage and some speed for
about +45% cost, so each Mk II is worth roughly 40–50% more per scrap than its
basic version (Tank 113 → 171, Hornet 96 → 138, Scout 64 → 94, Sentry 124 →
192), plus one **signature edge**: Scout Mk II sees much further (420),
Hornet Mk II fires a third rocket, Tank Mk II (220) and a dug-in Sentry Mk II
(250) outrange a basic Tank, Artillery Mk II reaches 500 with a 70 px blast.
A Mk II counts as the same kind of vehicle as its basic version for
orders and the Army menu.

### Weapons

| Unit | Range | Min range | Damage per shot | Seconds between shots | Projectile | Splash | vs buildings |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Scout | 170 | — | 8 | 0.35 | Bullet (900 px/s, homing) | — | ×0.5 |
| Scout Mk II | 170 | — | 11 | 0.35 | Bullet | — | ×0.5 |
| Tank | 200 | — | 34 | 1.2 | Shell (620 px/s, homing) | — | ×1.0 |
| Juggernaut cannon | 200 | — | 34 | 1.2 | Shell | — | ×1.0 |
| Juggernaut minigun | 220 | — | 7 | 0.2 | Bullet | — | ×0.6 |
| Juggernaut Mk II twin cannon | 220 | — | 48 | 1.2 | Shell | — | ×1.0 |
| Juggernaut Mk II twin minigun | 240 | — | 10 | 0.2 | Bullet | — | ×0.6 |
| Tank Mk II | 220 | — | 48 | 1.2 | Shell | — | ×1.0 |
| Artillery | 440 | 110 | 60 | 3.85 | Arcing shell (260 px/s, aimed at a spot) | 55 px radius | ×1.6 |
| Artillery Mk II | 500 | 110 | 80 | 3.85 | Arcing shell | 70 px radius | ×1.6 |
| Hornet | 220 | — | 26 | 0.9 | Rocket (520 px/s, homing) | — | ×1.2 |
| Hornet Mk II | 240 | — | 36 | 0.9 | Rocket | — | ×1.2 |
| Sentry (dug in only) | 220 | — | 7 | 0.2 | Bullet | — | ×0.6 |
| Sentry Mk II (dug in only) | 250 | — | 10 | 0.2 | Bullet | — | ×0.6 |
| Recycler (deployed) | 210 | — | 24 | 0.8 | Bullet | — | ×1.0 |
| Gun Tower | 250 | — | 22 | 0.9 | Shell | — | ×1.0 |

Scavengers, Constructors, Repair Drones and the mobile Recycler are unarmed.
Artillery vehicles reload in 3.85 s (10% slower than before, 12 November);
Artillery Towers are unchanged.

**The Juggernaut** (Kethra: Colossus) is the heavy vehicle: more health than
a Tank (715 against 400), slower (32, Artillery speed, against the Tank's 40),
and twice the price (200). It has **two turrets that aim on their own**: a Tank's
cannon on the front turret and a Sentry's minigun on the back one, far enough
apart that they never overlap. The cannon takes the main target; the minigun picks a **different** enemy in its
range when there is one, so it fires at two at once. Its **Mk II** (Advanced
Juggernauts, 225 scrap at a Research Lab; built at a Factory II for 290) puts
twin barrels on both turrets, a double cannon and a double minigun, for the
usual Mk II +40% damage and +50% armour, and a little more speed (36).

### Special abilities

| Unit | Ability |
| --- | --- |
| Recycler (mobile) | **Deploy base:** drives onto a free geyser and becomes the Recycler building (10 s to set up). Holds 300 storage while mobile. |
| Scavenger | Collects loose scrap automatically. Carries 25. **Cannot** deploy on geysers. |
| Scavenger II | As Scavenger, plus **Deploy on geyser:** becomes an Extractor (8 s to set up). |
| Constructor | Builds buildings and finishes construction sites. **Cannot** repair a finished building (that's the Repair Drone's job). |
| Repair Drone (Kethra: Mender) | Fast (as fast as a Hornet) and unarmed. **Repairs** your buildings and vehicles at 30 HP a second from up to 55 px away. Starts on **Auto repair**: it goes wherever something of yours needs fixing, vehicles before buildings and the most damaged first, rechecking about once a second and switching if something much more urgent comes up; with nothing to fix it waits by the Recycler. Tap or right-click a damaged building or vehicle to send it there; once that's fixed it goes back to Auto repair. **Follow:** press it, then pick one of your vehicles: the drones keep close behind it wherever it goes and repair it whenever it is hurt; if it is destroyed they go back to Auto repair. |
| Scout (and Mk II) | **Scout** (alone) or **Scout as pack** / **Scout solo** (groups). |
| Tank (and Mk II) | **Patrol:** loops around all your buildings. |
| Sentry (and Mk II) | **Purely defensive.** **Deploy** digs it in where it stands: it lowers four legs (0.6 s) and then fires five rounds a second at anything its side can see in range. Dug in, it never moves, never chases and isn't pushed aside, and an attack order on something out of range is ignored. **Pack up**, or any move, patrol, scout or repair order, folds the legs (0.6 s) so it can drive. Packed up it **cannot fire** at all. It can't take Guard posts. |
| Any armed vehicle | **Guard:** then pick one of your buildings or vehicles. Guarding a building: take a post beside it and fire at anything in range; **the moment the building is hit**, go after the attacker (anywhere within 650 px of the building), then return to the post (Artillery stays at its post). Guarding a vehicle: keep a spot beside it, follow it, fight anything in range, go after whoever attacks it (never more than 320 px away), stand down if it is destroyed. |
| Any damaged vehicle | **Go repair:** drives to the nearest Repair Pad (the button appears once you have one). |
| Any vehicle parked on your Repair Pad (not the Recycler) | **Recycle:** takes it apart for half its cost. Needs a second press, **Confirm recycle**. |

### Factions

Each side plays one faction: yours is chosen on the start screen, and so is
each computer opponent's (or **Random**, a faction no other side has while
there are enough to go round). The game stores a `faction` on each side and
on everything it owns, draws it with that faction's designs
(`js/sprites.js` for Scrapline, `js/sprites_kethra.js` for the Kethra
Concord, `js/sprites_factions.js` for the Iron Dominion and the Vex Swarm)
and shows its names in that faction's words, in buttons, the selection panel
and messages (`FACTIONS` in `js/config.js`; "a" and "an" are put right).

**Scrapline and the Kethra Concord** have exactly the same numbers.

**Iron Dominion** (27 November 2026): slow, tough siege engines.

| Trait | Effect |
| --- | --- |
| Fighting vehicles | health ×1.35, speed ×0.85, cost ×1.2, build time ×1.15, weapon range ×1.1 |
| Workers, Recycler, Repair Drones | health ×1.35 only (so the economy runs at the standard pace) |
| Buildings | health ×1.4; tower guns reach ×1.15 (kept through the Gun Tower's upgrades) |
| Brace | a vehicle that has stood still for 2 s takes 25% less damage |
| Unit cap | 80 |

**Vex Swarm** (27 November 2026): cheap, fast, frail living beasts.

| Trait | Effect |
| --- | --- |
| Fighting beasts | health ×0.6, speed ×1.3, cost ×0.75, build time ×0.7, damage ×0.85 |
| Workers, Recycler, Repair Drones | health ×0.6 only |
| Buildings | health ×0.8, cost ×0.85, build time ×0.8 |
| Pack | a beast with 3 or more of its armed beasts within 170 px reloads in 0.85 of the time |
| Regrowth | anything (beasts and buildings) not hit for 6 s heals 1.5% of its health a second |
| Unit cap | 140 |

**Balance** (computer against computer, Normal, Wasteland, both starting
corners): the first numbers (health ×1.4 / ×0.65 for everything, workers
included) left the Swarm winning 6 of 6 against Scrapline and the Dominion
losing 5 of 6. With workers on the standard economy and the numbers above,
the Swarm went 3–3 against Scrapline.

How it works: `unitDef(faction, type)` and `buildingDef(faction, type)` in
`sim.js` make each faction's own version of every vehicle and building once
(the standard one with the multipliers applied); everything a side builds
uses its faction's version, and loadouts are fitted on top. Saved games
store these versions by name like the standard ones.

| Scrapline | Iron Dominion | Vex Swarm |
| --- | --- | --- |
| Recycler (mobile) / Recycler | Citadel Crawler / Citadel | Brood Mother / Hive |
| Scavenger / Constructor | Hauler / Foreman | Gatherer / Shaper |
| Scout / Hornet | Lancer / Striker | Skitter / Stinger |
| Tank / Artillery | Warden / Bombard | Ravager / Spitter |
| Sentry / Juggernaut / Repair Drone | Redoubt / Behemoth / Tender | Burrower / Leviathan / Mender Mite |
| Factory / Extractor / Base Silo | Foundry / Derrick / Strongbox | Spawning Pool / Taproot / Larder |
| Gun Tower / Artillery Tower / Heavy Gun Tower | Battery / Siege Battery / Heavy Battery | Spine Tower / Spore Tower / Thorn Tower |
| Research Lab / Armory / Radar | War College / Arsenal / Watchpost | Gene Vat / Mutation Pit / Eye Stalk |
| Repair Pad / Power Generator / Shield Projector | Dry Dock / Boiler House / Aegis Engine | Healing Pool / Bio-Reactor / Membrane |

**Looks:** Dominion machines are riveted iron and brass on wide treads, with
slab armour, twin barrels and smokestacks that puff while they move; a team
band runs down both sides of every hull. Vex beasts are segmented chitin on
scuttling legs that walk while they move, with mandibles, spines and
acid-green glands for guns, and a team stripe down the back; their
buildings are grown mounds ringed in team colour.

**Team colours:** Blue Command, Red Legion, Amber Host, Violet Order.

| Scrapline | Kethra Concord | | Scrapline | Kethra Concord |
| --- | --- | --- | --- | --- |
| Recycler (mobile) | Monad | | Recycler / Recycler II | Nexus / Nexus II |
| Scavenger (II) | Skimmer (II) | | Factory / Factory II | Assembler / Assembler II |
| Constructor (II) | Loom (II) | | Extractor | Siphon |
| Scout | Shard | | Base Silo | Vault Orb |
| Hornet | Talon | | Gun Tower | Prism Tower |
| Tank | Bulwark | | Artillery Tower / Heavy Gun Tower | Prism Lancer / Heavy Prism |
| Sentry | Pylon | | Research Lab | Archive |
| Artillery | Spire | | Radar | Sensor Array |
| (Mk II: "… Mk II") | | | Repair Pad | Mending Lattice |

Kethra vehicles hover: a dashed gravity ring glows under each one, brighter
with an exhaust flare while it moves. The Kethra have one tower design;
upgraded Prism Towers carry gold markings.

---

## 7. Buildings

| Building | Cost | Build time | HP | Size (tiles) | Sight | Storage | Territory radius (tiles) | Built by |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Recycler | — | 10 s (deploy) | 4,000 (5,000 as Recycler II) | 3×3 | 300 | 300 | 14 | Deploying the mobile Recycler on a geyser |
| Factory | 150 | 18 s | 1,400 (1,800 as Factory II) | 3×3 | 220 | — | 10 | Constructor |
| Extractor | — | 8 s (deploy) | 900 | 2×2 | 240 | tank of 120 | 9 | Deploying a Scavenger II on a geyser |
| Base Silo | 250 | 14 s | 1,100 | 2×2 | 200 | 300 | 8 | Constructor |
| Gun Tower | 110 | 14 s | 1,000 | 2×2 | 300 | — | — | Constructor |
| Research Lab | 200 | 20 s | 900 | 2×2 | 200 | — | 6 | Constructor |
| Radar | 150 | 16 s | 600 | 2×2 | 220 | — | 6 | Constructor |
| Repair Pad | 150 | 12 s | 800 | 3×3, flat | 180 | — | — | Constructor |

### What each building does

| Building | Produces / offers | Other functions |
| --- | --- | --- |
| Recycler | Scavenger, Constructor. **Upgrade to Recycler II.** | Headquarters. Defence gun (fires from the centre drum; no visible barrel). Drop-off point. Pumps its own geyser at 2.1 a minute. Cannot be demolished. |
| Recycler II | Scavenger II (replaces the basic Scavenger), Constructor, Repair Drone | As Recycler, with 5,000 HP. |
| Factory | Scout, Tank, Juggernaut, Artillery. **Upgrade to Factory II.** | — |
| Factory II | Scout, Hornet, Tank, Sentry, Artillery, and each one's **Mk II** once researched. One button per vehicle: a **Mk I / Mk II chip** on it opens a drop-down to choose which version that button builds (Mk II to start with; remembered for the battle). The count badge counts both. | 1,800 HP. |
| Extractor | — | Pumps 44.9 a minute from its geyser into a 120 tank. Salvage value counts as 60 (the Scavenger it came from). |
| Base Silo | — | Adds 300 storage. Drop-off point. Must be within 7 tiles of your Recycler's edge. |
| Gun Tower | **Upgrade once:** Artillery Tower or Heavy Gun Tower (section 8) | Defensive gun (see Weapons). |
| Research Lab | Research: Advanced Scouts, Tanks, Artillery, Hornets, Sentries, and **Forcefield Tech** (unlocks Shield Projectors: 250 scrap, 60 s) (see section 8) | One topic at a time. The glass dome pulses while researching. |
| Radar | **Upgrade twice:** Radar II, Radar III | Pings every 30 s, revealing a 750 px circle for 4 s (Radar II: every 15 s, 1,150 px; Radar III: constantly, 1,600 px). Can be built anywhere explored, with a small territory of its own (see section 12). |
| Power Generator | — | Powers up to 4 Shield Projectors; each powered projector burns 0.1 scrap a second (see Shields). |
| Shield Projector | — | A directional forcefield wall that stops enemy fire from the front (see Shields). Placed facing one of 8 directions. |
| Repair Pad | Recycle (vehicles parked on it); Set / Clear waypoint | Vehicles drive over it (it doesn't block movement). Every kind of vehicle of yours parked on it regains 30 HP per second, and Transport shields refill at the same rate. Nothing can be built on top of it. Vehicles parked on it can be **recycled** (below). |

### Shields

A **Shield Projector** (Kethra: Aegis Pylon; **180 scrap**, 450 HP, 2 × 2;
needs **Forcefield Tech**, researched at a Research Lab for 250 scrap)
throws a straight **wall of force** 200 px long across the direction it
faces, 58 px in front of it (`fieldGeometry`, `updateShields`, `hitField`
in `sim.js`).

- **Directional:** enemy shots crossing the wall **from the front** are
  stopped and drain it; shots from behind, friendly shots and vehicles go
  straight through. So a projector covers itself and whatever stands behind
  its wall from one side only; flank it to get in.
- **Placing it:** while placing, **Rotate ↻** (or `F`) turns it 45° at a
  time; the preview shows the wall and an arrow the way it faces. It starts
  out facing the middle of the map. Projectors built side by side, about 6
  tiles apart, make one continuous wall: build them in a chain.
- **Field strength:** 1,985 (raised 15% on 23 November 2026). Each hit takes its damage (Artillery 1.5×).
  Untouched for 4 s it recharges at 25 a second. Its **colour shows its
  strength**: blue above 60%, orange to 30%, red below.
- **Collapse and reboot:** at zero the wall breaks up and the projector is
  open; after **13.5 s** it reboots at 35% strength and recharges from there.
  A faint dashed line shows where it will come back, and a gold ring on the
  projector fills as it reboots.
- **Power:** each finished **Power Generator** (Kethra: Flux Well; 150 scrap,
  700 HP) powers **4** projectors (oldest first; a coil on the Generator
  spins while it powers something). Each powered projector burns **0.1 scrap
  a second** (6 a minute) while its field is up or rebooting. Without power,
  or with the bank empty, the fields drop; when power returns they reboot
  (13.5 s).
- **Shield Projector II** (upgrade: 200 scrap, 35 s, projector 600 HP): a
  field 40% wider (280) and 40% stronger (2,780), recharging at 35 a second
  and rebooting after **9 s**. It draws 1⅓ of a normal share of power, so
  one Generator runs 3 of them (or mixes: two IIs and one plain), and burns
  a third more scrap.
- The **computer opponent** (Normal from 9:00, Hard from 7:00) builds a Power
  Generator by its Recycler and two Shield Projectors in front of its base,
  facing the middle of the map.

### Walls (removed 27 November 2026)

Walls, wall corners, the Heavy Constructor, towers mounted on walls and the
wall bonuses on HE Cannons, Bunker Busters and Plasma are gone. Older saved
games still load: their walls disappear (freeing the ground) and their Heavy
Constructors become Constructors.

### Building lifecycle

- **Placing:** the full cost is paid immediately and the building appears
  as a construction site at 10% HP.
- **Construction:** a Constructor (either tier) must stand next to it.
  Progress runs from 0 to 100% over the build time, and HP rises with it.
- **Deploying** (Recycler, Extractor): no Constructor needed; it sets
  itself up.
- **Repair:** only a **Repair Drone** (built by a Recycler II) or a Repair
  Pad can repair. A Constructor sent to a finished building gets the message
  "Repairs need a Repair Drone (built by a Recycler II)".
- **Upgrading** (Recycler, Factory): see section 8. Production pauses until
  the upgrade finishes.
- **Waypoint** (Recycler, Factory, Repair Pad): for the Repair Pad, it's
  where vehicles sent by Go repair drive once fixed. For the others, every new vehicle drives straight to
  it. Without one, combat units wait beside the building, Scavengers start
  harvesting.
- **Demolish:** asks for confirmation, then removes the building and leaves
  half its cost on the ground as scrap piles. Frees a geyser if it was an
  Extractor.
- **Destroyed:** removed with an explosion; frees its geyser; no salvage.

---

## 8. Tech tree: upgrades and research

### What unlocks what

```
Recycler ──(upgrade 250, 40 s)──▶ Recycler II ──▶ Scavenger II ──▶ Extractors on geysers
                                              └─▶ Repair Drone ──▶ repairs to buildings and vehicles

Research Lab ──▶ Advanced Scouts / Tanks / Artillery ──┐
Factory ──(upgrade 200, 30 s)──▶ Factory II ───────────┴─▶ Scout / Tank / Artillery Mk II
```

Radar and Repair Pad have no prerequisites beyond territory and scrap.

### Building upgrades

| Upgrade | Cost | Time | New HP | Unlocks |
| --- | --- | --- | --- | --- |
| Recycler → Recycler II | 250 | 40 s | 5,000 | Builds Scavenger II (replaces the basic Scavenger) and Repair Drones |
| Factory → Factory II | 200 | 30 s | 1,800 | Also builds Scout, Tank and Artillery Mk II, once each is researched |
| Extractor → Extractor II | 200 | 30 s | 1,500 | Pumps 40% faster (63 scrap a minute instead of 45) and holds 180 while storage is full. Bigger tanks, gold bracing and a pump ring show it. On Normal and Hard the computer opponent upgrades its Extractors one at a time after 10:00. |

- Only one upgrade level exists for each.
- Production pauses while a building upgrades; queued units wait.

**Gun Tower upgrades** (once per tower; it keeps firing its old gun while upgrading):

| Upgrade | Cost | Time | HP | Weapon |
| --- | --- | --- | --- | --- |
| Artillery Tower | 180 | 30 s | 1,200 | Shells with 60 px splash: range 520, minimum range 120, damage 70 every 4.5 s, ×1.6 vs buildings. Only hits what your side can see. |
| Heavy Gun Tower | 150 | 25 s | 1,600 | Twin cannon: range 280, damage 30 every 0.6 s. |
- Upgraded buildings show gold chevrons.
- A Factory II can be built without any research, but its Mk II buttons say
  "Research first" until researched.

### Research

| Research | Cost | Time | Unlocks |
| --- | --- | --- | --- |
| Advanced Scouts | 150 | 45 s | Scout Mk II |
| Advanced Tanks | 200 | 60 s | Tank Mk II |
| Advanced Artillery | 250 | 75 s | Artillery Mk II |
| Advanced Hornets | 175 | 50 s | Hornet Mk II |
| Advanced Sentries | 175 | 50 s | Sentry Mk II |
| Field Command | 250 | 60 s | Commanders (up to 2; see below) |

- A lab researches one topic at a time.
- The same topic can't be researched twice, or in two labs at once.
- Research is permanent for the rest of the game, even if the lab is later
  destroyed.
- The lab shows each topic's state: cost, "Researching 40%", or
  "Researched ✓".
- A Factory II only shows a Mk II vehicle's button once it is researched.

### Hardpoints, the Armory and loadouts (22 November 2026)

Every armed vehicle and tower has **hardpoints** of five kinds: **Cannon**,
**Gun**, **Rocket / Missile**, **Artillery** and **Special**, each with a
count (how many of that weapon fire together; the damage is shared between
the barrels). Basic vehicles keep their original weapon; **Mk II versions
unlock extra hardpoints**.

| Vehicle | Basic | Mk II |
| --- | --- | --- |
| Scout | Gun (Minigun) | Gun + Special |
| Sentry | Gun × 2 (Twin Miniguns) | Gun × 2 |
| Hornet | Rocket (Rockets) | Rocket |
| Tank | Cannon (Heavy Cannon) | Cannon + Gun × 2 (Coaxial Machine Guns) |
| Juggernaut | Cannon (Heavy Cannon) + Gun (Minigun), on two turrets | Cannon × 2 + Gun × 3 + Special |
| Artillery | Artillery (Howitzer) | Artillery + Special |
| Scavenger II | Special (Shield, Cloak or Overdrive only; lost when it becomes an Extractor) | — |
| Gun Tower | Gun × 2 (Twin Machine Guns) | Heavy Gun Tower: Cannon × 2 · Artillery Tower: Artillery |

Every slot but Special comes with a **stock** weapon, no Armory needed.
**Specials start empty.** The **Armory** (200 scrap, Kethra: Forge)
researches 31 weapons, grouped in its panel by hardpoint
(Cannons ▾, Guns ▾, Rockets & Missiles ▾, Artillery ▾, Specials ▾). Basic
vehicles can carry Armory weapons in the slots they have.

**Fitting weapons:** **Loadouts ▾** on a Factory (or, for Scavenger IIs, the
Recycler) picks the weapon for each kind of hardpoint, per kind of vehicle,
**for that Factory only**: two Factories can turn out Hornets with different
rockets and send them to the same waypoint. Every new vehicle from that
Factory is built with its loadout (older ones keep theirs). A **tower's**
weapon is chosen per tower with **Fit weapon ▾** and is then **locked for
good**; upgrading the tower (Heavy: cannons; Artillery: artillery) gives the
new hardpoint one more choice, also locked once made.

**Using them:** a vehicle with more than one weapon on its turret (a Tank Mk
II) uses one at a time and **picks the one that suits the target** (damage a
second against that kind of armour, within reach; half a second to switch):
machine guns on light vehicles, the cannon on armour. The Juggernaut's two
turrets fire together. Specials work alongside, used on the vehicle's own
judgement.

Each Armory weapon changes its slot's stock weapon by fixed factors
(`WEAPONS` in `config.js`, built by `makeWeapon`), so it suits every
platform and a Mk II stays stronger. Heavy targets: Tanks, Juggernauts,
Sentries, Artillery, the Recycler; everything else is light.

| Weapon | Slot | Research | What it does |
| --- | --- | --- | --- |
| Heavy Machine Gun | Gun | 125 | Damage ×1.25; ×1.4 against light, ×0.8 against heavy |
| Flamethrower | Gun | 175 | Range ×0.55, damage ×1.8, burns everything within 40 px, ×1.5 against buildings |
| Laser | Gun | 200 | A beam that never misses; damage ×0.85, ×1.15 against light |
| Flak Gun | Gun | 150 | Range ×0.95, bursts hitting everything within 50 px; ×1.45 against light, ×0.7 against heavy |
| AP Rounds | Gun | 150 | ×1.35 against heavy, ×0.85 against light |
| Sabot Cannon | Cannon | 150 | Damage ×1.1; ×1.5 against heavy, ×0.75 against light |
| Railgun | Cannon | 250 | Damage ×2.4, reload ×2.1, range +70, ×1.2 against heavy but ×0.55 against light; an instant beam |
| HE Cannon | Cannon | 175 | 40 px blast; ×1.25 against light, ×0.8 against heavy, ×1.3 against buildings |
| Autocannon | Cannon | 150 | Damage ×0.38, reload ×0.36 (fires fast), slightly more accurate |
| Plasma Cannon | Cannon | 375 (150 s) | High-end: slow glowing shot, damage ×1.5, reload ×1.6, 40 px blast, **passes through shields**. A vehicle carrying it costs 20% more to build. The computer opponent (Normal, Hard) researches it first once it has seen your Shield Projectors. |
| Rocket Battery | Rocket | 200 | Three **unguided** rockets 0.12 s apart, each ×0.66; reload ×1.9 |
| Swarm Missiles | Rocket | 150 | Two **homing** missiles, each ×0.65; ×1.3 against heavy |
| Guided Missile | Rocket | 225 | One homing missile: range +80, damage ×2.2, reload ×3, ×1.4 against heavy, ×0.7 against light |
| Thermobaric Rocket | Rocket | 200 | Unguided, damage ×1.4, 50 px blast, ×1.6 against buildings |
| Cluster Rockets | Rocket | 200 | Unguided, damage ×1.1, 50 px of bomblets, ×1.2 against light |
| EMP Missile | Rocket | 250 | Homing; **stalls every vehicle within 80 px for 2.5 s, yours too**, and drops shields (and half a Shield Projector wall); reload ×4.5 |
| Mortar | Artillery | 150 | Range ×0.6, fast lobs (reload ×0.55), smaller blast, ×1.4 against light |
| Cluster Shells | Artillery | 200 | Blast ×1.6, damage ×0.6, ×1.3 against light: many targets at once |
| Bunker Buster | Artillery | 225 | Damage ×2.5, reload ×2, ×2.4 against buildings |
| Guided Shell | Artillery | 200 | Range +60, spread ×0.2 (pinpoint), little splash, damage ×1.4 |
| EMP Shell | Artillery | 250 | As the EMP Missile, 85 px; friendly vehicles stall too |
| Smoke Shell | Artillery | 125 | A 95 px cloud for 12 s: anything inside can't be seen (or targeted) by the other side |
| Incendiary Shell | Artillery | 175 | Leaves 60 px of fire for 8 s, 14 damage a second to enemies in it |
| Shock Emitter | Special | 200 | Every 2 s zaps the current target (range 180): 45% slower for 2.5 s |
| Cloak | Special | 225 | 8 s invisible to enemy eyes and radar, then 7 s recharging; firing breaks it; on Stealth (and on unarmed vehicles) it's used whenever ready. You still see your cloaked vehicles (faintly) |
| Shield | Special | 200 | A close bubble of 35% of the vehicle's health; recharges after 4 s untouched; **collapses when overwhelmed** and reboots after 8 s |
| Sensor Pulse | Special | 150 | Every 12 s reveals everything within 340 px for 4 s, **cloaked units and mines** included |
| Point Defence | Special | 200 | Fires at incoming rockets, missiles and artillery shells within 110 px (every 1.2 s, 70% to bring one down) |
| Overdrive | Special | 150 | 4 s of 60% extra speed (every 18 s), used to escape when badly hurt or to close on a target |
| Jammer | Special | 175 | Enemies within 200 px aim 20% worse; their missiles lose their lock and lasers can miss |
| Mine Layer | Special | 175 | Carries 3 hidden mines (one more every 20 s); drops one behind it when enemies are near; 140 damage, 45 px blast |

**Counters:** Sensor Pulse beats Cloak; EMP and Plasma beat Shields; Point
Defence and Jammer blunt rockets, missiles and artillery; Smoke blinds both
sides.

**Balance** was checked in an army-against-army sandbox (equal scrap on open
ground, three runs each). The intent is advantages, not equality: Sabot and
Railgun Tanks beat stock Tanks but lose to Hornets and Scouts; HE Tanks beat
Hornets; Heavy Machine Gun Scouts beat Scouts; Swarm and Guided Missile
Hornets beat Tanks (Guided loses to Hornets); Flak Scouts beat Hornets;
Thermobaric and Cluster Rockets shred Scout swarms; Shield, Jammer, Cloak
and Mine Layer clearly win like-for-like; Point Defence turns Juggernauts
against Swarm Hornets from a loss into a win; Mortar Artillery helps Tanks
break a Sentry line. **Mixed armies** (Tanks, Hornets and Scouts together)
now beat single-kind armies of Tanks or Scouts, upgraded or not, thanks to
group pacing (below); massed Swarm Hornets remain their counter.

The **computer opponent** (Normal and Hard) builds an Armory after about 9
minutes, researches Sabot Cannons and Heavy Machine Guns (plus Swarm
Missiles and Shields on Hard), fits Sabot to Tanks and Juggernauts, Heavy
Machine Guns to Scouts, Tank Mk II and Juggernaut guns, Swarm Missiles to
Hornets and Shields to Juggernaut Mk IIs and Scout Mk IIs, and fits its towers
(Heavy Machine Guns, Sabot, Cluster Shells) once researched.

### Workers look after themselves (22 November 2026)

Scavengers, Constructors and Repair Drones no longer throw themselves away
(`workerSurvival` in `sim.js`):

- **Danger close:** an enemy combat vehicle they can see within 320 px
  (Scavengers), 260 px (Constructors) or 230 px (Drones), an enemy tower
  they're about to drive into, or anything shooting at them, and they back
  off toward home (or straight away from it) for 4 s, then carry on.
- **Badly hurt** (below half health): to the nearest Repair Pad until fixed;
  with no pad, home to the Recycler where Repair Drones can reach them. Then
  back to work.
- **Scavengers leave dangerous scrap:** a scrap pile with enemy combat
  vehicles within 360 px, or where shots have landed within 280 px in the
  last 25 s (such as the killing ground in front of your gun towers), is
  skipped until it has been quiet.
- **Repair Drones on Auto repair** skip patients in the thick of a fight
  (an enemy within 200 px of them) and fix them once it's clear.
- Anything you send somewhere yourself (Go repair, Deploy) goes regardless.

### Battle groups and work groups (23 November 2026)

**Battle groups** 1–5 hold fighting vehicles only. Workers (Scavengers,
Constructors, Repair Drones) go in **work groups** W1–W3, shown in amber.
Group ▾ on a mixed selection offers both, putting each vehicle where it
belongs. Keys `1`–`5` (with `Ctrl` to save) are for battle groups and
commands.

### Commanders (22 November 2026)

After **Field Command** research (Research Lab, 250 scrap, 60 s) you can
hand up to **two** battle groups to a vehicle to lead (leaving you at
least three of the five battle group numbers to command yourself):

1. Put vehicles in a battle group (Group ▾).
2. Select **one** vehicle of that group and choose **Group ▾ → Make
   commander**. It leads the group, up to **10 vehicles** including itself.
   More can be added later with **Group ▾ → Assign to ★ Command N**.
   Battle group N **becomes ★ Command N**: the plain N button is replaced
   by a green ★N button, and the number can't be used for a battle group
   until you take back command.
3. Select the group (its ★N button, or press N) and give a **general
   order** from **★ Command N ▾**, the only menu a delegated group has:
   **Attack** the enemy base or enemy Extractors, **Hunt** enemy units, or
   **Guard** our base or our Extractors. **Take back command** makes them
   battle group N again, under your direct orders.

**The commander picks the tactics**, and they vary. Fast groups and more
experienced commanders favour the bolder option:

| Order | One way | The other way |
| --- | --- | --- |
| Guard our base | A ring of posts facing the enemy | Half on patrol, half at the front gate |
| Guard our Extractors | A guard on each Extractor (most exposed first), the rest on patrol | Guards on the two most exposed, a reserve in the middle that strikes wherever one is hit |
| Attack the enemy base | Head-on | A pincer: two halves swing out to either side, then close in together |
| Attack enemy Extractors | Raid the known ones one after another | Two squads raid two at once |
| Hunt enemy units | One pack | Two packs |

- The commander re-checks the plan every 3 seconds. Badly hurt vehicles go
  for repairs if there is a Repair Pad, then rejoin.
- An attack that loses 55% of its strength **falls back to regroup** near
  home, and goes in again after 60 seconds.
- **Experience matters:** the group aims better (×1 + 0.05 × (rank + 1))
  and reloads faster (−4% × (rank + 1)), where rank is the commander's
  (Rookie 0, Veteran 1, Elite 2).
- **No direct control:** a delegated group only takes general orders.
  Orders sent straight to its vehicles (a tap on the map, Stop, Stance) are
  ignored with a reminder to use the Command menu.
- **If the commander dies**, the most experienced vehicle left (rank, then
  kills, then health) takes over at once.
- Vehicles under a commander are drawn with a **green ring and green
  markings**, and show green on the minimap; the commander wears a gold
  star. The info panel names the command and its current tactic.

### Mixed groups travel together (22 November 2026)

A group of fighting vehicles moved together, with speeds that differ by more
than 20%, travels at the pace of its slowest member until it is near the
destination or in a fight; then each fights at its own speed. Fast Scouts no
longer arrive alone and get picked off before the Tanks catch up.

Also fixed: two vehicles driving side by side could each treat the other as
"ahead" and both slow to the minimum pace, crawling at a third of their
speed. The lower-numbered one now leads; groups move up to twice as fast
across open ground as a result.

---

## 9. Combat rules

### Targeting

- Units look for targets every 0.4 to 0.6 seconds (randomised).
- They only target enemies their side can currently **see** (fog of war;
  radar pings count).
- Scoring (lower is preferred): distance, plus 40 for an armed building,
  plus 200 for an unarmed building, plus 120 for an unarmed unit, minus 150
  for whoever last shot this unit. In short, units prefer nearby armed
  enemies and retaliate against their attacker.
- A unit switches to a new target only if it is at least 60 pixels closer
  than the current one.
- Artillery cannot fire at anything closer than 110 pixels.
- **Artillery must be parked to fire.** It stops, lowers four stabiliser
  legs (0.6 s), and only then can shoot. Given a move order, it first raises
  its legs (0.6 s) before it can drive. It never fires while moving. The
  timings are `ARTILLERY_DEPLOY` and `ARTILLERY_RETRACT` in `config.js`.

### Firing

- The turret turns at 4 radians per second, and a unit fires once its aim
  is within about 14 degrees.
- **Hit or miss.** Each bullet, shell or rocket rolls to hit when it is
  fired (`hitChance` in `sim.js`, numbers in `CONFIG.ACCURACY` and `ACC_*`):
  - base chance: bullets 97%, shells and rockets 95%;
  - less at range: up to 12% less at full range;
  - × 0.92 if the shooter is moving (veterans lose a third less per rank);
  - if the target is moving, less by 0.2% per pixel a second of its speed
    (a Scout at 98 is hit 20% less often, a Tank at 40 8% less);
  - × 1.12 / 1.24 / 1.36 for a Veteran / Elite / Ace shooter (below);
  - at least 15%, at most 98%; **buildings are always hit**;
  - **guns firing from a fixed spot** (towers, the Recycler, dug-in
    Sentries, Artillery with its legs down) are steadier: ×1.1, and a
    quarter less penalty against moving targets; Artillery shells from a
    fixed spot also land in a 25% tighter spread (`ACC_FIXED`,
    `ACC_FIXED_TRACK`, `ARTY_SPREAD_FIXED`, 14 November 2026);
  - some Armory weapons aim better (Railgun ×1.05).

  A hit homes in as before; a miss flies a little wide (5–11°) and lands 30–90
  px beyond the target, kicking up dust, and hurts nothing.
- **Shooting on the move.** In range of an enemy that shoots back, combat
  vehicles (not Artillery or Sentries, which must stop to fire) keep moving:
  they circle it sideways at 60% speed (`STRAFE_SPEED`), switching direction
  every 1.5–3.5 s or when blocked, drifting in or out to stay between 60% and
  88% of their range, and fire as they go. Moving costs them a little
  accuracy but makes them harder to hit, and fast vehicles gain the most.
  Against things that can't shoot back they stop for a steady aim.
- Artillery shells fly to a spot near the target (random scatter of
  20 + 6% of the distance) and damage everything in a 55-pixel radius.
  Damage falls off to 40% at the edge. Artillery does not hurt its own
  side.
- Distances to buildings are measured from the building's edge, so building
  guns reach as far beyond their walls as vehicle guns do.

### Veterans

Vehicles earn ranks from kills (the vehicle that lands the killing shot
gets the kill): **Veteran** at 2, **Elite** at 5, **Ace** at 10
(`CONFIG.VET_*`, `creditKill` in `sim.js`). Each rank:

- **accuracy** ×1.12 / ×1.24 / ×1.36 of the normal chance (capped at 98%),
  and a third less of the penalty for firing on the move (an Ace loses none);
- **reloads** 8% faster per rank;
- **health** +10% of the vehicle's base per rank (on promotion it gains the
  difference plus a quarter of its new maximum).

Ranks show as one to three small gold chevrons beside the vehicle, and in
its info panel ("Veteran · 3 kills (2 more to Elite)"). Promotions are
announced.

### Armour facing

A vehicle hit on the **side** (more than 60° off the way it faces) takes
**25% more** damage; from the **rear** (more than 120° off) **50% more**
(`CONFIG.ARMOR_SIDE`, `ARMOR_REAR`; measured from where the shot was fired).
Artillery splash and hits on buildings are unaffected. Flanking, shooting on
the move and one-way shields all play into this.

### Battle length (11 November 2026)

With veterans, armour facing and slightly kinder accuracy (firing on the
move ×0.92 instead of ×0.9; target speed 0.2% instead of 0.25%), sixteen
AI-vs-AI normal battles (seeds 1–16) lasted **10–33 minutes, median 20.6**
(before: 10–60, half past 25), won 8 and 8. Twelve campaign battles: 8–17
minutes, one 26.5.

### Damage

- Damage is multiplied by the weapon's "vs buildings" factor when hitting
  a building.
- Shields absorb damage before HP.
- Units hit while standing idle turn and fight their attacker.
- Unarmed units and buildings under attack raise an alert, at most once
  every 12 seconds per side.

### Death

- Vehicles explode (1.2 s), then leave a burnt-out wreck (cosmetic, fades
  after 20 seconds) and a salvage pile worth 30% of their cost.
- Buildings explode and leave a scorched crater (cosmetic, fades after
  90 seconds) but no scrap (unless demolished by their owner).

---

## 10. Unit orders and behaviour

### Orders available to the player

| Order | Who | What it does |
| --- | --- | --- |
| Move | Any vehicle | Drives to the point; how armed vehicles behave on the way depends on their stance (below). Groups spread into a grid about 34 pixels apart at the destination. |
| Attack-move | Armed vehicles (keyboard only: `A`, then click) | Moves, but stops to fight anything seen on the way. The button was removed on 13 November: Aggressive, the default stance, already fights on the way. |
| Attack | Armed vehicles | Chases and fires at one target until it dies or is lost from sight. |
| Stop | Any vehicle | Stops and stands guard. |
| Gather | Scavengers | Collects a chosen scrap pile, then carries on automatically. |
| Deploy | Scavenger II or mobile Recycler | Drives onto a geyser and becomes an Extractor or the Recycler. A basic Scavenger gets a message explaining it needs to be a Scavenger II. |
| Build | Constructor (either tier) | Places a building or finishes a construction site. |
| Repair | Repair Drones | Restores a damaged building or vehicle of yours. |
| Auto repair | Repair Drones | Goes wherever something needs fixing (the default). |
| Follow | Repair Drones | Stays with one of your vehicles and keeps it repaired. |
| Scout | Scouts | Explores: unexplored ground first, then areas under fog. Fires at enemies passed without stopping. Picks a new destination on arrival or after 45 seconds. |
| Scout as pack | 2+ Scouts | As Scout, but the group travels together in a loose ring of about 34 pixels and picks a new destination when any of them arrives (or after 40 seconds). |
| Hunt | Armed vehicles (not Sentries) | Seek and destroy (below). **Hunt as pack** (2+) or **Hunt solo**. |
| Aggressive / Return fire / Stealth | Armed vehicles | Sets their stance (below). |
| Patrol | Tanks | Loops around the outside of all your finished buildings, fighting anything met. |
| Guard | Any armed vehicle | See Special abilities: protect one of your buildings or vehicles. |
| Go repair | Damaged vehicles (Constructors too) | Drives to the nearest Repair Pad. Once fixed, it drives to the pad's waypoint, or to its own spot just beside the pad (facing the map centre) so the pad stays clear. Workers go back to work. |
| Recycle | Vehicles parked on one of your Repair Pads | Two steps: **Recycle**, then **Confirm recycle** (or **Keep** / `Esc` to back out). The confirm button has no keyboard shortcut, so a double key press can't recycle anything. Shown on a selected vehicle that is parked on a pad, and on the selected pad itself (recycling every vehicle parked on it). |

### Stance

Every armed vehicle you command has a stance, set with the **Aggressive**,
**Return fire** and **Stealth** buttons (the active one is highlighted when
the whole selection shares it). New vehicles start **Aggressive**.

| Stance | On the move | Standing idle |
| --- | --- | --- |
| Aggressive | Fights anything it sees on the way (an attack-move), chasing it as far as it can see; then re-plans its route and carries on to where it was sent. | Fights anything that comes near, chasing up to 220 px beyond its weapon range from its spot; **goes to the help of a friend under fire** within about 380 px (checked twice a second), chasing that attacker up to 520 px beyond its range. Fires back if hit. |
| Return fire | Shoots whatever comes in range but keeps driving; never chases. | Fires at what's in range without leaving its spot. |
| Stealth | Holds fire and just drives there. | Holds fire, even when hit. |
| Fight, then repair | As Aggressive. | As Aggressive. **At yellow health (60%)** it pulls back: to the nearest Repair Pad if you have one, or else back to the Recycler for your Repair Drones. Once fixed (98%) it attack-moves back to where it was. With no pad and no drone it fights on. |

An **Attack** order (tap or right-click an enemy) always attacks, whatever
the stance, and **Attack-move** always fights on the way. The computer
opponent gives exact orders, so its vehicles have no stance and behave as
before.

### Hunt

Seek and destroy. The hunters head for the nearest enemy their side knows
about: anything in sight now, or a building seen before (buildings are
weighted 250 px further, unarmed vehicles 120 px, so fighters come first).
With nothing known they search, like Scouts (unexplored ground first, then
fogged ground). They fight everything met on the way (as Aggressive). A new
target is picked when the old one dies or is lost (a vehicle out of sight
once they get close), when a search point is reached, every 8 s while
searching (to switch to a newly spotted enemy), or after 40 s. **As a
pack** they share one target and arrive in a loose ring (36 px, then rings
30 px further out); anyone more than 200 px ahead of the pack's middle
waits for the rest. Sentries can't hunt (a packed-up Sentry can't fire).

### Fighting as a group

- **Fanning out:** a vehicle closing in on a target heads for its own
  firing spot on an arc around it, at 80% of its weapon range (never inside
  its minimum range), offset from the direct line by up to ±0.6 radians
  (fixed per vehicle). A group therefore spreads round the target instead of
  piling into one clump. Where the spot is clear in a straight line it
  drives straight there instead of planning a route.
- **Falling in:** a vehicle with a friend just ahead going the same way
  (within about 45°) slows to follow it rather than swerving round, so
  columns flow instead of jostling. Anything else ahead is steered round as
  before.
- **Attacking remembered buildings:** your Attack order on an enemy building
  your side has seen works even when it's out of sight now: they drive there.
  (The computer opponent's tactics were tuned for the old rules, where such
  an order ends and a vehicle stays where an attack-move fight left it; with
  the new rules it won 16 of 32 duels against the October 18 opponent
  instead of 22, so its vehicles keep the old rules.)

### Recycling

- Only on one of **your own, finished** Repair Pads. The vehicle must be
  inside the pad's 3 × 3 footprint. Nowhere else.
- You get back **50% of the vehicle's cost**, the same share as demolishing
  a building (Scout 25, Tank 50, Artillery 70, Scavenger 30, Constructor 40,
  Scout Mk II 38, Tank Mk II 75, Artillery Mk II 105,
  Scavenger II 40, Constructor II 55).
- The refund goes straight into storage. Whatever doesn't fit is left on
  the pad as loose scrap for Scavengers.
- The vehicle vanishes with a short green "taken apart" effect: no
  explosion, no wreck, no salvage, and it doesn't count as lost.
- The Recycler can never be recycled (as a vehicle or a building).

### Automatic behaviour

- **Idle armed units** attack anything in sight, but give up the chase once
  the target is more than their weapon range + 220 pixels from where they
  were told to stand, and then return there.
- **Idle Scavengers** look for scrap within 450 pixels once a second and go
  back to work. When a pile runs out, they look within 900 pixels.
- **Vehicles on a Repair Pad** are repaired automatically, with a pulsing
  green ring and rising green "+" signs. Every kind of vehicle is repaired.
  Vehicles sent by **Go repair** drive off once fixed (to the waypoint or
  beside the pad). **Idle Scavengers wait on the pad until fully repaired**,
  then go back to work. Vehicles you simply park there stay.
- **Arrival:** a vehicle counts as arrived when it reaches its destination,
  or when it is within 120 pixels and has not got any closer for 2 seconds
  (this stops crowds jostling forever).
- **Traffic:** a moving vehicle looks ahead (twice its radius plus 0.7 s of
  travel) for another vehicle in its path and steers round it, passing on
  the right when it is dead ahead, so head-on meetings slide past. When two
  overlap, a moving vehicle pushes a parked one aside (the parked one takes
  most of the push), and two Scavengers of the same side may squeeze to 60%
  of their usual spacing. Measured: 6 Scavengers on one field earn 9% more
  and spend ~40% less time blocked; 8 Tanks swapping places with 8 others
  head-on finish 13% faster.
- **Getting unstuck:** a vehicle that barely moves for 1.2 seconds
  re-plans its route; after 3.5 seconds it gives up.
- **Route-finding:** A* search over the tile grid, with diagonal moves
  that never cut rock corners, smoothed into straight legs. The search may
  look at up to one tile per map square (24,934) before giving up, and
  smoothing looks at most 40 tiles ahead, so long routes become several
  straight legs in a row. A cross-map route takes about 5 ms on a desktop.

---

## 11. Building rules: territory and placement

A Constructor can place a building only if **all** of these hold:

1. Every tile of the footprint is inside the map, explored by your side, and
   free of rock, water, other buildings and Repair Pads.
2. The footprint is at least one tile away from any scrap geyser (geysers
   are kept free for Extractors).
3. No enemy vehicle is within one building-width of the spot.
4. The spot is inside your **territory**: within the territory radius of one
   of your finished buildings (Recycler 14, Factory 10, Extractor 9, Base
   Silo 8, Research Lab 6, Radar 6 tiles; Gun Towers and
   Repair Pads add none).
5. Special rules:
   - Base Silos must be within 7 tiles of your Recycler's edge.
6. You can afford it.

Before the Recycler is deployed you have no territory and cannot build.

While placing, the screen shows your territory as green circles, or silo
zones in gold, plus a green or red outline for the building. Towers also
show their firing range.

---

## 12. Vision, fog of war and radar

- Every unit and building sees a circle of its sight radius. Vision is
  recalculated every 3 ticks (10 times per second).
- **Unexplored** ground is nearly black. **Explored but not currently seen**
  ground is dimmed.
- Enemy vehicles are only drawn while visible. Enemy buildings stay drawn,
  faded, where they were last seen.
- The enemy base's health shows `?` in the top bar until your side has
  seen it.
- Artillery can only hit what your side can see, so it relies on spotters.
  It does fire on its own at anything its side can see out to its full
  range (440), so a Tank or Scout up front, a Gun Tower or a Radar ping lets
  Artillery behind them shell targets it can't see itself. (Vehicles look
  for targets out to their sight or their range, whichever is further; this
  only matters for Artillery.)
- **Radar:** each Radar pings once when finished, then every **30 seconds**.
  A ping reveals everything within **750 pixels** (2.5 times a normal
  building's sight) for **4 seconds**, and marks that ground as explored.
  (No sweeping ring is drawn any more: the revealed area simply shows.) Anything revealed can be targeted
  during those 4 seconds, which lets artillery hit targets beyond normal
  sight. The Radar's own constant sight is a normal 220. Its info panel
  shows the time to the next ping.
- **Radar anywhere:** a Radar can be built **anywhere your side has
  explored**, not only inside your territory, and it has a small territory
  of its own (radius 6, the same as a Research Lab, the smallest), so a
  lone Radar out in the field lets you build Gun Towers (or anything else)
  around it.
- **Radar upgrades** (each dearer than the last; the Radar keeps working
  while it upgrades, and starts its new rhythm the moment it's done):
  **Radar II** (250 scrap, 30 s, 800 HP) pings every **15 seconds** and
  reaches **1,150 px**; **Radar III** (500 scrap, 45 s, 1,000 HP) gives a
  **constant feed** out to **1,600 px**, revealed all the time (renewed
  twice a second). On Hard the computer opponent buys Radar II
  after 15:00.

---

## 13. The computer opponent

The computer plays by exactly the same rules and uses the same commands as
the player. Its only advantage is its difficulty's income multiplier. It
knows where your Recycler is at all times (deployed or not) but must see
other buildings before targeting them.

**Personality (23 November 2026).** Each computer opponent gets a hidden
personality for the game, which decides how it uses walls; the difficulty
decides how much and how early. It builds its walls in sections across the
side of its base that faces you, 13 squares out, with a 2-section gap in
the middle for its own vehicles:

| Personality | Easy | Normal | Hard |
| --- | --- | --- | --- |
| Fortress | 4 sections from 15:00 | 7 sections from 7:00, 2 Gun Towers on the wall by the gap | 9 sections from 6:00, towers, and walls at its Extractors |
| Shield wall | 3 sections from 18:20 | 6 sections from 8:00, Shield Projectors on the wall | 8 sections from 7:00, Shield Projectors, Extractor walls |
| Raider | no walls | 3 sections at its Extractors from 10:00 | a 4-section base wall and Extractor walls from 8:00 |
| Balanced | 3 sections from 18:20 | 5 sections from 8:00, 1 tower | 7 sections from 7:00, a tower, Extractor walls |

On Normal and Hard it also walls any Extractor that gets attacked. A Heavy
Constructor is built a minute before walls are due, and army production
pauses while it saves up for the next section.

It makes decisions at intervals (`thinkEvery`, with ±15% random jitter). On
each decision it runs through these steps in order:

1. **Deploy:** if its Recycler is still a vehicle, deploy it on the nearest
   free geyser. Nothing else happens until it is deployed.
2. **Upgrade the Recycler** once past `upgradeBaseAfter` and it has a
   Factory. It saves up for it; while saving, it pauses army production and
   construction.
3. **Recycler production** (only when the Recycler's queue is empty and it
   isn't upgrading), first match wins:
   - a Constructor, if it has none;
   - a Repair Drone (two on Hard), once upgraded, which stays on Auto repair;
   - a Scavenger II, if it wants a new geyser and has no Scavenger II
     available to deploy;
   - a Scavenger (Scavenger II once upgraded), if it has fewer than
     `min(maxScavengers, 3 + minutes ÷ 2.5)` minus one for every two
     Extractors it runs (never below 3).
4. **Expansion:** once upgraded, if not already deploying, below
   `maxExtractors`, past 90 seconds (360 on Easy) and at least 30 seconds
   since its last attempt, it sends its nearest Scavenger II to the nearest
   free geyser on its own half.
5. **Construction** (with an idle Constructor),
   first match wins:
   1. finish any unfinished building;
   2. (repairs are left to its Repair Drones on Auto repair);
   3. a Factory, if it has none;
   4. a first Gun Tower after 90 seconds (300 on Easy);
   5. a Base Silo, if under `maxBaseSilos`, storage at least 70% full, and
      past 150 seconds;
   7. a Research Lab after `labAfter` (never on Easy);
   8. a Radar after `radarAfter` (never on Easy);
   9. a second Factory after 300 seconds (not on Easy);
   10. more Gun Towers, up to 1 plus the number of Extractors, after 200
       seconds, placed at Extractors that have none nearby.

   (A Repair Pad would come after the second Factory when `tactics.repair`
   is set; it is off on every level, because it cost wins in testing.)

   While saving for a Base Silo, it pauses army production.
   **Gun Tower upgrades** (after `towerUpgradeAfter`: 15:00 Normal, 10:00
   Hard, never Easy): one tower at a time; towers within 500 px of its
   Recycler become Heavy Gun Towers, others Artillery Towers.
6. **Research and Factory upgrade:** an idle lab researches Advanced Tanks,
   then Scouts, then Artillery. Once anything is researched, it upgrades one
   Factory at a time to Factory II. It saves for both, pausing army
   production.
7. **Army production** (each Factory with fewer than 2 queued, not
   upgrading): stops at the army cap. On Easy and Normal the cap also grows
   over time: `3 + minutes × armyPerMinute`, up to `maxArmy`. It picks:
   - a Scout if it has fewer than 2, or scouts are under a quarter of the
     army;
   - Artillery if artillery is under a quarter of its tanks and time is past
     `artilleryAfter`;
   - otherwise a Tank;
   - on Normal and Hard the mix **adapts** to a scouting report of what it
     has seen of you: if it has seen 2 or more of your Artillery at once,
     Scouts rise to a third of the army (to run them down); for every 2 of
     your Gun Towers it knows of, it wants one more Artillery (up to 3 more
     on Hard; half that effect on Normal). A bigger shift toward Artillery
     and Scouts was tried and lost badly: Tanks give the most fighting
     strength for the scrap.
   - **Hornets:** after `hornetsAfter` (Normal 15:00, Hard 5:00) the fast
     share of the army is split evenly between Scouts and Hornets (at least
     2 Scouts are kept for raids; Hornets are too slow for raids and fight
     as flankers in assaults).
   - **Gun Towers:** one at home, then one for every `towerEvery` Extractors
     (Easy 2, Normal and Hard 3), at the least guarded outpost.
   - **Sentries:** after `sentriesAfter` (15:00 on Normal and Hard) it builds
     one Sentry and digs it in just in front of its rally point, the approach
     to its base. It stays out of its army and its waves. (More Sentries,
     earlier, cost games in testing.)
   - It researches Advanced Hornets and Advanced Sentries after the other
     three topics, and only for vehicles it builds (saving for research
     pauses its army production).
   - the **Mk II** version whenever that Factory is a Factory II and the
     research is done.

   It keeps 60 scrap in reserve while its Constructor is busy, and sets the
   Factory waypoint to its rally point, 220 pixels from its Recycler toward
   the map centre.
8. **Defence:** if an enemy combat vehicle it can see is within 380 pixels
   of any of its buildings, every combat unit within 1,400 pixels of its
   Recycler attack-moves there. On Easy nothing else happens that turn; on
   Normal and Hard the tactics below still run (but no wave or raid leaves
   while the base is under attack).
9. **Attack (Easy):**
   - The target is the nearest enemy building it knows of, or your Recycler
     wherever it is.
   - Idle units already out in the field keep pushing to the target after
     the first-attack time; before it, they return to the rally point.
   - When the time is past `nextWave` and enough units are waiting at the
     rally point, it sends exactly `waveSize` of them (the extras stay home)
     and announces "Enemy attack force spotted".
   - `waveSize = min(maxArmy, waveBase + minutes since first attack × waveGrowth)`.
   - The next wave is due `waveEvery` seconds later.
10. **Battle tactics (Normal and Hard)**, on top of the same waves. Each was
    added only if it beat the previous opponent in testing (section 20):
    - **Hold, then counter-attack.** Early on it lets the enemy's waves break
      on its towers and army at home, instead of trading attacks. It stops
      holding after `hold` seconds (Normal 10:00, Hard 6:00), as soon as it
      has beaten off an attack, or once its army at home is `holdArmy` times
      the wave size (Normal 2, Hard 1.2). Right after beating off an attack
      it **counter-attacks** at once, as soon as it has 60% of a wave at home.
    - **All-in waves:** a wave takes everything waiting at home.
    - **Flanking:** 70% of waves swing round a flank (a point 55% of the way
      there, pushed sideways by 35% of the distance) on the side where it
      has seen fewer defences, instead of going straight in.
    - **Combined arms:** a wave with at least two Tanks, Sentries or
      Artillery attacks as an assault. The **Tanks** (and Sentries) attack-move
      straight at the target and take the hits. The **Artillery** goes to a firing spot 360 px short of
      the target, behind the Tanks, and shells Gun Towers first, then enemy
      Artillery, then anything else its side can see (the Tanks spot for
      it). The **Scouts** and **Hornets** (all of them on Hard, half on Normal) swing round
      the side at the same moment: they dive on enemy Artillery if any is
      in sight, otherwise strike a soft target (an Extractor or other
      unarmed building away from Gun Towers, or another outpost) like a
      raid. When the target falls, the assault moves on to the nearest known
      building within 1,500 px. Stopping to gather out of range before going
      in was tried and lost more games, so the assault goes straight in.
    - **Fire by role:** in every fight, Artillery aims at Gun Towers, then at
      the tightest bunch of enemy vehicles (for its splash); Scouts go for
      enemy Artillery; Tanks finish off the weakest armed enemy.
    - **Feigned retreat (Normal):** 40% of waves of 6 or more start with two
      fast vehicles poking the target while the rest wait in ambush 45% of
      the way there. Once the bait makes contact (or is hurt) it runs back
      past the ambush; when the pursuers are dealt with (or after 70 s) the
      whole force attacks. Off on Hard: alongside combined arms it cost games
      there.
    - **Retreat trap:** when a group falls back (below), any vehicles waiting
      at home (at least 2, with at least 30% of the chasing strength) move
      out to a spot 40% of the way toward it and lie in wait for whatever
      follows it home, then return after 45 s.
    - **Retreat when outnumbered:** a group out fighting (units within 450 px
      of each other, more than 900 px from home) falls back to the rally
      point if its strength is under half that of the enemy vehicles it can
      see within 600 px. Strength = health ÷ 100 × damage per second (×1.5
      for splash weapons). An assault that is losing falls back the same way.
    - **Focus fire:** in a fight, each vehicle switches to the weakest enemy
      vehicle in its range (armed ones first).
    - **Sneak raids:** after `raidAfter` (Normal 7:00, Hard 4:00), every
      `raidEvery` (4:00 / 2:30), 3 or 4 spare fast vehicles (Scouts) swing
      round the flank opposite the main wave to the least defended enemy
      Extractor it knows of (or toward your base), hunt workers there, and
      run for home when they meet more strength than their own (×1.0 / ×1.2)
      or after 2.5 minutes. Raids only use vehicles beyond a full wave.

Buildings are placed by searching rings around its Recycler toward the map
centre (Towers at 8 tiles, others at 5), leaving a one-tile gap for driving.
Placement near a target point walks back toward home until a legal spot is
found. The search is done as if the AI were in the bottom-left corner and
then mirrored, so both corners place buildings identically.

**Measured tech timings** (one AI-vs-AI test game on seed 1701):

| Milestone | Normal | Hard |
| --- | --- | --- |
| Recycler II ready | 3:18 | 2:59 |
| First Extractor | 3:36 | 3:32 |
| Advanced Tanks researched | 10:58 | 8:51 |
| Factory II ready | 11:52 | 9:47 |
| First Tank Mk II | 13:29 | 10:58 |

---

## 14. Difficulty levels

| Setting | Easy | Normal | Hard |
| --- | --- | --- | --- |
| Income multiplier | ×0.5 | ×1.0 | ×1.35 |
| First attack at | 10:00 | 5:00 | 3:00 |
| Time between attacks | 4:00 | 2:30 | 1:40 |
| First wave size | 3 | 5 | 6 |
| Wave growth (extra units per minute) | 0.25 | 0.8 | 1.5 |
| Most combat vehicles | 8 | 25 | 40 |
| Army growth limit (units per minute, on top of 3) | 0.7 | 3 | none |
| Most Extractors | 3 | 6 | 7 |
| Upgrades Gun Towers after | never | 15:00 | 10:00 |
| Battle tactics | none (simple waves) | all (section 13) | all but the opening feint, thinking twice as often |
| Holds back early until | — | 10:00, an attack beaten off, or 2 waves at home | 6:00, an attack beaten off, or 1.2 waves at home |
| Sneak raids | — | from 7:00, every 4:00, 3 Scouts | from 4:00, every 2:30, 4 Scouts |
| Combined arms | — | yes, half the Scouts flank | yes, all Scouts flank |
| Feigned retreat (opening feint) | — | 40% of waves | off (the retreat trap instead) |
| Retreat trap | — | yes | yes |
| Army mix adapts to what it has seen | — | half strength | full strength |
| Most Base Silos | 1 | 2 | 3 |
| Most Scavengers | 3 | 6 | 7 |
| Seconds between decisions | 2.5 | 1.0 | 0.5 |
| Artillery allowed after | 20:00 | 4:00 | 2:30 |
| Second Factory | No | Yes | Yes |
| Upgrades its Recycler after | 5:00 | 2:00 | 1:30 |
| Builds a Research Lab after | never | 6:00 | 4:00 |
| Builds a Radar after | never | 8:00 | 6:00 |

**Measured "do nothing" survival** (the player deploys the Recycler and then
does nothing; one test map, seed 5):

| Version | Easy | Normal | Hard |
| --- | --- | --- | --- |
| After the tech tree | about 16 min | about 9 min | about 5 min |
| Big map (early October) | about 17 min | about 13 min | about 8 min |
| October economy retune | about 21 min | about 11 min | about 6 min |
| Tactical opponent (Oct.) | about 21 min | about 9 min | about 6.5 min |

The first attack lands at 10:00 / 5:00 / 3:00.

If the player never deploys at all, the enemy kills the unarmed mobile
Recycler at its first attack.

---

## 15. Controls

### Touch (phones and tablets)

| Action | How |
| --- | --- |
| Select a vehicle | Tap it. Tap the same kind twice quickly to select all of that kind on screen. |
| Order selected vehicles | Tap the ground (move), an enemy (attack), scrap (gather), a geyser (deploy), a damaged building or vehicle (repair, with Repair Drones), or your building (guard it, with Artillery). Use **Guard** for any armed vehicle to protect a building or a vehicle. |
| Box select | Press and hold on the map, then drag. |
| Scroll / zoom | One-finger drag / pinch. |
| Build | Select the Constructor, pick a building, tap where it goes, then press **Build here**. |
| Upgrade / research | Select the building and press its **Upgrade** or research button. |
| Quick buttons (top bar) | **Army ▾** (menu: your battle groups, All combat vehicles; Jump to idle worker / base; Deselect). |
| Pause / Help | **Pause** button (❚❚ on narrow phones). The pause screen has **Resume** and **Help**. |
| Minimap | Tap to move the camera. **Map ▾ / Map ▸** folds it away or brings it back. |

### Mouse and keyboard

| Action | How |
| --- | --- |
| Select | Left-click or drag a box. Double-click selects all of a type. Shift adds. |
| Order | Right-click (the same meanings as tapping, above). |
| Command buttons | `Q` `W` `E` `R` `T` `Y` `U` `I`, in the order the buttons appear |
| Attack-move / Stop | `A` then click / `S` |
| Demolish | `Z` (then `Z` again to confirm) |
| Stance and Hunt | Buttons in the panel for any selection of armed vehicles: **Hunt as pack** / **Hunt solo** (or **Hunt**), and **Aggressive**, **Return fire**, **Stealth**. |
| Unit groups (keyboard) | `Ctrl`+`1`–`9` saves the selection as a group, `1`–`9` selects it (twice to jump to it). A vehicle is in one group at a time; its number shows beside it. |
| Jump to base / selection | `H` / `Space` |
| Idle worker | `X` |
| Scroll | Arrow keys, screen edge, middle-drag, or the minimap |
| Zoom | Mouse wheel |
| Pause / mute / help / cancel | `P` / `M` / `F1` / `Esc` |
| Confirm building placement | `Enter` |

Game speed (×1, ×2, ×4) is chosen on the pause screen.

---

## 16. Screen layout

The aim is the most battlefield and the fewest buttons: everyday orders are
buttons, everything else sits in drop-down menus (`openPop` in `main.js`).
Phones work held upright or sideways.

- **Top bar:** scrap held / capacity, units / 100, your base's health %,
  the enemy base's health % (or `?`), the uplink status (uplink battles),
  then **Army ▾**, **Call-in**, **Deselect**, **Map** (opens and folds the
  minimap), the clock and the ❚❚ pause/menu button. On narrow screens the
  health bars and clock are hidden.
- **Army ▾:** select one of your battle groups (with counts; "No battle
  groups yet" until you make one) or all combat vehicles, or jump to an
  idle worker or your base, or deselect. (Selecting one kind of vehicle
  was removed on 13 November in favour of battle groups.)
- **Call-in:** a drop-down of the call-ins (see "Call-ins").
- **Pause screen (❚❚):** Resume; Save, Load, Help, Full screen; game speed,
  music and volume; Leave battle (campaign) or Quit to menu (pressed twice).
- **Bottom panel:** the selected unit or building's details, plus its
  commands. Any vehicles get **Group ▾** (battle groups, below). Armed vehicles get
  the stance drop-down (shows the current stance: **Aggressive ▾**, **Return
  fire ▾**, **Stealth ▾**), **Orders ▾** (Hunt as pack / solo, Guard, Patrol, Scout as pack /
  solo, Go repair) and **Stop**; deploy buttons appear when they apply.
  Buildings keep their production and upgrade buttons. On phones the details
  shrink to a short summary and the panel takes at most 38% of the height.
- **Minimap:** drops down from the **Map** button, tucked under the top
  bar's right-hand corner (it may hang a little below the bar), and leaves
  nothing on the battlefield when folded away. Shows fog, units, buildings,
  geysers and alerts. Tap it to move the camera. On small screens it starts
  folded; the choice is remembered on that device.
- **Message log:** top-left. Shows the latest messages, or only the latest
  three on a phone.
- **Start screen:** faction cards, then **Battle** (Destroy the Recycler /
  Capture the uplinks) and **Difficulty** as drop-downs, then Start battle,
  Campaign, Load game and **More ▾** (How to play, Full screen, Music, Watch
  AI vs AI).
- **On the map:** health bars appear on damaged or selected things. Under a
  building's health bar, a blue bar shows unit production, an amber bar shows
  upgrade or research progress, and a gold bar shows a tank's fill.
- **Screens:** start screen (faction cards with an animated line-up of each
  faction's vehicles, difficulty, **Start battle**, **How to play**, **Watch
  AI vs AI**; the chosen faction is remembered on that device), How to play
  (mission, factions and their names, vehicles, controls, tips; reachable
  from the start screen or the pause screen), pause, end (Victory / Defeat
  with stats; sides are named by faction).

### Saving

**Save game** and **Load game** are on the pause screen; **Load game** is
also on the start screen. There are four slots: **Autosave** (written every
3 minutes of battle time and whenever the page is hidden, for example when a
phone switches apps) and **Slots 1–3**. Each shows faction, difficulty,
battle time and when it was saved; **Delete** asks twice. A loaded battle
starts **paused**, with the camera and keyboard groups as
they were. **Download this game** saves the battle as a small `.json` file
(about 20–40 KB), and **Load from a file…** loads one back, on any device.

A save is the whole game state (`saveGame` / `loadGame` in `sim.js`): every
object, with links between objects (a vehicle's target, a squad's objective,
route points) kept as references, unit and building definitions by name,
terrain and fog as base64, and the random-number generator's position. So a
loaded battle continues exactly as the original would have (a rules test
plays both on for 3 minutes and compares them). Saves are about 350 KB as
text and are gzip-compressed to about 30–40 KB for storage. On the published
page they go to the page's private per-person store (`data/users/<you>/`,
so they work on your other devices too); anywhere else to this browser's
local storage.

### Campaign

**Campaign** on the start screen starts (or continues) a war for a theater,
**The Cinder Reach**: fifteen battlefields joined into a web (`js/campaign.js`
has the layout and every rule; `js/war.js` draws the war map). You fight as
the faction picked on the start screen, at the difficulty picked there.
Your side starts with the seven western battlefields (home ground:
**Westgate**), the enemy with the eight eastern ones (**Eastgate**), and two
battles are already under way: your side attacking The Crucible, the enemy
attacking Old Foundry.

**Paper battles.** Battles you're not in are fought on paper, one swing per
**war report**. Each battle has a front (0–100%, how much is going your
way); each report it moves by `12 × (A − E) / (A + E)`, plus a difficulty
nudge (Easy +1.5, Normal 0, Hard −0.5), plus a random swing of up to ±24,
where A and E are 1 + each side's **support** there. At 100% the
battlefield is yours; at 0% it's theirs. Each report each side may also
start a new offensive against an enemy battlefield **next to one it holds**
(the attacker starts at 45%): your side runs up to 2 at once; the enemy 1
(Easy), 2 (Normal) or 3 (Hard), more eagerly on harder levels. Left alone,
Easy slowly drifts your way, Normal holds even, and Hard slowly pushes back.
Your battles are what really moves the front.

**War pace** (change it any time on the war map): Fast (a report every 10
minutes), Normal (30 minutes), Slow (2 hours), Very slow (8 hours), or Hold
(the war only moves one report each time you finish a battle). Reports run
on real time, including while the game is closed, but **at most 12** come
in while you're away, so the war is never decided without you.

**Support.** A side's support on a battlefield is how many of its
neighbours that side holds, plus one for the side that holds the
battlefield itself (up to 4). Each level adds vehicles at the start of a
battle there: level 1 a Tank and a Scavenger, level 2 two Hornets, level 3 a
Tank and an Artillery, level 4 a Tank and a Sentry. The war map shows both
sides' start before you commit.

**Your battles.** Tap a battlefield on the war map:

- **Attack** (an enemy battlefield next to one your side holds, with no
  battle on it): a fresh battle you lead from the first minute. Only
  neighbouring battlefields can be attacked; anything deeper is refused.
- **Take command** (any battle your side is fighting, attacking or
  defending): the two AI commanders play the battle on for 2½–6 minutes
  ("Dropping in", longer the longer it's been going, and the side that's
  ahead on paper gets up to two extra support levels), then the allied base
  and army are yours.
- **Reinforce** (same battles): after the drop-in, you land between the
  allied base and the middle of the map with a strike force (2 Tanks, 2
  Hornets, a Scout, plus one more vehicle per support level), marked with
  gold chevrons. The allied commander keeps running the base and its own
  army, never touches yours, and sends you every third fighting vehicle it
  builds. The top bar hides the allied scrap and workers.

Each battlefield always has the same map (its own map seed); the fight
itself is different each time. Win and the battlefield is yours; lose and
it's theirs. **Leave battle** on the pause screen puts the battle back on
paper, with the front set to your side's share of the fighting strength on
the field when you left. A campaign battle has one save, kept with the
campaign (slot `warbattle`, autosaved as usual); if you close the page
mid-battle, the war map offers **Return to the battle** or **Leave it to the
allied commander**. The campaign itself is saved as slot `campaign`.

Hold all fifteen battlefields to win the theater; lose all fifteen and the
war is lost. **New campaign** (pressed twice) starts over.

### Campaign battlefields: bases and landings

In a campaign battle the side **holding** the battlefield already has a
base there, in its corner; the other side **lands** (`establishBase`,
`landingZones` and `landAt` in `campaign.js`).

**The holder's base** is built to a **fortification level** of 1–4:
`1 + floor(support / 3)`, +1 on home ground (Westgate, Eastgate), +1 if
held for 6 war reports or more (`heldSince` records when each battlefield
last changed hands). Each level adds to the ones below:

| Level | Extractors | Gun Towers | Base Silos | Scavengers | Garrison | Dug-in Sentries | Also |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 1 | 1 | 0 | 3 | 2 | 0 | Recycler, Factory, Constructor |
| 2 | 2 (one an outpost toward the middle of the map) | 2 | 1 | 4 | 4 | 1 | |
| 3 | 2 | 3 | 1 | 5 | 6 | 1 | Recycler II, Repair Pad |
| 4 | 3 | 4 | 2 | 6 | 9 | 2 | Research Lab |

The garrison is drawn in order from Tank, Tank, Scout, Hornet, Hornet,
Tank, Artillery, Tank, Hornet, and stands 220 px in front of the base; the
first tower goes there, the others at the outposts. It starts with
150 + 50 × level scrap, and its **first attack wave waits until 8:00**
(`DEFENDER_FIRST_WAVE`); it still defends, and strikes back after beating
an attack off. Its support bonus counts two levels fewer than usual
(its support already shows in the fortification).

**Landing zones** are always on the **far half** of the map from the
holder's base (nearer the opposite corner than their Recycler, and at least
55% of the way across):

- **Unclaimed geyser:** beside the free geyser on the far half nearest to
  62% of the way across from their base (geysers with loose scrap within 900
  px count as 500 px nearer that mark), on the side away from their base. (A
  first version used the free geyser nearest the far corner; campaign
  battles then ran 12–60 minutes, as long as a normal battle.)
- **Liberate a geyser:** just across the halfway line from the holder's
  outpost Extractor (from level 2 their outpost stands 32–50% of the way
  across, on their half), at least 600 px from any of their buildings:
  destroy it and deploy on its geyser.
- (**Far flank:** a second unclaimed geyser on the far half, when there's
  no outpost to liberate.)

Leading an attack, you choose: the **Landing zone** screen shows the
battlefield with free geysers (gold rings), uplinks (◆), what's known of
their base (their Recycler, outlined, and Extractors: the attacker always
knows where these are) and the zones A and B with their distance from the
enemy Recycler. An AI attacker always takes the first zone.

**The landing:** the Recycler on wheels (holding the usual 300 scrap), 2
Scavengers, a Constructor, a landing force of 2 Tanks, 2 Hornets and 2
Scouts, plus the support bonus, set out in rows facing the enemy; **4
supply crates** of 250 scrap each just behind, so the Scavengers have work
straight away; and **two extra call-ins** (three in all) as support for the
landing. An AI lander's first wave waits until 7:00
(`LANDER_FIRST_WAVE`).

**Pace:** campaign battles run economy, production, construction,
upgrades and research **1.5× faster** (`CAMPAIGN_TEMPO`), aiming at
10–15 minute battles. With far-half landings, hit-and-miss shooting and
shields (8 November 2026), twelve AI-vs-AI battles (seeds 1–3, the same four
battlefields) lasted **8–19.5 minutes** (uplink battles 8–19.5, the others
13.5–19.5); the holder won 10 of 12. (At 1.8× the destroy-the-Recycler
battles stalled to 50–60 minutes: both sides just built more.) Earlier
figures, before those changes: Twenty AI-vs-AI battles (seeds 1–5, four
battlefields: The Crucible, Old Foundry, Broken Spire, Gallows Pass, all at
base level 2) lasted **8–13.6 minutes**. The holder won **19 of 20** (all
ten destroy-the-Recycler battles, nine of ten uplink battles): the AI
attacker spends its army against the defences piecemeal. An established
base is meant to be hard to crack; a human attacker has the landing
zone choice, three call-ins and better judgement. **Open question:** if
that proves too hard in play, the next levers are a smaller garrison
(`FORT.garrisonSize`) or a later first wave (`DEFENDER_FIRST_WAVE`).

Take command and Reinforce work as before: the battle (base and landing)
is played on by the two AI commanders first.

### Uplinks

Capture-and-hold battles (on the campaign map: Rustwater, Gallows Pass, The
Crucible, Black Mire and Shard Basin, marked ◆; in a single battle, choose
**Capture the uplinks** on the start screen) have three **uplinks**: the
middle of the map, and two mirror-image points either side of it, across
the line between the two corners, 30% of the map's height out
(`placeUplinks` in `sim.js`).

- **Capturing:** combat vehicles within 130 px of an uplink capture it: 15
  seconds for one vehicle, faster with more (up to three times). With both
  sides there it's **contested** and nothing changes. An uplink held by the
  other side has to be brought back to neutral first.
- **Winning:** hold **two at once for 3 minutes** (`UPLINK_WIN`). Holding
  only counts once the uplinks come **online at 5:00** (`UPLINK_ONLINE`), so a
  side that has just landed can get going. Destroying the enemy Recycler
  still wins too.
- **Call-ins:** each uplink held earns a call-in every 2 minutes.
- Shown on the map as a mast in a dashed circle in the holder's colour (gold
  when contested) with a ring for capture progress; on the minimap as
  diamonds; in the top bar as three diamonds and the countdown ("online
  in", "win in", "loss in").
- **The computer opponent** puts up to three vehicles (not Artillery) on
  duty at each uplink, nearest first, keeping at least two for its usual
  tactics; if you hold two, everything it has goes to retake the nearest.

### Call-ins

Every side starts each battle with **one call-in**; on uplink battles each
uplink held earns another every 2 minutes (at most 5 in hand). The
**Call-in** button in the top bar (gold when one is ready) opens the menu:

| Call-in | What it does |
| --- | --- |
| Supply drop | 300 scrap, dropped beside your Recycler. What doesn't fit in storage is left there as a pile to collect. (Not when reinforcing an allied commander.) |
| Reinforcements | 2 Tanks and 2 Hornets, dropped where you tap, on open ground you have explored. Reinforcing an allied commander, they're yours (gold markers). |

A pod falls on a beam of light and lands 4 seconds later. The computer
opponent uses its call-ins too: reinforcements on open ground nearest its
rally point after 2:00 (at most one a minute), or a supply drop when its
bank is nearly empty. (A first version aimed them at the rally point
itself, which is often rock, so they were always refused; in 30 AI-vs-AI
games that left team 2 winning 20 to 10, against 17 to 14 once fixed.
Uplink battles: 13 to 11 over 24 games, 8–29 minutes, median about 15.)

### Full screen and installing

**Full screen** (pause screen, or More ▾ on the start screen) uses the
browser's full-screen mode. Inside claude.ai's artifact viewer, and on
iPhones, that usually isn't allowed: then a message explains how to get the
whole screen instead. The game is also **installable**
(`manifest.webmanifest`, `icon.svg`, `icon-192.png`, `icon-512.png`,
`icon-180.png` for iPhones): opened from its own web page, "Add to Home
Screen" (or "Install app") makes a home-screen icon that opens the game full
screen, in either orientation. `STANDALONE_URL` in `config.js` is the
address of that page: **https://rhodneylama.github.io/Main/**, served by
GitHub Pages from the `gh-pages` branch, which holds a copy of the game
files (`index.html`, `js/`, the manifest and icons). Inside claude.ai,
**More ▾ → Open on its own page** opens it. Saves there are kept in that
browser, separate from the ones on claude.ai (download a save to move it).
To update it, copy those files from `rts-game/` onto the `gh-pages` branch.

### Music

Composed live by `js/music.js` with Web Audio (no audio files): a four-bar
loop in A minor (Am, F, C, G) at 104 beats a minute, in five layers that
fade with the action. The start screen plays pads and a slow arpeggio. In
battle a bass pulse and hi-hats join, and as fighting heats up (up to 6
enemy fighters your side can see within 650 px of your vehicles or
buildings, checked twice a second) the arpeggio, busier hi-hats and kick and
snare come in, and fade out slowly after. Scrapline sounds industrial (saw
and square waves); the Kethra Concord glassy (sine and triangle waves, more
echo, a flattened second in the arpeggio). It dips while paused, and ends
with a short rising (victory) or falling (defeat) phrase. **Music: On/Off**
on the start and pause screens, a volume slider on the pause screen, both
remembered on that device; `M` silences sound effects and music together.

---

## 17. Art: how things are drawn, and sprite sizes

Every unit and building is drawn from the **unit design sheet**,
`js/sprites.js` (brief: `UNIT_SPRITES.md`). It draws with vector shapes on
the canvas, so there are **no image files** and everything stays sharp at any
zoom. Hulls are neutral steel; only the team panels change colour (Blue
`#4aa3ff`, Red `#ff5a4a`). `js/render.js` calls `UnitSprites.drawSprite` for
each vehicle and building, and keeps the health bars, selection rings,
progress bars, fog and minimap dots itself.

### What the sprites show

| Thing | On screen |
| --- | --- |
| Tank, Artillery, Gun Tower | Turret turns on its own, recoils and flashes when firing |
| Artillery | Four stabiliser legs fold out when it parks to fire, and fold away before it drives |
| Mk II vehicles, Tier II workers, upgraded buildings | Gold chevrons; plus side skirts (Tank Mk II), fins (Scout Mk II), clamps (Scavenger II) |
| Radar | Dish spins |
| Extractor | Pump head spins, centre glows |
| Recycler (deployed) | Centre drum turns. **No visible gun barrel** (see below) |
| Research Lab | Dome glows and pulses while researching |
| Repair Pad | Hazard stripes; green cross pulses |
| Factory | Bay lights blink |
| Anything under half health | Scorch marks, rising smoke, sparks |
| Vehicle destroyed | Explosion, then a burnt-out wreck |
| Building destroyed | Explosion, then a crater |
| Building under construction | Faded sprite that firms up as it is built, dashed outline |

**Recycler gun decision:** the sheet's Recycler has no turret. The Recycler
**keeps its defence gun** (210 range, 24 damage) and fires it from the centre
drum without a visible barrel, so bases are no easier to rush. To remove the
gun instead, delete the `weapon` line from the Recycler in `config.js`.

### Sizes on the map (at normal zoom)

A tile is 32 × 32 pixels. The camera zooms from 0.45× to 1.8×, and phones
start zoomed out (about 0.55×).

| Building | Tiles | Pixels |
| --- | --- | --- |
| Recycler, Factory, Repair Pad | 3 × 3 | 96 × 96 |
| Extractor, Base Silo, Gun Tower (and its upgrades), Research Lab, Radar | 2 × 2 | 64 × 64 |

| Vehicle | Body diameter | Notes |
| --- | --- | --- |
| Recycler (mobile) | 44 px | |
| Tank / Tank Mk II | 30 px | Barrel reaches about 22 px from the centre |
| Artillery / Artillery Mk II | 30 px | Long barrel reaches about 36 px from the centre |
| Scavenger / Scavenger II, Constructor / Constructor II | 26 px | |
| Scout / Scout Mk II | 22 px | |

### Guidance for sprite artists

To change a design, edit the shape data in `js/sprites.js`. If you ever switch
to image files instead:

- Draw at **4×** these sizes (for example about 128 px for a Tank, 384 px
  for a 3×3 building), so they stay crisp when zoomed in and on sharp phone
  screens.
- Top-down view, **facing right**. Angle 0 in the code means pointing right,
  and sprites are rotated from there.
- Separate **turret layers** for Tank, Artillery, Gun Tower and Recycler:
  their guns turn independently of the body.
- Leave **team-colour areas**, as a separate layer or in a neutral colour the
  game can tint.
- Transparent PNG backgrounds.
- Current visual markers to keep: gold chevrons for Mk II vehicles and
  upgraded buildings; the Repair Pad's hazard
  stripes and green cross; the radar dish's rotation.

---

## 18. Derived numbers (for balancing)

**Damage per second (DPS)** is damage divided by the time between shots.
**Time to kill** is the target's HP divided by the attacker's DPS, ignoring
travel and aiming.

| Attacker | DPS vs units | DPS vs buildings | DPS per 100 scrap | HP per 100 scrap |
| --- | --- | --- | --- | --- |
| Scout | 22.9 | 11.4 | 45.7 | 280 |
| Scout Mk II | 28.6 | 14.3 | 38.1 | 261 |
| Tank | 28.3 | 28.3 | 28.3 | 400 |
| Tank Mk II | 36.7 | 36.7 | 24.4 | 373 |
| Artillery | 17.1 (more with splash) | 27.4 | 12.2 | 143 |
| Artillery Mk II | 22.3 (more with splash) | 35.7 | 10.6 | 133 |
| Recycler gun | 30.0 | 30.0 | — | — |
| Gun Tower | 24.4 | 24.4 | 22.2 | 909 |

Mk II vehicles are stronger per unit but slightly less efficient per scrap.
Their value is in fewer, tougher, faster units (useful under the 50-unit
cap) rather than raw cost efficiency.

**One-on-one:** a Tank Mk II kills a Tank in about 11 s; a Tank needs about
20 s to kill a Tank Mk II.

**Killing a Recycler:** 4,000 HP (Recycler) or 5,000 HP (Recycler II).
- 5 Tanks: about 28 s / 35 s.
- 5 Tank Mk IIs: about 22 s / 27 s.
- 5 Artillery: about 29 s / 36 s.
- 10 Scouts: about 35 s / 44 s.

**Repair:** a Repair Pad restores a Tank Mk II from 100 to full (560) in
about 15 s. A Repair Drone repairs a Base Silo from 500 to 1,100 in 20 s.

**Travel:** the two starting positions are about 6,350 pixels apart in a
straight line (was 2,900); real routes are longer. These are straight-line
times.

| Unit | Time to cross from base to base |
| --- | --- |
| Scout Mk II | about 54 s |
| Scout | about 65 s |
| Tank Mk II | about 132 s |
| Scavenger / Constructor (either tier) | about 148 s |
| Tank | about 159 s |
| Artillery Mk II | about 167 s |
| Artillery | about 198 s |
| Mobile Recycler | about 212 s |

**Economy:**

- An Extractor (44.9 a minute, straight into storage) pays back the Scavenger
  II (80) that became it in about 2 minutes.
- A Base Silo (250 for +300 storage) is the cheapest way to raise the cap.
- The full tech path costs 250 (Recycler II) + 200 (Lab) + 200 (research) +
  200 (Factory II) = 850 scrap before the first Tank Mk II, plus its 150.
- The Recycler's trickle of 2.1 a minute is symbolic: 126 scrap per hour.
- Salvage: a destroyed Tank leaves 30; a demolished Factory leaves 75.

---

## 19. How the code is organised

Plain HTML and JavaScript with no build step: open `index.html` to play.

| File | Contents |
| --- | --- |
| `index.html` | Page layout, styles (including phone layouts), title, help and end screens |
| `js/config.js` | **All balance numbers:** units, buildings, upgrades, research, difficulty |
| `js/map.js` | Random mirrored map generation, geysers, scrap fields; route-finding (A*) |
| `js/sim.js` | The rules: commands, movement, combat, economy, storage, deploying, upgrades, research, radar, repair pads, demolishing, vision, victory |
| `js/ai.js` | The computer opponent |
| `js/sprites.js` | The unit design sheet: vector drawings of every vehicle and building, their animations, damage smoke, explosions, wrecks and craters |
| `js/render.js` | Drawing the map, fog, minimap, bars and effects; calls `sprites.js` for units and buildings. The ground is painted in chunks as they scroll into view (see below). |
| `js/main.js` | Mouse, touch and keyboard input; panels and buttons; minimap toggle; sound effects; the game loop |
| `js/music.js` | The soundtrack, composed live with Web Audio (see section 16, "Music") |
| `js/campaign.js` | The campaign's rules: the theater, war reports, support, starting bonuses, battle results (section 16, "Campaign") |
| `js/war.js` | The war map screen and starting campaign battles (drop-in, Take command, Reinforce) |
| `js/saves.js` | Where saved games are kept: the published page's private per-person store, or this browser (see section 16, "Saving") |
| `tests/rules.js` | The rules tests. Run `node rts-game/tests/rules.js` from the repository folder; it prints PASS or FAIL per check (260 checks). |

Other documents in the folder: `README.md` (how to play, controls, unit
tables), `ROADMAP.md` (planned stages), `ECONOMY_TEST_REPORT.md` (the October
economy retune: what was tested, results and recommendations), and this file.
Balance-testing tools are in `tests/balance/` (see that report, section 13).

### Design principles already built in

- **Neighbours, not everyone.** Every tick the vehicles are sorted into a
  grid of 64-pixel cells (`buildUnitGrid` in `sim.js`). Keeping apart,
  steering round each other and choosing targets only look at nearby cells,
  so a battle of 200 vehicles costs about 80 ms per second of play on a
  desktop (it was about 200 ms before the grid).

- **Every action is a command.** The player and the AI change the game
  only through `issueCommand(game, team, command)`. This is what makes
  online multiplayer possible later: players would exchange commands
  rather than the whole game state. Commands include move, attack, harvest,
  deploy, build, repair, produce, cancel, rally, demolish, upgrade, research,
  scout, patrol, guard, gorepair, recycle and upgrade (with an `option` for Gun Towers).
- **Deterministic simulation.** All randomness in the rules uses a seeded
  generator (`makeRng`), including the per-tick shuffle of update order. The
  same seed and the same commands give the same game.
- **Fixed-rate simulation.** Rules run at exactly 30 ticks per second,
  independent of screen frame rate.
- **Mirror fairness.** Route-finding and group arrival spots always compute
  from one half of the map and mirror the result, so mirrored situations
  get mirrored outcomes.
- **Ground drawn in chunks.** A single picture of the whole 5,824 × 4,384
  map would be about 25 million pixels, over the roughly 16.7 million a
  phone browser allows for one image. So the ground is painted in 16 × 16
  tile chunks (512 px) as they come into view, at most 2 per frame; at most
  48 are kept and the ones off screen longest are dropped. Until a chunk is
  ready, a blurred one-pixel-per-tile map shows instead. Each tile has its
  own random numbers, so a chunk always repaints identically. Explosion
  scorch marks are remembered (up to 3,000) and repainted onto chunks.
- **Unit families.** Upgraded units name their basic kind
  (`base: 'tank'`), so orders, menus and the AI treat a Tank Mk II as a
  tank. Adding a Mk III later would follow the same pattern.

---

## 20. What has been tested, and how

Automated tests were run throughout development. The **rules tests** are now
in the repository (`tests/rules.js`, run with `node rts-game/tests/rules.js`);
the other scripts were temporary, and their methods are listed so they can be
rebuilt.

| Test type | Method | What it checks |
| --- | --- | --- |
| **Rules tests** (`tests/rules.js`, 260 checks) | Run the simulation without graphics (Node.js), set up a situation, and check the result. | **Map** (10 seeds): size, corners, point symmetry, rock edge, 20 geysers, 20-tile spacing, 10 per half, mirrored geysers and scrap, 36 fields, everything reachable. **Route-finding:** a cross-map route exists and takes under 15 ms. Deploying; storage and its cap; Base Silo; Recycler income; **Extractor pays about 44.9 a minute straight into the total, holds up to 120 while storage is full and lets it flow in when there is room**; no Transports or Extractor Silos; basic Scavengers can't deploy; Recycler II; Scavenger II deploys; research; tower fire; demolish refund; pad walkability; every vehicle kind repaired on the pad; workers wait on the pad; **repaired units leave the pad, to its waypoint if set**; Recycle; artillery stabilisers; **production queue** (no upfront cost, waits for scrap, counts past 5, cancel by type refunds only what was paid); **Guard** (a building, a unit, follows it, fights what hit it); **Gun Tower upgrades** (Artillery and Heavy, cost, new weapon, only one upgrade); **Artillery spotting** (doesn't fire at what its side can't see; fires out to its full range once a friendly vehicle spots the target); **Hornet and Sentry** (Factory builds them; the Hornet sits between a Scout and a Tank on cost, armour and speed and fires rockets; a packed-up Sentry never fires; dug in it lowers its legs, then fires a rapid stream, and never moves or chases; a move order packs it up); **Factions** (each side gets its chosen faction, everything it owns carries it, names and messages in its words, same numbers for both, Scrapline by default); **Orders** (Aggressive by default: an enemy beside the route is attacked, then they carry on to where they were sent; Stealth holds fire and arrives sooner; Return fire shoots in passing and keeps going; Hunt as a pack destroys a known enemy building across the map and keeps together; Hunt with nothing known goes searching; a guard goes after whoever attacks what it guards, even out of its range, then returns to its post; an idle vehicle helps a friend under fire nearby; a group attacking one target fans out in an arc; 100 units a side; 200 vehicles fighting take well under a second per battle second); **Saving** (a battle saves and loads; a loaded battle plays on exactly as the original for 3 minutes; a non-save is refused); **Campaign** (fifteen battlefields all joined up; each side starts with its half and two battles under way; only neighbouring enemy battlefields can be attacked; more neighbours held means more starting vehicles, and they appear in the battle; each battlefield keeps its own map; war reports come in on time at the chosen pace, at most 12 while away, none on Hold; on Normal the AI commanders alone don't decide the war in 60 reports; winning takes the battlefield; leaving puts it back on paper from how it stood; Reinforce: the allied commander never moves your strike force and sends you some of what it builds); **Uplinks and call-ins** (three uplinks on open ground, the middle in the middle, the sides mirrored; one vehicle captures in about 15 s, three three times as fast; contested means no change; holding two counts only once online; hold two for 3 minutes to win; uplinks earn call-ins; everyone starts with one call-in; the computer opponent uses its call-ins; supply drop lands with 300 scrap; none left, nothing called; reinforcements land where chosen, only on explored ground); **Campaign battlefields** (the holder starts with a base; more support and time held means more built up; two landing zones clear of the defences, one to liberate from level 2; you land where you chose with a strike force, three call-ins, supply crates and knowledge of their Recycler; campaign battles run faster; some battlefields are capture-and-hold; landing zones always on the far half of the map); **Hit and miss** (less likely to hit a fast mover, at long range, or on the move; buildings always hit; in a fight some shots miss; vehicles keep moving while they fire); **Shields** (no field without a Generator; with one it boots after its reboot time; a powered projector burns 6 scrap a minute; fire from the front is stopped by the field, from behind it gets through; shot down it collapses and the projector is open, then reboots after 13.5 s partly charged; one Generator powers four; no scrap, no shields); **Radar and Forcefield Tech** (a Radar builds anywhere explored and lets you build around it; pings every 30 s, Radar II every 15 s, Radar III constantly; upgrades cost 250 then 500, and stop at III; Shield Projectors need Forcefield Tech and cost 180); **Veterans and armour** (two kills make a Veteran, five an Elite with more health; veterans hit much more often even on the move; side hits do 25% more, rear 50% more); **Repair Drones, Fight then repair, the Juggernaut** (tuning: Extractor income, shield strength and reboot, Artillery reload but not the tower's; a drone on Auto repair fixes a vehicle before a building, then both; a Constructor can't repair; Fight then repair goes to the pad at yellow and comes back; the Juggernaut's stats, slower than a Tank; its Mk II with +40% damage on both guns; it fires at two targets at once); **Drone Follow and the ruined city** (a drone on Follow stays with its vehicle and repairs it, and goes back to Auto repair when it is lost; the city is mirrored, everything can be driven to, a canal with bridges crosses it, building room is scarce, nothing can be built on a street, and there is a route between the bases); **Fixed guns, Tidal Flats, the Armory** (a tower and a dug-in Sentry hit a moving target more often; Tidal Flats is mirrored, reachable at low tide and joined by causeways at high tide, nothing builds on the sand, the tide floods and drains on time, a vehicle caught on the sand is swamped and washed ashore, fresh scrap washes up; the Armory researches eight weapons, a weapon must be researched before it's fitted, new Tanks get the Railgun while older ones keep the cannon, weapons scale with the vehicle, Sabot hits heavy armour harder, a Flamethrower burns what's around its target, a Shock Emitter slows, a Rocket Battery fires three, saved games keep weapons and loadouts); **Loadouts per Factory, Extractor II, radar reach** (each Factory keeps its own loadout and builds with it; Extractor II pumps 40% faster with more health; each Radar upgrade reaches much farther); **Commanders** (need Field Command; a battle group's vehicle takes command of it; 10 vehicles and 2 commanders at most; the command keeps the group's number; taking back command; the group aims better; Guard our Extractors posts guards and keeps the rest busy; direct orders don't reach a delegated group; Attack moves the group out; the most experienced takes over when the commander falls; saved games keep commanders); **Plasma and Shield Projector II**; **Wall sections** (Heavy Constructor from a Recycler II only and only for walls; a section is a Gun Tower's size and costs 75, with a corner piece; old walls no longer built; sections are built one by one and Resume walls finishes them; a new section snaps flush; vehicles drive out through a gap; an armed enemy breaks into a walled-in spot; HE, Bunker Buster and artillery hurt walls more, Plasma half; a Gun Tower on a section reaches 15% further, upgrades as usual and falls with it; a Shield Projector on a section works and upgrades; walls stop direct fire both ways, artillery arcs over; saves keep walls); **Computer opponents build walls** (a Fortress walls its front with bastions guarding the gap; a Raider walls its Extractors). |
| **AI duels** (`tests/balance/duels.sh`) | The current opponent plays an earlier version of itself (`tests/balance/ai_previous.js`, the first one; `ai_v2.js` with `OPP=v2`, the 18 October one) on many seeds, 4 games at a time, up to 60 minutes each. With `BOTHOLD=1` both sides use the previous version, giving the baseline for the same seeds. | Whether a change to the opponent actually makes it stronger. Each tactic was tried alone, then in combinations; see the results below. |
| **AI-vs-AI batches** | Run 30 to 120 full games between two computer players on different seeds. | Games end, typical length, and **fairness** by team and by corner. |
| **AI tech progression** | Log when the AI reaches each milestone at each difficulty. | The AI actually upgrades, researches and fields Mk II units. |
| **"Do nothing" survival** | The player deploys and then does nothing, at each difficulty. | Difficulty pacing: when the first attack lands and how long a passive player lasts. |
| **Mirrored duels** | Identical groups placed in mirror-image positions fight 100 to 300 times. | Whether combat or movement favours one side or location. |
| **Mirror determinism trace** | Same as a duel with randomness removed, comparing both sides every tick. | Finds the exact moment and cause of any asymmetry. |
| **Economy comparison** | Average each side's scrap, units and build times minute by minute over 20+ games. | Which phase of the game an imbalance comes from. |
| **Browser tests** | Automated Chromium, desktop and simulated iPhone (portrait and landscape), with real taps, drags and pinches. | Every button and gesture works, no script errors, and layout doesn't hide important things. Includes upgrade and research buttons, Go repair, the Army menu and the minimap toggle. |
| **Performance** | Measure simulation time per game-second in a long AI-vs-AI game; on the big map also frame times while sweeping the camera across the whole map, on a desktop and on a phone-sized screen with the processor slowed 4×. | About 35 ms of work per second of play in big battles on a desktop. Big map, 10 minutes into an AI game: rules about 4 ms per second of play (12 ms on the slowed phone); a frame with the ground already painted about 0.2 ms to draw (1 ms on the slowed phone); 95% of frames under 13 ms while sweeping at extreme speed (52 ms on the slowed phone); the minimap about 0.1 ms. |

### AI duel results (18 October 2026)

The new opponent (team 1) against the previous one (team 2), same seeds, up
to 60 minutes a game. The baseline is the previous opponent on both sides,
which shows how often team 1 wins on those seeds by luck of the map.

| Difficulty | Games | New opponent wins | Baseline team 1 wins | Gain |
| --- | --- | --- | --- | --- |
| Hard | 64 (seeds 1–64) | **38** (26 lost) | 29 (31 lost, 4 unfinished) | +9 |
| Normal | 32 (seeds 1–32) | **20** (11 lost, 1 unfinished) | 12 (17 lost, 3 unfinished) | +8 |

Tactics tried one at a time on Hard (seeds 1–16, baseline 5 wins): flank 8,
focus fire 8, retreat 7, all-in 7, feint 6, raids 5, counter-attack 5,
repair trips 3. Holding back early and then striking together gave the
biggest single gain (20 of 32 against a baseline of 15). Repair trips stay
off for the opponent.

### AI duel results: combined arms (19 October 2026)

The combined-arms opponent (team 1) against the 18 October opponent
(`ai_v2.js`, team 2) on Hard, same seeds. The baseline is the 18 October
opponent on both sides.

| Seeds | Combined-arms opponent wins | Baseline team 1 wins |
| --- | --- | --- |
| 1–64 | **33** (31 lost) | 29 |
| 65–128 | **34** (30 lost) | 24 |
| All 128 | **67** | 53 (+14) |
| Normal, 1–32 | **18** (14 lost) | 15 |

Against the first opponent (`ai_previous.js`) on Hard, seeds 1–64, it wins
35 (the 18 October one won 38 there; the difference is within chance).

What was tried on the way (Hard, 32 seeds unless noted, baseline 15):

| Variant | Wins | Kept? |
| --- | --- | --- |
| First adaptive mix (shift toward Artillery and Scouts by what was seen) | 3 of 16 (baseline 7) | No: fielded far fewer vehicles |
| Conservative adaptive mix | 7 of 16 (baseline 7) | Yes |
| Combined-arms assault, gathering out of range first | 13 to 15 | No: the wait cost more than it gained |
| Combined-arms assault, straight in | 16 | Yes |
| Fire by role | 15 | Yes |
| Damaged vehicles back out of fights; Artillery backs away | 11 | No |
| Two more Scouts; one more geyser; attacking Extractors first | 14 to 15 | No |
| Retreat at 35% or 70% strength; smaller counter-attacks; always flank; more raids | 14 to 15 | No |
| Hold for 1.6 waves | 17, then 12 on seeds 33–64 | No |
| **No opening feint** | **19, then 16 on seeds 33–64** (baseline 14) | **Yes, on Hard** |
| Retreat trap | 34 of 64 (baseline 29) | Yes |

### AI duel results: Hornets and Sentries (19 October 2026)

Against the 18 October opponent, Hard seeds 1–64 (it won 33 there before
the new vehicles; the baseline is 29):

| How the opponent used the new vehicles | Wins |
| --- | --- |
| Hornets, plus Sentries guarding outposts | 27 |
| Hornets only | 30 |
| Sentries guarding outposts only | 23 |
| Hornets, research only what it builds | 29 |
| **Hornets, plus one Sentry per four Tanks in the army** | **31** (30 on seeds 65–128, baseline 24) |
| One Hornet per three Scouts, one Sentry per six Tanks | 29 |
| Neither (current code) | 33 |

Using the new vehicles costs the opponent a little strength (Tanks give the
most fighting strength for the scrap), but the shipped mix still beats the
18 October opponent: **61 of 128** against a baseline of 53. On Normal,
bringing them in at 5–10 minutes lost (12 of 32, baseline 15); from 15:00
it wins **17** (the opponent without them won 18).

### AI duel results: the bigger map (20 October 2026)

Against the 18 October opponent on the 223 × 168 map. Baselines (that
opponent on both sides): Hard seeds 1–32 15, seeds 33–64 18; Normal 1–32 17.

| Variant | Wins |
| --- | --- |
| Hard, as first shipped (one tower per two Extractors, 2 Sentries from 7:00) | 13 of 32 (25 of 64) |
| Hard, one tower per Extractor (as before) | 8 of 32 |
| Hard, one per two, no Sentries | 17 of 32, then **20** on seeds 33–64 |
| Hard, one per two, no Hornets | 16 of 32 |
| Hard, one per Extractor, no Sentries or Hornets | 9 of 32 |
| **Hard, one per three, 1 Sentry from 15:00 (shipped)** | **19** on seeds 33–64 (baseline 18) |
| Normal, one per two, 1 Sentry from 15:00 | 14 of 32 |
| **Normal, one per three (shipped)** | **22** of 32 (baseline 17) |

On the bigger map, with more Extractors, a Gun Tower for each one sank too
much scrap into towers.

### AI duel results: unit intelligence (1 November 2026)

The neighbour grid, fanning out round a target and falling in behind
friends apply to both sides. Normal, seeds 33 to 64, current opponent
against the October 18 one:

| Version | Current wins | Previous wins | Unfinished |
| --- | --- | --- | --- |
| Before (20 October) | 22 | | |
| All new rules for everyone | 16 | 14 | 2 |
| Same, old fanning-out | 15 | 11 | 6 |
| **Shipped:** the opponent keeps the old rules for attacking unseen buildings and for staying put after an attack-move fight | **20** | 8 | 4 |

Finished games averaged 29.7 minutes.

### Bugs these tests have caught (for reference)

- **Combat:** gun towers never reloaded; building guns were outranged by
  tanks.
- **Economy:** the starting Scavengers idled.
- **Movement:** group moves to one point made units jostle forever (the
  Hard AI stalled).
- **AI:** it never finished research, because it spent everything on its
  army.
- **Phone layout:** the start geyser was hidden behind buttons, and a long
  build list pushed the quick buttons over the map in portrait.
- **Buttons:** the build queue's cancel buttons broke at the unit limit. The
  Constructor's queue count showed program text ("function Object()…"),
  the same built-in-name clash as the sprite bug; counts now use a clean
  lookup table.
- **Side bias**, from several sources: update order, route tie-breaking,
  formation tie-breaking, a non-mirrored map clearing, and decision timing.
- **Big map:** a cross-map route took 55 ms (route smoothing re-checked long
  sight-lines); now about 5 ms.
- **Kethra names:** an early version of the name lookup showed the
  Constructor's queue count as program text; all lookups keyed by names now
  use clean tables.
- **Repair Pad:** a vehicle destroyed (or recycled) while parked on the pad
  could be healed back to life in the same tick. Fixed.
- **AI duels:** the first version of the cunning opponent lost badly to the
  old one (1 win to 13 on Hard). Causes: it would not start a new wave while
  one squad was out; stragglers were sent home with plain moves and looped
  between home and the front; early retreats threw away fights; raids
  stripped the base. Rebuilt on top of the old wave logic, one tactic at a
  time, keeping only what won in paired duels.
- **Traffic:** Scavengers queued behind each other at fields; light
  steering around units ahead and softer pushing between workers gave about
  9% more income with 6 Scavengers.

---

## 21. Known problems and open questions

### Problems

1. **Corner advantage (unsolved).** Before the tech tree, whoever started in
   the **top-right corner won about 75%** of AI-vs-AI games (36 to 11 over
   60 games). The map, the bases and the route-finding are verified mirror
   images, so the cause is unknown. The workaround is random corners each
   game, which makes the teams even on average. In a small batch after the
   tech tree was added (30 games), the corners came out even (9 to 9), so
   the effect may have shrunk, but this needs a larger test.
2. **Stalemates.** Since the tech tree was added, about **2 in 5** AI-vs-AI
   games reach 30 minutes without a winner (before, about 1 in 5), because
   bases can now repair and upgrade and units are slow. It is unknown
   whether human games feel too long.
   **On the 182 × 137 map, games are much longer.** In 8 AI-vs-AI games
   (Normal, seeds 1 to 8) with a 90-minute limit: 6 ended, after 19, 20, 22,
   44, 45 and 48 minutes; 2 were still going at 90 minutes. At a 40-minute
   limit, 5 of the same 8 had no winner (1 in 8 on the old map). A player who
   does nothing still loses at about 17 / 13 / 8 minutes on Easy / Normal /
   Hard, and the first attacks still land at 10 / 5 / 3 minutes. Travel
   times roughly doubled (section 18) while speeds, costs and attack timing
   were not changed.
3. **Slower start.** No geyser can be claimed until the Recycler is upgraded
   (250 scrap, 40 s, with a storage cap of 300), so the early game relies on
   loose scrap for several minutes.
4. **Economic death spiral.** If a side loses all its Scavengers and has no
   Extractors, its only income is the Recycler's 2.1 a minute (about 1 on Easy for
   the AI). It may never recover. Seen in an Easy AI-vs-AI game.
5. **Never tested on a real phone.** Touch controls have only been tested
   in a simulated iPhone.
6. **The AI doesn't use** Scout, Patrol, Guard, Go repair or the Repair Pad,
   and never demolishes. On Easy it skips research, the Radar and all
   battle tactics.
7. **The tactical opponent was tuned against the previous opponent, not
   against people.** It beats the old one clearly (section 20), but a human
   who turtles behind towers, or who raids it, may find new weaknesses. Its
   "hold, then counter-attack" opening means Normal and Hard may feel quieter
   in the first minutes if you don't attack it.
8. **Balance is untested with human play.** All numbers come from design
   intent and AI-vs-AI results, not from people playing.
9. **Sprites not yet checked on a real phone.** They draw in about 5 ms a
   frame with 30+ units on a desktop; a busy late game on an older phone may
   be slower. `UnitSprites.bake()` can cache hulls if needed.

### Open design questions

- Should terrain affect speed or sight (hills, forests, roads)?
- Is the Recycler's 2-a-minute trickle meaningful, or only flavour?
- Should the enemy be denied knowledge of where your Recycler is?
- How long should a typical game be?
- Should Easy get some battle tactics (for example flanking) to feel less predictable?
- **Tech tree:**
  - Should Factory II require a Research Lab to exist?
  - Should research be lost if the lab is destroyed?
  - Should there be more tiers (Mk III, Recycler III)?
- Mk II units are less cost-efficient than basic ones. Is that the intended
  trade-off (quality over quantity under the unit cap)?
- Should the Radar ping also show on the minimap, or warn the enemy when
  they're pinged?
- Should vehicles go to the Repair Pad automatically when badly damaged?
- Should the basic Constructor be able to repair at a slower rate, rather
  than not at all?
- Should the deployed Recycler keep its (now invisible) defence gun, or lose
  it to match the art? Currently kept.

---

## 22. Design decisions already made

These were decided by the game's designer during development; change them
only on purpose.

1. **No capture-the-flag or tickets.** They were built and then removed.
   The only win condition is destroying the enemy Recycler.
2. **Must be playable on a phone.**
3. **Easy must be genuinely easy** for a new player.
4. **Battlezone 2-style economy:** loose scrap for Scavengers; geysers with
   Extractors; a Recycler that deploys onto a geyser and pumps it at a
   twentieth of an Extractor's rate.
5. **Storage is limited,** expanded by Base Silos (next to the Recycler)
   only. **No Extractor Silos and no Transports** (removed October 2026):
   an Extractor's scrap goes straight into storage.
6. **Speeds:** Tanks and Scouts slowed, Constructors equal to Scavengers,
   Artillery the slowest.
7. **Unit roles:** Scouts scout (solo or as a pack), Tanks patrol, any armed
   vehicle can **Guard** a building or another vehicle.
8. **Buildings can be demolished** for 50% of their cost, left as scrap on
   the ground.
9. **Waypoints** on the Recycler, Factory and Repair Pad (where repaired
   vehicles go, so the pad doesn't pile up), which can be set and cleared.
9d. **Production queue:** no fixed limit, a counter per vehicle type, and
    each vehicle paid for when it starts.
9e. **Unit groups** like Battlezone 2, on a Groups button as well as keys.
9f. **Gun Towers upgrade** to an Artillery Tower or a Heavy Gun Tower.
9g. **The opponent should be cunning:** different routes, sneak attacks,
    feigned retreats, better tactics at higher difficulty.
9b. **Map size and geysers:** the map is 182 × 137 (1.9× per side), with 12
    geysers (6 per half, at least 20 tiles apart, from home out to the
    contested middle) and 22 scrap fields.
9c. **Recycling** happens only on a Repair Pad, for 50% of the vehicle's cost
    (the demolish share), with a confirm step; never the Recycler.
10. **Tech tree:**
    - Basic Scavengers cannot deploy; basic Constructors cannot repair. Both
      abilities need the upgraded Recycler.
    - Mk II vehicles need both research at a Research Lab and a Factory II.
11. **Radar** pings periodically (every 30 s) rather than giving constant
    vision, over about 2.5 times normal sight.
12. **Repair Pad** is a wide pad that vehicles drive onto, with a visible
    repair animation. It repairs every kind of vehicle.
13. **The minimap can be collapsed.**
14. **Starting corners are random** (a fairness workaround, not a design
    goal; revisit once the corner advantage is understood).

---

## 23. A framework for systematic improvement

A suggested way to organise the next stage of work. It is a starting point
to refine, not a finished plan.

### How to run each phase

1. **State the goal** in one sentence, and the measurable signs of success
   (for example, "corner win rate between 45% and 55% over 100 games").
2. **Change one system at a time,** so any effect can be traced to its
   cause.
3. **Test with the right tool** from section 20: rules tests for mechanics,
   AI batches for balance and fairness, browser tests for controls and
   layout, and **human playtests** for feel.
4. **Record results** (numbers, not impressions) before and after.
5. **Keep or roll back.** Every change is a separate saved version
   (a git commit), so undoing is easy.

### Candidate phases (in suggested order)

| Phase | Goal | Main test |
| --- | --- | --- |
| 1. Real-device check | Confirm touch controls, layout and speed on the designer's actual phone. | Human playtest checklist: deploy, upgrade, research, build, select, order, every button. |
| 2. Fairness | Confirm whether the corner advantage still exists after the tech tree; find and remove it. | AI-vs-AI by corner: 45 to 55% over 100+ games. Mirror traces for the cause. |
| 3. Pacing and game length | Decide target game length; reduce stalemates; tune the slow start (Recycler II cost and time, storage cap). | Game length distribution; share over 30 minutes; time to first Extractor. |
| 4. Core balance | Every unit has a clear job; no single unit type dominates; Mk II worth its price. | Unit-versus-unit duel tables (equal scrap spent); AI-vs-AI with forced army compositions. |
| 5. Tech tree tuning | Upgrade and research costs and times feel right; the tech path is a real choice versus more basic units. | Timing curves; basic-army vs tech-army AI matchups. |
| 6. Difficulty curve | Easy beatable by a first-time player; Hard challenging. | "Do nothing" survival, scripted "simple player" bots, human playtests. |
| 7. AI competence | The AI uses Scout, Patrol, Guard and the Repair Pad without losing strength; recovers from losing its Scavengers; holds up against human tactics. | AI-vs-AI game length; milestone logs. |
| 8. Art | Done: sprites from the unit design sheet (section 17). Remaining: check on real phones; sound. | Visual review on desktop and phone; performance check. |
| 9. Content | New units, buildings or terrain effects (roadmap Stage 2). | Each addition gets its own rules test and balance check. |
| 10. Campaign / 4X layer | Sector map between battles (roadmap Stage 3). | Design first, then playtests. |
| 11. Online multiplayer | Lockstep command syncing (roadmap Stage 4). | Two browsers, determinism checks, disconnect handling. |

### Useful measurements to track across phases

- Win rate by team and by corner (AI-vs-AI).
- Game length: median, and the share of games over 30 minutes.
- Time of first Factory, first Extractor, Recycler II, first research, first
  Mk II, first attack.
- Scrap gathered per minute by source.
- Units built and lost by type.
- "Do nothing" survival time per difficulty.
- Simulation cost per game-second (performance).
- For human tests: win or loss, game length, what was confusing, what felt
  unfair or boring.

---

## 24. Change log

How the game reached its current state, in order. Each step is a separate
saved version on the `claude/topdown-2d-rts-game-5pqhc1` branch.

1. **First playable version.** Flags and tickets, a scrap economy, a
   Factory, three combat units, an AI opponent, desktop controls.
2. **Fairness fix.** Update order alternated so neither side always acted
   first.
3. **Phone support.** Touch controls, the phone layout and quick buttons.
4. **Flags and tickets removed.** Destroying the Recycler became the only
   win condition; Easy made much gentler; Scrap Silos for territory.
5. **Unit orders and geysers.** Scout, Patrol and Defend orders, the Army
   menu, scrap geysers and Extractors (replacing Scrap Silos). Gun towers
   fixed.
6. **Storage.** A scrap cap, Base Silos, Outpost Silos and shielded
   Transports. Route-finding and formations made mirror-fair.
7. **Mobile Recycler.** Deploys onto a geyser; Demolish; waypoints; Outpost
   Silos became Extractor Silos (joined onto Extractors, direct to storage);
   units slowed.
8. **Random starting corners,** to neutralise a corner advantage.
9. **First version of this document.**
10. **Tech tree.** Recycler II and Factory II upgrades, Research Lab, Mk II
    vehicles, Scavenger II and Constructor II, Radar, Repair Pad; the AI
    uses the tech tree; phone buttons kept to one scrolling row.
11. **Collapsible minimap.**
12. **This document brought fully up to date** (28 September 2026).
13. **Unit design sheet.** All vehicles and buildings drawn from
    `js/sprites.js`: turning turrets with recoil, spinning radar and pump,
    shield bubble, damage smoke, explosions, wrecks and craters. Artillery
    must now park and lower stabiliser legs (0.6 s) before firing and raise
    them (0.6 s) before driving, a small nerf. The Recycler keeps its gun
    without a visible barrel.
14. **Phone layout tidy-up.** Quick buttons moved into the top bar; Help
    moved onto the pause screen; the selection panel shrank to a short
    summary with action buttons wrapping into rows instead of scrolling.
15. **Constructor sprite fix and darker treads.** Constructors were drawn as
    only a shadow (their name clashed with a built-in JavaScript word in the
    sprite lookup). Tank, Artillery and mobile Recycler treads are now
    near-black with lighter cleats for contrast. A pixel test now checks
    every vehicle and building draws for both teams, upgraded and wrecked.
16. **Bigger map** (11 October 2026): 182 × 137 (1.9× per side), noise
    scaled to match, 24 geysers at least 20 tiles apart, 22 scrap fields;
    ground painted in chunks for phones; route-finding made about 10× faster.
17. **Repair Pad:** repairs every vehicle, workers wait on it until fixed;
    **Recycle** on the pad for half the cost, with a confirm step. Rules
    tests added to the repository (`tests/rules.js`).
18. **Economy retune** (16 October 2026): 12 geysers (6 per half);
    Extractors 0.7 a second with a 120 tank; the opponent builds more
    Extractors (see `ECONOMY_TEST_REPORT.md`).
19. **Orders, queue, towers and a cunning opponent** (18 October 2026):
    Transports and Extractor Silos removed (Extractors pay straight into the
    total; Base Silos raise the cap); Repair Pad waypoint, repaired units
    leave the pad; Go repair for Constructors; Guard (a building or a unit);
    unit groups 1 to 9; production counts up to 99 per building with
    per-type cancel; Gun Tower upgrades (Artillery Tower, Heavy Gun Tower);
    smoother traffic. Normal and Hard opponents now hold, counter-attack,
    flank, feint, retreat, focus fire and raid Extractors (section 13), and
    upgrade their towers. Duel tool added under `tests/balance/`.
20. **Combined arms** (19 October 2026): on Normal and Hard the opponent's
    Tanks lead assaults while its Artillery shells Gun Towers from behind
    them and its Scouts strike elsewhere at the same moment; every vehicle
    picks targets for its job; its army mix answers what it has seen of
    yours; a retreat can spring a trap. Artillery now fires on anything its
    side can see out to its full range (for both sides), so Tanks, Scouts
    and Radar spot for it. The opening feint is off on Hard. Tested over 128
    Hard games against the 18 October opponent (section 20).
21. **Factions and new vehicles** (19 October 2026): a second playable
    faction, the **Kethra Concord** (hovering alien designs from
    `js/sprites_kethra.js`, same rules as Scrapline, its own names); the
    **Hornet** light rocket tank and the **Sentry** mobile turret for both
    factions, with Mk II versions and research; a new start screen (choose
    faction and difficulty; How to play on its own screen); the opponent
    builds Hornets as flankers and Sentries for its front line (section 20).
22. **Formations and music** (20 October 2026): the Groups menu is replaced
    by **Formations** (Column, Battle line, Wedge, Testudo, Echelon, Scout
    screen, or Free), with diagrams; groups march in shape at the slowest
    vehicle's pace. A live-composed **soundtrack** that follows the
    fighting, with a sound for each faction, and Music On/Off and volume.
23. **Defensive Sentries, Hornet and Mk II rebalance, bigger map**
    (20 October 2026): Sentries are purely defensive (Deploy digs them in;
    dug in they never move or chase; packed up they can't fire); the Hornet
    sits between Scout and Tank; every Mk II is about 40–50% better per scrap
    with a signature edge; the map is half as big again in area (223 × 168)
    with 20 geysers and 36 scrap fields, home resources kept at their old
    distances so the opening pace is unchanged; the opponent digs Sentries in
    at its base approach (one, from 15:00) and builds one Gun Tower per
    three Extractors (section 20).
24. **Save game** (21 October 2026): Autosave plus three slots, on the
    pause and start screens; download a save as a file and load it back;
    a loaded battle continues exactly as the original. Saves follow you
    between devices when playing on claude.ai.
25. **Campaign** (1 November 2026): a war across fifteen battlefields in
    The Cinder Reach, fought by allied and enemy AI commanders on paper in
    real time at a pace you choose (at most 12 reports while you're away).
    Attack enemy battlefields next to yours, or drop into a battle in
    progress to Take command or Reinforce the allied commander. Neighbouring
    battlefields held add vehicles to your start. Hold all fifteen to win.
26. **Unit intelligence, 100 units** (1 November 2026): formations removed.
    Armed vehicles have a **stance** (Aggressive by default: fight on the way,
    then carry on; Return fire; Stealth). **Hunt** (seek and destroy, as a
    pack or solo) for every armed vehicle. **Guards** go after whoever
    attacks what they guard, then return. Idle vehicles help friends under
    fire. Groups **fan out** round a target and **fall in** behind friends
    going the same way. Seen enemy buildings can be attacked out of sight.
    Unit limit 100 a side, with a neighbour grid so big battles stay fast.
27. **Bases and landings, uplinks, call-ins, landscape** (2 November 2026):
    in campaign battles the holder has a base (fortification 1–4) and the
    attacker lands at a landing zone you choose (an unclaimed geyser, or one
    to liberate), with supply crates; campaign battles run 1.35× faster, for
    10–15 minutes. Capture-and-hold battles with three uplinks (five campaign
    battlefields, or chosen for a single battle). Call-ins: supply drops and
    reinforcements, one per battle plus more for uplinks held. Phones and
    tablets play in landscape only.
28. **Portrait again, simpler menus, full screen** (7 November 2026): phones
    play upright or sideways again. The top bar is down to scrap, units,
    base health, Army ▾, Call-in, clock and pause; Base, Idle worker and
    Deselect moved into Army ▾, and game speed onto the pause screen (with a
    new Quit to menu). Vehicle orders are Attack-move, Hunt ▾, a stance
    drop-down, Orders ▾ and Stop. The start screen uses drop-downs for battle
    type and difficulty, with the extras under More ▾. Full screen button,
    and the game can be installed as an app.
29. **Hit and miss, shooting on the move, shields, far-side landings**
    (8 November 2026): shots roll to hit (fast movers, long range and firing
    on the move all lower the chance; buildings are always hit); combat
    vehicles circle armed targets while they fire. Power Generators and
    directional Shield Projectors (one Generator powers four; scrap upkeep;
    the field drains, collapses and reboots; blue, orange, red by strength;
    rotate while placing; build in a chain). Campaign landings always on the
    far half of the map; campaign tempo 1.5×.
30. **Radar anywhere, Radar upgrades, Forcefield Tech, Map in the top bar**
    (8 November 2026): Radars build anywhere explored and anchor a small
    territory; Radar II pings every 15 s, Radar III gives a constant feed.
    Shield Projectors cost 180 and need Forcefield Tech. Deselect is back in
    the top bar, and the minimap drops down from a Map button there.
31. **Veterans, armour facing, Mk picker, shorter battles** (11 November
    2026): kills earn ranks (Veteran, Elite, Ace) with much better accuracy,
    faster reloads and more health; side and rear hits do 25% and 50% more;
    accuracy a little kinder. Normal AI-vs-AI battles now 10–33 minutes
    (median 21). A Factory II shows one button per vehicle with a Mk I / Mk
    II chip. Claude Design brief and screenshots refreshed.
32. **Repair Drones, Fight then repair, the Juggernaut** (12 November 2026):
    Extractors pump 7% more (44.9 a minute). Shields are 15% stronger (1,725)
    and reboot 10% sooner (13.5 s). Artillery vehicles fire 10% slower
    (towers unchanged). New stance **Fight, then repair**. The Recycler II
    builds **Repair Drones** (fast, unarmed, Auto repair for buildings and
    vehicles); Constructors no longer repair and the Constructor II is gone.
    New heavy vehicle, the **Juggernaut** (650 health, Tank speed, 150 scrap)
    with a cannon and a minigun on separate turrets that fire at two targets.
33. **Juggernaut redesign and Mk II** (13 November 2026): new art for both
    factions, a long Scrapline hull and a fully redesigned Kethra Colossus,
    each with a cannon turret in front and a minigun turret behind that
    never overlap. Slowed to 32 (slower than a Tank). New Juggernaut Mk II
    (research Advanced Juggernauts): twin cannons and twin miniguns, +40%
    damage, +50% armour.
34. **Ruined city map, drone Follow, Juggernaut price** (13 November 2026):
    a second map for single battles, a ruined city with a street grid you
    can't build on, towers, alleys, courtyards, lots, parks, rubble
    barricades and a canal with five bridges. Repair Drones have white
    propellers and a Follow order (stay with one vehicle and keep it
    repaired). Juggernauts cost twice a Tank (200; Mk II 290) with 10% more
    health (715; Mk II 1,073). The Attack-move button is gone (the `A` key
    still works).
35. **Battle groups by touch** (13 November 2026): select vehicles and use
    **Group ▾** to make them battle group 1–5, add them to a group, or take
    them out (a vehicle is in one group at a time; the number shows beside
    it). A row of numbered buttons above the command panel, one per group
    with its size, selects a group with one tap and jumps to it with a
    second; groups are also listed under Army ▾. `Ctrl`+`1`–`9` still works
    on a keyboard. Groups are kept in saved games.
36. **Army menu shows battle groups** (13 November 2026): Army ▾ now lists
    your battle groups (and All combat vehicles) instead of one entry per
    kind of vehicle.
37. **The Armory, Tidal Flats, steadier fixed guns** (14 November 2026): a
    new building, the Armory, researches eight weapons (Sabot Cannon,
    Railgun, Mortar, Rocket Battery for main guns; Heavy Machine Gun,
    Flamethrower, Swarm Missiles, Shock Emitter for light guns), fitted to
    new vehicles from a Factory's Loadouts menu. A third map, Tidal Flats:
    islands joined by sand that floods and drains on a tide, with stone
    causeways and scrap washing up. Towers, the Recycler, dug-in Sentries
    and deployed Artillery aim better.
38. **Tighter vehicle panel** (14 November 2026): Hunt (as pack / solo)
    moved into Orders ▾. On phones (upright or sideways) Group ▾ and the
    stance drop-down sit beside the selected vehicle's name and details,
    so a vehicle's buttons take two rows instead of three: name, Group,
    stance; then Orders and Stop.
39. **Offline play** (21 November 2026): a service worker (`sw.js`) keeps a
    copy of the game on the device after the first visit, so it opens and
    plays with no connection. Online it always fetches the newest files
    first (giving up after 4 s) and refreshes the copy.
40. **Hardpoints, 31 weapons, careful workers, bigger maps** (22 November
    2026): five kinds of hardpoint (Cannon, Gun, Rocket / Missile,
    Artillery, Special) with Mk II vehicles unlocking more; 31 Armory
    weapons including Specials (Cloak, Shield, Sensor Pulse, Point Defence,
    Overdrive, Jammer, Mine Layer, Shock) and artillery ordnance (Mortar,
    Cluster, Bunker Buster, Guided, EMP, Smoke, Incendiary); vehicles pick
    the right weapon for each target; towers fit one weapon for good;
    Scavenger IIs can carry a Shield, Cloak or Overdrive. Workers back off
    from danger, get themselves repaired and leave scrap near fighting.
    Mixed groups travel together; a side-by-side crawl fixed. Maps 15%
    bigger a side, with no extra geysers.
41. **Commanders, loadouts per Factory, Extractor II, radar reach** (22
    November 2026): after Field Command research, up to three battle
    groups (10 vehicles each) can be handed to one of their vehicles to
    lead under general orders (Attack, Hunt, Guard); the commander picks
    and varies the tactics, falls back when an attack goes badly, lifts the
    group's aim and reload with its experience, and is replaced by the most
    experienced vehicle if it dies. Command groups show green. Loadouts now
    belong to each Factory. Extractors upgrade to Extractor II (40% faster,
    1,500 health). Radar II and III reach 1,150 and 1,600 px; the radar
    ping's sweeping ring is gone.
42. **Clearer commanders, work groups** (23 November 2026): handing battle
    group N to a commander turns it into ★ Command N (no second button),
    and it then takes only general orders until you take back command.
    Two commanders at most. Workers go in separate work groups W1–W3.
43. **Plasma and Shield Projector II** (23 November 2026): the Plasma
    Cannon is now high-end (375 scrap, 150 s research, vehicles carrying it
    cost 20% more) and the computer opponent answers your shields with it.
    Shield fields are 15% stronger (1,985), and a Shield Projector II
    upgrade gives a wider, tougher field that reboots sooner but draws more
    power.
44. **Compound walls** (23 November 2026): a Heavy Constructor (Recycler
    II) builds walls drawn as a line, gates that let only your side through,
    and bastions that carry a Gun Tower or Radar (15% more reach; they fall
    together). Nothing can be built in front of your wall. Armed vehicles
    route through enemy walls and shoot their way in; HE, Bunker Busters
    and artillery hurt walls most, Plasma least. A wall run upgrades to a
    Shield Wall (Forcefield Tech, power). Computer opponents get a hidden
    personality (Fortress, Shield wall, Raider, Balanced) that decides how
    they wall in, and save up for it.
45. **Smooth walls** (23 November 2026): wall runs are drawn as one smooth,
    thick band instead of square by square (no more zig-zag on 45° walls),
    joined smoothly where runs meet and flush into restyled gates and
    bastions.
46. **Walls from a pivot** (23 November 2026): walls are dragged out from a
    pivot at any angle and priced by length (35 a section); they snap onto
    wall ends, gate posts and bastions and meet at round pillars; gates and
    bastions drop onto a wall, lined up with it.
47. **Wider gates** (23 November 2026): gates are 3 squares wide (110
    scrap, 2,600 health), with the posts further apart.
48. **Gates removed** (23 November 2026): a gap between two bastions does
    the same job. Computer opponents leave a 3-square gap in the middle of
    their wall with a bastion either side. (Gates in older saved games
    still work.)
49. **Aligned walls** (23 November 2026): wall pivots and ends snap to a
    half-square grid and angles to 15° steps, with a dot grid shown while
    placing; walls that start on another wall's end carry on to the shared
    pillar.
50. **Walls on the grid** (23 November 2026): walls run square centre to
    square centre in 8 directions, a whole section at a time, moving in
    notches with a tick; the squares they'll stand on are outlined; wall
    ends and bastions pull from 1.5 squares; the dotted marks on walls are
    now a solid stripe.
51. **3×3 bastions** (23 November 2026): bastions are 3×3 (170 scrap,
    4,500 health), lock centred onto a wall's line at a section point or
    stand alone, and carry a Gun Tower or Radar in their middle; walls
    from a bastion stay on the grid.
52. **Bastions carry shields; walls stop fire** (24 November 2026): a Gun
    Tower, Radar or Shield Projector on a bastion can be selected (tap its
    middle) and upgraded as usual; Shield Walls are gone in favour of
    Shield Projectors on bastions; walls now stop direct fire (artillery
    arcs over).
53. **Walls block both ways; wall guides** (24 November 2026): nothing
    shoots through a wall from either side (artillery, and guns up on
    bastions, fire over); units don't target what a wall hides. Wall
    placement adds alignment guides, stopping on a wall it reaches, a
    finger offset with a magnifier on phones, and chain building.
54. **Build wall keeps the wall you drew** (24 November 2026): on phones,
    tapping Build wall no longer swings the wall toward the button (taps on
    buttons don't aim the wall, and Build uses the end you dragged out; a
    finger sliding onto the panel leaves it as it was). The Heavy
    Constructor reaches a wall piece from about two squares, approaches it
    from the front or sides when the inside is blocked, and does
    unreachable pieces last.
55. **Heavy Constructor picks walls back up, and looks heavy** (24 November
    2026): sent to any unfinished wall piece it finishes every unfinished
    piece joined to it, nearest first; a **Resume walls** button sends it
    back to all unfinished walls and bastions nearby. It is drawn longer
    and broader than a Constructor, with a dozer blade and hazard stripes.
56. **Walls rebuilt as sections** (24 November 2026): drawn walls, pivots,
    gates and bastions are gone. Walls are Gun-Tower-sized sections (75
    scrap, 4,000 health) and corner pieces, built one at a time by the
    Heavy Constructor, snapping flush to each other. Gun Towers, Radars and
    Shield Projectors go on top of any section. Computer opponents build
    their walls the same way.
57. **Walls removed; four sides; two new factions** (27 November 2026):
    walls, corners, the Heavy Constructor and everything to do with them are
    gone. Up to four sides can fight (Sides on the start screen), every side
    against every other, last side standing, on four-cornered versions of
    all three maps (mirrored both ways; 32 geysers; the city gets a ring
    canal). Two new factions with their own rules: the **Iron Dominion**
    (tough, slow, long-reaching, braces when still, 80 vehicles) and the
    **Vex Swarm** (cheap, fast, frail, heals itself, faster in packs, 140
    beasts), each with its own designs, names, colours and sound. Amber and
    Violet join Blue and Red.
58. **Survival** (8 December 2026): a new battle mode. No enemy base: ever
    bigger waves of raiders land around you, soon from two and three
    directions, and hunt your base. Beat a wave for scrap and, every four
    waves, a call-in. Your score is the waves you beat; your best is kept for
    each difficulty.
59. **Survival: a home pocket** (9 December 2026): later waves left no way
    to grow your economy, since every outlying geyser is where raiders land.
    Your corner now has 4 extra geysers and 3 extra scrap fields close to
    home; wave rewards are bigger (150 + 40 a wave) and waves grow 11% a wave
    instead of 13%.
60. **Survival: more time between waves** (10 December 2026): 50% longer
    gaps: 150 s at first (was 100), shrinking 3 s a wave to 90 s (was 2 s
    to 60 s). The first wave still lands at 3 minutes.
