## Syntax

### $if

    $if <preprocessor condition>
      <code>
    $elseIf <preprocessor condition>
      # Any number of $elseIf alternatives
      <code>
    $else
      # Optional $else
      <code>
    $endIf

### `<preprocessor condition>`

    "CompileTargetName"   # e.g. "C++", "iOS"
    true   # usually from a $define'd value
    false
    <condition> and <condition>
    <condition> or <condition>
    not <condition>

## Description
Allow conditional compilation of code.  Conditional compilation directives can be used anywhere - inside or outside of classes, methods, and control structures.

Every `--target` option passed to `roguec` becomes available in quoted form.  For example, if `--target=iOS` is passed then `$if "iOS"` will be true.
