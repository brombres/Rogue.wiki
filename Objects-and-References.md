[Jump to Test](#test)
## Syntax

    PROPERTIES/GLOBAL PROPERTIES
      ref : ClassName        # null reference to an object of type ClassName
      ref = ClassName(...)   # refers to a newly created object, implicitly typed
      ref = ClassName(...) : ClassName  # new object, explicitly typed
      ...
      local ref : ClassName
      local ref = ClassName(...)
      local ref = ClassName(...) : ClassName
      ...
      if (ref is null) ...      # test for null reference
      if (ref is not null) ...  # test for non-null reference
      if (ref) ...              # test for non-null reference
      ref = null                # assign null
      ref2 = ref1               # ref2 and ref1 now both reference the same object

## Description

Objects are pass-by-reference data types with mechanisms and behaviors similar to those of Java objects.

-  Properties and local variables having an object type are object *references*.
-  Object references can be `null` or reference a new or existing object.
-  A object type name followed by parens is a [constructor](Constructors).  While Rogue constructors generally create new objects of the specified type and call an [initializer](Initializers) method, they can also be written to return existing, cached objects or extended-type objects using a global [object creator](Object Creators) method.
-  A [class](Classes) is the definition of an object.
-  Once an object becomes unreferenced it is [garbage collected](Garbage Collection).  If an object's class defines the method `clean_up()`, that method is called before the object is deleted.
-  Rogue is single inheritance.  Any new class must extend exactly one existing class; class `Object` is implicitly extended if no other class is specified; class `Object` is the root of the inhertiance hierarchy.
-  Rogue [aspects](Aspects) are similar to Java interfaces and allow a group of unrelated classes to all conform to a certain API, where any object of a class type that incorporates a given aspect is polymorphically compatible with references of the aspect type.

## Test
Test text.
