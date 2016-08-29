## Description

*Built-In Types* are primitives and standard library datatypes that are used implicitly by the Rogue language.  For example, quoted `"text"` implicitly creates an object of class `String`.

## Built-In Type List

Built-In Type | Syntax                                  | Description
--------------|-----------------------------------------|----------------------------------------
List          |`[value1,value2,...]`                    | Creates a `List<<DataType>>` where `DataType` is implicitly determined
List          |`DataType[][value1,value2,...]`          | Creates a `List<<DataType>>`
Logical       |`true`, `false`                          | Literal `Logical` values
RangeDownTo   |`first downTo last`, `first downTo last step -n` | Creates a `RangeDownTo:Range` reader in standalone expressions (ranges are optimized out of `forEach` loops)
RangeUpTo     |`first..last`, `first..last step n`      | Creates a `RangeUpTo:Range` reader in standalone expressions
RangeUpToLessThan | `first..<last`, `first..<last step n` | Creates a `RangeUpToLessThan:Range` reader
Real64        |`pi`, `infinity`, `NaN`                  | Literal `Real64` values
String        |`"text"`, `'text'`, `''text''`, `@|text` | Literal strings create `String` objects
ValueList     |`@[value1,value2,...]`                   | Literal "value list" in JSON-style [[Value System]]
ValueTable    |`@{key1:value1,key2:value2,...}`         | Literal "value table" in JSON-style [[Value System]]
