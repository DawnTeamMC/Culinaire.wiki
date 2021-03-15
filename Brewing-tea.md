# Tea Bag

![](https://raw.githubusercontent.com/DawnTeamMC/DawnTeamMC/master/common_expansion/foodstuffs/screenshots/tea_bag_craft.png "Craft recipe of the tea bag")

Tea bags can be crafted with a piece of paper, a piece of string and up to 3 ingredients. Using different ingredients will result in different tea types with different flavors and strenghts.

# Kettle

![](https://raw.githubusercontent.com/DawnTeamMC/DawnTeamMC/master/common_expansion/foodstuffs/screenshots/kettle_brewing.png "Interface of a kettle")

In order to brew your tea bag into a bottle of water, follow those steps:
1. Craft a **kettle**.
2. Pour some water into the kettle by **right-clicking** the block with a bottle or a bucket of water.
3. **Heat up** the kettle by placing a warm block or liquid (magma block, lava, campfire, etc...) right next to it.
4. Put the tea bag **into the kettle**.
5. Wait for the tea bag to **infuse** with the water.
6. **Right click** the kettle with an **empty bottle** to **fill** it up with the contained tea.

# Ingredients

The ingredients are defined in the `c:tea_ingredients/FLAVOR/STRENGHT` tags, with `FLAVOR` and `STRENGHT` corresponding to the flavor and strenght of the tea type given by the said ingredient(s).

# Tea Types

| Flavor  | Effect                                                                                    |
| ------- | ----------------------------------------------------------------------------------------- |
| Sweet   | [Fulfillment](https://github.com/DawnTeamMC/DawnAPI/wiki/Effects#Fulfillment)             |
| Umami   | [Resistance](https://github.com/DawnTeamMC/DawnAPI/wiki/Effects#Resistance)               |
| Salty   | [Guard](https://github.com/DawnTeamMC/DawnAPI/wiki/Effects#Guard)                         |
| Sour    | [Poison Resistance](https://github.com/DawnTeamMC/DawnAPI/wiki/Effects#Poison-Resistance) |
| Bitter  | [Foresight](https://github.com/DawnTeamMC/DawnAPI/wiki/Effects#Foresight)                 |
| Shining | Glowing                                                                                   |
| Gloopy  | Teleports upon consuming                                                                  |

For proper status effects, the strenght of the flavor will multiply the lenght (20s) of the effect by 1 (weak), 2 (normal) or 3 (strong)
