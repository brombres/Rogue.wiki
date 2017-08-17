# Introduction

This RAP proposes to incorporate similar functionality to the "Alias This" feature from D.

# Alias This

D supports a feature "Alias This", described in [15.18 of the D specification](https://dlang.org/spec/class.html#alias-this).

Essentially this allows for type P to aggregate type C.  If P were to contain "alias foo this", then foo would be either a property of P with type C or a no-argument method of P which returns type C.  There are two major results of this:

1) P can be implicitly converted to C (the compiler simply does P.foo or P.foo() to convert)
2) When accessing P.some_member, if P itself does not actually have .some_member, the compiler will automatically forward the lookup to P.foo.some_member or P.foo().some_member.

In theory, P could contain multiple "alias this" statements, though this is apparently not supported yet in D.

# Implicit Aggregatation in Rogue

We propose to extend Rogue with similar functionality called "implicit aggregation".  This feature would only incorporate the second aspect mentioned in the previous section.  The first aspect seems easy enough to accomplish using Rogue conversion functions.

To implement the second portion, we propose to add a new [implicit] attribute that can be applied to either properties or no-parameter methods.  When a lookup  fails, the compiler would iterate through methods marked with [implicit]; if the return type has the correct member name, an appropriate method call and member access would be inserted.  If no suitable implicit method is found, the compiler would iterate through [implicit]-tagged properties.  If no suitable property is found, the lookup fails.

This new lookup behavior would (probably) have to be implemented in (at least):
- CmdAccess
- CmdElementAccess
- resolve
- resolve_assignment
- resolve_adjust (aka stepper)
- resolve_modify_and_assign

This should be possible for both normal classes and compounds.

# Quirks

Relative to the D approach, using an attribute loses the ability to specify relative order between implicit properties and methods elegantly.  That is, in D, it is assumed that the aliases are looked up in the order in which they are specified, whether they are properties or methods.  With the attribute approach, one can't easily find the order of properties and methods with respect to each other, since they are stored in their own lists.  We could use the line numbers, but 1) it's not clear how this would work between files, and 2) it's not very idiomatic in Rogue, since properties and methods are in separate class sections and it's somewhat unusual to keep switching between sections.  Thus, we propose to search methods in order first (since they are more powerful) and properties in order second.