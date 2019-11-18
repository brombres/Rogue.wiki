# Syntax
Single line and multi-line `case` syntax can be intermixed.

## Multi-line `case` Syntax

    which (expression)
      case N
        <code for case N>
      case M
        <code for case M>
      case O, P
        <code for cases O and P>
      caseNext
        <code for case P+1>
      caseNext
        <code for case P+2>
      others  # optional
        <code for any other cases>
    endWhich

## Single Line `case` Syntax

    which (expression)
      case N:    <code for case N>
      case M:    <code for case M>
      case O, P: <code for case O and P> 
      caseNext:  <code for case P+1>
      caseNext:  <code for case P+2>
      others:    <code for any other cases>
    endWhich

# Notes
- `caseNext` automatically converts to `case <N+1>`, where `N` is the value of the previous case.
- Writing `caseNext` as the first case is equivalent to writing `case 0`.
- Writing `caseNext` after a multi-condition `case A,B,C` is equivalent to writing `case C+1`.

# Example

    # Print: 1st, 2nd, 3rd, 4th, 5th, ... 10th
    forEach (rank in 1..10)
      print rank
      which (rank)
        case 1:   println "st"
        caseNext: println "nd"
        caseNext: println "rd"
        others:   println "th"
      endWhich
    endForEach
