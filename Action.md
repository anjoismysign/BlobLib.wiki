# Action

An Action runs a command when something happens — for example when a player clicks a button in a [BlobInventory](BlobInventory). You define the command once in YAML, and any system that accepts an action can trigger it with its key.

## Quick start

Create `plugins/BlobLib/Action/myplugin_actions.yml`:

```yaml
Gamemode:
  Creative:
    Type: CONSOLE_COMMAND
    Command: 'gamemode creative %actor%'
```

Run `/bloblib reload`. The action is now available under the key `Gamemode.Creative`. `%actor%` is replaced with the name of whoever triggered it.

## Who runs the command?

| Type | Behaviour |
|---|---|
| `CONSOLE_COMMAND` | The console runs the command — use this for admin-level effects like changing gamemodes or giving items. |
| `ACTOR_COMMAND` | The player themselves runs the command — they need permission for it. |

## Recipes

**Make a GUI button teleport the player** — define the action, then reference it from a button:

```yaml
# plugins/BlobLib/Action/myplugin_actions.yml
Warp:
  Spawn:
    Type: CONSOLE_COMMAND
    Command: 'tp %actor% 0 64 0'
```

```yaml
# inside a BlobInventory button
spawn_button:
  ItemStack:
    Material: ENDER_PEARL
    DisplayName: '&bGo to Spawn'
  Slot: '13'
  Action: 'Warp.Spawn'
```

**Run an action from code:**

```java
Action<Entity> action = BlobLibActionAPI.getInstance().getAction("Warp.Spawn");
action.perform(player);
```

## Full reference

All action types, the `Action` class API, and `ActionMemo`: [docs/data-asset/action.md](https://github.com/anjoismysign/BlobLib/blob/master/docs/data-asset/action.md). Ready-made examples: [docs/data-asset/examples](https://github.com/anjoismysign/BlobLib/tree/master/docs/data-asset/examples).
