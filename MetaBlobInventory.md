# MetaBlobInventory

A MetaBlobInventory is a [BlobInventory](BlobInventory) with grouping superpowers. It adds:

- a `Type` on the inventory — inventories sharing a type are grouped into a "shard" you can iterate (e.g. all `SHOP` menus);
- a `Meta` / `SubMeta` label on each button — so code can ask "which category does this button belong to?".

Use it for tabbed menus, quest logs, categorised shops — anywhere buttons mean different things depending on their group.

## Quick start

Create `plugins/BlobLib/MetaBlobInventory/quest_menu.yml`. It looks exactly like a BlobInventory, plus the extra fields:

```yaml
Title: '&6Quest Menu'
Size: 54
Type: QUEST
Buttons:
  daily_tab:
    ItemStack:
      Material: CLOCK
      DisplayName: '&e&lDaily Quests'
    Slot: '46'
    Meta: 'tab_daily'

  kill_zombies:
    ItemStack:
      Material: ZOMBIE_HEAD
      DisplayName: '&aKill 10 Zombies'
    Slot: '10'
    Meta: 'quest_daily'
    SubMeta: 'combat'
```

Everything else — permissions, prices, actions, locales — works exactly as in [BlobInventory](BlobInventory).

## Using the groups from code

**Find which group a clicked slot belongs to:**

```java
MetaBlobInventory inventory = BlobLib.getInstance().getInventoryManager()
        .cloneMetaInventory("quest_menu", player.getLocale());
inventory.belongsToAMetaButton(slot).ifValid(button -> {
    if ("quest_daily".equals(button.getMeta())) {
        // a daily quest was clicked; SubMeta tells you the quest category
    }
});
```

**Iterate all menus of one type (the shard):**

```java
BlobLibInventoryAPI.getInstance().hasMetaInventoryShard("QUEST")
        .ifPresent(shard -> {
            for (MetaBlobInventory inv : shard.allInventories()) {
                // e.g. register click handlers for every quest menu
            }
        });
```

## Full reference

All fields and the complete API: [docs/data-asset/meta-blob-inventory.md](https://github.com/anjoismysign/BlobLib/blob/master/docs/data-asset/meta-blob-inventory.md). Ready-made example: [metablobinventory_categories.yml](https://github.com/anjoismysign/BlobLib/blob/master/docs/data-asset/examples/metablobinventory_categories.yml).
