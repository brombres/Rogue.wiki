## Description
Strings are a [Built-In Type](Built-In%20Types).

Rogue offers full, seamless support for 21-bit Unicode.
- Primitive type `Character` is a signed 32-bit value that can hold any 21-bit Unicode value.
- In the String API, character indices always refer to "whole" 21-bit characters (UTF-16 surrogate pairs are not used).
- In the `C++` compile target, string data is always stored in memory using UTF-8 format (inspired by the [UTF-8 Everywhere Manifesto](http://utf8everywhere.org/)).

## Literal Strings
There are four different ways to write literal strings:

    "A standard double-quoted literal string."

    'A "JavaScript-style" single-quoted literal string of 2+ characters.'

    ''Double single quotes.''

    @|A multi-line "verbatim" string that begins with "@|" and
     |has a continuation character of '|' on each next line.
     |- Newlines are included in the resulting string.
     |- The '|' continuation can be indented any amount.
     |- Escape sequences are ignored - the sequence \n is
     |  not turned into a newline.


## Formatted Strings
Formatted strings are a way of easily building strings containing a mix of literal characters and variable values.  The syntax is:

    "literal string format with $ markers" (arg1,...)

Each `$` marker is replaced with the corresponding argument.

### Examples

    local x=3, y=4
    println "($,$)" (x,y+2)  # prints: (3,6)

    println "The cost is $$." ('$',dollars)
    # There is no escape for expressing a literal '$' in a formatted string;
    # you must use a '$' as an argument or string concatenation.

### Notes
- You cannot use a string variable as the format because the underlying code transformation happens at compile time, not runtime.

