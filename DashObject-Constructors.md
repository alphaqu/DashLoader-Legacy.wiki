DashLoader is very sensitive to constructors. But the basic format is that you have 2 constructors. One for the conversion and one for the Serializer. 

## Creation Constructor
```java
public DashObject(OriginalObject originalObject, DashRegistry dashRegistry) {
}
```
The Original object (AKA targetObject) is the object you are adding support to, and the DashRegistry is covered more in its own article here. So as an example if you are adding support for an `IsAlphaProperty` the original object would be an IsAlphaProperty instance. 

In some cases, your constructor does not need some of the parameters and in those scenarios to cut down on code you can add an `@DashConstructor` annotation that modifies the required parameters. And increases code clarity. Here are all of the modes:
```java
@DashConstructor(ConstructorMode.FULL)
public DashObject(OriginalObject originalObject, DashRegistry dashRegistry, ExtraVariables extraVariables) {}
```
```java
@DashConstructor(ConstructorMode.OBJECT_EXTRA)
public DashObject(OriginalObject originalObject, ExtraVariables extraVariables) {}
```
```java
@DashConstructor(ConstructorMode.DEFAULT_PARAMETERS) // If you don't have an annotation this is the default one.
public DashObject(OriginalObject originalObject, DashRegistry dashRegistry) {}
```
```java
@DashConstructor(ConstructorMode.OBJECT)
public DashObject(OriginalObject originalObject) {}
```
```java
@DashConstructor(ConstructorMode.EMPTY)
public DashObject() {}
```

### ExtraVariable
You might have spotted the `ExtraVariable` parameter. This is a very specialized Object that is sometimes needed. It contains 3 objects that are filled depending on what type you are adding support to. Here are all of the Mappings: 
* `PROPERTY`: extraVariable1 is the Property Value HashCode in case you want to save where your compatible<?> is for the next launch. (Used in EnumProperty)
* `PROPERTY_VALUE` : extraVariable1 is the PropertyHashCode incase you want to save where your property<?> is for next launch.

## Serializer Constructor
Every DashObject has another Constructor called the Serializer Constructor or ActiveJ Constructor. This is the constructor which the serializer uses to create your DashObject. Every Field that you have added the `@Serialize(order = X)` tag to is a parameter in the constructor so as an example:
```java
    @Serialize(order = 0)
    public final Pointer2PointerMap components;

    @Serialize(order = 1)
    public final Pointer2ObjectMap<byte[]> stateCache;

    MultipartBakedModel toApply;

    public DashMultipartBakedModel(@Deserialize("components") Pointer2PointerMap components,
                                   @Deserialize("stateCache") Pointer2ObjectMap<byte[]> stateCache) {
        this.components = components;
        this.stateCache = stateCache;
    }
```
The `@Deserialize("")` Annotation tells the ActiveJ serializer that the parameter `components` in the constructor is the setter for the field `components`. 
## Access
The ActiveJ Serializer is highly sensitive to non-public constructor/fields. Please make all of your constructors public or the ActiveJ Serializer is going to throw an Exception which is sometimes very vague.