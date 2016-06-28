## Syntax

    select{ <conditional value> || <conditional value> ... || [others:]<default value> }
    select( <expression> ) { <match value> || <match value> ... || [others:]<default value> }

where

Command             | Description
--------------------|------------
`<conditional value>` | `<condition>:<value>` or `<value>` (equivalent to `<value>:<value>` for most types and `<value>.exists:<value>.value` for optional types such as `Int32?`)
`<match value>`       | `<matching value>:<result value>` or `<value>` (equivalent to `<value>:<value>`)

## Description

Rogue's more flexible alternative to the C-family *decision operator* (`c ? a : b`), `select` selects one of multiple expressions to evaluate to.  It lets you specify any number of condition-value pairs and has an optional designated expression to perform matches with.  In some ways it is similar to an inline `which` control statement.

## Examples

    # The following four lines produce equivalent results
    println "The lever is " + select{ setting:"ON" || "OFF" }
    println "The lever is " + select{ setting:"ON" || others:"OFF" }
    println "The lever is " + select(setting){ true:"ON" || "OFF" }
    println "The lever is " + select(setting){ true:"ON" || others:"OFF" }

    # An absolute value
    println "|$| = $" (x, select{ x>=0:x || -x })

    # Number superscripts
    forEach (n in 1..10)
      println n + select(n){ 1:"st" || 2:"nd" || 3:"rd" || others:"th" }
    endForEach

    # Return "list" if it exists, otherwise return a new Int32[] list
    # The following two lines are equivalent
    return select{ list:list || others:Int32[] }
    return select{ list || Int32[] }

    # Return the value of optional Int32 value x if it exists or else y
    # The following two lines are equivalent
    return select{ x.exists:x.value || y }
    return select{ x || y }

    # Multiple conditions can apply to each value
    return select(ch){ ' ','\t':' ' || ch }

 