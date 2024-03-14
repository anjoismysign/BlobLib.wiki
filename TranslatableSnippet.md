### TranslatableSnippet
BlobLib allows translating specific lines of texts. A line of text is called a snippet.
### Fields
* All TranslatableSnippets have fields. If a required field is missing in the configuration, it will log it in console.
* ❌ = Required
* ✅ = Optional
#
* Snippet _(The snippet of text to be translated)_ [❌]
    1. ```yml
       #your key would be the name of your file. if your file is "epic_event.yml", then the key is "epic_event"
       Snippet: "&5An epic event has taken place"```
    1. ```yml
       epic_event: # your TranslatableSnippet key would be "epic_event"
         Snippet: "&5An epic event has taken place"```
    1. ```yml
       myServerLOLomgYOLO:
         epic_event: # your TranslatableSnippet key would be "myServerLOLomgYOLO.epic_event"
           Snippet: "&5An epic event has taken place"```
* Locale _(The locale of this TranslatableSnippet)_ [✅] **Defaults to en_us**
    1. ```yml
       #your key would be the name of your file. if your file is "epic_event.yml", then the key is "epic_event"
       Locale: es_es
       Snippet: "&5Un evento épico acaba de tener lugar"```
    1. ```yml
       Locale: es_es
       epic_event: # your TranslatableSnippet key would be "epic_event"
         Snippet: "&5Un evento épico acaba de tener lugar"```
    1. ```yml
       Locale: es_es
       myServerLOLomgYOLO:
         epic_event: # your TranslatableSnippet key would be "myServerLOLomgYOLO.epic_event"
           Snippet: "&5Un evento épico acaba de tener lugar"```
