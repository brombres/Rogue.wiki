## Syntax

    $include "SourceFilepath.rogue"
    $include "LibraryName"

## Description
Rogue program compilation begins at the specified main file, which in turn may specify other `.rogue` source files to include.

*  Files are preemptively included, so including `Defines.rogue` at the beginning of `Main.rogue` will make any preprocessor `$define`s available to the rest of `Main.rogue` and any other files it includes.
*  Apart from preprocessor `$define`s, include order is unimportant.  All included files will be parsed before analysis begins.
*  Any file that is included more than once will only be processed a single time; there is no harm in including the same file multiple times.
