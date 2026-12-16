# Complete Built-In Mod Encyclopedia (`526` Official `@wiki.*` Entries)

> Every built-in reference topic from `PathOfValheiman v7.5.7` (`english.txt`), resolved with internal engine constants.

### Absorption — `absorption`
With Gather the Elements and a staff in hand, standing on your own ground - from spells or any other source - absorbs it: the patch visibly shrinks and its power goes into infusion. Absorption rate makes the patch shrink faster. Absorption stops while the infusion store is full, and ground that simply expires gives nothing.

### Shot accuracy — `accuracy`
Narrows the random spread around the reticle, including additional projectiles, by at most 70%: accuracy beyond 70% adds nothing. It does not aim at enemies or change a projectile's damage, speed or drop.

### Line forms — `affix-forms`
Flat bonuses add to the base value. Increased and reduced bonuses add together; final multipliers apply separately and multiply one another.

### Aftershock — `aftershock`
A second eruption at a slam's point a moment later, with the slam's own damage and its own modifiers. It is rolled once per slam, not per enemy hit, and never makes another aftershock. Other sources - Echo of the Breach and aftershock chance with charged attacks - erupt at the struck enemy instead; an attack that made its aftershock from one source makes none from the others.

### Ailment — `ailment`
An effect applied by matching damage. Burning and shock roll against layers built by recent hits, bleeding and poison have a chance per hit, chill fills an ailment gauge; impale uses stacks, while armour break and stagger have their own accumulation rules. Immunity to an ailment stops it entirely: no build-up, and it never takes hold.

### Ailments and resistances — `ailment-clusters`
Matching damage is required to build an ailment. Build-up improves application, ailment damage improves damage over time, and duration changes how long the effect lasts; resistances protect against incoming damage.

### Ailment damage — `ailment-damage`
Increases damage over time from bleeding, burning and poison, separately from the damage of the hit that caused them. It also makes each impale stack stronger and keeps the slow of chill strong for longer. Old shock-damage bonuses now act as shock effect.

### Ailment gauge — `ailment-gauge`
Chill fills the target's ailment gauge, and so do bleeding and poison from ground effects; reaching the gauge threshold applies the ailment. Further hits sustain a chill, while a pause lets its gauge drain and ends the ailment when empty; bleeding and poison from the ground last their own time. Armour break builds up the same way but acts from the first hit, in proportion to what is built.

### Airborne strike — `airborne`
A condition met while the character is off the ground. Its bonuses apply only when explicitly granted.

### Link — `ally-link`
A link joins a player to an ally: another player who is not a PvP opponent, or the player's own companion with Companion Link. The beam of a link staff makes it while the attack is held, and it lasts while the beam touches the ally; Thread of Memory keeps it a few seconds after contact, Shared Circle links allies nearby on its own at reduced strength. A link by itself carries nothing: link bonuses decide what passes through it, such as part of the ally's damage taken moving to the linking player.

### Armour-Piercing Rounds — `ap-rounds`
An attack gem for crossbows: a reload loads {gem.tech-ap-rounds.bolts} more loaded bolts, fired {gem.tech-ap-rounds.pace} faster; every bolt pierces all enemies on its line and builds armour break worth {gem.tech-ap-rounds.break} of its piercing damage, into the same break every player sees. Each bolt fired costs {gem.tech-ap-rounds.stamina} stamina.

### Area of effect — `area`
Increases the size or reach of supported attacks and effects. It does not increase their damage; area damage is separate. A player's area, like those of tamed creatures and minions, never reaches through walls: an explosion, a ground slam, a burst or a chain hits only those with nothing solid between them and its centre. Only buildings, rock and ground count as walls; furniture, chests, barrels, crates and other small props do not. The areas of enemies are not stopped by walls. A skill's area reaches any body that touches its circle, from the ground up to above the head, so small creatures at your feet and tall or hovering ones are struck as well; a skill's sweeping swing likewise reaches enemies at your feet and at head height.

### Area damage — `area-damage`
Increases damage dealt by player-created explosions and by skills that strike an area directly, such as Smite's bolts. It does not increase their size; that is controlled by area of effect.

### Armour — `armor`
Reduces damage remaining after endurance, block and resistances, before the rune shield. Worn armour and the shield in hand give it; a shield's own armour is 25% of its base block power. A property of the item's own armour («item armour») raises only that item's number, before the character's increases. It absorbs a greater share of smaller hits; armour penetration ignores part of this protection. Creatures wear armour too, against physical damage only: none in the Meadows, growing with their level to 20% of the reference weapon damage of their level's land in the Mountains and beyond. With the interface setting «Enemy armour numbers» on (it is off by default), a creature's armour is the yellow number on the right of its health bar. A riposte from a parry enchantment bypasses part of the parried target’s armour.

### Armour effectiveness — `armour-effectiveness`
Armour effectiveness increases the armour value used to mitigate incoming hits without increasing the displayed armour rating. It does not increase armour-derived damage or other bonuses based on armour.

### Armour penetration — `armour-penetration`
Ignores part of the target's armour for the hit. It does not remove armour from the target; armour break is a separate effect.

### Arrows and bolts — `arrows`
Ammunition conservation can prevent consumption; recovery can leave fired ammunition where it lands. Projectile range reduces drop and extends travel distance; increases above 100% add nothing more.

### Ascension — `ascension`
Each Lord's Brand belongs to a boss. Used on a piece of equipment, it ascends the item to the biome after that boss's own; offered at an Altar of Power, it ascends the altar's whole biome to that boss's own biome.

### Attributes — `attributes`
{attr.might.if}Strength raises health regeneration and carry weight. {attr.end}{attr.finesse.if}Dexterity raises stamina regeneration and evasion rating. {attr.end}{attr.spirit.if}Intelligence raises eitr regeneration and rune shield. {attr.end}Governing attributes also raise weapon damage through the skill multiplier.

### Augury — `augury`
{attr.augury} Augury also contributes to the skill multiplier of the weapons it governs.

### Aura — `aura`
An aura works on its bearer and on allies in its radius: players who are not PvP opponents and, for trinket auras, Warm Hearth and the Circle of Gifts, also pets, companions and minions. Each pulse refreshes its effect and never stacks it. Skill board auras work while their gem works and reserve eitr; trinket auras are switched on by adrenaline for a limited time.

### Axes — `axe`
An axe can be a weapon or a chopping tool. Bonuses against trees apply to chopping rather than hits against creatures.

### Axe swing speed — `axe-work-speed`
Speeds up axe swings while chopping. The work rhythm remains active briefly after hitting a tree; any additional condition on the bonus must also be met.

### Azurite — `azurite`
Runecarver's stone. Azurite veins are cut with chisels, not pickaxes: plain veins give azurite, corrupted ones corrupted azurite, divine ones divine azurite. The Azurite Kiln grinds each into its own dust, which the Runecarver's Table turns into runes. A rune chisel can carry properties of its own: more damage to veins, faster and cheaper strikes, extra azurite, and a chance per strike to turn a plain vein divine - or corrupted, with an iron chisel or better.

### Backstab — `backstab`
Extra damage against an enemy that has not noticed the attacker yet, regardless of attack direction. Weapons carry no backstab bonus of their own: it comes only from sneak attack damage bonuses.

### Ballista — `ballista`
A crossbow construct, set up with the siege hammer by any character. It is a skill, not a building: it costs nothing and can stand anywhere, bound only by the ballista limit; a new one over the limit takes its builder's oldest down. Players walk through it, as through minions. It copies a random crossbow from its builder's hotbar and shoots the builder's active bolts from the inventory. When set up it records the crossbow's own damage, the ballista's own bonuses in full and a share of its builder's crossbow, projectile, reload and fire-rate bonuses; changing gear later does not change it. The siege hammer grants the skill gem Siege Ballista: with the hammer in hand, the supports beside that gem on the skill board count as the own bonuses of every ballista set up then. Its durability is its crossbow's and runs out by itself in its lifetime, 12 seconds at base; every shot wears it a little more, at zero it falls, and the hammer repairs it. It shoots only while its builder is near; when no creature is in sight it shoots wild birds.

### Barrage — `barrage`
An attack gem for bows: the drawn shot looses {gem.tech-barrage.arrows} arrows one after another along the aim, {gem.tech-barrage.interval} s apart. The first is the real arrow; the rest are ethereal and spend no ammunition. Additional projectiles join the line instead of fanning out. The gem's level is more damage for the whole line.

### Biome level — `biome-level`
Experience from a biome decreases as the character outlevels it. This depends on the biome rather than the enemy; direct passive-point rewards are unaffected.

### Black Forest — `blackforest`
The Black Forest biome. Its biome level controls experience scaling there.

### Blade Dash — `blade-dash`
An attack gem for knives: a dash of 6 m along the aim in 25% s, through enemies - every enemy on the way is struck once with the knife's blow at the skill's share of its damage. Range rows over the skill lengthen the dash; a wall stops it.

### Blast resistance — `blast-resist`
Reduces explosion damage before damage-type resistances apply. It has its own resistance limit of {resist.cap}, which maximum resistance rows do not raise.

### Bleeding — `bleed`
Slash damage can inflict bleeding by chance (0 at base). Bleeding deals 20% of the slash damage of the hit that inflicted it per second for 4 s, over time and through armour. Each player keeps their own strongest bleed on a target; an equal or stronger one refreshes it.

### Block — `block`
Block power absorbs part or all of an incoming hit; remaining damage passes through. Blocking spends stamina according to the strength of the hit.

### Knockback power — `block-force`
The strength with which a block pushes its attacker away. It is separate from block power, which absorbs damage.

### Blunt damage — `blunt`
A physical damage type that builds armour break. Stagger uses the hit's separate stagger power.

### Bomb bounce — `bomb-bounce`
Makes a bomb explode on each ground contact. Each bounce reduces the damage of subsequent explosions.

### Bomb drop — `bomb-drop`
Automatically drops carried bombs at intervals while airborne. Additional projectiles increase the bombs per drop, and cooldown recovery rate shortens the interval.

### Second blast — `bomb-echo`
A chance for a bomb to explode again at the same location after a short delay. The echo does not repeat itself or add a Combo hit.

### Mine — `bomb-mine`
Makes a thrown bomb that lands settle as a mine and wait for an enemy instead of exploding; a bomb that hits a creature directly still explodes at once. A player keeps at most 8 mines: a new one over the limit makes the oldest fizzle without exploding. The mine expires after a delay and does not damage its owner unless Returning fuse is taken.

### Returning fuse — `bomb-return`
After exploding, a bomb returns to its thrower and explodes again. Both blasts can hit the owner; the bomb is not returned to the inventory.

### Bonebreaker — `bonebreaker`
An attack gem for clubs: the club's own swings build up more stagger, and the blow that staggers an enemy (or lands on one already staggered) shatters him - everything within {gem.tech-bonebreaker.radius} m of him takes {gem.tech-bonebreaker.burst} of the weapon's damage, the bearer included for {gem.tech-bonebreaker.self} of that burst. That share is a hit the bearer takes: it triggers his effects on being hit, rage included, and his rune shield absorbs it.

### Extra-item cascade — `bonusloot`
An extra-item roll can repeat after a success, with each repeated chance becoming weaker. Whole guaranteed extras are awarded first; the remaining fractional chance starts the cascade.

### Boss — `boss`
A biome's summoned boss. Defeating it can unlock progression; hanging its trophy at the Sacrificial Stones unlocks the corresponding Forsaken power.

### Boss Enchantments — `boss-enchantments`
A Scroll of Ancient Will opens one boss's enchantments at the runic anvil, one for each kind of item: weapon, body armour, helmet, legs, cape, jewellery and quiver. The scroll carries the stage of the killed boss, as an essence does: a Faded scroll opens the first tier, a Smouldering one up to the second, a Raging one up to the third, an Undying one up to the fourth. A boss enchantment never beats an essence of its own stage: it is the sure pick, the essence the gamble upwards. A boss of a higher stage leaves its scroll again for whoever read a lower one. A boss property on an item blocks essences, and its numbers follow the kind of item like those of any property. An enchantment already on an item keeps the numbers it was laid with; new numbers come only with new enchanting.

### Bows — `bow`
A bow fires arrows after drawing. Drawing improves the shot up to full draw, and holding a drawn bow spends stamina.

### Bow draw — `bow-draw`
The time a bow takes to reach full draw. Faster draw shortens this time without increasing the strength of a fully drawn shot.

### Brands — `brands`
A brand is a spell cast at an enemy or a point. It brands the aimed enemy, or the nearest one near the aimed point; with no enemy near it lies on the ground as a rune and takes the first enemy that comes. While it holds, it activates every few seconds for its duration. When its enemy dies it lets go and takes the nearest other one, or waits on the ground. Only a few of a kind can be out at once, and an enemy carries one of each kind. Ragnarok Brand calls a burning stone down on its enemy at each activation. Rot Brand gains a stack at each activation and rots its enemy with poison for every stack; when its enemy dies it jumps on, keeping part of its stacks. Both are cast from any staff.

### Mead potency — `brew`
Mead potency strengthens a brewed mead; mead duration controls how long it lasts. Brewing bonuses are stored in the bottle and remain after transfer; potion power is separate.

### Build-up — `build-up`
Makes matching damage apply an ailment more readily. For burning and shock it enlarges each layer a hit leaves; for bleeding and poison it increases their chance, and its flat form is a flat chance. Chill and armour break still fill a gauge, impale uses an application chance.

### Burning — `burn`
Every fire hit leaves a layer of flammability on the target for 8 s, the larger the more of the target's ailment threshold it dealt; the layers add up to 100%, and each hit ignites with a chance equal to them. Burning deals 25% of the fire damage of the igniting hit per second for 4 s, over time; each player keeps their own strongest burn on a target. Tar makes a target more flammable, wet less and shortens burning; chill stops its damage while it lasts, and its time keeps running. Pale Flame converts ignite damage to spirit. Increased fire and spirit damage add together on the converted portion.

### Burning Ground — `burning-ground`
Deals fire damage over time and builds burning through its explicit ailment channel. Spells create it when they hit terrain if you have the corresponding source. Identical overlapping ground does not stack.

### Out of combat — `calm`
A condition reached after a period without dealing or taking a hit. Another hit restarts the waiting period.

### Capacity — `capacity`
Increases the maximum stack size for the named item group in this character's inventory. It does not change other players' stack sizes or add inventory slots.

### Cart — `cart`
A wheeled cargo container pulled by a character. Cart-pulling bonuses reduce its effective mass, by 60% at most, while the character is harnessed to it.

### Chain — `chain`
After hitting a target, a projectile or a link skill (a beam, a lance, a lightning that leaps) seeks a nearby enemy it has not yet hit. Each chain allows another jump, with reduced damage.

### Last blow of a chain — `chain-finisher`
The last swing of a weapon's attack chain (the third stab of a knife, the third swing of a sword). Rows «with the last blow of a chain» reach that swing alone; the game's own finisher damage of a chain stays as it is.

### Channeling — `channeling`
An action held rather than done once: it lasts while its button is held and is paid every second it lasts. Channeling rows - eitr cost, damage while channeling - change only such actions. Each turn or pulse of a channelled attack is a new attack: what counts per attack - Echo of the Breach, the combo, your next attack - counts every turn.

### Charged attack — `charged-attack`
A charge empowers your next released weapon attack and is consumed even on a miss. Charges do not stack or expire. A charge source can charge the attack again only after its cooldown: 2 s, a critical hit 120% s, counted from the last successful charge. A perfect dodge ignores the cooldown and always charges the attack if a dodge roll charges it for you. Spending a charge does not restart cooldowns, and failed grants do not extend them. All hits and projectiles of the released attack share its charge. Spell casts do not consume it. The charge itself grants 25% increased damage; charged-attack nodes add further bonuses.

### Unbound Charge — `charged-effects-double`
Roll once for the original charged attack. On success, double its charge-granted numerical bonuses and additional-effect counts, including additional projectiles, aftershock and phantom-strike payloads. This is not a second use of the attack. Input permissions, target rules, costs and delays do not double.

### Chest item quantity — `chest-item-quantity`
Increases world-chest loot on its first opening, or after a refill. Player-built containers are unaffected; fractional extra amounts are rolled.

### Chest loot rarity — `chest-item-rarity`
Can replace world-chest loot with less common entries from that biome's loot table on first opening or after a refill. On first opening it also raises the rarity of the equipment found in the chest: more magic, rare and unique items. It is a separate effect from item quantity.

### Chilled Ground — `chilled-ground`
Deals cold damage over time and builds chill. All grounded characters slide on it, including its creator and allies. Sliding changes traction and braking, not movement speed. Identical overlapping ground does not stack.

### Chopping series — `chopping-series`
A timed sequence of axe attacks against trees. Pressing attack during the timing window continues the sequence; holding attack does not. Series bonuses scale with accepted hits up to the series limit.

### Chopping series speed — `chopping-series-speed`
Increases axe attack speed as a chopping series grows. It is separate from the timing window used to continue the series.

### Chopping series window — `chopping-series-window`
The time available to press attack and continue a chopping series. A wider window makes the timing easier without directly increasing attack speed.

### Cleave — `cleave`
A wide sweep with a one-handed axe, paired axes or a sword: the swing's own chain, its arc widened to 180° and reaching 50% m farther, every enemy in it struck; the swing plays at ×90% pace, paired axes at their own. The cleaves are area hits: area rows over the skill widen the reach.

### Clubs — `club`
Maces and hammers use club bonuses. A torch receives these bonuses only with the mastery that makes it count as a club.

