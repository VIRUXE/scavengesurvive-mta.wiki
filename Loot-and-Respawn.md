# Loot & Respawn

Loot and vehicles do not reset when the server restarts. The world is kept in the database, and the same stock is there after a restart as before it. New loot and new vehicles come back through a **scarcity system**: each category has a fixed carrying capacity, and new spawns are only allowed to refill what has gone missing, at a slow pace.

## The idea

- Every loot zone and the vehicle fleet have a **capacity**. A spawn is only allowed while the world holds less than that capacity.
- **Everything alive counts** against it: items on the ground, items in containers and trunks, items players carry, and vehicles players have parked. Items that are used up, destroyed or rotted away free their share.
- Hoarding is therefore deliberate scarcity: a large stockpile slows the respawn for the whole server. A trickle of new spawns always continues, so a newcomer finds something within the hour.
- Spawns never happen close to players (see below).

## Loot

### Where and when a loot point rolls

Loot lies at fixed loot points spread over seven loot zones (regions of the map). Points are not filled at server start. A point is rolled while a player is within 400 m of it (checked every 15 seconds, and when a player enters a new area), and only if all of these hold:

- its **cooldown** has passed (see below);
- none of the items it spawned before are still there (all picked up, destroyed or rotted away);
- its zone still has **allowance** to spawn items;
- **no player is within 150 m** of the point. Loot therefore appears 150 to 400 m from you, never in front of you.

A roll puts up to 6 items at the point, drawn from the point's loot table.

### Cooldown

After a point rolls, it waits 60 minutes, give or take up to 50 % (30 to 90 minutes), before it can roll again. The wait counts from the roll, not from the pickup, so a point emptied late can roll again at once.

### Capacity and refill

- A zone's capacity is 2 items per loot point in the zone. A zone starts full (it may spawn up to its capacity), which is why a fresh world is rich.
- Every 5 minutes each zone earns new spawn allowance from its deficit (capacity minus items alive):
  - 10 % of the deficit per hour, but never less than 2 % of the capacity per hour while there is any deficit;
  - allowance never exceeds the deficit, and fractions carry over between ticks.
- Loot points only spend that allowance; a roll larger than what is left is cut short.

The result: a looted-out busy area stays thin for hours; the more the map is consumed or destroyed, the faster it earns allowance back, but a zone full of carried and stored items earns almost nothing beyond the 2 % trickle.

### Despawn

Loot nobody touches disappears after 120 minutes. Picking an item up cancels its despawn timer. The items of a dead player's corpse also despawn after 120 minutes unless picked up. Destroyed, eaten or used-up items free their share at once.

## Vehicles

### The first roll and restarts

When the server has no vehicles at all, every vehicle spawn point is rolled once (4 % chance per point by default, then the vehicle type's own spawn chance, see [Vehicles](Vehicles)). The number of vehicles that results is the fleet capacity. From then on, restarts rebuild the vehicles from the database, where they were, with their fuel, damage and trunk contents.

### Refill

Every 5 minutes the fleet earns new vehicles by the same rule as loot: 10 % of the deficit (capacity minus vehicles alive) per hour, at least 2 % of the capacity per hour, fractions carried over. A new vehicle is placed on a random spawn point that:

- is off cooldown;
- has no vehicle still standing on it;
- has no player within 150 m.

The vehicle type is still drawn with its own spawn chance, so common types return far more often than rare ones.

### Cooldown of a spawn point

A spawn point cools down for 6 hours, give or take up to a third (about 4 to 8 hours), when:

- a vehicle spawns on it;
- its vehicle explodes while still at the point;
- its vehicle is driven more than 100 m away from it (checked once a minute).

### Abandoned vehicles and wrecks

- A vehicle that has been driven away from its spawn point and then **not used for 3 days** is removed, with its trunk and everything inside. Using it means getting in, opening its trunk, hitching it as a trailer, or using or standing in the walk-in Airstream.
- A vehicle that never left its spawn point is not removed by this rule.
- A wrecked (exploded) vehicle disappears 30 seconds later.
- Parked vehicles count against the capacity while they exist, so keeping many cars slows new spawns for everyone.

## Other respawns

These do not use the scarcity budget:

- **Boxes, crates and bags** that are part of the map are refilled every 15 minutes at any spot that has lost its item, unless a player is within 60 m. See [Containers & Bags](Containers-and-Bags).
- **Trees** felled with a [Chainsaw](Melee-Weapons) grow back 3 weeks later, including across restarts.
- **Workbenches and other fixed machines** that are taken down come back; see [Workbench](Workbench) and [Machines](Machines).
- **Supply drops and weapons caches** follow their own timers and player counts and do not count against any zone capacity; see [Supply Drops](Supply-Drops).
