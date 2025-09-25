# Syntax

    $string(token1,token2,...)
    $string(token1 token2 ...)
    $rot13(...)

# Description

`$string()` is a meta-directive that concatenates and converts one or more tokens into a literal string token. Most often useful in conjunction with [macros](Defines-and-Macros#Macros). Token arguments can be separated by commas or spaces.

`$rot13()` works the same but produces an obfuscated string using "rot13" encoding. Letters are rotated through the alphabet by +13 letters. Numerical digits are rotated by +5. Call `String.rot13()` to apply the encoding a second time and return the original string.

# Example

    local abcd = 394
    println "The value of '$' is $."($string(abcd),abcd)
    # The value of 'abcd' is 394.

    local obfuscated_api_key = $rot13( "Abc123!" )
    println obfuscated_api_key        # Nop678!
    println obfuscated_api_key.rot13  # Abc123!