### Cluster Charge — `cluster-charge`
An attack gem for bombs: the thrown bomb cracks open where it first lands - it bursts as itself and {gem.tech-cluster-charge.bomblets} bomblets scatter {gem.tech-cluster-charge.scatter} m around, each bursting with the bomb's own explosion for {gem.tech-cluster-charge.share} of the weapon's damage over {gem.tech-cluster-charge.area} of its radius. A bomb that hits a creature bursts whole; a bomb that settles as a mine or sticks never splits.

### Coal — `coal`
Fuel for smelters, made in the charcoal kiln. Smelting weight bonuses include it.

### Cold — `cold`
An environmental status that slows health and stamina regeneration. Freezing also damages health; warmth and suitable equipment provide protection.

### Chain finisher — `combo-finisher`
The final attack of a weapon's attack chain containing at least two attacks. It does not depend on the Combo.

### Comfort — `comfort`
Nearby furnishings and shelter determine comfort. Only the strongest furnishing in each supported group counts; comfort increases Rested duration and charges.

### Companion — `companion`
One tamed creature you name with the Leader's Horn; it is a pet and a companion at once. With the horn in hand: attack sends it at an enemy or a spot, second attack switches wait and follow, block + attack recalls it, block + second attack sets a patrol. Naming another creature releases the previous one.

### Companion states — `companion-states`
A companion is fed while its feeding timer is active. Near its keeper means within the keeper's proximity range; these bonuses use the keeper's passive tree.

### Conditional bonus — `conditional-affix`
A bonus applies only while its stated condition is met. On the character sheet each condition's bonuses are a line of their own, dimmed while the condition is not met; the weapon's damage on the sheet and in its tooltip counts a condition such as being airborne while it holds. Bonuses against a kind of target count only on the hit.

### Consecutive hits — `consecutive-hits`
Repeated hits on the same enemy activate a bonus after the required hit count. Changing targets or leaving the recently window resets the count; the triggering hit does not receive the new bonus.

### Construct — `construct`
A construct is an object a character sets up or creates that acts on its own: ballistas, ice crystals, spores, armour shards, Mountain Bells, Rock Spikes' stone spikes, Shield Wall's earth segments, and a Steelskaldr's living weapons. Its durability is its health, and it runs out by itself in its lifetime; stone spikes and earth segments are obstacles that enemies and their projectiles wear down too: effect duration lengthens the lifetime and reduced decay slows the loss. At zero a ballista falls and the created ones go off. Living weapons do not decay: their durability is a real item's. A bonus for constructs reaches every construct that has the bonused property.

### Damage conversion — `conversion`
Changes part of one damage type into another before percentage bonuses apply. Converted damage uses the ailments and resistances of its new type and the increases of both its new and its original type, and cannot be converted again; excessive conversion shares are reduced proportionally. Weapon damage conversion changes the weapon itself: its tooltip shows the new type, and that damage is the base of every hit.

### Cooked Fuse — `cooked-fuse`
An attack gem for bombs: while held, the bomb cooks in the hand (channeling) - every {gem.tech-cooked-fuse.step} s held gives it {gem.tech-cooked-fuse.bonus} more damage, up to {gem.tech-cooked-fuse.max} more. The thrown bomb bursts on contact and never bounces. Held past {gem.tech-cooked-fuse.cap} s it goes off in the hand: the blast hits everything around and the bearer for {gem.tech-cooked-fuse.self} of its damage - never an ally. That share is a hit the bearer takes: it triggers his effects on being hit, rage included, and his rune shield absorbs it.

### Ability cooldown — `cooldown`
The waiting time before an ability can trigger again: its base divided by 1 plus every increased cooldown recovery rate, so +100% halves it and nothing takes it to zero. It is separate from loading a crossbow magazine.

### Armour break — `corrosion`
Blunt hits progressively reduce the target's armour, including for the triggering hit. The reduction is shared on the target and clears after a pause without blunt hits. Creatures wear armour too, so broken armour makes them take more physical damage.

### Corruption — `corruption`
An action that changes an item in an unpredictable way: it may make the item better or worse, leave it as it was, or shatter it. A corrupted item can no longer be changed by other runes, on the Runic Anvil or by a station upgrade; it can still be repaired and take sigils into the sockets it has, and a Lord's Brand still ascends it.

### Aged Mead — `craft-aged-mead`
Meads stored long enough in a chest built by the character gain additional potency. The improvement is stored on the bottles.

### Anchor — `craft-anchor`
Ships built with this mastery receive an anchor that anyone can toggle at the helm with {key.altplace} + {key.use}. Anchoring prevents drift while allowing the ship to rock and turn.

### Ancient Grain — `craft-ancient-grain`
Ancient, fine and Yggdrasil wood receive additional independent extra-yield rolls.

### Any Beast — `craft-any-beast`
Allows taming animals the game cannot tame: deer, hares and other grazing animals, necks and bears. They still need food and the conditions required for taming, and taming advances only while a character with this mastery stays within 25 m.

### Any Saddle — `craft-any-saddle`
Allows riding tamed creatures that normally have no saddle support. The creature must still be tamed. Press {key.crouch} + {key.use} on it to mount.

### Any Soil — `craft-any-soil`
Plants planted with this mastery grow outside their usual biomes; the permission is stored on each plant. Cultivated ground and sufficient growing space are still required where applicable.

### Auto Doors — `craft-auto-doors`
Doors built by a character who has this mastery open when someone approaches and close after them. Drawbridges are left alone: they are neither opened nor closed.

### Auto Repair — `craft-auto-repair`
Interacting with a crafting station automatically repairs all carried items that station supports. Unique items, whose repair costs azurite dust, are never repaired automatically.

### Bait — `craft-bait`
Throwing suitable food attracts matching wild animals nearby. Only one bait is active at a time, and it expires or is consumed; attracted groups are limited in size.

### Balanced Blade — `craft-balanced-blade`
Crafting or upgrading weapons using Smith materials has a 25% chance to add an item affix that increases their damage. Each eligible mastery rolls independently.

### Balanced Grip — `craft-balanced-grip`
Crafting or upgrading weapons using Tanner materials has a 25% chance to add an item affix that reduces their attack stamina cost. Each eligible mastery rolls independently.

### Batch Cook — `craft-batch-cook`
Interacting with a cooking station fills all available slots with supported raw food from the inventory.

### Beast Bearer — `craft-beast-bearer`
You can carry one small tamed animal (up to wolf size: boar, wolf, chicken, young animals) in your arms, through portals too: press {key.crouch} + {key.use} on it to pick it up and again to set it down. You cannot attack while carrying. An animal you can also ride with Any Saddle is picked up by holding {key.use} instead: a plain press rides it.

### Beast Portal — `craft-beast-portal`
Tamed animals that follow you go with you through portals and dungeon entrances: those within the herd call range appear next to you on the other side. Your companion on follow comes along from wherever it is, even stuck behind a dungeon threshold.

### Bed Watch — `craft-bed-watch`
Shows remaining growth time when aiming at the character's own plants.

### Belt Lantern — `craft-belt-lantern`
Allows equipping a Dvergr lantern in a separate belt slot. It provides light without occupying a hand.

### Grave Tether — `craft-bound-gear`
After death, worn gear stays on the character, and so do weapons, shields and tools in the hotbar row and tools in the tool slots of the equipment window. Everything else - the rest of the hotbar, gear deeper in the bag, materials, ore, food, potions, ammunition, and a worn backpack with its contents - goes into the tombstone. The grave is marked on the map, and the marker disappears once the grave is emptied.

### Breadcrumbs — `craft-breadcrumbs`
Records explored dungeon corridors on the minimap as the character walks through them, the halls included. Unique and secret rooms of the halls are orange; secret rooms are on the map at once. A dungeon's map is forgotten 300 s after leaving it.

### Brewmaster's Eye — `craft-brewmaster-s-eye`
Shows the remaining fermentation time when aiming at a fermenter.

### Broad Sowing — `craft-broad-sowing`
With this mastery, selecting a seedling enables mass planting. Q/E cycles the centre and four corners, marked by a short green beam. The wheel rotates the bed; Shift+wheel adjusts spacing. Shift+Q/E increases rows or columns, cycling from 15 back to 1. Each plant still requires materials and valid ground. The selected anchor snaps to nearby plantings and building snap points, aligning the rows with them. The preview shows only the plants your seeds and stamina pay for, and a bed cut short says what ran out. One wheel step turns the bed by 7.5°: three steps make one building turn, so beds stay in line with walls.

### Careful Builder — `craft-careful-builder`
Your attacks cannot damage player-built pieces, including your own. Enemy attacks and natural objects are unaffected. You can still dismantle pieces with the hammer. Carts, ships and siege machines, which the hammer cannot dismantle, can still be broken.

### Cascade — `craft-cascade`
Shattering a deposit can also shatter a nearby deposit. Each deposit shattered this way can continue the chain.

### Chest Feed — `craft-chest-feed`
Smelters and kilns automatically take supported inputs from the one nearest built chest within their radius. If that chest is empty or open, they wait - they never look for another. Look at the smelter to see its radius and the chest it takes from; Shift + mouse wheel changes the radius of that smelter. Processing uses the source chest owner's applicable bonuses.

### Chest Sight — `craft-chest-sight`
Marks nearby chests on the map and minimap. Marks disappear when the chest leaves detection range.

### Clean Felling — `craft-clean-felling`
Trees felled by the character's own blows leave no stump: the stump's wood drops with the felled tree instead. A tree knocked down by a falling trunk keeps its stump.

### Clean Kill — `craft-clean-kill`
A creature killed by a single attack from full health is guaranteed to drop its trophy, if that creature has a trophy drop. Bosses are excluded.

### Clean Split — `craft-clean-split`
A pickaxe breaks the struck block of a deposit in one hit when its tool tier is at least two above the deposit's required tier.

### Clean Trunk — `craft-clean-trunk`
An axe fells a tree in one hit when its tool tier is at least two above the tree's required tier; fallen logs split the same way.

### Cosy Hives — `craft-cosy-hives`
Comfort increases honey production speed of the character's own hives through this mastery. A hive takes the builder's comfort while the builder stands close to it and keeps the last value afterwards.

### Cuttings — `craft-cuttings`
Gathering eligible wild plants can yield their seeds. Wild sowing uses these seeds to plant wild species.

### Deep Cast — `craft-deep-cast`
Extends the maximum fishing cast distance.

### Deep Hold — `craft-deep-hold`
Ships built with this mastery receive an additional cargo row.

### Double Batch — `craft-double-batch`
Fermenters built with this mastery can queue a second batch. It starts fermenting after the finished first batch is collected. Press {key.use} on a fermenter that is already fermenting, with mead base in your inventory.

### Double Jump — `craft-double-jump`
Allows one additional jump in mid-air before landing. It spends normal jump stamina and does not consume wall rebound.

### Double Pick — `craft-double-pick`
Interacting to gather an eligible resource can yield another copy of the gathered amount. This chance is separate from extra yield.

### Double Pot — `craft-double-pot`
Cooking at a cauldron creates an additional recipe batch and consumes the materials for both batches.

### Draft Animals — `craft-draft-animals`
Pressing {key.crouch} + {key.use} on a cart allows harnessing a nearby tamed creature following the character. Pulling performance depends on the creature rather than the character.

### Dungeon Sight — `craft-dungeon-sight`
Marks nearby dungeon entrances on the map and minimap. Marks disappear when the entrance leaves detection range.

### Every Door — `craft-every-door`
Any door - one somebody built or one in a dungeon - opens as you come up to it and closes behind you. A door that needs a key still needs the key in your bag. Bridges stay manual.

### Craft experience — `craft-experience`
Earned from peaceful work: the experience of every peaceful skill, hunting animals and profession actions. It fills the craft level and with it craft points; it is separate from character experience.

### Field Dressing — `craft-field-dressing`
Sends the loot of animals killed by the character directly to the inventory: everything from the animal's own drop table, not only hides and meat. Other creatures are not affected. Items that cannot fit, or that the loot filter ignores, still drop normally.

### Field Portal — `craft-field-portal`
Allows building and dismantling portals without a nearby workbench. Other placement and material requirements still apply.

### Fitted Plate — `craft-fitted-plate`
Crafting or upgrading heavy armour has a 25% chance to add an item affix that increases its armour. Each eligible mastery rolls independently.

### Fitted Set — `craft-fitted-set`
Allows upgrading Tanner equipment one quality level beyond its normal maximum. Items without upgrades remain unupgradeable. Both profession masteries on a mixed recipe extend its limit only once. Station and material requirements still apply.

### Floor as Roof — `craft-floor-as-roof`
Floors built with this mastery provide shelter like a roof. Objects and characters beneath them receive the normal roof protection and shelter checks.

### Focused Seam — `craft-focused-seam`
Weak spots of the mining mini-game appear only on the deposit being mined.

### Forager's Nose — `craft-forager-s-nose`
Reveals nearby wild plants with visual trails leading from them toward the character.

### Forge Comfort — `craft-forge-comfort`
Comfort increases smelting speed through this mastery. The smelter works with the comfort of the player who built it or last loaded its ore by hand: it follows that player's current comfort while they are nearby and keeps the last value after they leave.

### Fresh Kitchen — `craft-fresh-kitchen`
Food cooked with this mastery keeps full nourishment until it expires. Its normal duration remains unchanged.

### Guard Bees — `craft-guard-bees`
Bees damage enemies near hives built with this mastery.

### Guided Fall — `craft-guided-fall`
A felled tree falls in the direction the character was looking when the final hit landed.

### Harbor Mark — `craft-harbor-mark`
Marks ships built by the character on the map, independently of their current location.

### Hearth Comfort — `craft-hearth-comfort`
Comfort increases cooking speed through this mastery. The bonus is written to the cooking station when food is placed on it and follows the cook's current comfort while the cook stays nearby; after the cook leaves, the last value holds.

### Herd Call — `craft-herd-call`
Giving a follow or stay command to one tamed creature also commands nearby tamed creatures. Followers that move beyond the herd's range stop following.

### Hidden Vein — `craft-hidden-vein`
Mining stone can drop ore from an unlocked biome. The chance is separate from normal extra yield, and eligibility depends on defeated bosses.

### Hive Chain — `craft-hive-chain`
Harvesting one hive also harvests connected neighbouring hives. Collection follows the hive chain rather than a single circular area.

### Honey Stores — `craft-honey-stores`
Hives built with this mastery can store more honey before becoming full.

### Hugin's Flight — `craft-hugin-s-flight`
With a hammer or hoe equipped, {key.hugin} moves the view into a limited flying range while the body stays behind. Placement uses building range from the view and still requires materials and a suitable station. While flying, {key.jump} rises, {key.crouch} sinks and {key.run} speeds up; {key.hugin} again returns the view to the body.

### Crafting basics — `crafting-basics`
Workbench crafting makes an item and sets its quality; salvage, runes and the runic anvil then change it. Each item's rarity limits its random affixes.

### Irrigation — `craft-irrigation`
Crops planted with this mastery grow faster. The growth bonus stays on each planted crop.

### Kitchen Bell — `craft-kitchen-bell`
Stations cooking food placed by the character signal when it is ready. They remain marked on the minimap until that food is collected or burns.

### Light Frame — `craft-light-frame`
Pieces built with this mastery require less structural support. The property is stored on each piece.

### Line Keeper — `craft-line-keeper`
Prevents the fishing line from snapping.

### Loom Chain — `craft-loom-chain`
Spinning wheels built by the character automatically take flax from the one nearest built chest within their radius; if that chest is empty or open, they wait and never look for another. Production uses the source chest owner's applicable bonuses. Look at the spinning wheel and use [Shift] + mouse wheel to change its radius.

### Master's Mark — `craft-master-s-mark`
Allows upgrading Smith equipment one quality level beyond its normal maximum. Items without upgrades remain unupgradeable. Both profession masteries on a mixed recipe extend its limit only once. Station and material requirements still apply.

### Mending at Sea — `craft-mending-at-sea`
Allows repairing ships with a hammer without a nearby workbench.

### Named Herd — `craft-named-herd`
No longer available: the mastery was removed from the craft tree and marks nothing on the map. Only a companion carries a name now, and it is marked on the map without any mastery.

### Native Bait — `craft-native-bait`
Fishing needs no bait and never spends it, even when you carry bait: every fish at the float bites as if on its own bait, in any biome including the ocean. No boss kill is required.

### Nearby Chests (ammo) — `craft-nearby-chests--ammo-`
Crafting supplies - ammo, bombs, food, mead, oils and materials - can use materials from accessible nearby chests. Nearby chests determines the search range.

### Nearby Chests (tanner) — `craft-nearby-chests--armor-`
Crafting and upgrading equipment - weapons, armour, shields and tools - can use materials from accessible nearby chests, whatever the materials are. Forge materials such as bronze and nails draw from them too.

### Nearby Chests (brewing) — `craft-nearby-chests--brewing-`
A former name of Nearby Chests (supplies): crafting supplies - ammo, bombs, food, mead bases, oils and materials - can use ingredients from accessible nearby chests. Nearby chests determines the search range.

### Nearby Chests (building) — `craft-nearby-chests--building-`
Allows building with materials from accessible nearby chests; planting seeds and saplings is not included. Recipes of the workbench and the stonecutter other than equipment, such as arrows and materials, draw from them too. Nearby chests determines the search range.

### Nearby Chests (cooking) — `craft-nearby-chests--cooking-`
This option is now part of Nearby Chests (supplies): crafting supplies - ammo, bombs, food, mead, oils and materials - can use materials from accessible nearby chests. Nearby chests determines the search range.

