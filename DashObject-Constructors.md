DashLoader is very sensitive to constructors. But the basic format is that you have 2 constructors. One for the conversion and one for the Serializer. The Conversion follows this format:

```java
public DashObject(OriginalObject originalObject, DashRegistry dashRegistry) {
}
```
The Original object (ALA targetObject) is the object you are adding support to, and the DashRegistry is covered more in its own article here.

The Serializer constructor holds all of its values and the @Deserialize annotations which tells the ActiveJ serializer that its the constructor for the variables.

WIP
