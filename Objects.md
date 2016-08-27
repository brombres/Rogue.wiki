## Syntax

    PROPERTIES/GLOBAL PROPERTIES
      ref : ObjectType        # null reference to an object of ObjectType
      ref = ObjectType(...)   # refers to a newly created object, implicitly typed
      ref = ObjectType(...) : ObjectType  # new object, explicitly typed
      ...
      local ref : ObjectType
      local ref = ObjectType(...)
      local ref = ObjectType(...) : ObjectType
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