### Nearby Chests (equipment) — `craft-nearby-chests--equipment-`
Crafting and upgrading equipment - weapons, armour, shields and tools - can use materials from accessible nearby chests, whatever the materials are. Forge materials such as bronze and nails draw from them too.

### Nearby Chests (supplies) — `craft-nearby-chests--supplies-`
Crafting supplies - ammo, bombs, food, mead, oils and materials - can use materials from accessible nearby chests.

### Nearby Chests (smith) — `craft-nearby-chests--weapons-`
Crafting and upgrading equipment - weapons, armour, shields and tools - can use materials from accessible nearby chests, whatever the materials are.

### Night Forager — `craft-night-forager`
Nearby pickables glow at night, and gathering grants additional resources. Night Walker can extend the night condition into the evening.

### Night Walker — `craft-night-walker`
Makes bonuses conditioned on night also apply during the evening.

### No Bounds — `craft-no-bounds`
Building and removing pieces is allowed where the world forbids it: dungeons, boss altars, the starting temple, traders' camps and other no-build places. Pieces that normally cannot be placed indoors can be placed inside dungeons. Other players' wards still protect their area, and nothing can be built in the Halls of Oaths or on the far side of a Looking-Glass.

### On the Move — `craft-on-the-move`
Picking bushes, branches, stones and other resources does not stop a run: the hands reach for the find while the legs keep running.

### Open-Air Bench — `craft-open-air-bench`
Allows a workbench, and any other crafting station that needs a roof, to operate without one. Their other requirements still apply.

### Open-Air Cellar — `craft-open-air-cellar`
Fermenters built with this mastery work without a roof.

### Open Shipyard — `craft-open-shipyard`
Allows building and dismantling ships without a workbench. Away from a workbench, dismantling packs the ship and cargo into a crate; deploying it restores the same ship. Nobody may be aboard during packing. Dismantle with the hammer ({key.remove}); to deploy, select the crate on the hotbar and place the ship like any build piece. The crate goes through portals while its hold carries nothing a portal refuses.

### Ore Portals — `craft-ore-portals`
Allows ore and metal bars, runic ores and their alloys included, through portals after the required boss is defeated. The portal consumes a configured share of the transported metal.

### Ore Sight — `craft-ore-sight`
Marks ore deposits within the map's reveal radius on the map and minimap; a mark disappears when its deposit leaves that radius. Only ores unlocked by defeated bosses are marked, and a deposit mined out by more than 75% is no longer marked.

### Pack Hunter — `craft-pack-hunter`
Nearby tamed wolves deliver hides from their kills to the character.

### Padded Fit — `craft-padded-fit`
Crafting or upgrading light armour has a 25% chance to add an item affix that reduces its weight. Each eligible mastery rolls independently.

### Craft points — `craft-points`
Spent on nodes in the craft tree. They come from craft levels (one per level of peaceful experience, up to 250 unless the world sets another cap), Eureka discoveries made during craft work and runestones read in the world. The "i" by the counter in the middle of the craft tree lists them.

### Portal Web — `craft-portal-web`
Entering a portal does not send you anywhere at once: the map opens with every portal in the world marked. Click one, press Accept, and you step out of it. Cancel or close the map to stay. The usual portal rules still apply: a portal that would not take your cargo or that is closed by a boss fight does not open the map.

### Precise Strike — `craft-precise-strike`
Hitting a weak spot yields an additional share of the deposit's ore.

### Pull-Up — `craft-pull-up`
Hold jump and push toward a wall while in the air to pull yourself up onto a ledge within reach. A pull-up costs 15 stamina, a low ledge half as much. A short tap of jump near a wall stays a wall rebound.

### Quick Haul — `craft-quick-haul`
Immediately lands a hooked fish once it is pulled within the required distance.

### Quick Mark — `craft-quick-mark`
Press {key.quickmark} to mark on your map whatever shows its name under your crosshair: an ore deposit, a dungeon entrance, a creature, a chest, a portal, a runestone and more. The mark gets its own icon and the object's name, stays on your map and can be removed like any mark. Whether these marks are shared through the cartography table is set in the map settings (gear on the large map).

### Quick Replant — `craft-quick-replant`
Harvesting an eligible crop replants it in place when the character carries the required planting materials. Those materials are consumed.

### Rare Sight — `craft-rare-sight`
Marks nearby rare and unique creatures on the map and minimap. Marks disappear when the creature leaves detection range.

### Return Path — `craft-return-path`
Sitting down inside a dungeon offers a flight to its exit for 3 surtling cores; without enough cores the flight is not available. It can be used once per dungeon until that dungeon resets.

### Runecarver mastery — `craft-runecarver-mastery`
The Runecarver is a playable profession of the craft tree. Crafting and upgrading Runecarver equipment and crafting runes and other items at the Rune Carver Table count as Runecarver work, and its masteries are chosen on the Runecarver nodes of the tree.

### Smith Salvage — `craft-salvage`
Dismantling needs no mastery: any character can take equipment apart at its crafting or repair station (item salvage), with the station's salvage tab or [Alt] + right-click on the item in the inventory. Smith nodes of the craft tree add a chance to get back each lost unit of metal.

### Tanner Salvage — `craft-salvage--armor-`
No mastery is needed any more: anyone can dismantle Tanner equipment at its crafting or repair station. Item salvage returns part of the materials spent on the item and its upgrades. At the station use its salvage tab, or [Alt] + right-click the item in the inventory.

### Salvage Float — `craft-salvage-float`
Nothing is lost to the sea. The hold of a ship built with this mastery floats up in one crate, and an item you drop that sinks in deep water floats up in a small crate above the spot. Crates stay where they surfaced and are marked on the map until emptied.

### Scarecrow — `craft-scarecrow`
Protects crops planted with this mastery from non-player damage near structures belonging to the planter. Player damage is unaffected.

### Sea Legs — `craft-sea-legs`
Aboard a ship the fishing line never snaps, however far the ship carries the rod from the float.

### Second Sweep — `craft-second-sweep`
Chests fully emptied by the character can refill after a delay. Each refill generates fresh loot with applicable chest bonuses; aiming at the chest shows the remaining time.

### Seed Scatter — `craft-seed-scatter`
An extra seed from chopping can be replaced with a tree seed from an unlocked biome. Eligibility depends on defeated bosses.

### Shared Map — `craft-shared-map`
Automatically exchanges explored areas and map pins with nearby mod users. Only one participant needs the mastery.

### Shoal Sight — `craft-shoal-sight`
Marks nearby fish shoals on the map and minimap.

### Sleep by the Fire — `craft-sleep-by-the-fire`
Allows sleeping while seated beside a fire without a bed or roof: at night a prompt offers to sleep until morning. The sleeper by the fire counts like a player lying in a bed, and the night passes once every player sleeps. Sitting works with {key.sit} or on a chair near the fire.

### Sliding Down a Slope — `craft-sliding-down-a-slope`
Crouching while moving downhill enables a faster, steerable slide. Sliding spends stamina as sneaking does.

### Smelted Lode — `craft-smelted-lode`
Mined ore can drop as its smelted metal instead. This does not require a smelter or fuel.

### Snacking — `craft-snacking`
Raw berries and mushrooms provide reduced nourishment without occupying a food slot. Each species has one active snack, up to 3 snacks at once; eating the same species refreshes its duration.

### Stable Keeper — `craft-stable-keeper`
Interacting with a tamed creature gives it longer feeding duration while near player-built structures. The effect remains on that creature.

### Steady Series — `craft-steady-series`
Each successful hit in a chopping series adds to the chance for an extra log on that hit and subsequent hits. This chance stacks with other extra-log chances and resets when the series breaks.

### Storm Keel — `craft-storm-keel`
In a storm, ships built with this mastery answer the helm twice as strongly and roll far less. A storm is wind of 70% strength or more.

### Strong Cask — `craft-strong-cask`
Increases the maximum stack size of meads in this character's inventory. Other players retain their normal stack sizes.

### Stump Breaker — `craft-stump-breaker`
The second attack of an axe splits any stump in one blow, whoever felled the tree. The stump's wood drops as usual.

### Swarm Split — `craft-swarm-split`
A full, unharvested hive built with this mastery can produce a queen bee on its daily roll.

### Taste Test — `craft-taste-test`
Drinking a mead brewed by the character can preserve the bottle instead of consuming it.

### Tidy Pack — `craft-tidy-pack`
Two small buttons appear under the weight next to the bag. Stack nearby sends everything from the bag into nearby player-built chests that already hold the same item, without opening them. Sort merges stacks and orders the bag by kind and name.

### Tight Beds — `craft-tight-beds`
Reduces the spacing required between plants. Other ground and growth requirements remain unchanged.

### Timber Luck — `craft-timber-luck`
Damage from a falling tree cannot kill the character. A lethal hit leaves the character with 1 health.

### Tracker's Eye — `craft-tracker-s-eye`
Reveals fresh animal tracks. Following a valid track can satisfy bonuses that require tracking.

### Trail Runner — `craft-trail-runner`
Reduces running stamina cost while travelling on a trail. The benefit requires trail ground beneath the character.

### Treasure Map — `craft-treasure-map`
Opening a chest can mark the nearest unopened chest on the map. The reveal is chance-based.

### Headhunter mastery — `craft-unnamed-mastery`
This profession is reserved and is not yet available in the game.

### Wall Rebound — `craft-wall-rebound`
Pressing jump near a wall while airborne launches the character away from it. It is available once before landing, spends normal jump stamina and does not consume double jump.

### Watchful Cook — `craft-watchful-cook`
Prevents food from overcooking into coal on cooking stations.

### Weatherproof — `craft-weatherproof`
Pieces built with this mastery do not wear down from rain or from standing in water. Other damage, including a ship's impacts on waves, is unaffected.

### Weather Sense — `craft-weather-sense`
Shows the next ordinary weather and its arrival time below the minimap. Special weather caused by events or zones is not forecast.

### Weightless Forage — `craft-weightless-forage`
Supported foraging materials have no carried weight while in the character's inventory.

### Whetstones — `craft-whetstones`
This mastery unlocks the whetstone recipes at the forge and the black forge, one stone for each metal tier. Right-clicking a whetstone and then left-clicking damaged equipment restores 25% of its durability without a workbench; a stone works up to its metal tier.

### Wildflower Meadow — `craft-wildflower-meadow`
Each flowering plant within 10 m - dandelion, thistle, flax or barley - speeds up honey production by 5% in hives built with this mastery. The bonus from flowers is capped at 50%.

### Wild Sowing — `craft-wild-sowing`
Wild species - berries, mushrooms and herbs - are planted with the cultivator on cultivated ground from their own seeds; no mastery is required. Cuttings supplies these seeds; the gathered berries and mushrooms are not planting materials.

### Windfall — `craft-windfall`
Being airborne harvests eligible resources below the character. The resources fall to the ground and still need to be picked up.

### Winter Hive — `craft-winter-hive`
Allows hives built with this mastery to produce honey in cold biomes.

### Critical hit — `crit`
A critical hit multiplies the hit's damage. Increased critical chance scales the weapon's base chance; critical damage changes the multiplier separately. A spell gem counts as the weapon it comes from - the weapon that casts it, or the weapon whose hit triggered it: that item's base chance and own critical rows, and the rows of its weapon kind.

### Crossroads — `cross`
A node at the intersection of a road and a circle. It offers a quality-of-life mastery.

### Crossbows — `crossbow`
Crossbows have a magazine: additional projectiles become loaded bolts, and additional projectile chance is rolled once when a reload finishes. Each shot fires one bolt; holding the attack keeps firing at the fire rate, based on the crossbow's own reload time. A saved bolt keeps both the ammunition and the loaded shot.

### Crossbow fire rate — `crossbow-fire-rate`
Crossbow fire rate sets the time between loaded shots. Each crossbow's base interval is a share of its own base reload time, so a 3.5 s reload gives about one shot per second. Reload speed changes only the reload.

### Crossing Cuts — `crossing-cuts`
An attack gem for swords: two arcs in a 90° cone 4 m in front, the second mirrored a blink after the first - an X in the air. An enemy caught in both arcs is hit twice. Both cuts are the sword's own blows at the skill's share of its damage and are area hits: area rows over the skill widen the cone.

### Cyclone — `cyclone`
While held, the skill spins you (channeling): every turn strikes every enemy within 3 m around you with the weapon's blow, and area increases widen the circle. Each turn is a swing, so attack speed spins you faster; while spinning your attack speed is ×50% and your movement speed ×50%, you walk where the camera looks and cannot stand still - the camera steers you. It costs the weapon's attack stamina every second; out of stamina the spin ends. Its blows are channelled: rows while channeling apply to them.

### Damage over time — `damage-over-time`
Bleeding, burning and poison deal damage per second for a limited time. Their strength comes from the hit that applied them, with their own increased bonuses and damage over time multipliers on top.

### Damage over Time Multiplier — `damage-over-time-multiplier`
Applicable general and typed damage over time multiplier bonuses add together and form one multiplier. +20% general and +15% fire give fire damage over time ×1.35. This is separate from increased damage and does not repeat the original hit's damage modifiers.

### Damage over Time Speed — `damage-over-time-speed`
A damaging ailment deals its damage faster: burning, poison or bleeding with 25% increased damage over time speed deals 25% more damage per second and ends sooner, so its total damage stays the same. General rows and rows of the ailment add together.

### Damage taken — `damage-taken`
Health actually lost to damage after all defences, including rune shield. A fully absorbed hit deals zero damage taken.

### Experience lost on death — `death-xp`
Changes how much is lost on death. The world setting counts in levels: the fraction is a share of one level's experience, whole numbers are whole levels, and tree points above what remains are refunded.

### Defences — `defences`
Defences are armour, evasion rating and rune shield together. An increase to defences applies to all three: it joins each one's own increases in one sum and is not a separate multiplier.

### Disengage — `disengage`
An attack gem for spears: it shoves every enemy in a cone {gem.tech-disengage.length} m long and {gem.tech-disengage.angle} degrees wide for {gem.tech-disengage.share} of the spear's damage, pushing {gem.tech-disengage.push} times harder, and hops the bearer {gem.tech-disengage.hop} m back. It costs the thrust's stamina ×{gem.tech-disengage.cost} and rests {gem.tech-disengage.rest} s between hops; range rows lengthen the hop.

### Dodge roll — `dodge`
A player-controlled roll that briefly avoids hits and spends stamina. Equipment movement penalties increase its cost; evasion chance is a separate automatic mechanic.

### Sentinel of Dominance — `dominate`
An enemy hit by a dominating blow is dominated for 3 s. If it dies dominated - by anyone, of anything - it rises where it fell as the bearer's Sentinel of Dominance: the same creature at the same level, ghostly, a minion of its keeper (minion rows strengthen it) for 30 s, longer with duration rows over the gem; it leaves no loot. The keeper has at most 9 plain, 3 one-star and 1 two-star sentinels: a new one sends the oldest of its kind away. Bosses, players, tamed creatures and minions are never dominated.

### Double jump — `double-jump`
Allows an additional jump while airborne before landing. It spends normal jump stamina and has a separate use from wall rebound.

### Hearty Meal — `double-meal`
Each meal eaten has a chance to become a Hearty Meal: for its whole duration that portion gives 135% times its health, stamina and eitr. Chances from all sources add up; the strength of a Hearty Meal is fixed. Other active foods, duration and normal fading remain unchanged; the effect persists after reconnecting.

### Droppable spells — `droppable-spells`
Droppable spells are spell gems cut from uncut gems, not granted by an item. Each is cast by hand from any staff or sceptre, taking only its own damage types from it, or triggered by a meta gem with any weapon. Contagion and Bonestorm turn a staff's or sceptre's whole damage to their types: no staff carries poison, pierce or slash damage. Wandering Sparks crawl along the ground and turn at random. Arc leaps from the aimed enemy to the next ones. Storm Orb drifts, stops and zaps the enemies near it, and zaps at once when you cast another spell near it. Frostbolt is a slow piercing bolt of ice; Frost Nova cast near it erupts from the bolt. Ice Wall raises a line of ice crystals across your aim that blocks the way and shatters with a cold burst. Flame Wall burns those who step into it and gives fire to your and your allies' projectiles that cross it. Firestorm rains burning stones on a circle. Living Bomb plants a seed of fire that bursts and jumps to the next enemy. Contagion poisons and marks an enemy; when it dies marked, the poison spreads. Bonestorm grows bone spikes round the staff while held and looses them in a fan. Comet falls on the aimed point after a long telegraph: Yagluth's own meteor. One falls at a time, one more for each point of your limit; a cast beyond it fails and costs nothing. Hydrosphere, cast from any staff, is a huge sphere of water crawling the way you aim: everyone it touches is wet, friend or foe, and the enemies inside are chilled by weak frost; your chaining projectiles take it for a link and leap on from it. Tar Barrel, cast with any weapon, rolls a barrel along the ground that bursts on an obstacle or an enemy and tars everyone round it. Volatile Dead, cast from any staff, makes fresh corpses near the aim loose fiery orbs that seek the nearest enemy and burst for a share of the corpse's health; the corpses are spent.

### Dual-wield weapons — `dual-wield`
A weapon category that occupies both hands as a pair. Unarmed attacks also count as dual-wield when no shield is equipped. Two separate weapons held one in each hand count in melee as dual-wield and nothing else.

