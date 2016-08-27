## Syntax

    class CompoundName( name1:Type1, ... ) [compound]
      GLOBAL METHODS
        # Additional compound creator methods
        method create(...)->CompoundName
          return CompoundName(...)

      PROPERTIES
        # Additional properties

      METHODS
        ...
    endClass


## Description
Similar to *structs* in C#, compounds are "by-value" rather than "by-reference" objects.  A compound-type variable is not a reference to an object; it *is* the object itself.

- Compound methods are written like regular methods.  Technically speaking compound methods cannot change the properties of a compound - any changes would affect a *copy* of the compound, not the original compound value.
- Compound properties *can* be changed "from the outside".  However, it is recommended that compounds be treated as immutable.
- Creating a new compound is a fast stack-based operation without heap allocation overhead.
- Every time a compound is passed as an argument, has a method called on it, or is assigned to another variable, the entire compound is copied.
- Compounds are best suited to small collections of primitives such as 2D or 3D points.
- The listed [[Parameter Properties]] implicitly define the signature of the one and only way to create a new compound; no overridden initializers are allowed.  Additional [compound creator](Object Creators) methods may be used.
- Compounds do not support polymorphic behavior.  They cannot extend or be extended and they are not `instanceOf` Object.
- Compounds may incorporate [[Aspects]] to inject additional methods.  However, compounds are not `instanceOf` the aspect type and aspect references cannot be used to refer to compound data.

