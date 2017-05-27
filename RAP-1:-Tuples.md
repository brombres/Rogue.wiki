# Tuple support

Status: Specification in progress, Development in progress

## Section 1: Tuple types
    class Tuple <<$T1, $T2>> (e1:$T1,e2:$T2) [compound]
    class Tuple <<$T1, $T2, $T3>> (e1:$T1,e2:$T2,e3:$T3) [compound]
    #(Plus variants for more elements)

There's nothing special here.  These are just compound templates.

The names of the elements are "e" prefixing the element number starting at 1.

Should support hash_code() by bitwise xor of element hash_codes.
Should support operator== by comparing elements.

## Section 2: Tuple literals
    local t = (3, "Foo")

Parenthesized expressions with commas become tuples.  This is very concise, seems unambiguous, and looks like Python.
With this syntax, both Section 2 and Section 4 are likely unnecessary.

A gotcha is that you may be expecting to create a tuple but actually are adding parentheses to a function call.  For example:
    println (1,2)
.. this isn't printing out the tuple (1,2).  It's attempting to call println() with two arguments (which leads to a somewhat confusing error message about println not existing on Global).  Cases where this will pop up are probably few, and it can be fixed by adding another set of parentheses.

## Section 3: Destructuring assignment
    # Three equivalent ways of getting return values
    local r  = (1,"1")
    local a : Int32
    local b : String
    a = r.e1
    b = r.e2

    local c : Int32
    local d : String
    (c,d) = (1,"1")

    locals (e,f) = (1,"1")

The second and third examples are the new bits.  The second is just plain destructuring assignment.  When the left hand side of an assignment has commas, the actual return value would go into a hidden temporary variable and assignment from elements of that temporary to the individual left-hand-side variables would follow.  The third uses type inference to create local variables according to the tuple elements on the right hand side and then performs the same as the second case.  A downside of this is that "locals" can sometimes be a nice variable name, but is now lost to us.  Consensus is that this is worth it.

Note that all this destructuring assignment is related to Tuples.  Destructuring of other types (e.g., Lists) could also be added, but should be part of another RAP.

## Section 4: Extended destructuring

Sometimes you don't care about all of the elements on the right hand side.  It might be nice to allow skipping uninteresting ones.  It might also be nice to allow a "catch all" for "the rest" of the elements (especially probably useful for list destructuring).  It's not clear exactly what this should look like.  One possibility would be something like...

    locals (,,a,) = (0,0,1,0)

This would extract the single 1 value into "a" and ignore the others.

Possible thoughts for the "rest" would be...

    locals (,,a,...) = (0,0,1,2,3,4) # Form 1.  a=1, Ignores 2,3,4
    locals (,,a,b...) = (0,0,1,2,3,4) # Form 2.  a=1, b=(2,3,4)

## Section 5: Syntactic sugar for Tuple return types.
    method foo ()->Tuple<<Int32, String>>
      return Tuple<<Int32, String>>(3, "Foo")
    method bar ()->Int32, String
      return Tuple<<Int32, String>>(3, "Foo")
    method baz ()->(Int32, String)
      return Tuple<<Int32, String>>(3, "Foo")

bar and baz illustrate two different possibilities of shortcut syntax equivalent to foo.  baz has the nice aspect of... the tuple return value sort of looks like the Tuple literal syntax from Section 5.  In either case, a functional type would probably look the same: ()=>(Int32,String).  That is, the existing parentheses are sufficient, and we wouldn't make it ()=>((Int32,String)).

An alternate thought is to provide something like a magic "Tuple" return type, and the actual type parameters would be inferred from the return statement(s).  Aside from being more complicated to implement, this is also a bit irregular.  You can't easily tell the real return type by looking at the "method" line, and changing code in the method body would change the signature.

## Implementation

Section 1 can be implemented now with a simple addition to the standard library, and this has started.  Such an implementation is limited to tuples with some finite number of elements.  Compiler support could synthesize Tuple templates on the fly, but this can be done at a later date.

Section 2 will require compiler work but would add significant value to Rogue and is underway.

Section 3 will require compiler work but would add significant value to Rogue and is underway.

Section 4 would be nice, but is probably not vital.  It would be especially nice if list destructuring were supported, but that is out of scope for this RAP.

Section 5 is not vital because the full type name can be used; this section could be implemented at a later date.

## Backend Considerations

Everything boils down to simple operations on compounds.  It seems like no backend changes will be required at all, nor will any new constraints on backends be added.