## Syntax

    class ClassName
      GLOBAL METHODS
        method init_class
          # Automatically called at program launch, if defined

      METHODS
        method init_object
          # Automatically called on every new object, if defined

        method init
          # Optional default initializer used for a no-args constructor or a singleton

        method init( name1:Type1, ... )
          # Any number of overloaded initializers with unique signatures
        ...
      endClass


## Description

When a [constructor](Constructors) call's arguments match the signature of an initializer method, an object of the class type is automatically created and then the matching `init()` method is called on it.

Initializers implicitly `return this` object.  The compiler automatically converts any explicit `return` into `return this`.
