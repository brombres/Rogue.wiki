## Syntax

    module <ModuleName>

## Example

    module Alpha
    class X;   # Defines class Alpha::X

    module Beta
    class X;   # Defines class Beta::X

## Description

Writing `module <ModuleName>` implicitly prefixes class and routine definitions with the given module name, where `ClassName` becomes `<ModuleName>::ClassName`, for the remainder of the file or until a different `module` directive is given.

Code that is not in a given module that wishes to access a class or routine in that module must either prefix the class or routine name with `<ModuleName>::` or issue a [[using]] directive.