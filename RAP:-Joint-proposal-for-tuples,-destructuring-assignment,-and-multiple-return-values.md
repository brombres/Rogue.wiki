# Joint proposal for tuples, destructuring assignment, and multiple return values

Status: Work in Progress

## Section 1: Tuple types
    class Tuple <<$T1, $T2>> (e1:$T1,e2:$T2) [compound]
    class Tuple <<$T1, $T2, $T3>> (e1:$T1,e2:$T2,e3:$T3) [compound]
    #(Plus variants for more elements)

There's nothing special here.  These are just compound templates.

The names of the elements are "e" prefixing the element number starting at 1.

## Section 2: Template factories
    routine new_tuple <<$T1, $T2>> (e1:$T1, e2:$T2) : return Tuple<<$T1,$T2>>(e1,e2)
    routine new_tuple <<$T1, $T2, $T3>> (e1:$T1, e2:$T2, e3:$T3) : return Tuple<<$T1,$T2,$T3>>(e1,e2,e3)
    #(Plus variants for more elements)

These are just routines using the forthcoming extended method template parameter inference.  Having them lets you create tuples without specifying the type parameters yourself.

The exact name for these factories is up for debate.  new_tuple() seems rather long for such basic functionality.  It also might be that they are best implemented as a global method somewhere (e.g., Tuple.new).

## Section 3: Destructuring assignment
    # Three equivalent ways of getting return values
    local r  = foo()
    local a : Int32
    local b : String
    a = r.e1
    b = r.e2

    local c : Int32
    local d : String
    c,d = foo()

    locals e,f = foo()

The second and third examples are the new bits.  The second is just plain destructuring assignment.  When the left hand side of an assignment has commas, the actual return value would go into a hidden temporary variable and assignment from elements of that temporary to the individual left-hand-side variables would follow.  The third uses type inference to create local variables according to the tuple elements on the right hand side and then performs the same as the second case.

Nested destructuring would not be implemented for the first version, but might be nice for a future version.

## Section 4: Multiple return values
    method foo ()->Tuple<<Int32, String>>
      return Tuple<<Int32, String>>(3, "Foo")
    method bar ()->Tuple<<Int32, String>>
      return new_tuple(3, "Foo")
    method baz()->Tuple<<Int32, String>>
      return 3, "Foo"

The above three methods are basically equivalent.  The new bit here is the third case: return statements with commas in them magically turn into returns of tuples.

## Section 5: Tuple literals
    local t = (3, "Foo")

Parenthesized expressions with commas become tuples.  This is very concise, seems unambiguous, and looks like Python.
With this syntax, both Section 2 and Section 4 are likely unnecessary.

## Section 6: Syntactic sugar for Tuple return types.
    method foo ()->Tuple<<Int32, String>>
      return Tuple<<Int32, String>>(3, "Foo")
    method bar ()->Int32, String
      return Tuple<<Int32, String>>(3, "Foo")
    method baz ()->(Int32, String)
      return Tuple<<Int32, String>>(3, "Foo")

bar and baz illustrate two different possibilities of shortcut syntax equivalent to foo.  baz has the nice aspect of... the tuple return value sort of looks like the Tuple literal syntax from Section 5.  In either case, a functional type would probably look the same: ()=>(Int32,String).  That is, the existing parentheses are sufficient, and we wouldn't make it ()=>((Int32,String)).

An alternate thought is to provide something like a magic "Tuple" return type, and the actual type parameters would be inferred from the return statement(s).  Aside from being more complicated to implement, this is also a bit irregular.  You can't easily tell the real return type by looking at the "method" line, and changing code in the method body would change the signature.

## Implementation

Section 1 can be implemented now with a simple addition to the standard library.  Such an implementation would be limited to tuples with some finite number of elements.  Compiler support could synthesize Tuple templates on the fly, but this could be done at a later date.

Section 2 will be easy once the new method template inference is in place.

Section 3 will require compiler work but would add significant value to Rogue.

Section 4 was originally intended as a way of obviating the need for tuple literals by addressing a major use case.  If we do want the tuple literals (as described in Section 5 or some other variant), there value of Section 4 is very small.  In any case, neither Section 4 nor Section 5 is probably vital (at least in the short term), because Section 2 provides a viable workaround.

Section 6 is not vital because the full type name can be used; this section could be implemented at a later date.

In short, there are lots of refinements that could be made, but the one vital feature requiring compiler work is Section 3.

## Backend Considerations

Everything boils down to simple operations on compounds.  It seems like no backend changes will be required at all, nor will any new constraints on backends be added.