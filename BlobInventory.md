# BlobInventory

A BlobInventory is a complete GUI — title, size, buttons, click actions, permissions, even prices — defined entirely in YAML. No code is needed to build a menu; plugins (or commands) just open it by key.

## Quick start

Create `plugins/BlobLib/BlobInventory/warp_menu.yml`:

```yaml
Title: '&8Warps'
Size: 27          # must be a multiple of 9
Buttons:
  background:
    ItemStack:
      Material: BLACK_STAINED_GLASS_PANE
      DisplayName: ' '
    Slot: '0-26'        # ranges fill many slots at once
  spawn:
    ItemStack:
      Material: ENDER_PEARL
      DisplayName: '&bSpawn'
      Lore:
        - '&7Click to teleport'
    Slot: '13'
    Action: 'Warp.Spawn'      # an Action key — see the Action page
```

The file name (without `.yml`) is the inventory's key. Run `/bloblib reload`, then open it:

```
/bloblib blobinventory open warp_menu
```

## Recipes

**Charge money or require permission for a button:**

```yaml
  buy_kit:
    ItemStack:
      Material: IRON_CHESTPLATE
      DisplayName: '&aKnight Kit &7- &6$500'
    Slot: '15'
    Permission: 'myplugin.kits.knight'
    Price: 500.0
    Action: 'Kits.GiveKnight'
```

The click only goes through if the player has the permission and the money (the price is withdrawn automatically).

**Reuse a [TranslatableItem](TranslatableItem) as a button icon** — reference it by key instead of writing an inline item:

```yaml
  fancy_button:
    ItemStack: 'magic_sword'
    Slot: '22'
```

**Translate the whole menu** — define the same key again in another file with `Locale: es_es` and translated `Title`/`DisplayName`s. Players see the menu in their own language.

## Opening and handling it from code

```java
// Open in the player's locale
BlobInventory inventory = BlobInventory.ofKeyOrThrow("warp_menu", player.getLocale());
inventory.open(player);

// React to button clicks programmatically
InventoryDataRegistry<InventoryButton> registry = BlobLibInventoryAPI.getInstance()
        .getInventoryDataRegistry("warp_menu");
registry.onClick("spawn", event -> {
    // custom click handling
});
```

> Need tabs, categories, or paginated groups of buttons? Use [MetaBlobInventory](MetaBlobInventory). For selectors and editors built on top of inventories, see [BlobLibInventoryAPI](BlobLibInventoryAPI).

## Full reference

All button fields (denied-permission checks, currencies, multiple actions, …) and the complete API: [docs/data-asset/blob-inventory.md](https://github.com/anjoismysign/BlobLib/blob/master/docs/data-asset/blob-inventory.md). Ready-made examples: [docs/data-asset/examples](https://github.com/anjoismysign/BlobLib/tree/master/docs/data-asset/examples).
