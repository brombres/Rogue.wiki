# Overview

This RAP adds convenience syntax for augmenting enums by adding two features:

1. Writing `enum TypeName.IDENTIFIER` in the global scope will automatically declare `enum TypeName` if it does not exist yet and then will `augment TypeName` with the new category `IDENTIFIER` if that category does not already exist.

2. In any class's `ENUMERATE` section, writing `TypeName.IDENTIFIER` is shorthand for declaring `enum TypeName.IDENTIFIER` outside the class as well as creating the definition `IDENTIFIER = TypeName.IDENTIFIER` within the class.

These alterations provide a convenient syntax for distributing the declaration of enumerated values and encapsulating those declarations within the class or classes that need them. These alterations allow for the ad-hoc creation of unique enumerated values (somewhat like [Ruby's _symbols_](http://ruby-for-beginners.rubymonstas.org/built_in_classes/symbols.html) while still organizing those categories within the scope of a relevant type and retaining the benefits of declaring enumerated values before using them and allowing compile-time checks to catch typos.

# Example

    class Event( type:Int32 );

    class InputEvent
      ENUMERATE
        EventType.INPUT
    
      METHODS
        method init( ... )
          prior.init( INPUT )
    endClass
    ...
    if (e.type == EventType.INPUT) ...

# Notes

- Two ad-hoc enumeration declarations with the same type name and identifier in two different classes will have the same value.
