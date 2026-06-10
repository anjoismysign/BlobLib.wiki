# TranslatablePositionable

A TranslatablePositionable is a named point on your map — a spawn point, a warp destination, an event hub — with a display name that translates per player language.

## Quick start

Create `plugins/BlobLib/TranslatablePositionable/locations.yml`:

```yaml
spawn:
  Display: '&a&lSpawn'
  X: 0.5
  Y: 64.0
  Z: 0.5
  Yaw: 180.0
  Pitch: 0.0
  World: world

event_hub:
  Display: '&6&lEvent Hub'
  X: -100.0
  Y: 50.0
  Z: 200.0
  Yaw: 90.0
  Pitch: -10.0
  World: world
```

Each section becomes a positionable keyed by its section name. Run `/bloblib reload`.

How much you specify decides what you get:

| You provide | You get |
|---|---|
| `X`, `Y`, `Z` | A plain coordinate |
| + `Yaw` and `Pitch` | A coordinate with facing direction |
| + `World` | A fully teleportable location |

## Translating

Only `Display` is needed in the locale file; coordinates are inherited:

```yaml
# plugins/BlobLib/TranslatablePositionable/locations_es_es.yml
Locale: es_es

spawn:
  Display: '&a&lAparición'
```

## Using it from code

```java
TranslatablePositionable spot = BlobLibTranslatableAPI.getInstance()
        .getTranslatablePositionable("event_hub", player);   // player's locale

player.sendMessage("Teleporting to " + spot.getDisplay());
player.teleport(spot.get().toLocation());
```

> Need a named region instead of a single point? Use [TranslatableArea](TranslatableArea).

## Full reference

[docs/data-asset/translatablepositionable.md](https://github.com/anjoismysign/BlobLib/blob/master/docs/data-asset/translatablepositionable.md). Ready-made examples: [docs/data-asset/examples](https://github.com/anjoismysign/BlobLib/tree/master/docs/data-asset/examples).
