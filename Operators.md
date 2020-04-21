## Statement-Level Operators

Operator   | Description
-----------|------------
`=`        | Assignment
`+=`       | Add and Assign
`-=`       | Subtract and Assign
`*=`       | Multiply and Assign
`/=`       | Divide and Assign
`%=`       | Mod and Assign
`^=`       | Power and Assign
`&=`       | Bitwise And and Assign
`|=`       | Bitwise Or and Assign
`~=`       | Bitwise Xor and Assign
`++`       | Increment
`--`       | Decrement

## Expression-Level Operators
Listed in order of precedence.  Note that logical operators are words (`and`, `or`, `not`) and bitwise operators are symbols (`&`, `|`, `!`).

Operator        | Description
----------------|------------
`(...)`         | Nested expression or post-unary function call invocation - if `a` is a function object then `a(b)` is shorthand for `a.call(b)`
`.`             | Property or method access - `obj.property_name` or `obj.method_name(args)`
`[...]`         | Element access - example: `list[index])` is shorthand for `list.get(index)` or `.set(index,value)`
`//`            | Literal string identifier element access - `table//key` is shorthand for `table["key"]`
`->`            | Conversion operation - `x->Type` converts between primitive types or calls the``to->Type` method of `x` if `x` is an object
`=>`            | Expression callback - see **Object Construction Operators** below.
`as`            | Reinterpretation - `x as String` produces a String reference to object `x` or `null` if `x` is not an instance of a String
`?`             | Logicalize (postfix unary) - converts preceding term into Logical `true` or `false`
`-`             | Negate (unary)
`not`           | Logical Not (unary)
`!`             | Bitwise Complement (bit flip)
`^`             | Power - `2^8` produces `256`
`*`             | Multiply
`/`             | Divide
`%`             | Modulo - note that `a % 5` will always give numbers between 0 and 4, even if `a` is negative
`+`             | Add (binary)
`-`             | Subtract (binary)
`:<<:`          | Bitwise left shift with zero fill in LSB (same as `<<` in C/Java)
`:>>:`          | Bitwise right shift with zero fill in MSB (same as `>>>` in Java)
`:>>>:`         | Bitwise right shift with sign extend in MSB (same as `>>` in C/Java)
`&`             | Bitwise And
`|`             | Bitwise Or
`~`             | Bitwise Exclusive Or (same as `^` in C/Java)
`==`            | Equal - calls the `operator==` method when used with objects
`!=`            | Not Equal
`<`             | Less Than
`>`             | Greater Than
`<=`            | Less Than or Equal
`>=`            | Greater Than or Equal
`<>`            | Compare - for `a <> b`, returns `-1/0/1` if `a </==/> b`.
`is`            | `a is b` is true when references `a` and `b` refer to the same object
`is not`        | `a is not b` is true when references `a` and `b` do not refer to the same object
`instanceOf`    | `a instanceOf SomeType` is true if the class of `a` is or inherits from `SomeType`. Note: if `a` is a literal class name then the expression is resolved to `true` or `false` at compile time.
`not instanceOf` | `a not instanceOf SomeType` is true if `SomeType` is not the class or ancestor class of `a`. Note: if `a` is a literal class name then the expression is resolved to `true` or `false` at compile time.
`isType`        | `a isType X` behaves like `a instanceOf X` except that types must be an exact match.
`not isType`    | `a not isType X` is equivalent to `not (a isType X)`.
`and`           | Logical And (same as `&&` in C/Java)
`or`            | Logical Or (same as `||` in C/Java)
`xor`           | Logical Exclusive Or
`..`            | `low..high [step s]` creates a `RangeUpTo` object or iteration
`..<`           | `low..<limit [step s]` creates a `RangeUpToLessThan` object or iteration
`downTo`        | `high downTo low [step -s]` creates a `RangeDownTo` object or iteration

## Object Construction Operators
Syntax           | Description
-----------------|-------------
TypeName(args)   | Constructor call - calls the global (AKA static) create method `TypeName.create(args)->TypeName` if it exists, otherwise creates a new `TypeName` object and calls its initializer method `init(args)` which implicitly returns the object
`Type[]`         | Creates a new List (arraylist) object of the given type
`Type[](cap)`    | Creates a new List (arraylist) object of the given type and the specified initial capacity
`Type[](count,v)`| Creates a new List (arraylist) object of the given count (number of elements), each set to the initial value `v`
`Type[][...]`    | Explicitly Typed Literal List - example: `Int32[][3,4,5]`
`[...]`          | Implicitly Typed Literal List - example: `[3,4,5]`
`@[...]`         | Literal ValueList (a dynamically typed JSON-style list) - example: `@[true,43,"Rogue"]`
`@{...}`         | Literal ValueTable - example: `@{name:"Abe",age:43}`
`=>`             | Creates an expression callback. `obj=>method_name` produces a callback function that can be used to call the specified method within the context of `obj`; `function(x)=>x+2` defines a generic callback function

## Compile-Time Expressions
Syntax           | Description
-----------------|-------------
`isAspect(a)`, `isClass(a)`, `isCompound(a)`, `isPrimitive(a)`, `isReference(a)`, `isString(a)` | Returns `true` when the compile-time type of expression `a` (not the runtime type or polymorphic true type) is of a certain specified type. Useful in templates. Notes: 1) resolves to `true` or `false` at compile time. 2) `isString()` is vestigial; it is supplied because String used to exist outside of the object hierarchy.
`ThisType` | Replaced with the current method's type context at compile time. For example, `ThisType()` will create another object of the current type (assuming a default constructor has been defined).