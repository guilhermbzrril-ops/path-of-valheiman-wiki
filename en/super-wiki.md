# Complete Super Wiki — Path of Valheiman (`v7.5.7`)

> [!NOTE]
> This community reference was extracted **100% from the compiled mod assembly (`PathOfValheiman.dll`)**, embedded data catalogs (`tree.json`, `crafttree.json`, `classes.json`, `loot.catalog.json`, `gems.cards.tsv`), and official localization tables (`english.txt`) for **`treextr-PathOfValheiman v7.5.7`**.
>
> **Deep-Dive Full Data Catalogs (also in this repository):**
> - [All 46 Unique Gear & 36+ Unique Jewels (`uniques-and-jewels.md`)](./catalogs/uniques-and-jewels.md)
> - [All 203 Skill, Support, Trigger & Aura Gems (`skill-gems.md`)](./catalogs/skill-gems.md)
> - [All 16 Ascendancy Classes & Every Node (`ascendancy-classes.md`)](./catalogs/ascendancy-classes.md)
> - [Passive Tree: All 32 Keystones, Combat Masteries & 1,084 Notables (`passive-tree.md`)](./catalogs/passive-tree.md)
> - [Craft Tree: All Craft Masteries & 229 Notables (`craft-tree.md`)](./catalogs/craft-tree.md)
> - [Runic Crafting: All 88 Currencies, 16 Glyphs, 16 Map Affixes & All Rollable Affixes (`crafting-and-affixes.md`)](./catalogs/crafting-and-affixes.md)
> - [Built-In Mod Encyclopedia — 526 Topics (`in-game-encyclopedia.md`)](./catalogs/in-game-encyclopedia.md)
> - [All 1,391 Internal Engine Constants / Knobs (`engine-constants.md`)](./catalogs/engine-constants.md)

---

