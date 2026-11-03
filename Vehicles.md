# Vehicles

![Bobcat](images/vehicles/422_bobcat.png)

Cars, trucks, bikes, boats and a few aircraft are scattered around the map. They are the fastest way to travel and their trunks carry a lot, but they need [fuel](Fuel), can be damaged and [repaired](Repairing-and-Locks), and may be locked.

## Driving

| Key | In a vehicle |
|:--|:--|
| `Y` | Start or stop the engine (driver) |
| `N` | Lights on or off |
| `R` | Radio, see [Radio](Radio) |
| Vehicle secondary fire (`Ctrl` / `Num 0` by default) | Hitch or drop a trailer (driver of a vehicle with a hitch) |
| `/lock` or the Sub-mission control | Lock or unlock from inside |

All keys can be rebound in the MTA settings, see [Controls](Controls). You cannot get in while carrying a bulky item (a wheel, a panel, a box) or while you are busy repairing or refuelling.

The engine will not start with an empty tank or when the vehicle is badly broken (health under 300). Below 450 health the engine can cut out while you drive faster than 30 km/h, more often the worse the damage. With the engine running the tank slowly drains, quicker at speed and at each type's own consumption; an empty tank stops the engine.

## EMPs and car batteries

An [EMP](Explosives) switches engines off within 12 m. Its new battery effect also drains an installed Car Battery to 0% and turns the headlights off. The car cannot restart until you fit a charged replacement; taking the flat battery out and reinstalling it does not restore its charge. The flat charge survives a normal server restart. See [Explosives](Explosives) for the battery effect’s rollout status.

## Types and spawning

Every vehicle belongs to a **group** (Civilian, Industrial, Medical, Military, Police or Unique), a **type** (car, truck, motorbike, pushbike, helicopter, plane or boat) and a size (small, medium or large). Spawn points are tied to a group and to the types and sizes allowed there. Each type has its own **spawn chance**: the percentage that a given vehicle is allowed when a spawn point picks it. Rare types such as the Rhino are almost never seen.

- Each spawn point has only a small chance to hold a vehicle (4 % by default).
- Nearly every vehicle is found damaged (health mostly 300 to 500 out of 1000), with panels, doors, lights and tyres broken at random.
- Nearly every tank is almost empty; about one vehicle in ten holds more than a litre or so.
- A vehicle with a damaged door and a tank is locked half of the time.
- A vehicle that has been driven away from its spawn point and left alone for 3 days is removed. New vehicles do not come back on restart but through a scarcity system: every 5 minutes the server earns a share of the missing vehicles and places them on cooled-down, free spawn points at least 150 m from any player. A vehicle you park still counts against the total. See [Loot & Respawn](Loot-and-Respawn) for the numbers.

## Trunk

Walk to the rear of an unlocked vehicle and press `F` to open the trunk. It works like a [container](Containers-and-Bags): the number of slots in the table below is counted in item sizes ([Item Sizes](Item-Sizes)). A locked trunk can be broken open, see [Repairing & Locks](Repairing-and-Locks). A trunk of 0 slots means the vehicle has none.

## Trailers

A truck with a hitch can tow a trailer of the same size class: the small hitch (cars and pickups such as the Bobcat, Patriot or Yosemite) tows the small Trailer and Airstream, the Linerunner's large hitch tows the Articulated trailer. Back up next to the trailer and press the secondary fire key; press it again to drop it. The Airstream is a walk-in caravan: open its door with `F`, lock it with a key or lock tool at the door, and see [Defences](Defences) and [Keypads](Keypads) for protecting it. Some standing trailers in the world can also be entered; see [Houses & Trailers](Houses-and-Trailers).

## Overheating

The Rhino's gun overheats. With the engine running every shot adds 20 heat, which cools by 10 a second when you stop. You are warned above 32 and the vehicle blows up above 40, so fire in short bursts.

## All vehicles

Fuel tank is in litres, trunk in slots, spawn chance in percent.