### Dungeon loot — `dungeon-loot`
Resources that lie on stands inside dungeons and fortresses and drop when the player interacts with them: surtling, black, molten and frost cores, cave crystals and obsidian, fenris hair, crypt remains, dvergr treasure, charred skulls; anything picked up inside the Halls of Oaths counts too. A category of its own: forage bonuses do not apply to it.

### Dungeon resource pickup — `dungeon-pickup`
Resources released by interacting with dungeon pickables. Its extra-yield bonus does not apply to chest contents or creature loot.

### Durability — `durability`
The remaining wear an item or structure can withstand. Equipment can be repaired at a station that supports it.

### Dvergr — `dvergr`
The dvergr creature category. They normally become hostile when attacked or when their protected property is damaged.

### Effective Range — `effective-range`
Bow shots deal full damage up to their effective range. Beyond it, damage first decreases gradually, then falls more steeply to 20% at the far limit. Increased effective range stretches the entire curve. Crossbows have no effective range: they deal full damage at any distance.

### Eitr — `eitr`
The resource spent on magic. Food raises its maximum.{attr.spirit.if} Intelligence speeds up its regeneration.{attr.end}

### Elemental Essences — `elemental-essences`
An essence of fire, frost, lightning, poison or spirit adds a random property of its element to a normal, magic or rare item. It comes in the same four stages as a boss essence, with the same tiers. A creature wearing an elemental modifier always drops the essence of its element. The creature's level opens the stages: Smouldering from level {biome.swamp}, Raging from level {biome.mistlands}, Undying from level {biome.deepnorth}; among the open stages the lower ones drop more often. At the runecarver table 5 essences of a stage make one of the next stage of the same element; these recipes open at your level: Smouldering at 43, Raging at 130, Undying at 170. An item holds one property added by an elemental essence, and a new one replaces it. The level of the item does not limit it. A halls map or a Looking-Glass Shard may carry an elemental property: every creature of its fight then has a chance to wear one more modifier of that element, and so drops its essence.

### Elemental damage and ailments — `elemental-split`
Elemental damage includes fire, frost and lightning; poison and spirit are separate types. Matching damage bonuses add together for each final type, while ailment damage bonuses affect only the ailment.

### Endurance — `endurance`
The part of any incoming damage (hits and damage over time alike) that falls below your endurance threshold is reduced, even when a hit starts above it: 20% at base, at most 75%. A hit meets endurance right after the damage taken sum with its glancing blows, before resistances, block and armour, so the part below the threshold is measured on the hit as it comes; damage over time meets it where it lands. The threshold is counted in health points. The rune shield stands above health: only damage that gets past it can fall below the threshold, and spirit and poison pass through it. With Rune Bulwark the rune shield is checked instead of health, and while the rune shield is broken, endurance does not work.

### Enemy accuracy — `enemy-accuracy`
Every enemy has accuracy that grows with its level and its stars. Against higher accuracy the same evasion rating evades less often: the chance is the rating divided by 3 × the attacker's accuracy, so a low rating still evades, only rarely.

### Energy consumed — `energy-consumed`
The energy a skill's trigger consumed: a Meta-Spell gem consumes its energy in whole steps each time it fires. Rows «per N energy consumed» - on the gem itself, an item or the tree - count those steps for that one cast: Smite's «+1 additional strike per {gem.granted-smite.step} energy consumed» gives it one more strike for every {gem.granted-smite.step} it consumed. Energy below a step is not consumed and stays for the next trigger.

### Equipment mobility — `equipment-mobility`
Reduces the movement penalty from worn armour and held equipment. It cannot grant extra speed when no equipment penalty is present.

### Escape Shot — `escape-shot`
An attack gem for bows: a hop of {gem.tech-escape-shot.hop} m back and an undrawn shot from the top of the hop, the arrow at {gem.tech-escape-shot.speed} of the bow's speed. What it hits takes cold build-up worth {gem.tech-escape-shot.chill} of the arrow's damage. Range rows over the gem lengthen the hop.

### Essence Replacement — `essence-replacement`
An item holds one property added by a boss essence. A new essence used on it replaces that property with one of its own boss; other properties stay. A boss property added another way, such as a boss enchantment, blocks essences.

### Essence Stages — `essence-stages`
A boss essence comes in up to four stages: Faded, Smouldering, Raging and Undying. The stage decides the tiers of the property it adds: Faded always tier 2, Smouldering tier 2 or 4, Raging tier 2, 4 or 6, Undying tier 4, 6 or 8. Within its stage the tier rolls by the stage's own weights. The stage that drops follows the level of the killed boss: Smouldering from level {biome.swamp}, Raging from level {biome.mistlands}, Undying from level {biome.deepnorth}. The level of the item does not limit an essence.

### Ethereal projectiles — `ethereal`
Additional projectiles turned ethereal: they fly in a fan around the first one and are the same projectile in every way, but look ghostly and deal 40% of its damage. The first projectile of a volley is never ethereal. Ethereal projectiles cost no stamina or eitr of their own. Ethereal projectiles grant no adrenaline from hits or staggers.

### Evasion rating — `evade`
Evasion rating gives a chance to avoid an attack or spell hit completely, capped at 150% before decay; each successful evasion multiplies the chance against every attacker by 80%, resetting after 8 without an eligible incoming hit. The cost ranges from 4% to 18% of maximum stamina according to the damage that would reach health after blocking, resistances, armour, endurance and rune shields, compared with maximum health; evasion cost reductions and a chance to spend no stamina apply. Damage-over-time ticks cannot be evaded, and a successful passive evasion triggers on-evade effects and interrupts stamina regeneration unless an effect prevents this; a manual dodge roll is a separate action.

### Execution — `execute`
A hit that leaves an enemy at or below the execute threshold of its maximum health kills it outright; this is separate from bonuses against enemies on low health. The row's threshold is for ordinary enemies; magic enemies take 75% of it, rare enemies 50%, unique enemies and bosses 0.3333333. Execution happens once per hit, never from damage over time and never on players or tamed creatures, and counts as an ordinary killing blow.

### Extra quality — `extra-quality`
A successful roll adds a quality level and allows another roll with a reduced chance. The chain stops on failure and can raise quality beyond the normal upgrade limit. Applicable profession chances add before the first roll.

### Extra yield — `extra-yield`
Awards additional items from the named resource or production action. Whole guaranteed extras are awarded first; remaining resource chance can repeat through the extra-item cascade.

### Falling damage — `fall-tree`
Reduces damage taken from falling. Ordinary reductions share a limit; complete immunity requires an effect that explicitly grants it.

### Fan of Knives — `fan-of-knives`
An attack gem for knives: a fan of 5 copies of the knife, 40° wide, at the crosshair, flying 30 m/s nearly straight over 14 m, then falling; the knife never leaves the hand. The middle copy, flying straight at the crosshair, is full, the rest are ethereal. Each copy is a projectile hit at the skill's share of the knife's damage. Paired knives fan too.

### Fermenting — `ferment`
Turns a mead base into finished bottles. Fermentation speed uses the bonuses of the player who started the batch.

### Ferocity — `ferocity`
{attr.ferocity} Ferocity also contributes to the skill multiplier of the weapons it governs.

### How you fight — `fighting`
Bonuses can apply to an attack category rather than a particular weapon. Only hits matching the named category receive the bonus.

