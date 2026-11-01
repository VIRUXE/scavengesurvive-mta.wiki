# Inventory

Open the inventory with `I` (rebindable in MTA's key settings). It is the screen where you manage everything you carry.

## Layout

- **Centre:** a list of the items in your inventory. Each row reads `[size]Name`; free slots read `<Empty>`.
- **Left:** the Health Status panel: wounds per body part, `Bleed`, `Hunger`, any [infection](Infection) and active [drugs](Drugs), and your chance of being knocked unconscious.
- **Right:** six equipment tiles with a live preview of what is in them: `HEAD`, `FACE`, `HAND`, `HOLSTER`, `TORSO` and `BACK`. Click a filled tile to take the item off, or click an empty tile while holding a matching item to put it on. Clicking `BACK` switches to the contents of the worn bag. See [Clothes and Hats](Clothes-and-Hats) and [Holster](Holster).
- Extra rows at the bottom of the list: your worn bag (`Small Bag >`, `Backpack >` ...), `Skills` (see [Skills](Skills)) and `Radio` (see [Radio](Radio)). Opening a vehicle trunk or a container shows its contents next to yours.

## Capacity

Your inventory has **6 slots**. Every item takes as many slots as its size (a size 3 item takes 3 slots); see [Item Sizes](Item-Sizes) and [Item Catalogue](Item-Catalogue). Items too big to put away, such as large crates, can only be carried in your hands, a vehicle or a box.

A worn bag adds its own slots. When your inventory is full, items go into the bag; see [Containers and Bags](Containers-and-Bags) for the sizes.

## Hands

You hold one item at a time. Press `F` to pick up the item at your feet into your hands. Then:

| Key | Action |
|:--|:--|
| `Y` | Put away: into the inventory, then the bag if the inventory is full. A holsterable weapon is holstered, a bag is put on |
| `N` | Drop the item. With another player within 1.5 m the item is handed to them instead |
| `N` (hold 300 ms) | Unload a firearm and drop its ammunition tin |
| `N` with empty hands | Take off your worn bag into your hands |
| `Y` with empty hands | Draw your holstered weapon |

If the item does not fit, you keep it in your hands and are told the inventory is full.

## Inventory actions

Choose a row to get a list of actions:

- **Equip** takes the item into your hands.
- **Use** uses it where it is, for example to eat food.
- **Wear** puts on a hat, mask, armour, holsterable weapon or clothes.
- **Combine** is shown when you hold something: see [Combining](Combining).
- Move actions send the item to or from the open bag, trunk or container.

## Dropping everything

`/dropall` drops everything you carry, wear and hold on the ground around you and raises your hands, without killing you. When you die, the same happens.

Items land in a ring of 9 spots, 1.5 m around you, one every 40 degrees; beyond nine items they share spots. A worn bag keeps its contents. A death also leaves a Clothes item holding the skin you died in, and a body. Items dropped by a death disappear after a while, like loot, if nobody picks them up.
