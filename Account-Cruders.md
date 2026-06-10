# AccountCruder & ChunkedAccountCruder

These two classes give you **persistent per-player data with multiple profiles** — think save slots or characters: one Minecraft account, several independent sets of data, one active at a time. You define the data class; BlobLib handles loading on join, switching between profiles, auto-saving, saving on quit, and shutdown.

They build on the plain [BukkitCruder](BukkitCruder) (one data object per player, no profiles) and automate by hand-rolled code what the [Cruder data relations](Cruder-data-relations) example does manually.

## How profiles work

BlobLib detects a **profile provider** at runtime:

- If **BlobTycoon** or **AlternativeSaving** is installed, players can have several profiles and switch between them. The cruder reacts to profile loads and switches automatically.
- If neither is installed, every player simply has one profile — your code works unchanged.

Data is stored per provider (e.g. `plugins/MyPlugin/BlobTycoon/`), so worlds saved under one provider don't mix with another.

## Which one should I use?

| | `AccountCruder<R, T>` | `ChunkedAccountCruder<T>` |
|---|---|---|
| How data is stored | One record per player holding the account **and all its profiles** | One slim account record + **one separate record per profile** |
| In memory | All profiles of an online player | Only the **current** profile |
| Account-wide fields (shared across profiles) | Yes — subclass `AccountCrudable<T>` and add fields | No — the account class is fixed |
| Best for | Small profiles, or when you need account-level data / all profiles at once | Larger profiles, or many profiles per player |

"Chunked" refers to the storage layout: each profile is its own chunk, loaded only when the player switches to it.

## Quick start: ChunkedAccountCruder

**1. The profile class** — implements `Crudable` with a public constructor taking the identification `String`:

```java
public class GameProfile implements Crudable {
    private final String identification;
    private double mana = 100.0;

    public GameProfile(String identification) {
        this.identification = identification;
    }

    @Override
    public @NotNull String getIdentification() {
        return identification;
    }

    public double getMana() { return mana; }
    public void setMana(double mana) { this.mana = mana; }
}
```

**2. Wire it up:**

```java
public final class MyPlugin extends JavaPlugin {

    private ChunkedAccountCruder<GameProfile> cruder;

    @Override
    public void onEnable() {
        cruder = new ChunkedAccountCruder<>(this, GameProfile.class);
    }

    @Override
    public void onDisable() {
        cruder.shutdown();   // saves everyone and disconnects — don't skip this
    }
}
```

**3. Use it** — `getAccount` returns the player's *currently active profile*:

```java
GameProfile profile = cruder.getAccount(player);
if (profile != null) {           // null while the profile is still loading
    profile.setMana(profile.getMana() - 20.0);
}

List<GameProfile> online = cruder.getAccounts();   // current profile of every online player
```

That's all. Loading, saving on quit, profile switches, and a 5-minute auto-save all happen behind the scenes.

## Quick start: AccountCruder

Same idea, but you also define the account class by extending `AccountCrudable<T>` — anything you put there is shared across all of the player's profiles:

```java
public class MyAccount extends AccountCrudable<GameProfile> {
    private int lifetimePlaytimeMinutes;   // shared across every profile

    public MyAccount(String identification) {
        super(identification);
    }

    public int getLifetimePlaytimeMinutes() { return lifetimePlaytimeMinutes; }
    public void setLifetimePlaytimeMinutes(int minutes) { this.lifetimePlaytimeMinutes = minutes; }
}
```

```java
AccountCruder<MyAccount, GameProfile> cruder =
        new AccountCruder<>(this, MyAccount.class, GameProfile.class);
```

`cruder.getAccount(player)` still returns the **current `GameProfile`**, exactly like ChunkedAccountCruder — so the calling code is identical for both.

## Optional hooks on your profile class

Implement these interfaces when you need lifecycle callbacks:

| Interface | Called when |
|---|---|
| `PostLoadable.onPostLoad()` | The profile was loaded or created — rebuild `transient` fields here. |
| `Cleanable.cleanup()` | The player switched away from this profile, or quit — release holograms, tasks, etc. |
| `PlayerDecoratorAware.setPlayerDecorator(…)` | The profile is handed a `PlayerDecorator` — a safe handle to the player (`lookup()` returns `null` once they disconnect). |

## What you get for free

- **Async everything** — loads and saves run off the main thread.
- **Auto-save** every 5 minutes per player (with per-plugin jitter so plugins don't save in the same tick).
- **Save on quit**, plus a login guard: a player reconnecting while their data is still being saved is asked to retry in a few seconds, preventing data loss.
- **Profile switching** — when the provider switches a player's profile, the old one is saved/cleaned and the new one loaded without any code on your side.

## Source

[`AccountCruder`](https://github.com/anjoismysign/BlobLib/blob/master/src/main/java/io/github/anjoismysign/bloblib/managers/cruder/AccountCruder.java) · [`ChunkedAccountCruder`](https://github.com/anjoismysign/BlobLib/blob/master/src/main/java/io/github/anjoismysign/bloblib/managers/cruder/ChunkedAccountCruder.java) · [`ProfiledCruder`](https://github.com/anjoismysign/BlobLib/blob/master/src/main/java/io/github/anjoismysign/bloblib/managers/cruder/ProfiledCruder.java) (shared base class)
