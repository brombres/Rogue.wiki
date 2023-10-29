# Syntax

    $isDefined(ID)

# Description
Evaluates to `true` if the specified ID has been defined with [`$define`](https://github.com/brombres/Rogue/wiki/Defines-and-Macros#Defines) or [`$localDefine`](https://github.com/brombres/Rogue/wiki/Defines-and-Macros#Defines), or `false` if not.

# Example

    if ($isDefined(DEBUG)) trace
