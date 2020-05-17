# Rogue Language Documentation

## Language Overview
This [presentation](https://abepralle.github.io/Presentations/Rogue-Language-Overview-v1.0.pdf) (PDF) gives an overview of the Rogue Language. (February 2017)

## Hacking Rogue
[Hacking Rogue](https://docs.google.com/document/d/1g32VgQ9V8_shiJcxMTz_mzB3sejR0AR7hv4Ftk1Yz_U) (Google Doc) is a book-in-progress about the Rogue language, written by Murphy McCauley. It is an excellent resource for learning Rogue.

## API
The [Application Programming Interface](API) is currently a comprehensive but uncommented list of classes and methods in the Rogue Standard Library.

## Language Reference (Under Construction)
The Rogue [[Language Reference]] is a syntax guide listing Rogue's various keywords and operators.

## Rogue Alteration Proposals
The [[Rogue Alteration Proposals]] describe proposed Rogue language changes and their status.

## Index (Under Construction)
This index provides a quick way to find more information on a keyword or operator.

### Keywords

Term                     | Description
-------------------------|------------------------------------------
[Aspect](Aspects)        | Rogue's version of a Java interface or a Python/Ruby mixin
boolean                  | See [Logical](Primitives)
[[block]]                | A scope for local variables and a simple escapable structure.
[Built-In Type](Built-In%20Types) | A type that is implicitly relied on by Rogue language syntax
[Byte](Primitives)       | A single unsigned byte primitive
[case](which)            | Part of the `which` conditional.
[caseNext](which)        | Part of the `which` conditional.
[Character](Primitives)  | A signed 32-bit integer representing a Unicode character
[[Comments]]             | `# Single Line` and `#{ Multi Line }#` comments
[Compound](Compounds)    | A class-like data structure that is stored and passed by-value rather than by-reference
[Constructor](Constructors)      | Initializers and object creators are two forms of constructor methods
[Constructor Call](Constructors) | The call that creates or obtains an object 
[create()](Object%20Creators) | An object creator method
[[$define]]             | A preprocessor directive similar to `#define` in C/C++
[[$defined]]             | A preprocessor directive similar to `defined()` in C/C++
[[enum]]                 | An enumerated type
[[$essential]]           | Prevents apparently unused types and methods from being culled during compilation.
double                   | See [Real64](Primitives)
float                    | See [Real32](Primitives)
[[forEach]]              | A range-based or collection-based per-item and/or per-index loop with many variations
[$if/$elseIf/$else/$endIf](Conditional%20Compilation%20Directives) | Conditional compilation directives
[[$include]]             | A preprocessor directive used to compile additional source files
[Initializer](Initializers) | Automatically called on a new object when its signature matches the constructor args
[Int32](Primitives)      | A 32-bit signed integer AKA "int"
[Int64](Primitives)      | A 64-bit signed integer AKA "long"
[JSON](Value%20System)     | See: [[Value System]]
[Logical](Primitives)    | A true/false value AKA "boolean"
[[loop]]                 | A control structure that loops either a fixed or an infinite number of times
[$metacode](Metacode)    | A block of embedded Rogue code that runs during compilation.
[[$methodSignature]]     | A preprocessor directive that evaluates to the current method signature as a string
[[module]]               | A directive that specifies which module remaining source code belongs to
[Object Creator](Object%20Creators) | A constructor used to create or obtain an object
[Objects](Objects%20and%20References) | Objects are instances of classes.
[others](which)          | Part of the `which` conditional.
[[Primitives]]           | Rogue's 7 primitive types: Real64, Real32, Int64, Int32, Character, Byte, Logical
[Real32](Primitives)     | A 32-bit real number AKA "float"
[Real64](Primitives)     | A 64-bit real number AKA "double"
[References](Objects%20and%20References) | Variables that reference objects are called references
[[$requireRogue]]        | Specifies minimum required version of Rogue compiler.
[[select]]               | An inline expression selector similar to C's *decision operator* (c ? a : b)
[[$sourceFilepath]]      | A preprocessor directive that evaluates to the filepath of the current source file
[[$sourceLine]]          | A preprocessor directive that evaluates to the current line number of the current source file
[String](Strings)        | A [built-in type](Built-In%20Types) for working with text
[`[task]`](Tasks)        | An attribute that allows a method or routine to be used as a [Task](Tasks).
[[temporarily]]          | A control structure that temporarily reassigns any arbitrary value.
[[ThisType]]             | Refers to the current class type and can be used as a return type or constructor.
[[use]]                  | Facilitates variable and resource management over a given scope.
[[using]]                | A directive that allows source code to use types and methods under a different module (namespace) without explicitly writing the module name each time
[Value](Value-System)    | An API for manipulating JSON-style data
[[which]]                | Analogous to C's `switch`.
[[while]]                | An expression-based indefinite loop

Symbols                  | Description
-------------------------|------------------------------------------
[`${` ... `}$`](Metacode)| Shorthand for [$metacode](Metacode).
