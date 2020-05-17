## Syntax

    temporarily x=a [, y=b, ...]
      ...
    endTemporarily

## Description
`temporarily` temporarily reassigns any arbitrary value (local, property, etc.).

The original value is restored as soon as the scope of `temporarily` is exited via end of block, `escapeTemporarily`, or `return`.

## Example

    temporarily Display.clip = new_clip
      ...
    endTemporarily
