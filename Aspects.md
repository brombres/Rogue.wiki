## Syntax

    class AspectName : BaseAspect1, ... [aspect]
      ... # Properties, methods with code, etc.
    endClass


## Description
Aspects are like Java interfaces with properties and default method definitions (aka [Mixins](https://en.wikipedia.org/wiki/Mixin)).

- A class can only extend one base class but it can *incorporate* any number of aspects.
- Aspect properties are added to the incorporating class if they do not already exist in the class.  If they exist but have a different type than an error is generated.
- Aspect method definitions provide a *default definition* of the method that will be superseded by the class's own definition if it exists.
- When aspect methods declare a return type of `this` (`method m()->this`), `this` is converted into the type of the incorporating class.
- In most cases where classes are expected to provide their own definitions of aspect methods, make the aspect methods `[abstract]` to prevent them from overriding inherited methods of the same name.
- Aspects retain their own global properties and global methods.
