The activeJ serializer has a ton of Serialization Annotations that you need to add for every value your DashObject holds. This page will go through most of them and in both kotlin and java.

## ActiveJ Path
Most of the Annotations below (Except @Serialize) has an optional value called `path` which declares where the annotation applies. This is used for example in generics so if I have an ArrayList and I want to tell the ActiveJ serializer that the value INSIDE can be null I would do:
```java
@SerializeNullable(path = {0})
```
Here is a good example. from the activeJ docs

```java
@Serialize(order = 0)
@SerializeNullable() // refers to Map<String, Map<Integer, Float[]>>
@SerializeNullable(path = {1}) // refers to Map<Integer, Float[]>
@SerializeNullable(path = {0}) // refers to String
@SerializeNullable(path = {1, 0}) // refers to Integer
@SerializeNullable(path = {1, 1}) // refers to Float[]
@SerializeNullable(path = {1, 1, 0}) //refers to the Float elements of the array
public Map<String, Map<Integer, Float[]>> complexMap;
```


## @Serialize
This annotation needs to be added on every field. And the order needs to iterate by 1 for every field you add. 
This can serialize all of the core java objects like collections, hashmaps, enums, primatives and more. It can also serialize other Dash Objects as they also have these annotations so for example this can serialize a `DashBakedQuad`

So as an example:

Java: 
```java
@Serialize(order = 0)
public boolean weird;

@Serialize(order = 1)
public String isAlphaJakob;
```

For kotlin instead of making the field public you need to create a getter for it like this.

Kotlin:
```kotlin
var weird: Boolean @Serialize(order = 0) get
var isAlphaJakob: String @Serialize(order = 1) get
```
## @SerializeNullable
This annotation tells the ActiveJ serializer that the field might be null.

Java: 
```java
@Serialize(order = 0)
@SerializeNullable
public boolean weird;

@Serialize(order = 1)
@SerializeNullable
public String isAlphaJakob;
```

Kotlin:
```kotlin
var weird: Boolean @Serialize(order = 0) @SerializeNullable get
var isAlphaJakob: String @Serialize(order = 1) @SerializeNullable get
```

## @SerializeSubclasses
This annotation declares that there are multiple subclasses that can be in this field. 

Java:
```java
    @Serialize(order = 2)
    @SerializeSubclasses(value = {
            DashAlphaThatIsCool.class,
            DashAlphaThatIsNotCool.class
    })
    public DashAlpha alpha;
```



Kotlin:
```kotlin
    var alpha: DashAlpha @Serialize(order = 2) 
    @SerializeSubclasses(value = {
            DashAlphaThatIsCool.class,
            DashAlphaThatIsNotCool.class
        }) get;
```