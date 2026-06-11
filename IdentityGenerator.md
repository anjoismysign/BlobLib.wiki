# IdentityGenerator

The IdentityGenerator pattern is for assets where **the file name is the identifier**. Each `.yml` file in a directory configures a generator; BlobLib deserialises it, calls `generate("<file name>")`, and caches the produced asset. Think warps, kits, arenas: `spawn.yml` becomes the asset `spawn`.

This is the manager behind `PluginManager.addIdentityManager()` — see [Custom Data Assets](Custom-Data-Assets) for how it compares to the other manager types.

## How it works

```
plugins/MyPlugin/my_warp_data/
  ├─ spawn.yml      ──►  generator.generate("spawn")  ──►  Warp("spawn", …)
  └─ mine.yml       ──►  generator.generate("mine")   ──►  Warp("mine", …)
```

The YAML keys map straight onto your generator class fields (via SnakeYAML):

```yaml
# plugins/MyPlugin/my_warp_data/spawn.yml
permission: "myplugin.warp.spawn"
experienceCost: 50
```

## Registering

Always go through `PluginManager` — it ties the manager to `/bloblib reload`, command tab-completion, and cleanup on disable. Never call `SimpleBukkitIdentityManager.of()` directly; that creates an orphan manager that is never reloaded or cleaned up.

```java
BukkitIdentityManager<Warp> manager = PluginManager.getInstance().addIdentityManager(
        WarpGenerator.class,
        this,             // your BlobPlugin
        "MyWarpData",     // becomes the "my_warp_data/" directory
        true);            // fail on null YAML fields
```

## Looking assets up

```java
// One asset (throws GenerationNotFoundException if missing)
Warp spawn = manager.getGeneration("spawn").asset();

// Or null-safe
DataAssetEntry<Warp> entry = manager.fetchGeneration("spawn");

// All of them
Set<String> ids = manager.getIdentifiers();
Map<String, Warp> all = manager.map();
```

Because the manager is also a `CommandTarget`, you can plug it straight into a SkeramidCommands command for tab-completion:

```java
myCommand.setParameters(manager);
```

See [SkeramidCommands](SkeramidCommands) for the full pattern — building the command tree, validating args, and messaging the user.

## Full reference

The complete API, internals, and design rationale: [docs/identity-generator-data-asset/identity-generator-data-asset.md](https://github.com/anjoismysign/BlobLib/blob/master/docs/identity-generator-data-asset/identity-generator-data-asset.md).
