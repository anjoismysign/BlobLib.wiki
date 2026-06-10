# Commands

All BlobLib commands live under `/bloblib`.

| Command | What it does |
|---|---|
| `/bloblib reload` | Reloads BlobLib and every compatible plugin built on it. Run this after editing any asset file. |
| `/bloblib blobinventory open <key> [player]` | Opens a [BlobInventory](BlobInventory) — great for testing menus you just wrote. |
| `/bloblib blobsound send <key> [player]` | Plays a [BlobSound](BlobSound) so you can tune volume/pitch by ear. |
| `/bloblib translatableitem <get/give> <key> [player]` | Hands over a [TranslatableItem](TranslatableItem). |
| `/bloblib download GitHub <user>/<repository>` | Downloads a plugin release straight from GitHub. |
| `/bloblib update [plugin]` | Updates a plugin (or BlobLib itself when no plugin is given). |
| `/bloblib closeinventory <player>` | Closes a player's open inventory (useful inside [Actions](Action)). |

Tab-completion works on every argument — keys are suggested from whatever is currently loaded.