<!-- table:vehicles -->
|  | Vehicle | Type | Group | Fuel tank | Trunk slots | Spawn chance |
|:--|:--|:--|:--|--:|--:|--:|
| ![](images/vehicles/472_coastg.png) | Coastguard | boat | Police | 120 L | 24 | 35 |
| ![](images/vehicles/473_dinghy.png) | Dinghy | boat | Civilian | 81 L | 10 | 64 |
| ![](images/vehicles/595_launch.png) | Launch | boat | Military | 213 L | 26 | 40 |
| ![](images/vehicles/484_marquis.png) | Marquis | boat | Civilian | 900 L | 100 | 50 |
| ![](images/vehicles/453_reefer.png) | Reefer | boat | Civilian | 245 L | 48 | 60 |
| ![](images/vehicles/446_squalo.png) | Squalo | boat | Civilian | 50 L | 28 | 20 |
| ![](images/vehicles/454_tropic.png) | Tropic | boat | Civilian | 260 L | 44 | 55 |
| ![](images/vehicles/539_vortex.png) | Vortex | boat | Unique | 45 L | 4 | 0.1 |
| ![](images/vehicles/485_baggage.png) | Baggage | car | Industrial | 14.5 L | 8 | 35.5 |
| ![](images/vehicles/496_blistac.png) | Blista Compact | car | Civilian | 40 L | 38 | 68 |
| ![](images/vehicles/504_bloodra.png) | Bloodring Banger | car | Unique | 65 L | 32 | 0.5 |
| ![](images/vehicles/542_clover.png) | Clover | car | Civilian | 62 L | 34 | 75 |
| ![](images/vehicles/480_comet.png) | Comet | car | Civilian | 50 L | 20 | 10 |
| ![](images/vehicles/573_duneride.png) | Doomride | car | Unique | 180 L | 80 | 0.5 |
| ![](images/vehicles/418_moonbeam.png) | Moonbeam | car | Civilian | 60 L | 65 | 30 |
| ![](images/vehicles/596_copcarla.png) | Police Car | car | Police | 78 L | 42 | 80 |
| ![](images/vehicles/597_copcarsf.png) | Police Car | car | Police | 70 L | 42 | 80 |
| ![](images/vehicles/598_copcarvg.png) | Police Car | car | Police | 75 L | 42 | 80 |
| ![](images/vehicles/479_regina.png) | Regina | car | Civilian | 74 L | 48 | 75 |
| ![](images/vehicles/475_sabre.png) | Sabre | car | Civilian | 60 L | 24 | 17 |
| ![](images/vehicles/475_sabre.png) | Scimitar | car | Unique | 56 L | 24 | 3.3 |
| ![](images/vehicles/405_sentinel.png) | Sentinel | car | Civilian | 58.8 L | 42 | 78 |
| ![](images/vehicles/560_sultan.png) | Sultan | car | Civilian | 65 L | 40 | 15 |
| ![](images/vehicles/549_tampa.png) | Tampa | car | Civilian | 58 L | 38 | 64 |
| ![](images/vehicles/487_maverick.png) | Maverick | helicopter | Civilian | 240 L | 32 | 1 |
| ![](images/vehicles/447_seaspar.png) | Seasparrow | helicopter | Civilian | 96 L | 10 | 0.31 |
| ![](images/vehicles/462_faggio.png) | Faggio | motorbike | Civilian | 8 L | 10 | 45 |
| ![](images/vehicles/463_freeway.png) | Freeway | motorbike | Civilian | 19 L | 15 | 8 |
| ![](images/vehicles/523_copbike.png) | HPV1000 | motorbike | Police | 60 L | 15 | 45 |
| ![](images/vehicles/468_sanchez.png) | Sanchez | motorbike | Civilian | 10 L | 8 | 15 |
| ![](images/vehicles/586_wayfarer.png) | Wayfarer | motorbike | Civilian | 47 L | 15 | 10 |
| ![](images/vehicles/476_rustler.png) | Rustler | plane | Civilian | 88 L | 15 | 0.8 |
| ![](images/vehicles/510_mtbike.png) | Mountain Bike | pushbike | Civilian | 0 L | 2 | 8 |
| ![](images/vehicles/578_dft30.png) | APC-30 | truck | Unique | 60 L | 0 | 0.1 |
|  | Airstream | truck | Civilian | 0 L | 0 | 3 |
| ![](images/vehicles/416_ambulan.png) | Ambulance | truck | Medical | 80 L | 70 | 30 |
| ![](images/vehicles/591_artict3.png) | Articulated | truck | Industrial | 0 L | 100 | 1 |
| ![](images/vehicles/424_bfinject.png) | BF Injection | truck | Civilian | 40 L | 24 | 15 |
| ![](images/vehicles/568_bandito.png) | Bandito | truck | Unique | 48 L | 15 | 0.1 |
| ![](images/vehicles/433_barracks.png) | Barracks | truck | Military | 200 L | 100 | 3 |
| ![](images/vehicles/422_bobcat.png) | Bobcat | truck | Civilian | 60 L | 40 | 76 |
| ![](images/vehicles/498_boxville.png) | Boxville | truck | Industrial | 75 L | 70 | 55 |
| ![](images/vehicles/578_dft30.png) | DFT-30 | truck | Industrial | 60 L | 0 | 35 |
| ![](images/vehicles/573_duneride.png) | Duneride | truck | Civilian | 180 L | 85 | 10 |
| ![](images/vehicles/427_enforcer.png) | Enforcer | truck | Police | 90 L | 64 | 10 |
| ![](images/vehicles/528_fbitruck.png) | FBI Truck | truck | Police | 80 L | 45 | 3 |
| ![](images/vehicles/407_firetruk.png) | Firetruck | truck | Medical | 115 L | 65 | 0.5 |
| ![](images/vehicles/455_flatbed.png) | Flatbed | truck | Industrial | 70 L | 100 | 15 |
| ![](images/vehicles/579_huntley.png) | Huntley | truck | Civilian | 70 L | 50 | 57 |
| ![](images/vehicles/508_journey.png) | Journey | truck | Civilian | 60 L | 76 | 10 |
| ![](images/vehicles/403_linerun.png) | Linerunner | truck | Industrial | 120 L | 12 | 5 |
| ![](images/vehicles/500_mesa.png) | Mesa | truck | Civilian | 77 L | 48 | 70 |
| ![](images/vehicles/470_patriot.png) | Patriot | truck | Military | 94 L | 50 | 22 |
| ![](images/vehicles/489_rancher.png) | Rancher | truck | Civilian | 110 L | 52 | 44 |
| ![](images/vehicles/599_copcarru.png) | Ranger | truck | Police | 110 L | 48 | 30 |
| ![](images/vehicles/432_rhino.png) | Rhino | truck | Military | 1900 L | 12 | 0.01 |
| ![](images/vehicles/515_rdtrain.png) | Roadpain | truck | Unique | 210 L | 0 | 1.4 |
| ![](images/vehicles/440_rumpo.png) | Rumpo | truck | Industrial | 55 L | 80 | 45 |
| ![](images/vehicles/543_sadler.png) | Sadler | truck | Civilian | 60 L | 40 | 34 |
| ![](images/vehicles/495_sandking.png) | Sandking | truck | Unique | 120 L | 46 | 3.5 |
| ![](images/vehicles/578_dft30.png) | Steamroller | truck | Unique | 60 L | 0 | 0.1 |
| ![](images/vehicles/611_utiltr1.png) | Trailer | truck | Industrial | 0 L | 50 | 20 |
| ![](images/vehicles/403_linerun.png) | Truckfort | truck | Unique | 265 L | 76 | 1.1 |
| ![](images/vehicles/583_tug.png) | Tug | truck | Industrial | 10 L | 8 | 10 |
| ![](images/vehicles/478_walton.png) | Walton | truck | Civilian | 60 L | 46 | 40 |
| ![](images/vehicles/456_yankee.png) | Yankee | truck | Industrial | 60 L | 80 | 40 |
| ![](images/vehicles/554_yosemite.png) | Yosemite | truck | Civilian | 60 L | 44 | 70 |
<!-- /table:vehicles -->
