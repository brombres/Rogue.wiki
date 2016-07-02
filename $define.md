### Syntax

    $define <IDENTIFIER> <tokens>

### Description

Maps any number of tokens (up to the end-of-line) to a single identifier.  Any time the given identifier appears afterwards it is replaced by those tokens.

`$define`s are UPPERCASE by convention but any legal identifier is allowed.