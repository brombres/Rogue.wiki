# Tuple support

Status: Merged

## Part 1: Tuple types
    class Tuple <<$T1, $T2>> (_1:$T1,_2:$T2) [compound]
    class Tuple <<$T1, $T2, $T3>> (_1:$T1,_2:$T2,_3:$T3) [compound]
    #(Plus variants for more elements)

There's nothing special here.  These are just compound templates.

The names of the elements are "_" prefixing the element number starting at 1.

Should support hash_code() by bitwise xor of element hash_codes.
Should support operator== by comparing elements.
Should support operator< by comparing elements left-to-right.

The "Tuple classes" section below contains a Python script to generate Tuple classes.

## Part 2: Tuple literals
    local t = (3, "Foo")

Parenthesized expressions with commas become tuples.  This is very concise, seems unambiguous, and looks like Python.

A gotcha is that you may be expecting to create a tuple but actually are adding parentheses to a function call.  For example:
    println (1,2)
.. this isn't printing out the tuple (1,2).  It's attempting to call println() with two arguments (which leads to a somewhat confusing error message about println not existing on Global).  Cases where this will pop up are probably few, and it can be fixed by adding another set of parentheses.

## Part 3: Destructuring assignment
    # Three equivalent ways of getting return values
    local r  = (1,"1")
    local a : Int32
    local b : String
    a = r._1
    b = r._2

    local c : Int32
    local d : String
    (c,d) = (1,"1")

    local (e,f) = (1,"1")

The second and third examples are the new bits.  The second is just plain destructuring assignment.  When the left hand side of an assignment looks like a tuple, the actual return value would go into a hidden temporary variable and assignment from elements of that temporary to the individual left-hand-side variables would follow.  The third uses type inference to create local variables according to the tuple elements on the right hand side and then performs the same as the second case.

Note that all this destructuring assignment is related to Tuples.  Destructuring of other types (e.g., Lists) could also be added, but should be part of another RAP.

## Part 4: Destructure skipping

Sometimes you don't care about all of the elements on the right hand side.  It might be nice to allow skipping uninteresting ones.  

    local (,a,b,) = (0,1,1,0)

This would extract the 1s into "a" and "b" and ignore the others.

## Part 5: Destructure "rest"

Similar to the previous part, it might also be nice to allow a "catch all" for "the rest" of the elements (especially probably useful for list destructuring).  It's not clear exactly what this should look like.  One possibility would be something like...

    local (,,a,..) = (0,0,1,2,3,4)  # Form 1.  a=1, Ignores 2,3,4
    local (,,a,b..) = (0,0,1,2,3,4) # Form 2.  a=1, b=(2,3,4)

In short, we use the "range" operator.  It would be nice if we could use an ellipsis, but that seems problematic since it's the line-continuation sequence.

## Part 6: Concise tuple type specification

Tuples are templates, so a tuple type specification looks something like `Tuple<<A,B,...>>`.  However, a shorter and more syntactically-consistent version would just look like `(A,B)`.  This is believed to be unambiguous.

## Implementation

This section describes the status of the current proposed implementation and notes about future enhancements.

Part 1: In the current proposal, the "plain Rogue" version of this has has been added to the standard library supporting tuples with between 1 and 9 values; it was generated with the Python script below.  Compiler support could synthesize Tuple templates on the fly, but this can be done at a later date.

Part 2: This is implemented in the current proposal.

Part 3: This is implemented in the current proposal.

Part 4: This is implemented in the current proposal.

Part 5: This would be nice, but is probably not vital.  It would be especially nice for use with list destructuring, but list destructuring is out of scope for this RAP.

Part 6: This is implemented in the current proposal.

## Backend Considerations

Everything boils down to simple operations on compounds.  No backend changes are required, nor are any new constraints on backends added.

## Tests
```
local a : Int32
local b : String
local c : Tuple<<Int32,Int32>>
local d : Int32
local e : Int32

routine new_tuple () -> (Int32,Int32)
  return (30,31)
endRoutine

routine test_function (f:Function()->((Int32,Int32))) [api]
endRoutine

local f = (10, "twenty".before_first("y") + "y", new_tuple())

require(f->String == '(10,twenty,(30,31))')
require(f == (10, "twenty", (30,31)))
require(f < (10, "twenty", (30,31)) == false) # Same
require(f < (10, "twenty", (29,31)) == false) # RHS is smaller
require(f < (10, "twenty", (30,32)) == true)  # RHS is larger
require(f.hash_code == (10, "twenty", (30,31)).hash_code)
require(f.hash_code != (11, "twenty", (30,31)).hash_code)

local g : (Int32,String,(Int32,Int32))
g = f

(a,b,c) = f
require(a == 10)
require(b == "twenty")
require(c == (30,31))

(a,b,(d,e)) = f
require(a == 10)
require(b == "twenty")
require(d == 30)
require(e == 31)

local (h,i) = (1,2)
require(h == 1)
require(i == 2)

local (j,) = (100,200)
require(j == 100)
local (,k) = (100,200)
require(k == 200)
local (,,l,,) = (1,2,3,4,5)
require(l == 3)

local (m,(n,o)) = (11,(22,33))
require(m == 11)
require(n == 22)
require(o == 33)

require((111,222)._2 == 222)

println "All tests passed!"
```

## Tuple classes
```
def gen (n):
  TS = ""
  for i in xrange(1,n+1):
    if TS: TS += ","
    TS += "$T" + str(i)
  o = []

  o.append("class Tuple <<%s>> (%s) [compound]" % (TS, ",".join("_%s:$T%s" % (x,x) for x in xrange(1,n+1))))
  o.append("  METHODS")
  o.append("    method to->String")
  o.append('      return "(%s)" (%s)' % (",".join("$" for _ in xrange(1,n+1)), ",".join("_"+str(x) for x in xrange(1,n+1))))
  o.append("")
  o.append("    method hash_code->Int32")
  o.append("      return " + " ~ ".join("_"+str(x)+".hash_code" for x in xrange(1,n+1)))
  o.append("")
  o.append("    method operator== (other:Tuple<<%s>>)->Logical" % (TS,))
  for i in xrange(1,n+1):
    o.append("      if (_%s != other._%s) return false" % (i,i))
  o.append("      return true")
  o.append("")
  o.append("    method operator< (other:Tuple<<%s>>)->Logical" % (TS,))
  for i in xrange(1,n+1):
    o.append("      if (_%s < other._%s) return true" % (i,i))
    o.append("      if (_%s > other._%s) return false" % (i,i))
  o.append("      return false")
  o.append("")
  o.append("    method cloned->this")
  o.append("      return Tuple<<%s>>(%s)" % (TS, ",".join("_"+str(x) for x in xrange(1,n+1))))
  o.append("endClass")
  return "\n".join(o) + "\n\n"

if __name__ == "__main__":
  import sys
  lo = hi = int(sys.argv[1])
  if len(sys.argv) == 3:
    hi = int(sys.argv[2])

  for i in xrange(lo, hi + 1):
    print gen(i)
```