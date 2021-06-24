
# What are they?
Features are the modules of DashLoader and they work together to make minecraft load as fast as possible. But sometimes some features make some mods incompatible as they might have conflicts or just no knowlage of what the mod does/has.
# The features
* `MODEL_LOADER` The modelloader caches the models/blockstates/many atlases this is also the feature that causes most incompatibilities, if you use any custom property/bakedmodel classes you want to turn this off or add a Dash class to it that our serializer can understand.
* `PARTICLES` This one holds all of the particles and the particle atlas, if you do anything with particles and it does not work try turning this off and see if it fixes the issue.
* `FONTS` Well it holds fonts! 
* `SPLASH_TEXT` This one caches the Splash Text in the main menu (yes we did that)
* `SHADERS` Currently off by default
* `SOUND_DISABLE_EXIST_CHECK` This one turns off the check that checks if the sound file exists. if you are in dev and you  work with sounds turning this feature off might save confusion in the future. 
* `MODELIDENTIFIER_FASTEQUALS` This one overrides the .equals method in ModelIdentifier with a much faster one, if you also have a custom implementation you want to turn this off.
* `UNICODETEXTUREFONT_FASTGETID` This adds a heavily optimised getId method to the UnicodeClass. Only turn this off if its causing issues or if you use a diffrent template.
* `SUFFIXARRAY_FASTBUILD` This makes it use the parallel quicksort method instead of the single threaded one.
* `LANGUAGE_FASTLOAD` Very tiny optimization that makese it use forEach instead of iterator loops.
* `WATERMARK` Our watermark in the main menu. If you are a mod and you turn this off i will question why you are such a wierd person.
## How do i turn some off?
To turn off a feature you want to add a line to your fabric.mod.json, and then you put in the Feature ID as a string into the list.
```json
  "custom": {
         "dashloader:disablefeature": [
        ]
    }
```
So if you want to turn Particle and Font Features you do.
```json
  "custom": {
         "dashloader:disablefeature": [
         PARTICLES,
         FONTS
        ]
    }
```