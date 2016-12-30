## Preprocessor Directives

Preprocessor directives are evaluated as source code is being tokenized.  Their meaning and execution is independent of any regular statements and structural syntax (such as class definitions), although their execution often affects the regular code that is then parsed and compiled.

Rogue's preprocessor directives are:

- [[$define]]
- [[$defined]]
- [[$essential]]
- [$if/$elseIf/$else/$endIf](Conditional Compilation Directives)
- [[$include]]
- [[$methodSignature]]
- [[$sourceFilepath]]
- [[$sourceLine]]

## Module Directives

Rogue's module directives allow source code to be organized in modules (AKA namespaces).

- [[module]]
- [[using]]
