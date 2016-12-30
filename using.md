## Syntax

    using <ModuleName>

## Example

    # Without 'using' you must prefix class names with their module names
    class AlphaImage : Plasmacore::Image;

    using Plasmacore
    
    # A 'using' directive allows you to omit module names
    class BetaImage : Image;

## Description

The `using` directive adds a given module to a list of modules associated with the current source file that is searched when resolving identifiers.  When you reference a class or routine within a module you do not have to write the module name prefix if you are `using` that module.