## Quick Index
1. [Overview, Workstations & Hotkeys](#1-overview-workstations--hotkeys)
2. [Progression: Levels, XP & Point Sources](#2-progression-levels-xp--point-sources)
3. [Passive Tree (Combat), Attributes & Jewels](#3-passive-tree-combat-attributes--jewels)
4. [Ascendancy & All 16 Subclasses (Halls of Oaths)](#4-ascendancy--all-16-subclasses-halls-of-oaths)
5. [Craft Tree (16 Professions & Best QoL Masteries)](#5-craft-tree-16-professions--best-qol-masteries)
6. [Skill Board (Skill Gems, Support Gems, Trigger / Meta Gems & Auras)](#6-skill-board-skill-gems-support-gems-trigger--meta-gems--auras)
7. [Exact Combat Math, Defences & Ailments](#7-exact-combat-math-defences--ailments)
8. [Loot, Rarities & Complete Runic Crafting](#8-loot-rarities--complete-runic-crafting)
   - [All Runes & Punches](#82-all-runes--punches-right-click-in-bag)
   - [Runic Anvil: Potential, Uncommon Alloys & All 16 Glyphs](#83-runic-anvil-potential-uncommon-alloys--all-16-glyphs)
   - [Rune Carver Table: Enchantments (T1–T5 & T0 Exalted)](#84-enchantments-at-the-rune-carver-table-scrolls-t1t5--t0)
   - [Essences, Sigils, Lord's Brands & Corruption](#85-essences-sigils-lords-brands--corruption)
9. [World Encounters, New Bosses & Merchants](#9-world-encounters-new-bosses--merchants)
   - [Rune Monoliths, Rungard & Morgrim](#91-rune-monoliths--bosses-rungard-and-morgrim)
   - [Blight Mist, Pacts & Mist Mother](#92-blight-mist-pacts--mist-mother)
   - [Looking-Glass, The Reflection & Great Looking-Glass (Legendary Items)](#93-looking-glass-the-reflection--great-looking-glass-legendary-items)
   - [Halls of Oaths (Book of the Halls — Room Map Dungeon)](#94-halls-of-oaths-book-of-the-halls--room-map-system)
   - [Sealed Ships, Forgotten Treasure Maps, Merchants & Altar of Power](#95-sealed-ships-forgotten-treasure-maps-merchants--altar-of-power)
10. [Quick Summary of Unique Gear & Unique Jewels (Where They Drop)](#10-quick-summary-of-unique-gear--unique-jewels-where-they-drop)

---

## 1. Overview, Workstations & Hotkeys

Path of Valheiman freezes vanilla Valheim skill levels at `0` (while keeping 50% of vanilla armour set bonuses) so all character growth comes from the two massive skill trees (**Passive Tree** and **Craft Tree**, totaling 6,000+ nodes), the hexagonal **Skill Board**, and a full *Path of Exile*-inspired loot and runic crafting system.

### Mod Workstations & Buildable Structures (`Hammer`)
| Structure Name | Purpose & How to Use |
| :--- | :--- |
| **`Azurite Kiln`** | Grinds raw `Azurite`, `Divine Azurite`, and `Corrupted Azurite` into **`Azurite Dust`**, **`Divine Azurite Dust`**, and **`Corrupted Azurite Dust`**. |
| **`Rune Carver Table`** | Core runic bench: crafts **Runes**, **Rings** (e.g., `Grave Call Ring`), and **Sigils**, merges 5 matching **Elemental Essences** into 1 higher tier, applies learned **Enchantments**, and repairs Unique Items (`5 Azurite Dust`). |
| **`Runic Anvil`** | Endgame crafting anvil where you spend item **Potential** alongside **`Azurite Dust`**, **Alloys**, and **Glyphs** to deterministically forge **Rare** gear (upgrades `Iron Vise` and `Silver Matrix` unlock extra alloy/glyph slots). Also repairs Uniques. |
| **`Runic Chest`** | Dedicated storage for Runes, Dusts, Alloys, and Glyphs — a nearby **`Runic Anvil`** automatically pulls materials stored in `Runic Chests`! |
| **`Vacuum Chest`** | Automatically pulls in nearby dropped items on the ground. |
| **`Inscription Gate`** | Special Runecarver portal built with `Divine Azurite` / `Divine Azurite Dust`: hold **`Shift + E`** on it to open the portal list/world map and link directly to any existing portal! |
| **`Ballista`** (via **`Siege hammer`**) | Combat construct placed anywhere with the **`Siege hammer`** item (no `Workbench` required). Copies a Crossbow from your hotbar and fires your Bolts automatically! |

### Default Hotkeys & Controls
| Keybind | Action | Requirement / Notes |
| :--- | :--- | :--- |
| **`P`** | Open main Mod Panel | Tabs for **Passive Tree**, **Craft Tree**, **Skill Board**, **Builds Manager**, and **Wiki**. *(Pauses solo play; pauses co-op when all players open it).* |
| **`R`** | Manual **Crossbow** reload | Ejects remaining magazine bolts (ammo is kept) and starts a fresh reload. |
| **`Shift + Z / X / C`** | Eat food from **Belt** slots 1, 2, 3 | Consumes food placed in dedicated equipment belt slots. |
| **`Shift + V / B / N`** | Drink meads/potions from **Belt** slots 1, 2, 3 | Consumes potions placed in dedicated belt slots. |
| **`Shift + Q`** | Cycle active arrow/bolt ammo slot | Switches between extra ammo slots unlocked by your **`Quiver`**. |
| **`Alt + 1..8`** | Use tool from **Tool Slots 1–8** | Hold `Alt` to display the dedicated tool bar below the hotbar. |
| **`Alt + Right-Click`** | **Salvage / Dismantle** item | Click an item in your inventory near its crafting station (or use the station's Salvage tab). |
| **`L`** / **`K`** | **Stack nearby** / **Sort bag** | Requires the **`Tidy Pack`** craft mastery (`10 m` radius for nearby chests). |
| **`B`** | **`Hugin's Flight`** (drone build camera) | Hold `Hammer` or `Hoe` + **`Hugin's Flight`** craft mastery (`30 m` range). |
| **`Shift + Y`** | **`Quick Mark`** on world map | Aim at an ore deposit, dungeon, chest, or portal + **`Quick Mark`** mastery. |
| **`Shift + Scroll`** | Adjust station chest/feed radius | Aim at a `Workbench`, `Smelter`, `Charcoal Kiln`, or `Spinning Wheel` and scroll. |
| **Hold `Space`** | **Levitation** (when unlocked) | Hover up to `3.5 m` spending `8 stamina/s` (`Shift` enables fast low-altitude flight at 100% sprint speed). |

> [!TIP]
> **Global Balance Rules Over Vanilla Valheim:**
> - **Food** grants **65%** of vanilla Health/Stamina/Eitr before *Nourishment* nodes (`Global food multiplier = 0.65`).
> - **Rested** starts at **50%** of vanilla regen bonus and **85%** of vanilla base duration before *Comfort / Rested* nodes.
> - **Weapon Stagger** starts at **20%** of vanilla stagger (`Vanilla stagger share = 0.2`) and scales up with Stagger passives/affixes.
> - **Vertical Melee Aim** is enabled (up to `70°` up or down): melee swings strike along your camera aim angle!

---

## 2. Progression: Levels, XP & Point Sources

Points earned from Bosses, Dungeons, and Rune Monoliths are **saved on your character** across worlds, though joining an already-progressed world does not retroactively grant world kills you missed.

```mermaid
flowchart LR
    subgraph MainTree["Passive Tree (Combat)"]
        L["Levels (Max 170)\n+1 pt/level = 169 pts"]
        B["12 Bosses\n+4 pts each = 48 pts"]
        M["Rune Monoliths (Max 12)\n+3 pts each = 36 pts"]
        D["Cleared Dungeons (Max 36)\n+1 pt each (max 8 per type)"]
    end
    subgraph Craft["Craft Tree (Peaceful)"]
        CL["Craft Levels\nUp to 250 pts"]
        CT["Profession Tasks\n+1 pt each (Up to 150 pts)"]
        RS["Lore Runestones Read\n+1 pt (Max 80 / 10 per biome)"]
        EU["Eureka! Discoveries\nUp to +10 pts per profession"]
    end
```

### Biome Level Scaling & Overlevelled XP Penalty
Every biome has two internal level benchmarks: **Loot / Monster Level** and **Recommended Player Level** (which controls when overlevelled XP decay begins):

| Biome | Loot / Monster Level | Recommended Level (XP) | When Does XP Start Decaying? |
| :--- | :---: | :---: | :--- |
| **Meadows** | `1` | `1` | Above Lvl `16` (decays down to 5% floor by Lvl `26`) |
| **Black Forest** | `19` | `16` | Above Lvl `36` (5% floor by Lvl `46`) |
| **Swamp** | `43` | `36` | Above Lvl `65` (5% floor by Lvl `75`) |
| **Mountain** | `77` | `65` | Above Lvl `82` (5% floor by Lvl `92`) |
| **Plains** | `97` | `82` | Above Lvl `110` (5% floor by Lvl `120`) |
| **Mistlands** | `130` | `110` | Above Lvl `153` (5% floor by Lvl `163`) |
| **Ashlands** | `181` | `153` | Above Lvl `209` (above the `170` player level cap!) |
| **Deep North** | `246` | `209` | No penalty |

* **XP per Level Formula:** $\text{XP}_{\text{next}} = 29.15 \times \text{Level}^{1.1}$.
* **Night XP Bonus:** Playing at night grants **+50% bonus XP** across activities!
* **Shared Combat XP:** Kills (including by your Minions, Pets, Companion, and `Ballistas`) share XP with players within **40 m**.
* **Death Penalty:** Loses only **0.1 level** (10% of current level bar) — you never lose full levels or allocated points.
* **How to Earn Dungeon Clear Points:** Kill **every monster** and destroy **every spawner** inside. Pays out up to `8` dungeons per dungeon type (`Burial Chambers`, `Sunken Crypts`, `Frost Caves`, `Infested Mines`, `Putrid Holes`, `Troll Caves`, Hildir dungeons, etc.), up to `36` points total.
* **`Eureka!` (Craft Points):** Any Craft XP action has a **1% initial chance** to award `+1 Craft Point` immediately (tapering down to `0.1%` by the 7th discovery, up to **10 points per profession**).

---

## 3. Passive Tree (Combat), Attributes & Jewels

### Attributes
1. **`Strength` (*Might*):** Grants **Health Regeneration** and **Carry Weight** (+1 unarmed damage per 5 Strength), and scales *Skill Factor* on Strength weapons.
2. **`Dexterity` (*Finesse*):** Grants **Stamina Regeneration** and **Evasion Rating**, and scales Dexterity weapons.
3. **`Intelligence` (*Spirit*):** Grants **Eitr Regeneration** and **Maximum Rune Shield**, and scales staves and Intelligence weapons.
4. **Renunciation Attributes (`Ferocity`, `Prescience`, `Augury`):** Unlocked by socketing the Unique Jewels **`Renunciation of Strength`**, **`Renunciation of Dexterity`**, or **`Renunciation of Intellect`**, converting your attribute into specialized scaling per point.

### Node Types & Refund Costs
* **Travel Nodes:** Road nodes where you pick `Strength`, `Dexterity`, or `Intelligence`.
* **Notables & Masteries:** Allocating a **Mastery** notable lets you spend **+1 point** to pick an exclusive mastery option for that cluster.
* **Keystones (32 total):** Build-defining passives with major trade-offs (e.g., **`Soul Vessel`** sets Max Health to 1 with immunity to Spirit & Poison; **`Deathless Host`** makes Minions permanent; **`Heavy Grip`** wields Two-Handed melee weapons in one hand with a Shield/Torch; **`Free Pair`** enables dual-wielding two separate one-handed weapons; **`Concentrated Barrage`** lets multiple projectiles from one volley hit the same target). *[See all 32 Keystones in `catalogs/passive-tree.md`](./catalogs/passive-tree.md).*
* **`Knowledge Portals`:** Allocating **1 `Knowledge Portal`** makes **every other `Knowledge Portal` on the tree adjacent to it** — jump across quadrants for 1 point!
* **Refund Costs (`Coins`):** `10 Coins` per standard node | `50 Coins` (`5x`) per Ascendancy node | `100 Coins` (`10x`) to unspec a Mastery choice.

---

## 4. Ascendancy & All 16 Subclasses (Halls of Oaths)

Defeating the top-row boss in a **`Halls of Oaths`** map (Section 9.4) awakens the **`Ascension Altar`**.
* Choose **1 Ascendancy Class** and earn up to **8 Ascendancy Points** (`+2` points per Halls Tier: Tier I Lvl 19, Tier II Lvl 77, Tier III Lvl 130, Tier IV Lvl 181).
* To switch Ascendancy classes later, refund all allocated Ascendancy nodes with `Coins` and interact with any Ascension Altar.
* *[For every single small & notable node of all 16 classes, see `catalogs/ascendancy-classes.md`](./catalogs/ascendancy-classes.md).*

### Public Ascendancy Classes (`Common`)
| Ascendancy Class | Archetype | Signature Notables & Mechanics |
| :--- | :--- | :--- |
| **`Jotun Heir`** | STR · Slams / Two-Handed | **`Rhythm of the Colossus` / `Rhythm of the Giant`** (every 2nd manual Slam counts as Charged automatically); **`Colossus Leap`**; **`Splitting the Earth`** (`8 m` fissures); **`The Earth Remembers`** (transfers 40% remaining ailments to ground fields); **`Pinned to the Wall`** (wall knockback deals massive stagger); **`Stone Skin`** / **`Mountain Stance`**. |
| **`Berserker`** | STR · Rage & Armour Break | **`First Taste of Battle`** (+2 Rage per manual hit); **`Break the Limit`** (burns full Rage bar over 8s for +50% more Rage effect); **`Red Covenant`** (+4% more life leech per Rage); **`Into the Open Wound`** (+60% more decisive blow damage); **`Twin Fangs`** (+16% more damage & +50% armour break alternating dual axes). |
| **`Mead Jarl`** | STR · Meads, Throwing & Auras | **`Bottle in Hand`** / **`Battle Brew`** (throw mead bottles); **`Cellar on the Back`** + **`Endless Feast`** (sacrifices Cape slot to carry a back-mounted keg turning your meads into auras!); **`To Your Health`** (heal/buff allies with throws); **`Hearth Within`** (scales with Comfort). |
| **`Dusk Marksman`** | DEX · Bows | **`One Arrow`** (+30% more damage per suppressed extra arrow) **or** **`Wide Volley`** / **`Arrow Rain`** (`20` arrows raining per shot); **`Overdraw`** (holding +2s past full draw adds up to +100% damage); **`Spectral Archer`** / **`Off the Shoulders`**; **`Return Volley`** (arrows return piercing for 35% damage). |
| **`Serpent Keeper`** | DEX/INT · Poison | **`Venom Reserve`** (stores 50% of poison above stack cap); **`Squeeze the Venom`** (poison deals damage **2x faster**); **`Serpent Brood`** (spreads 50% poison on death); **`Shed the Skin`** (dodge roll cleanses 50% self-poison and leaves a toxic trail); **`Quiet Fever`** (up to +40% more poison damage after 2–6s without hitting). |
| **`Arena Spearman`** | STR/DEX · Spears & Shield | **`A Rank of One`** (thrusts spawn 50%-damage Echo Thrusts); **`Measure of the Spear`** (+60% more echo damage at ≥60% reach); **`Footwork in the Sand`** (`1.8 m` backstep after thrusting); **`Champion's Answer`** (parry stores echo charge for 10s); **`Answering Step`** (lunges after block/parry). |
| **`Fatebinder`** | STR/INT · Links, Co-op & Trinkets | **`Thread of Memory`** (Link lingers `5 s` without beam); **`Shared Circle`** (auto-links allies/companion within `4 m` at 40% effect); **`Spectral Response`** (hurls spectral weapon copy for 40% damage when linked ally attacks); **`Shared Pulse`** / **`Bearer of Charms`** (shared Trinkets & Adrenaline). |
| **`Element Weaver`** | INT · Fire/Cold/Lightning Cycle | **`Three Voices`** (10s resonance charges cycling elements) **or** **`Single Voice`** (stacks attunement focusing on one element); **`Concord of Elements`** (gains +30% of cast damage as extra split across Fire, Cold, Lightning); **`Elemental Mantle`**. |
| **`Seeress`** | INT · Spell Crit & Rune Shield | **`Eitr into Runes`** / **`Woven Shield`** (scales Rune Shield with Eitr); **`All Is Element`** / **`Fusion of Elements`**; **`Critical Affliction`** (spell crits supercharge ailments); **`Spark into the Shield`** and elemental penetration (**`Flame Through`**, **`Frost Through`**, **`Storm Through`**). |

### Early Access Ascendancy Classes (`Subscription` / PoV Link)
* **`Steelskaldr`:** **`Living Steel`** animates stowed weapons to fly and fight autonomously spending their own durability (1st free, 2nd reserves `40` eitr, 3rd `80` eitr...); **`Eternal Forge`** regenerates 1% max durability/s; **`Weapon Bulwark`** redirects 40% of hits to flying weapons; **`Edge of Ages`** (+3 base damage per 100 current durability) & **`Maker's Mark`** (+6% base defences per 100 max durability, up to 60%).
* **`Siege Master`:** **`Siege Crossbows`** (+25% effect of all Crossbow implicits & affixes), **`Thrifty Armourer`** (25% bolt save on `Ballista` + infinite ammo from ammo slots), **`Ballista on the Head`** (mounts an auto-firing crossbow turret on your helmet!), **`Wound to the Limit`** / **`Ratchet Strike`** / **`Runes on the Frame`** (repairing your `Ballista` charges its shot, grants +50% fire rate, and transfers `Infusion`).
* **`Storm Lord`:** **`Ride the Storm`** (cheap levitation), **`Mantle of Rain`**, **`Conductive Flesh`** & **`Split the Sky`** (massive Shock & Crit scaling against `Wet` targets), **`Will of Thunder`**.
* **`Phantom`:** Master of *Phantom Strikes*, featuring **`Muspelheim Reflection`** (fire), **`Niflheim Reflection`** (frost), and **`Endless Apparition`** (Phantom Strikes can recursively trigger further Phantom Strikes!).
* **`Gatesguard`:** **`Between the Roots of Yggdrasil`**, **`Shield in the Casting Hand`**, **`Runic Bulwark`** (Rune Shield contributes to *Endurance*), and **`Shield into the Blow`**.
* **`Soulkeeper`:** Equips **`Soul Rot Lantern`** (and **`Second Lantern`**) storing incoming damage and firing chaining Spirit beams; **`Pale Flame`** converts Burning damage into Spirit Damage.
* **`Raven's Shadow`:** Commands immortal **Ravens** (scaling simultaneously with *Minion* **and** *Projectile* modifiers), stacks **`Pecked`** (up to 10x for critical bursts), flies in **`Flock Form`**, replaces Rune Shield with uncapped **`Raven's Veil`**, and places **`Ravens' Nest`** on the passive tree to turn notables into empowered jewel sockets.

---

## 5. Craft Tree (16 Professions & Best QoL Masteries)

In `v7.5.7`, the **Craft Tree** fog of war is removed: every sector is visible from level 1. Connect nodes outward from the center (`1 Craft Point` per node + `1 Craft Point` to pick a Mastery option). *[See every single Craft Mastery & Notable in `catalogs/craft-tree.md`](./catalogs/craft-tree.md).*

### How to Level All 16 Professions
1. **`Miner`:** Break rock chunks or ore veins (only the final hit breaking a section grants XP).
2. **`Smith`:** Craft/upgrade/repair metal/stone/obsidian gear and smelt bars in `Smelter` / `Blast Furnace` (full XP for first 60 bars/hour, 20% thereafter).
3. **`Armorer` (*Tanner*):** Craft/upgrade/salvage leather/hide/bone/linen gear (Bows, Crossbows, and Clubs always count!) and spin `Linen Thread` (60/hour full XP).
4. **`Runecarver`:** Craft/upgrade magic gear (`Refined Eitr`) and craft Runes/items at the **`Rune Carver Table`**.
5. **`Woodcutter`:** Fell standing trees (chopping fallen logs does not award profession XP).
6. **`Builder`:** Place building pieces that stand for 10 min, repair monster damage, dismantle natural ruins, and craft wood-only gear.
7. **`Cook`:** Cook at `Cauldron` / `Food Preparation Table` or collect cooked meat before it burns.
8. **`Brewer`:** Collect finished `Fermenter` batches and craft **Weapon Oils**.
9. **`Farmer`:** Harvest crops you planted yourself.
10. **`Forager`:** Pick wild berries, mushrooms, flowers, branches, stones, flint, tar, and sulfur.
11. **`Hunter`:** Slay wild beasts (boars, deer, necks, wolves, bears, lox, hares, asksvin, birds, bats, drakes, serpents, bonemaws).
12. **`Herder`:** Tame animals, breed offspring, and feed hungry tamed beasts.
13. **`Fisher`:** Catch fish with a `Fishing Rod` (or pick up stranded species for the first time).
14. **`Pathfinder`:** Travel on foot, gliding, or flying across newly explored terrain (boats and portals excluded).
15. **`Shipwright`:** Sail at a ship's rudder and build ships.
16. **`Delver`:** Open world chests for the first time and loot stands/chests in dungeons and `Halls of Oaths`.

### 🏆 Top QoL Craft Masteries (Search These Exact Names in `P` -> Craft Tree!)
* **`Grave Tether`:** On death, you **keep all equipped gear, hotbar weapons/shields, food slots, and Tool Slots**, and your grave stays marked on the map until emptied!
* **`Magic Purse`:** Adds a weightless coin purse next to your inventory whose `Coins` are **kept on death**!
* **`Nearby Chests (equipment)` / `Nearby Chests (supplies)` / `Nearby Chests (building)`:** Craft, upgrade, and build pulling materials directly from nearby chests!
* **`Tidy Pack`:** Unlocks **`L`** (*Stack nearby*, `10 m`) and **`K`** (*Sort bag*).
* **`Ore Portals`:** Teleport ores, bars, and runic alloys after defeating that biome's boss, paying a **25%** metal toll (`Ore portal toll = 0.25`).
* **`Portal Web`:** Stepping into any portal opens the world map showing **all portals in the world** so you can click any destination!
* **`Field Portal`:** Build and dismantle portals anywhere without a `Workbench` (packs into a **`Packed portal`**).
* **`Chest Feed`** & **`Loom Chain`:** `Smelters`, `Charcoal Kilns`, and `Spinning Wheels` auto-pull ore/wood/flax from nearby chests (`6 m` base; aim and `Shift + Scroll` to resize).
* **`Broad Sowing`:** Plant in grids up to **15×15**! With `Cultivator`, use `Shift + Q/E` for rows/columns, `Q/E` for pivot, `Scroll` to rotate (`7.5°`), `Shift + Scroll` for spacing. *(Pair with **`Cuttings`** for 6% wild berry/mushroom/herb seeds + **`Any Soil`** + **`Tight Beds`**!).*
* **`Open Shipyard`** & **`Salvage Float`:** Dismantling a ship away from a `Workbench` creates a portal-friendly **`Packed ship`** crate (including cargo!). Sunken ships/items float in a map-marked crate.
* **`Any Beast`**, **`Any Saddle`**, **`Beast Bearer`** & **`Beast Portal`:** Tame deer, bears, necks, and hares; ride beasts bareback (`Ctrl + E`); carry small pets through portals (`Ctrl + E`); following pets enter portals and dungeons with you. *(Command your dedicated **Companion** with `Leader's Horn`).*
* **`Master's Mark`** & **`Fitted Set`:** Upgrade Weapons and Armour **+1 Quality above the vanilla maximum**!
* **`Balanced Blade`** (+10% weapon damage), **`Fitted Plate`** (+10% heavy armour), **`Balanced Grip`** (-10% attack stamina) & **`Padded Fit`** (-25% light armour weight): independent `25%` chance on craft/upgrade to permanently stamp the bonus!
* **`Second Sweep`:** World chests you emptied automatically **refill every few in-game days** with fresh biome loot!
* **`Every Door`** (*Delver*): Automatically opens and closes built and dungeon doors as you walk through (if you carry the key).
* **`Sleep by the Fire`:** Sit (`X`) by a campfire at night to sleep until dawn with no bed or roof required!

---

## 6. Skill Board (Skill Gems, Support Gems, Trigger / Meta Gems & Auras)

Open the **Skill Board** (`P`) to socket active attacks, spells, supports, triggers, curses, and auras on a hexagonal grid. *[See all 203 Gems in `catalogs/skill-gems.md`](./catalogs/skill-gems.md).*

1. **The 3 Uncut Gem Drops:**
   * **`Uncut Skill Gem`:** Cuts into melee/ranged *Techniques*, *Spells*, *Auras*, or *Curses* (e.g., `Heavy Strike`, `Cyclone`, `Crossing Cuts`, `Flurry of Steel`, `Blade Dash`, `Fan of Knives`, `Cleave`, `Haul`, `Rage Whirl`, `Quake`, `Bonebreaker`, `Rapid Thrusts`, `Barrage`, `Scatter Bolt`, `AP Rounds`, `Firestorm`, `Frostbolt`, `Arc`, `Storm Orb`, `Comet`, `Volatile Dead`, `Ragnarok Brand`, `Rot Brand`, etc.).
   * **`Uncut Support Gem`:** Cuts into support modifiers affecting adjacent gems (`Chain`, `Duration`, `Economy`, `Echo`, `Buildup`, `Ailment Burst`, etc.).
   * **`Uncut Trigger Gem`:** Cuts into **Meta / Trigger Gems** (`On Hit`, `On Critical Hit`, `On Block`, `On Parry`, `On Ignite / Shock / Freeze`, `On Bleeding / Burning Kill`, `Storm Crown`, `Circle of Gifts`).
   * *How to cut or level:* **Right-Click** an Uncut Gem in your bag to cut a new gem **or** add `+1 Level` to an existing gem of lower level *(higher gem levels increase power AND Stamina/Eitr cost!)*.
2. **Hex Adjacency & Board Capacity:**
   * **No linking currency needed:** Simply place two compatible gems in **adjacent hexes sharing an edge**!
   * Stay within total board **Capacity** (exceeding Capacity disables the board). Locked cells open by completing their tooltip deed or spending an **`Awakening Chisel`**.
3. **The 3 Weapon Skill Button Rows (Above the Board):**
   * **Row 1 = Hotbar Slot `1` weapon** | **Row 2 = Hotbar Slot `2` weapon** | **Row 3 = Hotbar Slot `3` weapon**.
   * Each row binds **Left-Click**, **Middle-Click**, and **Right-Click**.
   * **Crucial:** Manual attacks and spells placed on the board **only fire if assigned to one of these buttons**! *(Assigning a skill to Right-Click replaces Block while holding that weapon).*
4. **How Meta / Trigger Gems Work (Auto-Casting):**
   * Place a **Trigger Gem** next to a **Spell Gem**.
   * It **reserves Eitr** based on adjacent spell costs, builds **Energy** on hit/crit/block, and **auto-casts the spell with any weapon**!
   * **Key `v7.5.4+` Rule:** Self-cast spells cost **Eitr + Stamina**. Meta-triggered spells cost **only Eitr (zero Stamina)**!
5. **Granted Skills (Bottom Tray):** Staves, **`Sceptre of the Pious`** (grants **`Smite`**), **`Siege hammer`** (`Siege Ballista`), and certain Uniques spawn free gems in the bottom tray — drag them onto the board to link Supports!

---

## 7. Exact Combat Math, Defences & Ailments

### 7.1 Damage Formula (*Increased* vs *More*)
$$\text{Final Damage} = (\text{Base} + \text{Flat}) \times \text{Skill Factor} \times \left(1 + \sum \text{Increased \%}\right) \times \prod \left(1 + \text{More \%}\right)$$
* **`Increased` (`% increased`):** Additive with all other `increased` modifiers.
* **`More` (`% more` or `×`):** Independent multiplicative buckets.
* **Damage Conversion:** Occurs before `%` scaling; converted damage benefits from modifiers to **both the source and destination damage types**.
* **Movement Speed × Stamina:** Every **+1%** Movement Speed above 100% increases sprint Stamina drain by **+3.33%** (offset by `Reduced run stamina cost` down to a 15% floor).
* **Effective Range (Bows vs Crossbows):** Bows deal 100% damage up to **12 m**, falling off to **20%** at **28 m** (scaled by *Effective Range*). **Crossbows deal 100% damage at any distance** and convert `Additional Projectiles` into **extra Loaded Bolts in the magazine**!

### 7.2 Exact Order of Defences (Incoming Hit Pipeline)
1. **`Evasion Rating` (Passive Dodge):** Checked against Enemy Accuracy ($\text{Acc} = 30 + 0.48 \times \text{Lvl} \times (1 + 0.15 \times \text{Stars})$).
   * Chance: $\frac{\text{Evasion}}{3 \times \text{Acc}}$ (150% pre-decay cap). Each evade multiplies subsequent chance by **0.8x** until **8 s** without being attacked.
   * **Stamina Cost:** Passive evasion drains **4% to 18% of Max Stamina** depending on hit weight!
2. **`Glancing Blows`:** Every character has a **25% base chance** to reduce unblocked hit damage by **35%** (subject to the 60% generic damage-reduction cap, `DamageTakenFloor = 0.4`).
3. **`Fortification`:** `-2%` hit damage taken per stack (base `5` stacks = `-10%`, lasts `4 s`).
4. **`Endurance` (*Steadfast*):** Reduces by **20% base** (75% cap) the portion of any hit or DoT below your *Endurance Threshold*.
5. **`Resistances` (Fire, Frost, Lightning, Poison, Spirit):** **75%** default cap (`+Max Resistance` raises cap; `Blast Resistance` hard-capped at 75%).
   * **Vanilla Monster Immunities Removed:** Vanilla "Immune" monsters now have only **50% resistance** (*Very resistant* = 30%, *Resistant* = 20%, *Slightly* = 10%), and **no monster resists Spirit Damage** (undead, ghosts, and Charred take bonus Spirit damage)!
6. **`Block / Parry`** & **`Armour`:** Shields passively grant `Armour` equal to **25% of Base Block Power**. Monsters from Mountains onward also have physical Armour (shredded with Blunt!).
7. **`Rune Shield` (*Energy Shield*):** Blue buffer over Health (granted by `Mage Armor` and magic Wards: `Amber Ward`, `Briar Ward`, `Mire Ward`, `Crystal Ward`, `Norn Ward`, `Seeker Ward`, `Ember Ward`, `Elder Eye Ward`).
   * **Warning:** **Poison and Spirit Damage bypass `Rune Shield` directly to Health** (unless using keystones like `Soul Vessel`)!
   * Recharges after **5 s** without taking damage or evading at `10 + 6% of max` per second.
8. **`Leech` (Life / Eitr / Rune Shield):** Each hit creates a `2%/s` leech instance, stacking up to **20% of maximum per second**.

### 7.3 Exact Ailment Mechanics
*(Base Ailment Threshold = **62.5%** of target base HP; **Low Life / Resource** = **≤ 35%**; **Full** = **≥ 99%**).*

| Ailment | Damage Type | Application Rule | Exact Code Values |
| :--- | :--- | :--- | :--- |
| **`Burning` (*Ignite*)** | **Fire** | *Flammability* layers for `8 s` (20% per threshold; Tar +30%, `Wet` halves). Chance = sum of layers. | **25% of Fire hit per second** for **4 s**. *(While `Chilled`, Burning damage pauses while duration keeps ticking!)* |
| **`Chill`** | **Frost** | Progressive *Ailment Gauge*. | Slows **Action Speed** (attack, cast, movement) and pauses `Burning`. Decays without Frost hits. |
| **`Shock`** | **Lightning** | *Conductivity* layers for `8 s` (25% per threshold). Chance = sum of layers. | Target takes **+20% increased damage from all sources** (scales up to **+50%**) and extra stagger for **3 s**. |
| **`Bleeding`** | **Slash** *(Pierce 50% if enabled)* | **0% base chance!** Requires `% chance to bleed`. | **20% of Slash hit per second** for **4 s**, **bypassing Armour**. |
| **`Poison`** | **Poison** *(Non-Elemental)* | **0% base chance!** Requires `% chance to poison` (>100% applies multiple stacks). | **15% of Poison hit per second** for **4 s**. Stacks up to **3 base stacks** per player (+`Limit`). |
| **`Impale`** | **Pierce** | Chance on piercing hit. | **+5% Physical Damage taken per stack**, up to **5 base stacks** (+25%), lasts **8 s**. |
| **`Armour Break` (*Corrosion*)** | **Blunt** | Progressive bar from 1st Blunt hit. | Shreds target physical Armour for all attackers (applies to the triggering hit too!). |
| **`Execute`** | Any Direct Hit | Instantly kills at HP ≤ threshold. | Enemy rarity multiplier: Common `100%`, Magic (1–2★) `75%`, Rare (3–4★) `50%`, Unique (5★+)/Boss `33.3%`. |

---

## 8. Loot, Rarities & Complete Runic Crafting

### 8.1 Loot Rules, How to Read Tooltips (`1P + 1S` vs `3P + 3S`), Rarity & Azurite Mining
* **Item Rarities & Affix Slot Limits (`P` = `Prefix`, `S` = `Suffix`):**
  * **`Common` (White):** `0P + 0S` (`0` random modifiers — freshly crafted at a `Workbench`/`Forge`).
  * **`Magic` (Blue):** `1–2` modifiers, capped at **at most `1 Prefix + 1 Suffix` (`1P + 1S`)**. A Magic item can never roll 2 Prefixes or 2 Suffixes!
  * **`Rare` (Yellow):** `3–6` modifiers, capped at **at most `3 Prefixes + 3 Suffixes` (`3P + 3S`)** *(Rare `Jewels` & `Trinkets`: `3–4` modifiers, max `2P + 2S`)*.
  * **`Unique` (Orange):** Fixed custom name and unique mechanics (e.g., `Millstones of the Thornwall`); repaired for **`5 Azurite Dust`** at `Rune Carver Table` or `Runic Anvil`.
  * **`Legendary` (Red):** Fused from 1 `Rare` + 1 `Unique` at the `Looking-Glass Anvil`.
  * *(Note: **`Base properties` / Implicits** at the top of Rings, Belts, and Crossbows **do NOT count** toward `P` or `S` slots, whereas **1 `Enchantment`** from the `Rune Carver Table` **does occupy** 1 open `P` or `S` slot!)*
* **How Item Names & Affix Tiers Appear In-Game (`Hold Alt` on Any Tooltip!):**
  * Unlike Diablo or EpicLoot (which rename the item title to *"Shield of the Undying"*), in **Path of Valheiman** **Magic** and **Rare** items **keep their exact base equipment name** on the top header (e.g., **`Iron Buckler`**, **`Silver Sword`**, **`Briar Ward`**) and display a colored **`Magic Shield`** or **`Rare Sword`** subtitle underneath. Only **`Unique`** items get bespoke names!
  * **Hold `Alt`** while hovering an item to reveal the gray slot & tier badge next to every modifier — e.g., **`P T3`** (`Prefix Tier 3`) or **`S T4`** (`Suffix Tier 4`) — where **`T1` is the lowest tier (Lvl 1)** scaling up to **`T8` (Lvl 320)** and **`T0` (Exalted/Special)**!

#### Authentic In-Game Tooltip Examples (Holding `Alt`)
```text
┌──────────────────────────────────────────────────────────┐
│  Iron Buckler                              (Blue · Magic)│
│  Magic Shield · Item level 43 · Potential 65 / 65        │
├──────────────────────────────────────────────────────────┤
│  MODIFIERS (1P + 1S — Maximum cap on a Magic item!)      │
│  • 28% increased item block power                  [P T3]│
│  • +15% to poison resistance                       [S T3]│
└──────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────┐
│  Silver Sword                             (Yellow · Rare)│
│  Rare Sword · Item level 77 · Potential 50 / 65          │
├──────────────────────────────────────────────────────────┤
│  MODIFIERS (3P + 3S — Full 6-mod Rare item!)             │
│  • 29% increased item damage                       [P T4]│
│  • Adds 16–21 frost damage                         [P T4]│
│  • 27% increased ailment buildup while wielding    [P T4]│
│  • +2.8% to item critical strike chance            [S T4]│
│  • 14% reduced stamina cost of attacks             [S T4]│
│  • +12 Strength                                    [S T4]│
└──────────────────────────────────────────────────────────┘
```
> **Pro Crafting Tip (`P` vs `S` Blocking):** If your `Silver Sword` above had only `2 Prefixes` and all **`3 Suffixes` full**, using a **`Great Rune of Ascent`** (+1 property) or applying a `Rune Carver Table` **Enchantment** is **guaranteed to roll a `Prefix`**! Conversely, to remove a bad Suffix without risking your great Prefixes, apply **`Unbinding Glyph of Suffixes`** at the `Runic Anvil`.

* **Drop Gate (`Equipment drop gate = 0`):** Base item types only drop as loot once you have **unlocked their crafting recipe**!
* **Mimic Chests:** Unopened chests have a **5% chance in dungeons** and **2.5% outdoors** to ambush you as a Mimic!
* **Mining `Azurite`:** Locate **`Azurite veins`** / **`Rune veins`** (Black Forest onward; abundant in Mountains above 100m). **Pickaxes do NOT work!** Craft a **`Bronze Rune Chisel`**, **`Iron Rune Chisel`**, **`Black Metal Rune Chisel`**, or **`Flametal Rune Chisel`**, then grind raw Azurite in the **`Azurite Kiln`**.

### 8.2 All Runes & Punches (Right-Click in Bag)
*(Work on Equipment and packed `Halls of Oaths` Maps!)*

| Item Name | Exact Effect |
| :--- | :--- |
| **`Rune of Insight`** | Identifies an unidentified item. |
| **`Rune of Spark`** | Upgrades a **Common** item to **Magic** with 1 property. |
| **`Rune of Weaving`** | Adds a 2nd property to a 1-property **Magic** item. |
| **`Rune of Change`** | Reforges a **Magic** item with 1–2 random new properties. |
| **`Great Rune of the Jarl`** | Upgrades a **Magic** item to **Rare** and adds +1 property (Lvl 43+). |
| **`Great Rune of Ascent`** | Adds **+1 random property** to a **Rare** item with an open affix slot (Lvl 43+). |
| **`Great Rune of Oblivion`** | **Removes 1 random property** (respects sealed affix; Lvl 43+). |
| **`Great Rune of Fate`** | Rerolls explicit modifier numeric values within their tiers (Lvl 77+). |
| **`Great Rune of First Essence`** | Rerolls **Implicit** numeric values *(on an unstacked Halls Room item, rerolls room type within the same biome!; Lvl 77+)*. |
| **`Rune of the Crimson Seal`** | **Permanently seals** 1 random property on a full **Rare** item (sealed Enchantments convert into permanent normal properties!). |
| **`Rune of Corruption`** | Unpredictably corrupts an item and locks further crafting (exact weights in Section 8.5). |
| **`Tear of the Nameless`** | *(Mirror of Kalandra equivalent!)* Creates an identical **`Reflected`** copy of a non-Unique, non-Corrupted, non-Reflected item. |
| **`Runic Punch`** | Rerolls socket count (0–3): **35% chance for `+1` socket**, **65% for `-1` socket** *(requires empty normal sockets; socketed Sigils can only be overwritten)*. |
| **`Divine Punch`** / **`Corrupted Punch`** | Recolors normal sockets into **Divine Sockets** (**+50% Sigil power!**) or **Corrupted Sockets**. |
| **`Rune of the Blood Challenge`** | Offer at a Boss Altar or **`Altar of Summoning`**: next summoned boss spawns with **+1 Star** (stacks up to **+5 Stars**!). |
| **`Great Rune of Awakening`** | Use next to a completed **`Rune Monolith`**, cleared Dungeon entrance, or Fortress to **reset and re-awaken** the fight and loot! |
| **`Great Rune of Return`** | Teleports you home. |
| **`Rune of the Open Gate`** | Clears the cooldown on a **`Halls of Oaths`** gate immediately. |
| **`Rune of Renewed Trade`** | Right-click while shopping to refresh **Haldor (`Finds`)**, **`Sigrid Far-Road`**, or **`Hallvard Stone-Tally`**! |
| **`Rune of Guise`** / **`Rune of Resurrection`** | Applies visual transmog / Revives a fallen ally. |

### 8.3 `Runic Anvil`: Step-by-Step Workflow, `Potential`, Uncommon Alloys & All 16 Glyphs
> [!TIP]
> **Common Question — Do I NEED Uncommon Ore (`Alloys`) to upgrade gear on the `Runic Anvil`?**
> **NO!** Standard item quality upgrades (`Quality 1 → 2 → 3 → 4`) still happen at your **`Workbench` / `Forge` / `Black Forge`** using regular metals. The **`Runic Anvil`** is specifically for **forging and editing magic `Prefixes` and `Suffixes`**:
> 1. **Forging WITHOUT Alloys (Raw `Forge`):** Place any eligible `Common`, `Magic`, or `Rare` item on the `Runic Anvil` with just `Azurite Dust` and click **`Forge`** → it immediately becomes a **full 6-mod `Rare` (`3P + 3S`)** (`2P + 2S` on Jewels/Trinkets) with completely random properties!
> 2. **Target-Forging WITH Alloys (`Uncommon Ore` → `Alloy`):** Slotting 1 or more **Alloys** before clicking **`Forge`** costs **0 extra `Potential`** and makes matching affix families **5x more likely (~1/3 of rolls)**! *(Upgrades **`Iron Vise`**, **`Silver Matrix`** + Runecarver mastery **`Runic Vise`** unlock up to **4 anvil slots**).*
> 3. **Surgical Upgrades WITHOUT Reforging (`Apply glyph`):** Place a **Main Glyph** by itself (no Alloy) and the button switches to **`Apply glyph`** — letting you add **`+1 Quality`** (`Glyph of Brokkr`), **`×1.25 Durability`** (`Reinforcing Glyph`), **`+5 Item Level`** (`Glyph of Ascension`), or strip 1 bad affix (`Sifting Glyph` / `Unbinding Glyph`) **while keeping your existing modifiers intact**!

Normal/Magic/Rare gear starts with **65 Potential** (`BaseDust = 30 Azurite Dust`, **5% base Critical Craft chance** halving Potential cost). At 0 Potential, the item works normally but can no longer be crafted on the `Runic Anvil`.

* **Uncommon Ores -> Alloys (Smelt 1:1 in `Smelter`):** Adding an **Alloy** on the **`Runic Anvil`** costs **0 Potential** (`+5` or `+8 Azurite Dust`) and makes matching affix families **5x more likely (~1/3 of rolls)**:
  * **`Ember Steel`** (`Hot Iron Ore` — Fire) | **`Rime Steel`** (`Frost Iron Ore` — Frost) | **`Elemental Alloy`** (`Thunder Copper Ore` — Elemental) | **`Bog Bronze`** (`Bog Scrap` — Poison/DoT) | **`Barrow Silver`** (`Barrow Silver Ore` — Spirit/Minions) | **`War Steel`** (`Scarlet Tin Ore` — Physical/Melee) | **`Flying Rune Alloy`** (`Arrow Copper Ore` — Projectiles/Ranged) | **`Whisper Silver`** (`Whisper Silver Ore` — Spells/Eitr) | **`Bastion Alloy`** (`Heavy Tin Ore` — Defences/Block) | **`Ancestral Alloy`** (`Runebearing Copper Ore` — Attributes/Resources/Craft) | **`Wayfarer Alloy`** (`Wind Tin Ore` — Movement/Speed).

* **All 16 `Runic Anvil` Glyphs:**

| Glyph Name | First Biome | `Runic Anvil` Effect |
| :--- | :---: | :--- |
| **`Glyph of Three Knots`** | Meadows | Forges **4 properties instead of 6** (2P + 2S), making the **highest available tier 2x more likely**. |
| **`Glyph of the Norns`** | Black Forest | Rolls numeric values **twice** within each tier and keeps the higher roll. |
| **`Glyph of Cleansing`** | Black Forest | Strips **all** prefixes and suffixes while keeping base, quality, and sockets. |
| **`Reinforcing Glyph`** | Black Forest | Permanently multiplies item **Max Durability by ×1.25** per use! |
| **`Glyph of the Depths`** | Swamp | Makes rare low-weight properties **3x more likely** when forging. |
| **`Glyph of Ascension`** | Swamp | Raises **+5 Item Level** up to cap (unlocking higher affix tiers!). |
| **`Unbinding Glyph of Prefixes`** / **`Suffixes`** | Swamp | Removes **1 random Prefix** (or **1 random Suffix**). |
| **`Glyph of Echo`** | Mountain | **35% chance** to preserve each other Alloy and Glyph used in the action. |
| **`Glyph of Delay`** | Mountain | **30% chance** to spend **0 Potential** on the action! |
| **`Glyph of Memory`** | Plains | Preserves **1 random existing property** when reforging. |
| **`Sifting Glyph`** | Plains | Guaranteed to remove a property of the **weakest tier** on the item! |
| **`Glyph of Tempering`** | Mistlands | When forging with Alloys, rolls **tier twice** on alloy-themed properties and keeps the better tier. |
| **`Glyph of the Last Heat`** | Mistlands | Rolls alloy-themed tiers **3 times** (or gambles 50% upgrade tiers / 50% burn Potential). |
| **`Glyph of Brokkr`** | Ashlands | Permanently adds **+1 Quality** while keeping all existing properties! |
| **`Glyph of the Void`** | Deep North | **25% chance** to add a **Phantom Socket** beyond the 3-socket cap! (2nd: `8.3%`, 3rd: `2.8%`). |

### 8.4 Enchantments at the `Rune Carver Table` (Scrolls T1–T5 & T0)
* Drop **`Scroll of Enchantment`** (biome-themed), **`Scroll of Ancient Will`** (Boss-exclusive enchantments), and **`Scroll of Exalted Enchantment`** (8% from high bosses, unlocks special **Tier `T0`**!).
* Every Common, Magic, or Rare item holds **1 Enchantment** in an open Prefix/Suffix slot (removal costs **`10 Azurite Dust`**).
* **Costs:** `T1` = 20 `Azurite Dust` | `T2` = 40 Dust | `T3` = 70 Dust | `T4` = 110 Dust + 10 `Divine Azurite Dust` | `T5` = 160 Dust + 25 Divine Dust | **`T0`** = 250 Dust + 60 Divine Dust.

### 8.5 Essences, Sigils, Lord's Brands & Corruption
* **4 Stages (`Faded` -> `Smouldering` -> `Raging` -> `Undying`):**
  * **Elemental Essences** (`Essence of Fire / Frost / Lightning / Poison / Spirit`): **100% drop** from monsters bearing a matching elemental modifier! Merge **5 matching** at `Rune Carver Table` to tier up.
  * **Boss Essences** (`25%` from Bosses): Add 1 Boss-exclusive property ignoring Item Level!
  * **Sigils:** Crafted from `1 Blank Runestone + 1 Essence + Azurite/Divine Dust`. Stage power: `Faded` **30%**, `Smouldering` **45%**, `Raging` **65%**, `Undying` **100%** (+50% more in a **Divine Socket**!).
* **Lord's Brands (`25%` from Bosses):** Ascends an item's base to the next biome tier, or ascends an entire biome at an **`Altar of Power`**!
* **`Rune of Corruption` Outcome Weights:** `~30%` no change (Corrupted tag) | `~20%` rerolls values (±20%, 15% chance to lose 1 affix) | `~17%` **fills all empty slots into a 6-mod Rare** | `~15%` **grants a powerful Corrupted Implicit** (+1 quality, +25% all affixes, +25% sigil power, +1 socket, etc.) | `~8%` shifts all affix tiers ±1 | `~5%` transforms into another item of same base | `~5%` **destroys the item**!

---

## 9. World Encounters, New Bosses & Merchants

### 9.1 `Rune Monoliths` & Bosses **`Rungard`** and **`Morgrim`**
* **30 `Rune Monoliths`** spawn per world (`600 m` apart). Up to **12** award **+3 Passive Tree Points each** (`36 points`!).
* Survive **100 seconds** (80s in Meadows) inside the dome or clear all waves early.
* Normal Monoliths drop **`Visage of the First Warden`** (5 at **`Altar of Summoning`** summon **`Rungard, the Thousand-Faced Warden`**). Blighted Monoliths drop **`Corrupted Visage of the First Warden`** (5 summon **`Morgrim, the Shattered Lord`**). **Bring a Pickaxe** for their petrified phase!

### 9.2 `Blight Mist`, Pacts & **`Mist Mother`**
* Red fog lasting **3 in-game days** (timer pauses while a player is inside). Seal up to 7 **`Altar of the Pact`** shrines for massive loot multipliers, fill the mist bar to **100%**, and summon **`Mist Mother`** at **`Altar of the Mist Mother`** (+4 Tree Points on 1st kill).

### 9.3 `Looking-Glass`, **`The Reflection`** & **`Great Looking-Glass`** (Legendary Items)
* **`Looking-Glass`:** World mirrors (+5 monster levels). Boss **`The Reflection`** requires leaving mist clouds within **9s**, shattering his hidden glass spike, and **halting attacks during his Guard** (60–100% damage reflect!).
* **`Great Looking-Glass` (Forging LEGENDARY Gear):** **15%** of wild mirrors spawn as a **`Great Looking-Glass`** containing a single-use **`Looking-Glass Anvil`**. Place **1 `Rare` item** (≥50 Potential, uncorrupted) + **1 matching `Unique` item**, click **1 guaranteed Unique property** (optional extras at `40%`, `16%`... with +50% harder waves each), and **survive 60 seconds** to fuse a **`Legendary`** item!

### 9.4 `Halls of Oaths` (`Book of the Halls` — Room Map System)
* **1 entrance per biome** (marked by Boss Vegvisirs). Inside sits merchant **`Hallvard Stone-Tally`**, free repair bench, and **`Book of the Halls`**: connect room tiles (`Armory`, `Treasury`, `Forge`, `Ore Hall`, `Gemcutter's Hall`, etc.) on the `8×8` grid from entrance to a top-row **`Boss Room`** (`Brenna's Hall`, `Geirrhafa's Hall`, `Hall of Zil and Thungr`, `Lord Reto's Hall`), **Pack Map**, roll map affixes with **Runes**, and **Launch** to unlock the **`Ascension Altar`**!

### 9.5 `Sealed Ships`, `Forgotten Treasure Maps`, Merchants & `Altar of Power`
* **`Sealed Ship`:** Stranded longships (`80 m` radius) with themed wave encounters.
* **`Forgotten Treasure Map`:** **Right-Click** to overlay the torn map onto your World Map (`M`), align coastlines/contours (`<250 m` pulses, `<12 m` auto-marks), and dig `0.6 m` with a Pickaxe for **12x Boss loot**!
* **Merchants:** **Haldor (`Finds` tab — 5% Unique chance)**, **`Ragn Bone-Lot`** (coin gambler), **`Sigrid Far-Road`** (visits your base every ~5+ days selling gear/ores/maps), and **`Keeper of Forgotten Sagas`** (wilderness wanderer gifting **1 free Unique out of 6**!).
* **`Altar of Power`:** Revealed on biome boss kill; offer trophies (+10% biome monster power/loot up to 5x) or a **Lord's Brand** to ascend the biome.

---

## 10. Quick Summary of Unique Gear & Unique Jewels (Where They Drop)

> [!TIP]
> Every Unique drop table gets a hidden **3x drop-rate boost** (`loot.first-unique-boost = 3`) until that table drops its first Unique on your world!
> **For all 46 Unique Gear items and 36+ Unique Jewels with exact prefab IDs, implicits, affix ranges, and flavor texts, open [`catalogs/uniques-and-jewels.md`](./catalogs/uniques-and-jewels.md).**

* **Target-Farmable Boss & Encounter Uniques:**
  * **Star Greydwarfs (60★ total):** `Ring of the First Swarm`
  * **`Eikthyr`:** `Knuckles of the Thunderer`, `Trail of the First Antler` (Jewel)
  * **`The Elder`:** `Amber of the First Root` (Jewel)
  * **`Sunken Crypts` / `Brenna`:** `Gravedigger's Needle`
  * **`Bonemass`:** `Millstones of the Thornwall`, `Thorn Within the Band`, `Choir of the Unburied` (Jewel)
  * **`Frost Caves`:** `Moment Between Runes`
  * **`Moder` / `Geirrhafa`:** `Bell Beneath the Mountain`, `Tracks Above the Snow`, `Grain Beneath the Ice`, `Circlet of Frozen Embers`, `Heart of the Mountain Mother` (Jewel)
  * **`Yagluth`:** `Forge Beneath the Ribs`, `Ember Under the Tongue`, `Dead Crown Shard: Flesh / Breath / Spirit / Veil` (Jewels)
  * **`Rune Monoliths` / `Rungard` / `Morgrim`:** `Crown of the Last Shepherd`, `Staff of the Lower Sky`, `Salt of the Shared Wound`, `Covenant of the Unbroken`, `Door Without a Threshold`, `Eye Between Worlds`, `Heart of the Elder Runes`, `Heart of the Fallen Runes`
  * **`Blight Mist` / `Mist Mother`:** `Censer of the Forgotten Name`, `Hood of Two Sentences`, `Unread Verdict`, `Womb of Corruption`, `Tear of the Mist Mother`
  * **`Dvergr` Chests & `The Queen`:** `Four Voices of the Forge`, `Cord of Belated Thunder`, `Memorial Knot`, `Whisper of Niflheim` (Jewel)
  * **`Charred Fortress`, `Lord Reto` & `Fader`:** `The Last Rank`, `Hammer of the Patient Master`, `Oath of Embers`, `Circlet of Emerald Flame` (Jewel)
  * **`Looking-Glass` & `The Reflection`:** `Measure of the Nameless`, `Edge of the Unassailable`, `Bulwark of the Last Breath`, `Shroud of the Half-Living`, `Right of the Only One`, `Wraps of the Erased`, `Name in Silence`, `Answer from Mist`, `Renunciation of Strength / Dexterity / Intellect`, `Vow of the Looking-Glass`, `Perfected Vow of the Looking-Glass`
  * **High-Value Global Chase Uniques:** `Hel's Tribute` (*Headhunter* belt, Lvl 25+), `Kvasir's Blood` (*Mageblood* belt, Lvl 80+), `Barrow Volley` (Skeleton Archers jewel), `Seidr of the Silent` (Skeleton Mages jewel), `The Empty Throne`, `Three Faces of Delusion`.
