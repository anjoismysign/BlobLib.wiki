# TranslatableItem

A TranslatableItem is a custom item — material, display name, lore, rarity, and any other item data — defined in YAML and translated per player language. Use it for GUI icons, loot, kits, quest rewards, or any item whose text should follow the player's locale.

## Quick start

Create `plugins/BlobLib/TranslatableItem/magic_sword.yml`:

```yaml
Locale: en_us
ItemStack:
  Material: DIAMOND_SWORD
  DisplayName: '&6&lSword of Legends'
  Lore:
    - '&7An ancient sword.'
Rarity: legendary
```

The file name (without `.yml`) is the item's key: `magic_sword`. Run `/bloblib reload`, then give it to yourself:

```
/bloblib translatableitem give magic_sword
```

You can also define **several items in one file** — each top-level section becomes its own item, keyed by the section name.

## Recipes

**Translate an item** — add a file with a different `Locale` reusing the same key:

```yaml
# plugins/BlobLib/TranslatableItem/magic_sword_es_es.yml
Locale: es_es
ItemStack:
  Material: DIAMOND_SWORD
  DisplayName: '&6&lEspada de Leyendas'
  Lore:
    - '&7Una espada ancestral.'
Rarity: legendary
```

**An enchanted, unbreakable item with custom model data:**

```yaml
Locale: en_us
ItemStack:
  Material: BOW
  DisplayName: '&b&lStormcaller'
  Lore:
    - '&7Crackles with lightning.'
  CustomModelData: 4002
  Enchantments:
    - 'power:5'
    - 'infinity:1'
  Unbreakable: true
Rarity: epic
```

The `ItemStack` section supports far more — armor trims, food, tools, attributes, MiniMessage formatting, player heads via `Material: HEAD-<url>`. See the full reference below.

**Use it in a GUI** — reference it from a [BlobInventory](BlobInventory) button instead of an inline item:

```yaml
ItemStack: 'magic_sword'
```

## Using it from code

```java
// Get the item in the player's language and hand it over
TranslatableItem item = TranslatableItem.by("magic_sword").localize(player);
player.getInventory().addItem(item.getClone());

// Reverse lookup: was this ItemStack made from a TranslatableItem?
TranslatableItem origin = TranslatableItem.byItemStack(player.getInventory().getItemInMainHand());

// Replace placeholders in name/lore
TranslatableItem personalized = item.modder()
        .replace("%player%", player.getName())
        .get();
```

## Full reference

Every `ItemStack` field (the OmniStack system), the rarity system (`rarity.yml`), and the complete API: [docs/data-asset/translatable-item.md](https://github.com/anjoismysign/BlobLib/blob/master/docs/data-asset/translatable-item.md). Ready-made examples: [docs/data-asset/examples](https://github.com/anjoismysign/BlobLib/tree/master/docs/data-asset/examples).
