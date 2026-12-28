# Drinking Flask parity

- **Upstream:** `https://github.com/ThePotatoArchivist/DrinkingFlask`, commit `2125c5c91346fa1693d539dbcedbc60783a100e9`
- **Target:** Minecraft `26.4.1`, Marrow SDK `^0.3.18`
- **Mod id and namespace:** `drinkingflask`, as upstream.

## Features

| Upstream | Here |
|---|---|
| Drinking flask and phantom flask, stack to 1 | Same |
| 16 places; potions and milk take 2 | Same, fixed; upstream's `flask_capacity` component and two item tags cannot be changed by a data pack |
| Takes the tag `can_pour_into_flask` and anything drunk | Eight vanilla drinks only: there is no operation that lets a player consume a stored stack, so this mod gives each effect itself |
| Stored drinks keep all their data | Same, `minecraft:container`; a pour is refused unless the stored copy reads back identical |
| Pour from the other hand, or click in the inventory, bottle or bowl comes back | Same |
| Creative players keep the drink | Same |
| Drink for 2 seconds, one random drink | Same; a click on a block that does nothing also drinks |
| Food, potion effects, milk, honey, suspicious stew, ominous bottle | Same, `drink.blood` |
| Advancement and statistic of the inner drink | Not here |
| Drinking particles and sound | Sound only |
| Fill sound `drinkingflask:item.drinking_flask.fill` | `minecraft:item.bottle.fill`, the same sound files; its subtitle is vanilla's |
| Tooltip count, phantom flask shows the drinks | Same, `on_item_tooltip` |
| Blue item bar | Same colour; the width is in proportion to the places taken |
| Creative tab after the bundle | Same |
| Recipes and recipe advancements | Same |

## Item safety

A pour takes the drink, then swaps the flask, all inside one server call; if the swap fails the drink goes back.
In the inventory both stacks change in one atomic click result. A finished drink leaves the flask before it takes
effect. A flask whose contents cannot all be read is never written.