### Final Palm — `final-palm`
An attack gem for fists: a slow open palm (×75% the attack's pace) whose blows execute an enemy at or below 15% of its maximum health, and higher by the gem's own execute row. An execution gives the palm's stamina back.

### Dexterity — `finesse`
{attr.finesse} Dexterity also contributes to the skill multiplier of the weapons it governs.

### Fire against wood — `fire-chop`
Turns part of fire damage into chopping damage when a melee blow hits a tree; projectiles, thrown weapons and staves do not chop with fire. The required tool tier still applies.

### Fire damage — `fire-damage`
An elemental damage type whose hits build flammability on the target and can ignite it (burning). Damage from the hit is separate from burning damage over time.

### Fire and Frost — `fire-frost`
Burning and chill live together. While a target is chilled its burning deals no damage, but the burning's time keeps running; once the chill ends, the burning hurts as usual.

### Catch treasure — `fish-treasure`
A successful roll replaces the fish with treasure appropriate to the biome. It changes the catch rather than adding another item to it.

### Fist dash — `fist-dash`
Moves the character toward the aimed target before a charged fist attack, stopping at striking distance. With no target it travels forward a shorter distance; area of effect does not change its range.

### Fists — `fists`
Fists include both unarmed attacks and fist weapons such as claws. Fist bonuses apply to both; unarmed bonuses apply only without a weapon.

### Fists as a tool — `fists-tool`
Allows fists to chop trees and mine resources using part of their physical damage. Their tool tier determines eligible resources and rises as world bosses are defeated.

### Flash Powder — `flash-powder`
An attack gem for bombs: a flash charge is thrown, no bomb spent, stamina only. Enemies within {gem.tech-flash-powder.radius} m of the flash lose their target for {gem.tech-flash-powder.seconds} s and take stagger build-up worth {gem.tech-flash-powder.stagger} of their stagger limit. Bosses are never dazed.

### Flat damage — `flat-damage`
Adds damage to the base before the skill multiplier and percentage bonuses. General flat damage uses the hit's main type; flat elemental damage requires an existing elemental component, and flat slashing, piercing or blunt damage a hit that already deals that type.

### Flurry of Steel — `flurry-of-steel`
An attack gem for swords, held: slashes in place at ×180% attack speed and ×50% movement speed, every slash a stage up to 6 (limit rows over the skill add stages). Let go and the next swing is the release: one cut of 180° and 3.5 m dealing a slash's damage once per stage. Stages fade 2 s after the last slash. The slashes and the release are channelled.

### Food — `food`
Active foods provide health, stamina, eitr and healing for a limited time. Their nourishment normally fades as they expire.

### Extra food — `food-extra`
Can add portions when food is made or collected from a cooking station, using the original cook's bonus. Successful extra-food rolls can repeat through extra yield.

### Food masteries — `food-mastery`
Turns active food values into combat bonuses: health supports physical damage, eitr supports elemental damage, and stamina supports attack speed. Each bonus grows in whole steps.

### Forage — `forage`
Resources picked up one at a time where they lie: berries, mushrooms and flowers, branches, stones and flint, feathers, tar from a tar pit, sulfur. Crops are part of forage, so forage bonuses also apply to them. Resources on dungeon stands are not forage.

### Forest seeds — `forestseeds`
Chopping eligible trees can drop their seeds. Species-specific bonuses improve the matching seed chance; successful rolls can repeat through extra yield.

### Fortification — `fortification`
Each point of fortification makes hits deal {0:0.#}% less damage to you. Passives of the tree give it on block, on hit, on stagger and the like - at most once every {3:0.#} s. It lasts {1:0.#} s, and every new gain restarts the timer of all points. The base limit is {2:0} points; passives can raise the limit and make each point stronger.

### Chill — `frost`
Frost damage fills the chill gauge. Chill lowers action speed - attacks, casts, movement, dodge rolls and swimming all slow down; it is strongest when it lands and weakens over time. While it lasts it stops the damage of burning; frost-resistant creatures are protected from the slow. It works the same on players and creatures.

### Frost damage — `frost-damage`
An elemental damage type that fills the chill gauge. Chill lowers action speed rather than dealing additional health damage.

### Fulings — `fuling`
The fuling creature category. Bonuses against fulings and Plains dwellers apply to every creature of the Plains faction, not to fulings alone.

### Furor — `furor`
A temporary buff that grants 15% increased action speed for 3 s. It does not stack: gaining it again starts the time over. Buff duration lengthens it. On minions it speeds up their attacks and movement.

### Damage gained as extra — `gain-as-extra`
Adds another damage type without reducing the original damage. The added damage scales with its new type and can build its matching ailment; the bonus specifies which source damage supplies it. A bonus of weapon damage adds to the weapon itself: its tooltip shows the extra damage, and every hit takes it as its base.

### Gale — `gale`
An attack gem for polearms and fists: a gust in a cone {gem.tech-gale.length} m long and {gem.tech-gale.angle} degrees wide. Every enemy in it takes {gem.tech-gale.share} of the weapon's damage, is pushed {gem.tech-gale.push} times harder than the weapon pushes and builds up {gem.tech-gale.stagger} more stagger; allies in the gust stop burning. The only skill with white wind streaks and no damage colour.

### Game — `game-materials`
What a hunt brings: hides, pelts, feathers, raw meat and trophies.

### Gauge threshold — `gauge-threshold`
The amount of matching damage needed to fill an ailment gauge depends on the target's base health. Build-up makes the same damage fill more of the gauge.

### Glancing Blow — `glance`
A chance for a creature's hit to deal reduced damage before armour. This reduction combines with other ordinary reductions to damage taken, subject to their shared limit. A hit that meets a raised block gets no check.

### Levitation — `glide`
Holding jump enables slow flight while stamina lasts. With low flight unlocked, holding run lowers the character and allows faster movement at a higher stamina cost.

### Grants skill — `grants-skill`
A node that grants a skill adds that skill gem to your skill board: it appears in its own cell under the board. Put it on the board to use it - it works like any skill gem, takes capacity and is changed by the supports next to it; move it about or return it to its cell. It never goes into the bag, on the ground or to anyone else, and there is no other way to get it. Lose the node and the gem is gone from wherever it stood; take the node again and it is back in its cell. Third-party weapons can grant gems for their second attacks, and third-party staves can grant gems for both attacks.

### Great Looking-Glass — `great-looking-glass`
A Looking-Glass of the world may turn into a Great one when a player first comes near: 15% of them do; a mirror raised from a totem, a shard or at an altar never does. A gate of rune-carved stone rises where it hung, and the glass stands round in its ring. On its far side stands the Looking-Glass Anvil, used once. Lay a Rare item with at least 50 potential and a Unique of the same kind on it, name the property the Rare takes for certain and the most it may take in all. The named one always comes over; a second comes with a chance of 40%, and every further one with 40% of the chance before it, drawn by lot. It cannot take a property of a group it already holds. Corrupted items are not taken. Striking the anvil shuts the mirror: nobody walks in or out, and those inside hold out for 60 seconds against waves of the land's creatures. The trial uses the highest of the combined item levels, the biome level multiplied by 125%, and the highest participant level multiplied by the same amount. Round fractions up. A wave is a rune monolith's wave, grown by the world's pack sizes and by 50% for every property asked for beyond the first, and the waves come faster. Held out: the anvil goes like mist on the wind and the item lies where it stood - Legendary, with the taken properties in places of their own beside its own. A Legendary item is finished: its properties cannot be changed in any way and it keeps no potential. Its sockets stay open: punches and sigils work on them as on any item. The Rune of Corruption can still be used on it, once. Who falls inside is cast out and not let in again; if nobody is left inside, the mirror breaks and the two items laid on the anvil are lost with it. Like any Looking-Glass it closes 900 seconds after it appears, and the clock stands still while anybody is inside; whatever then lies on the anvil falls where the mirror stood. Completing any Looking-Glass, including a Great one, has a 20% chance to drop a Vow of the Looking-Glass. No more than two Vows, of either kind, can be set into the tree at once.

### Ground Effects — `ground-effects`
Ground effects occupy separate patches. The base limit of spell ground is 1 across all types; global skill limit and ground limit increase it. Each projectile can create a patch: three projectiles can leave three patches at limit 3. At the limit, a new patch replaces the oldest. Ground left by other sources, such as masteries, does not count towards the limit. Identical effects do not stack where they overlap. Ground damage is damage over time, not a hit or an aura.

### Behind the Guard — `guard-teleport`
A charged knife attack teleports you behind the aimed enemy within 8 m and strikes from there. The mastery grants a skill gem, and the step works only while that gem works on the skill board. A shield is not required; with no valid place to stand behind the enemy, the attack is made from where you stand.

### Hallowed Ground — `hallowed-ground`
A spell gem for sceptres: the sceptre smites the ground for {gem.tech-hallowed-ground.eitr} eitr and hallows a disc of {gem.tech-hallowed-ground.radius} m for {gem.tech-hallowed-ground.seconds} s. Every second allies inside regain {gem.tech-hallowed-ground.regen} health and enemies inside take {gem.tech-hallowed-ground.share} of the sceptre's elemental damage as a spell blow of the bearer. Beside a meta gem it is triggered instead, with any weapon: the disc takes that weapon's elemental damage, and the meta gem reserves its eitr.

### Crop — `harvest`
What the player grew: sown beds (barley, flax, carrots, turnips, onions, kale, potatoes, seeds) and berries or mushrooms the player planted. Crop is part of forage: forage bonuses also apply to crops, crop bonuses apply only to crops.

### Haste — `haste`
A temporary buff: 20% increased movement speed for 3 s. It does not stack: gaining it again starts the time over, and that counts as gaining it. Buff duration lengthens it. Rows that give Haste to minions give them the same.

### Haul — `haul`
An attack gem for axes: it throws a hook at the enemy under the aim within 10 m (range rows over the skill reach farther), up and down as well: aim at an enemy on a ledge or down a slope. A miss into a wall or the ground strikes sparks. Where it bites the enemy takes the axe's blow at the skill's share of its damage as a stagger blow and is dragged along the rope at 14 m/s to 150% m in front of the player, for 150% s at most: an enemy below is lifted to you, one on a ledge is pulled off and falls, a flyer is drawn to your chest. A boss is only struck, never moved.

### Health regeneration — `health-regen`
Percentage bonuses scale passive healing supplied by food. Flat health regeneration works independently of food.

### Health regeneration tick frequency — `health-regen-ticks`
Regeneration ticks occur more often and restore proportionally less health per tick. Total healing per second does not increase. Food regeneration, independent flat regeneration, rune healing and regeneration shared through links preserve their healing budget.

### Heavy armour — `heavy-armour`
Armour and shields whose recipes use metals or metal components receives Smith bonuses. A recipe that also uses light-armour materials qualifies for both professions.

### Mighty Blow — `heavy-strike`
A skill gem with no weapon of its own: the attack of whatever is in your hands - any weapon, or bare fists - becomes a mighty blow for {gem.tech-heavy-strike.share} of the weapon's damage with ×{gem.tech-heavy-strike.stagger} stagger, at ×{gem.tech-heavy-strike.speed} speed and for {gem.tech-heavy-strike.cost} of the attack's stamina. It is the first skill gem of every character: the first-gems lesson cuts it, puts it on the board and on a skill button.

### Tanner equipment — `hide-equipment`
Equipment whose recipe uses hides, leather, bone, feathers, linen thread or jute receives Tanner bonuses. Mixed recipes also receive applicable bonuses from the other professions whose materials they use.

### Hit splash — `hit-splash`
Spreads part of the damage of a charged attack's first enemy hit to other nearby enemies. Area of effect scales its radius; splash cannot trigger itself or roll another critical hit.

### Honey and resins — `honey-resins`
Honey from a beehive, sap from a sap extractor, tar from a tar pit and resin that falls from felled trees and logs. Resin dropped by creatures does not count.

### Ice crystal — `ice-crystal`
An ice crystal grows when you freeze an enemy or kill one with cold, if your passives say so. An attack or spell that breaks it, or the end of its lifetime, releases a cold burst that builds chill around. The Ice Wall spell raises them in a line as tall spikes of ice that block the way.

### Immobilize — `immobilize`
An immobilized enemy cannot move for a short time (2 s at base). It is applied by chance on hit: from the tree, and natively by Ashlands nature weapons. It is a status of its own, not an ailment: ailment rows do not affect it. Duration rows with the immobilize chip lengthen it; many rows are stronger against immobilized enemies.

### Impale — `impale`
Pierce damage can apply stacks that increase the target's physical damage taken. Build-up improves application chance; the limit controls stack count, and duration controls how long stacks remain after the last application.

### Incoming damage — `incoming-damage`
Damage before any reduction, avoidance, block or absorption. A hit can have incoming damage even if it costs no health.

### Increased and more — `increased-more`
All increased percentages of a number add into one sum; more multipliers each multiply the result. An increase is worth less the more you already have, a more multiplier always keeps its full value.

### Infernal Cry — `infernal-cry`
An attack gem for torches: a roar that provokes every enemy within 7 m for 3 s. An enemy that dies while provoked, or within 4 s after the provocation ends, explodes as the Flame of the Fallen skill gem would make it: a share of its maximum health as fire damage around it (more with each level of the gem), through the roarer's area increases.

### Infusion — `infusion`
Absorbing your ground with a staff shrinks the patch and accumulates matching infusion. The store holds at most 10 units, more with limit bonuses, and fades 10 s after the last gain. The next eligible manually cast damaging spell consumes the stored infusion once. Its added damage is shared between the cast's projectiles and repeats; ordinary spell damage is not divided. Natural ground expiry grants no infusion. Absorption cannot repeatedly harvest overlapping area or recapture its own spent infusion for a net gain.

### Item affixes — `item-affixes`
Affixes stored on a piece of equipment modify only that item. Crafting bonuses remain when it is traded or its maker changes masteries. Repeated upgrades keep the strongest bonus from each source. A failed crafting roll never removes existing affixes.

### Item quantity — `item-quantity`
Increases the amount of Path of Valheiman loot from kills, including supported Epic Loot drops. It adds up with the bonuses from stars and modifiers. The creature's own drops grow only with its stars. Fractional extra amounts are rolled; this does not use the extra-item cascade or change item rarity.

### Item rarity — `item-rarity`
Raises the rarity of equipment dropped by enemies you kill: more magic, rare and unique items. It adds up with the rarity from the enemy's stars. Chest loot rarity is a separate effect.

### Salvaging items — `item-salvage`
Anyone can dismantle equipment at the station that crafts or repairs it: Alt + right-click the item, or use the Salvage tab. It returns 20% of the recipe materials, upgrades included, and the item is consumed. Each lost unit can come back with a profession's chance: Smith for metal, Tanner for leather and hide, Builder for wood, Runecarver for magic materials.

### Javelin Burst — `javelin-burst`
An attack gem for spears: it throws an ethereal copy of the spear, the real one staying in hand. The copy flies at {gem.tech-javelin-burst.speed} m/s nearly straight over {gem.tech-javelin-burst.range} m, then falls, sticks into the first enemy or surface for {gem.tech-javelin-burst.stick} of the spear's damage, pulses, and {gem.tech-javelin-burst.fuse} s later bursts for {gem.tech-javelin-burst.burst} of the spear's damage within {gem.tech-javelin-burst.radius} m, drawn in the colour of the spear's largest kind of damage. Projectile pierce rows let it pass through that many enemies before it sticks.

### Jewel — `jewel`
An item set into a Jewel Socket of the passive tree. A plain Jewel just adds the stats written on it; rarer ones act on the tree itself - strengthening, reshaping or opening up the passives inside their radius.

### Jump height and distance — `jump`
Holding jump at the start applies the height bonus; a brief press uses normal height. Jump height also contributes to distance, while jump-distance bonuses affect only distance.

### Keystone — `keystone`
A major passive that changes a mechanic and includes a drawback. Final multipliers in that drawback remain separate from increased bonuses.

### Kill — `kill`
An enemy dies to your own damage: your hit, or a tick of your own burning, poison or bleeding - damage over time you dealt kills for you. Every on kill effect counts it: rows of the tree and of items, sigils and the kill triggers of skill gems. A kill by your minions, companion, pets or ballista is yours for experience and loot, but starts none of your on kill effects (nearby kill counts it). A killing blow is narrower.

### Killing blow — `killing-blow`
The hit that kills an enemy. Damage over time never deals a killing blow: a death to a tick of your burning, poison or bleeding is still your kill, but effects of a killing blow do not count it.

### Knives — `knife`
A knife uses knife bonuses. Dagger throw replaces its second attack only when that mastery is active.

### Dagger throw — `knife-throw`
Replaces a one-handed knife's second attack with a throw. It remains a knife attack but uses ranged and throwing bonuses instead of melee bonuses; without weapon return, the knife stays where it lands.

### Knockback — `knockback`
The push delivered by a hit. It does not interrupt attacks by itself; knockdown and nearby pushes require separate effects.

### Knowledge portal — `knowledge-portal`
A gateway into the passive tree. Every knowledge portal counts as a neighbour of every other: once one is taken, any other can be taken with a point of its own, and paths continue from each portal taken.

### Level scaling — `level-scaling`
Every biome has a level, and so does every creature. Experience fades as you outlevel a biome, while enemy difficulty, stars and modifiers follow the biome and the world's difficulty preset.

### Leech — `lifesteal`
Returns a share of the damage you actually took from a creature - after armour and resistances - as health, eitr or rune shield. Every leech line names three things: the resource it fills; a damage type (physical, fire, elemental and the rest; with none it drinks every type); and how the damage was dealt - attacks (weapon blows and shots), spells (every blow of a staff, a sceptre or a spell gem, with all its damage) or damage over time (ailment, bleeding and ground ticks, the damage over time of skills); with neither it drinks any damage. So «+0.5% health leech with physical attack damage» drinks only the physical part of attacks, «+0.5% health leech with spell damage» all the damage of spells and nothing of attacks, «+1% eitr leech with fire damage» the fire of anything. Each hit or tick starts its own leech that restores 2% of the maximum per second until it has given back its share; all leech of one resource together restores at most 20% per second, and a full resource ends its leech; full health ends health leech. Chopping, mining, thorns, echoes and phantom strikes do not leech, nor do the extra blows added beside an attack's own blow (strikes, aftershocks, blade waves).

### Light armour — `light-armour`
Armour and shields whose recipes use hides, leather, bone, feathers, linen thread or jute receives Tanner bonuses. A recipe that also uses metal qualifies for both professions.

### Lightning damage — `lightning-damage`
An elemental damage type whose hits build conductivity on the target and can shock it. A shocked target takes more damage and builds up stagger faster for a few seconds.

### Limit — `limit`
The maximum number of a named effect that can exist at once. A limit bonus that names an effect changes only that effect; a bonus that names none adds to every limited skill and created object and to the Combo, but not to curses: they use only their own curse limit.

### Linen thread — `linen-thread`
Thread spun from flax on the spinning wheel.

### Allied adrenaline — `linked-adrenaline`
Original adrenaline-generating actions of linked allies also grant adrenaline to the bearer. Allies keep their own gain. Transferred gains cannot be forwarded again; their multiplier is separate from other link effects.

### Loaded bolts — `loaded-bolts`
Loaded bolts set how many shots one crossbow reload gives. Flat loaded bolts and additional projectiles add to the base of one bolt; increases and multipliers then apply to the whole sum. They never fire extra bolts per shot.

### Low and full — `low-and-full`
A resource is low below 35% of its own maximum by default, and full at 99% or more. A modifier that sets the low-health threshold makes health count as low at that threshold or below. The same health threshold applies to your own conditions and to effects that check a target’s health.

### Magazine shots — `magazine-position`
The first shot is the first bolt released after a completed reload. Saving that bolt does not renew the first-shot bonus. The last loaded shot is released with one loaded bolt remaining. These properties follow the bolt to impact; a one-bolt magazine has both. A dodge-triggered reload uses the normal reload, including costs, speed and instant-reload chance.

### Runecarver equipment — `magic-equipment`
Staves and other weapons of the elemental or blood magic skills belong to the Runecarver, whatever their ingredients. Other equipment whose recipe uses refined eitr counts as Runecarver equipment alongside the professions of its metal or hide.

### Manual — `manual`
Done by the player's own input: a weapon's swing or shot (manual attack), a spell cast (manual cast), a dodge roll. What an effect sets off is not manual: echoed and triggered spells, phantom strikes, aftershocks, damage over time, thorns, minions and ballistas.

### Map marks — `map-marks`
Sight masteries mark eligible objects within the map reveal radius on the map and minimap. Temporary marks disappear when the object leaves range or is no longer eligible.

### Map reveal — `map-reveal`
The radius around the character in which the map is uncovered while exploring.

### Mass gathering — `mass-pickup`
One interaction gathers matching plants and items nearby, within 8 m at most. Each gathered plant rolls its extra yield separately.

### Mastery — `mastery`
Each reached instance can select one option not already selected from its shared option list. The option grants its effect once; explicitly repeatable options are an exception.

### Energy — `meta-energy`
A meta gem (a trigger of the skill board) fills its energy on its event - each attack that hits, a critical hit, a block, a parry, the kill of a burning or a bleeding enemy, an ignite, a shock or a freeze you apply to an enemy - by its own gain, once per blow (every swing, every turn of a spin or tick of a strike is a blow; a blow striking several enemies at once counts once); increased energy gain rows and its supports raise it. Full, it triggers one spell next to it, in turn, and that spell pays its own eitr cost, changed by the eitr cost rows of triggered skills; with too little eitr nothing fires and the energy waits full. A chance not to spend energy keeps it full after a trigger. The meta gem reserves the eitr costs of the spells next to it. Triggered spells carry the tag Triggered and work with any weapon, taking their own damage types from the weapon whose hit triggered them. Its energy shows as a bar on its board cell and under its status icon. After a trigger it cools down for its cooldown, shortened by cooldown recovery rate; a full gem waits for it. A spell that cannot work now - no corpse or no target for it, or its own buff still on - is passed over: it spends neither the energy nor eitr. A Meta-Spell gem (Smite) has energy of its own, with no cap, and spends it as energy consumed; the meta gems' supports and energy rows reach it.

### Smith equipment — `metal-equipment`
Equipment whose recipe uses metals, metal components, stone, flint or obsidian receives Smith bonuses. Mixed recipes also receive applicable bonuses from the other professions whose materials they use.

### Meta-Spell — `meta-spell`
A tag of skill gems with energy of their own, Smite the first. Its own event (for Smite, each blow or thrown landing of a sceptre) adds its gain of energy, raised by increased energy gain rows and the meta gems' supports; stored energy has no cap. Each trigger fires the skill and consumes the energy in whole steps of the gem's consume step; the rest carries over. What a trigger consumed is its energy consumed, read by rows «per N energy consumed». A chance not to spend energy keeps the consumed energy. No cooldown.

### Strength — `might`
{attr.might} Strength also contributes to the skill multiplier of the weapons it governs.

### Minions — `minions`
Summoned creatures with a limited distance from their owner. Their attacks use minion damage bonuses, independently of pet and general damage bonuses. Summons from a skill gem vanish when the gem leaves the board; those of an item's gem also when the item leaves both your hands and hotbar slots 1-3 - putting the weapon away or taking another one keeps them. Lesser Blood Swarm reserves stamina for each mosquito.

### Missing health — `missing-health`
The difference between maximum and current health. Restoring a share of missing health uses that difference when the hit lands and restores nothing at full health.

### Mistlands — `mistlands`
A late-game biome covered in mist. Its biome level controls experience scaling there.

### Mountains — `mountain`
The mountains biome. Freezing protection is normally required, and its biome level controls experience scaling there.

### Mountain Bell — `mountain-bell`
Tags: skill, construct, area, damage, build-up. A skill gem the unique sceptre Bell Beneath the Mountain grants: it works on the skill board while that sceptre is in your hands. Hold the skill to see the place and the eitr it will reserve, release to call the Bell: it falls from the sky on the ground in front of you, up to 14 m away, and its landing hurts nobody. A bad spot or too little eitr refuses the call and costs nothing. Cooldown 8 s, the same for every sceptre of this character. It stands {bell.now-life} s (base 20), its wave reaches {bell.now-radius} m (base 4), you keep up to {bell.now-limit}: a new Bell at the limit replaces your oldest. Each Bell reserves {bell.now-reserve} eitr ({bell.now-share} of maximum) until it leaves or you die. It stands its whole time whatever you hold: take the sceptre off and strike it with any weapon. Every weapon hit on it, yours or an ally's, shots included, rings it: a wave passes {bell.now-relay} of that hit to each enemy around, damage and every build-up alike. Crit, leech and kills belong to the one who struck; defence, resistances and conditions are the enemy's own. Enemy hits, damage over time and other waves do not ring it. Striking it is not hitting an enemy: the blow itself gives no on-hit reward. Scales with: the gem's level (the share a ring passes on), area of effect (it grows the area, so the radius grows as its square root), effect duration, construct and Bell rows, eitr reservation efficiency; the wave with the damage, build-up and area damage of the one who struck.

### Movement skills — `movement-skills`
Skill gems that move you, all with the tag and chip Movement: range and cooldown rows for movement skills reach every one. Lightning Step, Frost Glide, Ember Rush, Bone Swap and Updraft (like Raven Flight) are spells: they cost eitr ({gem.tech-lightning-step.cost}, {gem.tech-frost-glide.cost}, {gem.tech-ember-rush.cost}, {gem.tech-bone-swap.cost}, {gem.tech-updraft.cost}), and beside a meta gem they are triggered with any weapon - to the aimed point, along the facing, up where you stand, or to the minion nearest the aim. Earth Dive and Grapnel Bolt are attacks and cost stamina. Lightning Step (lightning staves) - a blink to a point in sight within {gem.tech-lightning-step.range} m, striking the enemies at both ends; Frost Glide (frost staves) - a {gem.tech-frost-glide.length} m slide on a strip of ice that chills; Updraft (bows, crossbows) - a gust throws you {gem.tech-updraft.height} m up and you fall slowly to shoot; Ember Rush (torch) - {gem.tech-ember-rush.duration} s of fast running that costs far less stamina, leaving flames; Bone Swap (summoning staves) - you and a minion change places. Earth Dive (two-handed clubs) - you travel underground up to {gem.tech-earth-dive.range} m and burst out; Grapnel Bolt (crossbows) - a bolt on a line pulls you to where it hits, or only strikes an enemy.

### Movement speed — `movement-speed`
Faster running costs more stamina: every 1% of movement speed above normal adds 3.333333% to the stamina spent on running. Run cost reductions work against this extra cost too: at any speed, running can be brought down to 15% of its normal cost, but the faster the build, the more reduction that takes. Running skill and armour slowdowns do not count.

### Murder — `murder`
An aura gem of the ravens: it reserves eitr and spends no raven. Every raven circling above you gives you {gem.aura-murder.armour} armour, {gem.aura-murder.regen} increased eitr regeneration and {gem.aura-murder.run} increased movement speed. The circling ravens eat the corpses within {gem.aura-murder.radius} m of you, one corpse a raven every {gem.aura-murder.every} s: each heals you for {gem.aura-murder.life} of your maximum health, twice as much if it died Pecked, and is consumed - no corpse spell can use it then.

### Nearby chests — `nearby-chests`
Allows supported actions to consume materials from accessible nearby containers. The action determines the search centre and range; containers that cannot be opened are excluded.

### Nearby kill — `nearby-kill`
An enemy dies within 10 m of you, and the kill is yours: your own hit or damage over time, or one of your minions, your companion, your pets or your ballistas. Unlike on kill effects, kills by your creatures count.

### Tanner equipment — `nonmetal-equipment`
Equipment whose recipe uses hides, leather, bone, feathers, linen thread or jute receives Tanner bonuses. Mixed recipes also receive applicable bonuses from the other professions whose materials they use.

### Nourishment — `nourishment`
The health, stamina and eitr granted by food. Cooking bonuses are stored in the finished item and remain after transfer; food duration is separate.

### Oils — `oil`
Adds extra elemental damage to weapon hits for a limited time. A weapon holds one oil at a time; a new oil replaces the previous one. Swords, knives, axes, pickaxes, spears and polearms accept oils; clubs, staves and fists require a mastery, and other weapons, bows and crossbows included, cannot be oiled.

### Oil potency — `oil-strength`
Strengthens the extra elemental damage supplied by an oil. The brewer's bonus is stored in the bottle and then on the oiled weapon, independently of its current owner.

### One-handed weapons — `one-handed`
A weapon that leaves the other hand available for a shield. Unarmed attacks count as one-handed while a shield is equipped. A one-handed weapon held as a pair with a weapon in the other hand counts in melee only as a dual-wield weapon.

### Onslaught — `onslaught`
A temporary buff gained on a successful on-kill roll. It improves attacks, casting, movement and stamina regeneration; Onslaught power strengthens these effects.

### Outgoing damage calculation — `outgoing-damage`
How the damage of one hit is built: base damage, flat damage, conversion and gained-as-extra damage, increased damage, more multipliers, then the critical hit, the target layer and the target's resistances.

### Overflowing chance — `overflow-chance`
A chance that is not capped at 100%. Every full 100% grants one guaranteed extra, and the remainder is the chance of one more: at 150%, one is guaranteed and there is a 50% chance of a second.

### Own — `own`
Identifies the character who made, planted, loaded or started an object or action. Ownership is stored on the relevant object, so owner-specific effects can still apply when another player interacts.

### Own ship — `own-ship`
A ship built by this character. Bonuses near it apply while swimming close to it.

### Parry — `parry`
A block timed just before impact. It uses the shield's parry bonus and can stagger the attacker. Parrying also costs stamina.

### Adrenaline for a parry — `parry-adrenaline`
A successful parry adds to the base game's adrenaline meter. Its limit, decay and full-meter effects follow the equipped items and the game's rules.

### Block and Parry Response — `parry-reply`
Returns part of a blocked or parried hit to its attacker, separately from thorns. Other parry bonuses can empower the next attack or cast, or affect nearby enemies.

### Pecked — `pecked`
The ravens' own ailment. Every raven blow puts a charge on its target, up to 10, for 4 s; the charges show over the enemy as small marks, one per charge; each charge gives raven blows 3% critical strike chance against it. With every charge on, the next raven critical strike takes them all and adds 1 to its critical strike multiplier. Class nodes can make it last longer, let your own hits use and pluck it, carry a pluck to the enemies around the target, and give your hits critical strike chance and multiplier for every charge on the target.

### Bonus from another stat — `per-stat-affix`
A bonus that scales with another stat or resource in whole steps. Incomplete steps grant no additional bonus, except for sources counted in fractions: Rested charges, missing health, adrenaline past full and reserved eitr.

### Pets — `pets`
Tamed creatures that act independently. Their attacks use pet damage bonuses, independently of the owner's general damage bonuses.

### Endless Apparition — `phantom-recursion`
Phantom strikes may trigger phantom strikes. Each successive generation multiplies its trigger chance by the listed factor; the separate global phantom-chance penalty also applies. Each new phantom strike looks for its target within 6 m of the enemy the previous one struck.

### Phantom socket — `phantom-socket`
A socket beyond the item's socket limit, opened by the Glyph of the Void. The glyph opens the first one with a 25% chance; each phantom socket the item already has divides the chance by 3, so the second comes at {=runic.void.chance * 100 / runic.void.falloff}% and the third at {=runic.void.chance * 100 / runic.void.falloff / runic.void.falloff}%. A failed try still spends the glyph. It takes what an ordinary socket takes and stays through punches, reforging and repairs.

### Phantom Strikes — `phantom-strikes`
A melee attack hit can cause a phantom strike against a random nearby enemy, including the original target. Only the weapon's own blow counts: projectiles, spells and area blows such as a sceptre's Smite lightning do not. It deals 24% of the original hit's calculated damage before the target's defences. Damage modifiers are not applied again, and it does not trigger on-hit effects. It rolls its own critical strike with the critical strike chance and damage of the original hit plus those for phantom strikes. It builds up no ailments, and it builds up 50% of the stagger of the original hit, raised by stagger build-up for phantom strikes. Every full 100% chance guarantees one phantom strike; the remainder rolls for one more. Only Endless Apparition allows phantom strikes to trigger further phantom strikes.

### Physical damage — `physical`
Includes slash, pierce and blunt damage. Each type has its own ailment; converted damage keeps growing from the bonuses of its original type as well, while resistances and ailments follow its new type.

### Pickaxes — `pickaxe`
A mining tool that can also attack creatures. Against creatures, its mining damage becomes pierce damage.

### Pickaxe damage — `pickaxe-damage`
Mining damage becomes pierce damage against creatures. Weapon damage bonuses can affect both uses, but bonuses against ore apply only to mining.

### Pickaxe swing speed — `pickaxe-work-speed`
Speeds up pickaxe swings while mining. The work rhythm remains active briefly after hitting ore or stone; any additional condition on the bonus must also be met.

### Pierce damage — `pierce`
A physical damage type that can apply impale. Each impale increases the target's physical damage taken.

### Pitch Grenade — `pitch-grenade`
An attack gem for crossbows: a flask of pitch thrown from the crossbow arm, no bolt spent. Where it lands a tar patch of {gem.tech-pitch-grenade.radius} m lies {gem.tech-pitch-grenade.seconds} s and tars the enemies standing in it (the game's own tar: slower). Fire reaching the patch - a fire hit on someone in it, a fire projectile or blast - ignites it: burning ground for {gem.tech-pitch-grenade.burn} s, fire per second worth {gem.tech-pitch-grenade.share} of the flask's damage.

### Plains — `plains`
The plains biome. Its biome level controls experience scaling there.

### Poison — `poison`
Poison damage can poison by chance (0 at base), and every full 100% of chance adds a certain poison. Each poison deals 15% of the poison damage of its hit per second for 4 s on its own timer; a player keeps up to 3 on a target, the poison limit raises that, and a new one replaces the weakest if stronger. Poison is separate from elemental damage.

### Poison damage — `poison-damage`
A damage type that can poison by chance. It is separate from elemental damage and from poison damage over time.

### Poisoned Ground — `poisoned-ground`
Deals poison damage over time and builds poisoning through its explicit ailment channel. Poison is its own damage type. Identical overlapping ground does not stack.

### Polearms — `polearm`
A polearm has a thrusting attack and a second, sweeping attack. Polearm bonuses apply to both.

### Polevault — `polevault`
An attack gem for polearms: it vaults the bearer to the aimed point within {gem.tech-polevault.range} m and lands with the polearm's whole-circle sweep for {gem.tech-polevault.share} of its damage. A ring flashes on the ground at the touch-down. Range rows lengthen the vault; staggered enemies take more from the landing.

### Ore through portals — `portal-ore`
Allows ore and metal bars, runic ores and their alloys included, through portals after the required boss is defeated. The portal consumes the configured share of transported metal; each metal follows its own progression requirement.

### Potential — `potential`
An item's budget for runic crafting: {potential.max} on every ordinary piece of equipment. Each runic action costs {potential.action} plus the costs of its glyphs (alloys cost no potential); a critical craft costs half. At zero the item still works, but runic crafting is closed. Repairs and workbench upgrades do not restore it. Base jewels have potential too. The property «increased item potential» raises the maximum; the item remembers what it has spent, so a reroll gives potential back only by rolling higher than the value it was spent under.

### Potion Power — `potion-strength`
Strengthens potions made by the alchemist. A bottled creature, such as Rime in a Bottle, instead takes the potion power of the character who releases it: its health, damage and lifetime grow by that share. It does not affect meads or oils.

### Prescience — `prescience`
{attr.prescience} Prescience also contributes to the skill multiplier of the weapons it governs.

### Talent turned off — `prof:off`
Disabled by the server administrator. This talent cannot be selected and grants no effects while disabled.

### Profession progression — `profession-progress`
The craft tree has no fog and no areas to open: the nodes of every profession are visible from the start. A node is taken for a craft point once a road of taken nodes from the centre reaches it; the option of a mastery node costs a second point.

### Profession task — `profession-task`
You always hold two tasks, drawn from any profession you can work at your progress. Each finished task grants +1 craft point, at most two a day; a task finished past the limit counts the next day. The first swap each day is free, later ones cost greydwarf eyes.

### Tanning work — `profession-work-armorer`
Craft, upgrade and salvage Tanner equipment, and spin linen thread. Thread production grants XP to the player who loaded the flax: in full for the first 60 threads an hour, a fifth of it beyond.

### Beekeeping work — `profession-work-beekeeper`
Extract honey from beehives. XP belongs to the player who built the hive; intensive honey collection has diminishing returns.

### Brewing work — `profession-work-brewer`
Collect finished fermentation batches and craft oils. Fermentation XP belongs to the player who started the batch.

### Building work — `profession-work-builder`
Build lasting pieces, repair world damage, dismantle world ruins, and craft or upgrade pure-wood equipment. Rebuilding with recovered materials does not grant building XP again.

### Cooking work — `profession-work-cook`
Prepare food using recipes or collect cooked, unburnt food from a cooking station. Cooking-station XP belongs to the player who added the raw food.

### Delving work — `profession-work-delver`
Delving XP comes from opening world chests for the first time, from picking up items released by dungeon resource pickups and from taking loot out of dungeon chests. Reopening a chest does not grant XP again.

### Farming work — `profession-work-farmer`
Harvest mature crops and seed crops that you planted yourself. Planting alone and harvesting another player’s crops do not grant farming XP.

### Fishing work — `profession-work-fisher`
Fishing work is catching fish with a fishing rod; a fish lying out of the water that was never caught also counts when picked up by hand. Each fish counts once: a caught fish that is dropped and picked up again grants no fishing XP.

### Foraging work — `profession-work-forager`
Foraging work is gathering anything that grows or lies in the wild: berries, mushrooms, thistle and dandelions, as well as branches, stones and flint. Planted crops and pickups inside dungeons do not count as foraging.

### Animal husbandry — `profession-work-herder`
Tame animals, raise their offspring to adulthood, and feed hungry tamed animals. Credit follows the recorded keeper; repeated feeding is limited.

### Hunting work — `profession-work-hunter`
Kill wild boars, deer, necks, wolves, bears, lox, hares, asksvin, hens, seagulls, crows, bats, drakes, voltures, serpents or bonemaws. Other creatures, tamed animals and the guards of a rune monolith do not grant hunting XP.

### Mining work — `profession-work-miner`
Destroy ore or stone mining blocks. Hitting a block without destroying it grants no profession XP.

### Exploration work — `profession-work-pathfinder`
Exploration XP comes from travelling on foot; flying and gliding count as well, swimming does not. Repeated travel through recently visited terrain grants less XP; teleportation and travel as a passenger do not count.

### Shipwright work — `profession-work-shipwright`
Travel at the helm and build ships. Ship construction grants XP only once per current profession stage.

### Smithing work — `profession-work-smith`
Crafting and upgrading Smith equipment, fully repairing broken Smith equipment and smelting metal bars count as Smith work. Smelting XP belongs to the player who loaded the ore; beyond 60 bars an hour each further bar gives a fifth of it.

### Woodcutting work — `profession-work-woodcutter`
Fell trees. Each felled tree grants profession XP once; chopping its fallen logs does not.

### Projectiles — `proj`
An attack travelling through the world before impact. Pierce passes through targets, chain seeks another enemy, and surface bounce reflects the projectile with reduced damage. Increased projectile damage adds to the same sum as every other damage increase. A bow or crossbow shot is two parts: projectile and arrow (or bolt) damage raise only the arrow or bolt; bow, crossbow, shooting weapon and two-handed weapon damage raise only the weapon itself; everything else raises the whole shot. Additional projectiles that are not ethereal each cost as much stamina or eitr as the main one, except on the Stormstaff, which pays once for its whole volley; when there is not enough, an extra one does not fly with it. Additional and ethereal projectiles grant no adrenaline from hits or staggers.

### Projectile bounce — `projectile-bounce`
Reflects a projectile after it hits a surface. Each bounce reduces its subsequent damage; bomb bounce has its own explosion behaviour.

### Projectile pierce — `projectile-pierce`
Allows supported projectiles - crossbow bolts, thrown weapons and projectile skills - to pass through a target and continue travelling. Each available pierce permits another target to be passed through.

### Projectile volleys — `projectile-volleys`
Bows spread additional arrows around the aimed shot. Crossbows convert additional projectiles into loaded shots in their magazine. Pierce, chain and bounce continue each projectile independently; they do not spend another loaded shot. One volley strikes an enemy once: the bursts and areas its projectiles leave hit each enemy once per volley, and a spell's further projectiles fly through an enemy their volley already struck. Arrows, bolts and thrown weapons may all strike one enemy directly. The Shotgun keystone lifts the rule.

### Provocation — `provoke`
Makes an enemy target the provoking character for a limited time after the latest provoking hit. It ends early if that character dies or moves too far away.

### Quake — `quake`
An attack gem for clubs: a ground slam whose aftershock always erupts {gem.tech-quake.delay} s later, {gem.tech-quake.size} times as wide, for {gem.tech-quake.aftershock} of the weapon's damage (the slam itself deals {gem.tech-quake.slam}). Aftershock chance rows overflow into a second aftershock, never more than two. A ring on the ground shows where it comes; allies see it dimmer.

### Item quality — `quality`
An item's upgrade level. Upgrading improves its supported properties and requires the appropriate crafting station level, unless a mastery extends the limit.

### Profession tracking — `quest-follow`
Following a profession shows its tasks on the HUD under its name, with a check box on each. New tasks stay tracked until the profession is unfollowed.

### Rage — `rage`
A resource that only rage gains build. Each point gives 1% more attack damage; spells do not benefit. The base maximum is 30. Gains from dealing hits, taking hits and blocking come at most once every 50% s. After 4 s without gaining rage or taking damage, it drains by 5 per second.

### Rage Whirl — `rage-whirl`
An attack gem for paired or two-handed axes: the weapon's spin spends all rage and leaves a vortex on the spot for 2 s. Every 40% s it strikes every enemy within 3 m (+4% m per rage spent) with the attack's blow plus 4% of the weapon's damage per rage spent. Duration rows over the skill lengthen it, area rows widen it; the strikes are area hits. Without rage it is a plain vortex.

### Rapid Thrusts — `rapid-thrusts`
An attack gem for spears: while held, a series of {gem.tech-rapid-thrusts.count} quick thrusts at ×{gem.tech-rapid-thrusts.speed} speed, each for {gem.tech-rapid-thrusts.share} of the spear's damage and {gem.tech-rapid-thrusts.cost} of its stamina. The last thrust plays at ×{gem.tech-rapid-thrusts.last-speed}, deals {gem.tech-rapid-thrusts.final}, bursts within {gem.tech-rapid-thrusts.burst} m of the target and impales him for sure. Combo limit rows over the skill add thrusts; the blows are channelled. Letting go ends the series.

### Rarity — `rarity`
Items: Common items have no random affixes. Magic items have 1–2 affixes: at most 1 prefix and 1 suffix. Rare items have 3–6 affixes: at most 3 prefixes and 3 suffixes; rare trinkets and jewels have 3–4, at most 2 prefixes and 2 suffixes. Implicit properties do not count towards these limits. Unique and Legendary items have their own properties and rules. Creatures: no stars means Common, 1–2 stars Magic, 3–4 Rare, and 5 or more Unique. Each star grants a modifier and increases health, damage and loot.

### Raven Flight — `raven-flight`
A spell gem for any weapon or bare hands: hold it to aim, let go and your body bursts into a flock of ravens that flies up to {gem.tech-raven-flight.range} m to the aimed point in {gem.tech-raven-flight.time} s; the range grows with raven fly speed. Walls stop the flock; in flight you cannot be targeted or hit, but damage over time keeps ticking. Where you land, every raven circling above you, 10 at most, pecks each enemy within {gem.tech-raven-flight.radius} m for {gem.tech-raven-flight.peck} of the weapon’s whole damage, as physical damage - each peck a raven blow and a Pecked charge; the flight spends no raven. It costs {gem.tech-raven-flight.cost} eitr and {gem.tech-raven-flight.stamina} stamina and rests {gem.tech-raven-flight.rest} s; the gem's level and cooldown recovery of movement skills shorten the rest. Beside a meta gem it is triggered instead - its eitr paid by the trigger, its stamina and rest its own - and flies to the aimed point.

### Ravens — `ravens`
A raven is a projectile and a minion at once: projectile rows and minion rows both raise its damage. Raven fly speed is projectile speed: projectile speed rows make ravens fly faster too. A class node can make Raven fly speed bonuses raise Raven damage as well. Raven’s Shadow and the first equipped raven skill each grant 4 ravens. Additional raven skills share the same flock. +2 ravens for every 1 limit; idle ravens circle above you, a spent raven flies off and returns by its fly speed. Raven blows deal 3% increased damage for every circling raven, up to 30%. Ravens have no health: nothing can kill them. A returning raven flies low, rises near you and hits each enemy in its path once for 50% of its blow. Feather Cloak sends ravens at least 176 m outward. Raven Storm sends them at least {gem.spell-raven-storm.sortie} m. Each raven returns from the point where its projectile finishes flying.

### Ravens' Nest — `ravens-nest`
The ravens' nest is set from its class node: click the node, then click the tree where the nest should stand; until you apply, another click moves it and cancelling drops both. Inside its circle the nodes fall asleep and give nothing, a dark feather over each, and the mastery notables become jewel sockets whose jewels are stronger; unique jewels do not go there. Starts, travel nodes and portals stay as they are. Once applied the nest stays: to move it, give its node back, which cannot be done while jewels sit in its sockets. Both Looking-Glass Vows fit these sockets. The nest increases the effect of their explicit modifiers.

### Raven spells — `raven-spells`
Spell gems of Odin's ravens; their blows are raven blows (Pecked charges, the flock's damage). Muninn's Mark: Muninn sits on an enemy for {gem.spell-muninn-mark.duration} s; it and the enemies within {gem.spell-muninn-mark.radius} m of it are seen - outlined and marked on the map for your group - and your hits against seen enemies have {gem.spell-muninn-mark.crit} increased critical strike chance. Muninn remembers every raven blow on it and at the end gives {gem.spell-muninn-mark.share} of them back as one blow, {gem.spell-muninn-mark.per-charge} more for every Pecked charge on it, and takes the charges. Raven Storm: aimed at an enemy, every raven circling above you pecks it every {gem.spell-raven-storm.every} s for {gem.spell-raven-storm.duration} s, each peck striking the enemies within {gem.spell-raven-storm.radius} m of it too; aimed at the ground, they dive in a stream onto the enemies round the point; held, it is cast again and again. Every peck and dive spends one raven circling above you - it flies off and comes back by its fly speed - so more ravens and a faster flight mean more pecks. Feather Cloak: for {gem.spell-feather-cloak.duration} s a hit that would land on you spends 4 circling ravens instead and misses; there is no limit but the ravens. Raven Storm uses the weapon’s whole damage, dealt as physical damage: split like the weapon’s own physical damage, pierce if it has none. Linked Borrowed supports can add other types. Feather Cloak sends ravens at least 176 m outward. Raven Storm sends them at least {gem.spell-raven-storm.sortie} m.

### Raven's Veil — `ravens-veil`
Raven's Veil is a layer of protection in place of the rune shield: it has no maximum, does not recharge by itself and fades over time. Its affixes are sources that build it (on hit, when hit, on block, on parry, on kill, per second), a threshold below which it does not fade, and retention that makes it fade slower.  <b>How it grows and fades</b> • Per second: (30% × your flat rune shield + 50% × your flat rune shield recharge) × (1 + increased rune shield recharge). • Threshold: 20% of your maximum health for every 100% faster rune shield recharge (a shorter recharge delay counts as that), plus the veil's own threshold rows. Below it the veil does not fade. • Retention: every 1% increased rune shield gives 1 of 1% retention, plus the veil's own retention rows. • Fading: every second the veil loses 40% of the part above the threshold, divided by (1 + 50% × retention). It settles where the fading equals what you gain. • Example: 300 maximum health and 60% faster recharge make the threshold 300 × 20% × 0.6 = {=300 * veil.threshold * 0.6}. With 60% increased rune shield ({=60 * veil.retention-share}% retention) the veil above the threshold fades at a rate of 40% / (1 + 50% × {=0.6 * veil.retention-share}) = {=veil.decay / (1 + veil.retention-soft * 0.6 * veil.retention-share)} of that excess per second, so 100 above the threshold lose a little less than {=100 * veil.decay / (1 + veil.retention-soft * 0.6 * veil.retention-share)} in the first second; the veil under the threshold stays. Enemy hits, blocks and parries grant 2, 150% and 4 Veil respectively per point of flat rune shield. The three share a base cooldown of 1 s, shortened by cooldown recovery speed.

### Recall throw — `recall-throw`
The skill throws the weapon straight, without falling. An axe flies through every enemy until it sticks into what stops it; a club drops off the first enemy it hits and bounces off the ground and walls while it has bounces, every landing a slam. Past 40 m it falls. While it is away, holding block calls it back for 8 eitr a second (channeling): on the way back it hits every enemy it passes again for {=throw.recall.damage * 100}% of the throw's damage. Out of eitr or with block let go it falls where it is; a new press calls it again. A stuck or fallen weapon flies back into your hand by itself when you walk up to it (3 m). It returns into the hand it was thrown from, and its hotbar cell waits for it; its owner sees it through walls with the distance over it.

### Recently — `recent`
An event is recent while it falls within the shared recent-event time window; a bonus with a window of its own shows its seconds in brackets. Each condition tracks its own named event. Enemies that hit the character recently are tracked separately, for 4 s after their hit.

### Recovered Damage — `recovered-damage`
A share of a hit's damage of one type comes back as health over 4 s after the hit. Rows of one type add up, but at most 40% of each type comes back, however many items carry them.

### Reeling speed — `reeling`
The speed of pulling in a hooked fish. Bite chance and fishing stamina costs are separate bonuses.

### Reflected Strikes — `reflected-strikes`
A reflected strike repeats a melee attack hit on the same enemy shortly after it, dealing 60% of the damage a full hit would deal. It is rebuilt from the weapon with every modifier of the player, rolls its own critical strike, builds up ailments and gem energy and triggers on-hit effects. A reflected strike never causes another reflected strike. A reflected spell repeats the whole cast after 30% seconds. Damage of reflected strikes raises only them.

### Refund — `refund`
A chance for the named action to consume nothing. It is rolled once per use of the action - one crafted recipe, one placed piece, one shot, one catch - and a success preserves everything that use would consume; a guaranteed chance always does. A boss altar offering is spared with at most 30% chance.

### Regrowth — `regrowth`
Picked wild plants become gatherable again after a delay. Regrowth speed shortens this delay at their original location.

### Crossbow reload — `reload`
Reload fills the magazine of Crossbows. Additional projectile chance rolls at successful reload completion. Reload speed shortens the reload; crossbow fire rate controls the interval between loaded shots. Cancelling a reload does not grant loaded shots.

### Rending Line — `rending-line`
An attack gem for clubs and pickaxes: the attack sends a ridge of rock {gem.tech-rending-line.length} m along the ground, striking everything on the line once for {gem.tech-rending-line.ridge} of the weapon's damage; where it ends it bursts for {gem.tech-rending-line.burst} within {gem.tech-rending-line.radius} m. A club slams at its feet to start it, a pickaxe keeps its own swing. The ridge stops at a wall or a cliff; range rows lengthen it.

### Repair — `repair`
Repairing restores durability: worn equipment at a station, damaged structures with the hammer. The repair radius is the distance around a repaired structure within which every other damaged structure is repaired at once; each still needs its crafting station nearby.

### Resistances — `resist`
Reduces damage of the matching type, up to the limit of {resist.cap}. Every source adds to one sum per type: the passive tree, gear, shields while blocking and status effects such as meads and forsaken powers, each showing its number on the thing itself. Resistance above the limit does nothing unless a mastery uses it; resistance penetration can lower effective resistance below zero and increase damage taken.

### Resistance penetration — `resistance-penetration`
Ignores part of the target's matching resistance. Resistance curses lower it in the same sum; an immune target stays immune to them. Effective resistance can fall below zero, increasing the damage of that type.

### Resonating Shield — `resonating-shield`
An attack gem for shields: while held, the shield blocks and rings every 50% s - a pulse of blunt damage equal to 25% of block power, with ×150% stagger build-up and block power ×1 knockback, to every enemy within 3 m, for 4 stamina a pulse. Area and knockback rows over the skill, the gem's own among them, widen the circle and strengthen the push. The block stays up; the pulses are channelled.

### Rested — `rested`
Resting grants a timed buff whose duration and charges depend on comfort. Tree bonuses can scale with these charges; Rested power strengthens those per-charge bonuses and the regeneration bonus of the buff itself. Rested cannot be gained or renewed inside the Halls of Oaths.

### Bounce — `ricochet`
A projectile bounces off the ground and walls and keeps flying instead of stopping. Each bounce allows one more.

### Rock Spikes — `rock-spikes`
An attack gem for pickaxes: the pickaxe mines as before; a blow at a creature or at open ground also drives a line of 4 stone spikes forward, 150% m apart, and one spike more with the gem's own limit row. A rising spike strikes enemies within 1.1 m of it for 50% of the blow; the spikes are constructs standing 5 s as obstacles, and a pickaxe blow on one shatters it for 80% of the blow to enemies within 2.5 m, wider with area rows over the skill. Blows at rock, ore, trees or buildings raise nothing.

### Rune crafting — `rune-crafting`
Using a rune on an item: right-click the rune, then left-click the item. Runes add, remove or reroll an item's properties; each property rolls a tier and a value inside that tier.

### Rune monolith — `rune-monolith`
A runic stone that guards a zone of its biome. Its zone can be sensed from a distance before it is reached.

### Runic Anvil — `runic-anvil`
A crafting station for alloys and glyphs. Its stock keeps one slot per kind with no limit; upgrades open up to three shared slots, and a Runecarver adds one more of their own. Forging makes the item rare with three prefixes and three suffixes (two and two on trinkets and jewels); alloys make the properties of their theme more likely.

### Running — `running`
Ground movement while sprinting. Running speed and its stamina cost are separate bonuses, but movement speed above normal raises the cost of running; equipment movement penalties can affect both.

### Sailing — `sailing`
Controls a ship's speed and handling while steering. The helmsman's own bonuses count up to +40% ship speed and +60% handling. It does not affect the character's swimming speed.

### Salvage — `salvage`
Dismantling a structure returns the materials actually paid for it after construction discounts. A structure placed for free by a Refund or material-saving chance returns nothing, and no bonus returns more than was paid.

### Saving materials — `save-materials`
A chance for the named action to complete without consuming its materials. Recipe-level saving preserves the whole recipe, while per-unit conservation rolls separately for each consumed unit.

### Scatter Bolt — `scatter-bolt`
An attack gem for crossbows: the bolt flies on and {gem.tech-scatter-bolt.fragments} ethereal fragments burst from the muzzle in a {gem.tech-scatter-bolt.cone} degree cone, nearly straight over {gem.tech-scatter-bolt.range} m, then falling. A fragment loses damage with distance, down to {gem.tech-scatter-bolt.far} at the end of its flight; within {gem.tech-scatter-bolt.near} m it builds more stagger. The real bolt keeps its full damage. Each shot costs {gem.tech-scatter-bolt.stamina} stamina.

### Second attack — `secondary`
A weapon's own second move - a spear's throw, an atgeir's sweep, a knife's lunge. It is part of the weapon, not a kind of bonus: nothing raises second attacks apart from the weapon's other attacks. A thrown weapon keeps this attack until impact.

### Seed — `seed`
What a crop or sapling is planted from. Placing a plant consumes its seed unless it is saved.

### Ailments on Yourself — `self-ailment`
Shortens burning, poison, chill and shock received by the character. The minimum-duration limit still applies.

### Combo — `series`
A weapon attack that hits an enemy adds one hit to the Combo, regardless of target count. Combo hits empower later attacks up to the limit; a pause, stagger or spell cast ends the Combo, while a miss leaves it unchanged.

### Shared map — `shared-map`
Automatically exchanges explored areas and map pins with nearby mod users. Only one participant needs the mastery; repeated exchanges have a cooldown.

### Rune shield — `shield`
A protective layer in front of health: it takes only the damage left after every reduction (resistances, block, armour and the rest). Spirit and poison damage bypass it. After a pause without damage, the shield recharges; recharge delay and regeneration control this recovery. A hit you evade interrupts the recharge the same way taking damage does. Magic shields provide innate rune shield and increased recharge rate.

### Shield Wall — `shield-wall`
An attack gem for shields: it slams the shield into the ground, and an arc of 5 earth segments, one more with the gem's own limit row, rises 2 m in front, 6 m wide and 2 m tall, standing 6 s. The segments are constructs: enemies and projectiles are stopped by them and wear them down; their durability is the shield's block power ×1, more with durability and maximum health rows over the skill. A segment broken or crumbled bursts for blunt damage equal to 50% of block power to enemies within 2.5 m.

### Shock — `shock`
Every lightning hit leaves a layer of conductivity on the target for 8 s, and each hit shocks with a chance equal to all layers, up to 100%. A shocked target takes 20% more damage from every source and builds up stagger faster for 3 s; shock effect raises this, up to 50%. Only the strongest shock on a target acts, and it deals no damage itself.

### Shocked Ground — `shocked-ground`
Deals lightning damage over time and builds shock. Shock strength uses the source potency, independent of tick frequency. Identical overlapping ground does not stack.

### Sigil Stages — `sigil-stages`
A sigil made of an essence has that essence's stage: a Raging essence makes a Raging sigil. The stage sets the strength of the sigil's lines: Faded 30%, Smouldering 45%, Raging 65%, Undying 1 of the full numbers. A divine socket adds its 50% on top. A sigil set into an item before the stages keeps its numbers; a sigil still lying as an item is the lowest stage of its essence. A sigil keeps the lines it was set with: when a sigil's lines change, the sigils already in items keep the old ones and a new setting takes the new. Boss sigils carry lines of their boss's own theme, never the elemental sigils' resistances, maximum resistances, increased damage of an element or ailment build-up. A boss sigil's line that matches a boss essence's property scales with the item as that essence does: a two-handed weapon gives it more, a one-handed weapon or a buckler less. An enchantment is the cheapest, a sigil stronger, an essence the strongest of the same property at the same stage.

### Skill — `skill`
A skill here is an ability with a cooldown: a passive from the tree or an item that fires by itself when its trigger comes, or a skill gem set off by a meta gem, then waits out its cooldown; cooldown recovery rate shortens that wait. Valheim's own skills (swords, running and the rest) are another thing: their growth goes into tree experience, and governing attributes set weapon damage through the skill multiplier.

### Skill buttons — `skill-buttons`
Three rows of skill buttons stand above the skill board, one for each hotbar slot 1-3: the weapon lying in slot 1 uses the first row, slot 2 the second, slot 3 the third - three weapons, each with its own skills. A shield takes a row too, as does any other thing an active skill uses: its row works while it is in your hands and no weapon of slots 1-3 is beside it. A skill uses whatever in your hands it needs - a shield skill works in a sword's row while the shield is in the other hand, unless it wants no weapon beside the shield (Shield Throw); a second shield is never another weapon. With a shield in each hand, the left one's row leads. A row holds three buttons: the left, middle and right mouse buttons (LMB, MMB, RMB). Only the row of the weapon in hand works, and it is lit; with a weapon from another slot or the bag, or with bare hands, every button does the weapon's own action. A left click on a row's weapon takes it in hand. Any active skill - an attack skill, a spell cast by hand, a movement, a shield skill - goes on any of them: left-click a button cell and choose the skill in the list of the board's active skills, or drag its gem onto the cell; a right click on the cell takes the skill off. The button then uses that skill and nothing else: a skill on the right mouse button takes the place of the block. An active skill on no button does nothing; its gem still stands on the board with its supports. A button whose gem left the board waits for it to come back. A skill works only with the weapons it requires: with a weapon that does not fit it in hand, the button does the weapon's own action, and its cell shows a red mark - so does the corner of that weapon's hotbar cell. A button with no skill does the weapon's own action. The round «i» in a button's corner opens its skill stats beside the board: every number of its skill - or, on an empty LMB or MMB, of the weapon's own attack - with the weapon of its row: the weapon's base damage, flat and increased bonuses, the linked supports, even while another weapon or none is in hand. The hotbar holds no skills. A weapon with a built-in skill gem (a staff's spell) puts it on its row's LMB the first time you take that very item in hand from hotbar slots 1-3 - a new Fireball staff casts Fireball on LMB at once. It happens once per item: change that LMB by hand and taking the staff again changes nothing. The checkbox under the rows switches this off; then no weapon ever changes a button.

### Skill multiplier — `skill-factor`
A random damage multiplier whose midpoint depends on the weapon's governing attributes. Weapons with two governing attributes use their average; vanilla weapon skills do not raise this multiplier.

### Action speed — `skill-speed`
Action speed speeds up everything you do: attacks, spell casting, bow draws and crossbow reloads, walking and running, dodge rolls (a roll plays at most 60% faster) and swimming. An increase to action speed joins the own increases of each of these speeds in one sum, and a multiplier of action speed multiplies each of them. Bonuses that specify a weapon or action only apply in that context. Chill lowers action speed.

### Slam — `slam`
An area attack against the ground. 50% of its slashing and piercing damage is dealt as blunt instead, and the rest of it is lost; blunt, elemental and all other damage is dealt in full. Sledges’ ground attacks and second attacks turned into slams gain slam bonuses and aftershocks, are not strikes and never split damage between targets.

### Slash damage — `slash`
A physical damage type that can inflict bleeding by chance. Bleeding needs both slash damage and a bleeding chance; there is no base chance.

### Sliding — `slide`
Crouching while moving downhill turns into a faster, steerable slide. With the momentum slide mastery, crouching at sprint speed or right after landing a jump also starts a slide on level ground, where it loses speed. Sliding spends stamina as sneaking does.

### Minor tailwind — `small-tailwind`
Periodically rolls the helmsman's chance to give their ship favourable wind. A success refreshes the effect; changing helmsman ends it without changing the world's wind.

### Smelting — `smelt`
Turns ore into metal bars in a smelter. Kilns instead turn wood into coal; input materials and fuel are consumed as the machine works.

### Smite — `smite`
The sceptre's spell: a skill gem every sceptre grants («Grants skill»). On the skill board it works for the sceptre in hand or thrown that casts it: each sceptre casts its own Smite, or another free one while its own is not on the board, and only that gem gathers energy from its blows; other Smite gems stay dimmed. Two sceptres in your hands are two Smites, each fed by its own sceptre's blows. Each blow of the sceptre and each landing of a thrown sceptre casts Smite, a strike: yellow lightning at the enemy hit, or ahead, dealing the sceptre's elemental damage - fire, frost, lightning, poison and spirit - around the point as a spell; each additional strike calls one more bolt onto another enemy nearby. It is a Meta-Spell: each cast first adds {gem.granted-smite.gain} energy, then consumes it in whole steps of {gem.granted-smite.step}, and its own row gives +1 additional strike per {gem.granted-smite.step} energy consumed. Each trigger pays the gem's eitr once, shared by all its strikes; without enough eitr the blow is the plain blunt blow, with no bolt and no energy. Eitr and the gem's energy are separate. The gem's level, its supports and spell gem rows change it. Without the gem the sceptre strikes with its blunt damage alone and costs no eitr.

### Smith equipment — `smith-equipment`
Equipment whose recipe uses metals, metal components, stone, flint or obsidian receives Smith bonuses. Mixed recipes also receive applicable bonuses from the other professions whose materials they use.

### Sockets — `sockets`
Up to three sockets hold sigils; a corrupted implicit can add a fourth, and phantom sockets lie beyond the limit. Runic punches change the count by +1 (35%) or -1 (65%), within 0–3; Runecarver bonuses apply. Divine and corrupted punches recolour 1 to all ordinary sockets at random. No punch can be used while sigils sit in ordinary sockets. Divine sockets strengthen sigils by 50%. The count can fall to zero. A changed socket displays a floating +1 or −1. Weapons, armour and shields take sockets; jewellery, quivers and utility items do not.

### Spears — `spear`
A spear is a weapon whose second attack is a throw. The thrown spear can be picked up or recalled by weapon return.

### Spell Echo — `spell-echo`
A staff cast that consumed infusion is repeated in full after its repeat delay, using the same spell, weapon and modifiers, including additional projectiles. Only casts that launch projectiles are repeated. The echo does not pay the cast cost again, shares the infusion's added damage with the cast and cannot echo itself.

### Spell gems — `spell-gems`
A spell gem works on the skill board in two ways. With no meta gem next to it, it is cast by hand from a skill button: with any staff or sceptre in hand, whatever its element, or a weapon of its own tools named in its tooltip (Blade Vortex with any weapon with physical damage, Magma Strike with clubs). A spell with no damage types of its own - a buff, a ward, a heal, a call - is cast with any weapon or bare hands. A staff or sceptre without the spell's damage types casts it all the same, with none of their damage: Fireball from a frost staff is still a fireball, its fire and blunt off that staff. Another tool offers a spell that takes its damage from the weapon only when it has some of its damage types. A spell on no skill button is not cast by hand. The spell takes only its own damage types from the weapon in hand. Next to a meta gem it is triggered instead, with any weapon. Its critical hit chance comes from that weapon: the weapon or staff that casts it, or the weapon whose hit triggered it. Either way it costs its eitr each time; supports that raise costs raise it too. Cast from a skill button it costs stamina as well: 50% of the stamina of an attack of the weapon that casts it (a staff: its melee swing; bare hands: an unarmed blow), lowered by stamina cost rows for casts, spells and that weapon. A triggered spell costs no stamina. Without enough stamina the cast does not start. Every skill gem's cost - a spell's eitr, an attack's stamina - grows by {gem.cost.per-level} of itself for each level it works at above the first, bonus levels included. Its own affixes touch it alone and grow with its level. Beams - Echoing Shaft, Spirit Lance, Bond Beam - are links, not projectiles: link range and link aim area reach them, projectile bonuses do not. Areas a spell leaves - molten ground, a mire, a flame wall, a sphere, a trail of flames - do not stack: an enemy inside several of the same spell takes only the strongest one's tick, once per its interval; areas of different spells each hit.

### Spells — `spells`
Staff spells and sceptre Smites use spell bonuses instead of melee or ranged bonuses; a sceptre swing itself is melee, and so is a staff swing. Casting ends the Combo and does not receive running-blow bonuses.

### Intelligence — `spirit`
{attr.spirit} Intelligence also contributes to the skill multiplier of the weapons it governs.

### Spirit damage — `spirit-damage`
A damage type separate from physical and elemental damage. It does not fill an ailment gauge and bypasses rune shield to damage health. No creature resists it: the game's immunities to spirit are gone, and the undead, ghosts and the charred still take extra.

### Spore — `spore`
A spore grows in combat where your hit touches the ground, a wall, a tree or another obstacle. It weakly poisons enemies nearby. Destroyed, or at the end of its lifetime, it bursts and spreads its poison and every ailment on it to enemies around.

### Spore Arrow — `spore-arrow`
An attack gem for bows: a quick shot at {gem.tech-spore-arrow.draw} draw. Where the arrow lands {gem.tech-spore-arrow.pods} spore pods scatter and stand {gem.tech-spore-arrow.life} s; a pod bursts when an enemy comes within {gem.tech-spore-arrow.trigger} m, dealing {gem.tech-spore-arrow.pod} of the arrow's damage as the arrow's kinds of damage to enemies within {gem.tech-spore-arrow.radius} m. A plain bow deals plain damage: the poison comes from the arrow.

### Running blow — `sprint-attack`
Requires running on the ground at speed for a moment just before the attack starts; walking or pushing against an obstacle does not count. The released weapon attack retains the condition through impact; spells and indirect damage do not qualify.

### Stacks — `stacks`
Separate applications of an effect that contribute individually up to its limit. They are distinct from progress in a gauge.

### Staves — `staff`
A magic weapon that spends eitr. Staff bonuses apply to all staves; school-specific bonuses apply only to the matching magic school.

### Staff spells — `staff-spells`
A staff's spell gem - the staff's own «Grants skill» - is a spell put on a skill button: the button casts it with any staff or sceptre in hand - the gem's staff's own cast, its clip, projectile and sounds, with the damage of the weapon in hand - whether that weapon's own gem is on the board or not; any number of staff spell gems may stand on the board. The spell takes only its own damage types from the staff (Fireball fire and blunt, Rime Volley frost and pierce) and leaves the staff's other types out; it takes spell bonuses, the gem's own affixes, its supports and its level. A ward, a call or a beam grows with the level instead of hitting harder. What a spell lays on you ends when its gem leaves the board; a ward or a buff (Blood Ward's ward) lasts its time whatever is in your hand, while a damaging spell's (Frost Orbs' sphere, whose orbs also seek the enemies near you by themselves) also ends when the staff leaves your hand. A staff with no spell on the button pressed swings in melee. Beside a meta gem the gem is triggered instead, with any weapon, while its staff is in your hotbar: a damaging spell takes its own damage types from the weapon whose hit triggered it and waits when that weapon has none of them; the meta gem reserves the staff's cast eitr; a ward it casts lasts its time.

