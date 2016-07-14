### Syntax
    class ClassName( new_property:Type, inherited_property, ... ) 
        : BaseClassName, ... [attributes]

### Example
    class PointTest
      METHODS
        method init
          local pt1 = Point2D(3,4)
          local pt2 = Point3D(5,6,7)
          println pt1  # prints (3,4)
          println pt2  # prints (5,6,7)
    endClass

    class Point2D( x:Integer, y:Integer )
      METHODS
        method to->String
          return "($,$)" (x,y)
    endClass

    class Point3D( x, y, z:Integer ) : Point2D
      METHODS
        method to->String
          return "($,$,$)" (x,y,z)
    endClass
    

### Description
A class definition can have a **parameter properties** immediately following the class name.  The parameter properties are a list of inherited property names (without type declarations) and new property names (with type declarations).  This syntax implicitly creates an `init()` method with the same signature that automatically stores its parameters in the corresponding properties.

### Notes
1.  Additional `PROPERTIES` and overloaded `init()` methods can be defined normally.
1.  There is no way to add additional statements into the implicitly created *init()* method - you'd have to replace the parameter properties with separate property and method declarations.
1.  [compound] classes **require** parameter property syntax to specify the properties that compose the compound.
