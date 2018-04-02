## Description
'ThisType' can be used as a return type "->ThisType" or as a constructor "ThisType(args)". In both cases it refers to the current class name, with the added benefit that its type will be automatically promoted to match the current class type in [propagated] methods and incorporated aspect methods. 'ThisType' cannot be used as part of a larger type name such as "ThisType[]".

## Example
```
class Alpha( value:Int32 )
  METHODS
    method cloned->ThisType [propagated]
      return ThisType( value )

    method to->String
      return "$:$" (type_name,value)
endClass

class Beta : Alpha
endClass

trace
trace Alpha(5).cloned   # Alpha:5
trace Beta(6).cloned    # Beta:6
```
