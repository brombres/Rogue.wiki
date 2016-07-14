## Syntax

    local obj = ExistingClassName(<args>) instance
      PROPERTIES
        ...
      METHODS
        ...
      # etc.
    endInstance

    local obj = ExistingClassName(<args>) instance(<parameter properties>)
      PROPERTIES
        ...
      METHODS
        ...
      # etc.
    endInstance

## Description
Similar to Java's inline classes or anonymous classes, an **extended instance** is a way of specializing a base class as you create an instance of it.

The simpler form of the extended instance, where only arguments are supplied, uses an existing constructor (an `init()` or `create()` method) that already exists in the base class.

The more complex form of the extended instance, where [[Parameter Properties]] are declared, defines a new initializer method and potentially new properties as well.  In this case the argument list must be compatible with the declared parameter properties.
