# Introduction
The API works as a proxy to add support to mods without shipped dependencies. Your custom baked model will have a Dash equivalent. That Object will hold every single value that you wanna save but with annotations that the activej serializer can read.
## DashModel
### Values
```java
@Serialize(order = 0)
    public DashModelTransformation transformation;
    @Serialize(order = 1)
    public DashModelOverrideList itemPropertyOverrides;
    @Serialize(order = 2)
    public Long spritePointer;
    @Serialize(order = 3)
    public boolean sideLit;
```
The `@Serialize(order = 0)` tells the serializer that it should be serialized and the order is wherein the object should be. So if you have multiple values iterate the order. If your value can be null add the `@SerializeNullable()`. more info is available on the activeJ example page here.

### Constructors
```java
public DashBuiltinBakedModel(
            @Deserialize("transformation") DashModelTransformation transformation,
            @Deserialize("itemPropertyOverrides") DashModelOverrideList itemPropertyOverrides,
            @Deserialize("spritePointer") Long spritePointer,
            @Deserialize("sideLit") boolean sideLit) {
        this.transformation = transformation;
        this.itemPropertyOverrides = itemPropertyOverrides;
        this.spritePointer = spritePointer;
        this.sideLit = sideLit;
    }
```
Here is the constructor. It's a constructor will all of the values. The only different thing here is that you need to add the `@Deserialize("name")` annotation where the string is the exact name on the value.

```java
    public DashBuiltinBakedModel(BuiltinBakedModel builtinBakedModel, DashRegistry registry) {
        BuiltinBakedModelAccessor access = ((BuiltinBakedModelAccessor) builtinBakedModel);
        transformation = new DashModelTransformation(access.getTransformation());
        itemPropertyOverrides = new DashModelOverrideList(access.getItemPropertyOverrides(), registry);
        spritePointer = registry.createSpritePointer(access.getSprite());
        sideLit = access.getSideLit();
    }
```
Here is the other constructor. This gets called from your `DashModelFactory`. And here we get 2 values. The original BakedModel and the DashRegistry. The registry holds a lot of things and if you can you should always register something to the registry using its methods. In this case, the `Sprite` gets added using the `registry.createSpritePointer(Sprite sprite)` and it returns a pointer that you can later retrieve.
### toUndash
```java
    @Override
    public BakedModel toUndash(DashRegistry registry) {
        Sprite sprite = registry.getSprite(spritePointer);
        return new BuiltinBakedModel(transformation.toUndash(), itemPropertyOverrides.toUndash(registry), sprite, sideLit);
    }
```
This gets called when it has deserialized. This is where you create the original BakedModel through your proxy. We retrieve the sprite with the pointer from the serialization step and we set the values. 
```java
@Override
    public int getStage() {
        return 2;
    }
```
This sets when the model will be serialized. It starts with 0 and iterates up. This is made so that if you hold children models in your model you should have your parent at a higher value so the children are guaranteed to be created when the parent needs them.
```java
    @Override
    public void apply(DashRegistry registry) {
        itemPropertyOverrides.applyOverrides(registry);
    }
```
This apply stage gets called after toUndash. This gets called when all of the models have been added to the Registry as the toUndash stage is multithreaded some models might not be added to the registry yet and trying to find a model from the registry might then fail. this is why all of those actions get later called on the apply stage.
## DashModelFactory
This is the proxy I've been talking about.
```java
@Override
    public <K> DashModel toDash(BakedModel model, DashRegistry registry) {
        return new DashBuiltinBakedModel((BuiltinBakedModel) model, registry);
    }
```
This will get called when your BakedModel gets detected and we have 2 variables. The raw model and the Registry. Which in the ideal case should go directly to your DashBakedModel that we explained above.
```java
@Override
    public Class<? extends BakedModel> getModelType() {
        return BuiltinBakedModel.class;
    }
```
Here you put in the model that you wanna serialize.
```java
@Override
    public Class<? extends DashModel> getDashModelType() {
        return DashBuiltinBakedModel.class;
    }
```
And here you put in the Dash equivalent. 
## Register
To register your custom model you want to add it to your custom values in your `fabric.mod.json`
```json
...
  "custom": {
    "dashloader:customfactory":  [
      "net.quantumfusion.dashloader.cache.models.factory.DashWeightedBakedModelFactory",
      "net.quantumfusion.dashloader.cache.models.factory.DashMultipartBakedModelFactory"
    ]
  },
...
```