The basic implementation to add support through the API is through so-called "factories". These are objects that allow
you to add support without requiring DashLoader in your mod. Here is an example.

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
Here are the following types:
`PropertyFactory` If you are adding Properties.
`PredicateFactory` If you are adding custom model Predicates.
`ModelFactory` If you are adding a custom BakedModel Implementation.
`FontFactory` For custom Fonts.

So if you are implementing a custom font then it would look like this
```java
public class MyAwesomeFontFactory implements FontFactory
```

### Methods

The `toDash` method explains the name `Factory`, This creates the `Dashable` object that the serializer can interpret. We highly recommend the creation to be 100% in the constructor as this is just designed to be a wrapper.
It converts the source Object in this method and returns its `Dashable` counterpart.

- `OriginalObject object`: The source object
- `DashRegistry registry`: Registry for deduplication of common Data Classes.
- `Object var`: Depends on the FactoryType, JavaDocs explains all of them.

```java
@Override
public<K> DashObject toDash(OriginalObject object,DashRegistry registry,Object var){
        return new DashObject(variables...);
        }
```

###

These methods declare the Object that you are serializing and adding support to.

- `getType` Return the Original Object that you are converting to `Dashable` 
- `getDashType` Return the `Dashable` counterpart.

As an example
```java
    @Override
    public Class<? extends BakedModel> getType() {
        return MultipartBakedModel.class;
    }

    @Override
    public Class<? extends DashModel> getDashType() {
        return DashMultipartBakedModel.class;
    }
```

## PropertyFactory

If you are adding custom properties the `PropertyFactory` will have some minor changes as it contains 2 toDash and 2 getDashType. One is for the Property and the other one is for the Comparable that is the PropertyValue.

### Format

The PropertyFactory has 2 methods. One for the property and one for the value itself. This is done to reduce the ram
usage and decrease the objects to deserialize. The `DashProperty` holds the info required to reconstruct the `Property`
while the `DashPropertyValue` holds the value.

An example for this here:
```java
    @Override
    public DashProperty toDash(Property property, DashRegistry registry, Integer valuePointer) {
     //this creates the Dash version of the Property
        return new DashIntProperty((IntProperty) property);
    }

    @Override
    public DashPropertyValue toDash(Comparable<?> comparable, DashRegistry registry, Integer typePointer) {
    //this holds the Integer
        return new DashIntValue((Integer) comparable);
    }

    @Override
    public Class<? extends Property<?>> getType() {
    // the original Property
        return IntProperty.class;
    }

    @Override
    public Class<? extends DashProperty> getDashType() {
    // the Dash Property
        return DashIntProperty.class;
    }

    @Override
    public Class<? extends DashPropertyValue> getDashValueType() {
    // the Comparable Dash Holder
        return DashIntValue.class;
    }
```
## How to Register a Factory
If you have created your factories you want to tell DashLoader that they exist, you do this by creating a List in your `fabric.mod.json` and showing the exact path to the factory. 
```json
...
  "custom": {
    "dashloader:customfactory":  [
      "net.quantumfusion.dashloader.api.models.BasicBakedModelFactory",
      "net.quantumfusion.dashloader.api.models.MultipartBakedModelFactory"
     ],
  }
...
```
