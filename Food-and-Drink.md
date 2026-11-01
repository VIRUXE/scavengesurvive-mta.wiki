# Food and Drink

Eating and drinking raise your hunger value (0 to 100, shown on the HUD and in the inventory as `Hunger`). Below 20 you start to lose health, see [Health](Health).

## Eating

Hold food in your hands and press the interact key (`F`), or choose `Use` on it in the inventory. The whole item is eaten at once and used up, and you gain its bites times its food per bite in one go.

<!-- table:food -->
| Food | Bites | Food per bite | Can be cooked | Infects when raw |
|:--|--:|--:|:--|:--|
| Meat | 8 | 18.12 | yes | yes |
| Pizza | 6 | 18.5 | yes | no |
| Pizza | 6 | 18.3 | yes | no |
| Meat | 6 | 16.7 | yes | yes |
| Pizza Box | 6 | 16.5 | yes | no |
| Hotdog | 4 | 18 | yes | yes |
| Burger | 4 | 17.5 | yes | no |
| Burger | 4 | 16.25 | yes | yes |
| Burger | 4 | 16.25 | yes | no |
| Loaf of Bread | 10 | 6.32 | yes | no |
| Fishy Fingers | 10 | 6.3 | yes | no |
| Taco | 4 | 13.75 | yes | no |
| Ice Cream | 12 | 4.1 | no | no |
| Ice Cream Bars | 12 | 3.9 | no | no |
| Ham | 6 | 6.12 | yes | yes |
| Wrapped Meat | 4 | 6.7 | yes | yes |
| Steak | 4 | 6.49 | yes | yes |
| Fish | 4 | 4.5 | yes | yes |
| Green Apple | 4 | 4.5 | no | no |
| Orange | 4 | 4.5 | no | no |
| Red Apple | 4 | 4.5 | no | no |
| Banana | 3 | 5.5 | no | no |
| Lemon | 4 | 4 | no | no |
| Cereal | 6 | 2.2 | no | no |
| Cereal | 6 | 2.2 | no | no |
| Bread | 5 | 2.34 | yes | no |
| Tomato | 3 | 3 | yes | no |
| Cake Slice | 1 | 2.5 | yes | no |
<!-- /table:food -->

![Burger](images/items/2703_cj_burg_1.png) ![Hotdog](images/items/19346_hotdog01.png) ![Meat](images/items/2804_cj_meat_1.png)

### Raw and cooked food

Food that can be cooked is labelled `(Uncooked)` or `(Cooked)` in its name.

- Eating uncooked food gives only **70 %** of its food value.
- Foods marked "Infects when raw" above also give you a [food infection](Infection).
- Cooked food, and food that cannot be cooked, is always eaten at full value and never infects.

With uncooked food in your hands next to a Campfire or Barbecue, `F` puts it on the fire instead of eating it. A Campfire cooks in 60 seconds and a Barbecue in 30. See [Campfire and BBQ](Campfire-and-BBQ).

## Drinking

Hold a drink container (a Bottle, a Can, a Milk Carton, a Petrol Can and so on) and hold `F`. Each sip takes 1 second and 0.2 litres; keep holding to keep drinking. Letting go or moving stops it, and an empty container says it is empty. The container's name shows what is inside: `Bottle (Water 0.4/0.50)` or `Bottle (Empty)`.

Hunger gained per sip:

| Liquid | Hunger per sip |
|:--|--:|
| Orangeade | 2.5 |
| Milk, Lemon Juice, Lemonade | 2.1 |
| Protein Powder | 4.5 |
| Orange Juice, Apple Juice | 1.0 |
| Sugar | 0.8 |
| Water | 0.5 |
| Red or White Wine | 0.4 |
| Champagne | 0.2 |
| Whiskey, Carbonated Water, Baking Soda | 0.1 |

Not everything that fills a container is drinkable. Some liquids **cost** hunger:

| Liquid | Hunger per sip |
|:--|--:|
| Petrol, Diesel, Oil | -8 |
| Ethanol | -44.1 |
| Sea Water | -50 |
| Turpentine, Hydrochloric Acid, Thermite Mix | -101 |

Hunger cannot go below 0, but a large penalty empties it at once and may start you starving.
