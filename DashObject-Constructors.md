DashLoader is very sensitive to constructors. But the basic format is that you have 2 constructors. One for the conversion and one for the Serializer. The Constructor Format looks like this:
```java
public DashObject(OriginalObject originalObject, DashRegistry dashRegistry) {
}
```
The Original object (ALA targetObject) is the object you are adding support to, and the DashRegistry is covered more in its own article here. So as an example if you are adding support for an `IsAlphaProperty` the original object would be an IsAlphaProperty instance. 

In some cases your constructor does not need some of the parameters and in those scenarios to cut down on code you can add an `@DashConstructor` annotation that modifies the required parameters. Here are all of the modes:
```java
@DashConstructor(ConstructorMode.FULL)
public DashObject(OriginalObject originalObject, DashRegistry dashRegistry, ExtraVariables extraVariables) {
}
```
```java
@DashConstructor(ConstructorMode.FULL)
public DashObject(OriginalObject originalObject, DashRegistry dashRegistry, ExtraVariables extraVariables) {
}
```
```java
@DashConstructor(ConstructorMode.FULL)
public DashObject(OriginalObject originalObject, DashRegistry dashRegistry, ExtraVariables extraVariables) {
}
```


The Serializer constructor holds all of its values and the @Deserialize annotations which tells the ActiveJ serializer that its the constructor for the variables.

WIP
