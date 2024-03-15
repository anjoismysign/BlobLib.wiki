### InventoryButton
* [InventoryButton](https://github.com/anjoismysign/BlobLib/wiki/InventoryButton)
### Fields
* All BlobInventories have fields. If a required field is missing in the configuration, it will log it in console.
* ❌ = Required
* ✅ = Optional
#
* Title _(The title of the inventory)_ [❌]
    1. ```yml
       #your key would be the name of your file. if your file is "inventory_1.yml", then the key is "inventory_1"
       Title: '&lRULES'
       ```
    1. ```yml
       inventory_1: # your BlobInventory key would be "inventory_1"
         Title: '&lRULES'
       ```
    1. ```yml
       myServerLOLomgYOLO:
         inventory_1: # your BlobInventory key would be "myServerLOLomgYOLO.inventory_1"
           Title: '&lRULES'
       ```
* Size _(The size of your inventory)_ [❌]
    1. ```yml
       #your key would be the name of your file. if your file is "inventory_1.yml", then the key is "inventory_1"
       Title: '&lRULES'
       Size: 54
       ```
    1. ```yml
       inventory_1: # your BlobInventory key would be "inventory_1"
         Title: '&lRULES'
         Size: 54
       ```
    1. ```yml
       myServerLOLomgYOLO:
         inventory_1: # your BlobInventory key would be "myServerLOLomgYOLO.inventory_1"
           Title: '&lRULES'
           Size: 54
       ```
* Buttons _(The buttons of your inventory)_ [❌]
    1. ```yml
       #your key would be the name of your file. if your file is "inventory_1.yml", then the key is "inventory_1"
       Title: '&lRULES'
       Size: 27
       Buttons:
         Background:
           ItemStack: myServerLOLomgYOLO.background
           Slot: 0-26
       ```
    1. ```yml
       inventory_1: # your BlobInventory key would be "inventory_1"
         Title: '&lRULES'
         Size: 27
         Buttons:
           Background:
             ItemStack: myServerLOLomgYOLO.background
             Slot: 0-26
       ```
    1. ```yml
       myServerLOLomgYOLO:
         inventory_1: # your BlobInventory key would be "myServerLOLomgYOLO.inventory_1"
           Title: '&lRULES'
           Size: 27
           Buttons:
             Background:
               ItemStack: myServerLOLomgYOLO.background
               Slot: 0-26
       ```
* Locale _(The locale of your inventory)_ [✅] **Defaults to en_us**
    1. ```yml
       #your key would be the name of your file. if your file is "inventory_1.yml", then the key is "inventory_1"
       Locale: es_es
       Title: '&lREGLAS'
       Size: 27
       Buttons:
         Background:
           ItemStack: myServerLOLomgYOLO.background
           Slot: 0-26
       ```
    1. ```yml
       Locale: es_es
       inventory_1: # your BlobInventory key would be "inventory_1"
         Title: '&lREGLAS'
         Size: 27
         Buttons:
           Background:
             ItemStack: myServerLOLomgYOLO.background
             Slot: 0-26
       ```
    1. ```yml
       Locale: es_es
       myServerLOLomgYOLO:
         inventory_1: # your BlobInventory key would be "myServerLOLomgYOLO.inventory_1"
           Title: '&lREGLAS'
           Size: 27
           Buttons:
             Background:
               ItemStack: myServerLOLomgYOLO.background
               Slot: 0-26
       ```