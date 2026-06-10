# LootTable

A LootTable is a weighted, randomised pool of items — for dungeon chests, mob drops, crate rewards. BlobLib reads them from JSON files (the same general shape as vanilla loot tables) and can drop the loot in the world, fill an inventory, or hand you the items to distribute yourself.

## Quick start

Create `plugins/BlobLib/LootTable/dungeon_chest.json`:

```json
{
  "pools": [
    {
      "rolls": 3,
      "entries": [
        {
          "type": "minecraft:item",
          "name": "minecraft:diamond",
          "weight": 1,
          "functions": [
            { "function": "minecraft:set_count", "count": { "min": 1, "max": 3 } }
          ]
        },
        {
          "type": "minecraft:item",
          "name": "minecraft:iron_ingot",
          "weight": 5
        },
        {
          "type": "minecraft:empty",
          "weight": 10
        }
      ]
    }
  ]
}
```

The file name (without `.json`) is the table's key: `dungeon_chest`. Each of the 3 rolls picks one entry by weight — here iron is 5× more likely than diamond, and most rolls produce nothing.

## Dropping custom items

Use your [TranslatableItem](TranslatableItem)s as loot with the `bloblib:translatableitem` entry type:

```json
{
  "type": "bloblib:translatableitem",
  "name": "magic_sword",
  "weight": 1
}
```

## Using it from code

```java
BlobLibLootAPI api = BlobLibLootAPI.getInstance();

// Drop loot in the world
api.spawn(chestLocation, "dungeon_chest");

// Fill a chest/inventory, localizing translatable items
api.giveToInventory(chest.getInventory(), "dungeon_chest", player.getLocale());

// Just generate the items and decide yourself
Collection<ItemStack> loot = api.generateLoot("dungeon_chest", "en_us");
```

## Full reference

[docs/data-asset/loot-table.md](https://github.com/anjoismysign/BlobLib/blob/master/docs/data-asset/loot-table.md). Ready-made examples: [docs/data-asset/examples](https://github.com/anjoismysign/BlobLib/tree/master/docs/data-asset/examples).
