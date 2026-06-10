# BlobMessage

A BlobMessage bundles everything a player should see and hear at one moment — chat text, an actionbar, a title/subtitle, and optionally a sound — under a single key like `MyGame.Welcome`. Plugins send the key; you control what it looks like, in every language.

## Quick start

Create `plugins/BlobLib/BlobMessage/myplugin_lang.yml` (the file name must end in `_lang.yml`):

```yaml
MyGame:
  Welcome:
    Type: CHAT
    Message: '&aWelcome back, %player%!'
```

Run `/bloblib reload`. The message is now available under the key `MyGame.Welcome`.

## What do you want the player to see?

Pick a `Type` based on where the text should appear:

| You want… | Type |
|---|---|
| A chat line | `CHAT` |
| Text above the hotbar | `ACTIONBAR` |
| A big title on screen | `TITLE` |
| Several at once | Combine them: `CHAT_TITLE`, `CHAT_ACTIONBAR`, `ACTIONBAR_TITLE`, `CHAT_ACTIONBAR_TITLE` |

Plain `CHAT` and `ACTIONBAR` use a `Message` field. Combined types use one field per part: `Chat`, `Actionbar`, `Title`, `Subtitle`. Color codes use `&` (e.g. `&a`, `&l`).

## Recipes

**A dramatic death screen — title, subtitle, and sound:**

```yaml
MyGame:
  Death:
    Type: TITLE
    Title: '&c&lYOU DIED'
    Subtitle: '&7Better luck next time'
    FadeIn: 5      # ticks
    Stay: 60
    FadeOut: 10
    BlobSound: System.Alert      # reference any BlobSound by key
```

**A clickable chat link:**

```yaml
MyGame:
  Vote:
    Type: CHAT
    Message: '&bClick here to vote for the server!'
    Hover: '&7Opens the voting page'
    ClickEvent:
      Action: OPEN_URL
      Value: 'https://example.com/vote'
```

**Translate it to Spanish** — create a second file (e.g. `myplugin_es_es_lang.yml`) with a `Locale` at the top and the same keys:

```yaml
Locale: es_es
MyGame:
  Welcome:
    Type: CHAT
    Message: '&a¡Bienvenido de nuevo, %player%!'
```

Players whose client language is Spanish get this version automatically; everyone else falls back to `en_us`.

## Sending it from code

```java
BlobMessage message = BlobLibMessageAPI.getInstance()
        .getMessage("MyGame.Welcome", player);   // resolved in the player's locale
if (message != null) {
    message.modder()
            .replace("%player%", player.getName())
            .get()
            .handle(player);    // sends the text + plays the sound, all in one call
}
```

To broadcast to everyone (each player in their own language):

```java
BlobLibMessageAPI.getInstance().broadcast("MyGame.Welcome",
        modder -> modder.replace("%player%", player.getName()));
```

## Full reference

Every field, message class, and API method: [docs/data-asset/blob-message.md](https://github.com/anjoismysign/BlobLib/blob/master/docs/data-asset/blob-message.md). Ready-made examples: [docs/data-asset/examples](https://github.com/anjoismysign/BlobLib/tree/master/docs/data-asset/examples).
