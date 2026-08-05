# SkeramidCommands

BlobLib ships with [SkeramidCommands](https://github.com/anjoismysign/SkeramidCommands) — a pyramid-style command framework. Instead of writing `CommandExecutor`/`TabCompleter` classes by hand, you build a tree of commands with typed, tab-completed parameters.

The part that ties into BlobLib: **every [BukkitIdentityManager](IdentityGenerator) is already a `CommandTarget`.** Any manager you registered through `PluginManager.addIdentityManager(...)` can be dropped straight into a command as a parameter — its asset keys become the tab-completions, and the typed asset comes back when you parse the argument.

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

The manager is just the *convenient* case. When your parameter isn't a manager — an enum, a lookup table, or a number — build the target yourself with [CommandTargetBuilder](#commandtargetbuilder-when-the-parameter-isnt-a-manager) or grab a ready-made one from [LogicCommandParameters](#logiccommandparameters-numbers--booleans-out-of-the-box).

## CommandTargetBuilder: when the parameter isn't a manager

The manager-as-`CommandTarget` trick covers registries. For everything else — an enum, a live lookup table, or just a tab-completion hint — build the target explicitly with `CommandTargetBuilder`. It lives in `io.github.anjoismysign.skeramidcommands.commandtarget` and has two static factories, both returning a `CommandTarget<T>` you can hand straight to `setParameters`.

### `fromEnum(Class<T>)` — a fixed set of constants

Suggests every enum constant and parses the argument back into the enum:

```java
public enum Rarity {
    COMMON, RARE, EPIC, LEGENDARY
}

CommandTarget<Rarity> rarityTarget = CommandTargetBuilder.fromEnum(Rarity.class);

Command give = command.child("give");
give.setParameters(BukkitCommandTarget.ONLINE_PLAYERS(), rarityTarget);

give.onExecute((permissionMessenger, args) -> {
    CommandSender sender = BukkitAdapter.getInstance().of(permissionMessenger);
    if (args.length < 2) {
        return;
    }
    Rarity rarity = rarityTarget.parse(args[1]);   // null if not a constant name
    if (rarity == null) {
        return;
    }
    // ... give the item with the parsed rarity ...
});
```

`get()` lists `COMMON`, `RARE`, `EPIC`, `LEGENDARY` for tab-completion; `parse` uses `Enum.valueOf`, so it is case-sensitive and must match the constant name exactly.

### `fromMap(Supplier<Map<String, T>>)` — live, keyed lookups

Takes a supplier of `Map<String, T>`: the keys become the tab-completions, and `parse(arg)` returns `map.get(arg)`. Because it is a *supplier*, the map is rebuilt on **every** call — add a warp, `/reload`, and the suggestions update without re-registering anything.

**Aliases with extra parse rules** — a gamemode command that accepts `0/1/2/3` and resolves them to a `GameMode`:

```java
CommandTarget<GameMode> gameModeTarget = CommandTargetBuilder.fromMap(() -> {
    Map<String, GameMode> map = new HashMap<>();
    map.put("0", GameMode.SURVIVAL);
    map.put("1", GameMode.CREATIVE);
    map.put("2", GameMode.ADVENTURE);
    map.put("3", GameMode.SPECTATOR);
    return map;
});
```

**A live registry** — every warp the plugin currently knows:

```java
CommandTarget<RoleplayWarp> warps = CommandTargetBuilder.fromMap(
        () -> BlobRPAPI.getInstance().mapWarps());
```

**A filtered view** — BlobLib's `/bloblib update [plugin]` only suggests plugins that actually have an update pending:

```java
CommandTarget<BlobPlugin> updatable = CommandTargetBuilder.fromMap(
        () -> pluginManager.getPluginsAsMap().entrySet().stream()
                .filter(entry -> {
                    PluginUpdater updater = entry.getValue().getPluginUpdater();
                    return updater != null && updater.hasAvailableUpdate();
                })
                .collect(Collectors.toMap(Map.Entry::getKey, Map.Entry::getValue)));
```

### The free-text hint pattern

`fromMap` is also the way to show a *placeholder* instead of real suggestions — useful when the argument is arbitrary text (a name, a key you'll invent). Map one key to a throwaway value:

```java
createCommand.setParameters(
        CommandTargetBuilder.fromMap(() -> Map.of("Type the key you wanna use", "")));
```

Tab-completion then shows `Type the key you wanna use` as a hint, and the handler reads `args[0]` directly — do **not** use `parse` here, since anything the player types isn't in the map.

## LogicCommandParameters: numbers & booleans out of the box

For numeric and boolean arguments you don't need a builder at all. `LogicCommandParameters` (same `io.github.anjoismysign.skeramidcommands.commandtarget` package) ships ready-made `CommandTarget` singletons — safe to reuse, they hold no state:

| Factory | Type | `parse` accepts | Tab hints |
|---|---|---|---|
| `INTEGER()` | `Integer` | any `int` | `-2147483648, 0, 1, 2, 3, 2147483647` |
| `POSITIVE_INTEGER()` | `Integer` | only `> 0` | `0, 1, 2, 3, 2147483647` |
| `NEGATIVE_INTEGER()` | `Integer` | only `< 0` | `-2147483648, -3, -2, -1, 0` |
| `BYTE()` | `Byte` | any `byte` | `-128, 0, 1, 2, 3, 127` |
| `POSITIVE_BYTE()` | `Byte` | only `> 0` | `0, 1, 2, 3, 127` |
| `NEGATIVE_BYTE()` | `Byte` | only `< 0` | `-128, -3, -2, -1, 0` |
| `BOOLEAN()` | `Boolean` | `true` / `false` (case-insensitive) | `true, false` |

**The one gotcha:** the tab hints are *samples*, not a guarantee that every suggested value parses. `POSITIVE_INTEGER()` and `NEGATIVE_INTEGER()` both suggest `0`, yet `parse("0")` returns `null` for both — zero is neither `> 0` nor `< 0`. Always null-check `parse`; the framework never validates arguments for you.

An amount parameter in a `/give` command:

```java
Command command = CommandBuilder.of("give").build();
CommandTarget<Player> onlinePlayers = BukkitCommandTarget.ONLINE_PLAYERS();
CommandTarget<ItemType> itemTypes = BukkitCommandTarget.OF_REGISTRY_KEY(RegistryKey.ITEM);
CommandTarget<Integer> amounts = LogicCommandParameters.INTEGER();
command.setParameters(onlinePlayers, itemTypes, amounts);   // /give <player> <itemType> <amount>

command.onExecute((permissionMessenger, args) -> {
    CommandSender sender = BukkitAdapter.getInstance().of(permissionMessenger);
    if (args.length != 3) {
        sender.sendMessage(TextColor.PARSE("&cUsage: /give <player> <itemType> <amount>"));
        return;
    }
    Player target = onlinePlayers.parse(args[0]);
    if (target == null) {
        return;
    }
    ItemType itemType = itemTypes.parse(args[1]);
    if (itemType == null) {
        return;
    }
    Integer amount = amounts.parse(args[2]);
    if (amount == null) {
        sender.sendMessage(TextColor.PARSE("&cAmount must be a valid number"));
        return;
    }
    target.getInventory().addItem(itemType.createItemStack(amount));
});
```

And a boolean value parameter — here the third argument of `/profilepermissions set <player> <permission> <bool>`:

```java
var bool = LogicCommandParameters.BOOLEAN();
setCommand.setParameters(onlinePlayers, permissionTarget, bool);

setCommand.onExecute((permissionMessenger, args) -> {
    CommandSender sender = BukkitAdapter.getInstance().of(permissionMessenger);
    if (args.length < 3) {
        return;
    }
    Boolean value = bool.parse(args[2]);
    if (value == null) {
        BlobLibMessageAPI.getInstance()
                .getMessage("ProfilePermissions.Not-A-Permission-Value", sender)
                .toCommandSender(sender);
        return;
    }
    account.setPermission(args[1], value);
});
```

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