### Staff swing — `staff-swing`
A staff swung in melee - on its own when its spell is not working, or by a melee attack gem such as Cyclone or Ground Strike - sweeps with both hands instead of casting. The plain swing deals 1 of the staff's own damage, every type it has; an attack gem deals its own share of it. It costs stamina, not eitr, its hits raise the staff's magic skill, and it takes melee and staff bonuses, not spell bonuses. Nothing of the spell comes with it: no projectile, summon, ward or shield. An imported caster weapon uses a melee animation for its own grip while its granted main attack gem is inactive.

### Stagger — `stagger`
Reaching the stagger threshold briefly interrupts the target. Stagger build-up increases progress from hits; general ailment build-up does not affect it.

### Stagger power — `stagger-power`
The amount a hit contributes to the target's stagger gauge. A full gauge staggers the target; a staggered enemy takes {staggered.bonus} increased damage even without a bonus of the hit's own, and bonuses against staggered targets add to it.

### Stagger resistance — `stagger-res`
Reduces incoming stagger build-up from hits and blocks, by 85% at most. Maximum health, together with 1 of maximum rune shield, determines how much build-up is required to stagger the character.

### Stamina — `stamina`
The resource spent on movement, attacks, blocking and tool work. Food raises its maximum.{attr.finesse.if} Dexterity speeds up its regeneration.{attr.end}

