## Syntax

    $if defined(<IDENTIFIER>)

## Description

The preprocessor evaluates `defined(<IDENTIFIER>)` to `true` if the specified identifier has been defined using either a `$define` directive within Rogue source code or a `--define=<IDENTIFIER>:<VALUE>` command line option - or `false` if the identifier has not been defined.
