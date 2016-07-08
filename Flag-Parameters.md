A parameter declared with a leading `&` and no type is implicitly a logical "flag parameter" with the default value false.

The following method definitions are equivalent:

    method greek( alpha=false:Logical, beta=true:Logical )

    method greek( &alpha, &beta=true )

A named flag argument is true if prefixed with `&` and false if prefixed with `&!`.  Given the `greek()` definition above, the following calls all have the same effect:

    greek()
    greek( false, true )
    greek( &alpha=false, &beta=true )
    greek( &!alpha, &beta )
    greek( &beta )

