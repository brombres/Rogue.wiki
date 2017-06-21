# Introduction

Currently, introspection has gotten a bit scattered.  In some ways, this is great.  We've gone from having no introspection, to property-only introspection, to several overlapping introspection mechanisms and APIs for both properties and methods.  But it's probably getting to be time to reign things in a bit.  That is the main goal of this RAP.  The secondary goal is to improve/normalize handling of compounds/Values (which is related, since a major use case for Values is with introspection).

# Cleanup

Current introspection APIs:

1) Property stuff in Object itself
2) Semi-dynamic (template) property stuff via TypeInfo
3) Fully dynamic (Value) property stuff in Introspector
4) Semi-dynamic method stuff via TypeInfo
5) Fully dynamic method stuff via Introspector (using FFI or "NO FFI")
6) Fully dynamic method stuff via TypeInfo (using code generation)

(Above, "TypeInfo" is a generic term meaning TypeInfo, PropertyInfo and MethodInfo.)

Decision 1:
The semi-dynamic (template-based) stuff seems to have fewer use cases than the fully dynamic stuff.  So we plan to eliminate it (#2, #4); we can add it back in later if a use case arises.

Decision 2:
To avoid kitchen sinking of Object, we're going to remove #1.  If there's any functionality there which isn't in TypeInfo, it should be moved.

Decision 3:
#5 currently has some handling of overloaded methods which #6 does not have.  #6 should get it too.

Open question 1:
#5 seemed like a good idea at the time vs. #6 because doing an --exhaustive compile generated a very large number of signatures for which code would need to be generated.  However, after the realization when working on the new Python plugin that many signatures could be "collapsed" (which Abe quickly implemented in 514aa5a5b08bd82cf532145803388917aea35f72), this number is dramatically reduced.  Thus, it seems that the generated code approach of #6 should become the preferred method.  This raises the question of whether the FFI version should be eliminated altogether.  The arguments in favor of keeping it is that with very large numbers of method signatures, it may be preferable, and that it's already done and works.  The arguments against keeping it are that it's mostly redundant, and supporting compounds is enough of a pain that it'll probably never be done.  At the bare minimum, we should have #5 and #6 share the same API (or APIs) and be selectable at compile time.

Open Question 2:
Do we keep Introspector at all or just eliminate it?


# Normalized Support for Compounds in Values

Initially, compounds were converted to ValueTables, with elements for each property of the compound.  This turns out to be fairly heavyweight -- every property requires at least two reference type instances (for key and value), and then there are a couple more on top of that (e.g., for the table itself).

For this reason, Compounds are now put in a `Boxed<<CompoundTable>>`, which can then be put into a normal ObjectValue.  Indeed, my_compound->Value returns an ObjectValue holding a boxed compound.

At the minimum, a boxed compound is an opaque compound-holder.  It can be used, for example, to get a compound as the return value from one function and pass it to another function as a parameter.  However, it would also be useful to get the old behavior (ability to convert it to a table and convert a table to a compound).

Object->Value currently has behavior similar to the old Compound->Value -- it returns a ValueTable with keys/values related to the properties of the object.  This is very different than the result of Value(Object), which just returns an ObjectValue wrapping the object.  And with the new Compound behavior, it's not even consistent with Compound->Value.

Taking all of the above for perspective, it seems like we would like the following to all be true:
- Object->Value returns an ObjectValue wrapping the Object
- Compound->Value returns an ObjectValue wrapping a Boxed holding the compound
- Method Object->ValueTable returns a table of properties
- Method Compound->ValueTable returns a table of properties
- Method Boxed->ValueTable retrurns a table of properties (same as above)
- Method ObjectValue->ValueTable returns wrapped_object->ValueTable (same as one of the above three)
- Method ValueTable->ValueTable returns "this"

Two further points:

The dynamic property introspection should handle getting and setting compounds via ObjectValues containing boxes, and the dynamic method code should handle ObjectValues containing boxes for arguments and return values.

It would be nice if Boxed has get("property-name") and set("property-name", Value).  This is likely to be useful without requiring the generation of method wrappers to get/set every property of every compound.

## from_table

Global method Compound.from_value(Value) returns an instance of the compound initialized using the given Value, which may either be a `Boxed<<Compound>>` (in which case it is simply unboxed), or a ValueTable (in which case the table elements initialize properties of the same name).  It seems like normal classes could have similar functionality, in particular if we don't care about calling the constructor.  Indeed, it should be possible to implement it entirely on Object using introspection.