### Stealth — `stealth`
Reduces how readily enemies notice a sneaking character. It applies only while crouching.

### Steel Splinters — `steel-splinters`
An attack gem for one-handed swords: a thrust sends 3 steel splinters from the point in a fan of ±12° - steel projectiles at 35 m/s at the crosshair, nearly straight over 15 m, then falling. A splinter that hits an impaled enemy consumes one impale and deals 50% more damage. Each splinter is a projectile hit at the skill's share of the sword's damage.

### Stone — `stone`
Stone and flint gathered from the ground and broken from rocks, and other quarried stone: obsidian, grausten, black marble, chitin and ice. Weight bonuses for ore and bars can include it.

### Storm Flurry — `storm-flurry`
An attack gem for fists: the punches stay as they are, and every 4th punch - one punch sooner with the gem's own «hits between called strikes» row - calls a storm bolt from the sky onto the enemy it struck - a strike for 80% of the punch's damage to every enemy within 2 m, widened by area increases. With nobody struck the bolt falls on the nearest enemy ahead, else on the ground. The punches counted toward the next bolt stand on the status strip; a short rest from punching loses the count. Each additional strike calls one more bolt onto another enemy nearby.

### Strike — `strike`
One strike is one hit on one target. A vertical melee weapon swing, first or second, is a strike; horizontal swings and slams are not. A strike skill - Smite, Storm Flurry's bolt - makes its own strike and, for every additional strike and strike target of the caster (its own rows among them), one more on another enemy nearby. Strike bonuses, strike copies and Critical Echo apply to these hits.

