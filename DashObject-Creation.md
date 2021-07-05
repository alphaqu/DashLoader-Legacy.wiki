DashLoader is very sensitive to constructors. But the basic format is that you have 2 constructors. One for the conversion and one for the Serializer. 

# Creation Constructor
```java
public DashObject(OriginalObject originalObject, DashRegistry dashRegistry) {
}
```
The Original object (AKA targetObject) is the object you are adding support to, and the DashRegistry is covered more in its own article [here](https://github.com/alphaqu/DashLoader/wiki/DashRegistry). So as an example if you are adding support for an `IsAlphaProperty` the original object would be an IsAlphaProperty instance. 

The creation constructor holds one purpose and it is to save all data required to reconstruct the object on next launch. The reason we do that is because the serializer has no context for what is important to save and what is not so you need to save all of the variables that you know you need and then create the original object back. Any variable that has the ActiveJ `@Serialize` annotation. will be saved for next launch. The reconstruction itself happens in the toUndash method covered [here](https://github.com/alphaqu/DashLoader/wiki/toUndash).

Lets create a Creation Constructor for a ModelRotation as an example.

The ModelRotation holds these values
```java
   public final Vec3f origin;
   public final Direction.Axis axis;
   public final float angle;
   public final boolean rescale;
```
And we need to save them. The primative values `angle` and `rescale` are natively supported so we can just have those as fields to our DashObject like this and set the values by getting them from our modelRotation.
```java
    @Serialize(order = 0)
    public final float angle;
    @Serialize(order = 1)
    public final boolean rescale;

    @DashConstructor(ConstructorType.OBJECT)
    public DashModelRotation(ModelRotation modelRotation) {
        angle = modelRotation.angle;
        rescale = modelRotation.rescale;
    }
````
If you wonder what the `@Serialize` means please check the [Serializer Annotations](https://github.com/alphaqu/DashLoader/wiki/ActiveJ-Annotations) page.


Now we need to serialize the other 2 values. and Vec3f already has a DashObject built-in into DashLoader so we can just add it by creating a `DashVec3f` by using its `Vec3f` Contructor. 
```java
    @Serialize(order = 0)
    public final float angle;
    @Serialize(order = 1)
    public final boolean rescale;
    @Serialize(order = 2)
    public final DashVec3f origin;

    @DashConstructor(ConstructorType.OBJECT)
    public DashModelRotation(ModelRotation modelRotation) {
        angle = modelRotation.angle;
        rescale = modelRotation.rescale;
        origin = new DashVec3f(modelRotation.origin);
    }
```

###### (A lot of object already have Dash versions please do DashXXX and fill the XXX by what value you want to check if it already exists)

Lastly we have our Direction.Axis which we can in this case save as a `String` and then reconstruct it by the `fromName` method that Direction.Axis provides.
```java
    @Serialize(order = 0)
    public final float angle;
    @Serialize(order = 1)
    public final boolean rescale;
    @Serialize(order = 2)
    public final DashVec3f origin;
    @Serialize(order = 3)
    public final String axis;

    @DashConstructor(ConstructorType.OBJECT)
    public DashModelRotation(ModelRotation modelRotation) {
        angle = modelRotation.angle;
        rescale = modelRotation.rescale;
        origin = new DashVec3f(modelRotation.origin);
        axis = modelRotation.axis.toString();
    }
```
Now you are done with this constructor. Now create a Serializer Constructor which is covered below
> See this example [here](https://github.com/alphaqu/DashLoader/blob/master/src/main/java/net/quantumfusion/dashloader/model/components/DashModelRotation.java)

# Serializer Constructor
Every DashObject has another Constructor called the Serializer Constructor or ActiveJ Constructor. This is the constructor which the serializer uses to create your DashObject instance. Every field that you have added the `@Serialize(order = X)` annotation to is a parameter that the serializer will save which means that is it a required parameter in the constructor. So from our previous example this would be its serializer constructor:
```java
    public DashModelRotation(@Deserialize("angle") float angle,
                             @Deserialize("rescale") boolean rescale
                             @Deserialize("origin") DashVec3f origin,
                             @Deserialize("axis") String axis
    ) {
        this.angle = angle;
        this.rescale = rescale;
        this.origin = origin;
        this.axis = axis;
    }
```
The `@Deserialize("")` Annotation tells the ActiveJ serializer that the parameter `components` in the constructor is the setter for the field `components`. 

There is not much more to this constructor but please note that this is NOT where you want to reconstruct the original object as this part is single-threaded. This reconstruction should only happen in the intended method `toUndash`covered [here](https://github.com/alphaqu/DashLoader/wiki/toUndash).
## Access
The ActiveJ Serializer is highly sensitive to non-public constructor/fields. Please make all of your constructors public or the ActiveJ Serializer is going to throw an Exception which is sometimes very vague.



# @DashConstructor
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
