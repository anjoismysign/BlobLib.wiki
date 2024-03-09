### ItemStack
* [ItemStack](https://github.com/anjoismysign/BlobLib/wiki/ItemStack-(ItemStackReader))
### Fields
* All BlobSounds have fields. If a required field is missing in the configuration, it will log it in console.
* ❌ = Required
* ✅ = Optional
#
* ItemStack _(The ItemStack to display this TranslatableItem on the specific locale)_ [❌]
    1. ```yml
       #your key would be the name of your file. if your file is "legendary_dirt.yml", then the key is "legendary_dirt"
       ItemStack:
         Material: DIRT
         DisplayName: '&6First Dirt'
         Lore:
         - '&6&lLEGENDARY TALISMAN'```
    1. ```yml
       legendary_dirt: # your TranslatableItem key would be "legendary_dirt"
         ItemStack:
           Material: DIRT
           DisplayName: '&6First Dirt'
           Lore:
           - '&6&lLEGENDARY TALISMAN'```
    1. ```yml
       myServerLOLomgYOLO:
         legendary_dirt: # your TranslatableItem key would be "myServerLOLomgYOLO.legendary_dirt"
           ItemStack:
             Material: DIRT
             DisplayName: '&6First Dirt'
             Lore:
             - '&6&lLEGENDARY TALISMAN'```
* Locale _(The locale of this ItemStack, **GOES AT THE TOP OF THE FILE**)_ [✅] **Defaults to en_us**
    1. ```yml
       #your key would be the name of your file. if your file is "legendary_dirt.yml", then the key is "legendary_dirt"
       Locale: es_es
       ItemStack:
         Material: DIRT
         DisplayName: '&6Primera Tierra'
         Lore:
         - '&6&lTALISMAN LEGENDARIO'```
    1. ```yml
       Locale: es_es
       legendary_dirt: # your TranslatableItem key would be "legendary_dirt"
         ItemStack:
           Material: DIRT
           DisplayName: '&6Primera Tierra'
           Lore:
           - '&6&lTALISMAN LEGENDARIO'```
    1. ```yml
       Locale: es_es
       myServerLOLomgYOLO:
         legendary_dirt: # your TranslatableItem key would be "myServerLOLomgYOLO.legendary_dirt"
           ItemStack:
             Material: DIRT
             DisplayName: '&6Primera Tierra'
             Lore:
             - '&6&lTALISMAN LEGENDARIO'```