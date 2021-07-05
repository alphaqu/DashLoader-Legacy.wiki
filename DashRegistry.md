## Introduction
The DashRegistry is a class that deduplicates and highly multithreaded's common objects. Your Objects are in one of DashRegistries Int2ObjectMaps dependant on what kind of Object you have. Your Object can use the DashRegistry and is commonly a constructor parameter. If you hold any object that is supported by the DashRegistry you should use it to ensure that no duplicates of the same object exist while greatly increasing speeds.

### Here are all of the Objects it can hold.
* BlockState
* MultiPartModelSelector
* Identifier
* BakedModel
* Sprite
* Font
* NativeImage
* Property
* Comparable[1]
  * Boolean
  * Direction
  * Integer

##### Notice
[1] The comparable is used primarily to hold the Property Value, hence why it's known as `PROPERTY_VALUE` on the API level. But nothing will prevent you from storing the values it can hold and is commonly recommended. **WARNING** Please note if you have a custom property you cannot use this as Properties are initialized before Property Values are.

## Usage
To use the registry is extremely simple. On serialization use the `createThingPointer(thing)` method to register your object. It will return a pointer (int) to that object for the next launch. So as an example if you hold an Identifier in your DashObject you should use 
```java
    public int namePointer;

    public DashEmote(Emote emote, DashRegistry dashRegistry) {
        Identifier name = emote.getEmoteId;
        this.namePointer = dashRegistry.createIdentifierPointer(name);
    }
```

And on deserialization you should use `getThing(pointer)` to get the Object from the registry. Example: 

```java
    public int namePointer;

    public Emote toUndash(DashRegistry dashRegistry) {
        Identifier name = dashRegistry.getIdentifier(namePointer);
        return new Emote(name);
    }
```
