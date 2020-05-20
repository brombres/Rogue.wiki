# Syntax

    $metacode  # equivalent to $metacode<inline>
    statements...
    $endMetacode
  
    $metacode<hook>
    statements...
    $endMetacode
  
    $metacode<phase> statements...  # single line variant
  
    ${ ... }$  # Shorthand for $metacode<inline> ... $endMetacode

# Description
- Metacode is defined in Rogue source files and run during compilation.
- Metacode statements "hook in" to a certain phase of the compile process.
- Uses same syntax as Rogue.
- Implicitly has access to all Rogue classes and objects that are compiled in the compiler.
- Does not support compounds or direct array access (list access is supported).
- Global statements and control structures only - functions, routines, methods, and classes not supported.

- The following new commands are only available in Metacode:

Command             | Description
--------------------|-----------------------------------------------------
`t`                 | The token of the current metacode cmd.
`source ...`        | Like `print` but writes an expression to an implicit source code buffer.
`source(...)`       | Variant of above.
`sourceln ...`      | Like a println version of above.
`compileSource`     | Compiles output of all previous 'source' commands from the current metacode block (does not span blocks). This is also the default at the end of a block if 'injectX' not specified.
`injectMethod`       | Compiles and injects produced source as a new method of the current type. Call at the end of a series of `source` commands which write out `method ...` etc.
`injectGlobalMethod` | Global version of injectMethod.

- The `<hook>` indicates when the metacode block is run. `<inline>` is the default, which means metacode blocks are run as soon as they are encountered. The table below lists the different hooks a metablock can be defined with.
- The `<Type>` hooks are called twice for each type: once with the literal string "Type" and once with the actual name of the type. So when type "ABC" is about to organize its methods, `$metacode<Type.organize_methods>` is called first and then `$metacode<ABC.organize_methods>` is called second.
- The implicit 'this' context object varies with hook. For example, if the hook is `<inline>` then 'this' will be the Tokenizer that is tokenizing the source code. The following table shows the value of `this` per hook.

Hook                                 | this             | Description
-------------------------------------|------------------|-----------------------------------
`<inline>`                           | Tokenizer        | Meta block is run as soon as it is encountered.
`<Type.configure>`                   | Type             | Run at beginning of Type configuration.
`<Type.configured>`                  | Type             | Run at end of Type configuration.
`<Type.organize>`                    | Type             | Run at beginning of Type organization.
`<Type.organize_properties>`         | Type             | Run just before Type properties are organized.
`<Type.organize_methods>`            | Type             | Run just before Type methods are organized.
`<Type.organized>`                   | Type             | Run at end of Type organization.
`<Type.resolve>`                     | Type             | Run at beginning of Type resolve.
`<Type.resolved>`                    | Type             | Run at end of Type resolve.
`<RogueC.generate_additional_types>` | Program          | Run after "first pass" of compiler.
`<RogueC.start_header_file>`         | (Code Generator) | Called when a code generator (such as `CPPWriter`) has started writing a header file.
`<RogueC.finish_header_file>`        | (Code Generator) | Called when a code generator (such as `CPPWriter`) is about to finish writing a header file.
`<RogueC.start_code_file>`           | (Code Generator) | Called when a code generator (such as `CPPWriter`) has started writing a code file.
`<RogueC.finish_code_file>`          | (Code Generator) | Called when a code generator (such as `CPPWriter`) is about to finish writing a code file.

# Examples

    // Create local variable 'this_file_size' with the size of the
    // file being compiled.
    local this_file_size = ${ source( File.size(filepath) ) }$
    trace this_file_size
  
    // Create a local variable 'ascii' containing all the printable ASCII characters
    $metacode<inline>
      source "local ascii = @|"
      forEach (ch in 32..126) source ch->Character
      sourceln
    $endMetacode
  
    // Use metacode to fill in the to->String of a class called
    // Marco() so that it prints "Polo" using another generated
    // class.
    trace Marco()
  
    class Marco
    endClass
  
    $metacode<Type.organize>
    if (name == "Marco")
      source @|class Polo
              |  METHODS
              |    method to->String
              |      return "Polo!"
              |endClass
      compileSource
  
      source @|method to->String
              |  return Polo()->String
      injectMethod  # injectGlobalMethod also available
    endIf
    $endMetacode
