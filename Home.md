# DashLoader - API
Welcome to the DashLoader wiki. Here you will find documentation about our API which you can use to add mod support.

## Why

Hey, you might wonder why DashLoader is incompatible with so many mods and there are some core concepts you need to understand for that question to be answered. DashLoader works by caching most of the client assets through the ActiveJ Serializer which is among the fastest in java. This serializer requires understanding what the object is and how to serialize it and for it to do that every object requires annotations. Furthermore, DashLoader needs to understand how to create the object back and where it should go. 

DashLoader cannot do this automatically as it has no context for how the object is used and it is very important that objects are handled correctly. When adding support.

## How
In this case, how you add support is by making a DashObject which is a data object which holds the values you need to reconstruct the original object for the next launch. For example, if you have a PropertyValue that holds chars then you would save the chars with your Dash version and then just create back the PropertyValue with that char. 

## DashRegistry
 `DashRegistry` holds common objects and deduplicates them to reduce memory and greatly increases speed. If your model, for example, holds a sprite you should not save the sprite in your model but instead, create a pointer to it through the `DashRegistry` which you get in your constructor by default. Then on the next launch, you can get back that sprite with `dashRegistry.getSprite(pointer);`

## I'm in!
To add DashLoader to your dev env add this to your build.gradle file.

Dependencies:
```gradle
modImplementation 'com.github.alphaqu:DashLoader:(LATEST_TAG)'
```
Repositories:
```gradle
maven { url 'https://jitpack.io' }
```

