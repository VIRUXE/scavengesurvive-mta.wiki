# Repairing & Locks

Tools you hold are used at a vehicle by standing next to it and pressing the interact key (`F`). Where you stand matters: the front is the bonnet (repairs), the driver's side (left) is the door lock, and the rear is the trunk. See [Vehicles](Vehicles) for the rest and [Tools](Tools) for the tools themselves.

## Repairing

![Wrench](images/items/18633_gtasawrench1.png) ![Screwdriver](images/items/18644_screwdriver1.png) ![Hammer](images/items/18635_gtasahammer1.png)

Stand at the front of the vehicle with the right tool in your hands and press `F`. The bonnet opens and after 3 seconds (shorter with the Repair [skill](Skills)) the vehicle gains 150 health, up to a field-repair limit of 990 out of 1000. The tool you need depends on how damaged it is, and it changes as it heals, so you repair in stages:

| Vehicle health | Tool |
|:--|:--|
| under 450 (very broken) | Wrench |
| 450 to 649 | Screwdriver |
| 650 to 799 | Hammer |
| 800 to 989 | Wrench |
| 990 and over | fully repaired |

The wrong tool says *You need another tool*. When you get into the driver's seat a tip tells you how broken the vehicle is. Under 450 health the engine can cut out at speed, and under 300 it will not run at all.

- **Tyres**: hold a Wheel and stand by a burst or missing tyre (not at the rear). The nearest damaged tyre is replaced and the Wheel is used up.
- **Headlights**: hold a Headlight at the front. A broken light is replaced and the item is used up.

## Locks

A vehicle is in one of three states:

| State | Meaning |
|:--|:--|
| Unlocked | Anyone can get in and open the trunk |
| Locked | A plain lock, set when the vehicle spawned damaged or when someone locks it from inside. *Door locked, use a Crowbar* |
| Custom lock | Locked with a Locksmith Kit or a Lock and Chain. *Door locked with custom lock* |

A locked vehicle cannot be entered and its trunk will not open.

### Breaking in

Stand at the driver's door (or the rear for the trunk) and press `F` with the tool in your hands. A 3 second bar runs, then the lock is broken: the vehicle is unlocked, any key made for it stops working, and a keypad on it is removed.

| Tool | Breaks |
|:--|:--|
| ![Crowbar](images/items/18634_gtasacrowbar1.png) Crowbar | A plain lock only. A custom lock *cannot be broken* with it |
| ![Electronic Lockpick](images/items/1952_turn_arm_r.png) Electronic Lockpick | Any lock |

The Electronic Lockpick is made at a [Workbench](Workbench).

### Locksmithing

![Locksmith Kit](images/items/1210_briefcase.png) ![Key](images/items/11746_doorkey1.png)

- **Locksmith Kit**: hold it at the driver's door of an unlocked or plainly locked vehicle that has doors and press `F`. After 3 seconds the kit is used up, the vehicle gets a custom lock and you are handed a **Key** cut to it. A vehicle that already has a custom lock is refused (*already locked*), as are vehicles without doors.
- **Key**: hold the matching key at the driver's door and press `F` to lock or unlock. A key for another vehicle says it doesn't fit, a blank key says it is not cut. Extra copies are made by [Constructing](Constructing) a key copy.
- **Lock and Chain**: the lock for vehicles with no doors (bikes, quads, boats, open vehicles), which a kit refuses. First combine it with a Locksmith Kit to cut it ([Combining](Combining)); an uncut one says *has no key*. It then shows as *Lock and Chain (Cut)*. Use it at the vehicle like a kit: it is used up and you get a Key. It does not work on vehicles with doors.
- **Locksmith Kit** itself is made at a [Workbench](Workbench) from a Key and a Motor.

### From inside

Any occupant can lock or unlock a vehicle without a key with `/lock` or the vehicle Sub-mission control (see [Controls](Controls)). The vehicle gets the custom lock if it already has a key, the plain lock if not.

### Caravan doors

The walk-in Airstream trailer has its lock at its door. Keys, kits, chains and break-in tools work within reach of the door, inside or outside. A [Keypad](Keypads) or Advanced Keypad can be fitted to the door (a 6 second job at the door, the item is used up) and then takes a four digit code.

## Armour and welding

Metal [defences](Defences) can be fitted to the Airstream trailer and welded on, so that its door cannot be forced.

- **Attach**: hold a defence at the trailer and press `F`; a ghost shows where it will sit. `F` fixes it, `N` cancels. Only metal panels, gates and the Crate and Ship Doors can be welded on.
- **Weld**: lay a Welder on the ground, tap `F` at it to take its torch (hold `F` to pick the Welder up) and press `F` at an attached panel. A weld takes 8 seconds and uses welding gas, hooked up from a Gas Cylinder or Gas Bottle lying within 2.5 m of the Welder, and fuel from a Generator within 8 m (see [Machines](Machines)).
- **Fortified**: while a panel is welded on the trailer cannot be destroyed, and the Crowbar and Electronic Lockpick are refused at the door.
- **Remove**: a Crowbar pries off an unwelded panel in 3 seconds. An Angle Grinder takes a welded panel off in six 20 second passes, each using a Tool Battery charge and wearing a Grinding Disc.
