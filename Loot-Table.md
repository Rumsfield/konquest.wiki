> Updated for 1.9.0

# Konquest Loot Tables

Chest loot in town monuments and ruins is randomly chosen from lists of items in the [`loot.yml`](https://github.com/Rumsfield/konquest/wiki/Configuration#lootyml) config file. You can modify these lists to customize the items that spawn in loot chests. There are 3 categories of items: regular items, potion bottles, and enchanted books.

These are the different lists of loot tables in the loot.yml file.
| Loot Table | Used For | Description |
| --- | --- | --- |
| `loot` | Monuments | The default loot for town monuments.
| `loot_special` | Monuments | Loot for each villager profession chosen by town trade specializations.
| `loot_custom` | Monuments | Loot used for custom settings in monument templates. Use the command `/k admin monument loot (monument) (name)` to set the custom loot table used for specific monument templates, which are applied to all kingdom towns using the template.
| `ruins` | Ruins | The default loot for ruins.
| `ruins_custom` | Ruins | Loot used for custom settings in ruins. Use the command `/k admin ruin loot (ruin) (name)` to set the custom loot table used for specific ruins.

## Town Monument Loot
This table shows the default item drops for monument loot chests. Konquest will periodically (`core.monuments.loot_refresh`) place a number (`core.monuments.loot_count`) of items from this table into each monument loot chest. The loot table is configurable, and defined in the [loot.yml](https://github.com/Rumsfield/konquest/wiki/Configuration#lootyml) configuration file. The probability of an entry being picked is equal to its weight divided by the sum of all entry's weights, times 100. For example, Gold Ingot with weight of 4 has a 100*(4/150) = 2.67%.


| Item | Amount | Weight |
| --- | --- | --- |
| **Items** |
| Gold Ingot | 18 | 4 |
| Iron Ingot | 36 | 4 |
| Diamond | 4 | 2 |
| Emerald | 12 | 2 |
| Coal | 64 | 6 |
| Gunpowder | 24 | 2 |
| Blaze Rod | 8 | 2 |
| Nether Wart | 8 | 2 |
| Glowstone Dust | 12 | 2 |
| Bottle o' Enchanting | 5 | 2 |
| Cooked Beed | 8 | 6 |
| Cooked Porkchop | 8 | 6 |
| Cooked Chicken | 8 | 6 |
| Bread | 16 | 4 |
| Saddle | 1 | 4 |
| Iron Horse Armor | 1 | 3 |
| Golden Horse Armor | 1 | 3 |
| Diamond Horse Armor | 1 | 2 |
| Ender Pearl | 4 | 4 |
| Watermelon | 4 | 5 |
| Pumpkin | 4 | 5 |
| Book | 6 | 5 |
| Name Tag | 1 | 5 |
| Cobweb | 4 | 2 |
| Egg | 8 | 4 |
| Fireworks | 4 | 2 |
| Carrot on a Stick | 1 | 2 |
| **Potions** |
| Potion of Swiftness | 1 | 4 |
| Potion of Regeneration | 1 | 4 |
| Potion of Healing| 1 | 4 |
| Potion of Leaping| 1 | 4 |
| Potion of Slow Falling| 1 | 4 |
| Potion of Fire Resistance| 1 | 4 |
| **Enchanted Books** |
| Power | 1 | 2 |
| Flame | 1 | 2 |
| Punch | 1 | 2 |
| Sharpness | 1 | 2 |
| Bane of Arthropods | 1 | 2 |
| Smite | 1 | 2 |
| Efficiency | 1 | 2 |
| Unbreaking | 1 | 2 |
| Fire Aspect | 1 | 2 |
| Knockback | 1 | 2 |
| Luck of the Sea | 1 | 2 |
| Protection | 1 | 2 |
| Projectile Protection | 1 | 2 |
| Sweeping Edge | 1 | 2 |
| Thorns | 1 | 2 |

## Specifying Potions
In the loot.yml file, you can put any potion into the loot table. The name of the potion must match the [PotionType](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/potion/PotionType.html) name for the API version of your server. For example, to put a Fire Resistance potion into the loot table, use the name `FIRE_RESISTANCE`.

## Specifying Enchanted Books
In the loot.yml file, you can put enchanted books into the loot table. The name of the enchantment must match the [Enchantment](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/enchantments/Enchantment.html) name for the API version of your server. For example, in a Minecraft 1.21 server, you would specify `AQUA_AFFINITY` for an enchanted book with Aqua Affinity. However in a 1.19.4 server, you would specify `WATER_WORKER`. Although, you can use newer enchantment names from the latest API, and Konquest will attempt to match the names to the appropriate version.