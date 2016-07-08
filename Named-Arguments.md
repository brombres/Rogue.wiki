Method calls use positional arguments by default but they can also use named arguments specified in any arbitrary order.  If an argument is named but not assigned a value it is considered a "flag argument" and defaults to the value "true".  The following `greek()` method may be called in any of the following ways:

    method greek( alpha:Real64, beta:Logical )

    greek( 3, true )
    greek( 3, &beta=true )
    greek( 3, &beta )
    greek( &alpha=3, &beta )
    greek( &beta, &alpha=3 )
