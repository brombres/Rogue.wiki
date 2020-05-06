## Syntax
    $requireRogue "x.y.z"
    $requireRogue "x.y.z", "Error message with optional $CURRENT version placeholder."
    $requireRogue (...)  # parentheses are optional

## Description
Throws a compile error if the current version of the `roguec` Rogue compiler is not at least "x.y.z".
