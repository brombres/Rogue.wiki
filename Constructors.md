## Syntax

    # Constructor call
    ref = ClassName(...)

    # Object Creator Constructor
    GLOBAL METHODS
      method create(...)->ClassName
      ...

    # Initializer Constructor
    method init(...)
      ...

## Description
A *constructor call* is the call that creates or obtains an object.  A *constructor* is the method that is called.

Most constructor calls implicitly create a new object and then call an [initializer](Initializers) method that matches the constructor call arguments.

However, if the class supplies a global `create()` method that matches the constructor call arguments, that [object creator](Object Creators) method is called instead.
