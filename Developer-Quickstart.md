# Developer Quickstart

This page shows the minimum to build a plugin on top of BlobLib: extend `BlobPlugin`, provide a `ManagerDirector`, and ship your asset files. In return BlobLib loads your messages, sounds, items, GUIs, and translations automatically — and unloads them when your plugin is disabled.

## 1. Depend on BlobLib

Add BlobLib as a dependency in your `plugin.yml`:

```yaml
depend: [BlobLib]
```

## 2. Extend BlobPlugin

```java
public class MyPlugin extends BlobPlugin {

    private MyManagerDirector director;

    @Override
    public void onEnable() {
        // The ManagerDirector constructor registers your plugin to BlobLib
        // and loads all your asset directories automatically.
        director = new MyManagerDirector(this);
    }

    @Override
    public @NotNull IManagerDirector getManagerDirector() {
        return director;
    }
}
```

```java
public class MyManagerDirector extends ManagerDirector {
    public MyManagerDirector(MyPlugin plugin) {
        super(plugin);
        // Register your language/sound files (they live in your plugin's data folder)
        registerBlobMessage("myplugin_lang.yml");
        registerBlobSound("myplugin_sounds.yml");
    }
}
```

## 3. Ship your assets

Your plugin gets the same directory layout as BlobLib itself, under its own data folder:

```
plugins/MyPlugin/
  ├─ BlobMessage/myplugin_lang.yml
  ├─ BlobSound/myplugin_sounds.yml
  ├─ TranslatableItem/…
  ├─ BlobInventory/…
  └─ …
```

Bundle defaults inside your jar (e.g. `myplugin_lang.yml`) and they are unpacked on first run. Server owners can then edit or translate them without touching code.

## 4. Use the assets

```java
// Messages, in the player's language
BlobLibMessageAPI.getInstance().getMessage("MyPlugin.Welcome", player).handle(player);

// Sounds
BlobLibSoundAPI.getInstance().playSound("MyPlugin.Level-Up", player);

// Items
TranslatableItem item = TranslatableItem.by("magic_sword");

// GUIs
BlobInventory inventory = BlobInventory.ofKeyOrThrow("warp_menu", player.getLocale());
inventory.open(player);
```

## What you get for free

- **Locale resolution** — every lookup can take a `Player` and returns their language, falling back to `en_us`.
- **`/bloblib reload`** — reloads your assets together with everyone else's.
- **Lifecycle cleanup** — when your plugin disables, all assets it registered are removed.
- **Command tab-completion** — registered managers act as `CommandTarget`s for [SkeramidCommands](https://github.com/anjoismysign/skeramidcommands).

## Going further

- Define your own YAML-backed data classes: [Custom Data Assets](Custom-Data-Assets)
- Assets whose identity is the file name (warps, kits…): [IdentityGenerator](IdentityGenerator)
- Money: [ElasticEconomy](ElasticEconomy) · GUIs from code: [BlobLibInventoryAPI](BlobLibInventoryAPI)
- Full integration reference: [docs/data-asset/plugin-api-integration.md](https://github.com/anjoismysign/BlobLib/blob/master/docs/data-asset/plugin-api-integration.md)
