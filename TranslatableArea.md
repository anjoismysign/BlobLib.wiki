# TranslatableArea

A TranslatableArea is a named zone on your map — a spawn region, a PvP arena, an event area — with a display name that translates per player language. Define it as a simple box (two corners) or point it at an existing WorldGuard region.

## Quick start

Create `plugins/BlobLib/TranslatableArea/zones.yml`:

```yaml
spawn_area:
  Display: '&a&lSpawn'
  World: world
  Min:
    X: -50
    Y: 0
    Z: -50
  Max:
    X: 50
    Y: 80
    Z: 50
```

Each section becomes an area keyed by its section name. Run `/bloblib reload`.

## Recipes

**Reuse a WorldGuard region instead of coordinates** (WorldGuard must be installed):

```yaml
pvp_arena:
  Display: '&c&lPvP Arena'
  World: world
  Id: pvp_region        # the WorldGuard region ID — use either Id OR Min/Max, not both
```

**Translate the zone name** — only `Display` is needed; the bounds are inherited:

```yaml
# plugins/BlobLib/TranslatableArea/zones_es_es.yml
Locale: es_es

spawn_area:
  Display: '&a&lAparición'
```

## Using it from code

```java
TranslatableArea area = BlobLibTranslatableAPI.getInstance()
        .getTranslatableArea("pvp_arena", player);   // player's locale

if (area.get().isInside(player)) {
    player.sendMessage("You are in " + area.getDisplay());
}
```

> Need a single named point (a teleport destination) instead of a zone? Use [TranslatablePositionable](TranslatablePositionable).

## Full reference

[docs/data-asset/translatable-area.md](https://github.com/anjoismysign/BlobLib/blob/master/docs/data-asset/translatable-area.md). Ready-made examples: [docs/data-asset/examples](https://github.com/anjoismysign/BlobLib/tree/master/docs/data-asset/examples).
