## Syntax

    $essential <TypeName>
    $essential <TypeName>.*
    $essential <TypeName>.method_name
    $essential <TypeName>.method_name(<ParameterType>,...)

## Description

Marks types as well as all methods or select methods as *essential*.  Essential methods are not culled during compilation even if they are unused; they are often used as entry points into a program.

Note that putting an `[essential]` attribute on a type or method will accomplish the same thing.  The `$essential` directive is useful for making a specialized template instance essential without affecting other instance of the same template.
