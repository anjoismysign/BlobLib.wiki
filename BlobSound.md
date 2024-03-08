# BlobMessage

### Sounds
* [1.17](https://helpch.at/docs/1.17/org/bukkit/Sound.html)
* [1.18](https://helpch.at/docs/1.18/org/bukkit/Sound.html)
* [1.19](https://helpch.at/docs/1.19/org/bukkit/Sound.html)
* [1.20](https://helpch.at/docs/1.20/org/bukkit/Sound.html)
### SoundCategory
* [1.17](https://helpch.at/docs/1.17/org/bukkit/SoundCategory.html)
* [1.18](https://helpch.at/docs/1.18/org/bukkit/SoundCategory.html)
* [1.19](https://helpch.at/docs/1.19/org/bukkit/SoundCategory.html)
* [1.20](https://helpch.at/docs/1.20/org/bukkit/SoundCategory.html)
### Fields
* All BlobSounds have fields. If a required field is missing in the configuration, it will log it in console.
* ❌ = Required
* ✅ = Optional
#
1. Sound _(The sound itself)_ [❌]
1. Volume _(The volume, a decimal number. If Audience is WORLD, a value greater than 1 will increase the range of the sound)_ [❌]
1. Pitch _(The pitch. 1.0 being the default pitch, less than 1.0 being bass/low pitch, greater than 1.0 being high pitched sounds)_ [❌]
1. Category _(The SoundCategory)_ [✅]
1. Audience _(Who can listen to the sound, either WORLD which are all near players in the same world or PLAYER which is the one the sound is being sent)_ [✅] **Defaults to PLAYER**