### Forced stagger — `stun-chance`
A successful roll forces the hit to stagger its target. This is separate from filling the stagger gauge; lightning hits can have an additional stagger chance.

### Swimming — `swimming`
Movement through water without a ship. Swim speed and swimming stamina costs are separate from sailing bonuses.

### Swords — `sword`
A sword uses sword bonuses and its supported grip category. Weapon damage types are determined by the equipped sword.

### Taming — `taming`
Gradually makes a wild creature tame while it is calm, fed and near a player. Eligible tamed creatures can breed while well-fed. Taming speed uses the highest bonus among the players standing near the creature, up to +300%; fed time and breeding chance use the tamer's bonuses, up to +200% each.

### Tanner equipment — `tanner-equipment`
Equipment whose recipe uses hides, leather, bone, feathers, linen thread or jute receives Tanner bonuses; bows, crossbows and the club always count as Tanner equipment, whatever they are made of. Mixed recipes also receive applicable bonuses from the other professions whose materials they use.

### Nearby and distant enemies — `target-distance`
Nearby and distant refer to distance from the attack's origin when it hits. Projectiles retain their launch origin through chains and bounces.

### Thorns — `thorns`
Automatically deals retaliatory pierce damage to a hostile attacker, in full within 3 m and fading to nothing at 8 m. Added damage types can build their matching ailments.

### Ammunition — `thrown-ammo`
Bombs or any thrown ammunition, including thrown meads

### Returning throw — `thrown-return`
Recalls a thrown weapon after a hit or at maximum range; a killing blow is not required, and the older return-on-kill bonus works the same way. The returning weapon can hit enemies with reduced damage, and its inventory slot remains reserved until it returns.

### Thunder Thrust — `thunder-thrust`
An attack gem for polearms: the thrusts stay the weapon's own, and the last thrust of the combo bursts from the tip in an instant cone {gem.tech-thunder-thrust.length} m long and {gem.tech-thunder-thrust.angle} degrees wide along the ground, striking everything in it at once for {gem.tech-thunder-thrust.burst} of the weapon's damage, in the colour of its largest kind of damage. Not a projectile: nothing flies.

### Tool splash — `tool-splash`
Spreads part of a tool hit to nearby resource targets. These secondary hits do not roll their own extra yield or add Combo hits.

### Tool tier — `tool-tier`
Determines which resources a tool is allowed to damage. More damage alone does not let a tool work on resources above its tier.

### Torch — `torch`
A light source that can also attack. Durability acts as fuel; torch bonuses can improve its light and fuel use, while club bonuses require a separate mastery.

### Torch Breath — `torch-breath`
An attack gem for torches: while held, the torch blows a 5 m cone of fire (35°) from its tip; every 25% s each enemy in it takes the torch's blow at the skill's share of its damage. It costs the torch's attack stamina every second (×1) and 4 durability of the torch a second. The blows are channelled.

### Travel node — `travel`
A road node with a choice of {attr.might.nom}, {attr.finesse.nom} or {attr.spirit.nom}.

### Triggered skills — `triggered-skills`
A spell a meta gem casts when its energy fills, not one cast by hand: it works with any weapon and pays its own eitr cost. Its blows and its costs carry the tag Triggered, so rows «with triggered skills» - from the tree or supports - reach such spells alone. Cooldown recovery rate rows for triggered skills shorten the meta gem's cooldown.

### Trinket auras — `trinket-auras`
With «Trinkets become auras», activated trinket effects and activation affixes also affect allies within 6 m for their duration. Repeated aura delivery does not repeat instant effects. Auras do not reserve eitr.

### Trinkets — `trinkets`
Trinkets activate together when adrenaline reaches the sum of their individual requirements. Trinket potency scales their native numeric benefits and activation affixes. The bearer-only penalty does not weaken allied aura delivery. Additional projectiles and ethereal projectiles do not generate adrenaline. Specialised trinket bases can roll affixes for their profile.

### Two-handed weapons — `two-handed`
A single weapon that occupies both hands. It cannot be used with a shield and is separate from dual-wield weapons. Bows and crossbows count as two-handed weapons; staves do not. Heavy Grip lets a two-handed weapon be held in one hand beside a shield, a torch or, with Free Pair, another weapon; held as a pair it counts in melee only as dual-wield.

### Unarmed — `unarmed`
Unarmed attacks use empty hands, without a fist weapon. They also count as fists; without a shield they count as dual-wield, and with a shield as one-handed.

### Undead — `undead`
The undead creature category. Category-specific bonuses apply only to creatures classified as undead; damage resistances remain creature-specific.

### Unusual ore — `unusual-ore`
Each unit of ordinary copper, tin, scrap or silver mined may come with one unusual ore of the same metal beside it, at a small chance. The unusual ore smelts into a themed alloy for the Runic Anvil.

### Utility items — `utility-items`
Utility items - the Wishbone, the Wisplight, the Dvergr lanterns and the other utility-slot items that are not belts, rings or quivers - have no rarity: they roll no properties and take no sockets or quality bonuses. A utility item that rolled properties before this rule keeps them and its rarity.

### Raven's Veil instead of rune shield — `veil-conversions`
Your rune shield modifiers count as these: • for every 1 flat rune shield: +75% Raven's Veil on hit, +2 when hit, +150% on block, +4 on parry, +150% on kill and +30% per second • rune shield regeneration: Raven's Veil per second, 50% of it • increased rune shield: Raven's Veil retention, 1 of it • faster rune shield recharge: Raven's Veil threshold, 20% of maximum health per 100%. Enemy hits, blocks and parries grant 2, 150% and 4 Veil respectively per point of flat rune shield. The three share a base cooldown of 1 s, shortened by cooldown recovery speed.

### Viper Fang — `viper-fang`
An attack gem for knives: the knife keeps its three stabs at the skill's share of the knife's damage; the third - the last blow of the chain - is the fang: it plays at ×85% pace, the skill's own rows build far more poison on it, and its venom splashes on the enemy it strikes.

### Wall rebound — `wall-rebound`
Pressing jump near a wall while airborne launches the character away from it. It spends normal jump stamina and has a separate use from double jump.

### War Banner — `war-banner`
An attack gem for sceptres: hits with the sceptre fill valour, up to {gem.tech-war-banner.max}. The skill plants a war banner for {gem.tech-war-banner.seconds} s: allies within {gem.tech-war-banner.radius} m of the banner have {gem.tech-war-banner.per} increased attack damage for every point of valour spent. A new banner takes the old one down.

### Wave — `wave`
An attack with a sword, a polearm (an atgeir or a spear's thrust, not its throw) or a knife may release a wave: the chance is rolled once per attack, hit or miss, and 100% is the most it can be. The wave flies 10 m ahead at 20 m/s, passes through every enemy in its way and strikes each one once for 40% of the attack's damage, all of it as the attack's largest damage type. A knife's wave is smaller, a two-handed sword's and an atgeir's larger. Wave damage, wave area and wave projectile speed rows change it. A wave makes no strikes, phantom strikes, on-hit effects or further waves; channelled spins and slams release none.

### Weak spot — `weak-spot`
A pickaxe hit reveals a shrinking weak spot on visible ore. Hitting it before it closes deals increased mining damage; bonuses can improve its size, lifetime and count.

### Carry weight — `weight`
The maximum weight a character can carry without becoming overloaded. Overload prevents running and jumping.

### Wet — `wet`
A status caused by rain or water that affects regeneration and cold protection. It also shortens burning; bonuses involving Wet apply only while that condition is met.

### Pure-wood equipment — `wood-equipment`
Equipment whose recipe contains only wood, or wood with materials of no other profession, receives applicable Builder bonuses; the club is Tanner equipment instead. Crafting and upgrading it count as Builder work.

### Experience — `xp`
Character experience comes from combat only and advances the main passive tree; peaceful work gives craft experience to the crafting tree instead. Death can remove current-level character experience without removing allocated points. The Blight Mist's own creatures give only 2% of their usual experience.

