DashObjects have a lot in common as they are all data classes. This page goes through all of the similarities but individual guides cover everything that is unique about the specific object you are trying to add support to.

## DashRegistry
The `DashRegistry` holds common objects and deduplicates them to reduce memory and greatly increases speed. If your model, for example, holds a sprite you should not save the sprite in your model but instead, create a pointer to it through the `DashRegistry`which you get in your constructor by default. Then on the next launch, you can get back that sprite with `dashRegistry.getSprite(pointer)`;


## @DashObject
Every DashObject holds an annotation that tells what you are trying to add support to. In this case, this would be the original object that you are going to serialize for the next launch. Currently, this annotation is very simple but more features will come to it in the future.

### Basic usage
```java
@DashObject(UnicodeTextureFont.class)
```
If you were adding support for a custom font, in this case, `UnicodeTextureFont` you would create the DashObject that holds all of its value and have the `@DashObject` annotation which tells what the target object is. in this case, the target or "raw" object is `UnicodeTextureFont`. This tells DashLoader that `UnicodeTextureFont` has a DashObject for it and that it should proceed with serialization.

### Advanced Usage
```java
@DashObject(value = UnicodeTextureFont.class, overrideType = FactoryType.FONT)
```
`FactoryType` Declares what kind of object you are adding support to. Most of the time this can be identified automatically by which DashFactory you implement but in some rare cases (like if you implement multiple things) it cannot identify it and will crash. In that case adding `overrideType = FactoryType.FONT` ensures that the FactoryType is exactly what you expect and allow everything to work properly.

## Registration
Every DashObject needs to be registered so that DashLoader can detect it. The most simple way is to add it through the `fabric.mod.json` by adding your DashObject in the custom variables. In this case if you are adding UnicodeTextureFont support and your DashObject is `DashUnicodeTextureFont` you would add
```json
  "custom": {
    "dashloader:customobject": [
      "net.quantumfusion.dashloader.font.DashUnicodeTextureFont"
    ]
  },
```