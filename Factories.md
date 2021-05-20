The basic implementation to add support through the API is through so-called "factories". These are objects that allow
you to add support without requiring DashLoader in your mod. A basic factory might look like this.

```java
public class CustomFactory implements FactoryType {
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
}
```

### Class header

To create a factory you need to implement the `Factory` interface of the Type you are trying to add support to.
For more info check the FactoryTypes info below in this page.

```java
public class CustomFactory implements FactoryType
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

## FactoryTypes

The Factory that you implement needs to correspond to the Type of that object. 
Below are the different types of `Factory` that you can implement.
Some of these also populate the K var1 variable, and the usage of it is marked below.


`K var1` returns:
- `FontFactory` List of predicates if available. else null.
- `PropertyFactory` Registry pointer of your property object.
- `PredicateFactory` Returns the state manager
- `FontFactory` Nothing

## PropertyFactory

If you are adding custom properties you need to instead implement the `PropertyFactory` interface else it will not work.
There are some key differences between this and the Factory.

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
### Register
If you have created your factories you want to tell DashLoader that they exist, you do this by creating a List in your `fabric.mod.json` and showing the file path here is an example
```json
...
  "custom": {
    "dashloader:factory":  [
      "net.quantumfusion.dashloader.api.models.BasicBakedModelFactory",
      "net.quantumfusion.dashloader.api.models.MultipartBakedModelFactory"
     ],
  }
...
```
