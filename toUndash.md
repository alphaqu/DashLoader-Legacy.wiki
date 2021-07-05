###### Welcome to the last process of the DashAPI. This is your last journey for your DashObject and after this method, the DashObject will be killed and forgotten by a garbage collector.
The toUndash method is the method where you reconstruct your original object for it to be used in Minecraft. 

Every toUndash method has the [DashRegistry](https://github.com/alphaqu/DashLoader/wiki/DashRegistry) as the parameter for getting registered objects through their pointer. 
The return should return the object you are adding support to so as an example:
```java
    public Emote toUndash(DashRegistry dashRegistry) {
        Identifier name = dashRegistry.getIdentifier(this.namePointer);
        return new Emote(name);
    }
```

These can be pretty complex and long but at its core, it's one of the simplest methods to explain/create.

This method also only runs on the next launch and you can use all of the variables that you have annotated with `@Serialize` to reconstruct it. For more info about the Serializer Annotation go [here](https://github.com/alphaqu/DashLoader/wiki/ActiveJ-Annotations).