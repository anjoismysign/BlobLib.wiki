### TranslatableBlock
BlobLib allows translating blocks of lines of text. A block is a list of lines of text that respects the order (from first to last).
### Fields
* All TranslatableBlocks have fields. If a required field is missing in the configuration, it will log it in console.
* ❌ = Required
* ✅ = Optional
#
* Block _(The block of text to be translated)_ [❌]
    1. ```yml
       #your key would be the name of your file. if your file is "rules.yml", then the key is "rules"
       Block:
       - "&f1. &7No swearing"
       - "&f1. &7No NSFW"
       - "&f1. &7No cheating"
       - "&f1. &7Respect others"```
    1. ```yml
       rules: # your TranslatableBlock key would be "rules"
         Block:
         - "&f1. &7No swearing"
         - "&f1. &7No NSFW"
         - "&f1. &7No cheating"
         - "&f1. &7Respect others"```
    1. ```yml
       myServerLOLomgYOLO:
         rules: # your TranslatableBlock key would be "myServerLOLomgYOLO.rules"
           Block:
           - "&f1. &7No swearing"
           - "&f1. &7No NSFW"
           - "&f1. &7No cheating"
           - "&f1. &7Respect others"```
* Locale _(The locale of this TranslatableSnippet)_ [✅] **Defaults to en_us**
    1. ```yml
       #your key would be the name of your file. if your file is "rules.yml", then the key is "rules"
       Locale: es_es
       Block:
       - "&f1. &7No malas palabras"
       - "&f1. &7Nada NSFW"
       - "&f1. &7No hacer trampa"
       - "&f1. &7Respetar los demas"```
    1. ```yml
       Locale: es_es
       rules: # your TranslatableBlock key would be "rules"
         Block:
         - "&f1. &7No malas palabras"
         - "&f1. &7Nada NSFW"
         - "&f1. &7No hacer trampa"
         - "&f1. &7Respetar los demas"```
    1. ```yml
       Locale: es_es
       myServerLOLomgYOLO:
         rules: # your TranslatableBlock key would be "myServerLOLomgYOLO.rules"
           Block:
           - "&f1. &7No malas palabras"
           - "&f1. &7Nada NSFW"
           - "&f1. &7No hacer trampa"
           - "&f1. &7Respetar los demas"```
