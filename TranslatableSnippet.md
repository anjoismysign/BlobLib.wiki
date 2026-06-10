# TranslatableSnippet

A TranslatableSnippet is a single line of reusable, translatable text — a label, a prefix, a rarity name. Define it once, reference it everywhere, translate it per language.

## Quick start

Create `plugins/BlobLib/TranslatableSnippet/labels.yml`:

```yaml
rarity_epic:
  Snippet: '&d&lEPIC'

server_prefix:
  Snippet: '&8[&6MyServer&8]'
```

Each section becomes a snippet keyed by its section name. Color codes (`&a`, hex `&#rrggbb`) are parsed automatically.

## Recipes

**Compose snippets out of other snippets** with `{r=<key>}`:

```yaml
death_message:
  Snippet: '{r=server_prefix} &c%player% &7has fallen in battle!'
```

References resolve in the same locale, recursively.

**Translate them** — same keys, different `Locale`:

```yaml
# plugins/BlobLib/TranslatableSnippet/labels_es_es.yml
Locale: es_es

rarity_epic:
  Snippet: '&d&lÉPICO'
```

**Show one as a placeholder** (requires PlaceholderAPI):

```
%bloblibtranslatable_snippet_rarity_epic%
```

## Using it from code

```java
String text = BlobLibTranslatableAPI.getInstance()
        .getTranslatableSnippet("rarity_epic", player)   // player's locale
        .get();

// With placeholder replacement
TranslatableSnippet snippet = TranslatableSnippet.by("death_message");
String line = snippet.modder().replace("%player%", player.getName()).get().get();
```

> Need multiple lines instead of one? Use [TranslatableBlock](TranslatableBlock).

## Full reference

[docs/data-asset/translatable-snippet.md](https://github.com/anjoismysign/BlobLib/blob/master/docs/data-asset/translatable-snippet.md). Ready-made examples: [docs/data-asset/examples](https://github.com/anjoismysign/BlobLib/tree/master/docs/data-asset/examples).
