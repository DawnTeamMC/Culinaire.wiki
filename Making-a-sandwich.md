![](https://raw.githubusercontent.com/DawnTeamMC/DawnTeamMC/master/common_expansion/foodstuffs/screenshots/sandwich_craft.png "Craft recipe of the sandwich")

Sandwiches can be crafted with a piece of bread in the middle top and middle bottom slots with a maximum of 3 food ingredients in the middle row.

_Notice: the items that can be used as bread are defined in the `c:sandwich/bread` item tag. It only contains the Minecraft bread by default._

# Ingredients

Almost all food items can be used as sandwich ingredients, except for a bunch of them, defined in the `c:sandwich/blacklist` item tag.

_By default, the `c:sandwich/blacklist` item tag contains the `c:sandwich/bread` tag, sandwiches, stews, soups, pies, salads and mashed potatoes._

An empty sandwich gives 5 hunger points. An ingredient in a sandwich will restore its original hunger points and hunger saturation points divided by 3.

However, some ingredients are good complements to eachother and can make them restore more hunger when they are put together in a sandwich. Divide each ingredients hunger and hunger saturation points by 3, sum them up and divide the result by 2 to get the points restored by those ingredients.

| Ingredient             | Complement     |
| ---------------------- | -------------- |
| Apple                  | Chocolate      |
| Chicken                | Honey Bottle   |
| Steak                  | Cheese         |
| Enchanted Golden Apple | Beetroot       |
| Golden Apple           | Dried Kelp     |
| Marshmallow            | Chocolate      |
| Marshmallow            | Honey Bottle   |
| Rabbit                 | Beetroot       |
| Spider Eye             | Chocolate      |
| Tomato                 | Cheese         |
| Tomato                 | Lettuce        |
| Tomato                 | Cooked Chicken |

# Examples

A sandwich with an apple (4 hungers points), a tomato (3) and a chocolate piece (2) will restore 5 hunger points.<br>The used formula is (4 / 3 + 2 / 3) x 2 + 3 / 3.

A sandwich with rabbit (3), a golden carrot (6) and cheese (4) will restore 4 hunger points.<br>The used formula is 3 / 3 + 6 / 3 + 4 / 3.