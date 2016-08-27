## Syntax

    class AspectName : BaseAspect1, ... [aspect]
      ... # Properties, methods with code, etc.
    endClass


## Description
Aspects are like Java interfaces with properties and default method definitions (aka [Mixins](https://en.wikipedia.org/wiki/Mixin)).

- A class can only extend one base class but it can *incorporate* any number of aspects.
- An aspect may be *incorporated* by any number of unrelated classes.
- A aspect-type reference can reference an object of any type that incorporates the aspect.  All aspect methods may be called on the reference as well as all methods defined in root class `Object`.
- Aspect properties are added to the incorporating class if they do not already exist in the class.  If they exist but have a different type than an error is generated.
- Aspect method definitions provide a *default definition* of the method that will be superseded by the class's own definition if it exists.  When a default aspect method is replaced by a class method, the class method's `prior` method refers to the base class method, not the aspect method.
- When aspect methods declare a return type of `this` (`method m()->this`), `this` is converted into the type of the incorporating class.
- In most cases where classes are expected to provide their own definitions of aspect methods, make the aspect methods `[abstract]` to prevent them from overriding inherited methods of the same name.
- Aspects retain their own global properties and global methods.

## Aspect Method Composition Example

    X().display   # prints: X
    Y1().display   # prints: X, A
    Y2().display   # prints: X, Y2

    class A [aspect]
      METHODS
        method display
          prior.display
          println "A"
    endClass

    class X
      METHODS
        method display: println "X"
    endClass

    class Y1 : X, A;

    class Y2 : X, A
      METHODS
        method display
          prior.display
          println "Y2"
    endClass

      
