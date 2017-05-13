## Syntax

### Declaration

    enum EnumName
      CATEGORIES
        <NAME> [= <value>]
        ...
    endEnum

### Constructors

    EnumName.CATEGORY_NAME
    EnumName( value:Int32 )
    EnumName( "CATEGORY_NAME" )

### Global Members

    .count : Int32
    .names : String[]

    .contains( name:String )->Logical
    .get( index:Int32 )->EnumName

### Members
   
    .value : Int32    # explicitly assigned or automatic serial integer

    .index()->Int32?  # ordinal
    .name()->String
    .operator+(n:Int32)->EnumType
    .operator-(n:Int32)->EnumType
    .operator%(n:Int32)->EnumType
    .operator&(n:Int32)->EnumType
    .operator|(n:Int32)->EnumType
    .operator~(n:Int32)->EnumType
    .operator+(other:EnumType)->EnumType
    .operator-(other:EnumType)->EnumType
    .operator%(other:EnumType)->EnumType
    .operator&(other:EnumType)->EnumType
    .operator|(other:EnumType)->EnumType
    .operator~(other:EnumType)->EnumType
    .operator!()->EnumType

    ->Int32    # returns the value
    ->Logical  # returns true if 'value' != 0
    ->String   # returns the name

## Description
An `enum` is an efficient, well-rounded way to manage a set of integer constants.  An `enum` is internally converted to a `compound` with a single Int32 `value`.

Custom `METHODS` may be added to `enum` definitions.

A `which` compared against various enum case values is converted into an efficient `switch`.

## Examples

    enum Nums
      CATEGORIES
        ZERO
        ONE
        TWO
        TEN = 10
        ELEVEN
        TWELVE
        TWENTY = 20
        TWENTY_ONE = TWENTY + ONE
        TWENTY_TWO
    endEnum

    println Nums.ELEVEN             # ELEVEN
    println Nums("TWELVE")          # TWELVE
    println Nums.ELEVEN.value       # 11
    println Nums("TWELVE").value    # 12
    println Nums.ELEVEN.index       # 4
    println Nums.ONE + Nums.TWENTY  # TWENTY_TWO
    println (Nums.ONE + Nums.TWENTY).value  # 22
    println Nums.names  # ZERO, ONE, TWO, ... TWENTY_TWO


