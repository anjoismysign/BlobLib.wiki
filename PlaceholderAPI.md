# PlaceholderAPI

If [PlaceholderAPI](https://github.com/PlaceholderAPI/PlaceholderAPI) is installed, BlobLib exposes your [TranslatableSnippets](TranslatableSnippet) as placeholders:

```
%bloblibtranslatable_snippet_<key>%
```

For example, with this snippet defined:

```yaml
# plugins/BlobLib/TranslatableSnippet/labels.yml
server_prefix:
  Snippet: '&8[&6MyServer&8]'
```

`%bloblibtranslatable_snippet_server_prefix%` renders the prefix anywhere PlaceholderAPI works — scoreboards, chat formats, holograms — resolved in each player's language.
