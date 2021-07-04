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

