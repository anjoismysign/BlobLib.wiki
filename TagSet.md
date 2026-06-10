# TagSet

A TagSet is a named collection of string tags. Use it whenever something needs to be categorised or filtered: weapon tiers, damage types, biomes where an event can happen — any "is X in group Y?" question.

## Quick start

Create `plugins/BlobLib/TagSet/damage_types.yml`:

```yaml
physical:
  Inclusions:
    - 'damage_slash'
    - 'damage_blunt'
    - 'damage_pierce'

magical:
  Inclusions:
    - 'damage_fire'
    - 'damage_frost'
    - 'damage_arcane'
```

Each section becomes a TagSet keyed by its section name. Run `/bloblib reload`.

## Building sets out of other sets

`Include-Tags` merges another set's tags in; `Exclude-Tags` subtracts them. This lets you maintain one master list and derive variations:

```yaml
all_damage:
  Include-Tags:
    - 'physical'
    - 'magical'

non_fire_damage:
  Include-Tags:
    - 'all_damage'
  Exclusions:
    - 'damage_fire'
```

`non_fire_damage` resolves to every damage tag except `damage_fire` — and stays correct when you add new tags to `physical` or `magical`.

## Using it from code

```java
TagSet set = TagSet.by("magical");
if (set != null && set.contains("damage_frost")) {
    // apply frost behaviour
}
```

## Full reference

Resolution order, the API, and serialisation details: [docs/data-asset/tag-set.md](https://github.com/anjoismysign/BlobLib/blob/master/docs/data-asset/tag-set.md). Ready-made examples: [docs/data-asset/examples](https://github.com/anjoismysign/BlobLib/tree/master/docs/data-asset/examples).
