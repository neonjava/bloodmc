# BloodMC

> [!CAUTION]
> ## Written by AI. Not verified by any human.
> **All code and text in this repository was written by an AI (Claude).**
> **No human has reviewed, tested or verified any of it.**
> This is an **experimental project** and **no release is planned**.
> Do not run it on the open internet, and do not use it for a world you care about.

BloodMC is a rewrite of Minecraft server software in
[Blood](https://github.com/anomalyco/blood), a young programming language. It is
the same kind of program as Paper or Folia: you run it, and players join it with
the normal game. It is for Minecraft: Java Edition **26.3** (protocol 777).

It is not a fork or a translation of Paper or Folia and has no code from them.
It does not run their plugins.

## Goals

1. **100 % vanilla.** Everything should behave exactly as on the official server:
   the same numbers, times, chances, sounds and order of things. This is the main
   goal, and it is not reached yet.
2. **Be light.** It should run well on small and old machines, with little memory.
3. **Be simple to read and change.** One file for each part of the game, in plain
   words.
4. **Find out how far Blood can go** as a language for a real game server.

Not goals for now: plugins, a release, use on public servers.

### How a part becomes finished

"Works" in the table below means that it was tried on a running server. It does
not mean that it is exactly vanilla. A part is finished only when the same steps
were done on the official 26.3 server and on BloodMC, and every difference was
removed or is written down here.

### What comes next

1. Bugs that players find
2. Comparing what exists with the official server, part by part
3. Villages, strongholds and all other buildings exactly as the official ones
4. The creatures that are missing, up to the dragon
5. Sorting the code into folders by topic

Each new part is compared with the official server before the next one starts.

Help is welcome: see [CONTRIBUTING.md](CONTRIBUTING.md).

## What works

This table changes with the code; a row says "works" only
after a program that speaks the Minecraft protocol has tried it on a running
server.

| Part | State |
| --- | --- |
| Server list (status and ping) | works |
| Login (offline mode), registries and tags | works |
| Online mode (encryption, account check) | not started |
| World a player can walk in | works: a flat world, seen with the official client; several players see each other |
| Breaking and placing blocks | works: digging times, directions, slabs, doors, beds, fences, walls, stairs, blocks that fall off, flowing water and lava, buckets, falling sand, TNT, flint and steel, fire that spreads and burns blocks, spawn eggs, signs with text, dyes and wax, redstone (levers, buttons, plates, wire, torches, repeaters, lamps, doors, TNT, hoppers, droppers, pistons with slime and honey, observers, comparators, note blocks, copper bulbs), compared with the official server tick by tick in over 60 circuits, and pistons with every block; rails (curves, slopes, T-junctions, powered, activator and detector rails); not yet: creatures pushed by pistons |
| Saving the world | works: changed chunks, players, the clock; opens worlds of the official 26.3 server; contents of chests and furnaces, animals and monsters, items and experience on the ground; saves Overworld, Nether and End in the 26.3 `dimensions/minecraft/` layout |
| Items | works: blocks drop what the official tables say, items lie around, join, float and are picked up, throwing, tool wear, enchanting tables and most enchantments; anvils that repair, join and rename, name tags |
| Health and food | works: falls, drowning, lava, fire, suffocating, the void, hunger, healing, eating, armor, death messages, respawning, beds that end the night and are a home (and blow up outside the Overworld), respawn anchors (charging with glowstone, setting home and respawning in the Nether, blowing up outside the Nether), experience from monsters, ores, breeding and furnaces; effects, potions, four difficulties; not yet: freezing |
| Crafting and containers | works: inventory clicks and dragging, crafting in the inventory and at the table, chests that join, barrels, shulker boxes, ender chests, furnaces, smokers and blast furnaces, brewing stands with all official recipes, hoppers, crafters, enchanting tables, anvils, grindstones, looms and banners, cartography tables and filled maps, smithing tables with armor trims, stonecutters, beacons, lecterns, jukeboxes, chiseled bookshelves, campfires, cauldrons, flower pots, contents saved; not yet: recipe book, smithing tables, stonecutters, recipes for dyes and books, exact colours on maps and saving them |
| Chat and commands | works: chat, `/me /say /msg /list /help /seed /gamemode /tp /give /clear /kill /time /setblock /fill /summon /effect /weather /difficulty /execute in /locate structure /tag /xp`, for players named with `--op`; not yet: signed chat, other commands, the console |
| Farming and time | works: crops, stems with fruit, saplings that become the official trees, cane, cactus, bamboo, kelp, vines, berries, wet and dry farmland, trampling, grass that spreads, leaves that rot, ice and snow that melt, hoes, shovels, axes on wood, bone meal, composters, rain, snow, thunder and lightning; not yet: lightning rods, copper, eggs of turtles and frogs |
| Fighting | works: waiting between blows, critical hits, sprinting, sweeping swords, pushing back, tool wear; held items, armor and arm swings are shown to others; bows and arrows, shields, snowballs, eggs, ender pearls, splash potions, maces with their enchantments, tridents (loyalty, channeling, riptide, impaling); not yet: drowned with tridents |
| Animals and monsters | partly: nearly all kinds, among them wolves, foxes, horses, fish, squid, bats, slimes, endermen, drowned, wither skeletons, vindicators, ravagers, hoglins, zoglins, piglin brutes, magma cubes, villagers, iron golems, snow golems and wandering traders. Their steps are heard, and so are blocks that others place. Creatures push each other. They appear by the official spawn lists (including Nether and End biomes with Soul Sand Valley and Warped Forest spawn costs for kinds in the roster), find their way, swim or fly, flee, follow food, breed, grow, give wool, milk and eggs, hunt players, fight back, shoot, throw potions, blow up, burn in the sun and drop the official items; some zombies and skeletons wear armor or hold weapons; phantoms come to players who do not sleep; wolves, cats and parrots can be tamed, follow, sit and wolves help; wolves, foxes and ocelots hunt; horses, donkeys and llamas can be tamed by riding, horses, camels and pigs steered with a saddle, boats rowed by two, minecarts (normal, chest, hopper, furnace and TNT, with riding, mob pickup, hopper transfers, dispenser placement and saving); villagers have all 7 biome looks, 13 professions and nitwits, open wooden doors, flee zombies, trade from the official 26.3 data files (with demand, gossip and Hero of the Village pricing, restocking, XP, enchanted and dyed goods), sleep in beds, react to bells, farm crops, breed, convert to zombie villagers by difficulty, cure back with weakness and a golden apple, and turn into witches from lightning; iron and snow golems can be built (and iron golems called by villagers), mended or sheared, and fight monsters; wandering traders come with two llamas, 9 official offers, invisibility at night and milk at dawn; not yet: chests on boats and donkeys, village buildings, ghasts, piglins, striders, blazes, shulkers and the ender dragon |
| Land like the official server's | partly: Overworld hills, seas, caves of all kinds, ravines, underground water and lava, biomes, ground, ores and large ore veins, trees and plants, dripstone, geodes, lava pools, springs, moss, lichen, sculk, kelp and seagrass from a seed (99.32 % of blocks and 99.90 % of biomes in 64 chunks of seed 2026 without buildings; two official worlds of one seed agree in 99.49 % when their chunks are made in another order); dungeons with spawners and chests of loot; Nether terrain, lava sea, carvers, all 5 biomes, ores, glowstone, fungi, vines and deltas (99.97 % of blocks and 100 % of biomes in 64 chunks); End main island with seed-shuffled obsidian pillars and iron-bar cages (100 % of blocks and biomes in 64 chunks), outer islands with chorus plants and return gateways (99.90 % of blocks and 100 % of biomes in 64 chunks); fossils (place, turn and every bone checked on an official one); geodes, dripstone and sulfur with the official shapes, block for block; coral reefs; sulfur springs; icebergs with the official place, size and turn (single blocks at their edge differ); blue ice, the ice pillars of frozen oceans and the rock pillars of eroded badlands block for block |
| Villages and other buildings | partly: all kinds stand at official places (`/locate structure` agrees in 130 of 132 questions on 3 seeds) and are made of the official parts, with loot and the creatures that belong there. Villages, outposts, ancient cities, trail ruins, trial chambers, bastions and camps have exactly the official parts at the official places (29 of 29 checked), and 49 of 51 checked chests, pots and dispensers in them the official loot. Not yet: strongholds, mineshafts, fortresses, monuments and mansions have other rooms than the official ones, so 82 to 95 % of the blocks around these agree. Of the smaller ones, igloos, shipwrecks, desert temples, mountain portals and Nether fossils agree in 96 to 100 % of the blocks inside them; still different: which stones of a jungle temple are mossy, vines on portals in jungles and swamps, and End cities. `--structures off` leaves them out |
| The Nether and the End | works: all three worlds (`minecraft:overworld`, `minecraft:the_nether`, `minecraft:the_end`) with per-world players, blocks, creatures, items, clocks, weather, height limits, sky/block light packets and dimension rules (water dries up, fast long-reach lava, wet sponge dries, snow golems and ice melt in the Nether); Nether portals of any size from 4x5 to 23x23 with lighting, breaking, 80-tick survival delay by gamerule, 1:8 search/build/air platform and player/mob/item/cart travel; End portal frames (12 inward eyes of ender), throwing eyes of ender, End portal travel with the (100, 48, 0) obsidian platform, End gateways and chorus plant breaking; the exit portal and the credits at the first way home; not yet: ender dragon fight |
| Bedrock Edition | not started |

## Where the code is

All code is in [`src/`](src), in one flat folder. The file name says the topic:
`brewing.blood` is the brewing stand, `piston.blood` is pistons, and
`*_tests.blood` are the tests. The first lines of each file say why it exists,
what is done and what is missing.

It is not sorted into more folders yet **on purpose**. Big parts are still being
added, and files are split, joined and renamed often. Sorting now would mean
sorting again soon. Blood does not ask for a flat layout; the files will go into
folders by topic when the big parts are in.

## Build and run

You need Linux on x86-64, Clang 16 or newer, and Blood **0.0.28**. Blood is
pre-alpha and changes without backward compatibility, so other versions may
not build this.

```sh
blood test
blood build bloodmc.main -o bloodmc-server
./bloodmc-server --data official-26-3
```

The folder given with `--data` needs files made from the official server. They
are Mojang's data and not part of this repository:

- `registries.toml` and `blocks.json`. RustMC writes both into its folder
  `official-26-3` on its first start.
- `generated/reports`, the reports of the official server (`registries.json`,
  `minecraft/components/item` and `biome_parameters`). It writes them with
  `java -DbundlerMainClass=net.minecraft.data.Main -jar server.jar --reports`.
- `generated/data/minecraft`, which is the `data/minecraft` folder inside the
  official server (loot tables, recipes, enchantments, land and more).

Other options: `--port`, `--players`, `--motd`, `--view`, `--seed`, `--land
normal|flat`, `--world DIR`, `--mode survival|creative`, `--op NAME` (names are not checked, so anybody can join with that name). Stop it with Ctrl+C;
it saves the world first.

## Known limits of the language

- Blood is pre-alpha, and its makers advise against production use.
- Its cryptography is unaudited, and it lacks two things that joining with a
  Minecraft account needs: RSA decryption and AES-128-CFB8. Until that is
  solved with an established C library, only offline mode is possible.

## Where the facts come from

The facts come from RustMC, the same author's server in Rust, and through it from the protocol pages of
[minecraft.wiki](https://minecraft.wiki), the official server's own data files
and watching the official server run. This repository holds no Mojang code and
no Mojang data files.

## Credits and licence

Made by neonjava with Claude. Derived from RustMC and, like it, under the
[Apache License 2.0](LICENSE).

BloodMC is not an official Minecraft product. It is not approved by or
associated with Mojang or Microsoft.
