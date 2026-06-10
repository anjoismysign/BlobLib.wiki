# Welcome to BlobLib

BlobLib is a **data-driven framework for PaperMC** (1.21.4+). Instead of hardcoding messages, sounds, items, GUIs, and locations inside a plugin, you describe them in small YAML files. BlobLib loads them, translates them per player, and serves them at runtime.

It makes no use of reflective calls or packet listening — only the Bukkit API.

## New here?

1. [Install BlobLib](Installing-BlobLib) on your server.
2. Pick what you want to achieve below and jump straight to that page. Every page starts with a copy-paste example.

## I want to configure things (no code needed)

| I want to… | Go to |
|---|---|
| Change a chat message, title, or actionbar — or translate it | [BlobMessage](BlobMessage) |
| Add or tweak a sound effect | [BlobSound](BlobSound) |
| Run a command when something happens (a button click, etc.) | [Action](Action) |
| Create a custom item with a name, lore, and rarity | [TranslatableItem](TranslatableItem) |
| Build a GUI menu or shop entirely in YAML | [BlobInventory](BlobInventory) |
| Build a categorised / tabbed GUI (quests, shops with pages) | [MetaBlobInventory](MetaBlobInventory) |
| Define reusable text labels (prefixes, rarity names…) | [TranslatableSnippet](TranslatableSnippet) |
| Define multi-line text panels (help pages, rules…) | [TranslatableBlock](TranslatableBlock) |
| Name a location on the map (spawn, event hub…) | [TranslatablePositionable](TranslatablePositionable) |
| Define a zone or region with a display name | [TranslatableArea](TranslatableArea) |
| Set up random weighted loot drops | [LootTable](LootTable) |
| Group things with tags for filtering | [TagSet](TagSet) |

Everything you configure lives under `plugins/BlobLib/<AssetType>/` (for example `plugins/BlobLib/BlobMessage/`). Plugins built on BlobLib also read from their own folders, like `plugins/MyPlugin/BlobMessage/`. After editing files, run `/bloblib reload`.

## I'm a plugin developer

| I want to… | Go to |
|---|---|
| Hook my plugin into BlobLib and load my own asset files | [Developer Quickstart](Developer-Quickstart) |
| Use the economy (single or multi-currency, via Vault) | [ElasticEconomy](ElasticEconomy) |
| Open GUIs, selectors, and editors from code | [BlobLibInventoryAPI](BlobLibInventoryAPI) |
| Define my own custom data asset classes loaded from YAML | [Custom Data Assets](Custom-Data-Assets) |
| Generate assets whose identity comes from the file name | [IdentityGenerator](IdentityGenerator) |
| Store persistent player data | [BukkitCruder](BukkitCruder) · [Cruder data relations](Cruder-data-relations) |
| Give players multiple profiles / save slots | [AccountCruder & ChunkedAccountCruder](Account-Cruders) |

## Translation in one paragraph

Almost every asset accepts a `Locale` key (default `en_us`). Define the same identifier again in a second file with `Locale: es_es` and Spanish-speaking players automatically get that version — everyone else falls back to `en_us`. This works the same way for messages, items, snippets, blocks, inventories, areas, and positionables.

## Full reference documentation

These wiki pages are guides. The exhaustive field-by-field reference — every option, every API method — lives in the repository under [`/docs/`](https://github.com/anjoismysign/BlobLib/tree/master/docs), with ready-to-use example files in [`/docs/data-asset/examples/`](https://github.com/anjoismysign/BlobLib/tree/master/docs/data-asset/examples).
