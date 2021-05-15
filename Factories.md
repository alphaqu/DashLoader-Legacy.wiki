# Factories

The basic implementation to add support through the API is through so-called "factories". These are objects that allow
you to add support without requiring DashLoader in your mod. A basic factory might look like this.

```java
public class CustomFactory implements Factory<OriginalObject, DashObject> {
    @Override
    public <K> DashObject toDash(OriginalObject object, DashRegistry registry, K var) {
        return new DashObject(variables...);
    }

    @Override
    public Class<? extends OriginalObject> getType() {
        return OriginalObject.class;
    }

    @Override
    public Class<? extends DashObject> getDashType() {
        return DashObject.class;
    }

    @Override
    public FactoryType getFactoryType() {
        return FactoryType.TYPE;
    }
}
```

### Class header

To create a factory you need to implement the `Factory` interface (If you are adding custom properties you REQUIRE to
implement the `PropertyFactory` interface.). The type parameters are the
`Object` that you are serializing and its target `Dashable` variant which the serializer can interpret.

```java
public class CustomFactory implements ProxyFactory<OriginalObject, DashObject>
```

### Methods

The `toDash` method explains the name `Factory`, This creates the `Dashable` object that the serializer than interpret.
It converts the source Object in this method and returns its `Dashable` counterpart.

- OriginalObject object: The source object
- DashRegistry registry: Registry for deduplication of common Data Classes.
- K var: Extra variable, depends on the Factory Type, for more info check on FactoryTypes.

```java
@Override
public<K> DashObject toDash(OriginalObject object,DashRegistry registry,K var){
        return new DashObject(variables...);
        }
```

###

These methods declare the Objects that you are trying to support.

- `getType` Return the Original Object that you are converting to `Dashable`
- `getDashType` Return the `Dashable` counterpart.

```java
@Override
public Class<?extends OriginalObject> getType(){
        return OriginalObject.class;
    }

@Override
public Class<?extends DashObject> getDashType(){
        return DashObject.class;
    }
```

###

Return the type of the Factory. This type indicates which kind of `Object` you are trying to add support to.

```java
 @Override
public FactoryType getFactoryType(){
        return FactoryType.TYPE;
        }
```

## FactoryTypes

The FactoryType declares the Type of object you are trying to add support to. You are required to declare this.
Otherwise it will warn you in console about it not being set.

`K var1` returns:

- `MODEL` List of predicates if available. else null.
- `PROPERTY` Registry pointer of your property object.
- `PREDICATE` Returns the state manager
- `FONT` Nothing

## PropertyFactory

If you are adding custom properties you need to instead implement the `PropertyFactory` interface else it will not work.
There are some key diffrences between this and the Factory.

### Format

The PropertyFactory has 2 methods. One for the property and one for the value itself. This is done to reduce the ram
usage and decrease the objects to deserialize. The `DashProperty` holds the info required to reconstruct the `Property`
while the `DashPropertyValue` holds the value.

###Methods

Here your DashProperty gets created from your custom property Object.

```java
<Long> DashProperty toDash(Property<?> property,DashRegistry registry,Long var1);
```

And here you store the value of that property in your `DashPropertyValue` class.

```java
<K> DashPropertyValue toDash(Comparable<?> comparable,DashRegistry registry,K var1);
```

###

Do these like you do for the regular `Factory` and add the `getDashValueType()` method which returns
your `DashPropertyValue` class.

```java
@Override
public Class<?extends Property<?>> getType(){
        return IntProperty.class;
    }
```

```java
 @Override
public Class<?extends DashProperty> getDashType(){
        return DashIntProperty.class;
    }
```

```java
@Override
public Class<?extends DashPropertyValue> getDashValueType(){
        return DashIntValue.class;
    }
```
###
Dont forget to declare the factory type to `Property`
```java
@Override
    public FactoryType getFactoryType() {
        return FactoryType.PROPERTY;
    }
```

