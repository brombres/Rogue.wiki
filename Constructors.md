## Syntax

    ref = ClassName(...)

## Description

Rogue repurposes the C++ name *constructor* to mean "the call that creates or obtains an object".

Most constructors implicitly create a new object and then call an [initializer](Initializers) method that matches the constructor arguments.

However, if the class supplies a global `create()` method that matches the constructor arguments, that [object creator](Object Creators) method is called instead.
