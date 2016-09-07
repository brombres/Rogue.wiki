## Description
### Overview
The Rogue *Value System* is a convenient and robust library for managing dynamically typed JSON-style data.

The `Value` classes are part of the Rogue Standard Library and are defined in [Value.rogue](https://github.com/AbePralle/Rogue/wiki/API#Valuerogue).

### Work Flow
Developers will typically work with the Value System in the following ways:

1.  Use references of base class `Value` to manage value objects of specialized types.
2.  Create `Value` objects, including `ValueList` and `ValueTable` collections, from primitives, strings, and other `Value` objects.
3.  Save and load `Value` objects to and from a `JSON`-format file.
4.  Convert `Value` objects to and from literal `JSON`-format strings.
5.  Manipulate `Value` objects, including adding, removing, retrieving, querying, and converting data as well as iterating over collections.
6.  Convert a given `Value` object into a primitive type or a String.

Details on these use cases are given below.

### 1.  Base Class Value
Base class `Value` exposes the full Value System API with safe defaults, meaning that from a type-based perspective you don't need to perform `as` or `instanceOf` conversions and checks before calling a method.

The Value System deals with 8 types of data: string, number, logical, list, table, null, undefined, and object.  This means that a given `Value` object will actually be one of the following specialized types: `StringValue`, `Real64Value`, `LogicalValue`, `ValueList`, `ValueTable`, `NullValue`, `UndefinedValue`, and `ObjectValue`.  If you do need to know the type of a `Value` reference you can perform an `instanceOf` or `as` check with one of the above or you can call one of the `Value` methods `is_string()`, `is_number()`, `is_logical()`, `is_list()`, `is_table()`, `is_null()`, `is_undefined()`, or `is_object()`.

#### NullValue vs UndefinedValue
`UndefinedValue` is a more specialized type of `NullValue`.
An `UndefinedValue` counts as both `is_undefined()` and `is_null()`.  However, the reverse is not true - a `NullValue` counts as `is_null()` only.

Accessing non-existent table keys and out-of-bounds list indices will return an `UndefinedValue`, while accessing an element that has been explicitly set to `null` will return a `NullValue`.

#### Null and Undefined Values Logicalize to false
The following conditionals both print `false`:

    local v = NullValue  # Note: same effect as UndefinedValue
    
    # Implicit logicalization
    if (v)  println true
    else    println false  # this prints
    
    # Explicit logicalization
    if (v?) println true
    else    println false  # this prints

However, a direct `is null` or `is not null` test will have the opposite result.  The following conditionals both print `true`:

    local v = NullValue  # Note: same effect as UndefinedValue
    
    # Explicit null check
    if (v is null)     println false
    else               println true   # this prints
    
    # Explicit non-null check
    if (v is not null) println true   # this prints
    else               println false

    
### 2. Creating Value Objects

#### Creating Value Objects From Basic Types
Use a `Value` constructor to create the a `Value` object that contains the desired value:

```Rogue
local v : Value
v = Value( 3.5 )
v = Value( 5 )
v = Value( true )
v = Value( "Rogue" )
```

#### Creating Literal ValueList Objects
Use the *literal value list* syntax to create a ValueList (an *Array* in JSON terminology) using JavaScript-style notation:

```Rogue
local list = @[ 3.5, 5, true, "Rogue" ]
trace list  # prints: [3.5,5,true,"Rogue"]
```

#### Creating Literal ValueTable Objects
Use the *literal value table* syntax to create a ValueTable (an *object* in JSON terminology) using JavaScript-style notation:

```Rogue
local table = @{ year:2016, name:"Rogue", "key_quotes":"optional",
                 true_flag }
```

Note: any key without a value mapping, such as `true_flag` above, automatically gets set to the logical value `true`.

### 3.  Saving and Loading Value Objects as JSON Files

#### Saving a Value Object to a JSON File
```Rogue
local v = ... : Value
v.save( File("filepath"), &formatted )
```

If the optional `formatted` flag is passed, then the JSON data is formatted (aka pretty-printed) using newlines and indentation to make it more human-readable.

#### Loading a Value Object from a JSON File
```Rogue
local v = JSON.load( File("filepath") )
if (not v) ...
```

#### Loading a Value List from a JSON File
```Rogue
local list = JSON.load_list( File("filepath" )
# Note: an empty list is returned if there are any
# errors loading the file or parsing the JSON.
```

#### Loading a Value Table from a JSON File
```Rogue
local table = JSON.load_table( File("filepath" )
# Note: an empty table is returned if there are any
# errors loading the file or parsing the JSON.
```

### 4.  Converting Value Objects to and from Strings

#### Converting a Value Object to a JSON String
```Rogue
local v = ... : Value
local json = v.to_json( &formatted )
```

#### Parsing a Value Object from a JSON String
```Rogue
local json = ... : String
local v = JSON.parse( json )
```

### 5.  Manipulating Value Objects
See the [Value API](https://github.com/AbePralle/Rogue/wiki/API#Valuerogue) for full usage.  Here are some highlights and additional information.

#### ValueList has a Similar API to `List<<$DataType>>`
For example:

```Rogue
local list = @[1,2.5,true,"Rogue"]
trace list.first  # 1
trace list.last   # Rogue
list.add( list.remove_first )
trace list        # [2.5,true,"Rogue",1]
trace list[0]     # true
trace list.count  # 4
```

#### ValueTable has a Similar API to `Table<<String,Value>>`
```Rogue
local table = @{ one:1, two:2, xy:{x:3,y:4} }
trace table[ "one" ]  # 1
trace table//one      # 1 (String ID Getter syntax)
table[ "five" ] = 5
table//six = 6        # String ID Setter syntax

trace table//xy//x    # 3
trace table//one//x   # (empty string but no crash)

if (table.contains("seven")) ...
if (table//seven)  # same effect as previous line
```

### Math Can Be Performed Between Values
```Rogue
local list = @[ 3, 4 ]
list.add( list[0] + list[1] )
trace list  # [3,4,7]
```

### Value Collections Can Be Queried With Functions
```Rogue
local list = @[ 1, 2, 3, 4 ]
println list[ function(value)=>(value % 2 == 0) ]  # [2,4]
println list[ .this % 2 == 0 ]  # shorthand for above

println list.first( .this % 2 == 0 )  # 2
```

```Rogue
local list = @[ {name:"Alice",age:17}, {name:"Bob",age:16} ]
list.add( @{name:"Carmen",age:20} )

println list[ function(p)=>p//age >= 13 and p//age <= 19 ]
println list[ //age >= 13 and //age <= 19 ]  # shorthand for above
println list.first( //age >= 20 )
```

### 6.  Converting Value Objects to Basic Types
Use the conversion operator `->` to convert a `Value` object into a basic type.  If there is no clear conversion then a default value is returned (0/empty string/false).

Conversions can safely be performed on null or undefined values that result from accessing an undefined table key or retrieving a null or out-of-bounds list value.

```Rogue
local pt = @{ x:3, y:4 }
trace pt//x->Int32, pt//y->Real64, pt//z->Int32
# prints: 3, 4.0, 0
```
