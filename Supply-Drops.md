# Supply Drops

Supply drops and weapons caches are loot hotspots the server creates while it runs. Both are announced in the chat, both attract fights, and both are a container you open like a trunk or a box ([Containers & Bags](Containers-and-Bags)). They run on their own timers and do not count against the scarcity limits that govern ordinary loot and vehicles, see [Loot & Respawn](Loot-and-Respawn).

## Supply drops

A crate falls from the sky onto a preset spot on the map. The chat announces it as it starts falling, naming the place it will land; half of the time the type of the drop is hidden and shown as *Unknown*:

> [EBS]: SUPPLY DROP: "Military Weapons" INCOMING AT: "<place name>"

The crate shows on the map as a blip while it falls, which takes several minutes from its starting height. Anyone standing where it lands is pushed clear. Once down it stays where it landed until the next supply drop replaces it (contents and all), and it survives a server restart.

Walk up to the crate (within about 3 m) and press `F` to open its 32 slots. A drop holds 4 to 19 items rolled from its type's table; anything that does not fit is left out.

### Types

There are five types. A type only drops while enough players are online, and each has its own timer: after a drop of that type, the next one is due after the interval plus a random extra wait. Two drops are never closer than 10 minutes. When more than one type is due, the first on this list drops. A spot is not used again for 24 hours.

| Type | Players needed | Interval | Random extra | Contents |
|:--|--:|--:|--:|:--|
| Food and Medical | 3 | 15 min | up to 10 min | Tools (wrench, screwdriver, hammer, crowbar), petrol cans, lighters, wood, seeds, tents, plant pots, food and drink, bags and backpacks, medkits, antiseptic bandages, doctor's bags, pills |
| Low Grade Weapons | 4 | 40 min | up to 20 min | Knives, bats, pistols, shotguns, Mac 10, M77-RM rifle and their ammunition |
| Industrial Supplies | 5 | 33 min | up to 15 min | Chainsaws, boxes, electronics (car battery, fuse box, sensors, keypad, motor, receiver), metal panels, gates and doors, wood ramps, gas bottles, angle grinder, tool battery, grinding discs |
| Military Weapons | 6 | 70 min | up to 30 min | Pistols, shotguns, MP5, M16, AK-47, rifles, sniper rifle, RPG, flamer, minigun and heavy ammunition |
| Ordnance Supplies | 8 | 3 h | up to 3 h | TNT and IED charges and the finished bombs and mines, EMP bombs and fluctuator units; see [Explosives](Explosives) |

When the server starts every type is already due, apart from its random extra wait.

## Weapons caches

A weapons cache is a crate of military gear that appears at once on the ground, without a falling crate, at a hidden spot.

- A new cache is made every 25 to 35 minutes while no other cache is active and at least 4 players are online. It never appears within 500 m of a player.
- The server sends three chat signals, 200 seconds apart:

  > [EBS]: WEAPONS CACHE SIGNAL: BEARING: 142.0DEG DISTANCE: 612.3M

  The bearing is in degrees clockwise from north, the distance in metres, measured from a reference point that is not named. Use more than one signal to work out where it is.
- The crate holds 22 to 32 items from the Military Weapons table and opens like a supply crate (`F`, 32 slots).
- Like the supply crate, a cache stays until the next cache replaces it, and the same spot is not used twice within 24 hours.

## Tips

- Drops draw crowds: other players read the same chat. Bring a way out.
- Industrial drops carry building parts, see [Constructing](Constructing) and [Defences](Defences).
