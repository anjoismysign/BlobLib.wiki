# Custom Data Assets

Beyond the built-in asset types, your plugin can define **its own** data classes that BlobLib loads from YAML, caches, reloads on `/bloblib reload`, and exposes to commands with automatic tab-completion. You write a data class and (optionally) a generator; BlobLib handles the file plumbing.

## When to use which manager

| Your situation | Register with |
|---|---|
| Each YAML file deserialises directly into your class | `addAssetManager` |
| Each YAML file configures a *generator* that builds the asset, and the **file name is the identifier** | `addIdentityManager` — see [IdentityGenerator](IdentityGenerator) |
| One YAML file generates *several* assets | `addGeneratorManager` |

All three are registered through `PluginManager` (never construct the managers directly — they would miss reloads and cleanup).

## Example: a custom asset in four steps

**1. The data class** — implement `DataAsset`:

```java
public record Warp(@NotNull String identifier,
                   @NotNull String displayName,
                   double cost) implements DataAsset {
}
```

**2. A generator that produces it.** The YAML keys map straight onto the generator's fields (SnakeYAML); the identifier comes from the file name:

```java
public class WarpGenerator implements IdentityGenerator<Warp> {
    private String displayName;
    private double cost;

    @Override
    public @NotNull Warp generate(@NotNull String identifier) {
        return new Warp(identifier, displayName, cost);
    }
}
```

**3. Register it in your `BlobPlugin` (see [Developer Quickstart](Developer-Quickstart)):**

```java
BukkitIdentityManager<Warp> warps = PluginManager.getInstance().addIdentityManager(
        WarpGenerator.class,
        this,        // your BlobPlugin
        "Warps",     // directory becomes plugins/MyPlugin/warps/
        true);       // fail on null fields
```

**4. Drop YAML files in the directory** — one file per asset, file name = identifier:

```yaml
# plugins/MyPlugin/warps/spawn.yml
displayName: "Spawn"
cost: 0.0
```

```yaml
# plugins/MyPlugin/warps/mine.yml
displayName: "The Mine"
cost: 25.0
```

## Free command integration

Every registered manager is also a SkeramidCommands `CommandTarget`: `get()` returns all identifiers for tab-completion and `parse(String)` resolves an argument into your object.

```java
myCommand.setParameters(warps);    // players can now tab-complete warp names
myCommand.onExecute((messenger, args) -> {
    Warp warp = warps.parse(args[0]);
    if (warp != null) {
        // teleport, charge warp.cost(), …
    }
});
```

## Full reference

Manager interfaces, `PluginManager` methods, and lifecycle diagrams: [docs/data-asset/plugin-api-integration.md](https://github.com/anjoismysign/BlobLib/blob/master/docs/data-asset/plugin-api-integration.md) and [docs/identity-generator-data-asset](https://github.com/anjoismysign/BlobLib/blob/master/docs/identity-generator-data-asset/identity-generator-data-asset.md).
