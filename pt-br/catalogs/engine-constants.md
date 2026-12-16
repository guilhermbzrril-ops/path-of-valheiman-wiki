# Todas as 1.391 Constantes Internas do Motor (`PathOfValheiman.dll` Knobs)

> Valores exatos extraídos via `Mono.Cecil` diretamente dos construtores IL de `PathOfValheiman.dll` (`v7.5.7`). Útil para theorycrafting avançado e verificação de fórmulas.

| Classe C# | Knob Key | Valor Padrão | Descrição Interna no Código |
| :--- | :--- | :---: | :--- |
| `BlightPacts` | `blight.shrine.area` | `65000` | Blight Mist pacts: square metres of mist per Altar of the Pact (one pact each) |
| `BlightPacts` | `blight.shrines.max` | `7` | Blight Mist pacts: most Altars of the Pact in one mist |
| `BlightPacts` | `blight.pact.tithe.bonus` | `0.4` | Old pact Blood Tithe: item quantity of kills in the mist |
| `BlightPacts` | `blight.pact.tithe.danger` | `0.2` | Old pact Blood Tithe: more damage of the mist's creatures |
| `BlightPacts` | `blight.pact.gilded.bonus` | `0.6` | Old pact Gilded Rot: item rarity of kills in the mist |
| `BlightPacts` | `blight.pact.gilded.danger` | `0.3` | Old pact Gilded Rot: more health of the mist's creatures |
| `BlightPacts` | `blight.pact.teeming.bonus` | `0.25` | Old pact Crowned Host: item quantity of kills in the mist |
| `BlightPacts` | `blight.pact.teeming.danger` | `1` | Old pact Crowned Host: stars added to the mist's new creatures |
| `BlightPacts` | `blight.pact.bitter.bonus` | `0.45` | Old pact Bitter Harvest: item rarity of kills in the mist |
| `BlightPacts` | `blight.pact.bitter.danger` | `0.15` | Old pact Bitter Harvest: increased damage taken by players inside |
| `BlightPacts` | `blight.pact.famine.bonus` | `0.3` | Old pact Red Famine: item quantity of kills in the mist |
| `BlightPacts` | `blight.pact.famine.danger` | `0.5` | Old pact Red Famine: reduced health regeneration of players inside |
| `BlightPacts` | `blight.pact.hoard.bonus` | `0.35` | Old pact Hoarder's Folly: item quantity and rarity of kills in the mist |
| `BlightPacts` | `blight.pact.hoard.danger` | `0.25` | Old pact Hoarder's Folly: more health and damage of the mist's creatures |
| `BlightPacts` | `blight.gift.quantity` | `0.3` | Blight pact gift Bountiful Tithe (tier 2): item quantity of kills in the mist |
| `BlightPacts` | `blight.gift.rarity` | `0.5` | Blight pact gift Gilded Tithe (tier 2): item rarity of kills in the mist |
| `BlightPacts` | `blight.gift.gear` | `0.6` | Blight pact gift Armoury Tithe (tier 2): increased equipment drops of kills in the mist |
| `BlightPacts` | `blight.gift.currency` | `0.6` | Blight pact gift Coffer Tithe (tier 2): increased currency drops of kills in the mist |
| `BlightPacts` | `blight.gift.gold` | `10` | Blight pact gift Coin Tithe (tier 1): chance (percent) of a pile of coins per kill in the mist |
| `BlightPacts` | `blight.gift.jewels` | `1` | Blight pact gift Jewel Tithe (tier 1): increased jewel drops of kills in the mist |
| `BlightPacts` | `blight.gift.glyphs` | `1` | Blight pact gift Carver's Tithe (tier 1): increased glyph chance of kills in the mist (elites and bosses roll glyphs) |
| `BlightPacts` | `blight.gift.glyph` | `1.5` | Blight pact gift Glyph Tithe (tier 2): chance (percent) of an extra glyph per kill in the mist |
| `BlightPacts` | `blight.gift.rune` | `1` | Blight pact gift Rune Tithe (tier 2): chance (percent) of an extra rune of the common pool per kill in the mist |
| `BlightPacts` | `blight.gift.uncut-trigger` | `0.5` | Blight pact gift Trigger Gem Tithe (tier 3): chance (percent) of an extra Uncut Trigger Gem per kill in the mist |
| `BlightPacts` | `blight.gift.uncut-effect` | `0.5` | Blight pact gift Skill Gem Tithe (tier 3): chance (percent) of an extra Uncut Skill Gem per kill in the mist |
| `BlightPacts` | `blight.gift.uncut-support` | `0.5` | Blight pact gift Support Gem Tithe (tier 3): chance (percent) of an extra Uncut Support Gem per kill in the mist |
| `BlightPacts` | `blight.price.damage` | `0.2` | Blight pact price of Sharp Fangs (tier 2): more damage of the mist's creatures |
| `BlightPacts` | `blight.price.health` | `0.3` | Blight pact price of Swollen Flesh (tier 2): more health of the mist's creatures |
| `BlightPacts` | `blight.price.stars` | `1` | Blight pact price of the Crowned Host (tier 3): stars added to the mist's new creatures |
| `BlightPacts` | `blight.price.taken` | `0.15` | Blight pact price of Thin Skin (tier 2): increased damage taken by players inside |
| `BlightPacts` | `blight.price.regen` | `0.5` | Blight pact price of Red Famine (tier 1): reduced health regeneration of players inside |
| `BlightPacts` | `blight.price.stagger` | `0.5` | Blight pact price of Crushing Blows (tier 1): increased stagger power of the mist creatures' hits |
| `BlightPacts` | `blight.price.speed` | `0.2` | Blight pact price of Swift Hunters (tier 2): increased movement speed of the mist's creatures |
| `BlightPacts` | `blight.price.attack` | `0.2` | Blight pact price of Frenzied Claws (tier 2): increased attack speed of the mist's creatures |
| `BlightPacts` | `blight.price.fire` | `0.2` | Blight pact price of Burning Blood (tier 2): damage of the mist's creatures gained as extra fire |
| `BlightPacts` | `blight.price.frost` | `0.2` | Blight pact price of Frozen Blood (tier 2): damage of the mist's creatures gained as extra frost |
| `BlightPacts` | `blight.price.lightning` | `0.2` | Blight pact price of Storm Blood (tier 2): damage of the mist's creatures gained as extra lightning |
| `BlightPacts` | `blight.price.poison` | `0.2` | Blight pact price of Venom Blood (tier 2): damage of the mist's creatures gained as extra poison |
| `BlightPacts` | `blight.price.spirit` | `0.2` | Blight pact price of Grave Blood (tier 2): damage of the mist's creatures gained as extra spirit |
| `BlightPacts` | `blight.price.armour` | `1` | Blight pact price of Iron Hides (tier 2): more armour of the mist's creatures (a share of a full creature armour in every land) |
| `BlightPacts` | `blight.price.resist` | `0.25` | Blight pact price of Warded Flesh (tier 2): resistance points of the mist's creatures against fire, frost, lightning, poison and spirit |
| `MimicChests` | `mimic.chance-dungeon` | `0.05` | Mimic chests: chance a never-opened dungeon chest is a mimic |
| `MimicChests` | `mimic.chance-surface` | `0.025` | Mimic chests: chance a never-opened surface chest is a mimic |
| `Reflections` | `reflect.damage` | `0.6` | Reflected strike: size of the repeated blow against the attack's own |
| `Reflections` | `reflect.delay` | `0.3` | Reflected strike: delay after the hit it repeats |
| `Reflections` | `reflect.interval` | `0.15` | Reflected strikes of one hit: gap between them |
| `RecentAttackers` | `recent.attacker-window` | `4` | Enemies that hit you recently: how long a hit taken marks its attacker |
| `Tunables` | `resist.vanilla.slight` | `0.1` | Vanilla grades: Slightly resistant gives this many resistance points |
| `Tunables` | `resist.vanilla.resistant` | `0.2` | Vanilla grades: Resistant gives this many resistance points |
| `Tunables` | `resist.vanilla.very` | `0.3` | Vanilla grades: Very resistant gives this many resistance points |
| `Tunables` | `resist.vanilla.immune` | `0.5` | Vanilla grades: Immune gives this many resistance points (and is no longer complete immunity) |
| `Tunables` | `modfx.night-keep` | `0.22` | Enemy effects: share of their brightness kept at full night or in the dark |
| `Tunables` | `modfx.far-keep` | `0.3` | Enemy effects: share of their brightness kept at long range |
| `Tunables` | `modfx.near` | `12` | Enemy effects: distance from the camera up to which brightness is not reduced |
| `Tunables` | `modfx.far` | `60` | Enemy effects: distance at which they reach the long-range share |
| `Tunables` | `modfx.area-floor` | `0.35` | Enemy effects: harmful ground areas and explosions never fall below this share of brightness |
| `Tunables` | `modfx.warn-floor` | `0.55` | Enemy effects: warnings of an incoming blow never fall below this share of brightness |
| `Tunables` | `modfx.crowd-cap` | `1.8` | Enemy effects: overlapping effects share a brightness budget of this many full effects |
| `Tunables` | `modfx.crowd-floor` | `0.3` | Enemy effects: the budget never takes one effect below this share of brightness |
| `Tunables` | `modgroup.shell.one` | `1` | Enemy modifiers: shells one enemy can roll |
| `Tunables` | `modgroup.aura.one` | `2` | Enemy modifiers: auras and links one enemy can roll |
| `Tunables` | `modgroup.summon.one` | `3` | Enemy modifiers: summons and ground effects one enemy can roll |
| `Tunables` | `modgroup.shell.near` | `3` | Enemy modifiers: shells rolled within the radius, in total |
| `Tunables` | `modgroup.aura.near` | `2` | Enemy modifiers: auras and links rolled within the radius, in total |
| `Tunables` | `modgroup.summon.near` | `2` | Enemy modifiers: summons and ground effects rolled within the radius, in total |
| `Tunables` | `modgroup.radius` | `40` | Enemy modifiers: radius of the nearby limits around an enemy that appears |
| `Tunables` | `deathward.links` | `5` | Enemy Deathward: how many other creatures one bearer can link |
| `Tunables` | `gravitic.every` | `7` | Enemy Gravitic: seconds between pulses |
| `Tunables` | `gravitic.warn` | `0.7` | Enemy Gravitic: seconds it gathers itself before the pulse (the ground warns) |
| `Tunables` | `gravitic.pull` | `0.6` | Enemy Gravitic: seconds one pulse drags |
| `Tunables` | `gravitic.reach` | `9` | Enemy Gravitic: radius of the pulse |
| `Tunables` | `gravitic.speed` | `8` | Enemy Gravitic: peak drag speed of the pulse (it eases in and out) |
| `Tunables` | `gravitic.near` | `2` | Enemy Gravitic: the drag stops this close to the creature |
| `Tunables` | `voidcaller.every` | `10` | Enemy Voidcaller: seconds between casts |
| `Tunables` | `voidcaller.warn` | `1` | Enemy Voidcaller: seconds the ground warns before a hole opens |
| `Tunables` | `voidcaller.lasts` | `4` | Enemy Voidcaller: seconds a black hole stays open |
| `Tunables` | `voidcaller.radius` | `5` | Enemy Voidcaller: radius of a black hole |
| `Tunables` | `voidcaller.speed` | `7` | Enemy Voidcaller: pull speed at the heart of a hole (fades to nothing at the edge) |
| `Tunables` | `voidcaller.swirl` | `0.35` | Enemy Voidcaller: share of the pull that goes sideways, so you spiral in |
| `Tunables` | `voidcaller.count` | `2` | Enemy Voidcaller: holes per cast - the first under a foe, the rest around the creature |
| `Tunables` | `voidcaller.range` | `20` | Enemy Voidcaller: metres within which it casts under a foe it sees |
| `Tunables` | `voidcaller.spread` | `6` | Enemy Voidcaller: distance from the creature of the holes not under a foe (give or take a third) |
| `Tunables` | `gravity.dodge` | `0.3` | Enemy gravity: share of the pull that still acts during a dodge roll |
| `Tunables` | `gravity.air` | `3` | Enemy gravity: how fast the pull takes over the velocity of a foe in the air (share per second) |
| `Tunables` | `craft.curve.quadratic` | `3` | Craft levels: the quadratic term of the XP curve - the higher, the dearer each later level |
| `Tunables` | `blocks.recent-window` | `4` | Recent blocks: how long a block counts for «per recent block» rows |
| `Tunables` | `haste.move-speed` | `0.2` | Haste: increased movement speed while it lasts |
| `Tunables` | `haste.duration` | `3` | Haste: seconds it lasts once gained (buff duration rows lengthen it); gaining it again starts it over |
| `Tunables` | `furor.skill-speed` | `0.15` | Furor: increased skill speed while it lasts |
| `Tunables` | `furor.duration` | `3` | Furor: seconds it lasts once gained (buff duration rows lengthen it); gaining it again starts it over |
| `Tunables` | `kill.nearby-radius` | `10` | Nearby kill: an enemy credited to you dies within this distance of you |
| `Tunables` | `blocks.recent-icd` | `0.25` | Recent blocks: a block inside this many seconds of the last counted one adds no stack |
| `Tunables` | `shield.spend-window` | `3` | Spent rune shield: seconds the next hit has to take it |
| `Tunables` | `recoup.seconds` | `4` | Recovered damage: the share of damage taken comes back as health over this time |
| `Tunables` | `recoup.cap` | `0.4` | Recovered damage: the most of one damage type that comes back, whatever the sum of the rows |
| `Tunables` | `groundfield.base-limit` | `1` | Base simultaneous ground patches |
| `Tunables` | `groundfield.radius` | `2` | Base ground radius |
| `Tunables` | `groundfield.duration` | `4` | Base ground duration |
| `Tunables` | `groundfield.damage-share` | `0.2` | Source damage dealt per second |
| `Tunables` | `groundfield.buildup-share` | `0.2` | Source damage used for buildup per second |
| `Tunables` | `groundfield.tick` | `0.2` | Logical ground tick |
| `Tunables` | `groundfield.sliding-friction` | `0.15` | Chilled ground friction multiplier |
| `Tunables` | `groundfield.sliding-steering` | `0.35` | Chilled ground steering multiplier |
| `Tunables` | `infusion.base-limit` | `10` | Base stored infusion units |
| `Tunables` | `infusion.duration` | `10` | Base infusion duration |
| `Tunables` | `infusion.absorption-area` | `6` | Base area absorbed per second |
| `Tunables` | `infusion.area-per-unit` | `2` | Area per infusion unit |
| `Tunables` | `infusion.damage-per-unit` | `0.06` | Source damage stored per infusion unit |
| `Tunables` | `infusion.fx-loop-volume` | `0.22` | Absorption: loop sound volume |
| `Tunables` | `infusion.fx-cue-volume` | `0.5` | Absorption: full and release cue volume |
| `Tunables` | `shock.duration` | `3` | Base shock duration |
| `Tunables` | `shock.base` | `0.2` | Base shock: increased damage taken |
| `Tunables` | `shock.maximum` | `0.5` | Base maximum shock |
| `Tunables` | `shock.stagger-scale` | `1` | Shock stagger taken per unit of shock |
| `Tunables` | `ailment.burning.dps-share` | `0.25` | Base burning damage per second from source |
| `Tunables` | `ailment.burning.duration` | `4` | Base burning duration |
| `Tunables` | `ailment.poison.dps-share` | `0.15` | Base poison damage per second from source |
| `Tunables` | `ailment.poison.duration` | `4` | Base poison duration |
| `Tunables` | `ailment.poison.base-limit` | `3` | Base active poisons per attacker-target |
| `Tunables` | `ailment.bleeding.dps-share` | `0.2` | Base bleeding damage per second from source |
| `Tunables` | `ailment.bleeding.duration` | `4` | Base bleeding duration |
| `Tunables` | `ailment.flammability.per-threshold` | `0.2` | Flammability per 100% of the ailment threshold dealt as fire |
| `Tunables` | `ailment.conductivity.per-threshold` | `0.25` | Conductivity per 100% of the ailment threshold dealt as lightning |
| `Tunables` | `ailment.layer.duration` | `8` | How long one flammability/conductivity layer lasts |
| `Tunables` | `ailment.layer.ground-threshold` | `0.5` | Ground effects ignite/shock once layers reach |
| `Tunables` | `ailment.flammability.tared` | `0.3` | Flammability of a target covered in tar |
| `Tunables` | `ailment.flammability.wet` | `0.5` | Flammability layers on a wet target |
| `Tunables` | `ailment.bleeding.base-chance` | `0` | Base chance of a slashing hit to bleed |
| `Tunables` | `ailment.poison.base-chance` | `0` | Base chance of a poison hit to poison |
| `Tunables` | `ailment.bleeding.pierce-share` | `0.5` | Piercing bleeding: share of piercing damage counted |
| `Tunables` | `bleed.burst-radius` | `4` | Blood Burst base radius |
| `Tunables` | `fist.dash-range` | `7` | Dash Punch aimed range |
| `Tunables` | `fist.free-step` | `2` | Dash Punch untargeted step |
| `Tunables` | `knockback.wave-radius` | `3.5` | Knockback Wave base radius |
| `Tunables` | `knockback.wave-share` | `0.5` | Knockback Wave strength |
| `Tunables` | `knockback.strong` | `40` | Toppling Blow outgoing knockback threshold |
| `Tunables` | `bomb.mine-life` | `45` | Mine lifetime |
| `Tunables` | `mine.arm` | `1` | Mine: arming time after it settles (a mine that is not armed yet ignores enemies and chains) |
| `Tunables` | `mine.fuse` | `0.35` | Mine: delay from being triggered (an enemy in range or a chain) to the explosion; grows with mine delay rows |
| `Tunables` | `mine.chain-gap` | `0.12` | Mine: extra delay between the mines one explosion sets off, nearest first |
| `Tunables` | `mine.limit` | `8` | Mine: most armed or arming mines per player (+ limit rows with the mine chip); the oldest over it fizzles without exploding |
| `Tunables` | `mine.sensor` | `0.8` | Mine: trigger radius as a share of its blast radius |
| `Tunables` | `mine.sensor-min` | `1.5` | Mine: smallest trigger radius |
| `Tunables` | `mine.scan` | `0.2` | Mine: how often the mines look for enemies (one pass for all of a player's mines) |
| `Tunables` | `echoes.damage` | `0.5` | Echo strikes: damage of each echo strike as a share of the attack's own blow |
| `Tunables` | `echoes.first` | `0.15` | Echo strikes: delay from the attack to its first echo strike |
| `Tunables` | `echoes.gap` | `0.14` | Echo strikes: gap between echo strikes of one series |
| `Tunables` | `echoes.reach` | `5` | Echo strikes: they reach this far from the attacker (grows with melee range); a target further away ends the series |
| `Tunables` | `echoes.pierce-width` | `0.7` | Echo strikes that pierce: half-width of the line behind the target they go through |
| `Tunables` | `pierce.ramp-cap` | `2.2` | Mounting pierce: the most the damage of a piercing blow grows to, as a multiplier |
| `Tunables` | `storm.presence` | `12` | Presence: horizontal radius around you (grows with presence range - range rows with the nearby chip) |
| `Tunables` | `storm.presence-height` | `8` | Presence: how far above or below you an enemy still counts |
| `Tunables` | `trinket.aura-radius` | `6` | Trinket aura radius |
| `Tunables` | `trinket.aura-grace` | `0.25` | Trinket aura delivery grace |
| `Tunables` | `trinket.aura-pulse` | `0.5` | Trinket aura pulse interval |
| `Tunables` | `summon.reserve-health-rate` | `1` | Minions reserving health: health held per point of eitr they would hold |
| `Tunables` | `summon.reserve.PT_StaffBoneCall` | `5` | Bone Call (Meadows, swarm): eitr held per thrall |
| `Tunables` | `summon.reserve.PT_StaffGraveCall` | `30` | Grave Call (Black Forest, elite): eitr held per thrall |
| `Tunables` | `summon.reserve.PT_StaffBarrowCall` | `15` | Barrow Call (Swamp, swarm): eitr held per thrall |
| `Tunables` | `summon.reserve.PT_StaffFrostboneCall` | `100` | Frostbone Call (Mountains, elite): eitr held per thrall |
| `Tunables` | `summon.reserve.PT_StaffWarboneCall` | `35` | Warbone Call (Plains, swarm): eitr held per thrall |
| `Tunables` | `summon.reserve.StaffSkeleton` | `50` | Dead Raiser (Mistlands, swarm): eitr held per skeleton |
| `Tunables` | `summon.reserve.StaffGreenRoots` | `45` | Staff of the Wild (Ashlands, swarm): eitr held per root |
| `Tunables` | `summon.reserve.StaffRedTroll` | `300` | Trollstav (Ashlands, elite): eitr held per troll |
| `Tunables` | `summon.reserve.StaffSpiritCaller` | `450` | Spirit Caller (Deep North, elite): eitr held per spirit |
| `Tunables` | `summon.power-damage.StaffSkeleton` | `1` | Dead Raiser skeleton: damage multiplier |
| `Tunables` | `summon.power-health.StaffSkeleton` | `1` | Dead Raiser skeleton: health multiplier |
| `Tunables` | `skeleton-form.archer-damage` | `1` | Barrow Volley: skeleton archer's pierce damage from its own weapon's damage |
| `Tunables` | `skeleton-form.mage-damage` | `1` | Seidr of the Silent: skeleton mage's fireball fire damage from its own weapon's damage |
| `Tunables` | `skeleton-form.mage-blast` | `2.5` | Seidr of the Silent: fireball blast radius |
| `Tunables` | `skeleton-form.mage-interval` | `4` | Seidr of the Silent: seconds between a skeleton mage's casts |
| `Tunables` | `summon.power-damage.StaffGreenRoots` | `1` | Staff of the Wild root: damage multiplier |
| `Tunables` | `summon.power-damage.PT_StaffRot` | `1` | Rotstaff root: damage multiplier on top of its staff's biome |
| `Tunables` | `summon.power-health.PT_StaffRot` | `1` | Rotstaff root: health multiplier on top of its staff's biome |
| `Tunables` | `summon.power-health.StaffGreenRoots` | `1` | Staff of the Wild root: health multiplier |
| `Tunables` | `summon.power-damage.StaffRedTroll` | `3` | Trollstav troll: damage multiplier |
| `Tunables` | `summon.power-health.StaffRedTroll` | `1` | Trollstav troll: health multiplier |
| `Tunables` | `summon.power-damage.StaffSpiritCaller` | `2` | Spirit Caller spirit: damage multiplier |
| `Tunables` | `summon.power-health.StaffSpiritCaller` | `1` | Spirit Caller spirit: health multiplier |
| `Tunables` | `minion.instability-share` | `0.33` | Minion Instability: share of the minion's maximum health dealt as fire |
| `Tunables` | `minion.instability-radius` | `3` | Minion Instability: explosion radius |
| `Tunables` | `throw.cost-vs-primary` | `2` | Weapon throw: stamina at least this many ordinary attacks of the weapon (a throw is its second attack) |
| `Tunables` | `throw.slam-damage` | `1` | A thrown club, mace or sledge slams where it strikes the ground (each bounce again): share of the weapon's damage |
| `Tunables` | `throw.recall.range` | `40` | Recall Throw: how far the thrown weapon flies straight before it falls |
| `Tunables` | `throw.recall.eitr` | `8` | Recall Throw: eitr per second while block calls the weapon back |
| `Tunables` | `throw.recall.start-eitr` | `4` | Recall Throw: eitr needed to start calling the weapon back |
| `Tunables` | `throw.recall.speed` | `30` | Recall Throw: how fast the called weapon flies back |
| `Tunables` | `throw.recall.damage` | `1` | Recall Throw: share of the throw's damage the weapon deals on the way back |
| `Tunables` | `throw.recall.pickup` | `3` | Recall Throw: a stuck or fallen weapon flies back into the hand by itself when its owner comes this close |
| `Tunables` | `throw.recall.club-gravity` | `18` | Throw the Club: gravity of a bounced club (the throw itself flies straight), so it comes down again like a ball |
| `Tunables` | `throw.recall.leash` | `150` | Recall Throw: farther than this from its owner the weapon returns to its cell by itself |
| `Tunables` | `cyclone.radius` | `3` | Cyclone: radius of the spin's blows before area rows |
| `Tunables` | `cyclone.speed` | `0.5` | Cyclone: attack speed multiplier while spinning |
| `Tunables` | `cyclone.move` | `0.5` | Cyclone: movement speed multiplier while spinning |
| `Tunables` | `cyclone.turn` | `240` | Cyclone: how fast the spin's walk turns toward the camera |
| `Tunables` | `cyclone.stamina` | `1` | Cyclone: stamina per second, in the weapon's attack costs |
| `Tunables` | `flurry.every` | `4` | Storm Flurry: every Nth punch calls the storm bolt |
| `Tunables` | `flurry.strike` | `0.8` | Storm Flurry: the bolt's share of the punch's damage |
| `Tunables` | `flurry.radius` | `2` | Storm Flurry: radius of the bolt's strike before area rows |
| `Tunables` | `flurry.delay` | `0.15` | Storm Flurry: seconds from the punch to the bolt |
| `Tunables` | `palm.execute` | `0.15` | Final Palm: executes enemies at or below this share of maximum health |
| `Tunables` | `palm.speed` | `0.75` | Final Palm: pace of the palm's clip against the attack's speed |
| `Tunables` | `firebreath.range` | `5` | Torch Breath: length of the flame cone before range rows |
| `Tunables` | `firebreath.angle` | `35` | Torch Breath: the flame cone, degrees |
| `Tunables` | `firebreath.tick` | `0.25` | Torch Breath: seconds between the flame's blows |
| `Tunables` | `firebreath.stamina` | `1` | Torch Breath: stamina per second, in the torch's attack costs |
| `Tunables` | `firebreath.durability` | `4` | Torch Breath: torch durability lost per second of breathing |
| `Tunables` | `cry.radius` | `7` | Infernal Cry: radius of the roar before area rows |
| `Tunables` | `cry.taunt` | `3` | Infernal Cry: seconds the roar provokes enemies |
| `Tunables` | `cry.window` | `4` | Infernal Cry: a provoked enemy dying within this many seconds explodes |
| `Tunables` | `cry.stamina` | `20` | Infernal Cry: stamina of a roar at level 1 (the gem's level adds its cost growth) |
| `Tunables` | `spike.count` | `4` | Rock Spikes: spikes one blow raises |
| `Tunables` | `spike.spacing` | `1.5` | Rock Spikes: metres between spikes |
| `Tunables` | `spike.height` | `1.6` | Rock Spikes: height of a spike |
| `Tunables` | `spike.life` | `5` | Rock Spikes: seconds a spike stands |
| `Tunables` | `spike.limit` | `12` | Rock Spikes: spikes of one player standing at once |
| `Tunables` | `spike.durability` | `40` | Rock Spikes: durability (health) of a spike |
| `Tunables` | `spike.radius` | `2.5` | Rock Spikes: radius of a spike's shatter before area rows |
| `Tunables` | `spike.reach` | `1.1` | Rock Spikes: a rising spike strikes enemies within this distance |
| `Tunables` | `spike.damage` | `0.5` | Rock Spikes: a rising spike's share of the blow's damage |
| `Tunables` | `spike.shatter` | `0.8` | Rock Spikes: a shattered spike's share of the blow's damage |
| `Tunables` | `wall.count` | `5` | Shield Wall: segments one slam raises |
| `Tunables` | `wall.width` | `6` | Shield Wall: width of the whole arc |
| `Tunables` | `wall.height` | `2` | Shield Wall: height of a segment |
| `Tunables` | `wall.ahead` | `2` | Shield Wall: how far in front of the body the arc stands |
| `Tunables` | `wall.life` | `6` | Shield Wall: seconds the segments stand |
| `Tunables` | `wall.limit` | `10` | Shield Wall: segments of one player standing at once |
| `Tunables` | `wall.durability` | `1` | Shield Wall: durability (health) of a segment per point of block power |
| `Tunables` | `wall.burst` | `0.5` | Shield Wall: a bursting segment's blunt damage per point of block power |
| `Tunables` | `wall.radius` | `2.5` | Shield Wall: radius of a segment's burst before area rows |
| `Tunables` | `wall.push` | `0.6` | Shield Wall: knockback of a burst per point of block power |
| `Tunables` | `resonate.every` | `0.5` | Resonating Shield: seconds between pulses |
| `Tunables` | `resonate.radius` | `3` | Resonating Shield: radius of a pulse before area rows |
| `Tunables` | `resonate.damage` | `0.25` | Resonating Shield: a pulse's blunt damage per point of block power |
| `Tunables` | `resonate.push` | `1` | Resonating Shield: a pulse's knockback per point of block power |
| `Tunables` | `resonate.stagger` | `1.5` | Resonating Shield: stagger build-up multiplier of a pulse |
| `Tunables` | `resonate.stamina` | `4` | Resonating Shield: stamina per pulse |
| `Tunables` | `wave.damage` | `0.4` | Blade wave: share of the attack's prepared hit it deals, all as the hit's largest damage type |
| `Tunables` | `wave.speed` | `20` | Blade wave: flight speed before wave speed rows |
| `Tunables` | `wave.range` | `10` | Blade wave: how far it flies |
| `Tunables` | `wave.width` | `2.4` | Blade wave: width of its path (the crescent's chord) before wave area rows |
| `Tunables` | `wave.two-handed` | `1.25` | Blade wave: size of a two-handed sword's or a polearm's wave against a one-handed sword's |
| `Tunables` | `wave.knife` | `0.6` | Blade wave: size of a knife's wave against the others' (its attacks are many) |
| `Tunables` | `staff.melee` | `1` | Staff swing: 1 - a staff whose spell gem is not working swings in melee (owner 21.11.2026, the spell gems are here); 0 - it keeps its vanilla spell |
| `Tunables` | `staff.melee-damage` | `1` | Staff swing: share of the staff's own damage its melee swing deals |
| `Tunables` | `spell.stamina.share` | `0.5` | Spells: share of the casting weapon's attack stamina a spell cast from a skill button costs (x the gem's own share) |
| `Tunables` | `dominate.mark` | `3` | Dominating Blow: seconds an enemy stays dominated after a hit |
| `Tunables` | `dominate.seconds` | `30` | Dominating Blow: how long a Sentinel of Dominance fights for you |
| `Tunables` | `dominate.max-plain` | `9` | Dominating Blow: sentinels raised from plain enemies you keep at most |
| `Tunables` | `dominate.max-one-star` | `3` | Dominating Blow: one-star sentinels you keep at most |
| `Tunables` | `dominate.max-two-star` | `1` | Dominating Blow: two-star sentinels you keep at most |
| `Tunables` | `ethereal.damage` | `0.4` | Ethereal projectiles: share of the original projectile's damage |
| `Tunables` | `ethereal.fan` | `10` | Ethereal projectiles: angle between neighbours of the fan |
| `Tunables` | `throw.axe-spin` | `900` | Thrown axe, club and other weapons that fly as a wheel: how fast they turn end over end |
| `Tunables` | `bomb.inventory-throw-cooldown` | `1.8` | Inventory bomb throw cooldown |
| `Tunables` | `bomb.inventory-throw-range` | `12` | Inventory bomb target range |
| `Tunables` | `burning.self-health-share` | `0.04` | Eternal Burning: base share of current health burned per second |
| `Tunables` | `rage.base` | `30` | Base maximum rage |
| `Tunables` | `rage.more-per-point` | `0.01` | More attack damage per point of rage |
| `Tunables` | `rage.hit-gain-interval` | `0.5` | Shortest gap between rage gains from hits |
| `Tunables` | `rage.loss-delay` | `4` | Time before rage starts draining |
| `Tunables` | `rage.loss-rate` | `5` | Rage drained per second |
| `Tunables` | `height.landing-window` | `0.6` | How long a landing keeps its fall height |
| `Tunables` | `height.ground-ray` | `60` | Furthest height above ground that is measured |
| `Tunables` | `evasion.keep-rune` | `3` | Rune shield recovery kept after an evade |
| `Tunables` | `evasion.countermove-window` | `4` | Countermove token lifetime |
| `Tunables` | `evasion.countermove-distance` | `2.2` | Countermove sidestep distance |
| `Tunables` | `fx.audible` | `50` | Distance at which mechanic effects are shown to others |
| `Tunables` | `fx.repeat` | `0.08` | Shortest gap between identical effects at one place |
| `Tunables` | `fx.frame-cap` | `3` | Most identical effects started in one frame |
| `Tunables` | `fx.frame-near` | `2.5` | Identical effects closer than this in one frame are one |
| `Tunables` | `charge.turn` | `120` | Shield Charge: how fast the ram turns towards the crosshair |
| `Tunables` | `quiver.x` | `0.15` | Quiver on the back: mouth to the right of the chest bone |
| `Tunables` | `quiver.y` | `0.01` | Quiver on the back: mouth above the chest bone |
| `Tunables` | `quiver.z` | `0.21` | Quiver on the back: mouth behind the chest bone |
| `Tunables` | `quiver.length` | `0.55` | Quiver on the back: model length |
| `Tunables` | `quiver.flip` | `0` | Quiver on the back: turn the model over (1 - yes) |
| `Tunables` | `quiver.tilt` | `28` | Quiver on the back: tilt from vertical, top toward the right shoulder |
| `Tunables` | `quiver.lean` | `5` | Quiver on the back: lean back at the top |
| `Tunables` | `oil.staff-eitr` | `1.3` | Runic Grease: eitr cost multiplier of an oiled staff |
| `Tunables` | `overheal.fort-share` | `1` | Stored for Later: fortification per point of overheal |
| `Tunables` | `fed.shield-share` | `0.3` | Other Food: share of food health turned into rune shield |
| `Tunables` | `medic.heal-per-block` | `0.5` | Battle Medic: heal per point of block power |
| `Tunables` | `medic.range` | `6` | Battle Medic: cone length |
| `Tunables` | `debt.health-per-stamina` | `1` | Stamina Debt: health paid per missing stamina |
| `Tunables` | `debt.health-floor` | `0.3` | Stamina Debt: not used below this share of max health |
| `Tunables` | `debt.cooldown` | `5` | Stamina Debt: cooldown |
| `Tunables` | `breath.eitr-per-stamina` | `1` | Second Breath: eitr per stamina a parry would give |
| `Tunables` | `attrs.might-weapon` | `1.2` | Shifted Requirements: multiplier of Strength in the damage of weapons that answer to Strength |
| `Tunables` | `alt.stagger-carry` | `0.3` | Shift the Stress: share of a primary hit's stagger held back for the second attack |
| `Tunables` | `alt.stagger-cap` | `0.9` | Shift the Stress: most stagger bonus the second attack can carry |
| `Tunables` | `alt.stagger-window` | `4` | Shift the Stress: how long the held-back stagger waits |
| `Tunables` | `melee.push-share` | `0.3` | Press the Space: share of extra melee damage turned into knockback |
| `Tunables` | `melee.push-per-damage` | `1` | Damage-to-knockback rate (Press the Space, Broad Butt) |
| `Tunables` | `butt.push-share` | `0.5` | Broad Butt: share of armour-gained blunt turned into knockback |
| `Tunables` | `fort.push-share` | `0.25` | Recoil Bulwark: share of fortification an alternate hit spends |
| `Tunables` | `fort.push-per-point` | `2` | Recoil Bulwark: knockback per spent fortification point |
| `Tunables` | `stagger.primed` | `0.6` | Primed: stagger gauge share of the threshold |
| `Tunables` | `stagger.rune-shield` | `1` | Player's stagger threshold: share of maximum rune shield added to maximum health |
| `Tunables` | `crush.damage` | `0.6` | Crushing Blow: damage multiplier of the crushing hit |
| `Tunables` | `club.trade` | `0.5` | Precise Club: share of knockback traded |
| `Tunables` | `club.stagger-per-push` | `0.02` | Precise Club: stagger multiplier gained per traded knockback point |
| `Tunables` | `control.speed` | `1.6` | Precise Control: stagger animation speed |
| `Tunables` | `control.max` | `3` | Precise Control: longest the shortened stagger is watched |
| `Tunables` | `control.linger` | `0.5` | Precise Control: stagger gauge left after the stagger, share of the threshold |
| `Tunables` | `execute.magic-factor` | `0.75` | Execute: share of the threshold against magic enemies |
| `Tunables` | `execute.rare-factor` | `0.5` | Execute: share of the threshold against rare enemies |
| `Tunables` | `execute.unique-factor` | `0.3333333` | Execute: share of the threshold against unique enemies and bosses |
| `Tunables` | `ailment.spread-range` | `6` | Ailment transfer on death: search radius for the next enemy |
| `Tunables` | `ignite.spread-share` | `0.5` | Ash to Ash: share of remaining burning passed on |
| `Tunables` | `bleed.transplant-share` | `0.5` | Wound Transplant: share of remaining bleeding passed on |
| `Tunables` | `ignite.flash-share` | `0.4` | Flash: share of the burning dealt at once by a triggered skill's hit |
| `Tunables` | `ground.radius` | `1.5` | Burning/bleeding ground: radius |
| `Tunables` | `ground.seconds` | `4` | Burning/bleeding ground: lifetime |
| `Tunables` | `ember.interval` | `0.5` | Ember Trail: seconds between patches |
| `Tunables` | `ember.share` | `0.1` | Ember Trail: share of your burning each patch spends |
| `Tunables` | `ember.power` | `1` | Ember Trail: patch damage per point of spent burning |
| `Tunables` | `bleed.ground-share` | `0.5` | Wound to Ground: share of the cleansed bleed left on the ground |
| `Tunables` | `barrier.share` | `0.5` | Buildup Barrier: share of incoming build-up the full rune shield takes |
| `Tunables` | `barrier.cost` | `1` | Buildup Barrier: rune shield spent per point of covered damage |
| `Tunables` | `residual.per-point` | `1` | Residual Resistance: duration cut per point of resistance over the cap |
| `Tunables` | `residual.floor` | `0.25` | Residual Resistance: shortest duration left |
| `Tunables` | `tower.sealed-stamina` | `1.5` | Sealed Wall: block stamina multiplier against spell projectiles |
| `Tunables` | `intercept.share` | `0.3` | Intercept: share of the next primary attack dealt by the shield |
| `Tunables` | `bash.damage` | `1` | Shield bash: blunt damage per point of block power |
| `Tunables` | `charge.stamina` | `12` | Shield Charge: stamina per second |
| `Tunables` | `charge.restart` | `20` | Shield Charge: stamina needed to start again after running dry |
| `Tunables` | `charge.speed` | `1.1` | Shield Charge: speed as share of run speed |
| `Tunables` | `charge.ramp` | `0.15` | Shield Charge: extra speed gained while the charge accelerates |
| `Tunables` | `charge.ramp-time` | `1.6` | Shield Charge: seconds to reach the full extra speed |
| `Tunables` | `charge.tree-damage` | `0.8` | Shield Charge: chop damage to trees per point of block power |
| `Tunables` | `charge.tree-tier` | `2` | Shield Charge: tool tier of the ram against trees (0 soft wood, 2 oak and up) |
| `Tunables` | `charge.crash-share` | `0.3` | Shield Charge: moving slower than this share of the charge speed counts as crashing into an obstacle |
| `Tunables` | `charge.crash-lock` | `1` | Shield Charge: seconds before a charge can start again after a crash |
| `Tunables` | `charge.rehit` | `0.75` | Shield Charge: seconds before the same target can be rammed again (attack speed shortens it) |
| `Tunables` | `charge.stagger` | `2` | Shield Charge: stagger multiplier of the hit |
| `Tunables` | `charge.damage` | `0.8` | Shield Charge: blunt damage per point of block power |
| `Tunables` | `charge.push` | `1` | Shield Charge: knockback per point of block power |
| `Tunables` | `ram.weight-per-power` | `2.5` | Shield Charge: enemy max health one point of ram power carries |
| `Tunables` | `ram.light` | `2` | Shield Charge: enemies up to this share of the ram's power are rolled over |
| `Tunables` | `ram.heavy` | `3.5` | Shield Charge: enemies from this share of the ram's power stop the ram and knock the player down |
| `Tunables` | `ram.stamina-light` | `2` | Shield Charge: stamina per light enemy rolled over |
| `Tunables` | `ram.stamina-weight` | `8` | Shield Charge: stamina per comparable enemy, per unit of its share of the ram's power |
| `Tunables` | `ram.boss-weight` | `3` | Shield Charge: weight multiplier of a boss |
| `Tunables` | `ram.heavy-push` | `0.25` | Shield Charge: knockback share left on an enemy too heavy to ram through |
| `Tunables` | `smite.volume` | `0.8` | Smite: strike sound volume (1 = vanilla) |
| `Tunables` | `smite.glow` | `0.5` | Smite: brightness of its bolt, flash and light (1 = the look before 04.12.2026; owner: the bolt washed the night out with bloom) |
| `Tunables` | `charge.carry-push` | `0.15` | Weight Behind the Shield: knockback per point of max carry weight |
| `Tunables` | `anchor.eitr` | `1.25` | Anchored Cast: eitr cost multiplier |
| `Tunables` | `springboard.cooldown` | `6` | Team Springboard: cooldown |
| `Tunables` | `springboard.speed` | `12` | Team Springboard: launch speed |
| `Tunables` | `minion.guard-seconds` | `3` | Shared Rune: how long a block guards minions |
| `Tunables` | `minion.guard-share` | `0.3` | Shared Rune: share of minion damage the rune shield takes |
| `Tunables` | `shield.throw-damage` | `1` | Shield Throw: blunt damage per point of block power (preliminary) |
| `Tunables` | `shield.throw-stamina` | `1` | Shield Throw: stamina of the spear throw it uses |
| `Tunables` | `dual.offhand-damage` | `1` | Free Pair: the off-hand weapon's hit in each swing, as share of its full hit |
| `Tunables` | `dual.offhand-stamina` | `1` | Free Pair: share of the off-hand weapon's own attack cost added to the swing |
| `Tunables` | `reload.key-buffer` | `1.2` | Reload key: how long a press waits for the shot or another action to end |
| `Tunables` | `crossbow.fire-interval-share` | `0.2857` | Crossbow magazine: base time between loaded shots as a share of the crossbow's own base reload time (3.5 s reload -> ~1 shot/s) |
| `Tunables` | `projectile.wall-chain-chance` | `0.4` | From Wall to Target: chance that a ricochet heads for the nearest target |
| `Tunables` | `bomb.sticky-fuse` | `1.2` | Sticky Charge: fuse after the bomb attaches |
| `Tunables` | `thorns.arrow-speed` | `0.75` | Barbed Arrow: arrow speed multiplier |
| `Tunables` | `thorns.arrow-range` | `0.7` | Barbed Arrow: arrow flight time multiplier |
| `Tunables` | `stealth.dodge-window` | `3` | Vanish in Motion: a roll this soon after a kill silences you |
| `Tunables` | `stealth.silence` | `4` | Vanish in Motion: silence duration |
| `Tunables` | `jump.roll-window` | `0.35` | Roll Jump: time into the roll after which a jump is allowed |
| `Tunables` | `jump.sprint-share` | `0.35` | Lift the Momentum: share of the run turned into height |
| `Tunables` | `jump.sprint-lift` | `0.8` | Lift the Momentum: height per unit of converted run |
| `Tunables` | `sprint.guard-seconds` | `0.35` | Carry the Run: how long the momentum carries into the block |
| `Tunables` | `movement.charge-distance` | `25` | Running Charge: metres at a sprint or in flight per charge |
| `Tunables` | `draw.hover-after` | `0.3` | Hang on the String: how long the hover holds after the shot |
| `Tunables` | `draw.hover-stamina` | `8` | Hang on the String: stamina per second while hovering |
| `Tunables` | `air.recoil-per-eitr` | `0.6` | Air Recoil: push speed per point of the cast's eitr |
| `Tunables` | `air.recoil-lifts` | `1` | Air Recoil: upward pushes per jump (later casts in the same airtime push sideways and down only) |
| `Tunables` | `crossbow.recoil-distance` | `2.5` | Recoil Step: base distance of the kick |
| `Tunables` | `crossbow.crack-radius` | `2.5` | Grounded Recoil: crack radius |
| `Tunables` | `crossbow.crack-share` | `0.4` | Grounded Recoil: crack damage as share of the bolt |
| `Tunables` | `onehand.step` | `1.8` | Light Hand: step distance of a second attack |
| `Tunables` | `pickaxe.hook-range` | `4` | Hook: reach of the pickaxe second attack the mastery gives |
| `Tunables` | `slam.line-width` | `1.4` | Fault Line width |
| `Tunables` | `slam.line-max` | `14` | Fault Line: longest line; a bigger area widens it instead |
| `Tunables` | `slam.ridge-area` | `0.7` | Area of a slam that raises a ridge |
| `Tunables` | `slam.ridge-seconds` | `4` | How long a raised ridge stands |
| `Tunables` | `slam.ridge-length` | `3.5` | Raised ridge length |
| `Tunables` | `slam.ground-radius` | `3` | Ground Strike radius for weapons without an area attack |
| `Tunables` | `slam.cutting-to-blunt` | `0.5` | Slams: share of slashing and piercing damage dealt as blunt instead (the rest of it is lost) |
| `Tunables` | `corrupt.w.nothing` | `30` | Corruption: weight of «nothing else happens» |
| `Tunables` | `corrupt.w.reshape` | `20` | Corruption: weight of «properties change» |
| `Tunables` | `corrupt.w.implicit` | `15` | Corruption: weight of «a corrupted implicit» |
| `Tunables` | `corrupt.w.tiers` | `8` | Corruption: weight of «every affix one tier up or down» |
| `Tunables` | `corrupt.w.destroy` | `5` | Corruption: weight of «the item shatters» |
| `Tunables` | `corrupt.w.fill` | `17` | Corruption: weight of «every empty property filled, the item becomes Rare» |
| `Tunables` | `corrupt.w.transform` | `5` | Corruption: weight of «another item on the same base» |
| `Tunables` | `corrupt.w.twin` | `2` | Corruption: weight of «every own corrupted implicit at once» (uniques with two or more) |
| `Tunables` | `corrupt.reshape-swing` | `0.2` | Corruption, properties change: one affix strengthened or weakened by |
| `Tunables` | `corrupt.reshape-lose` | `0.15` | Corruption, properties change: chance that one affix vanishes |
| `Tunables` | `corrupt.imp-quality` | `1` | Corrupted implicit: item quality levels |
| `Tunables` | `corrupt.imp-affixes` | `0.25` | Corrupted implicit: increased values of all affixes |
| `Tunables` | `corrupt.imp-sigils` | `0.25` | Corrupted implicit: more power of socketed sigils |
| `Tunables` | `marksman.far-more` | `0.5` | Beyond the Shot: more damage of a bow hit at the edge of effective range |
| `Tunables` | `marksman.far-from` | `0.5` | Beyond the Shot: share of effective range where the bonus starts to grow |
| `Tunables` | `marksman.single-more` | `0.3` | One Arrow: more damage per cancelled additional arrow |
| `Tunables` | `marksman.overdraw-max` | `1` | Overdraw: increased damage at the end of the overdraw |
| `Tunables` | `marksman.overdraw-seconds` | `2` | Overdraw: seconds held past full draw to reach the maximum |
| `Tunables` | `marksman.overdraw-stamina` | `2` | Overdraw: stamina drain multiplier while overdrawing |
| `Tunables` | `marksman.stride-draw` | `0.25` | Arrow on the Run: more movement speed while drawing a bow |
| `Tunables` | `marksman.stride-release` | `0.5` | Arrow on the Run: share of a bow shot's own slowdown removed |
| `Tunables` | `marksman.stride-seconds` | `1.2` | Arrow on the Run: seconds after a bow shot when sprinting keeps the draw |
| `Tunables` | `marksman.aloft-seconds` | `5` | Aerial Aim: hover seconds per time in the air |
| `Tunables` | `marksman.spectre-seconds` | `8` | Spectral Archer: how long the archer stays (scaled by effect duration) |
| `Tunables` | `marksman.spectre-radius` | `25` | Spectral Archer: radius in which it finds targets |
| `Tunables` | `marksman.spectre-interval` | `1` | Spectral Archer: seconds between its shots |
| `Tunables` | `marksman.spectre-draw` | `0.3` | Spectral Archer: seconds the ghost bow turns and draws before each shot |
| `Tunables` | `marksman.spectre-arrow-speed` | `38` | Spectral Archer: fastest flight of its arrows (a visible flight) |
| `Tunables` | `marksman.spectre-damage` | `0.25` | Spectral Archer: share of the source shot's damage |
| `Tunables` | `marksman.descend-seconds` | `20` | Off the Shoulders: life of the spectre minion (scaled by minion effect duration) |
| `Tunables` | `marksman.descend-damage` | `1` | Off the Shoulders: share of the copied weapon's damage |
| `Tunables` | `marksman.descend-health` | `120` | Off the Shoulders: base health of the spectre minion |
| `Tunables` | `marksman.return-share` | `0.35` | Return Volley: share of a projectile's damage to each enemy pierced on the way back |
| `Tunables` | `marksman.rain-charge` | `1.5` | Arrow Rain: seconds of aiming before the shot into the sky (divided by attack speed with bows) |
| `Tunables` | `marksman.rain-delay` | `1.8` | Arrow Rain: seconds from the shot to the arrows landing |
| `Tunables` | `marksman.rain-count` | `20` | Arrow Rain: falling arrows per arrow of the shot |
| `Tunables` | `marksman.rain-damage` | `0.3` | Arrow Rain: share of the shot's damage per falling arrow |
| `Tunables` | `marksman.rain-radius` | `4` | Arrow Rain: circle radius (scaled by area with bows) |
| `Tunables` | `marksman.rain-spread` | `0.4` | Arrow Rain: seconds over which the arrows land |
| `Tunables` | `marksman.rain-range` | `30` | Arrow Rain: farthest circle from the player |
| `Tunables` | `marksman.rain-stay` | `4` | Arrow Rain: seconds a fallen arrow stays in the ground |
| `Tunables` | `marksman.rain-max` | `200` | Arrow Rain: most arrows one rain can drop |
| `Tunables` | `marksman.rain-pitch` | `65` | Arrow Rain: degrees the archer leans back to aim the bow at the sky while charging |
| `Tunables` | `marksman.rain-fall-speed` | `45` | Arrow Rain: speed of a falling arrow |
| `Tunables` | `marksman.return-speed` | `25` | Return Volley: lowest speed of a returning projectile |
| `Tunables` | `berserker.blood-rearm` | `8` | Blood for Fear: shortest time between two trinket activations made by reaching a full bar (crossing back and forth around low health gives no new burst) |
| `Tunables` | `berserker.blood-hold` | `0.6` | Blood for Fear: how long a held trinket effect lasts past the moment the bar is last seen full |
| `Tunables` | `berserker.rage-per-hit` | `2` | First Taste of Battle: rage from one manual attack that hits an enemy |
| `Tunables` | `berserker.frenzy-seconds` | `8` | Break the Limit: a full bar of rage drains away in this long during a frenzy (scaled by effect duration) |
| `Tunables` | `berserker.frenzy-effect` | `0.5` | Break the Limit: more rage effect during a frenzy |
| `Tunables` | `berserker.covenant-per-rage` | `0.04` | Red Covenant: more health leeched per point of rage while endurance holds |
| `Tunables` | `berserker.rend-per-rage` | `0.02` | Tear the Iron: increased armour break build-up of manual attacks per point of rage |
| `Tunables` | `berserker.breach-more` | `0.6` | Into the Open Wound: more damage of the decisive blow |
| `Tunables` | `berserker.temper-more` | `0.5` | Tempered on the Foe: more endurance effect while tempered |
| `Tunables` | `berserker.temper-seconds` | `6` | Tempered on the Foe: how long a full armour break tempers endurance (scaled by effect duration) |
| `Tunables` | `berserker.twin-more` | `0.16` | Twin Fangs: more damage of the other axe's blow |
| `Tunables` | `berserker.twin-build` | `0.5` | Twin Fangs: increased armour break build-up of the other axe's blow |
| `Tunables` | `berserker.twin-window` | `2.5` | Twin Fangs: the other axe must land on the same enemy within this long |
| `Tunables` | `siege.assemble-seconds` | `1.5` | Ballistas: a placed ballista assembles this long before its first shot (shortened by ballista placement speed) |
| `Tunables` | `siege.repair-pause` | `0.8` | Ballistas: a ballista being repaired does not shoot for this long |
| `Tunables` | `siege.stagger-share` | `0.1` | Ballistas: a single blow of this share of a ballista's durability staggers it |
| `Tunables` | `siege.stagger-delay` | `1.5` | Ballistas: a staggered ballista's next shot is delayed this long |
| `Tunables` | `siege.stagger-knock` | `35` | Ballistas: a staggered ballista is knocked this far off its aim |
| `Tunables` | `siege.brace-base` | `0.35` | Iron Footing: stagger resistance of your ballistas |
| `Tunables` | `siege.brace-per-durability` | `1` | Iron Footing: added resistance per 100% increased ballista and building durability |
| `Tunables` | `siege.brace-max` | `0.85` | Iron Footing: most stagger resistance |
| `Tunables` | `siege.mark-seconds` | `12` | Siege Order: a mark lasts this long after your last crossbow hit on it |
| `Tunables` | `siege.head-up` | `0.45` | Ballista on the Head: how high over the head the crossbow rides (and its bolts leave) |
| `Tunables` | `siege.head-length` | `0.9` | Ballista on the Head: length of the crossbow over the head |
| `Tunables` | `siege.salvo-gap` | `0.2` | Siege Thunder: seconds between the salvo shots of your ballistas |
| `Tunables` | `siege.salvo-more` | `0.5` | Siege Thunder: more damage of each ballista's first hit on the new mark |
| `Tunables` | `siege.salvo-cooldown` | `6` | Siege Thunder: a salvo starts at most this often |
| `Tunables` | `siege.transfer-seconds` | `5` | Field Forge: a packed ballista re-assembles this long after it is placed again (shortened by ballista placement speed) |
| `Tunables` | `siege.rush-seconds` | `3` | Ratchet Strike: how long the repaired ballista is quickened |
| `Tunables` | `siege.rush-firerate` | `0.5` | Ratchet Strike: increased fire rate of the repaired ballista |
| `Tunables` | `siege.rush-buildup` | `0.5` | Ratchet Strike: increased ailment chance and build-up of the repaired ballista's hits (one sum with its builder's ailment rows) |
| `Tunables` | `siege.runes-seconds` | `3` | Runes on the Frame: how long the repaired ballista carries your infusion |
| `Tunables` | `siege.runes-share` | `0.35` | Runes on the Frame: share of your stored infusion damage each of its shots adds |
| `Tunables` | `siege.charge-cooldown` | `3` | Wound to the Limit: a repair charges a ballista at most this often (one limiter for all your ballistas) |
| `Tunables` | `jotun.charge-every` | `2` | Rhythm of the Giant: every this many performed slams, one counts as charged |
| `Tunables` | `jotun.leap-speed` | `9` | Giant's Leap: forward speed of the leap |
| `Tunables` | `jotun.leap-up` | `7` | Giant's Leap: upward speed of the leap |
| `Tunables` | `kvasir.low` | `0.5` | Kvasir's Blood: a mead that only restores health, stamina or eitr is drunk below this share of it |
| `Tunables` | `jotun.leap-hit` | `0.6` | Giant's Leap: seconds of the slam swing until its blow, before the first leap measures it |
| `Tunables` | `jotun.leap-wait` | `2` | Giant's Leap: the slam lands at the latest this long after the take-off |
| `Tunables` | `jotun.landing-area` | `0.04` | With All the Weight: landing slam area per metre of fall |
| `Tunables` | `jotun.landing-push` | `0.06` | With All the Weight: landing slam knockback per metre of fall |
| `Tunables` | `jotun.landing-stagger` | `0.01` | With All the Weight: landing slam stagger build-up per 20 maximum carry weight |
| `Tunables` | `jotun.fissure-length` | `8` | Split the Earth: fissure length |
| `Tunables` | `jotun.fissure-width` | `1.6` | Split the Earth: fissure width |
| `Tunables` | `jotun.fissure-seconds` | `6` | Split the Earth: how long a fissure lasts |
| `Tunables` | `jotun.memory-share` | `0.4` | The Earth Remembers: share of remaining ailments moved onto the ground |
| `Tunables` | `jotun.memory-seconds` | `4` | The Earth Remembers: how long the ground area lasts |
| `Tunables` | `jotun.memory-wait` | `0.6` | The Earth Remembers: how long the slammer waits for other machines' creatures before the area is made |
| `Tunables` | `jotun.memory-area` | `1` | The Earth Remembers: ground area radius as a share of the slam's own radius |
| `Tunables` | `jotun.pin-reach` | `1.6` | Pin to the Wall: how close behind the enemy an obstacle must be |
| `Tunables` | `jotun.pin-stagger` | `0.5` | Pin to the Wall: stagger build-up per point of remaining knockback |
| `Tunables` | `ailment.poison-look` | `0.3` | Poison smoke on poisoned creatures: share of the game's own (1 - unchanged) |
| `Tunables` | `venom.reserve-share` | `0.5` | Venom Reserve: share of the poison past your poison limit (or past a full ground gauge) that is kept |
| `Tunables` | `venom.reserve-cap` | `0.5` | Venom Reserve: most the reserve holds (1 = 100% poison chance) |
| `Tunables` | `venom.reserve-seconds` | `8` | Venom Reserve: how long a reserve lasts unused |
| `Tunables` | `venom.squeeze-rate` | `2` | Squeeze the Venom: how many times faster the squeezed poison deals what it has left |
| `Tunables` | `venom.brood-share` | `0.5` | Serpent Brood: share of your remaining poison passed to the next enemy |
| `Tunables` | `venom.shed-share` | `0.5` | Shed the Skin: share of the poison on you a dodge roll sheds |
| `Tunables` | `venom.shed-cooldown` | `6` | Shed the Skin: cooldown |
| `Tunables` | `venom.shed-seconds` | `3` | Shed the Skin: how long the poison trail lasts |
| `Tunables` | `venom.shed-weapon-share` | `0.25` | Shed the Skin: trail damage per second as a share of your weapon's poison damage |
| `Tunables` | `venom.shed-inherit` | `0.5` | Shed the Skin: share of the shed poison the trail deals |
| `Tunables` | `venom.shed-inherit-cap` | `0.25` | Shed the Skin: most shed poison the trail carries, as a share of your maximum health |
| `Tunables` | `venom.fangs-build` | `0.4` | Two Fangs: increased poison build-up of a hit with another weapon than the last one on the target |
| `Tunables` | `venom.fangs-window` | `3` | Two Fangs: the previous weapon counts this long after its hit |
| `Tunables` | `venom.fever-delay` | `2` | Quiet Fever: seconds without your manual hit before the poison starts to grow |
| `Tunables` | `venom.fever-ramp` | `4` | Quiet Fever: seconds the growth takes to reach its maximum |
| `Tunables` | `venom.fever-more` | `0.4` | Quiet Fever: most more poison damage |
| `Tunables` | `venom.harvest-share` | `0.5` | Gather the Bitterness: share of your poison on the killed enemy kept as a charge |
| `Tunables` | `venom.harvest-cap` | `0.5` | Gather the Bitterness: most a charge holds (1 = 100% poison chance) |
| `Tunables` | `venom.harvest-seconds` | `10` | Gather the Bitterness: how long a charge waits for the next hit |
| `Tunables` | `arena.rush-gap` | `0.4` | Press the Line: gap between the remaining echo thrusts after the target's new stagger, as a share of the usual gap |
| `Tunables` | `arena.measure-share` | `0.6` | Measure of the Spear: a thrust counts as far when the enemy is at least this share of the weapon's reach away |
| `Tunables` | `arena.measure-damage` | `0.6` | Measure of the Spear: more damage of the empowered echo thrust |
| `Tunables` | `arena.parry-seconds` | `10` | Champion's Answer: the parry's echo charge waits this long for a spear thrust |
| `Tunables` | `arena.step-window` | `0.6` | Footwork in the Sand: the retreating step can be taken this long after the thrust's blow |
| `Tunables` | `arena.step-distance` | `1.8` | Footwork in the Sand: length of the retreating step |
| `Tunables` | `arena.step-seconds` | `0.2` | Footwork in the Sand: duration of the retreating step |
| `Tunables` | `arena.step-stamina` | `10` | Footwork in the Sand: stamina cost of the retreating step |
| `Tunables` | `arena.anchor-still` | `0.3` | Pinned on the Point: closer than this to the point of the thrust, an echo thrust does not push at all |
| `Tunables` | `arena.sweep-radius` | `4` | Next Opponent: the rest of the series moves to an enemy this close to the fallen target |
| `Tunables` | `arena.oath-seconds` | `3` | Answering Step: after a block, the next melee attack within this time steps in |
| `Tunables` | `arena.oath-step` | `2.5` | Answering Step: longest step towards the enemy |
| `Tunables` | `arena.oath-gap` | `0.6` | Answering Step: the step stops this far from the enemy's body |
| `Tunables` | `arena.oath-range` | `6` | Answering Step: after a parry, an enemy aimed at within this range is the step's target |
| `Tunables` | `arena.oath-step-seconds` | `0.2` | Answering Step: duration of the step |
| `Tunables` | `linkwarden.spectral-damage` | `0.4` | Spectral Response: damage of the spectral copy as a share of your weapon's blow |
| `Tunables` | `linkwarden.spectral-cooldown` | `0.6` | Spectral Response: at most one spectral copy per linked ally this often |
| `Tunables` | `linkwarden.spectral-delay` | `0.45` | Spectral Response: flight time of the spectral copy to the target |
| `Tunables` | `linkwarden.spectral-range` | `30` | Spectral Response: furthest target from you |
| `Tunables` | `linkwarden.last-thread-damage` | `2` | The Last Thread: share of a linked ally's damage you take |
| `Tunables` | `asc.small-mult` | `2.5` | Ascendancy classes: a class's small node is the attribute tab's small tier times this (the panel applies it on saving the class shelf) |
| `Tunables` | `headhunter.save-cap` | `0.3` | Head Hunter: the most a boss altar's offering can be spared, one roll a summon |
| `Tunables` | `asc.respec` | `5` | Ascendancy classes: refund price of a class node, in tree points' refund prices |
| `Tunables` | `asc.points` | `8` | Ascendancy classes: points of every class tree (each small or notable node costs one) |
| `Tunables` | `weaver.charge-seconds` | `10` | Three Voices: how long each resonance charge lasts |
| `Tunables` | `weaver.concord-share` | `0.3` | Concord of Elements: share of the cast's damage gained as extra damage, split evenly over fire, cold and lightning |
| `Tunables` | `weaver.attune-max` | `4` | Single Voice: most attunement stacks |
| `Tunables` | `weaver.attune-buildup` | `0.1` | Single Voice: increased ailment build-up per attunement stack |
| `Tunables` | `weaver.attune-seconds` | `10` | Single Voice: attunement fades this long after the last cast of its element |
| `Tunables` | `weaver.flame-share` | `0.5` | Memory of Flame: share of the chill left turned into a burning surge |
| `Tunables` | `weaver.flame-max` | `3` | Memory of Flame: most chill seconds released by one hit |
| `Tunables` | `weaver.flame-power` | `1` | Memory of Flame: seconds of the burning's own damage per released chill second |
| `Tunables` | `weaver.storm-extend` | `1` | Quiet Storm: chill hold added by one cold hit on a shocked enemy |
| `Tunables` | `weaver.storm-max` | `6` | Quiet Storm: the chill's hold never reaches further ahead than this |
| `Tunables` | `weaver.mantle-charge` | `0.1` | Elemental Mantle: resistance to its element per resonance charge |
| `Tunables` | `weaver.mantle-attune` | `0.3` | Elemental Mantle: resistance to the attuned element at full attunement |
| `Tunables` | `weaver.shift-speed` | `0.4` | Pattern Shift: increased cast speed of the next manual cast of another element |
| `Tunables` | `weaver.shift-seconds` | `10` | Pattern Shift: how long the readied shift waits for a cast |
| `Tunables` | `phantomasc.share` | `0.36` | Dense Reflection: share of the original hit a phantom strike deals (instead of phantom.damage) |
| `Tunables` | `phantomasc.return-seconds` | `4` | Return of the Shade: how long the charge from a dodge roll waits for a melee hit (x buff duration) |
| `Tunables` | `phantomasc.guard-evasion` | `0.4` | Partial Presence: increased evasion rating after making a phantom strike |
| `Tunables` | `phantomasc.guard-seconds` | `2.5` | Partial Presence: how long the evasion lasts after the last phantom strike (x buff duration) |
| `Tunables` | `phantomasc.mark-seconds` | `8` | Marked by the Double: how long a phantom's mark waits for your manual hit (x buff duration) |
| `Tunables` | `phantomasc.mark-buildup` | `0.6` | Marked by the Double: increased build-up of the matching ailment on the hit that spends the mark |
| `Tunables` | `phantomasc.pursuit-reach` | `0.5` | Step Beyond: increased reach of phantom strikes looking for another enemy |
| `Tunables` | `storm.cloud-radius` | `4` | Ride the Storm: radius of the rain under your cloud (grows with area of effect) |
| `Tunables` | `storm.reach-height` | `5` | Open Sky: clearance under you that gives the full area bonus (no surface below counts as this) |
| `Tunables` | `storm.reach-max` | `1` | Open Sky: more area of effect at full clearance (1 = twice the radius) |
| `Tunables` | `storm.will-interval` | `1.5` | Will of Thunder: seconds between chance checks (fixed, not tied to frames or enemy count) |
| `Tunables` | `storm.will-chance` | `0.35` | Will of Thunder: chance per check (the total is capped at 100%) |
| `Tunables` | `storm.will-share` | `0.5` | Will of Thunder: lightning of a strike as a share of your weapon's damage |
| `Tunables` | `storm.will-floor` | `10` | Will of Thunder: least lightning of a strike before your bonuses |
| `Tunables` | `storm.flesh-window` | `1` | Conductive Flesh: at most one extra check this often (many targets of one blow give one) |
| `Tunables` | `storm.split-buildup` | `0.5` | Split the Sky: increased shock build-up of a critical hit on a wet enemy |
| `Tunables` | `storm.victory-adrenaline` | `5` | Thunder of Victory: adrenaline per shocked enemy killed (before adrenaline gain) |
| `Tunables` | `storm.echo-seconds` | `6` | Echo of the Storm: seconds of the raised chance after a trinket activation (longer with buff duration) |
| `Tunables` | `storm.echo-chance` | `0.3` | Echo of the Storm: chance added to every Will of Thunder check meanwhile |
| `Tunables` | `storm.ward-reduction` | `0.2` | Mantle of Rain: reduced damage taken from a wet enemy's hit within your presence, while you are wet |
| `Tunables` | `meadjarl.throw-stamina` | `10` | Bottle in Hand: stamina of one throw (stamina cost rows of attacks and throwing apply) |
| `Tunables` | `meadjarl.throw-speed` | `20` | Bottle in Hand: launch speed of a thrown bottle |
| `Tunables` | `meadjarl.throw-gravity` | `12` | Bottle in Hand: gravity on a thrown bottle |
| `Tunables` | `meadjarl.throw-release` | `0.34` | Bottle in Hand: from the swing to the bottle leaving the hand (shorter with attack and throwing speed) |
| `Tunables` | `meadjarl.throw-recover` | `0.32` | Bottle in Hand: after the release until the next throw (shorter with attack and throwing speed) |
| `Tunables` | `meadjarl.throw-range` | `45` | Bottle in Hand: furthest aimed point |
| `Tunables` | `meadjarl.bottle-damage-top` | `150` | Bottle in Hand: base damage of a tier 6 (Ashlands) mead's bottle; tiers between go in a straight line from the tier 1 damage |
| `Tunables` | `meadjarl.bottle-damage` | `30` | Bottle in Hand: base damage of a tier 1 (Meadows) mead's bottle that hits an enemy, in the mead's element (every damage row of a thrown projectile applies; owner 03.11.2026: on a par with a bow and arrows of the same biome) |
| `Tunables` | `meadjarl.slow` | `0.3` | Bottle in Hand: a movement-speed mead's bottle slows the enemy it hits by this share |
| `Tunables` | `meadjarl.slow-seconds` | `3` | Bottle in Hand: how long a movement-speed mead's slow lasts |
| `Tunables` | `meadjarl.ally-catch` | `0.7` | To Your Health: an ally this close to the bottle's path catches it |
| `Tunables` | `meadjarl.brew-base` | `18` | Battle Brew: poison damage of the shatter per point of the mead's strength |
| `Tunables` | `meadjarl.brew-radius` | `2.6` | Battle Brew: radius of the shatter (area of effect rows apply) |
| `Tunables` | `meadjarl.brew-poison-chance` | `1` | Battle Brew: poison chance of the shatter's hit on each enemy (increased and more poison chance apply; above 100% extra stacks) |
| `Tunables` | `meadjarl.strength-step` | `0.5` | Battle Brew: strength gained per brewing tier of the mead above the first (tier 1 = strength 1) |
| `Tunables` | `meadjarl.smash-extend` | `3` | The Last Drop: seconds added to one running mead effect per throw that hits an enemy (buff duration applies) |
| `Tunables` | `meadjarl.smash-max` | `30` | The Last Drop: most seconds added to one mead effect |
| `Tunables` | `meadjarl.blend-step` | `0.15` | Blend: more effect and damage of the next bottle per blend stack |
| `Tunables` | `meadjarl.blend-max` | `3` | Blend: most blend stacks |
| `Tunables` | `meadjarl.blend-seconds` | `20` | Blend: stacks fade this long after the last throw (buff duration applies) |
| `Tunables` | `meadjarl.toast-share` | `0.5` | Passing Cup: share of the drunk mead's duration allies get |
| `Tunables` | `meadjarl.toast-radius` | `10` | Passing Cup: allies this close share the drink (area of effect rows apply) |
| `Tunables` | `meadjarl.cellar-more` | `0.25` | Aged in the Cask: more effect of meads, every way they are used |
| `Tunables` | `meadjarl.feast-share` | `0.35` | Feast before Battle: share of each stamina cost deferred into the debt |
| `Tunables` | `meadjarl.feast-cap` | `40` | Feast before Battle: largest debt |
| `Tunables` | `meadjarl.feast-pay` | `6` | Feast before Battle: stamina per second paid back |
| `Tunables` | `meadjarl.feast-delay` | `1.2` | Feast before Battle: paying back starts this long after the last deferred cost |
| `Tunables` | `meadjarl.barrel-effect` | `0.25` | Cellar on the Back: more effect of the barrel's mead |
| `Tunables` | `meadjarl.barrel-interval` | `60` | Cellar on the Back: instant and timed restoration of the mead becomes regeneration spread over at least this long |
| `Tunables` | `meadjarl.barrel-size` | `0.5` | Cellar on the Back: length of the barrel model on the back |
| `Tunables` | `meadjarl.comfort` | `5` | Cellar on the Back: comfort the barrel gives you and allies near you |
| `Tunables` | `meadjarl.comfort-radius` | `5` | Cellar on the Back: radius of the barrel's comfort (aura area rows apply) |
| `Tunables` | `meadjarl.aura-radius` | `8` | Endless Feast: radius of the barrel's aura (area of effect and aura area rows apply) |
| `Tunables` | `meadjarl.aura-linger` | `3` | Endless Feast: an ally keeps the aura's effect this long after leaving it |
| `Tunables` | `meadjarl.revel-hold` | `8` | Mead Courage: the fortification a drunk mead gives holds this much longer (buff duration applies) |
| `Tunables` | `soulrot.share` | `0.25` | Soul Rot Lantern: share of the damage you take each lantern repeats as spirit beams |
| `Tunables` | `soulrot.radius` | `3` | Soul Rot Lantern: reach of the beams around you (link range rows apply) |
| `Tunables` | `soulrot.falloff` | `0.5` | Soul Rot Lantern: less damage of a beam at the edge of its reach |
| `Tunables` | `soulrot.pulse` | `0.25` | Soul Rot Lantern: the damage taken gathers this long, then the lanterns fire it |
| `Tunables` | `soulrot.chain-range` | `4` | Soul Rot Lantern: a chaining beam jumps to an enemy this close to the one it struck |
| `Tunables` | `forge.drain-per-hit` | `0.4` | Living Steel: share of a blow's damage that a living weapon's item loses as durability |
| `Tunables` | `forge.hit-wear` | `1` | Living Steel: durability a living weapon's item loses per point of damage of a hit on it |
| `Tunables` | `forge.hit-wear-cap` | `1` | Living Steel: the most of a living weapon's durability one hit can take (100% = no limit) |
| `Tunables` | `construct.hit-limit` | `0.2` | Constructs: the most of their health pool one hit can take with the mastery option |
| `Tunables` | `forge.drain-per-blocked` | `0.5` | Weapon Bulwark: durability the circling weapons lose per point of damage they take off a hit reaching you (less with minion health) |
| `Tunables` | `forge.animate-delay` | `1.5` | Living Steel: a weapon put in its slot (or let go from the hand) comes alive after this long |
| `Tunables` | `forge.extra-reserve` | `40` | Living Steel: eitr reserved by the second living weapon; each one after it reserves twice the one before, the first nothing (minion reservation efficiency applies) |
| `Tunables` | `forge.revive-seconds` | `20` | Living Steel: a broken weapon cannot come alive again for this long |
| `Tunables` | `forge.revive-share` | `0.3` | Living Steel: a broken weapon comes alive again only from this share of its durability |
| `Tunables` | `forge.leash` | `25` | Living Steel: a living weapon further than this from you flies back to your side |
| `Tunables` | `forge.leash-margin` | `5` | Living Steel: a living weapon senses enemies only this much short of the leash, so it never engages what it would be pulled back from |
| `Tunables` | `forge.stuck-distance` | `8` | Living Steel: a living weapon further than this from you and not getting closer flies back to your side |
| `Tunables` | `forge.stuck-seconds` | `2.5` | Living Steel: how long a living weapon may come no closer before it flies back |
| `Tunables` | `forge.fx-motion` | `1` | Living Steel look: scale of the living motion - hover, drift, wind-up, lunge, the bow of the flight back (0 holds the weapon in the hand's pose) |
| `Tunables` | `forge.fx-trail` | `1` | Living Steel look: width and life of the hot trail behind a fast-moving weapon (0 none) |
| `Tunables` | `forge.fx-glow` | `1` | Living Steel look: strength of the ember glow on the weapon's edge, its light and the sparks off its tip (0 none) |
| `Tunables` | `forge.fx-sound-volume` | `1` | Living Steel sound: volume of a living weapon's own sounds - the hover hum, the whoosh of the lunge, the ring of its tip (0 silent) |
| `Tunables` | `forge.order-seconds` | `8` | Hammer's Order: how long the named target stays the living weapons' order |
| `Tunables` | `forge.order-gap` | `0.3` | Hammer's Order: gap between two living weapons' attacks on the named target (shorter with minion attack speed) |
| `Tunables` | `forge.guard-share` | `0.4` | Weapon Bulwark: share of each hit reaching you that the circling weapons take |
| `Tunables` | `forge.guard-reach` | `12` | Weapon Bulwark: living weapons this close join the guard |
| `Tunables` | `forge.guard-radius` | `1.1` | Weapon Bulwark: radius of the circle the weapons keep around you |
| `Tunables` | `forge.rally-cooldown` | `8` | Call of the Anvil: cooldown of a recall that strikes |
| `Tunables` | `forge.rally-damage` | `1` | Call of the Anvil: damage of the recall's strike as a share of the weapon's blow |
| `Tunables` | `forge.rally-speed` | `18` | Call of the Anvil: flight speed of the recalled weapon (faster with minion movement speed) |
| `Tunables` | `forge.rally-width` | `1` | Call of the Anvil: enemies this close to the flight line are struck |
| `Tunables` | `forge.quench-per-100` | `3` | Edge of Ages: base damage added per 100 of the weapon's current durability |
| `Tunables` | `forge.masterwork-per-100` | `0.06` | Maker's Mark: increase of an armour piece's own base defences per 100 of its maximum durability |
| `Tunables` | `forge.masterwork-cap` | `0.6` | Maker's Mark: most increase of one armour piece's base defences |
| `Tunables` | `forge.inherit` | `0.5` | Shared Temper: share of your fitting increased damage and attack speed your living weapons inherit |
| `Tunables` | `forge.self-damage` | `0.25` | Shared Temper: your own damage multiplier |
| `Tunables` | `forge.kinship-speed` | `0.5` | One with the Steel: attack speed multiplier of living weapons |
| `Tunables` | `forge.kinship-damage` | `0.5` | One with the Steel: damage multiplier of living weapons' blows |
| `Tunables` | `forge.mend-rate` | `0.01` | Eternal Forge: share of maximum durability restored per second (faster with work speed for repairing) |
| `Tunables` | `aftershock.delay` | `0.45` | Delay between a slam and its aftershock |
| `Tunables` | `strike.interval` | `0.12` | Gap between additional strikes |
| `Tunables` | `strike.focus-damage` | `0.5` | Focused Strikes: damage of each additional strike |
| `Tunables` | `strike.reach` | `4.5` | Additional strikes reach from the attacker |
| `Tunables` | `strike.radius` | `5` | Additional strikes search around the first target |
| `Tunables` | `immobilize.duration` | `2` | Base duration of immobilize |
| `Tunables` | `immobilize.boss-resist` | `0.5` | Bosses: share of the immobilize chance they shrug off |
| `Tunables` | `immobilize.boss-immunity` | `5` | Bosses: immune to immobilize this long after one ends |
| `Tunables` | `immobilize.burst` | `0.05` | Rootburst: poison damage as a share of the dead enemy's maximum health |
| `Tunables` | `immobilize.burst.radius` | `4` | Rootburst radius |
| `Tunables` | `chain.damage` | `0.25` | Chain Lightning: lightning damage as a share of the triggering hit |
| `Tunables` | `chain.targets` | `3` | Chain Lightning: enemies struck before Limit |
| `Tunables` | `chain.range` | `8` | Chain Lightning: leap distance |
| `Tunables` | `phantom.damage` | `0.24` | Phantom strike share of the original outgoing hit |
| `Tunables` | `phantom.stagger` | `0.5` | Phantom strike stagger as a share of the original hit's stagger |
| `Tunables` | `charge.cooldown` | `3` | Shared cooldown between successful attack charges |
| `Tunables` | `charge.source-cooldown` | `2` | Cooldown of each charge source (cast, jump, parry...) after it charged the attack |
| `Tunables` | `charge.source-cooldown.crit` | `1.2` | Cooldown of the critical-hit charge source after it charged the attack |
| `Tunables` | `phantom.radius` | `6` | Phantom strikes pick a random enemy this close to the struck one |
| `Tunables` | `phantom.interval` | `0.1` | Gap between phantom strikes of one hit |
| `Tunables` | `phantom.delay` | `0.15` | Delay before the first phantom strike |
| `Tunables` | `echo.delay` | `0.2` | Spell Echo: delay before a charged staff cast repeats when the tree gives none |
| `Tunables` | `behind.range` | `8` | Behind the Guard: how far the aimed enemy may be |
| `Tunables` | `created.base` | `8` | Burst strength of a created target at the first stage |
| `Tunables` | `created.stage-growth` | `1.55` | Burst strength growth per world stage |
| `Tunables` | `spore.limit` | `3` | Spores existing at once |
| `Tunables` | `spore.life` | `12` | Spore life |
| `Tunables` | `spore.radius` | `2.5` | Spore presence radius |
| `Tunables` | `spore.burst-radius` | `1.4` | Spore burst radius, times its presence radius |
| `Tunables` | `spore.tick` | `2` | Spore presence: time between poison puffs |
| `Tunables` | `spore.presence` | `0.08` | Spore presence: poison of a puff, of the spore's strength |
| `Tunables` | `spore.poison` | `1` | Spore burst poison, of the spore's strength |
| `Tunables` | `spore.ailment-damage` | `2` | Ailment damage of the spore's own poison |
| `Tunables` | `spore.anchor-share` | `0.5` | Share of a hit's element anchored on a spore |
| `Tunables` | `spore.relay-radius` | `1.5` | Burst in Chain reach, times the burst radius |
| `Tunables` | `spore.scale` | `2.2` | Spore model size |
| `Tunables` | `crystal.limit` | `3` | Ice crystals existing at once |
| `Tunables` | `bell.limit` | `1` | Mountain Bells existing at once |
| `Tunables` | `bell.life` | `20` | Mountain Bell: seconds it stands |
| `Tunables` | `bell.cooldown` | `8` | Mountain Bell: cooldown of the call, the character's |
| `Tunables` | `bell.radius` | `4` | Mountain Bell: radius of its wave (area grows the circle's area) |
| `Tunables` | `bell.range` | `14` | Mountain Bell: farthest spot the call reaches |
| `Tunables` | `bell.near` | `3` | Mountain Bell: nearest spot to the caller |
| `Tunables` | `bell.slope` | `38` | Mountain Bell: steepest ground it stands on |
| `Tunables` | `bell.fall` | `0.7` | Mountain Bell: seconds of the fall |
| `Tunables` | `bell.warn` | `3` | Mountain Bell: warning before it leaves |
| `Tunables` | `bell.wave-speed` | `15` | Mountain Bell: speed of the wave's front |
| `Tunables` | `bell.toll-gap` | `0.6` | Mountain Bell: shortest gap between full tolls of one bell; hits inside it ring as usual, the sound is lighter |
| `Tunables` | `bell.volume` | `0.7` | Mountain Bell: volume of the toll |
| `Tunables` | `bell.pitch` | `0.85` | Mountain Bell: pitch of the toll against the game's bell (three quarters of its energy is already under 160 Hz: lower only speakers with bass can play) |
| `Tunables` | `bell.durability` | `100` | Mountain Bell: durability, runs out in its life |
| `Tunables` | `crystal.birth-every` | `3` | Shortest gap between ice crystals grown at one enemy |
| `Tunables` | `crystal.life` | `10` | Ice crystal life |
| `Tunables` | `crystal.radius` | `3` | Ice crystal burst radius |
| `Tunables` | `crystal.durability` | `25` | Ice crystal durability |
| `Tunables` | `crystal.burst` | `1.2` | Ice crystal cold burst, of its strength |
| `Tunables` | `crystal.pick-burst` | `0.6` | Crush the Ice: burst of a crystal shattered by a pickaxe |
| `Tunables` | `crystal.impact-stagger` | `1.5` | Shatter the Ice: stagger of the burst |
| `Tunables` | `crystal.scale` | `2.5` | Ice crystal model size |
| `Tunables` | `shard.limit` | `3` | Armour shards existing at once |
| `Tunables` | `shard.life` | `8` | Armour shard life |
| `Tunables` | `shard.radius` | `3` | Armour shard burst radius |
| `Tunables` | `shard.burst` | `1` | Armour shard burst, of its strength |
| `Tunables` | `shard.armour-break` | `0.3` | Armour broken by a shard burst |
| `Tunables` | `aura.pulse` | `0.5` | How often an aura refreshes its effect on allies |
| `Tunables` | `aura.burst-strength` | `1.6` | Guarding Pulse: strength of the burst |
| `Tunables` | `aura.burst-seconds` | `3` | Guarding Pulse: burst length |
| `Tunables` | `aura.burst-cooldown` | `10` | Guarding Pulse: cooldown |
| `Tunables` | `link.circle-efficiency` | `0.4` | Link effectiveness with the Shared Circle |
| `Tunables` | `link.nearby-efficiency` | `1` | Nearby links (the gem): link effectiveness while it works, at its first level (it grows with the gem's level) |
| `Tunables` | `link.memory-seconds` | `5` | Thread of Memory: base link retention |
| `Tunables` | `link.circle-radius` | `4` | Shared Circle base radius |
| `Tunables` | `link.contact-tolerance` | `0.35` | How long a link survives a missed beam tick without a retention source |
| `Tunables` | `link.break-range` | `40` | Distance at which any link breaks |
| `Tunables` | `link.damage-cap` | `0.8` | Most of a hit that links can move away from an ally |
| `Tunables` | `link.wood-range` | `15` | Staff of Bonds beam range |
| `Tunables` | `link.runic-range` | `20` | Runic Staff of Bonds beam range |
| `Tunables` | `link.range-per-quality` | `1.5` | Beam range per staff quality level |
| `Tunables` | `link.contact-radius` | `0.5` | Beam contact radius around the aim line |
| `Tunables` | `link.wood-upkeep` | `4` | Staff of Bonds eitr per second while channelling |
| `Tunables` | `link.runic-upkeep` | `3` | Runic Staff of Bonds eitr per second while channelling |
| `Tunables` | `thorns.contact-interval` | `1` | Barbed Carapace: shortest gap between two contact thorns on the same enemy |
| `Tunables` | `thorns.contact-reach` | `0.35` | Barbed Carapace: how close the bodies must be to count as contact |
| `Tunables` | `slide.min-speed` | `0.85` | Momentum slide: how fast (share of your sprint) you must be moving for a crouch to start a slide on flat ground |
| `Tunables` | `slide.boost` | `1.15` | Momentum slide: speed multiplier when a slide starts from momentum |
| `Tunables` | `slide.window` | `0.4` | Momentum slide: how long after landing (or before it, crouch pressed in the air) a crouch still starts a slide |
| `Tunables` | `slide.flat-friction` | `3.5` | Momentum slide: speed lost per second while sliding on flat ground |
| `Tunables` | `slide.cooldown` | `1` | Momentum slide: a momentum slide can start again only after this long |
| `Tunables` | `throw.flight-time` | `1.4` | Weapon Return: how long a thrown weapon flies before it turns back (faster projectiles fly farther) |
| `Tunables` | `link.hold-range` | `1.25` | Staff of Bonds: a held link survives up to this share of the beam range while channelling |
| `Tunables` | `link.hold-angle` | `40` | Staff of Bonds: how far the crosshair may drift off a held ally before the link lets go |
| `Tunables` | `link.hold-eitr` | `2` | Eitr per second for each staff link that lives without the beam |
| `Tunables` | `link.tick` | `0.2` | Beam tick of a link staff |
| `Tunables` | `link.comfort-share` | `0.5` | Share of comfort given to a linked ally |
| `Tunables` | `link.trinket-share` | `0.5` | Share of a trinket's effect given to linked allies |
| `Tunables` | `link.mead-share` | `0.4` | Share of a mead's healing given to linked allies |
| `Tunables` | `cleanse.cooldown` | `12` | Clean Parry cooldown |
| `Tunables` | `comfort.torch-hearth` | `2` | Comfort of a lit torch in hand |
| `Tunables` | `companion.command-range` | `60` | Reach of the Leader's Horn commands |
| `Tunables` | `companion.recall-distance` | `40` | Distance beyond which a recalled companion is moved to you |
| `Tunables` | `companion.move-cooldown` | `10` | Shortest gap between two safe moves of a companion |
| `Tunables` | `companion.stuck-seconds` | `6` | How long a companion may fail to come closer before it counts as stuck |
| `Tunables` | `token.lifetime` | `6` | How long a next-hit opening waits for its hit |
| `Tunables` | `adrenaline.near-full` | `0.8` | Share of the adrenaline bar that counts as nearly full |
| `Tunables` | `adrenaline.flash-duration` | `0.7` | Trinket effect duration with Flash Response |
| `Tunables` | `mead.measured-seconds` | `6` | Time over which Measured Sip spreads a mead |
| `Tunables` | `winter-debt.share` | `0.3` | Winter's Debt: share of the damage of each enemy hit that is deferred |
| `Tunables` | `winter-debt.seconds` | `3` | Winter's Debt: seconds over which the deferred damage is dealt |
| `Tunables` | `empty-throne.limit` | `1` | The Empty Throne: summoned skeletons at once |
| `Tunables` | `empty-throne.damage-more` | `1` | The Empty Throne: more damage of the summoned skeleton (a share: 1 = x2) |
| `Tunables` | `empty-throne.health-more` | `1` | The Empty Throne: more health of the summoned skeleton (a share: 1 = x2) |
| `Tunables` | `endurance.base` | `0.2` | Base endurance damage reduction |
| `Tunables` | `endurance.cap` | `0.75` | Highest endurance damage reduction |
| `Tunables` | `shield.recharge-burst-cd` | `0.3` | Shortest time between two instant rune shield recharges (seconds of recharge on an event) |
| `Tunables` | `shield.delay-cap` | `0.75` | Highest rune shield recharge delay reduction |
| `Tunables` | `endurance.blood-per-strength` | `0.0575` | Endurance threshold per point of strength |
| `Tunables` | `endurance.carry-share` | `0.2` | Share of maximum carry weight given up |
| `Tunables` | `endurance.carry-to-threshold` | `0.25` | Endurance threshold per point of carry weight given up |
| `Tunables` | `footing.share` | `0.5` | Share of stagger taken while blocking that costs stamina instead |
| `Tunables` | `footing.stamina-per-stagger` | `0.5` | Stamina paid per point of stagger moved |
| `Tunables` | `braced.max` | `200` | Most knockback stored behind a raised shield |
| `Tunables` | `braced.window` | `3` | How long stored knockback waits for the next shield push |
| `Tunables` | `glancing.reply-share` | `0.5` | Share of prevented damage carried to the next primary hit |
| `Tunables` | `glancing.reply-window` | `4` | How long the stored reply waits |
| `Tunables` | `glancing.reply-max` | `200` | Most damage the reply can carry |
| `Tunables` | `xp.ally-kill` | `1` | Experience for a kill by a companion, minion or pet (share of a normal kill, split among players nearby) |
| `Tunables` | `xp.blight-kill` | `0.02` | Experience for a kill of the Blight Mist's own creature (its heralds, waves, warden, a corrupted monolith's guards); a creature of the world inside a mist pays as usual |
| `Tunables` | `offering.regrow-days` | `16` | Boss offering nests (dragon egg): in-game days to grow back |
| `Tunables` | `evasion.accuracy.base` | `30` | Enemy accuracy at level 0 |
| `Tunables` | `evasion.accuracy.per-level` | `0.48` | Enemy accuracy per creature level |
| `Tunables` | `evasion.accuracy.growth` | `1` | Exponent on creature level in enemy accuracy (1 = straight line) |
| `Tunables` | `evasion.accuracy.per-star` | `0.15` | Enemy accuracy per star |
| `Tunables` | `evasion.hit-factor` | `1.25` | Unused since 22.10.2026 (the old curve 1 - H*A/(A+E)); kept for old configs |
| `Tunables` | `evasion.full-ratio` | `3` | Evasion rating per point of enemy accuracy that gives 100% chance to evade (chance = rating / (this × accuracy)) |
| `Tunables` | `permadeath.oneshot-share` | `0.95` | Permadeath one-shot guard: a single hit above this share of maximum health counts as a one-shot |
| `Tunables` | `permadeath.oneshot-cooldown` | `1800` | Permadeath one-shot guard: cooldown |
| `Tunables` | `permadeath.mercy-hours` | `2` | Permadeath right to a mistake: hours of play before the right comes back |
| `Tunables` | `evasion.cap` | `1.5` | Most pre-decay chance to evade a hit |
| `Tunables` | `evasion.decay` | `0.8` | Each successful evasion keeps this share of the chance against all attackers |
| `Tunables` | `evasion.decay-reset` | `8` | Global evasion count resets after no eligible incoming hit for this long |
| `Tunables` | `evasion.decay-reset-boss` | `30` | Legacy setting: unused since evasion decay became global |
| `Tunables` | `evasion.stamina-cost` | `0.18` | Maximum stamina cost of a successful evasion, as a share of maximum stamina |
| `Tunables` | `equipment.rune-shield.coefficient` | `1` | Armour base converted to rune shield (owner 04.12.2026: a rune shield base gets its whole vanilla armour as rune shield; was 54% on top) |
| `Tunables` | `equipment.rune-shield.armour-kept` | `0.3333333` | A rune shield base keeps this share of its vanilla armour as armour (owner 04.12.2026: 30 armour -> 30 rune shield and 10 armour) |
| `Tunables` | `equipment.shield.armour` | `0.25` | A shield's own armour as a share of its base block power |
| `Tunables` | `evasion.stamina-cost-min` | `0.04` | Minimum evasion cost as a share of maximum stamina |
| `Tunables` | `evasion.cost-low-hit` | `0.3` | Damage / maximum health below which evasion has minimum cost |
| `Tunables` | `evasion.cost-full-hit` | `2` | Damage / maximum health at which evasion reaches its full cost |
| `Tunables` | `equipment.evasion.coefficient` | `1.0125` | Armour base converted to evasion rating for newly created equipment |
| `Tunables` | `equipment.armour.kept` | `1` | Converted equipment keeps this share of its original armour as armour (t1083; owner 18.10.2026: all of it - every item gives its full armour, evasion and rune shield come on top) |
| `Tunables` | `evasion.entropy-reset` | `6` | Idle time before a new evasion sequence |
| `Tunables` | `splash.radius` | `3` | Hit splash radius |
| `Tunables` | `companion.near.range` | `10` | Nearby keeper distance |
| `Tunables` | `consecutive.hits` | `2` | Consecutive hits required |
| `Tunables` | `fortification.limit` | `5` | Base fortification limit |
| `Tunables` | `fortification.duration` | `4` | Fortification duration |
| `Tunables` | `fortification.cooldown` | `1` | Time between fortification gains |
| `Tunables` | `fortification.reduction` | `0.02` | Reduced hit damage per fortification |
| `Tunables` | `target.near.range` | `4` | Nearby enemy distance |
| `Tunables` | `target.far.range` | `10` | Distant enemy distance |
| `Tunables` | `bow.falloff.start` | `12` | Bows: full damage up to this distance |
| `Tunables` | `bow.falloff.end` | `28` | Bows: damage reaches the floor at this distance |
| `Tunables` | `ranged.falloff.floor` | `0.2` | Bows: damage multiplier at and beyond the far distance |
| `Tunables` | `thorns.increased.base` | `5` | Base thorns when increased thorns are your only source |
| `Tunables` | `honey.stores` | `2` | How many times more honey an own hive holds |
| `Tunables` | `cask.mult` | `2` | How many times higher own meads stack |
| `Tunables` | `stable.mult` | `2` | How many times longer tamed animals near a building stay fed |
| `Tunables` | `beastcarry.size` | `1.9` | Largest animal that can be carried (body length or height) |
| `Tunables` | `lightframe.loss` | `0.5` | Support lost per piece on own builds, as a share of the usual |
| `Tunables` | `nightforager.extra` | `1` | Extra copies a pickable gives at night |
| `Tunables` | `deepcast.mult` | `2` | How many times farther a fishing cast flies |
| `Tunables` | `ancientgrain.rolls` | `2` | How many times extra wood rolls on ancient, fine and Yggdrasil wood |
| `Tunables` | `crowding.spacing` | `0.5` | Spacing plants need, as a share of the usual |
| `Tunables` | `food.hearty` | `1.35` | How many times stronger a Hearty Meal feeds (health, stamina and eitr of that portion) |
| `Tunables` | `climb.cost` | `15` | Stamina a pull-up onto a ledge costs (a low ledge vaulted at once costs half) |
| `Tunables` | `run.speed.drain` | `3.333333` | Extra run stamina per 1% of movement speed above normal (in %) |
| `Tunables` | `creature.armour` | `0.2` | Creature armour: share of the reference weapon damage of their level's land, full from the Mountain on (0 in the Meadows, rising by level) |
| `Tunables` | `armor.effect` | `1.05` | How many times stronger a player's armour protects than its shown value |
| `Tunables` | `provoke.duration` | `15` | How long a hit keeps an enemy provoked |
| `Tunables` | `tracks.day` | `2.5` | How many times brighter tracks and gathering trails are by day |
| `Tunables` | `monolith.unique-chance` | `0.05` | Chance that a won rune monolith event also gives one of its uniques (Eye Between Worlds) with the stone's rewards |
| `Tunables` | `runic.void.chance` | `0.25` | Glyph of the Void: chance to open the first phantom socket on an item (owner 08.12.2026) |
| `Tunables` | `runic.void.falloff` | `3` | Glyph of the Void: each phantom socket the item already has divides the chance by this (3: 25%, 8.3%, 2.8%...) |
| `Tunables` | `unique.repair-dust` | `5` | Repairing a unique at a Runic Anvil or a Rune Carver Table: azurite dust per repair (to full durability) |
| `Tunables` | `disenchant.unique-mult` | `40` | Dismantling a unique or legendary item: dust multiplier over the return of an ordinary item with the same properties |
| `Tunables` | `disenchant.unique-jewel-divine` | `40` | Dismantling a unique jewel: divine dust at item level 1 |
| `Tunables` | `disenchant.unique-jewel-azurite` | `10` | Dismantling a unique jewel: azurite dust at item level 1 |
| `Tunables` | `disenchant.unique-jewel-level-step` | `249` | Dismantling a unique jewel: item levels per +100% dust (level 250 gives twice the level-1 return) |
| `Tunables` | `disenchant.unique-level-step` | `100` | Dismantling a unique: item levels per +100% dust (level 100 gives twice the level-1 return) |
| `Tunables` | `disenchant.corrupted-share` | `0.1` | Dismantling a corrupted item: Corrupted Azurite Dust given, as a share of the azurite dust it would give (plain azurite is not given) |
| `Tunables` | `monolith.trader.gap` | `150` | Distance kept between a monolith and a trader (m) |
| `Tunables` | `difficulty.boss-step-near` | `0.25` | After its boss falls: share of the next biome's strength at the biome's inner edge |
| `Tunables` | `difficulty.boss-step-far` | `0.8` | After its boss falls: share of the next biome's strength at the biome's outer edge |
| `Tunables` | `monster-power.step` | `0.1` | Monster power gained in the altar's own biome per boss trophy offered at an altar of power |
| `Tunables` | `monster-power.biome-step` | `0` | Extra monster power in the altar's own biome per boss trophy (added to the step) |
| `Tunables` | `monster-power.max` | `5` | Highest monster power multiplier (health and damage) |
| `Tunables` | `loot.white-jewel-weight` | `0.25` | Base jewels: weight of a white jewel against a magic one in the rarity roll (gear: 0, never white) |
| `Tunables` | `loot.first-unique-boost` | `3` | Unique tables: chance multiplier until the table's first drop on the server |
| `Tunables` | `azurite.mountain-zone-min` | `10` | Fewest azurite vein tries per 64 m zone of the Mountains (like obsidian) |
| `Tunables` | `azurite.mountain-zone-max` | `15` | Most azurite vein tries per 64 m zone of the Mountains (like obsidian) |
| `Tunables` | `azurite.mountain-altitude` | `100` | Lowest height above the sea for an azurite vein in the Mountains (like obsidian) |
| `Tunables` | `azurite.mountain-keep` | `0.4` | Share of azurite vein spots kept in the Mountains (the rest thinned out, standing veins included) |
| `Tunables` | `azurite.other-zone-tries` | `1` | Azurite vein tries per 64 m zone in the Black Forest, Swamp, Plains, Mistlands, Ashlands and Deep North (fraction = chance of one more) |
| `Tunables` | `azurite.respawn` | `0` | Mined-out world azurite veins grow back (1 - on, 0 - off) |
| `Tunables` | `azurite.respawn-days` | `5` | In-game days before a fully mined world azurite vein grows back in its place (always plain) |
| `Tunables` | `blight.spawn-min` | `500` | Blight Mist: nearest a new mist appears from the player it is placed for (and from any bed), first week |
| `Tunables` | `blight.spawn-band` | `1000` | Blight Mist: how much further than the nearest a new mist may appear |
| `Tunables` | `blight.spawn-step` | `150` | Blight Mist: each week the mist appears this much further out |
| `Tunables` | `blight.spawn-gap` | `800` | Blight Mist: a new mist never appears within this distance of the last few mists |
| `Tunables` | `blight.tick-share` | `0.3333` | Blight Mist: share of rolled Blight Leeches (ticks) that stay leeches; the rest become the mist's common herald (owner 27.10.2026, t1907: three times fewer ticks) |
| `Tunables` | `blight.rain-share` | `0.25` | Blight Mist blood rain: share of a player-built piece's health lost every second inside a mist |
| `Tunables` | `monolith-boss.rungard-health` | `7500` | Rungard, the Thousand-Faced Warden: health at his native level 77 before difficulty (vanilla Moder 7500) |
| `Tunables` | `monolith-boss.rungard-damage` | `1.2` | Rungard: damage of the stone golem's attacks multiplied by this |
| `Tunables` | `monolith-boss.morgrim-health` | `11000` | Morgrim, the Shattered Lord: health at his native level 97 before difficulty (vanilla Yagluth 10000) |
| `Tunables` | `monolith-boss.morgrim-damage` | `1.6` | Morgrim: damage of the stone golem's attacks multiplied by this |
| `Tunables` | `dome.rim-pass` | `1.5` | Runic dome: a projectile from under the dome passes the shell only to a creature under the dome at most this far behind it (the rim band where the shell curves in) |
| `Tunables` | `monolith-boss.spike-bleed` | `0.6` | Morgrim: bleeding build-up a landed stone spike adds, as a share of the struck player's maximum health |
| `Tunables` | `monolith-boss.altars-per-biome` | `3` | Altars of the First Warden placed in each biome of a world (their level is the biome's) |
| `Tunables` | `monolith-boss.rungard-level` | `0` | Rungard: fixed level on the biome ladder; 0 - the level of the altar he is summoned at (its biome); health, damage, summoning and servants follow it |
| `Tunables` | `monolith-boss.morgrim-level` | `0` | Morgrim: fixed level on the biome ladder; 0 - the level of the altar he is summoned at (its biome); health, damage, summoning and servants follow it |
| `Tunables` | `monolith-boss.stone-seconds` | `30` | Monolith bosses: seconds of the Stone Summoning phase (immune to all but pickaxes, calls servants) |
| `Tunables` | `monolith-boss.stone-every` | `45` | Monolith bosses: seconds of fighting between two Stone Summoning phases |
| `Tunables` | `monolith-boss.stone-first` | `25` | Monolith bosses: seconds of fighting before the first Stone Summoning |
| `Tunables` | `monolith-boss.call-every` | `2.5` | Monolith bosses: seconds between ground slams that call servants during Stone Summoning, at native level |
| `Tunables` | `monolith-boss.call-count` | `3` | Monolith bosses: servants called by one ground slam, at native level |
| `Tunables` | `monolith-boss.call-max` | `24` | Monolith bosses: most servants alive at once, at native level |
| `Tunables` | `monolith-boss.dome-scale` | `2.5` | Monolith bosses: arena dome radius as a multiple of the monolith dome |
| `Tunables` | `monster-power.altars-per-biome` | `3` | Altars of power placed in each biome of a world |
| `Tunables` | `dungeon.size-normal` | `1.3` | Dungeon room count multiplier at Normal difficulty (Easy gets half the increase, Hard the midpoint) |
| `Tunables` | `dungeon.size-merciless` | `1.6` | Dungeon room count multiplier at Merciless difficulty |
| `Tunables` | `dungeon.clear.share` | `0.9` | Share of a dungeon's creatures that must be dead for it to count as cleared |
| `Tunables` | `dungeon.reawaken-reach` | `10` | Great Rune of Awakening used from the bag: the farthest a dungeon entrance may be (m) |
| `Tunables` | `durability.base` | `0.3` | Extra base durability of weapons, armour and shields (not tools) |
| `Tunables` | `heavygrip.stamina` | `0.5` | Extra attack stamina of a two-handed weapon held in one hand |
| `Tunables` | `anchor.y` | `-0.1` | Anchor ring height relative to the top edge of the hull |
| `Tunables` | `anchor.z` | `0.32` | Where along the hull the anchor hangs (0 middle, 0.5 bow) |
| `Tunables` | `anchor.depth` | `5` | How deep a dropped anchor hangs when the sea floor is deeper |
| `Tunables` | `oil.share` | `0.2` | Element an oil adds, as a share of the weapon's base damage |
| `Tunables` | `reflect.speed` | `25` | Speed of a reflected projectile as it leaves the parry |
| `Tunables` | `reflect.accel` | `60` | How fast a reflected projectile speeds up |
| `Tunables` | `reflect.max` | `80` | Top speed of a reflected projectile |
| `Tunables` | `reflect.turn` | `540` | How fast a reflected projectile turns toward its attacker |
| `Tunables` | `thorns.parry.share` | `2.5` | Thorns dealt to the parried target |
| `Tunables` | `thorns.block.share` | `1.5` | Thorns dealt on a shield block |
| `Tunables` | `thorns.riposte.share` | `2.5` | Thorns dealt on a perfect parry |
| `Tunables` | `thorns.burst.radius` | `4` | Thorn burst radius |
| `Tunables` | `air.radius` | `1.5` | Gathering radius from the air |
| `Tunables` | `bomb.every` | `1.6` | Time between bomb drops |
| `Tunables` | `throw.return.share` | `0.3` | Damage of a returning throw |
| `Tunables` | `weakspot.damage` | `4` | Pickaxe damage multiplier of a hit into a weak spot |
| `Tunables` | `weakspot.every` | `0.8` | Pause after a weak spot appears before a pickaxe hit can light the next |
| `Tunables` | `weakspot.life` | `2.4` | Time before a weak spot closes |
| `Tunables` | `weakspot.radius` | `0.42` | Starting weak spot radius |
| `Tunables` | `weakspot.radius.min` | `0.12` | Weak spot radius when it closes |
| `Tunables` | `weakspot.range` | `4` | How far from the player a weak spot can appear |
| `Tunables` | `weakspot.max` | `3` | Most weak spots on a deposit at once |
| `Tunables` | `chopseries.window` | `0.35` | Chopping series timing window |
| `Tunables` | `chopseries.logchance` | `0.02` | Extra log chance per successful chopping series hit |
| `Tunables` | `chopseries.max` | `6` | Longest chopping series |
| `Tunables` | `repair.radius` | `8` | Mass repair radius |
| `Tunables` | `food.raw.share` | `0.6` | Share of the cooked value in raw food |
| `Tunables` | `cells.forage` | `125` | Forage stack size |
| `Tunables` | `cells.arrows` | `200` | Arrow stack size |
| `Tunables` | `trail.stride` | `0.08` | Movement, swim and ship speed |
| `Tunables` | `fists.might.per` | `5` | Strength per +1 unarmed damage |
| `Tunables` | `ailment.threshold` | `0.625` | Share of the target's health an ailment needs |
| `Tunables` | `impale.stack` | `0.05` | Physical damage a target takes per impale |
| `Tunables` | `impale.limit` | `5` | Impales one target can hold |
| `Tunables` | `impale.window` | `8` | How long impales hold without a new one |
| `Tunables` | `charge.bonus` | `0.5` | Damage of a charging hit at full speed |
| `Tunables` | `charge.window` | `0.4` | How soon after the sprint the hit still counts |
| `Tunables` | `ore.spent.share` | `0.75` | Mined share after which a deposit is no longer marked |
| `Tunables` | `treasure.chance` | `0.3` | Chance to mark the nearest unopened chest |
| `Tunables` | `taste.keep` | `0.2` | Chance an own mead is not used up |
| `Tunables` | `aged.potency` | `0.2` | Potency gained by a mead kept a day |
| `Tunables` | `quickhaul.range` | `5` | Distance at which a hooked fish comes out |
| `Tunables` | `doublepick.chance` | `0.15` | Chance a hand pick gives twice |
| `Tunables` | `forage.glow.range` | `25` | Glow range of pickables at night |
| `Tunables` | `trail.run.save` | `0.25` | Run stamina saved on a trail |
| `Tunables` | `felling.window` | `8` | How long after a chop a new stump counts as own |
| `Tunables` | `guided.push` | `5` | Push of a guided falling trunk |
| `Tunables` | `seedscatter.share` | `0.5` | Share of extra seeds that turn into a random tree seed |
| `Tunables` | `hiddenvein.chance` | `0.05` | Chance a stone hit knocks out ore |
| `Tunables` | `smeltedlode.chance` | `0.05` | Chance ore drops as its bar |
| `Tunables` | `cascade.chance` | `0.05` | Chance a shatter jumps to a nearby deposit |
| `Tunables` | `cascade.range` | `15` | Range of a cascading shatter |
| `Tunables` | `hugin.range` | `30` | How far Hugin flies from the body |
| `Tunables` | `hugin.speed` | `8` | Hugin's flight speed |
| `Tunables` | `hugin.lift` | `1.6` | Height the body hovers at |
| `Tunables` | `hugin.camera` | `0` | Camera distance behind Hugin (0 - through his eyes) |
| `Tunables` | `hugin.size` | `0.7` | Size of Hugin in flight (1 - the game's Hugin) |
| `Tunables` | `hugin.mallet` | `0.43` | Size of the mallet in Hugin's wing (inside Hugin, who is scaled by hugin.size) |
| `Tunables` | `hugin.flap.from` | `0.3` | Start of the wing-beat loop in the fly-away clip |
| `Tunables` | `hugin.flap.to` | `0.42` | End of the wing-beat loop in the fly-away clip |
| `Tunables` | `hugin.flap.period` | `0.6` | Length of one wing-beat loop |
| `Tunables` | `craft.affix.chance` | `0.25` | Chance each craft mastery grants its item affix |
| `Tunables` | `balanced.damage` | `0.1` | Damage added to crafted Smith weapons |
| `Tunables` | `fitted.armour` | `0.1` | Armour added to crafted Smith armour |
| `Tunables` | `balanced.save` | `0.1` | Swing stamina saved with an own weapon |
| `Tunables` | `padded.save` | `0.25` | Weight saved on own armor |
| `Tunables` | `feed.range` | `6` | Range a smelter pulls from chests |
| `Tunables` | `feed.every` | `3` | Time between pulls from chests |
| `Tunables` | `salvage.share` | `0.2` | Share of materials returned by salvage |
| `Tunables` | `scarecrow.range` | `12` | How close an own building must be to guard crops |
| `Tunables` | `pack.range` | `30` | How close a tamed wolf must be to bring hides |
| `Tunables` | `bait.range` | `100` | How far bait draws animals |
| `Tunables` | `bait.time` | `60` | How long bait lasts |
| `Tunables` | `bait.most` | `3` | Most animals one bait draws |
| `Tunables` | `herd.range` | `30` | Range of the herd call and of the herd's leash |
| `Tunables` | `stable.range` | `15` | How close a building keeps tamed animals fed longer |
| `Tunables` | `meadow.range` | `10` | Range in which flowers speed up a hive |
| `Tunables` | `meadow.each` | `0.05` | Hive speed per flowering plant |
| `Tunables` | `meadow.cap` | `0.5` | Most hive speed from flowers |
| `Tunables` | `swarm.chance` | `0.05` | Daily chance a full hive yields a queen |
| `Tunables` | `guard.range` | `6` | Range at which bees sting enemies |
| `Tunables` | `guard.every` | `2` | Time between bee stings |
| `Tunables` | `guard.damage` | `4` | Pierce and poison damage of a sting |
| `Tunables` | `chain.step` | `6` | Longest step between hives in a chain |
| `Tunables` | `evening.from` | `0.62` | Share of the day from which evening counts as night |
| `Tunables` | `crumb.scale` | `2.2` | Dungeon map scale on the minimap |
| `Tunables` | `crumb.floor` | `3.5` | Height difference that still counts as the same floor |
| `Tunables` | `crumb.stairs` | `6` | Door height difference in a room that makes it a stairway |
| `Tunables` | `crumb.wall` | `2` | Wall line width on the dungeon map |
| `Tunables` | `crumb.icon` | `22` | Exit and stairs icon size on the dungeon map |
| `Tunables` | `crumb.forget` | `300` | Real time after leaving before a dungeon map is forgotten |
| `Tunables` | `sweep.days` | `3` | In-game days until an emptied world chest refills |
| `Tunables` | `belt.x` | `0.22` | Belt item offset from the hips: sideways |
| `Tunables` | `belt.y` | `0.27` | Belt item offset from the hips: up |
| `Tunables` | `belt.z` | `0.05` | Belt item offset from the hips: forward |
| `Tunables` | `belt.scale` | `0.5` | Belt item size relative to held size |
| `Tunables` | `belt.light.forward` | `0.35` | Belt lantern light offset from the lantern: forward, out of the body |
| `Tunables` | `belt.light.up` | `0.25` | Belt lantern light offset from the lantern: up |
| `Tunables` | `snack.max` | `3` | Most snacks at once |
| `Tunables` | `snack.share` | `0.5` | Strength of a snack compared with eating it as food |
| `Tunables` | `whet.repair` | `0.25` | Durability a whetstone restores |
| `Tunables` | `cuttings.chance` | `0.06` | Chance a wild plant gives its seed |
| `Tunables` | `draft.slack` | `5` | How far a harnessed animal may stray from the shafts |
| `Tunables` | `draft.base` | `20` | Animal mass that pulls a cart like a person |
| `Tunables` | `respec.mastery` | `10` | Refund price of a mastery, in points' prices |
| `Tunables` | `returnpath.cost` | `3` | Surtling cores a return to the dungeon exit costs |
| `Tunables` | `storm.wind` | `0.7` | Wind strength that counts as a storm |
| `Tunables` | `ballista.enabled` | `1` | Ballistas: the system is on (1) or off (0) - siege hammer, ballista piece and its cells |
| `Tunables` | `ballista.limit` | `2` | Ballistas: base simultaneous ballistas per character |
| `Tunables` | `ballista.inherit-damage` | `0.5` | Ballistas: base share of the builder's crossbow/projectile damage bonuses (increased and more) a ballista inherits |
| `Tunables` | `ballista.inherit-firerate` | `0.5` | Ballistas: base share of the builder's crossbow fire-rate bonuses a ballista inherits |
| `Tunables` | `ballista.inherit-reload` | `0.5` | Ballistas: base share of the builder's crossbow reload-speed bonuses a ballista inherits |
| `Tunables` | `ballista.inherit-projectile` | `0` | Ballistas: base share of the builder's crossbow projectile mechanics (extra projectiles, pierce, chain, bounce, speed) a ballista inherits; the rest comes from ModifierTransferPct + Ballista + ProjectileBonuses |
| `Tunables` | `ballista.damage` | `1` | Ballistas: damage of a shot as a share of crossbow + bolt damage, before bonuses |
| `Tunables` | `ballista.magazine` | `3` | Ballistas: shots per reload |
| `Tunables` | `ballista.interval-share` | `0.35` | Ballistas: time between loaded shots as a share of the crossbow's base reload time |
| `Tunables` | `ballista.reload-share` | `1.2` | Ballistas: reload time as a share of the crossbow's base reload time |
| `Tunables` | `ballista.range` | `40` | Ballistas: base sight range |
| `Tunables` | `ballista.turn-rate` | `60` | Ballistas: base turn rate |
| `Tunables` | `ballista.health` | `400` | Ballistas: durability when the copied crossbow has none of its own (otherwise the crossbow's maximum durability) |
| `Tunables` | `t0.first-blood` | `2` | First Blood: damage multiplier of the first hit on an unhurt enemy |
| `Tunables` | `t0.rhythm-step` | `0.03` | Rhythm: increased attack speed per hit in a row |
| `Tunables` | `t0.rhythm-max` | `8` | Rhythm: most hits counted |
| `Tunables` | `t0.rhythm-window` | `3` | Rhythm: seconds between hits before it resets |
| `Tunables` | `t0.cruel-seconds` | `2` | Cruel Eye: seconds added to ailments |
| `Tunables` | `t0.anvil-share` | `0.05` | Anvil: hits below this share of maximum health deal nothing |
| `Tunables` | `t0.shade` | `1` | Shade: seconds enemies lose you |
| `Tunables` | `t0.last-breath` | `300` | Last Breath: cooldown |
| `Tunables` | `t0.answer-heat` | `1` | Answering Heat: the attacker's burn, as a share of the fire that hit you |
| `Tunables` | `t0.grounding` | `0.5` | Grounding: share of lightning stored for the next attack |
| `Tunables` | `t0.antidote-share` | `0.25` | Antidote: share of poison ticks that heals |
| `Tunables` | `ballista.lifetime` | `12` | Ballistas: seconds a full ballista takes to run out of durability, before effect duration |
| `Tunables` | `ballista.wear-per-shot` | `0.004` | Ballistas: durability spent per shot as a share of its maximum (its fighting reserve; 0 = shots do not wear it) |
| `Tunables` | `ballista.owner-range` | `64` | Ballistas: shoots only while its builder is within this distance |
| `Tunables` | `ballista.bolt-speed` | `1.25` | Ballistas: bolt speed multiplier over the bolt's own speed |
| `Tunables` | `ballista.mount-crossbow` | `1` | Ballistas: show the copy of the set-up crossbow on the frame (1) or not (0) |
| `Tunables` | `ballista.mount-up` | `0.02` | Ballistas: gap between the crossbow copy and the top of the frame |
| `Tunables` | `ballista.size` | `0.333` | Ballistas: size of the frame against the game's turret (the crossbow on it keeps its own size) |
| `Tunables` | `ballista.aim-cone` | `12` | Ballistas: shoots only when the target is within this angle of where the frame points |
| `Tunables` | `ballista.mount-length` | `1.3` | Ballistas: crossbow copy length on the frame |
| `Tunables` | `ballista.mount-forward` | `0.1` | Ballistas: crossbow copy offset forward from the middle of the frame |
| `Tunables` | `ballista.mount-scale` | `1` | Ballistas: crossbow copy size over its set length |
| `Tunables` | `ballista.mount-flip` | `0` | Ballistas: crossbow copy turned 180 degrees about its length (1) when it sits upside down |
| `Tunables` | `cuts.angle` | `90` | Crossing Cuts: the cone of each cut |
| `Tunables` | `cuts.range` | `4` | Crossing Cuts: reach of the cuts before area rows |
| `Tunables` | `cuts.gap` | `0.2` | Crossing Cuts: seconds between the first cut and the backhand |
| `Tunables` | `flurry.speed` | `1.8` | Flurry of Steel: attack speed multiplier of the slashes while held |
| `Tunables` | `flurry.move` | `0.5` | Flurry of Steel: movement speed multiplier while held |
| `Tunables` | `flurry.stages` | `6` | Flurry of Steel: stages at most (limit rows over the skill add) |
| `Tunables` | `flurry.release-angle` | `180` | Flurry of Steel: the release cut's arc |
| `Tunables` | `flurry.release-range` | `3.5` | Flurry of Steel: the release cut's reach before area rows |
| `Tunables` | `flurry.decay` | `2` | Flurry of Steel: seconds after the last slash the stages fade |
| `Tunables` | `skillshot.drop` | `1` | Skill gem projectiles: how far they fall over their range (past it they keep falling to the ground) |
| `Tunables` | `skillshot.fall` | `3` | Skill gem projectiles: life as a multiple of the flight over their range |
| `Tunables` | `frostbolt.spread` | `8` | Frostbolt: angle between the bolts that extra projectile rows add |
| `Tunables` | `splinters.count` | `3` | Steel Splinters: splinters per thrust |
| `Tunables` | `splinters.speed` | `35` | Steel Splinters: flight speed |
| `Tunables` | `splinters.range` | `15` | Steel Splinters: flight range |
| `Tunables` | `splinters.fan` | `12` | Steel Splinters: half angle of the fan |
| `Tunables` | `splinters.impale-bonus` | `0.5` | Steel Splinters: more damage of a splinter that consumes an impale |
| `Tunables` | `fanknives.count` | `5` | Fan of Knives: knives per flick |
| `Tunables` | `fanknives.speed` | `30` | Fan of Knives: flight speed |
| `Tunables` | `fanknives.range` | `14` | Fan of Knives: flight range |
| `Tunables` | `fanknives.fan` | `40` | Fan of Knives: width of the fan |
| `Tunables` | `fanknives.pace` | `1` | Fan of Knives: pace of the flick's clip against the attack's speed (1.0 - a held fan about every 0.65 s at speed one; owner 10.12.2026, was 1.5) |
| `Tunables` | `bladedash.range` | `6` | Blade Dash: distance of the dash before range rows |
| `Tunables` | `bladedash.seconds` | `0.25` | Blade Dash: seconds the dash takes |
| `Tunables` | `viper.finisher-pace` | `0.85` | Viper Fang: pace of the third stab's clip |
| `Tunables` | `cleave.angle` | `180` | Cleave: the arc of the swing |
| `Tunables` | `cleave.reach` | `0.5` | Cleave: metres added to the weapon's reach |
| `Tunables` | `cleave.pace` | `0.9` | Cleave: pace of the swing's clip |
| `Tunables` | `haul.range` | `10` | Haul: reach of the hook before range rows |
| `Tunables` | `haul.speed` | `40` | Haul: flight speed of the hook |
| `Tunables` | `haul.stop` | `1.5` | Haul: how far in front of the player the enemy is dragged to |
| `Tunables` | `haul.pull-speed` | `14` | Haul: how fast the enemy slides |
| `Tunables` | `haul.hold` | `1.5` | Haul: seconds the drag lasts at most |
| `Tunables` | `haul.pace` | `1.2` | Haul: pace of the throw's clip |
| `Tunables` | `swarm.sting-interval` | `2` | Lesser Blood Swarm: seconds between a mosquito's stings (the game's Deathsquito waits 10 s) |
| `Tunables` | `swarm.hop` | `2` | Lesser Blood Swarm: how far a mosquito darts back from its enemy between stings |
| `Tunables` | `swarm.cloud` | `1.6` | Lesser Blood Swarm: radius of the cloud the mosquitoes keep about their keeper |
| `Tunables` | `whirl.radius` | `3` | Rage Whirl: radius of the vortex without rage (at least a two-handed axe's reach and the enemy's body) |
| `Tunables` | `whirl.per-rage` | `0.04` | Rage Whirl: metres of radius per rage spent |
| `Tunables` | `whirl.seconds` | `2` | Rage Whirl: seconds the vortex lasts before duration rows |
| `Tunables` | `whirl.tick` | `0.4` | Rage Whirl: seconds between the vortex's strikes |
| `Tunables` | `whirl.damage-per-rage` | `0.04` | Rage Whirl: share of the weapon's damage each strike adds per rage spent |
| `Tunables` | `orbs.reach` | `5` | Frost Orbs: metres around the caster the orbs seek enemies in, before range rows |
| `Tunables` | `orbs.every` | `0.6` | Frost Orbs: seconds between two orbs sent at the nearest enemy |
| `Tunables` | `ravens.tm.perch` | `0.98` | Muninn's Mark: moment of the fly-in clip held as the sitting pose (1 - landed) |
| `Tunables` | `ravens.cloak.birds` | `4` | Feather Cloak: most ravens circling the bearer (one per hit the pool can take) |
| `Tunables` | `ravens.cloak.scale` | `0.715` | Feather Cloak: size of the circling ravens (1 - the world's crow) |
| `Tunables` | `ravens.cloak.radius` | `0.85` | Feather Cloak: radius the ravens circle at |
| `Tunables` | `ravens.cloak.turn` | `220` | Feather Cloak: how fast the ravens circle |
| `Tunables` | `cyclone.look.every` | `0.07` | Cyclone look: seconds between two steel sweeps round the body |
| `Tunables` | `cyclone.look.span` | `120` | Cyclone look: degrees of the circle one sweep covers |
| `Tunables` | `cyclone.look.life` | `0.2` | Cyclone look: seconds one sweep stays |
| `Tunables` | `cyclone.look.reach` | `0.8` | Cyclone look: share of the spin's radius the sweeps are drawn at |
| `Tunables` | `haul.look.hook` | `2.5` | Haul look: size of the flying hook (1 - the game's grappling hook) |
| `Tunables` | `haul.look.rope` | `0.1` | Haul look: thickness of the rope |
| `Tunables` | `gale.wisps` | `14` | Gale: wisps of wind in one gust |
| `Tunables` | `gale.wisp.trail` | `0.22` | Gale: seconds a wisp's tail stays behind it |
| `Tunables` | `gale.wisp.alpha` | `0.75` | Gale: opacity of a wisp (1 - solid white) |
| `Tunables` | `lance.wake.width` | `3` | Spirit Lance: width of the lance's glowing path against an echoing shaft's |
| `Tunables` | `lance.wake.hold` | `0.4` | Spirit Lance: seconds the lance's glowing path holds before it fades |
| `Tunables` | `rend.claw` | `1.6` | Flesh Rend: length of each claw mark torn across the body |
| `Tunables` | `rend.claw.life` | `0.7` | Flesh Rend: seconds the claw marks stay |
| `Tunables` | `ravens.rush.ember` | `0.45` | Ember Rush: seconds between two flame jets of one flame of the trail |
| `Tunables` | `ravens.rush.flare` | `0.8` | Ember Rush: seconds between two flares of the torch |
| `Tunables` | `raven.nest-radius` | `0.85` | Ravens' Nest: its circle against the small jewel radius (owner 07.12.2026: 15% smaller) |
| `Tunables` | `raven.nest-sockets` | `0` | Ravens' Nest: jewel sockets that can be allocated inside the nest (0 - no limit, owner 06.12.2026) |
| `Tunables` | `raven.scale` | `0.8` | Ravens: size of the pool's ravens against the world's crow |
| `Tunables` | `raven.volume` | `1` | Ravens: loudness of the ravens' voices |
| `Tunables` | `raven.volume-others` | `0.6` | Ravens: loudness of another player's ravens against your own |
| `Tunables` | `raven.pool-base` | `4` | Ravens: ravens granted by the class and by the first equipped raven skill; also used for Feather Cloak cost |
| `Tunables` | `raven.per-limit` | `2` | Ravens: ravens the pool gains for every 1 skill limit a raven reads (owner 07.12.2026: 2) |
| `Tunables` | `raven.speed` | `22` | Ravens: fly speed of a raven before increases (it sets how fast a spent raven comes back) |
| `Tunables` | `raven.sortie.skill` | `176` | Ravens: minimum outward flight of Feather Cloak ravens (back in twice this distance over its fly speed) |
| `Tunables` | `raven.flock-per` | `0.03` | Ravens: increased damage of raven blows for every raven circling above you |
| `Tunables` | `raven.flock-cap` | `0.3` | Ravens: the most increased damage the circling ravens give |
| `Tunables` | `raven.return-share` | `0.5` | Ravens: share of its blow a raven deals to the enemies it passes flying home |
| `Tunables` | `raven.pierce` | `99` | Ravens: enemies a raven flies on through (practically all) |
| `Tunables` | `raven.homing` | `240` | Ravens: how fast a raven turns toward the nearest enemy ahead |
| `Tunables` | `raven.homing-range` | `12` | Ravens: how far ahead a raven finds an enemy to turn to |
| `Tunables` | `raven.peck-max` | `10` | Pecked: the most charges on one enemy |
| `Tunables` | `raven.peck-seconds` | `4` | Pecked: seconds the charges last after the last raven blow |
| `Tunables` | `raven.peck-crit` | `0.03` | Pecked: critical strike chance of raven blows on the enemy for every charge |
| `Tunables` | `raven.form-speed` | `1.5` | Flock Form: flight speed as a share of the run speed, before raven fly speed |
| `Tunables` | `raven.form-height-jumps` | `2` | Flock Form: highest flight above the ground, in jump heights |
| `Tunables` | `raven.form-floor` | `0.12` | Flock Form: lowest flight above the ground (crouch or a dive stop here) |
| `Tunables` | `raven.form-sprint-cost` | `0.5` | Flock Form: share of the bearer's sprint stamina drain while flying |
| `Tunables` | `raven.form-eitr` | `6` | Flock Form: eitr paid each second in the form |
| `Tunables` | `raven.form-hold` | `0.25` | Flock Form: seconds jump is held before the body turns into the flock |
| `Tunables` | `raven.form-pass` | `0.25` | Greater Flock Form: share of the weapon's damage dealt to an enemy the flock passes |
| `Tunables` | `raven.form-pass-every` | `0.5` | Greater Flock Form: seconds before the flock tears the same enemy again |
| `Tunables` | `raven.form-pass-radius` | `1.5` | Greater Flock Form: how close an enemy must be to be torn |
| `Tunables` | `veil.hit` | `0.75` | Raven's Veil: gained per hit (once per swing or shot), for every 1 flat rune shield (owner 07.12.2026) |
| `Tunables` | `veil.struck` | `2` | Raven's Veil: gained when hit, for every 1 flat rune shield |
| `Tunables` | `veil.defence-gap` | `1` | Base shared cooldown for Veil gained when struck, blocking or parrying, before cooldown recovery |
| `Tunables` | `veil.block` | `1.5` | Raven's Veil: gained on block, for every 1 flat rune shield (owner 07.12.2026) |
| `Tunables` | `veil.parry` | `4` | Raven's Veil: gained on parry (in place of the block's), for every 1 flat rune shield (owner 07.12.2026) |
| `Tunables` | `veil.kill` | `1.5` | Raven's Veil: gained on kill, for every 1 flat rune shield (owner 07.12.2026) |
| `Tunables` | `veil.second` | `0.3` | Raven's Veil: gained per second, for every 1 flat rune shield (owner 07.12.2026) |
| `Tunables` | `veil.regen-flat` | `0.5` | Raven's Veil: share of the flat rune shield recharge gained per second |
| `Tunables` | `veil.decay` | `0.4` | Raven's Veil: share of the veil above the threshold lost per second |
| `Tunables` | `veil.retention-soft` | `0.5` | Raven's Veil: how much each 100% retention slows the decay (decay / (1 + this x retention)) |
| `Tunables` | `veil.retention-share` | `1` | Raven's Veil: share of increased rune shield that becomes retention (own20) |
| `Tunables` | `veil.threshold` | `0.2` | Raven's Veil: threshold per 100% faster rune shield recharge, share of maximum health |
| `Tunables` | `raven.peck-splash` | `3.5` | Pecked: radius around the plucked enemy that the plucking hit's damage reaches before area of effect (own22) |
| `Tunables` | `raven.peck-burst` | `1` | Pecked: critical strike multiplier the raven crit that takes full charges gains |
| `BossEssences` | `essence.tier.faded.t2` | `1000` | Essence stages: weight of tier 2 on a Faded essence |
| `BossEssences` | `essence.tier.smouldering.t2` | `500` | Essence stages: weight of tier 2 on a Smouldering essence |
| `BossEssences` | `essence.tier.smouldering.t4` | `500` | Essence stages: weight of tier 4 on a Smouldering essence |
| `BossEssences` | `essence.tier.raging.t2` | `250` | Essence stages: weight of tier 2 on a Raging essence |
| `BossEssences` | `essence.tier.raging.t4` | `500` | Essence stages: weight of tier 4 on a Raging essence |
| `BossEssences` | `essence.tier.raging.t6` | `250` | Essence stages: weight of tier 6 on a Raging essence |
| `BossEssences` | `essence.tier.undying.t4` | `500` | Essence stages: weight of tier 4 on an Undying essence |
| `BossEssences` | `essence.tier.undying.t6` | `400` | Essence stages: weight of tier 6 on an Undying essence |
| `BossEssences` | `essence.tier.undying.t8` | `100` | Essence stages: weight of tier 8 on an Undying essence |
| `ElementalEssences` | `essence.element.faded` | `100` | Elemental essence drop: weight of the Faded stage among the stages the creature's level opens |
| `ElementalEssences` | `essence.element.smouldering` | `35` | Elemental essence drop: weight of the Smouldering stage (open from level 43) |
| `ElementalEssences` | `essence.element.raging` | `12` | Elemental essence drop: weight of the Raging stage (open from level 130) |
| `ElementalEssences` | `essence.element.undying` | `4` | Elemental essence drop: weight of the Undying stage (open from level 246) |
| `ElementalEssences` | `essence.upgrade.count` | `5` | Reforging elemental essences at the runecarver table: essences of a stage for one of the next |
| `ElementalEssences` | `essence.upgrade.smouldering` | `43` | Reforging elemental essences: player level that opens the Smouldering recipe |
| `ElementalEssences` | `essence.upgrade.raging` | `130` | Reforging elemental essences: player level that opens the Raging recipe |
| `ElementalEssences` | `essence.upgrade.undying` | `170` | Reforging elemental essences: player level that opens the Undying recipe |
| `SigilStages` | `sigil.stage.faded` | `0.3` | Sigil stages: power of a Faded sigil's lines (share of the line's numbers) |
| `SigilStages` | `sigil.stage.smouldering` | `0.45` | Sigil stages: power of a Smouldering sigil's lines |
| `SigilStages` | `sigil.stage.raging` | `0.65` | Sigil stages: power of a Raging sigil's lines |
| `SigilStages` | `sigil.stage.undying` | `1` | Sigil stages: power of an Undying sigil's lines |
| `BurialShip` | `ship.cell` | `3` | Burial ships: side of the square (in zones) that holds at most one ship |
| `BurialShip` | `ship.chance` | `0.3` | Burial ships: chance that a square holds a ship |
| `BurialShip` | `ship.backfill` | `700` | Burial ships: zones made before are given their ship within this distance of a player |
| `BurialShip` | `ship.discover` | `80` | Burial ships: discovery distance of the map mark |
| `BurialShip` | `ship.wave-size` | `4` | Burial ships: guardians in the first wave for one player |
| `BurialShip` | `ship.wave-pause` | `4` | Burial ships: pause before the next wave |
| `BurialShip` | `ship.leave` | `90` | Burial ships: everyone gone this long - the waves stop and the seal closes again |
| `BurialShip` | `ship.leash` | `45` | Burial ships: a guardian farther than this returns to the ship |
| `BurialShip` | `ship.runecarver.essence` | `0.25` | Burial ships: share of a runecarver's cargo rolls that are an elemental essence (the reward type essences) |
| `BurialShip` | `ship.runecarver.sigil` | `0.1` | Burial ships: share of a runecarver's cargo rolls that are an elemental sigil (the reward type sigils) |
| `Merchants` | `ragn.cell` | `10` | Ragn: one stall at most in a square of this many zones a side |
| `Merchants` | `ragn.chance` | `0.25` | Ragn: chance that a square has a stall |
| `Merchants` | `ragn.discover` | `300` | Ragn: discovery distance of the map mark |
| `Merchants` | `ragn.common` | `0.5` | Ragn: weight of a common item |
| `Merchants` | `ragn.magic` | `0.35` | Ragn: weight of a magic item |
| `Merchants` | `ragn.rare` | `0.145` | Ragn: weight of a rare item |
| `Merchants` | `ragn.unique` | `0.005` | Ragn: weight of a unique item (to Rare when the kind has none) |
| `Merchants` | `merch.price.weapon` | `80` | Merchants: base price of a weapon |
| `Merchants` | `merch.price.shield` | `70` | Merchants: base price of a shield |
| `Merchants` | `merch.price.armour` | `70` | Merchants: base price of armour and capes |
| `Merchants` | `merch.price.jewel` | `120` | Merchants: base price of belts, rings and trinkets |
| `Merchants` | `merch.price.level` | `0.04` | Merchants: price added per level of the merchant's place (share of the base) |
| `Merchants` | `finds.count-min` | `6` | Haldor's finds: fewest items in the stock |
| `Merchants` | `finds.count-max` | `8` | Haldor's finds: most items in the stock |
| `Merchants` | `finds.days` | `3` | Haldor's finds: a new stock every this many in-game days |
| `Merchants` | `finds.rare` | `0.4` | Haldor's finds: share of rare items (the rest magic) |
| `Merchants` | `finds.unique` | `0.05` | Haldor's finds: chance of a unique item in a place (when the level has one) |
| `Merchants` | `finds.mult.magic` | `2.5` | Haldor's finds: price of a magic find, times the gamble price |
| `Merchants` | `finds.mult.rare` | `4` | Haldor's finds: price of a rare find, times the gamble price |
| `Merchants` | `finds.mult.unique` | `10` | Haldor's finds: price of a unique find, times the gamble price |
| `Merchants` | `merch.sell.magic` | `3` | Merchants buy: a magic item, jewel or skill gem |
| `Merchants` | `merch.sell.rare` | `8` | Merchants buy: a rare item or jewel |
| `Merchants` | `merch.sell.unique` | `25` | Merchants buy: a unique item |
| `Merchants` | `merch.sell.cur1` | `1` | Merchants buy: one tier 1 currency item |
| `Merchants` | `merch.sell.cur2` | `2` | Merchants buy: one tier 2 currency item |
| `Merchants` | `merch.sell.cur3` | `3` | Merchants buy: one currency item of tier 3 and above |
| `Merchants` | `merch.purse` | `200` | Merchants buy: coins in a merchant's purse, renewed with its stock (coins players pay it are added on top) |
| `Sigrid` | `sigrid.on` | `1` | Sigrid: on (1) or off (0) |
| `Sigrid` | `sigrid.pause-days` | `5` | Sigrid: in-game days of pause before the first visit and after each |
| `Sigrid` | `sigrid.chance` | `0.25` | Sigrid: chance of a visit each day after the pause |
| `Sigrid` | `sigrid.stay-days` | `1` | Sigrid: she leaves this many in-game days after the day she came |
| `Sigrid` | `sigrid.discover` | `300` | Sigrid: discovery distance for players who do not live at the base |
| `Sigrid` | `sigrid.min` | `30` | Sigrid: nearest stop from the base |
| `Sigrid` | `sigrid.max` | `60` | Sigrid: farthest stop from the base |
| `Sigrid` | `sigrid.bed-merge` | `40` | Bases: beds this close together are one base |
| `Sigrid` | `sigrid.active-days` | `3` | Bases: a base is active while a sleeper was here within these days |
| `Sigrid` | `sigrid.price-gear` | `90` | Sigrid: price of a magic item at level 0 (rare x2.5, legendary x6) |
| `Sigrid` | `sigrid.price-rune` | `30` | Sigrid: price of one rune or currency item at level 0 |
| `Sigrid` | `sigrid.price-res` | `3` | Sigrid: price of one unit of a material without a price of its own |
| `Sigrid` | `sigrid.res.plain` | `1` | Sigrid: flint, resin, leather scraps, per unit, at every level |
| `Sigrid` | `sigrid.res.hide` | `2` | Sigrid: deer hide, per unit, at every level |
| `Sigrid` | `sigrid.res.copper-tin` | `20` | Sigrid: copper and tin, per unit, at every level |
| `Sigrid` | `sigrid.res.bronze` | `30` | Sigrid: bronze, per unit, at every level |
| `Sigrid` | `sigrid.res.iron` | `50` | Sigrid: iron, per unit, at every level |
| `Sigrid` | `sigrid.res.silver` | `75` | Sigrid: silver, per unit, at every level |
| `Sigrid` | `sigrid.res.blackmetal` | `100` | Sigrid: black metal, per unit, at every level |
| `Sigrid` | `sigrid.res.carapace` | `125` | Sigrid: carapace, per unit, at every level |
| `Sigrid` | `sigrid.res.flametal` | `200` | Sigrid: flametal, per unit, at every level |
| `Sigrid` | `sigrid.price-map` | `300` | Sigrid: price of a treasure map at level 0 |
| `Sigrid` | `sigrid.price-level` | `0.02` | Sigrid: prices grow by this share per level of her stop |
| `TreasureMaps` | `tmap.near` | `250` | Treasure maps: nearest distance of the treasure from where the map was found |
| `TreasureMaps` | `tmap.far` | `1400` | Treasure maps: farthest distance of the treasure from where the map was found |
| `TreasureMaps` | `tmap.beacon` | `40` | Treasure maps: how far the Wishbone hears a buried chest |
| `TreasureMaps` | `tmap.apart` | `15` | Treasure maps: least distance of a new treasure from any shut treasure chest |
| `TreasureMaps` | `tmap.depth` | `0.6` | Treasure maps: depth of the chest lid under the ground |
| `TreasureMaps` | `tmap.rolls` | `8` | Treasure maps: base PoV reward rolls of a chest |
| `TreasureMaps` | `tmap.quantity` | `1` | Treasure maps: the chest's own item quantity |
| `TreasureMaps` | `tmap.rarity` | `3.75` | Treasure maps: the chest's own item rarity |
| `TreasureMaps` | `tmap.bounty` | `2.5` | Treasure maps: multiplier of how much a chest holds, on top of every quantity bonus |
| `TreasureMaps` | `tmap.unique` | `1` | Treasure maps: multiplier of the unique chance of a gear roll |
| `TreasureMapDowse` | `tmap.dowse.range` | `250` | Treasure maps over the world map: how far from the treasure the map's cross starts to answer |
| `TreasureMapDowse` | `tmap.dowse.exact` | `12` | Treasure maps over the world map: how close to the treasure the cross must lie to mark it |
| `TreasureMapDowse` | `tmap.dowse.scale` | `0.2` | Treasure maps over the world map: how far the map's size may be from the true size of the land it shows |
| `TreasureMapDowse` | `tmap.dowse.hold` | `0.8` | Treasure maps over the world map: how long the cross must stay on the treasure to mark it |
| `TreasureMapDowse` | `tmap.dowse.slow` | `1.6` | Treasure maps over the world map: time between the map's pings at the edge of its range |
| `TreasureMapDowse` | `tmap.dowse.fast` | `0.22` | Treasure maps over the world map: time between the map's pings right on the treasure |
| `Wanderer` | `wanderer.on` | `1` | Wanderer: on (1) or off (0) |
| `Wanderer` | `wanderer.discover` | `500` | Wanderer: discovery distance of the map mark |
| `Wanderer` | `wanderer.leave` | `80` | Wanderer: after the gift he vanishes when every player is farther than this |
| `Wanderer` | `wanderer.linger` | `30` | Wanderer: he stays at least this long after the gift |
| `Wanderer` | `wanderer.gift-hold` | `86400` | Wanderer: a chosen gift that did not fit the bag keeps him waiting for its receiver at most this long (world time) |
| `Wanderer` | `wanderer.move-min` | `2000` | Wanderer: the next place is at least this far from the last |
| `Wanderer` | `wanderer.move-max` | `3500` | Wanderer: the next place is at most this far from the last |
| `Wanderer` | `wanderer.pool-per-offer` | `2` | Wanderer: uniques of the place's level per gift offered (6 of a pool of 12 or more, never fewer than 3) |
| `Wanderer` | `wanderer.base-clear` | `500` | Wanderer: never this close to a base (beds) or a ward |
| `MirrorEncounter` | `mirror.per-zone` | `0.015` | Chance that a zone is tried for a Looking-Glass (it stands only where a flat clear spot is found - about one try in eight) |
| `MirrorEncounter` | `mirror.level-above` | `5` | Looking-Glass: levels above the land it stands in (the mirror and everything on its far side) |
| `MirrorEncounter` | `mirror.discover` | `60` | Looking-Glass: discovery distance of the map mark |
| `MirrorEncounter` | `mirror.timer` | `900` | Looking-Glass: seconds it stands after it appears before it closes (the clock stands still while anybody is inside) |
| `MirrorBoss` | `mirror.boss.hp` | `1.5` | The Reflection: health over the boss ladder at the mirror's level |
| `MirrorBoss` | `mirror.boss.dmg` | `1.15` | The Reflection: damage over the boss ladder at the mirror's level |
| `MirrorBoss` | `mirror.boss.north-hp` | `1.6` | The Reflection in the Deep North: health on top |
| `MirrorBoss` | `mirror.boss.north-dmg` | `1.25` | The Reflection in the Deep North: damage on top |
| `MirrorBoss` | `mirror.boss.scale` | `1.15` | The Reflection: body size against the donor |
| `MirrorBoss` | `mirror.boss.guard-return` | `60` | Reflection's Guard: share of the damage dealt to it that comes back to the attacker (the Deep North: all of it) |
| `MirrorBoss` | `mirror.boss.image-hp` | `15` | Image of the Reflection: health as a share of the Reflection's |
| `MirrorBoss` | `mirror.boss.image-dmg` | `50` | Image of the Reflection: damage as a share of the Reflection's |
| `MirrorHaze` | `mirror.haze.death` | `9` | Reflection's haze: seconds inside a cloud until the sight closes and the player dies |
| `MirrorHaze` | `mirror.haze.recover` | `6` | Reflection's haze: seconds out of a cloud until the hold is fully gone |
| `MirrorHunt` | `mirror.hunt.stuck` | `8` | Looking-Glass: a far-side creature that has come no closer to its player for this long steps out of the fog near the player |
| `MirrorHunt` | `mirror.hunt.far` | `12` | Looking-Glass: only a creature at least this far from its player counts as stuck |
| `MirrorHunt` | `mirror.hunt.near` | `7` | Looking-Glass: how far from the player a stuck creature steps out of the fog |
| `MirrorRoom` | `mirror.room.white` | `0.82` | Looking-Glass far side: the palest its fog, sky and edge may be (0..1, 1 = white) |
| `MirrorRoom` | `mirror.room.bright` | `1` | Looking-Glass far side: the brightness of its whole picture (0.1..1) |
| `MirrorRoom` | `mirror.room.fog` | `1` | Looking-Glass far side: its fog's density, times the look's own (0.2..3) |
| `MirrorTimed` | `mirror.timed.min` | `70` | Looking-Glass near players: least minutes of play between two |
| `MirrorTimed` | `mirror.timed.max` | `70` | Looking-Glass near players: most minutes of play between two |
| `MirrorTimed` | `mirror.timed.second` | `0.35` | Looking-Glass near players: chance that a second one follows in the same interval |
| `MirrorTimed` | `mirror.timed.second-min` | `20` | Looking-Glass near players: least minutes of play from the first to the second |
| `MirrorTimed` | `mirror.timed.second-max` | `30` | Looking-Glass near players: most minutes of play from the first to the second |
| `MirrorTimed` | `mirror.timed.distance` | `60` | Looking-Glass near players: how far from the picked player it surfaces |
| `MirrorTimed` | `mirror.timed.spare` | `400` | Looking-Glass near players: none comes to a player with a standing unbeaten mirror this close |
| `MirrorTotem` | `mirror.totem.radius` | `40` | Looking-Glass Totem: the ground it takes around itself |
| `MirrorTotem` | `mirror.totem.room` | `60` | Looking-Glass Totem: room of a totem (an ordinary creature takes 1, stars or none) |
| `MirrorTotem` | `mirror.totem.room-per-level` | `0.25` | Looking-Glass Totem: more room for each level of the totem |
| `MirrorTotem` | `mirror.totem.boss` | `12` | Looking-Glass Totem: room a boss takes |
| `MirrorTotem` | `mirror.event.every` | `40` | Looking-Glass Totem's event: the next wave comes after this long even if the last one still lives |
| `MirrorTotem` | `mirror.event.rest` | `5` | Looking-Glass Totem's event: the next wave comes this long after the last of a wave has fallen |
| `MirrorTotem` | `mirror.totem.wave` | `10` | Looking-Glass Totem: room's worth of bodies its mirror sends in one wave |
| `ReflectionRecipe` | `mirror.great.chance` | `0.15` | Great Looking-Glass: chance that a Looking-Glass of the world turns into one when a player first comes near |
| `ReflectionRecipe` | `mirror.great.seconds` | `60` | Great Looking-Glass: how long the anvil's trial lasts |
| `ReflectionRecipe` | `mirror.great.potential` | `50` | Great Looking-Glass: least potential of the Rare item laid on the anvil |
| `ReflectionRecipe` | `mirror.great.over` | `1.25` | Great Looking-Glass: level multiplier for the biome and the highest-level participant in the anvil trial |
| `ReflectionRecipe` | `mirror.great.more` | `0.5` | Great Looking-Glass: a wave grows by this for every property asked for beyond the first |
| `ReflectionRecipe` | `mirror.great.faster` | `0.12` | Great Looking-Glass: waves come this much faster for every property asked for beyond the first |
| `ReflectionRecipe` | `mirror.great.next` | `0.4` | Great Looking-Glass: chance that a second property comes over beside the chosen one, when more than one is asked for |
| `ReflectionRecipe` | `mirror.great.fade` | `0.4` | Great Looking-Glass: the chance of every further property is this share of the chance before it |
| `ReflectionRecipe` | `mirror.great.returns` | `0` | Great Looking-Glass: 1 - a failed trial gives both items back where the mirror stood, 0 - they are lost |
| `HallsDefs` | `halls.per-biome` | `1` | Halls of Oaths: entrances per land in a world (0-6), each beside the next nearest place of the land's kind from the start |
| `HallsDefs` | `halls.vegvisir` | `1` | Halls of Oaths: what marks a biome's boss (vegvisirs, boss stones) also marks the nearest entrance of that biome (1 on, 0 off) |
| `HallsDefs` | `halls.discover` | `300` | Halls of Oaths: discovery distance of the map mark |
| `HallsDefs` | `halls.tier1` | `19` | Halls of Oaths: entrance level of tier I (Oath of the Hearth) |
| `HallsDefs` | `halls.tier2` | `77` | Halls of Oaths: entrance level of tier II (Oath of Stone) |
| `HallsDefs` | `halls.tier3` | `130` | Halls of Oaths: entrance level of tier III (Oath of Mist) |
| `HallsDefs` | `halls.tier4` | `181` | Halls of Oaths: entrance level of tier IV (Oath of Ash) |
| `HallsDefs` | `halls.floor-rooms` | `6` | Halls of Oaths: trial rooms on the way through one floor (then its boss) |
| `HallsDefs` | `halls.watch` | `75` | Halls of Oaths: Vigil by the Fire - seconds to hold |
| `HallsDefs` | `halls.watch-reach` | `6` | Halls of Oaths: Vigil by the Fire - the vigil's clock runs while a member stands this close to the fire |
| `HallsDefs` | `halls.breakable` | `0.05` | Halls of Oaths: chance of a PoV reward roll per breakable |
| `HallsDefs` | `halls.points-gate` | `1` | Halls of Oaths: ascension budget = min(class points, oath points) (1 on, 0 off) |
| `HallsDefs` | `halls.breakables-base` | `5` | Halls of Oaths: breakables in every trial room by default (plus the trial's own and the deals') |
| `HallsDefs` | `halls.racks-base` | `1` | Halls of Oaths: item racks with the band's resources in every reward room by default (plus the trial's own and the deals') |
| `HallsDefs` | `halls.atmosphere` | `1` | Halls of Oaths: per-floor atmosphere (environment, post-processing, particles, ambient loop) (1 on, 0 off) |
| `HallsDefs` | `halls.cooldown-days` | `0` | Halls of Oaths: in-game days a gate's halls rest once a run of it begins its first trial room (0 - no rest) |
| `HallsDefs` | `halls.vault.rarity2` | `0.3` | Floor vault: rarity bonus of a silver chest |
| `HallsDefs` | `halls.vault.rarity3` | `0.7` | Floor vault: rarity bonus of a gold chest |
| `HallsDefs` | `halls.vault.unique3` | `0.15` | Floor vault: chance of a unique besides in a gold chest |
| `HallsDefs` | `halls.vault.unique-theme` | `0.25` | Floor vault: chance a gold chest has the Uniques theme |
| `HallsDefs` | `halls.boon.promise-room` | `1` | Promise of the Hall: currency stacks on every finished room |
| `HallsDefs` | `halls.boon.promise-floor` | `5` | Promise of the Floor: currency stacks at the end of every floor |
| `HallsDefs` | `halls.boon.promise-halls` | `10` | Promise of the Halls: currency stacks at the end of the halls |
| `HallsDefs` | `halls.boon.key-per-room` | `0.4` | Key of the Threshold: chance of a Bronze key per finished room |
| `HallsDefs` | `halls.boon.elite-keys` | `0.5` | Keys of the Champions: extra share of the key chances from elites |
| `HallsDefs` | `halls.boon.key-bronze-up` | `0.25` | Silvered Bronze: chance a Bronze key found becomes Silver |
| `HallsDefs` | `halls.boon.key-silver-up` | `0.15` | Gilded Silver: chance a Silver key found becomes Gold |
| `HallsDefs` | `halls.boon.key-saver` | `0.2` | Unworn Key: chance a key is kept opening a vault chest |
| `HallsDefs` | `halls.boon.vault-more` | `0.3` | Heavy Coffers: extra share of items in vault chests |
| `HallsDefs` | `halls.boon.vault-unique` | `0.1` | Saga's Coffer: extra unique chance in gold vault chests |
| `HallsDefs` | `halls.boon.chest-rune` | `0.25` | Carver's Tithe: chance of an extra rune per room chest |
| `HallsDefs` | `halls.boon.kill-gear` | `0.05` | Arms of the Fallen: chance of an extra equipment piece per kill |
| `HallsDefs` | `halls.boon.vault-map` | `0.15` | Seafarer's Coffer: chance of an extra treasure map per vault chest |
| `HallsDefs` | `halls.boon.keep-on-death` | `0.5` | Oath beyond Death: chance to keep one promise on death |
| `HallsDefs` | `halls.unlock.survive` | `1` | Halls trials: from which floor (biome) Vigil by the Fire is offered |
| `HallsDefs` | `halls.unlock.gatekeeper` | `1` | Halls trials: from which floor the Gatekeeper is offered |
| `HallsDefs` | `halls.unlock.hunt` | `1` | Halls trials: from which floor the Hunt is offered |
| `HallsDefs` | `halls.unlock.seals` | `2` | Halls trials: from which floor the Seals are offered |
| `HallsDefs` | `halls.unlock.hearths` | `2` | Halls trials: from which floor the Three Braziers are offered |
| `HallsDefs` | `halls.unlock.bowls` | `2` | Halls trials: from which floor the Funeral Bowls are offered |
| `HallsDefs` | `halls.unlock.gauntlet` | `3` | Halls trials: from which floor the Gauntlet is offered |
| `HallsDefs` | `halls.unlock.relic` | `3` | Halls trials: from which floor the Relic is offered |
| `HallsDefs` | `halls.unlock.altars` | `3` | Halls trials: from which floor the Hidden Altars are offered |
| `HallsDefs` | `halls.unlock.rift` | `4` | Halls trials: from which floor the Rift is offered |
| `HallsDefs` | `halls.unlock.monolith` | `4` | Halls trials: from which floor the Rune Monolith is offered |
| `HallsDefs` | `halls.boss-scale` | `1` | Halls bosses: body size between the halls' downscale (0) and the vanilla boss size (1); read when the game starts (owner 04.11.2026: vanilla size - the arenas and boss rooms fit them, measured) |
| `HallsDefs` | `halls.unlock.blight` | `5` | Halls trials: from which floor the Blight Mist is offered |
| `HallsDefs` | `halls.biome-sets` | `1` | Halls of Oaths: use the biomes' own room sets (halls-*-<biome>) where they exist (1 on - the owner approved the Black Forest set 03.11.2026; 0 the old floor<k> sets) |
| `HallsDefs` | `halls.suites` | `0` | Halls of Oaths: gauntlet, altars, relic, hunt and blight as multi-chamber suites (owner 03.11.2026: off - single rooms; 1 reads a layout's @chamber) |
| `HallsDefs` | `halls.light-pass` | `1` | Halls of Oaths: the light pass - exposure floor at the Crypt's, fill over every fight area, every source capped (1 on, 0 the old light for comparison) |
| `HallsDefs` | `halls.open-for` | `900` | Halls of Oaths: an unstarted run with nobody in it is closed after |
| `HallsParty` | `halls.party.count` | `0.5` | Halls of Oaths: more enemies per extra member in the room (2 players = ×1.5, 4 = ×2.5) |
| `HallsParty` | `halls.party.cap` | `24` | Halls of Oaths: live creatures of a room at most (spawns past it are cut, a wave keeps at least one) |
| `HallsParty` | `halls.party.elite-per` | `2` | Halls of Oaths: one more elite (gatekeeper's guardian, hunted mark) per this many extra members; 0 off |
| `HallsParty` | `halls.party.hp` | `0.3` | Halls of Oaths: more health of every creature per extra member in the room |
| `HallsParty` | `halls.party.boss-hp` | `0.7` | Halls of Oaths: more health of a floor boss per extra member in the arena |
| `HallsParty` | `ship.party.count` | `0.5` | Burial ships: more dead in a wave per extra player nearby |
| `HallsParty` | `ship.party.cap` | `12` | Burial ships: creatures of one wave at most (guardians on top) |
| `HallsParty` | `ship.party.elite-per` | `2` | Burial ships: one more guardian in the last wave per this many extra players; 0 off |
| `HallsParty` | `ship.party.hp` | `0` | Burial ships: more health per extra player on top of the game's own co-op scaling (0 = the game's alone) |
| `HallMapRun` | `halls.maps` | `1` | Halls: the gates lead to the room maps (book, board, map, launch) instead of the oath cycle (1 on, 0 the old halls) |
| `HallMapRun` | `hmap.standins` | `0` | Halls room maps: build the runtime's stand-in rooms even where composed layouts exist (1 on) |
| `HallMapRun` | `hmap.max-cells` | `40` | Halls room maps: cells a dungeon may have at most (the build budget) |
| `HallMapRun` | `hmap.room-mobs` | `28` | Halls room maps: enemies of a fight room for one player in all, reinforcements included (party scaling on top) |
| `HallMapRun` | `hmap.first-wave` | `18` | Halls room maps: enemies alive at once in a room for one player - the first wave, kept up by reinforcements (party scaling on top) |
| `HallMapRun` | `hmap.cap` | `32` | Halls room maps: live enemies of a room at most at a time (any party) |
| `HallMapRun` | `hmap.mono-kin` | `5` | Halls room maps: rune kin of one monolith trial in the Hall of Three Monoliths (party scales it) |
| `HallMapRun` | `hmap.blight-unique` | `0.2` | Halls room maps: chance of a «corrupted» unique in each chest of the Blighted Hall |
| `HallMapRun` | `hmap.elites` | `2` | Halls room maps: elites in a fight room (the map's racks affix adds its own) |
| `HallMapRun` | `hmap.build-ms` | `6` | Halls room maps: milliseconds of building per frame (the dungeon goes up over frames) |
| `HallMapRun` | `hmap.view` | `150` | Halls room maps: cells farther than this from the player are switched off (geometry, lights, fx) |
| `HallMapRun` | `hmap.ballista-fold` | `1` | Halls room maps: a construct (ballista) in a cleared room the party has left is taken down (1 on, 0 off) |
| `HallMapRun` | `hmap.shadows` | `2` | Halls room maps: how many of a cell's lights keep their shadows (the strongest; 99 = all; hmapperf 10.11: two take a fight in a room from 23-25 ms to 18 ms a frame) |
| `HallMapRun` | `hmap.batch` | `0` | Halls room maps: each built cell's decoration static-batched (1 on, 0 off; hmapperf 04.11: batching cost frame time - 13.8 -> 24.9 ms in a fight - so off) |
| `HallMapRun` | `hmap.light-cull` | `1` | Halls room maps: lights, particles and sounds only in the player's cell and the cells next to it (1 on, 0 off) |
| `HallMapRun` | `hmap.lobby-idle` | `900` | Halls room maps: seconds an empty lobby waits before it closes |
| `HallMapRun` | `hmap.run-idle` | `900` | Halls room maps: seconds a started run waits with none of its living members online before it fails and frees the halls |
| `HallMapKnobs` | `halls.map.w` | `8` | Halls room maps: board width in cells (4-8) |
| `HallMapKnobs` | `halls.map.h` | `8` | Halls room maps: board height in cells (5-8); the entry is in the first row, the final boss in the last |
| `HallMapKnobs` | `halls.map.open` | `0.55` | Halls room maps: share of the board's cells (below the boss row) that are open |
| `HallMapKnobs` | `halls.map.min-path` | `4` | Halls room maps: rooms at least on the shortest way from the entry to the final boss |
| `HallMapKnobs` | `halls.map.max-rooms` | `24` | Halls room maps: rooms on one map at most (load budget) |
| `HallMapKnobs` | `halls.map.top-required` | `1` | Halls room maps: the top cell must hold a boss room before packing (1); 0 - optional, an empty top means no final fight |
| `HallMapKnobs` | `halls.map.rooms-low` | `5` | Halls room maps: rooms (cells besides the entry and the boss) on a board of the earliest halls |
| `HallMapKnobs` | `halls.map.rooms-high` | `30` | Halls room maps: rooms on a board of the latest halls |
| `HallMapKnobs` | `halls.map.level-low` | `19` | Halls room maps: the halls' level at which a board is the smallest |
| `HallMapKnobs` | `halls.map.level-high` | `181` | Halls room maps: the halls' level at which a board is the full one |
| `HallMapKnobs` | `halls.map.attempts` | `40` | Halls room maps: board mask attempts before the verified fallback mask |
| `HallMapKnobs` | `hmap.merchant.days` | `3` | Room merchant of the halls: in-game days one stock lasts |
| `HallMapKnobs` | `hmap.merchant.count` | `8` | Room merchant of the halls: offers in a stock |
| `HallMapKnobs` | `hmap.merchant.price.meadows` | `40` | Room merchant of the halls: coins for a Meadows room |
| `HallMapKnobs` | `hmap.merchant.price.forest` | `70` | Room merchant of the halls: coins for a Black Forest room |
| `HallMapKnobs` | `hmap.merchant.price.swamp` | `110` | Room merchant of the halls: coins for a Swamp room |
| `HallMapKnobs` | `hmap.merchant.price.mountain` | `160` | Room merchant of the halls: coins for a Mountains room |
| `HallMapKnobs` | `hmap.merchant.price.plains` | `220` | Room merchant of the halls: coins for a Plains room |
| `HallMapKnobs` | `hmap.merchant.price.mist` | `300` | Room merchant of the halls: coins for a Mistlands room |
| `HallMapKnobs` | `hmap.merchant.price.ash` | `400` | Room merchant of the halls: coins for an Ashlands room |
| `HallMapRules` | `hmap.storm-indoors` | `1` | Halls room maps: a player's own rain cloud (levitation rain, the Storm Lord) soaks under the dungeon's vault (1 on, 0 a roof keeps it off as everywhere) |
| `HallMapSecrets` | `hmap.secret.chance` | `0.35` | Halls secret rooms: chance that a new board holds a secret room |
| `HallMapSecrets` | `hmap.secret.more` | `0.25` | Halls secret rooms: chance of each further secret room on a board that has one |
| `HallMapSecrets` | `hmap.secret.max` | `3` | Halls secret rooms: secret rooms on one board at most |
| `HallMapSecrets` | `hmap.secret.dungeon` | `0.03` | Halls secret rooms: chance that a new board is a whole secret dungeon (all rooms secret, nothing placed) |
| `HallMapSecrets` | `hmap.secret.dungeon-rooms` | `5` | Halls secret rooms: rooms of a secret dungeon at most, at any level |
| `HallMapSecrets` | `hmap.secret.trader.weight` | `1` | Halls secret rooms: weight of the Hidden Trading Post (a trader) |
| `HallMapSecrets` | `hmap.secret.hoard.weight` | `0.6` | Halls secret rooms: weight of the Forgotten Hoard (a chest with one random unique) |
| `HallMapSecrets` | `hmap.secret.anvil.weight` | `0.5` | Halls secret rooms: weight of the Endless Anvil (free runic crafting) |
| `HallMapSecrets` | `hmap.secret.anvil.actions` | `30` | Halls secret rooms: runic actions the Endless Anvil allows (alloys, glyphs and dust free and endless) |
| `HallMapSecrets` | `hmap.secret.throne.weight` | `0.5` | Halls secret rooms: weight of the Throne of the Nameless (a special boss) |
| `HallMapSecrets` | `hmap.secret.throne.stars` | `2` | Halls secret rooms: stars added to the Nameless boss |
| `HallMapSecrets` | `hmap.secret.boars.weight` | `1` | Halls secret rooms: weight of the Boar Pen |
| `HallMapSecrets` | `hmap.secret.boars.count` | `30` | Halls secret rooms: boars in the Boar Pen for one player (party scaling on top) |
| `HallMapSecrets` | `hmap.secret.boars.loot` | `1` | Halls secret rooms: more items from kills in the Boar Pen |
| `HallMapSecrets` | `hmap.secret.goblins.weight` | `0.7` | Halls secret rooms: weight of the Den of Loot Goblins |
| `HallMapSecrets` | `hmap.secret.goblins.count` | `8` | Halls secret rooms: loot goblins in their den for one player (party scaling on top) |
| `HallMapSecrets` | `hmap.secret.goblins.loot` | `3` | Halls secret rooms: more items from a loot goblin |
| `HallMapSecrets` | `hmap.secret.goblins.gold` | `3` | Halls secret rooms: a loot goblin's coins (times a treasury chest's) |
| `HallMapSecrets` | `hmap.secret.goblins.escape` | `45` | Halls secret rooms: seconds before a loot goblin escapes with its loot |
| `HallMapSecrets` | `hmap.secret.lode.weight` | `0.6` | Halls secret rooms: weight of the Hidden Lode (no fight, a room full of unusual ore veins) |
| `HallMapSecrets` | `hmap.secret.lode.count` | `14` | Halls secret rooms: unusual ore veins in the Hidden Lode |
| `HallMapSecrets` | `hmap.secret.azurite.weight` | `0.5` | Halls secret rooms: weight of the Azurite Grotto (no fight, a room packed with azurite veins for the rune chisel) |
| `HallMapSecrets` | `hmap.secret.azurite.count` | `20` | Halls secret rooms: azurite veins in the Azurite Grotto |
| `HallMapSecrets` | `hmap.secret.rainbowgate.weight` | `0.25` | Halls secret rooms: weight of the Shimmering Portal (to the Rainbow Meadow) |
| `HallMapSecrets` | `hmap.secret.rainbowmeadow.count` | `40` | Halls secret rooms: rainbow boars on the Rainbow Meadow for one player (party scaling on top) |
| `HallMapSecrets` | `hmap.secret.rainbowmeadow.loot` | `1.5` | Halls secret rooms: more items from kills on the Rainbow Meadow |
