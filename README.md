# Heroes Rogue Continued
A fan-made continuation of [Heroes Rogue](https://github.com/sobbyellow/heroesrogue), the singleplayer rogue-like mod for Heroes of the Storm by [sobbyellow](https://github.com/sobbyellow).

<img width="1919" height="1080" alt="heroesrogue" src="https://github.com/user-attachments/assets/25dcc8fc-9d86-49cf-ac81-ccc224881242" />

## **About this project**

This is a fan project. I loved Heroes Rogue and wanted to contribute to it, so I started building new boons for the heroes I enjoy playing. All credit for the original mod goes to sobbyellow: this fork adds content on top of it. If you haven't tried the [original](https://github.com/sobbyellow/heroesrogue), go and play it!

This version is based on **Heroes Rogue v0.17.2**. The new content is still being tested and balanced, so expect some rough edges.

**Jump to:** [How to Play](#how-to-play) · [What's new](#whats-new) · [Patch notes](#patch-notes) · [How the mod works](#info) · [Credits](#credits)

## **How to Play**

- On this page, press the green **Code** button, then **Download ZIP**.

- Open the zip file, go into the `heroesrogue-continued-master` folder, and extract the `maps` and `mods` folders into your Heroes of the Storm installation path (e.g. C:/Program Files (x86)/Heroes of the Storm). They should be in the same location as the Heroes of the Storm executable. If you already have Heroes Rogue installed, let them replace the existing files.

- Start the game, open the menu in the bottom right (cog icon), press Challenges, and then press Play.

## **How to Uninstall**

- Remove the maps and mods folder in order to access regular try mode.

# **What's new**

- **7 new Golden Heroes:** Arthas, Deathwing, Jaina, Kael'thas, Murky, Orphea and Xal'atath.
- **21 new Starter Boons:** 3 per hero, each one a different way to play them.
- **106 new boons and 21 new curses** that build on those Starters.
- **New resource bars** for Arthas (Hunger), Murky (Goo) and Xal'atath (Insanity).
- **A new Uther talent:** Swift Light.
- **Room for more heroes:** hero-specific boons are now loaded only for the hero you play.

| Hero | Starter Boons |
| --- | --- |
| **Arthas** | **Soul Reaper:** build Hunger on enemy Heroes and hit harder<br>**Lord of the Scourge:** raise the dead as an army of Ghouls<br>**Silver Hand:** become a Holy paladin, with four new spells |
| **Deathwing** | **Wrath of Neltharion:** steer your breath and burn the ground<br>**Fiery Grip:** grab enemies in your jaws, then throw or devour them<br>**The Shattering:** Cataclysm every 15 seconds |
| **Jaina** | **Frost Volley:** Frostbolt fires a fan of piercing bolts<br>**Frost Nova:** Cone of Cold in every direction, and Shields<br>**Eternal Winter:** a bigger, longer Blizzard that Roots |
| **Kael'thas** | **Verdant Magister:** stronger Verdant Spheres<br>**Sun King's Wrath:** faster Flamestrikes that explode twice<br>**Wildfire:** Living Bombs that spread to everything |
| **Murky** | **Living Slime:** collect Goo to grow and absorb damage<br>**Puffer Fission:** split your Pufferfish with Slime<br>**Spawning Season:** Eggs that hatch lane-pushing Murklings |
| **Orphea** | **Danse Macabre:** Shadow Waltz off any enemy, with an echo<br>**Abyssal Beast:** a melee brawler built around Chomp<br>**Herald of Dread:** Dread that keeps erupting |
| **Xal'atath** | **Voidform:** fill your Insanity and erupt with power<br>**The All-Devouring:** a permanent Dark Heart that grows as it feeds<br>**Herald of the Black Empire:** a lasting army of Void Minions |

# **Patch notes**

Boons under a Starter only show up once you have that Starter. "Per stack" boons can be taken several times. Most Starters also have a repeatable Quest that keeps part of its progress when you win a game.

## Arthas
### Soul Reaper (Starter)
- Gain Frost Presence, Frost Strike and Frostmourne Feeds.
- **Hunger** (5 pips under your Mana bar): each enemy Hero hit by Howling Blast gives 1 tick, up to 5. Each tick gives +5% damage and +1 Quest stack per Frostmourne Hungers strike.
- After 10 seconds without Frostmourne Hungers, you lose 1 tick every 3 seconds.
- Basic Attacks against Heroes reduce Frostmourne Hungers' cooldown by 0.5 seconds.
- **Quest:** keep 25% of Frostmourne Hungers' Quest progress after a win.

| Boon | Rarity | Effect |
| --- | --- | --- |
| Razorice | Common | +15% Frostmourne Hungers damage per stack |
| Winter's Reach | Uncommon | +15% Howling Blast radius per stack (max 2) |
| Death's Reach | Rare | A primed Frostmourne Hungers lunges to the nearest enemy within 8 that Howling Blast hit in the last 3 seconds |
| Obliterate | Epic | Frostmourne Hungers strikes again for 50% damage |
| Fury of Frostmourne | Legendary | Every 4th Frostmourne Hungers hits all enemies around the target and releases a Howling Blast around you |
| Unquenched | Curse | Frostmourne Hungers used with no Hunger has +4 seconds cooldown |

### Lord of the Scourge (Starter)
- Gain Immortal Coil, Deathlord and Gorefiend's Grasp.
- Enemies that die within 8 of you rise as Ghouls, with no limit. Bosses and Structures can't rise. Ghouls push the nearest lane and decay over 31 seconds.
- Frostmourne Hungers raises 2 Ghouls when it strikes a Hero or boss.
- Death Coil drags its main target to your feet, and launches 2 extra coils at nearby enemies.
- Coils that hit and Ghouls you raise each refund 10 Mana.
- **Quest:** each Ghoul raised gives Ghouls +0.2% damage and Health. Lose 10 stacks on death, keep 50% after a win.

| Boon | Rarity | Effect |
| --- | --- | --- |
| Unholy Might | Common | +15% Death Coil damage per stack |
| Spreading Plague | Uncommon | +1 extra coil per stack (max 2) |
| Corpse Explosion | Rare | Death Coil can target a Ghoul to blow it up for 200% Death Coil damage |
| Unholy Aura | Epic | Ghouls near you don't decay, and gain 20% Attack Speed and Movement Speed |
| Army of the Damned | Legendary | Your Ghouls also hurl coils when you cast Death Coil, for 50% damage |
| Rotting Flesh | Curse | Ghouls decay twice as fast |

### Silver Hand (Starter)
- Gain Rime, Shattered Armor and Rune Tap. You take the look of Crown Prince Arthas, and your spells become Holy.
- **Consecration** (Frozen Tempest): a ring of holy ground that damages enemies and heals you. It costs no Mana while it hits something.
- **Seal of Command:** while Consecration burns an enemy, Basic Attacks also hit everyone else in it for 25% damage.
- **Crusader's Charge** (Howling Blast): charge to the target area, dealing damage and Stunning for 0.5 seconds.
- **Templar's Verdict** (Frostmourne Hungers): a heavy strike that heals you for 6% of your maximum Health.
- **Holy Shock** (Death Coil): instant. Damages an enemy, doubled below 35% Health, or heals an ally or yourself. It jumps to another enemy on a kill.
- **Heroics:** Army of the Dead becomes Ardent Defender, and Summon Sindragosa becomes Divine Storm.
- **Quest:** each enemy that dies in Consecration gives +0.1% Consecration and Seal of Command damage (1% for Heroes and bosses). Lose 20 stacks on death, keep 25% after a win.

| Boon | Rarity | Effect |
| --- | --- | --- |
| Hallowed Ground | Common | +15% Consecration and Seal of Command damage per stack |
| Aura Mastery | Uncommon | +15% Consecration radius per stack (max 2) |
| Light of Dawn | Rare | Holy Shock on yourself also damages enemies and heals allied Heroes in Consecration |
| Divine Purpose | Epic | Every 4th Basic Attack made while Consecration burns an enemy is a free Templar's Verdict |
| Avenging Wrath | Legendary | After 10 seconds of Consecration, gain wings for 8 seconds that improve every spell (once every 40 seconds) |
| Wavering Faith | Curse | Consecration must damage 3 enemies, not 1, to be free |

## Deathwing
### Wrath of Neltharion (Starter)
- Gain Wicked Inferno, Conflagration and Stood in the Fire.
- Molten Flame follows your cursor, up to 45° to either side, and leaves burning ground for 6 seconds.
- Molten Flame costs 50% less Energy and heals you for 20% of its direct damage.
- Conflagration works on any enemy except Structures.
- **Quest:** each enemy that dies while burning gives +0.1% Molten Flame damage (1% for Heroes and bosses). Lose 20 stacks on death, keep 50% after a win.

| Boon | Rarity | Effect |
| --- | --- | --- |
| Searing Breath | Common | +15% Molten Flame damage per stack |
| Roaring Flame | Uncommon | +15% Molten Flame length and width per stack (max 2) |
| Molten Eruptions | Rare | The ground at the tip of the breath erupts every second |
| Strafing Breath | Epic | Move at 50% speed while breathing |
| Wrath of the Black Dragonflight | Legendary | Breathe 3 streams at once |
| Short Breath | Curse | Molten Flame drains 50% more Energy |

### Fiery Grip (Starter)
- Gain Draconic Might, Dragon's Ire, and Fire and Fury. Onslaught has 2 charges.
- **Seize:** Onslaught's bite grabs an enemy and holds it for up to 3 seconds. Heroes break free after 1 second. Bosses and Structures take double bite damage instead.
- **Hurl:** throw the enemy you hold up to 9 away, damaging and Stunning where it lands.
- **Devour:** if you don't throw it, swallow a non-Heroic enemy below 50% Health to heal for 8% of your maximum Health.
- Basic Attacks restore 8 Energy.
- **Quest:** each enemy killed by Devour or Hurl gives +0.2% Hurl damage (2% for Heroes and bosses). Lose 20 stacks on death, keep 50% after a win.

| Boon | Rarity | Effect |
| --- | --- | --- |
| Crushing Jaws | Common | +15% Onslaught and Hurl damage per stack |
| Wide Maw | Uncommon | Seize +1 enemy per stack (max 2) |
| Skipping Stone | Rare | A thrown enemy that survives bounces once, for 50% damage |
| Insatiable | Epic | Devour works at any Health on non-Heroic enemies, except bosses |
| Seize the Mighty | Legendary | Hold Heroes and bosses for the full 3 seconds, and throw them for 3x damage |
| Fumbled Prey | Curse | +4 seconds Onslaught cooldown when a Hurl hits no other enemy |

### The Shattering (Starter)
- Gain Firestorm, Burn Beneath My Shadow and Ruination.
- **Cataclysm** has a 15 second cooldown. Press once to charge and again to take off: the longer the charge, the farther you fly.
- Landing slams the ground with meteors and restores your Armor Plates. You keep your current form.
- Lava Burst deals +200% damage, casts faster and explodes at once. Lava Burst and Incinerate have 2 charges.
- Earth Shatter sends 5 fissures, and Onslaught's bite Stuns for 1 second.
- **Quest:** each Hero, boss or Structure you hit with these gives +0.5% Spell Power. Lose 10 stacks on death, keep 50% after a win.

| Boon | Rarity | Effect |
| --- | --- | --- |
| Molten Core | Common | +15% World Breaker damage per stack |
| Wings of Twilight | Uncommon | +1 Cataclysm charge per stack (max 2) |
| Earthen Wake | Rare | A fissure runs back along your flight path when you land |
| Shattered Earth | Epic | Each landing sends out 6 Earth Shatter fissures |
| Elementium Bolt | Legendary | Every 3rd landing drops an Elementium Bolt that deals 600 damage |
| Grounded | Curse | +6 seconds Cataclysm cooldown when it hits no enemy |

## Jaina
### Frost Volley (Starter)
- Gain Winter's Reach, Frost Shards and Ice Lance.
- Frostbolt launches 3 bolts, and each one pierces 1 more enemy. Its cooldown is 2 seconds longer.
- Ice Lance restores 20 more Mana.
- **Quest:** each Frostbolt hit on a Chilled Hero gives +0.1% Frostbolt damage. Lose 50 stacks on death, keep 50% after a win.

| Boon | Rarity | Effect |
| --- | --- | --- |
| Sharpened Ice | Common | +15% Frostbolt damage per stack |
| Piercing Cold | Uncommon | Bolts pierce +1 enemy per stack (max 2) |
| Winter's Chill | Rare | Frostbolt hits make the enemy take 25% more Frostbolt damage for 4 seconds |
| Glacial Spike | Legendary | Every 5th Frostbolt also fires a Glacial Spike: 250% damage and a 1 second Stun |
| Shattered Focus | Curse | Each bolt that hits nothing adds 2 seconds to Frostbolt's cooldown |

### Frost Nova (Starter)
- Gain Arcane Intellect, Ice Floes and Numbing Blast, and +40% maximum Health.
- Cone of Cold fires in 4 directions.
- Each Chilled enemy it hits gives you a Shield worth 10% of your maximum Health, up to 30%.
- **Quest:** each Chilled Hero or Structure hit gives +0.5% Cone of Cold damage. Keep 50% after a win.

| Boon | Rarity | Effect |
| --- | --- | --- |
| Bitter Cold | Common | +15% Cone of Cold damage per stack |
| Ice Barrier | Uncommon | +10% maximum Shield per stack (max 2) |
| Shattering Barrier | Rare | Shields burst when they break or expire, damaging and Chilling nearby enemies |
| Frozen Star | Epic | Cone of Cold fires in 8 directions |
| Eternal Elemental | Legendary | Gain a permanent Water Elemental that copies your Cone of Cold. Ring of Frost can no longer be picked |
| Thin Ice | Curse | Shields last 2 seconds less |

### Eternal Winter (Starter)
- Gain Lingering Chill, Icefury Wand, Storm Front and Snowstorm.
- Blizzard has +25% radius and 2 more waves.
- The center of Blizzard deals +50% damage, Roots enemies for 0.5 seconds and disables Structures for 3 seconds.
- Basic Attacks against Chilled enemies restore 10 Mana.
- **Quest:** each enemy hit by the center gives +0.1% Blizzard damage. Keep 50% after a win.

| Boon | Rarity | Effect |
| --- | --- | --- |
| Biting Frost | Common | +15% Blizzard damage per stack |
| Whiteout | Uncommon | +15% Blizzard radius per stack (max 2) |
| Hailstones | Rare | Basic Attacks on Chilled enemies call down a Hailstone |
| Ice Storm | Epic | Each wave reduces Blizzard's cooldown by 0.25 seconds per enemy hit, up to 1 second |
| Frozen Tempest | Legendary | Every 3rd Blizzard has 3 more waves, and its last wave Stuns for 1 second |
| Thaw | Curse | Chill lasts 2 seconds less |

## Kael'thas
### Verdant Magister (Starter)
- Gain Mana Addict, Mana Tap, Sunfire Enchantment and Twin Spheres.
- Verdant Spheres empowers your Basic Abilities further:
  - **Flamestrike:** +100% radius instead of +50%.
  - **Living Bomb:** also explodes as soon as it's applied.
  - **Gravity Lapse:** casts a Flamestrike under each Hero it Stuns.
- Keep 50% of Mana Addict's Quest progress after a win.

| Boon | Rarity | Effect |
| --- | --- | --- |
| Arcane Potency | Common | +15% Flamestrike and Living Bomb damage per stack |
| Sunfire Flurry | Uncommon | +1 Sunfire Enchantment attack per stack (max 2) |
| Verdant Shackles | Rare | Verdant Spheres makes your next Basic Attack Stun for 0.5 seconds |
| Verdant Nova | Epic | Verdant Spheres releases a nova that deals 25% of your maximum Mana as damage |
| The Three Spheres | Legendary | Verdant Spheres empowers your next Flamestrike, Living Bomb and Gravity Lapse |
| Withdrawal | Curse | Basic Abilities that aren't empowered cost 50% more Mana |

### Sun King's Wrath (Starter)
- Gain Convection, Burned Flesh, Fury of the Sunwell and Flamethrower.
- Flamestrike's delay is halved, and its second explosion comes 1 second after the first.
- Convection, Burned Flesh and Flamethrower trigger on any enemy.
- Flamestrike refunds 10 Mana per enemy hit, up to 70.
- Keep 25% of Convection's Quest progress after a win.

| Boon | Rarity | Effect |
| --- | --- | --- |
| Searing Flames | Common | +15% Flamestrike damage per stack |
| Engulfing Flames | Uncommon | +15% Flamestrike radius per stack (max 2) |
| Scorched Earth | Rare | Flamestrike leaves burning ground that damages and Slows enemies by 20% |
| Sunfall | Epic | Flamestrike's second explosion is followed by 3 more, for 50% damage each |
| Sun King's Judgment | Legendary | Every 3rd Flamestrike also launches a Pyroblast |
| Overheated | Curse | +0.5 seconds Flamestrike delay |

### Wildfire (Starter)
- Gain Sun King's Fury, Pyromaniac and Master of Flames. Living Bomb costs 25 less Mana.
- Living Bomb spreads to any enemy.
- If a Living Bomb you cast doesn't spread, it launches a second time at the same target.
- **Quest:** each Living Bomb explosion gives +0.1% explosion damage. Lose 20 stacks on death, keep 50% after a win.

| Boon | Rarity | Effect |
| --- | --- | --- |
| Volatile Bombs | Common | +15% Living Bomb damage per stack |
| Blast Radius | Uncommon | +15% explosion radius per stack (max 2) |
| Ignite | Rare | Gain Ignite: Flamestrike applies Living Bomb to the closest enemy that doesn't have one |
| Critical Mass | Epic | +10% damage for each other Living Bomb that exploded in the last second, up to +100% |
| From the Ashes | Legendary | Every 12 explosions summon a Phoenix, and Phoenix attacks apply Living Bomb |
| Dud | Curse | +3 seconds Living Bomb cooldown when a bomb explodes without hitting another enemy |

## Murky
### Living Slime (Starter)
- Gain Slime Time, Fish Tank and Toxic Buildup.
- **Goo** (0-100, a green bar under your Health bar): enemies hit by Slime give 2 Goo, or 10 for Heroes and bosses.
- Goo makes you bigger, gives up to +50% Basic Attack damage, and absorbs damage before your Health.
- Every 50 Goo lost to damage splashes a free Slime around you.
- Casting a Heroic Ability fills your Goo.
- **Quest:** every 10 Goo gained gives +0.1% Slime damage and maximum Health. Lose 20 stacks on death, keep 25% after a win.

| Boon | Rarity | Effect |
| --- | --- | --- |
| Acidic Slime | Common | +15% Slime damage per stack |
| Spreading Ooze | Uncommon | +15% Slime radius per stack (max 2) |
| Ooze Trail | Rare | With 50 or more Goo, leave a trail that Slows and Slimes enemies and speeds you up |
| Unstable Ooze | Epic | At 100 Goo, your next Slime spends it all: 300% damage, double radius and a 0.5 second Stun |
| Engulf | Legendary | Every 8 seconds, a Basic Attack on a Slimed enemy swallows it for 2 seconds, then spits it out |
| Leaky Goo | Curse | Lose 2 Goo per second |

### Puffer Fission (Starter)
- Gain A Fishy Deal, Tufferfish and Fish Oil.
- Pufferfish has 2 charges, and its 20 second cooldown refills both.
- Hitting your Pufferfish with Slime splits it into 2 full-damage Pufferfish.
- Basic Abilities deal full damage to Structures right away, and Pufferfish disables Structures for 2 seconds.
- With March of the Murlocs, each Murloc drops a small Pufferfish.
- **Quest:** each Pufferfish kill gives +0.1% Pufferfish damage (2% for Structures). Lose 20 stacks on death, keep 25% after a win.

| Boon | Rarity | Effect |
| --- | --- | --- |
| Blowfish | Common | +15% Pufferfish damage per stack |
| Sticky Fish | Rare | A Pufferfish that lands near an enemy sticks to it |
| Chain Reaction | Epic | A Pufferfish explosion splits your other Pufferfish |
| Bigger School | Legendary | +1 Pufferfish per split |
| Mega Puffer | Legendary | Your last charge is a giant Pufferfish: 250% damage, and it splits into 5 |
| Soggy Fuse | Curse | Each Pufferfish that hits nothing adds 1 second to its cooldown |

### Spawning Season (Starter)
- Gain Shell Game, Living the Dream and Time to Krill.
- Have up to 3 Eggs. Your 2 newest are your respawn points.
- Each Egg hatches a **Murkling** every 9 seconds. Murklings push lanes, soak experience and drain over 30 seconds.
- Murklings copy your Slime (at 25% damage) and your Safety Bubble.
- **Quest:** each Murkling hatched gives Murklings +0.2% damage and Health. Lose 10 stacks on death, keep 50% after a win.

| Boon | Rarity | Effect |
| --- | --- | --- |
| Murloc Warleader | Common | +15% Murkling damage per stack |
| Bigger Clutch | Uncommon | +1 Egg per stack (max 2) |
| Switcheroo | Rare | Use Spawn Egg on a Murkling to swap places with it, anywhere on the map |
| Pop Goes the Murk | Epic | Murklings burst like a Pufferfish when they die |
| Megafin | Legendary | 3 Murklings close together merge into a giant one |
| Rotten Eggs | Curse | Eggs hatch half as often and have 50% less Health |

## Orphea
### Danse Macabre (Starter)
- Gain En Pointe, Allegrissimo, Determination and Final Toccata.
- Shadow Waltz's cooldown reset, Mana refund and dash trigger on any enemy, including Structures.
- Every Shadow Waltz is echoed by a second full-damage strike.
- **Quest:** each Hero hit by the tip of Shadow Waltz gives +1% Shadow Waltz damage. Keep 50% after a win.

| Boon | Rarity | Effect |
| --- | --- | --- |
| Sharp Steps | Common | +15% Shadow Waltz damage per stack |
| Long Strides | Uncommon | +15% Shadow Waltz size per stack (max 2) |
| Pas de Deux | Rare | +20% Shadow Waltz damage and +15% Movement Speed for 2.5 seconds after a dash |
| Tempo | Epic | Shadow Waltz hits stack Movement Speed and damage, up to 10 times. Missing removes all stacks |
| Encore | Legendary | Dashes reduce Final Toccata's cooldown, and Shadow Waltz deals +50% damage while it's active |
| Missed Step | Curse | +3 seconds Shadow Waltz cooldown when it hits nothing |

### Abyssal Beast (Starter)
- Gain Insatiable, Ravenous Hunger and Abyssal Symbiosis, and +30% maximum Health.
- Chomp lunges you forward, has +50% radius and costs 40 less Mana.
- Basic Attacks have 1.5 less range and deal +35% damage.
- Abyssal Symbiosis also works on non-Heroic enemies, for a 50% Shield.
- Keep 50% of Ravenous Hunger's Quest progress after a win.

| Boon | Rarity | Effect |
| --- | --- | --- |
| Sharp Fangs | Common | +15% Chomp damage per stack |
| Wide Maw | Uncommon | +15% Chomp radius per stack (max 2) |
| Thick Hide | Rare | Abyssal Symbiosis Shields are 50% stronger and last 2 seconds longer |
| Feral Chaos | Epic | Gain and spend Overflowing Chaos on any enemy. Each Chaos spent cuts Chomp's cooldown by 0.5 seconds |
| Endless Feast | Legendary | Gain Eternal Feast and Monster Within. Eternal Feast follows you and repeats while it hits enemies |
| Insatiable Hunger | Curse | While fighting, lose Health if Chomp hasn't hit for 5 seconds |

### Herald of Dread (Starter)
- Gain Growing Nightmare, Ancestral Strength, Mind Devourer and Lurking Terror. Dread has 1 more charge.
- Dread leaves a **Nightmare Rift** that Slows enemies and erupts 3 more times for 25% damage.
- **Quest:** each eruption that hits a Hero gives +1% Dread eruption radius. Keep 50% after a win.
- Keep all of Growing Nightmare's and Mind Devourer's Quest progress after a win.

| Boon | Rarity | Effect |
| --- | --- | --- |
| Deepening Dread | Common | +15% Dread damage per stack |
| Far-Reaching Terror | Uncommon | +15% Dread range per stack (max 2) |
| Things in the Dark | Rare | Lurking Terror has 5 seconds less cooldown, and 1 more second to use it |
| Night Terrors | Rare | Every Dread eruption Stuns for 0.5 seconds |
| Spreading Dread | Epic | +30% Dread eruption radius per stack (max 2) |
| Aftershocks | Epic | Dread erupts 2 more times back along its path, for 50% damage |
| Maw of the Abyss | Legendary | Every 3rd Dread eruption also unleashes a Crushing Jaws |
| Hesitation | Curse | +0.5 seconds Dread eruption delay |

## Xal'atath
### Voidform (Starter)
- Gain Void Acolyte, Crushing Cascade and Fractured Reality.
- **Insanity** (0-100, a bar under your Mana bar) builds from your Basic Attacks and abilities. At 100, you enter Voidform.
- **In Voidform:** +50% damage, cooldowns recharge 50% faster, and Void Volley is free and charges in a single Basic Attack. Insanity drains, and hitting Heroes with Basic Abilities pauses the drain.
- Void Volley charges as fast against non-Heroes, and Void Eruption fills your Insanity.
- **Quest:** each second in Voidform gives +0.2% Void Volley damage. Keep 50% after a win.

| Boon | Rarity | Effect |
| --- | --- | --- |
| Dark Thoughts | Common | +15% Void Volley damage per stack |
| Mind Sear | Uncommon | +1 Void Volley orb per stack (max 2) |
| Void Bolt | Rare | In Voidform, Shadow Mark is free, recharges in 3 seconds and restores Insanity |
| Lingering Insanity | Epic | Voidform's damage and cooldown bonuses last 5 seconds longer |
| Entropic Rift | Legendary | In Voidform, a growing rift damages enemies around you, then collapses when it ends |
| Madness Takes Its Toll | Curse | Insanity drains 50% faster in Voidform |

### The All-Devouring (Starter)
- Gain Anchored Core, Dark Barrier and Pull of the Dark Heart.
- The Dark Heart is permanent. Casting Dark Heart Ritual moves it to a new spot and pulls enemies in. The Ritual has 8 seconds less cooldown and costs 25 less Mana.
- Detonations deal double damage and no longer destroy the Heart.
- Shadow Mark's center marks any enemy.
- **Quest:** each enemy that dies in the Heart gives 1 Mass (10 for Heroes and bosses). Each Mass gives +0.5% Heart damage and +0.25% radius (up to +50%). Lose 25% on death, keep 25% after a win.

| Boon | Rarity | Effect |
| --- | --- | --- |
| Hungering Void | Common | +15% Dark Heart damage per stack |
| Event Horizon | Uncommon | +15% Dark Heart radius per stack (max 2) |
| Unstable Core | Rare | Gain Unstable Core: detonations leave a pool of void flames |
| Binary Star | Epic | Gain a second Dark Heart, linked to the first by a damaging tether |
| Dimensius's Hunger | Legendary | Every 10 seconds, the Heart pulls in enemies within 7, then detonates |
| Starving Heart | Curse | The Heart is 25% smaller if nothing has died in it for 5 seconds |

### Herald of the Black Empire (Starter)
- Gain Cold Feet, Void Summoner and Marked Resilience.
- Shadow Mark marks every enemy it hits. Marked enemies rise as **Void Minions** when they die (3 for a Hero or boss).
- Void Minions no longer lose Health over time. You can have up to 6.
- Void Summoner summons a Void Minion at each teleport.
- **Quest:** each Void Minion summoned gives Void Minions +0.3% damage and Health. Lose 10 stacks on death, keep 50% after a win.

| Boon | Rarity | Effect |
| --- | --- | --- |
| Void-Touched | Common | Void Minions gain +15% damage and +20% Health per stack |
| Widening Rift | Uncommon | +2 maximum Void Minions per stack (max 2) |
| Rallying Heart | Rare | Void Minions in your Dark Heart gain 50% Attack Speed and heal 5% per second |
| Dominate Mind | Epic | Shadow Mark's center takes control of a non-Heroic enemy for 10 seconds |
| Void Colossus | Legendary | Every 20 Void Minions summoned, a giant one joins you for 20 seconds |
| Fading Thralls | Curse | Void Minions lose Health over 20 seconds again |

## Uther
- **New level 4 talent, Swift Light:** Holy Light's cooldown is 5 seconds instead of 12, and you gain 20% Spell Power. Holy Light now has a 1.25 second cast time.

## Under the hood
- Hero-specific boons and curses are loaded once your hero is known, instead of all at once when the game starts. The 500-boon limit now only has to fit the generic boons plus one hero's.

---

# **Info**

Welcome to Heroes Rogue! This is a singleplayer rogue-like mod for Heroes of the Storm. Throughout the game, you will have to choose Boons providing various permanent buffs and Curses which make the game more difficult. Your boons and curses are automatically saved after destroying the enemy Core, carrying them over into the next game. The game can be quit and played at another time, and will resume where you left off. You win by getting to round **14**! If your Core gets destroyed, the run ends and all boons and curses are reset.

The following Heroes have special interactions with boons and curses:<br>
- **Lost Vikings, Rexxar, Samuro, and Nova:** Boons and curses apply to all controlled units/clones.<br>
- **Abathur:** Boons and curses apply to Symbiote (NOT the host) and Ultimate Evolution.<br>
- **Cho'Gall:** Cho and Gall share all boons and curses.<br>

**Golden Heroes:** These Heroes have access to unique boons and curses, in addition to the generic ones that all Heroes have access to. They are Illidan, Li-Ming, The Lost Vikings, Muradin, Nazeebo, Probius, Sgt. Hammer, Thrall and Tyrande, plus the seven added here: Arthas, Deathwing, Jaina, Kael'thas, Murky, Orphea and Xal'atath.

**Boons:** Obtained when reaching level 1, 4, 7, and 10. If you win early and skip any boons, those skipped boons will be offered in the next game, up to the level 10 boons. Completing a map objective (for example getting three tributes on Cursed Hollow) also replaces a future curse with a boon, once per game. Boons can be Common, Uncommon, Rare, Epic, or Legendary, increasing in rarity and power. You are guaranteed at least a Rare Boon at the start of every game, and a Legendary Boon every 4 games.

**Milestone Boons:** These are boons with unique effects that are obtained when reaching round 7 on any difficulty as a milestone reward.

**Starter Boons:** These are potent boons that can only be obtained at the start of the game. Some boons only show up with specific starter boons.

**Curses:** Obtained every time the enemy Team reaches a talent tier, as well as level 24, 27, and 30. If you win early and skip any curses, those skipped curses will be offered in the next game, up to the level 10 curses.

**Mythic Curses:** These are powerful and unique curses that show up at the start of the game and every 4 games afterwards on Mythic difficulty.

**Challenge Curses:** These are curses that can be difficult to deal with but offer great rewards.

**Rerolls:** Obtain 3 rerolls at the start of a run and 1 additional reroll at the start of every subsequent game which can be used to reroll the selection of boons and curses. Boon rerolls and curse rerolls are separate.

**Bans:** Obtain 3 bans at the start of a run and 1 additional ban at the start of every subsequent game which can be used to ban boons and curses, preventing them from showing up for the rest of the run. Infinite boons/curses, starter boons, mythic curses, and milestone boons cannot be banned.

#### Discord:
Raven's Court has a [heroes-rogue-chat](https://discord.com/invite/EpgEauXgK7) channel for Heroes Rogue.

#### Credits:
[sobbyellow](https://github.com/sobbyellow/heroesrogue), the creator of Heroes Rogue.

Errorb0t for his [list of all boons and curses.](https://errorb0t.github.io/heroesrogue/index.html) It covers the original mod, not the additions listed above.

Jamie Phan for his [Try Mode resources and documentation.](https://jamiephan.net/HeroesOfTheStorm_TryMode2.0/)

#### Disclaimer:
This is a fan-made project and is not affiliated with or endorsed by Blizzard Entertainment. The mod runs locally and does not interact with Blizzard's servers. All original game assets, characters, and intellectual property belong to Blizzard Entertainment.
