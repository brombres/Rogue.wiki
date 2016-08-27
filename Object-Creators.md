## Syntax

    class ClassName
      GLOBAL METHODS
        method create( name1:Type1, ... )->ClassName
          return ...

        method create( ... )->ClassName
          ...

## Description

When a [constructor](Constructors) call's arguments match the signature of an object creator, that global `create()` method is called to obtain the appropriate object.

- The object creator's declared return type must be the name name as the class context.
- The object creator may return any object that is `instanceOf` the return type.
- The object creator may return a cached object.
- The object creator may [construct](Constructors) a new object using a signature that matches an initializer rather than an object creator.
