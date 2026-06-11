# SkeramidCommands

BlobLib ships with [SkeramidCommands](https://github.com/anjoismysign/SkeramidCommands) — a pyramid-style command framework. Instead of writing `CommandExecutor`/`TabCompleter` classes by hand, you build a tree of commands with typed, tab-completed parameters.

The part that ties into BlobLib: **every [BukkitIdentityManager](IdentityGenerator) is already a `CommandTarget`.** Any manager you registered through `PluginManager.addIdentityManager(...)` can be dropped straight into a command as a parameter — its asset keys become the tab-completions, and the typed asset comes back when you parse the argument.

The full framework reference lives in the SkeramidCommands repo under [`/docs/bukkit-commands.md`](https://github.com/anjoismysign/SkeramidCommands/blob/master/docs/bukkit-commands.md). This page focuses on the BlobLib side, using [BlobSpawner](https://github.com/anjoismysign/blobspawner) as the worked example.

## The manager is a CommandTarget

`BukkitIdentityManager<T>` implements `CommandTarget<T>`:

```java
public interface BukkitIdentityManager<T extends DataAsset>
        extends IdentityManager<T>, CommandTarget<T> {
    // get()       -> all loaded asset keys   (tab-completions)
    // parse(key)  -> the asset, or null      (typed lookup)
}
```

`get()` returns every key currently loaded — live, so it reflects `/bloblib reload`. `parse(arg)` returns the asset for that key, or `null` if it doesn't exist. That is exactly what a command parameter needs.

## 1. Register the command in `plugin.yml`

Every root command must be declared so Bukkit creates the `PluginCommand` that SkeramidCommands hooks into. BlobSpawner's `plugin.yml`:

```yaml
name: BlobSpawner
main: io.github.anjoismysign.blobspawner.BlobSpawner
api-version: 1.17
depend:
  - BlobLib
commands:
  blobmob:
    description: "Gives BlobMob spawn eggs. Usage: /blobmob egg give <player> <mobType>"
```

## 2. Register the manager, then build the command

Inside your `BlobPlugin#onEnable`, register the manager (see [IdentityGenerator](IdentityGenerator)) and initialize the command. Keep the command in its own class so `onEnable` stays readable:

```java
public final class BlobSpawner extends BlobPlugin {

    private BukkitIdentityManager<BlobMobData> blobMobIdentityManager;

    @Override
    public void onEnable() {
        INSTANCE = this;
        PluginManager pluginManager = PluginManager.getInstance();
        // "mob" -> the plugins/BlobSpawner/mob/ directory of generators
        blobMobIdentityManager = pluginManager.addIdentityManager(
                BlobMobData.Info.class, this, "mob", true);

        BlobMobCmd.INSTANCE.initialize();
    }

    public BukkitIdentityManager<BlobMobData> getBlobMobIdentityManager() {
        return blobMobIdentityManager;
    }
}
```

## 3. Build the command tree

Use `BukkitAdapter.getInstance().ofBukkitCommand("blobmob")` — it reads the permission and description straight from `plugin.yml` and returns the root `Command`. Then nest sub-commands with `child(...)`, and hand the manager to `setParameters` on the leaf that consumes it:

```java
Command main = BukkitAdapter.getInstance().ofBukkitCommand("blobmob");
Command egg  = main.child("egg");           // /blobmob egg
Command give = egg.child("give");           // /blobmob egg give

var players = BukkitCommandTarget.ONLINE_PLAYERS();
var mobs    = BlobSpawner.getInstance().getBlobMobIdentityManager();

give.setParameters(players, mobs);          // /blobmob egg give <player> <mobType>
```

`setParameters(players, mobs)` makes argument 0 tab-complete to online players and argument 1 tab-complete to every loaded BlobMob key — the manager *is* the second parameter.

## 4. What you must do inside `onExecute`

`onExecute((permissionMessenger, args) -> { ... })` hands you a `PermissionMessenger` and the raw `String[] args`. The framework already checked the command's permission before calling you — but it does **not** validate argument count or that an argument resolves to a real asset. That is your job.

```java
give.onExecute((permissionMessenger, args) -> {
    CommandSender sender = BukkitAdapter.getInstance().of(permissionMessenger);

    // (a) validate arg count BEFORE touching args[0]/args[1]
    if (args.length < 2) {
        return;                              // silent — see (d)
    }

    // (b) parse and null-check each typed argument
    Player target = players.parse(args[0]);
    if (target == null) {
        BlobLibMessageAPI.getInstance()
                .getMessage("Player.Not-Found", sender)   // (c) BlobMessage
                .toCommandSender(sender);
        return;
    }
    BlobMobData mob = mobs.parse(args[1]);
    if (mob == null) {
        return;
    }

    // ... give the spawn egg ...
    // (d) silent on success — the item simply appears in the target's inventory
});
```

### (a) Validate `args.length` before indexing

If the command expects two arguments, guard it. Reading `args[1]` on a shorter array throws. `if (args.length < 2) return;` is the whole pattern.

### (b) Validate the parsed asset

`parse` returns `null` when the key isn't loaded (the player typed a mob that doesn't exist). Always parse with the **same** object you passed to `setParameters` — that keeps suggestions and validation in sync — and null-check the result before using it.

### (c) Explain the command with BlobMessages

Don't hardcode `§c` strings. Send a [BlobMessage](BlobMessage) so the text is translated per player and editable without recompiling. Convert the `PermissionMessenger` to a Bukkit `CommandSender` with `BukkitAdapter.getInstance().of(...)`, resolve the message in their locale, and deliver it with `toCommandSender` (works for players *and* console):

```java
CommandSender sender = BukkitAdapter.getInstance().of(permissionMessenger);
BlobLibMessageAPI.getInstance()
        .getMessage("Player.Not-Found", sender)
        .toCommandSender(sender);
```

### (d) Be silent on success — unless silence is confusing

A command that succeeds usually needs **no** message: the egg appears, the player teleports, the GUI opens — the result is its own feedback. BlobSpawner's `give` simply returns; the spawn egg in the target's inventory is the confirmation. Spamming "Success!" on every command is noise.

Send a success message only when the outcome is **not otherwise visible** to the user. A teleport-request (`/tpa`) is the classic case: nothing visibly happens, so the sender should be told *"Request sent to Steve."*

| Outcome | Send a success message? |
|---|---|
| Item given / player teleported / GUI opens | No — the effect is the feedback |
| A request was queued for someone else (tpa) | Yes — nothing visible happened otherwise |
| A background value changed (balance, flag) | Yes — confirm what changed |

## Child commands

`child(name)` (or `child(name, description)`) creates a sub-command and returns a `Command` — the same type as the root — so you keep nesting:

```java
Command main = BukkitAdapter.getInstance().ofBukkitCommand("blobmob");
Command egg  = main.child("egg");      // /blobmob egg
Command give = egg.child("give");      // /blobmob egg give
```

Each child:

- **Inherits its permission** from the parent — `blobmob` → `blobmob.egg` → `blobmob.egg.give` — all registered automatically.
- **Gets its own `onExecute`** handler.
- **Is tab-completed**: `/blobmob <TAB>` suggests `egg`, and `/blobmob egg <TAB>` suggests `give`.

**The one rule:** a command can have **children OR parameters, never both.** `egg` has the child `give`, so it can't also call `setParameters`. `give` has parameters, so it can't have children. Calling `child(...)` on a parameterized command throws `ChildNotAllowedException`.

```
/blobmob                        (child: egg)            ← no parameters
  └─ /blobmob egg               (child: give)           ← no parameters
       └─ /blobmob egg give <player> <mobType>          ← parameters, leaf handler
```

## Full example

The complete `BlobMobCmd` from BlobSpawner — every convention above in one class:

```java
public enum BlobMobCmd {
    INSTANCE;

    public void initialize() {
        var players = BukkitCommandTarget.ONLINE_PLAYERS();
        var mobs = BlobSpawner.getInstance().getBlobMobIdentityManager();

        Command main = BukkitAdapter.getInstance().ofBukkitCommand("blobmob");
        Command egg = main.child("egg");
        Command give = egg.child("give");
        give.setParameters(players, mobs);

        // /blobmob egg give Notch scorpion
        //   -> gives "Notch" a spawn egg that spawns "scorpion" BlobMobs.
        give.onExecute((permissionMessenger, args) -> {
            CommandSender sender = BukkitAdapter.getInstance().of(permissionMessenger);

            if (args.length < 2) {
                return;
            }
            Player target = players.parse(args[0]);
            if (target == null) {
                BlobLibMessageAPI.getInstance()
                        .getMessage("Player.Not-Found", sender)
                        .toCommandSender(sender);
                return;
            }
            BlobMobData mob = mobs.parse(args[1]);
            if (mob == null) {
                return;
            }
            Material material = Material.matchMaterial(mob.type().name() + "_SPAWN_EGG");
            if (material == null) {
                return;
            }
            ItemStack itemStack = new ItemStack(material);
            ItemMeta itemMeta = itemStack.getItemMeta();
            if (itemMeta == null) {
                return;
            }
            itemMeta.getPersistentDataContainer().set(
                    Keys.BLOB_MOB_SPAWN_EGG.getNamespacedKey(),
                    PersistentDataType.STRING, mob.identifier());
            itemStack.setItemMeta(itemMeta);
            PlayerUtil.giveItemToInventoryOrDrop(target, itemStack);
            // silent on success — the egg in Notch's inventory is the feedback
        });
    }
}
```

## See also

- [IdentityGenerator](IdentityGenerator) — registering the manager you pass as a parameter
- [BlobMessage](BlobMessage) — the messages used for usage/feedback
- [Custom Data Assets](Custom-Data-Assets) — the different manager types
- SkeramidCommands full reference: [`docs/bukkit-commands.md`](https://github.com/anjoismysign/SkeramidCommands/blob/master/docs/bukkit-commands.md)
