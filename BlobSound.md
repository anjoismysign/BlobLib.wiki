# BlobSound

A BlobSound is a named, reusable sound effect: which sound to play, at what volume and pitch, and who hears it. Once defined, it can be played from code, attached to a [BlobMessage](BlobMessage), or tested with a command.

## Quick start

Create `plugins/BlobLib/BlobSound/myplugin_sounds.yml` (the file name must end in `_sounds.yml`):

```yaml
MyPlugin:
  Level-Up:
    Sound: entity.player.levelup
    Volume: 1.0
    Pitch: 1.2
```

Run `/bloblib reload`, then test it in-game:

```
/bloblib blobsound send MyPlugin.Level-Up
```

`Sound` is any Minecraft [sound event key](https://minecraft.wiki/w/Sounds.json#Sound_events). `Pitch` below 1.0 sounds deeper, above 1.0 sounds higher.

## Who should hear it?

By default only the target player hears the sound. Add `Audience: WORLD` to make everyone nearby hear it:

```yaml
MyPlugin:
  Explosion-Warning:
    Sound: entity.tnt.primed
    Volume: 2.0          # with WORLD, volume above 1.0 increases the range
    Pitch: 1.0
    Audience: WORLD
```

## Recipes

**Attach a sound to a message** — inside any BlobMessage, reference it by key (append `:WORLD` to override the audience):

```yaml
BlobSound: MyPlugin.Level-Up
```

**Play it from code:**

```java
BlobSound.by("MyPlugin.Level-Up").handle(player);   // respects the Audience setting
BlobSound.by("MyPlugin.Level-Up").broadcast();       // to every online player
```

## Full reference

All fields (`Category`, `Seed`, …), the playback API, and plugin registration: [docs/data-asset/blob-sound.md](https://github.com/anjoismysign/BlobLib/blob/master/docs/data-asset/blob-sound.md). Ready-made examples: [docs/data-asset/examples](https://github.com/anjoismysign/BlobLib/tree/master/docs/data-asset/examples).
