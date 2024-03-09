# Introduction
BlobLib allows constructing items directly from YAML files. This is useful in cases such as TranslatableItem (having items that translate during runtime) and BlobInventory (user interfaces used in plugins that allow server administrators to customize them to their liking, even translating during runtime).

### Material
* [1.17](https://helpch.at/docs/1.17/org/bukkit/Material.html)
* [1.18](https://helpch.at/docs/1.18/org/bukkit/Material.html)
* [1.19](https://helpch.at/docs/1.19/org/bukkit/Material.html)
* [1.20](https://helpch.at/docs/1.20/org/bukkit/Material.html)
### Enchantment
* [DigMinecraft](https://www.digminecraft.com/lists/enchantment_list_pc.php)
### ItemFlag
* [1.17](https://helpch.at/docs/1.17/org/bukkit/inventory/ItemFlag.html)
* [1.18](https://helpch.at/docs/1.18/org/bukkit/inventory/ItemFlag.html)
* [1.19](https://helpch.at/docs/1.19/org/bukkit/inventory/ItemFlag.html)
* [1.20](https://helpch.at/docs/1.20/org/bukkit/inventory/ItemFlag.html)
### Attribute
* [1.17](https://helpch.at/docs/1.17/org/bukkit/attribute/Attribute.html)
* [1.18](https://helpch.at/docs/1.18/org/bukkit/attribute/Attribute.html)
* [1.19](https://helpch.at/docs/1.19/org/bukkit/attribute/Attribute.html)
* [1.20](https://helpch.at/docs/1.20/org/bukkit/attribute/Attribute.html)
### Attribute Operation (AttributeModifier.Operation)
* [1.17](https://helpch.at/docs/1.17/org/bukkit/attribute/AttributeModifier.Operation.html)
* [1.18](https://helpch.at/docs/1.18/org/bukkit/attribute/AttributeModifier.Operation.html)
* [1.19](https://helpch.at/docs/1.19/org/bukkit/attribute/AttributeModifier.Operation.html)
* [1.20](https://helpch.at/docs/1.20/org/bukkit/attribute/AttributeModifier.Operation.html)
### Fields
* All BlobSounds have fields. If a required field is missing in the configuration, it will log it in console.
* ❌ = Required
* ✅ = Optional
#
* Material _(The ItemStack material. If using player heads with textures, type_ "HEAD-%" _replacing_ "%" _with the URL of the minecraft skin)_ [❌]
    1. Material: DIRT
    1. Material: HEAD-https://textures.minecraft.net/texture/64c164bac2184a76a1ee96913242e335f1d411caff51205ea39b205e6f8f058a
* Amount _(The amount of the ItemStack. Dirt can stack up to 64 naturally, eggs can stack up to 16 naturally. Valid amount range: 1 - 127)_ [✅] **Defaults to 1**
    1. Amount: 1
    1. Amount: 127
* DisplayName _(The display name of the ItemStack. If not set, it won't have a display name)_ [✅]
    1. DisplayName: '&6First Dirt'
* Lore _(The lore of the ItemStack. If not set, it won't have a lore. It's a list)_ [✅]
    1. ```yml
       Lore:
       - '&6&lLEGENDARY TALISMAN'```
* CustomModelData _(The Custom Model Data of the ItemStack)_ [✅]
    1. CustomModelData: 1
* Unbreakable _(Whether this ItemStack will be unbreakable, either "true" or "false")_ [✅]
    1. Unbreakable: true
* Color _(To color the leather armor. It's "R,G,B" splitted by commas and in values from 0 to 255)_ [✅]
    1. Color: '255,255,255' #white
* Enchantments _(A list of the enchantments using the minecraft enchantment id and level)_ [✅]
    1. ```yml
       Enchantments:
       - 'unbreaking,5'
       - 'sharpness,10'```
* ShowAllItemFlags _(Whether to show all item flags since by default BlobLib hides them all)_ [✅] **Defaults to false**
* ItemFlags _(A list of the ItemFlags)_ [✅]
    1. ```yml
       ItemFlags:
       - 'HIDE_ATTRIBUTES'
       - 'HIDE_UNBREAKABLE'```
* Attributes _(A map of attributes)_ [✅]
    1. ```yml
       Attributes:
         GENERIC_MOVEMENT_SPEED:
           Amount: 0.05
           Operation: ADD_SCALAR
         GENERIC_ARMOR:
           Amount: 2.0
           Operation: ADD_NUMBER```