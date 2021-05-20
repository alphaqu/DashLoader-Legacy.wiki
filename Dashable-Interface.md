## Introduction

Dash works by having a copy with the object with its values and has a system for reconstructing the original object on
next launch, if you are adding custom objects for your mod to be supported with dash you will need to understand and
create a `Dashable` object. A lot of common minecraft objects are already created, and you may use them in
your `Dashable` object as the serializer supports subObjects.

## Implementation

Lets look at a very simple `Dashable` Object and then look at a more complex one.

###

This is the `DashWeightedBakedModel` `Dashable` Object. Because this is a model it instead implements
`DashModel`But the structure is nearly the same. We will walk through its structure.

```java
public class DashWeightedBakedModel implements DashModel {

    @Serialize(order = 0)
    public List<DashWeightedModelEntry> models;

    public DashWeightedBakedModel(@Deserialize("models") List<DashWeightedModelEntry> models) {
        this.models = models;
    }

    public DashWeightedBakedModel(WeightedBakedModel model, DashRegistry registry) {
        this.models = new ArrayList<>();
        ((WeightedBakedModelAccessor) model).getModels().forEach(entry -> this.models.add(new DashWeightedModelEntry(entry, registry)));
    }

    @Override
    public BakedModel toUndash(DashRegistry registry) {
        List<WeightedBakedModel.Entry> modelsOut = new ArrayList<>();
        models.forEach(dashWeightedModelEntry -> modelsOut.add((dashWeightedModelEntry.toUndash(registry))));
        return new WeightedBakedModel(modelsOut);
    }

    @Override
    public int getStage() {
        return 1;
    }
}
```

###

What you see here is that we hold all of our models in this list, what is different is that you see the
annotation `@Serializer(order = 0)`, This is from the activeJ serializer that we use for serializing/deserializing
objects. Their documentation can be found [here](https://serializer.activej.io/examples.html). Please note that all the variables you want to save NEED to be public
for the serializer to access it.

```java
@Serialize(order = 0)
public List<DashWeightedModelEntry> models;
```

###

This is the constructor which is the other piece of the puzzle. It takes all the variables you have declared to
serialize and adds the
`@Deserialize` annotation, this is, so the serializer can reconstruct it on next launch. The annotation needs the exact
name of the variable.

```java
public DashWeightedBakedModel(@Deserialize("models") List<DashWeightedModelEntry> models){
        this.models=models;
        }
```

###

This is the heart of the `Dashable` Interface, The toUndash method. It takes all the variables and reconstructs the
original object. For subObjects you may stack toUndash methods on top of another. Like seen in the forEach loop. The
registry will be explained after this as it is very important for keeping ram usage down and speed up.

```java
@Override
public BakedModel toUndash(DashRegistry registry){
        List<WeightedBakedModel.Entry>modelsOut=new ArrayList<>();
        models.forEach(dashWeightedModelEntry->modelsOut.add((dashWeightedModelEntry.toUndash(registry))));
        return new WeightedBakedModel(modelsOut);
        }
```
## Registry
The registry holds a very important purpose. De-duplicating entries and keeping speeds high, 
Most of the common Objects should be serialized through the registry these include
- `BlockState`
- `MultipartModelSelectors`
- `Identifier`
- `BakedModel` (Children models that you might hold)
- `Sprite`
- `NativeImage`
- `Font`
- `Property`

If you hold any of these you are highly recommended using the `createThingPointer()` method to create a pointer to the entry
and on the next launch get that `Thing` with the `getThing(Long pointer)` method.

