# TranslatableBlock

A TranslatableBlock is a multi-line block of translatable text — help pages, server rules, info panels, sign content. It's the multi-line sibling of [TranslatableSnippet](TranslatableSnippet).

## Quick start

Create `plugins/BlobLib/TranslatableBlock/panels.yml`:

```yaml
help_panel:
  Block:
    - '&6&lHelp'
    - '&7/help &8- &fShow this panel'
    - '&7/warp &8- &fOpen warps menu'
    - '&7/shop &8- &fOpen shop'

rules_panel:
  Block:
    - '&c&lRules'
    - '&71. Be respectful to others.'
    - '&72. No hacking or cheating.'
    - '&73. Have fun!'
```

Each section becomes a block keyed by its section name. Color codes (`&a`, hex `&#rrggbb`) are parsed automatically.

## Translating

Same keys, different `Locale` — the whole list is replaced for that language:

```yaml
# plugins/BlobLib/TranslatableBlock/panels_es_es.yml
Locale: es_es

rules_panel:
  Block:
    - '&c&lReglas'
    - '&71. Respeta a los demás.'
    - '&72. No usar trucos.'
    - '&73. ¡Diviértete!'
```

## Using it from code

```java
TranslatableBlock block = BlobLibTranslatableAPI.getInstance()
        .getTranslatableBlock("rules_panel", player);   // player's locale
for (String line : block.get()) {
    player.sendMessage(line);
}
```

## Full reference

[docs/data-asset/translatable-block.md](https://github.com/anjoismysign/BlobLib/blob/master/docs/data-asset/translatable-block.md). Ready-made examples: [docs/data-asset/examples](https://github.com/anjoismysign/BlobLib/tree/master/docs/data-asset/examples).
